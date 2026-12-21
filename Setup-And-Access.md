# Setup And Access

## Local Service Configuration

Prerequisites are Docker Engine and Docker Compose v2. From the repository root, create the ignored active configuration from the committed local-only example:

```powershell
Copy-Item infra/docker/.env.example infra/docker/.env
```

Do not commit the active `.env`, reuse example values in production, or place personal, child, or product data in smoke fixtures.

## Run The API And Generation Worker Locally

The full commands are in the [local infrastructure guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md).

1. Start PostgreSQL, Redis and MinIO with Docker Compose and apply the database schema.
2. Create the private bucket once (`kids-books-private`); do not enable anonymous access.
3. Run `npm run build`.
4. Set `GENERATION_PROVIDERS=fake` for a run without external AI calls (`openai`, the default, needs `OPENAI_API_KEY`).
5. Start the API: `node --env-file=infra/docker/.env apps/backend/dist/main.js`.
6. Start the worker: `node --env-file=infra/docker/.env apps/backend/dist/worker.js`.

The worker needs `DATABASE_URL`, `REDIS_URL`, `S3_BUCKET`, `S3_ACCESS_KEY_ID` and `S3_SECRET_ACCESS_KEY` (plus `S3_ENDPOINT` for MinIO). PDF export needs the same `S3_*` variables on the API. Percent-encode characters such as `@`, `:` or `#` in the Redis password. The `PDF_EXPORT_BUCKET`, `PDF_EXPORT_LOCAL_STORAGE_DIR` and `PDF_EXPORT_DOWNLOAD_*` variables were removed.

## Reader Configuration

Optional `NEXT_PUBLIC_BOOK_STALL_LIMIT_MS` (frontend, public by design) overrides the 10-minute reader stall limit; leave unset in production. Frontend component tests need no setup beyond `npm ci` (jsdom, Testing Library and axe-core are dev dependencies; see [[Architecture]]).

## Billing Backfill (Operator)

Run this once per environment after deploying [#115](https://github.com/funfordima/kids-books/issues/115), before parents rely on entitlement. Subscriptions stored before the fix may have no period end, and `ACTIVE` rows without one are refused (fail closed).

1. `npm run build`
2. `npm run billing:backfill -w @kids-books/backend`, with the production environment (`DATABASE_URL`, Stripe and session variables).
3. It re-reads up to 200 non-terminal subscriptions (`TRIALING`, `ACTIVE`, `PAST_DUE`, `INCOMPLETE`, `UNPAID`, `PAUSED`) from Stripe through the webhook mapping, and prints counts only: `scanned`, `updated`, `unchanged`, `failed`. It exits 1 if any failed.
4. It is idempotent. Repeat until `scanned` is 0.

Known limits: the 200-row cap can be starved by unfixable rows, and a bootstrap failure such as a missing `DATABASE_URL` exits without a message (see [[Architecture]]).

## Application Quality Gates

The established root gates remain:

```text
npm ci
npm run build
npm run typecheck
npm run lint
npm test
npm run test:coverage
npm audit
```

Step 4's integrated candidate [`48289ad1`](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a) passed the root gates and `npm audit` with zero vulnerabilities after the Next.js 16.3.0 remediation. Tester evidence is recorded on [#35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894).

## GitHub Access

Agents use non-interactive authentication and must never print or store credentials in issues, logs, commits, or this wiki. Canonical instructions: [Agent GitHub Access](https://github.com/funfordima/kids-books/blob/development/.github/AGENT_GITHUB_ACCESS.md).

When using worktrees, the active worktree may not contain `.tools/bin/gh.exe`. Orchestrator must search sibling worktrees for the bundled CLI before falling back to PATH. For this workspace, the known bundled CLI path is `D:\projects\ai\kids-books\.tools\bin\gh.exe`.

## Sources

- [Local infrastructure guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md)
- [Step 4 Tester evidence #35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
