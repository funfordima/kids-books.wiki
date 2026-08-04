# Setup And Access

## Local service configuration

Prerequisites are Docker Engine and Docker Compose v2. From the repository root, create the ignored active configuration from the committed local-only example:

```powershell
Copy-Item infra/docker/.env.example infra/docker/.env
```

Do not commit the active `.env`, reuse the example values in production, or place personal, child, or product data in smoke fixtures. PostgreSQL, Redis, and both MinIO endpoints bind to `127.0.0.1` by default.

Default host ports are PostgreSQL `5432`, Redis `6379`, MinIO API `9000`, and MinIO console `9001`. Each host port is configurable in `infra/docker/.env`. If PostgreSQL `5432` is already occupied, for example, set `POSTGRES_PORT=15432`; clients then connect to host port `15432` while the container continues using `5432`.

## Validate, start, and inspect

```powershell
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml config --quiet
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml up -d --wait --wait-timeout 120
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml ps
```

All three services must report healthy. The canonical guide includes direct PostgreSQL query, Redis `PING`, and MinIO live-health checks. Use the configured host port in host-side probes when a default is changed.

## Lifecycle and persistence

`stop` followed by `start`, or `down` followed by `up`, preserves PostgreSQL rows, Redis append-only data, and MinIO objects in named volumes.

```powershell
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml stop
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml start
```

> **Destructive reset:** `docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml down --volumes` permanently deletes all PostgreSQL rows, Redis keys, and MinIO objects owned by this Compose project. Run it only when intentional.

## Diagnostics

```powershell
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml config
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml ps --all
docker compose --env-file infra/docker/.env -f infra/docker/compose.yaml logs --tail 100 postgres redis minio
```

Typical causes are missing required variables, occupied host ports, image-pull failures, or failed health checks. Preserve the failed state long enough to inspect it, and do not report success while a service is starting, unhealthy, or exited.

## Application quality gates

The established root gates remain:

```text
npm ci
npm run build
npm run typecheck
npm run lint
npm test
npm run test:coverage
npm audit --omit=dev --json
```

The exact Step 2 candidate passed the non-audit gates. The production audit still reports the three inherited high findings tracked by [#70](https://github.com/funfordima/kids-books/issues/70); do not interpret the merged infrastructure milestone as production readiness.

## GitHub access

Agents use non-interactive authentication and must never print or store credentials in issues, logs, commits, or this wiki. Canonical instructions: [Agent GitHub Access](https://github.com/funfordima/kids-books/blob/development/.github/AGENT_GITHUB_ACCESS.md).

## Sources

- [Local infrastructure guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md)
- [Environment example](https://github.com/funfordima/kids-books/blob/development/infra/docker/.env.example)
- [Compose definition](https://github.com/funfordima/kids-books/blob/development/infra/docker/compose.yaml)
- [Tester evidence #27](https://github.com/funfordima/kids-books/issues/27#issuecomment-5171040970)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
