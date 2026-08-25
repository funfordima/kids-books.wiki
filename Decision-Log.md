# Decision Log

## 2026-08-25 - Fence PDF Export Retries With Render Leases

**Decision:** Step 9 PDF export claims now carry a per-render UUID lease. Failed and stale pending retries must acquire work through conditional status/time/lease updates; READY and FAILED transitions require the current lease, and uploaded object keys include the lease so a late stale worker cannot overwrite another worker's completed PDF bytes or checksum.

**Rationale:** Stale retry recovery is necessary for crash-left `PENDING` rows, but it must not let old and new renderers clobber each other. Lease fencing keeps retries safe across backend processes and preserves the private export metadata contract.

**Sources:** [story #9](https://github.com/funfordima/kids-books/issues/9), [PR #85](https://github.com/funfordima/kids-books/pull/85), [CodeReviewer #56](https://github.com/funfordima/kids-books/issues/56), and [project state](https://github.com/funfordima/kids-books/blob/feature/9-pdf-export/docs/PROJECT_STATE.md).

## 2026-08-25 - Track Prisma Deepmerge Audit Finding Separately

**Decision:** Step 9 records the current production audit finding through Prisma -> `@prisma/config` -> `deepmerge-ts` in [tracker #86](https://github.com/funfordima/kids-books/issues/86) instead of applying npm's unsafe suggested remediation.

**Rationale:** `npm audit --omit=dev --json` reports three high and zero critical findings, while npm's fix path is a semver-major downgrade to Prisma 6.12.0 from the current Prisma 7.9.1 line. Downgrading the ORM to clear a transitive advisory would create higher implementation and compatibility risk than tracking the upstream remediation.

**Sources:** [tracker #86](https://github.com/funfordima/kids-books/issues/86), [PR #85](https://github.com/funfordima/kids-books/pull/85), and [project state](https://github.com/funfordima/kids-books/blob/feature/9-pdf-export/docs/PROJECT_STATE.md).

## 2026-08-12 - Use Configurable Current OpenAI Defaults

**Decision:** Step 6 supersedes fixed GPT-4o/DALL-E 3 planning assumptions and the stale Step 6 issue literals `gpt-5.6-terra` / `gpt-image-2`. Runtime behavior flows through typed provider ports and server-only environment config. Current defaults are `OPENAI_TEXT_MODEL=gpt-5.1`, `OPENAI_IMAGE_MODEL=gpt-image-1`, and `OPENAI_MODERATION_MODEL=omni-moderation-latest`.

**Rationale:** A current official-docs check did not confirm `gpt-5.6-terra` or `gpt-image-2` as available API model names, while the implementation must avoid hard-coded deprecated provider choices. Keeping model IDs configurable protects the domain layer and lets tests mock all provider calls without live spend.

**Sources:** [story #6](https://github.com/funfordima/kids-books/issues/6), [PR #81](https://github.com/funfordima/kids-books/pull/81), [AI provider decision](https://github.com/funfordima/kids-books/blob/development/docs/AI_PROVIDER_DECISION.md), [reviewed head](https://github.com/funfordima/kids-books/commit/58505cd4f2325373bcc7968150f25e948be3c3ed), [Tester PASS](https://github.com/funfordima/kids-books/issues/43#issuecomment-5264371644), and [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/44#issuecomment-5264375473).

## 2026-08-11 - Keep Generation Queues Provider-Independent

**Decision:** Step 5 adds BullMQ book and picture generation queues, deterministic idempotency keys, retry/retention policy, typed progress/error lifecycle events, and injectable processor ports without adding OpenAI, DALL-E, storage upload, prompt construction, HTTP generation endpoints, or direct Prisma job persistence.

**Rationale:** Queue reliability must be testable before provider calls exist. Keeping payloads identifier-only protects child/family privacy and gives Step 6 a narrow, replaceable processor boundary instead of coupling provider behavior directly to enqueue/worker infrastructure.

**Sources:** [story #5](https://github.com/funfordima/kids-books/issues/5), [PR #80](https://github.com/funfordima/kids-books/pull/80), [reviewed head](https://github.com/funfordima/kids-books/commit/692d49b6fa9fcf39aa1ce7116707f38412da22ba), [Tester PASS](https://github.com/funfordima/kids-books/issues/39#issuecomment-5259962691), and [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/40#issuecomment-5259964918).

## 2026-08-10 - Use Per-Book Thumbs Up/Down Ratings

**Decision:** Step 4 ratings are limited to `THUMBS_UP` and `THUMBS_DOWN`, tied to a required parent user and required book, with unique `(userId, bookId)`.

**Rationale:** Parent story #4 explicitly chose the documented thumbs up/down feedback outcome and rejected invented 1-5 scores, comments, template-only ratings, or optional book links.

**Sources:** [story #4](https://github.com/funfordima/kids-books/issues/4), [PR #79](https://github.com/funfordima/kids-books/pull/79), [fix commit](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a), and [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/36#issuecomment-5235824025).

## 2026-08-10 - Require Concrete Ownership Paths

**Decision:** Characters require a book, pictures require a page, and ratings require a book. Shared/public templates may be set-null where appropriate, but parent-owned generated content cascades through user/book ownership.

**Rationale:** The schema must prevent records that pass database constraints while violating the privacy and ownership model.

**Sources:** [story #4](https://github.com/funfordima/kids-books/issues/4), [schema](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/schema.prisma), and [migration](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/migrations/20260809121500_core_entities/migration.sql).

## 2026-08-10 - Orchestrator Must Discover Real Board State

**Decision:** Orchestrator now must resolve the repository-approved `gh` executable, preflight GitHub access, read actual Project fields/status options, verify parent/subtask/PR board presence, and report real board-state mappings before implementation or PR handoff.

**Rationale:** Step 4 recovery found that workflow documentation used conceptual statuses that did not exist on the physical Project board. Future agents must use real board options and fail closed when project/status/role evidence cannot be verified.

**Sources:** [PR #79](https://github.com/funfordima/kids-books/pull/79), [Agent workflow docs](https://github.com/funfordima/kids-books/blob/development/docs/AGENT_SYSTEM_OPERATING_MODEL.md), and [Orchestrator agent](https://github.com/funfordima/kids-books/blob/development/.github/agents/orchestrator.agent.md).

## 2026-08-10 - Remediate Next.js Transitive Audit Findings

**Decision:** Step 4 upgraded Next.js and `eslint-config-next` to 16.3.0 after npm audit reported a supported remediation path. Full `npm audit` reported zero vulnerabilities for the integrated candidate.

**Sources:** [PR #79](https://github.com/funfordima/kids-books/pull/79), [Tester PASS](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894), and [tracker #70](https://github.com/funfordima/kids-books/issues/70).
