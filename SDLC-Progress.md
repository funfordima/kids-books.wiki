# SDLC Progress

The [GitHub Projects board](https://github.com/users/funfordima/projects/1) remains authoritative for live status. This page records durable integrated milestones and dependencies only.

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

## Step 7 - Accessible Next.js Product Foundation

**Integrated on 2026-08-12:** [PR #83](https://github.com/funfordima/kids-books/pull/83) merged into `development` at [`b6c71a9`](https://github.com/funfordima/kids-books/commit/b6c71a96254789bfe6aa1929bb367244a338b1a8). Exact reviewed head: [`3ee5146`](https://github.com/funfordima/kids-books/commit/3ee5146da8932c3d5d025a8346a5236f5d94f2cc).

- Parent story: [#7](https://github.com/funfordima/kids-books/issues/7).
- Developer: [#46 COMPLETE](https://github.com/funfordima/kids-books/issues/46#issuecomment-5269268060) - Done after frontend/shared implementation.
- Tester: [#47 PASS](https://github.com/funfordima/kids-books/issues/47#issuecomment-5269296738) - Done for `3ee5146`; clean install, root lint/typecheck/build/coverage/audit passed. Frontend coverage was 80.23% lines and 75% branches.
- CodeReviewer: [#48 APPROVE](https://github.com/funfordima/kids-books/issues/48#issuecomment-5269308340) - Done for `3ee5146`; GitHub refused formal PR approval because the available authenticated account authored the PR, so the reviewer verdict is recorded on the role subtask.
- WikiCurator: [#49](https://github.com/funfordima/kids-books/issues/49) - this wiki revision records the frontend architecture and phase progress.

The merged scope contains public landing/pricing/templates/login/callback boundaries, protected dashboard/library/create shells, typed backend/auth client behavior, safe return-path handling, shared Zod wizard contracts, five-step in-memory book wizard, duplicate-submit prevention, accessible state panels, tests, and project-state docs. It does not contain Stripe billing, PDF export, public-template publication, live OAuth/session exchange, production deployment, or direct provider calls from the browser.

## Step 8 - Secure Stripe Subscription Sync

**Integrated on 2026-08-12:** [PR #84](https://github.com/funfordima/kids-books/pull/84) merged into `development` at [`2ec79bc`](https://github.com/funfordima/kids-books/commit/2ec79bcd3af27d208010c8717d19b61df9e8b8bc). Exact reviewed head: [`8ef2ddf`](https://github.com/funfordima/kids-books/commit/8ef2ddf113e7bbcf00929b417f09e6c50d17900d).

- Parent story: [#8](https://github.com/funfordima/kids-books/issues/8).
- Developer: [#50 COMPLETE](https://github.com/funfordima/kids-books/issues/50#issuecomment-5269820660) - Done after Stripe billing implementation and stale-event hardening follow-up.
- Tester: [#51 PASS](https://github.com/funfordima/kids-books/issues/51#issuecomment-5269823011) - Done for `8ef2ddf`; Dockerized `npm ci`, root lint/typecheck/build/coverage/audit passed. Coverage included shared 3 tests, backend 77 tests, and frontend 16 tests; audit reported zero high vulnerabilities.
- CodeReviewer: [#52 APPROVE](https://github.com/funfordima/kids-books/issues/52#issuecomment-5269836554) - Done for `8ef2ddf`; GitHub refused formal PR approval because the available authenticated account authored the PR, so the reviewer verdict is recorded on the role subtask.
- WikiCurator: [#53](https://github.com/funfordima/kids-books/issues/53) - this wiki revision records billing architecture and phase progress.

The merged scope contains Stripe billing config, hosted checkout creation, $9.99 monthly Price validation, one-time seven-day trial eligibility, billing APIs, webhook signature verification with raw request bodies, minimal webhook receipts, duplicate and retry handling, current-provider subscription reconciliation, stale event protection, Prisma subscription/webhook metadata, backend entitlement gating before book generation, frontend billing success/cancel routes, tests, and project-state docs. It does not contain refunds, proration, customer portal, multiple plans, production Stripe account or Price creation, deployment, PDF export, public-template publication, or live payment verification.

## Step 9 - Secure PDF Export

**Integrated on 2026-08-25:** [PR #85](https://github.com/funfordima/kids-books/pull/85) merged into `development` at [`aa35e0a`](https://github.com/funfordima/kids-books/commit/aa35e0abd9a6b8502490bcea4cd3eecabfc92129). Exact reviewed head: [`e4ed31e`](https://github.com/funfordima/kids-books/commit/e4ed31ea8c3e018a6a9265829abbecc2b89d183d).

- Parent story: [#9](https://github.com/funfordima/kids-books/issues/9).
- Developer: [#54 COMPLETE](https://github.com/funfordima/kids-books/issues/54#issuecomment-5400626860) - Done after real Puppeteer wiring, pinned runtime work, and reviewer-requested hardening.
- Tester: [#55 PASS](https://github.com/funfordima/kids-books/issues/55#issuecomment-5400660482) - Done for the Step 9 branch; sanitized Docker gates and real Chromium integration evidence were recorded on the subtask.
- CodeReviewer: [#56 APPROVE](https://github.com/funfordima/kids-books/issues/56#issuecomment-5406944617) - Done for `e4ed31e` after render-lease fencing and non-root runtime hardening.
- WikiCurator: [#57](https://github.com/funfordima/kids-books/issues/57) - this wiki revision records the Step 9 architecture and progress state.
- Dependency security: [#86](https://github.com/funfordima/kids-books/issues/86) tracks the current production audit finding through Prisma -> `@prisma/config` -> `deepmerge-ts`; npm reports no safe forward fix at this time.

The merged scope contains authenticated PDF export/download APIs, Step 8 entitlement enforcement, ready-book snapshot validation, deterministic content/layout versions, private export metadata, duplicate-render avoidance, render-lease-fenced stale pending and failed retry recovery, escaped semantic print HTML, owner/book-scoped image asset loading, PNG/JPEG/WebP dimension bounds, hardened Puppeteer/Chromium rendering, render concurrency limiting, private signed downloads, pinned non-root PDF runtime Dockerfile, `.dockerignore` secret protection, fake/local tests, and opt-in real Chromium PDF inspection tests. It does not contain public-template publication, reader redesign, public sharing, deployment, production S3 adapter wiring, or changes to AI generation.

## Step 10 - Privacy-Safe Globally Unique Public Templates

**Integrated on 2026-08-25:** [PR #87](https://github.com/funfordima/kids-books/pull/87) merged into `development` at [`f131ef3`](https://github.com/funfordima/kids-books/commit/f131ef3a59ab19c8a701ffedaf77a8f91c135b29). Exact reviewed head: [`4da9ea2`](https://github.com/funfordima/kids-books/commit/4da9ea2883287e51e0a1391528de3aa7bc73ed8a).

- Parent story: [#10](https://github.com/funfordima/kids-books/issues/10).
- Developer: [#58](https://github.com/funfordima/kids-books/issues/58) - Done after template publication implementation and reviewer-requested hardening.
- Tester: [#59 PASS](https://github.com/funfordima/kids-books/issues/59#issuecomment-5408840217) - Done for `4da9ea2`; root lint/typecheck/build gates passed, targeted backend template tests passed 21 tests, and the known #86 production audit finding remained three high and zero critical.
- CodeReviewer: [#60 APPROVE evidence](https://github.com/funfordima/kids-books/issues/60#issuecomment-5408877377) - Done for `4da9ea2`; GitHub refused formal PR approval because the available authenticated account authored the PR, so approval evidence was recorded on the role subtask and PR comment.
- WikiCurator: [#61](https://github.com/funfordima/kids-books/issues/61) - this wiki revision records the Step 10 architecture, decisions, and phase progress.
- Dependency security: [#86](https://github.com/funfordima/kids-books/issues/86) continues to track the Prisma -> `@prisma/config` -> `deepmerge-ts` production audit finding; Step 10 did not introduce a safe forward remediation.

The merged scope contains versioned template publication contracts, deterministic generalization and privacy scanning, moderation-before-publication, canonical metadata fingerprinting, semantic signature/threshold scanning at `0.90`, conservative accept/duplicate/review/hold decisions, transaction-locked final catalog rechecks, source/version idempotency, sanitized immutable audits, public template read endpoints, and admin-only disable behavior. It does not contain frontend expansion, manual review UI, recommendation/ranking, provider/model changes beyond existing ports, vector database infrastructure, billing/PDF changes, production deployment, or any parent/admin bypass for failed safety checks.

## Gap Story #89 - Google Sign-In And Parent Session

**Integrated on 2026-12-20:** [PR #109](https://github.com/funfordima/kids-books/pull/109) merged into `development` at [`fa78e9b`](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b). Exact reviewed head: [`c13c647`](https://github.com/funfordima/kids-books/commit/c13c6476f415e65a2d03cd4aa0e4aa2dceab3497).

- Parent story: [#89](https://github.com/funfordima/kids-books/issues/89).
- Developer: [#93](https://github.com/funfordima/kids-books/issues/93).
- Tester: [#94 PASS](https://github.com/funfordima/kids-books/issues/94#issuecomment-7883461137) - root gates passed; backend coverage was 83.29% lines and 72.24% branches.
- CodeReviewer: [#95 APPROVE](https://github.com/funfordima/kids-books/issues/95#issuecomment-7883493911) - no blocking findings.
- WikiCurator: [#96](https://github.com/funfordima/kids-books/issues/96) - this wiki revision.

Not verified: real Google credentials, real Stripe, and a server PostgreSQL.

Open follow-ups, none resolved:

- Startup accepts the public `AUTH_SESSION_SECRET` placeholder; must be fixed before any deployment ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243)).
- No server-side session revocation; product decision pending.
- Verified-email linking must be revisited before accounts without a Google subject can exist.
- Auth hardening: no PKCE or OIDC nonce, no `__Host-` cookie prefix, no rate limit on `/auth/*`, no `Cache-Control: no-store` on `/auth/session`.
- A returning parent whose new email belongs to another account cannot sign in, and sign-in failures log no diagnostic cause.
- Billing, pre-existing and now reachable: checkout-session verification does not return 404 to a non-owner, and a Stripe 401 passes through so `/billing/success` asks a signed-in parent to sign in.
- Root `npx tsc --noEmit` reports 7 `ProcessEnv` errors that already existed on `development`; it is not one of the gate commands.

## Gap Story #90 - Book Persistence, Owned Reads And Job Status

**Integrated on 2026-12-20:** [PR #111](https://github.com/funfordima/kids-books/pull/111) merged into `development` at [`3c2d9a6`](https://github.com/funfordima/kids-books/commit/3c2d9a6e26ad97793aa4d374e699913d47b41a2e). Exact reviewed head: [`038726e`](https://github.com/funfordima/kids-books/commit/038726ee940701e0b3fedc0a64aa7527e4ad7dc5).

- Parent story: [#90](https://github.com/funfordima/kids-books/issues/90).
- Developer: [#97](https://github.com/funfordima/kids-books/issues/97).
- Tester: [#98 PASS](https://github.com/funfordima/kids-books/issues/98#issuecomment-7885692819) - AC-1 to AC-7 pass, checked against PostgreSQL 16 and Redis 8; backend coverage was 84.83% lines and 74.67% branches.
- CodeReviewer: [#99 APPROVE](https://github.com/funfordima/kids-books/issues/99#issuecomment-7885720107) - no blocking findings.
- WikiCurator: [#100](https://github.com/funfordima/kids-books/issues/100) - this wiki revision.

The merged scope stores and queues book requests (`POST /books`), adds owned library, detail and job-status reads, and a fail-fast book queue. It does not run a worker, so books stay `queued`, and adds no reader UI, deletion, retry or pagination.

Open follow-ups, none resolved:

- `ACTIVE` subscriber with a past `trialEndsAt` getting 403: fixed by P0 story [#115](https://github.com/funfordima/kids-books/issues/115), see below.
- Redis passwords with special characters fail.
- No generation limit on `POST /books`.
- For #91: skip `FAILED` books, move `Job.status` and `Book.status`, moderate the stored config.
- Also track: library pagination, name retention, a null byte returning 503, and 22 production `npm audit` findings reported by the Tester (not introduced by this story).

## Gap Story #91 - Generation Worker And Private Storage

**Integrated on 2026-12-20** into `development` in three slices: [PR #112](https://github.com/funfordima/kids-books/pull/112) at [`76ebd83`](https://github.com/funfordima/kids-books/commit/76ebd830fa6d63fe2ec2990d9d0051ff9a0f1a34), [PR #113](https://github.com/funfordima/kids-books/pull/113) at [`b13cb6f`](https://github.com/funfordima/kids-books/commit/b13cb6fb48904f411014b58a54eb2686a7753435) and [PR #114](https://github.com/funfordima/kids-books/pull/114) at [`ed66cfd`](https://github.com/funfordima/kids-books/commit/ed66cfdc39d2bfa07287af0524fe165e85c9b66e).

- Parent story: [#91](https://github.com/funfordima/kids-books/issues/91).
- Developer: [#101](https://github.com/funfordima/kids-books/issues/101).
- Tester: [#102](https://github.com/funfordima/kids-books/issues/102) - PASS per slice ([1](https://github.com/funfordima/kids-books/issues/102#issuecomment-7886117149), [2](https://github.com/funfordima/kids-books/issues/102#issuecomment-7889679213), [3](https://github.com/funfordima/kids-books/issues/102#issuecomment-7890856106)).
- CodeReviewer: [#103](https://github.com/funfordima/kids-books/issues/103) - APPROVE per slice for the same heads.
- WikiCurator: [#104](https://github.com/funfordima/kids-books/issues/104) - this wiki revision.

At the final head the root gates passed; backend coverage was 84.82% lines and 77.75% branches. Real providers, AWS S3, Google sign-in and a deployment were not verified. Open items are listed in [[Architecture]].

## P0 Bug #115 - Entitlement Bounds After Trial

**Integrated on 2026-12-21:** [PR #120](https://github.com/funfordima/kids-books/pull/120) merged into `development` at [`4d8b30d`](https://github.com/funfordima/kids-books/commit/4d8b30da77b75b423e7e0c3b1978e390d7526f01).

- Parent story: [#115](https://github.com/funfordima/kids-books/issues/115). Developer: [#116](https://github.com/funfordima/kids-books/issues/116).
- Tester: [#117 PASS](https://github.com/funfordima/kids-books/issues/117#issuecomment-7906125653).
- CodeReviewer: [#118](https://github.com/funfordima/kids-books/issues/118#issuecomment-7906175412).
- WikiCurator: [#119](https://github.com/funfordima/kids-books/issues/119) - this wiki revision.

`TRIALING` is bounded by the trial end and `ACTIVE` by the period end read from Stripe subscription items; a missing bound fails closed. Details: [[Architecture]]. An operator must run the billing backfill ([[Setup And Access]]).

Open follow-ups, none resolved and no GitHub issues filed yet:

- The backfill's 200-row cap can be starved by unfixable rows.
- The backfill CLI exits silently on a bootstrap failure such as a missing `DATABASE_URL`.
- Owner decisions still unconfirmed (assumptions in #115): no grace period, strict `<` boundary, fail closed on a missing bound, latest end among several items, backfill instead of reconcile-on-read.

## Gap Story #92 - Web Reader, Library And PDF Download

**Integrated on 2026-12-21:** [PR #121](https://github.com/funfordima/kids-books/pull/121) merged into `development` at [`b0d3668`](https://github.com/funfordima/kids-books/commit/b0d3668bc4057e295713e813b8bc07209b5bb1b4). Exact reviewed head: [`e26d7e5`](https://github.com/funfordima/kids-books/commit/e26d7e51a628207e85282a577bf41f3afa6df3f7).

- Parent story: [#92](https://github.com/funfordima/kids-books/issues/92). Developer: [#105](https://github.com/funfordima/kids-books/issues/105).
- Tester: [#106 PASS](https://github.com/funfordima/kids-books/issues/106#issuecomment-7913141034) after an earlier FAIL on `ae7ae4e` (library link name, focus after download, recovery announcement); root gates passed, frontend 112 tests and 94.7% lines.
- CodeReviewer: [#107 APPROVE](https://github.com/funfordima/kids-books/issues/107#issuecomment-7913210517) with three non-blocking warnings.
- WikiCurator: [#108](https://github.com/funfordima/kids-books/issues/108) - this wiki revision.

Frontend only. Details, defaults and warnings: [[Architecture]] and [[Decision Log]]. Not verified: real Google, OpenAI and S3, other browsers, a screen reader, and the stall limit and 70 s timeout in real time.

## Remaining Gap Stories And Release Dependencies

Done: #89, #90, #91, #115 and #92.

| Story | Scope | State at this revision |
|---|---|---|
| [#11](https://github.com/funfordima/kids-books/issues/11) | Step 11 packaging | Open; its prerequisite #92 is integrated; has the session-secret precondition |
| [#12](https://github.com/funfordima/kids-books/issues/12) | Step 12 QA gates | Depends on #11 |

Pre-release list, all still open: replace the public `AUTH_SESSION_SECRET` placeholder check; run the billing backfill; decide image moderation and name retention; keep or pin BullMQ 6.9.0; verify real OpenAI, S3 and Google; the #86 audit finding and the Reviewer warnings above.

## Next Update Trigger

Update this page after integration of Step 11, a material architecture/governance change, or any further dependency-security decision.
