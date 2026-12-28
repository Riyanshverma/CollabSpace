# Testing CollabSpace

CollabSpace uses three intentional layers of tests:

- **Unit tests** exercise pure GitHub parsing and webhook-signature logic without a database.
- **Integration/API tests** use a separate local PostgreSQL database named `gitcollab_it_20261226_01`. They cover route wiring, tenant and repository access boundaries, notifications, and audit behavior.
- **Browser tests** use Playwright only for critical user journeys. They run against a manually prepared local or deployed test environment; they never use a production account or repository.

## Safety rules

- Never point `DATABASE_URL_TEST` at production or a shared database.
- Never place GitHub tokens, webhook secrets, or real credentials in this repository.
- Use a dedicated public GitHub test repository and test accounts for the manual GitHub lifecycle checks.
- Treat a repository ID supplied by a browser as untrusted. Tests must prove access is scoped to the joined repository.

## Prerequisites

1. Start local PostgreSQL.
2. Copy `server/.env.example` to `server/.env` and set a local `DATABASE_URL` and `JWT_SECRET`.
3. Install dependencies in both `server` and `client`.

## Run unit tests

```powershell
cd C:\CollabSpace\server
npm run test:unit
```

These tests cover GitHub closing references such as `Fixes #123` and constant-time webhook signature validation.

## Run API integration tests

The test setup runs only when `DATABASE_URL_TEST` points to a local database named `gitcollab_it_20261226_01`, the same name CI uses. It does not fall back to `DATABASE_URL`. The name is set in `server/tests/setup.ts`.

PostgreSQL must also see the connection as coming from and arriving at a loopback address. A container with a published port (`-p 5433:5432`) does not meet this, so the setup refuses it with `PostgreSQL identity check failed`.

### Local PostgreSQL service

This works on Windows, macOS and Linux. Replace `USER` and `PASSWORD` with your local PostgreSQL credentials.

```powershell
cd C:\CollabSpace\server
$env:DATABASE_URL = "postgresql://USER:PASSWORD@127.0.0.1:5432/collabspace"
node scripts/recreate-test-db.mjs
$env:DATABASE_URL = "postgresql://USER:PASSWORD@127.0.0.1:5432/gitcollab_it_20261226_01"
$env:DATABASE_URL_TEST = $env:DATABASE_URL
npx prisma migrate deploy
npm run test:integration
```

The script drops and recreates only `gitcollab_it_20261226_01`. It uses the first URL for the server and credentials, and does not change the `collabspace` database.

### Docker on Linux

This is what CI does. Stop any PostgreSQL service that already uses port `5432` first.

```bash
docker run --detach --rm --name gitcollab-test-postgres --network host \
  --env POSTGRES_USER=ci --env POSTGRES_PASSWORD=ci \
  --env POSTGRES_DB=gitcollab_it_20261226_01 \
  postgres:16-alpine postgres -c listen_addresses=127.0.0.1

cd server
export DATABASE_URL=postgresql://ci:ci@127.0.0.1:5432/gitcollab_it_20261226_01
export DATABASE_URL_TEST=$DATABASE_URL
npx prisma migrate deploy
npm run test:integration
```

Docker Desktop on Windows and macOS does not share the host network by default, so use a local PostgreSQL service there.

Never point either variable at a shared or production database.

The suite clears only `gitcollab_it_20261226_01` before each test. It checks that:

- a workspace member cannot discover or open a repository they have not joined;
- a contributor cannot approve their own task claim;
- notifications are private to their recipient and can be marked read;
- GitHub, RepoAtlas, and AI routes answer a request for another workspace's resource exactly as they answer one for a resource that does not exist;
- Socket.IO connections cannot join, or receive events from, a workspace the user does not belong to;
- duplicate GitHub delivery IDs create one activity record, and older GitHub task events cannot overwrite newer state;
- existing tenant, RBAC, token, onboarding, audit, graph, and task validation tests remain protected.

## Run client tests

```powershell
cd C:\CollabSpace\client
npm test
```

## Run the browser smoke journey

Install Chromium once, then run CollabSpace locally in separate terminals.

```powershell
cd C:\CollabSpace\client
npx playwright install chromium
$env:E2E_BASE_URL = "http://127.0.0.1:5173"
$env:E2E_MAINTAINER_EMAIL = "maintainer-test@example.test"
$env:E2E_MAINTAINER_PASSWORD = "your-test-password"
npm run test:e2e
```

The browser smoke test signs into a test account and confirms the repository-first experience is reachable. It intentionally skips unless the test-account variables are provided.

## Manual GitHub integration checklist

Use a dedicated GitHub test repository with a webhook pointing at your public HTTPS tunnel or deployed API.

1. Connect the repository as its maintainer in CollabSpace.
2. Generate a contributor code and join with a separate CollabSpace account.
3. Filter for an unassigned task, request the task, and approve it as the maintainer.
4. Confirm GitHub assigned the contributor.
5. Open a PR whose title or description contains `Fixes #<task-number>`.
6. Sync the repository or wait for the webhook; confirm the task displays the PR, review state, and merge state.
7. Submit a review, request changes, merge the PR, and confirm the relevant in-app notification appears once.
8. Redeliver the same GitHub webhook event from GitHub’s delivery screen; confirm no duplicate activity or notification is created.
9. Remove the contributor from the repository community and confirm direct repository URLs no longer reveal data.

## CI

GitHub Actions runs builds, unit tests, and PostgreSQL-backed API tests on every pull request and push to `main`. Playwright is intentionally not run in CI yet because it needs a non-production test account and a real GitHub test repository. Its reports, traces, and screenshots are retained locally on failures.

## Known limits

- GitHub OAuth and webhook delivery need valid external configuration and cannot be fully mocked as proof of production access.
- Repository sync imports the accessible GitHub data for the connected account; use the manual checklist to verify revoked GitHub permissions and rate-limit behavior.
- The Socket.IO tests replace Redis presence with a stand-in, so storing and expiring presence in Redis is not covered.
- E2E credentials are local environment variables only, never committed secrets.
