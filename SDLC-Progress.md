# SDLC Progress

The [GitHub Projects board](https://github.com/users/funfordima/projects/2) remains authoritative for live status. This page records durable integrated milestones and dependencies only.

## Step 1 — monorepo bootstrap

**Integrated:** [PR #13](https://github.com/funfordima/kids-books/pull/13) merged into `development` at [`08c7bc8d`](https://github.com/funfordima/kids-books/commit/08c7bc8d0eaed658356442f37c9a70f8aced2028). Parent [#1](https://github.com/funfordima/kids-books/issues/1) and its role work are Done on the board.

## Step 2 — local PostgreSQL, Redis, and MinIO

**Integrated on 2026-08-04:** [PR #71](https://github.com/funfordima/kids-books/pull/71) merged into `development` at [`56031d17`](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f). Exact implementation head: [`d923a476`](https://github.com/funfordima/kids-books/commit/d923a476cd7f223062bd5ddff95886e3b9250b95).

- Parent story: [#2](https://github.com/funfordima/kids-books/issues/2).
- Developer: [#26](https://github.com/funfordima/kids-books/issues/26) — Done.
- Tester: [#27 exact-head PASS](https://github.com/funfordima/kids-books/issues/27#issuecomment-5171040970) — Done.
- CodeReviewer: [#28 APPROVE](https://github.com/funfordima/kids-books/issues/28#issuecomment-5175172969) — Done.
- WikiCurator: [#29](https://github.com/funfordima/kids-books/issues/29) — this wiki revision records the required durable context; consult the board for live status.

The merged scope contains exactly the local PostgreSQL, Redis, and MinIO dependencies, their safe local configuration, health checks, direct smoke workflow, named-volume persistence, lifecycle, and diagnostics. It does not contain Prisma, BullMQ, backend domain modules, workers, or other Steps 3+ implementation.

Three inherited high production audit findings remain unresolved through Next.js/PostCSS/Sharp. Their supported upstream remediation is postponed to [#70](https://github.com/funfordima/kids-books/issues/70), which remains Todo. This does not constitute remediation, production risk acceptance, or a production-safety claim.

## Step 3 — backend boundary foundation

**Active, not yet integrated:** [Parent story #3](https://github.com/funfordima/kids-books/issues/3) is in progress on draft [PR #77](https://github.com/funfordima/kids-books/pull/77). Latest reviewed candidate: [`aa6857c0`](https://github.com/funfordima/kids-books/commit/aa6857c0fc04a52461c444adb06dfa48dd30e757).

- Developer: [#30](https://github.com/funfordima/kids-books/issues/30) — Done after review-fix commit `aa6857c0`.
- Tester: [#31 PASS](https://github.com/funfordima/kids-books/issues/31) — Done for `aa6857c0`; coverage exceeded the 65% line and branch threshold.
- CodeReviewer: [#32 APPROVE](https://github.com/funfordima/kids-books/issues/32) — Done for `aa6857c0`.
- WikiCurator: [#33](https://github.com/funfordima/kids-books/issues/33) — this wiki revision records the required durable context.

The candidate scope is typed NestJS backend boundaries only: auth readiness/config/session contracts, fail-closed protected users/books/templates/jobs controllers, DTO/identifier validation, and explicit deferred-operation errors for later persistence/queue behavior. It does not include Prisma, BullMQ workers, OpenAI, Stripe, storage clients, frontend UI, real Google OAuth integration, provider calls, secrets, PII, or child data.

The board and PR remain authoritative for final Step 3 completion and integration. This wiki entry records durable architecture and evidence after Tester PASS and CodeReviewer APPROVE; it does not merge or release Step 3.

## Prior Step 3 eligibility note

Step 2's infrastructure dependency is integrated, so Step 3 may be selected and refined under the repository workflow. This records dependency eligibility only: it does not claim that Step 3 has started or completed. The Orchestrator and board determine the next active work item.

## Next update trigger

Update this page after the next integrated feature, a material architecture/governance change, or supported remediation of [#70](https://github.com/funfordima/kids-books/issues/70).
