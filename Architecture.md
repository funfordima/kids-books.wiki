# Architecture

## Workspace Baseline

The repository is an npm workspace with a NestJS backend, Next.js App Router frontend, and shared TypeScript package.

```text
apps/
  backend/       NestJS API scaffold and Step 3/4 backend boundaries
  frontend/      Next.js App Router scaffold and design system
packages/
  shared/        @kids-books/shared typed contracts
infra/docker/    Local PostgreSQL, Redis, and MinIO dependencies
```

## Local Infrastructure

Step 2 was integrated through [PR #71](https://github.com/funfordima/kids-books/pull/71) at [`56031d17`](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f). Its Compose project contains PostgreSQL, Redis, and MinIO with local-only configuration, health checks, and named volumes.

## Backend Boundary Architecture

Step 3 was integrated through [PR #77](https://github.com/funfordima/kids-books/pull/77) at [`8be84eb`](https://github.com/funfordima/kids-books/commit/8be84eb). It introduced typed NestJS auth, users, books, templates, and jobs module boundaries.

Protected users, books, templates, and jobs routes fail closed without authenticated parent context. Operations depending on persistence or queues return explicit deferred-operation errors instead of fabricated product data.

## Prisma Data Model

Step 4 was integrated through [PR #79](https://github.com/funfordima/kids-books/pull/79) at [`87b0f1a5`](https://github.com/funfordima/kids-books/commit/87b0f1a50ee4421d97d6fc0ea0e9dfeb2eeb469c). Reviewed head [`48289ad1`](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a) adds the initial Prisma/PostgreSQL schema and migration.

| Area | Models | Key decision |
|---|---|---|
| Accounts and billing | `User`, `Subscription` | Parent-owned users, unique email/provider/customer identifiers, subscription lifecycle enum |
| Book generation state | `Book`, `BookPage`, `Picture`, `Job` | Book owns pages; pictures require pages; jobs carry retry/status metadata but no worker behavior |
| Personalization | `Character` | Characters require both user and book ownership; no raw child photo or birth date |
| Templates | `Template` | Private/public visibility, publication state, source-book link, generalized config, uniqueness fingerprint placeholder |
| Feedback/referrals | `Rating`, `ReferralProgram` | Ratings are per-book thumbs up/down only with unique `(userId, bookId)`; one referral program/code per user |

Important constraints include unique page order per book, unique picture per page, unique external job id when present, required ownership links for characters/pictures/ratings, and cascade or set-null referential actions matching ownership and audit boundaries.

`DatabaseModule` and `PrismaService` exist as a future wiring boundary and fail closed without `DATABASE_URL`, but they are not imported into `AppModule` yet. Controllers still return deferred-operation errors until repository-backed behavior is implemented in later stories.

## Sources

- [Step 4 story #4](https://github.com/funfordima/kids-books/issues/4)
- [Step 4 PR #79](https://github.com/funfordima/kids-books/pull/79)
- [Step 4 schema](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/schema.prisma)
- [Step 4 migration](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/migrations/20260809121500_core_entities/migration.sql)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
