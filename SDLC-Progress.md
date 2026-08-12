# SDLC Progress

The [GitHub Projects board](https://github.com/users/funfordima/projects/2) remains authoritative for live status. This page records durable integrated milestones and dependencies only.

## Step 1 - Monorepo Bootstrap

**Integrated:** [PR #13](https://github.com/funfordima/kids-books/pull/13) merged into `development` at [`08c7bc8d`](https://github.com/funfordima/kids-books/commit/08c7bc8d0eaed658356442f37c9a70f8aced2028).

## Step 2 - Local PostgreSQL, Redis, And MinIO

**Integrated:** [PR #71](https://github.com/funfordima/kids-books/pull/71) merged into `development` at [`56031d17`](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f).

## Step 3 - Backend Boundary Foundation

**Integrated:** [PR #77](https://github.com/funfordima/kids-books/pull/77) merged into `development` at [`8be84eb`](https://github.com/funfordima/kids-books/commit/8be84eb). Reviewed candidate: [`aa6857c0`](https://github.com/funfordima/kids-books/commit/aa6857c0fc04a52461c444adb06dfa48dd30e757).

## Step 4 - Prisma Core Schema And Migrations

**Integrated on 2026-08-10:** [PR #79](https://github.com/funfordima/kids-books/pull/79) merged into `development` at [`87b0f1a5`](https://github.com/funfordima/kids-books/commit/87b0f1a50ee4421d97d6fc0ea0e9dfeb2eeb469c). Exact reviewed head: [`48289ad1`](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a).

- Parent story: [#4](https://github.com/funfordima/kids-books/issues/4).
- Developer: [#34](https://github.com/funfordima/kids-books/issues/34) - Done after requested-change fix.
- Tester: [#35 PASS](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894) - Done for `48289ad1`; coverage exceeded the 65% line and branch threshold and audit reported zero vulnerabilities.
- CodeReviewer: [#36 APPROVE](https://github.com/funfordima/kids-books/issues/36#issuecomment-5235824025) - Done for `48289ad1`.
- WikiCurator: [#37](https://github.com/funfordima/kids-books/issues/37) - this wiki revision records the required durable context.

The merged scope contains the Prisma schema, initial migration, generated-client workflow, database service boundary, Step 4 state docs, Next.js audit remediation to 16.3.0, and orchestrator board-gate hardening. It does not contain repository-backed controller behavior, BullMQ workers, provider calls, AI generation, Stripe, storage uploads, PDF export, or production deployment.

## Step 5 - BullMQ Generation Queue Scaffold

**Integrated on 2026-08-11:** [PR #80](https://github.com/funfordima/kids-books/pull/80) merged into `development` at [`a8b9a52`](https://github.com/funfordima/kids-books/commit/a8b9a52f0c446dec2fefa86b3da4b33dccf69967). Exact reviewed head: [`692d49b`](https://github.com/funfordima/kids-books/commit/692d49b6fa9fcf39aa1ce7116707f38412da22ba).

- Parent story: [#5](https://github.com/funfordima/kids-books/issues/5).
- Developer: [#38](https://github.com/funfordima/kids-books/issues/38) - Done after queue scaffold implementation and reviewer-requested follow-up.
- Tester: [#39 PASS](https://github.com/funfordima/kids-books/issues/39#issuecomment-5259962691) - Done for `692d49b`; root lint/typecheck/build/coverage/audit passed, backend coverage was 86.41% lines and 72.72% branches.
- CodeReviewer: [#40 APPROVE](https://github.com/funfordima/kids-books/issues/40#issuecomment-5259964918) - Done for `692d49b`.
- WikiCurator: [#41](https://github.com/funfordima/kids-books/issues/41) - this wiki revision records queue architecture and Step 6 boundaries.

The merged scope contains typed BullMQ queue payloads, Redis config validation, deterministic job IDs, producer and worker factory scaffolds, processor/progress lifecycle ports, retry/retention policy, sanitized queue errors, shutdown behavior, and tests. It does not contain provider calls, AI prompt construction, image upload, direct Prisma job persistence, HTTP generation endpoints, frontend polling, or production worker deployment.

## Step 6 - Safe Configurable AI Generation

**Integrated on 2026-08-12:** [PR #81](https://github.com/funfordima/kids-books/pull/81) merged into `development` at [`9fb7d40`](https://github.com/funfordima/kids-books/commit/9fb7d40e2079b833c0b8bcd9dd65c146d7a6717a). Exact reviewed head: [`58505cd`](https://github.com/funfordima/kids-books/commit/58505cd4f2325373bcc7968150f25e948be3c3ed).

- Parent story: [#6](https://github.com/funfordima/kids-books/issues/6).
- Developer: [#42](https://github.com/funfordima/kids-books/issues/42) - Done after safe generation implementation and reviewer-requested adapter error-mapping follow-up.
- Tester: [#43 PASS](https://github.com/funfordima/kids-books/issues/43#issuecomment-5264371644) - Done for `58505cd`; root lint/typecheck/build/coverage/audit passed, backend coverage was 88.97% lines and 76.71% branches.
- CodeReviewer: [#44 APPROVE](https://github.com/funfordima/kids-books/issues/44#issuecomment-5264375473) - Done for `58505cd`.
- WikiCurator: [#45](https://github.com/funfordima/kids-books/issues/45) - this wiki revision records the model/API decision, AI safety flow, and phase progress.

The merged scope contains provider ports, OpenAI adapters, server-only config, book config and story schema validation, deterministic prompts, moderation ordering, approved-story persistence and page-loading ports, Step 5 picture enqueue integration, picture prompt processing, progress reporting, sanitized provider error mapping, tests, and provider decision docs. It does not contain frontend UI, billing, public-template publication, production credentials, object-storage upload, direct Prisma repository adapters, or live paid provider verification.

## Next Update Trigger

Update this page after Step 7 integration, a material architecture/governance change, or any further dependency-security decision.
