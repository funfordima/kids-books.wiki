# Architecture

## Application workspace baseline

Step 1 established one npm workspace and lockfile for the NestJS backend, Next.js App Router frontend, and shared TypeScript contracts. It was integrated through [PR #13](https://github.com/funfordima/kids-books/pull/13) at [`08c7bc8d`](https://github.com/funfordima/kids-books/commit/08c7bc8d0eaed658356442f37c9a70f8aced2028).

```text
apps/
  backend/       NestJS API scaffold
  frontend/      Next.js App Router scaffold and design system
packages/
  shared/        @kids-books/shared typed contracts
infra/docker/    Local service dependencies
```

## Step 2 local infrastructure topology

Step 2 was integrated through [PR #71](https://github.com/funfordima/kids-books/pull/71) at [`56031d17`](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f). Its Compose project contains exactly three local services:

| Service | Pinned image | Default loopback endpoint | Health model | Named volume |
|---|---|---|---|---|
| PostgreSQL | `postgres:17.5-alpine3.21` | `127.0.0.1:5432` | `pg_isready` with configured database/user | `postgres_data` |
| Redis | `redis:8.0.2-alpine3.21` | `127.0.0.1:6379` | authenticated `redis-cli ping` | `redis_data` |
| MinIO | `minio/minio:RELEASE.2025-04-22T22-12-26Z` | API `127.0.0.1:9000`; console `127.0.0.1:9001` | `mc ready local` | `minio_data` |

Host bind addresses and ports are configurable in the ignored active `infra/docker/.env`. The committed `.env.example` contains local-only placeholders, not production credentials. Loopback binding is the default exposure boundary.

The application containers, Prisma integration, BullMQ queues/workers, authentication, AI generation, billing, and production orchestration are not part of Step 2.

## Operation and persistence

Compose validates required variables before startup. `up -d --wait --wait-timeout 120` waits for service-specific health checks. Direct smoke evidence uses a PostgreSQL query, Redis `PING`, and the MinIO live-health endpoint. The independent [exact-head Tester PASS](https://github.com/funfordima/kids-books/issues/27#issuecomment-5171040970) also verified the services on loopback, including PostgreSQL on alternate host port `15432`.

PostgreSQL rows, Redis append-only data, and MinIO objects persist across `stop`/`start` and `down`/`up` because containers use named volumes. The `down --volumes` path is intentionally separate and destructive: it permanently removes the local data owned by this Compose project.

When startup fails, inspect the rendered model, `ps --all`, and service logs. Common causes are a missing variable, occupied host port, image-pull problem, or failing health check. A starting, unhealthy, or exited service is not a successful stack.

## Sources

- [Step 2 story #2](https://github.com/funfordima/kids-books/issues/2)
- [Merged PR #71](https://github.com/funfordima/kids-books/pull/71)
- [Integration commit](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f)
- [Compose definition](https://github.com/funfordima/kids-books/blob/development/infra/docker/compose.yaml)
- [Environment example](https://github.com/funfordima/kids-books/blob/development/infra/docker/.env.example)
- [Operator guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
- [SDLC plan](https://github.com/funfordima/kids-books/blob/development/docs/SDLC_PLAN.md)
