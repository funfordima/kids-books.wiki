# Decision Log

## 2026-12-21 - Web Reader, Library And PDF Download Defaults

**Assumptions (working defaults implemented in [#92](https://github.com/funfordima/kids-books/issues/92), not confirmed by the owner):**

- The reader polls every 3 s, paused while the tab is hidden.
- Polling stops after a 10-minute stall limit, overridable through `NEXT_PUBLIC_BOOK_STALL_LIMIT_MS`.
- A failed book still shows the pages that exist, under a notice.
- The library has no pagination.
- A lapsed subscriber (403) sees a notice with a link to pricing.
- The downloaded PDF filename comes from the book title.

**Decision with a deviation:** there is no plain download link fallback. The signed URL is never shown or stored (AC-8 over the assumed default); the parent chooses Download PDF again to get a fresh link.

**Decision (tooling):** jsdom, Testing Library and axe-core are added as pinned dev dependencies, and `react`/`react-dom` 19.2.4 are pinned at the root so tests and the app share one React (the root had hoisted React 18 for Prisma Studio).

**Not verified:** real Google, OpenAI and S3; Firefox and Safari; a screen reader; the 10-minute stall and 70 s timeout in real time.

**Reviewer warnings (non-blocking, open):** `http:` URLs are accepted for download; signed image URLs appear in server-rendered HTML; two effects use `eslint-disable` for exhaustive-deps.

**Sources:** [#92](https://github.com/funfordima/kids-books/issues/92), [PR #121](https://github.com/funfordima/kids-books/pull/121), [Tester PASS](https://github.com/funfordima/kids-books/issues/106#issuecomment-7913141034), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/107#issuecomment-7913210517).

## 2026-12-21 - Bound Entitlement By Paid Period, Fail Closed

**Assumptions (working defaults implemented in [#115](https://github.com/funfordima/kids-books/issues/115), not confirmed by the owner):**

- `TRIALING` is bounded by the trial end and `ACTIVE` by the current period end read from the Stripe subscription items; `trial_end` is never used for `ACTIVE`.
- A missing bound is refused, never open-ended.
- No grace period; access ends strictly at the bound (`<`).
- With several items the latest period end is used.
- Existing rows without a period end are fixed by an operator backfill, not reconcile-on-read.

**Rationale:** a stale `trial_end` made paying subscribers get 403 after the trial; failing closed avoids unlimited access, at the cost of brief refusals if a renewal webhook is late.

**Sources:** [#115](https://github.com/funfordima/kids-books/issues/115), [PR #120](https://github.com/funfordima/kids-books/pull/120), [Tester PASS](https://github.com/funfordima/kids-books/issues/117#issuecomment-7906125653), [CodeReviewer](https://github.com/funfordima/kids-books/issues/118#issuecomment-7906175412).

## 2026-12-20 - Limit Each Subscriber To 10 Books Per Month

**Owner decision:** each subscriber is limited to 10 books per month. Nothing else in this entry is an owner decision.

**Assumptions (working defaults implemented in #91, not confirmed by the owner):**

- The month is the calendar month in UTC, not the billing period.
- Every accepted request counts, including books that later fail and archived books. Requests that never reached the queue do not count.
- Trial subscribers have the same limit.
- The rejection is HTTP 429 `BOOK_MONTHLY_LIMIT_REACHED`, and the wizard shows when the limit resets.

**Sources:** [story #91](https://github.com/funfordima/kids-books/issues/91), [PR #112](https://github.com/funfordima/kids-books/pull/112), [merge commit](https://github.com/funfordima/kids-books/commit/76ebd830fa6d63fe2ec2990d9d0051ff9a0f1a34), [Tester PASS](https://github.com/funfordima/kids-books/issues/102#issuecomment-7886117149).

## 2026-12-20 - Run Generation In A Separate Worker With Private Object Storage

**Decision:** A separate process consumes the queues; images and PDFs share one private S3-compatible bucket; only bucket and key are stored and access is by short-lived signed URL. Deterministic fake providers are available locally and refused with `NODE_ENV=production`.

**Defaults (assumptions):** a permanently failed image fails the whole book; images are moderated at prompt level only; a book with no progress for 30 minutes is failed; image timeout is 120 s; retries back off from 1 s.

**Consequences:** OpenAI SDK retries are off, so the queue is the only retry layer. The worker settles queued books whose job was exhausted or lost.

**Sources:** [story #91](https://github.com/funfordima/kids-books/issues/91), [PR #113](https://github.com/funfordima/kids-books/pull/113), [merge commit](https://github.com/funfordima/kids-books/commit/b13cb6fb48904f411014b58a54eb2686a7753435), [Tester PASS](https://github.com/funfordima/kids-books/issues/102#issuecomment-7889679213).

## 2026-12-20 - Upgrade BullMQ To 6.9.0

**Decision:** BullMQ moved from 6.0.11 to 6.9.0.

**Rationale:** On 6.0.11, refusing Redis connections for 10 s or more left a running worker consuming nothing until restarted. The upstream fix first shipped in 6.3.3.

**Open:** 6.9.0 was published one day before adoption. Before release, keep it deliberately or pin an older release with the fix and rerun the outage tests.

**Sources:** [PR #113](https://github.com/funfordima/kids-books/pull/113), [CodeReviewer evidence](https://github.com/funfordima/kids-books/issues/103).

## 2026-12-20 - Request Square Images So Full Books Fit The PDF Limit

**Decision:** The image adapter requests `1024x1024`, and a recorded image that cannot be read fails the export instead of being replaced.

**Rationale:** 12- and 16-page books with 1536x1024 textured images exceeded the 50 MiB PDF limit.

**Open:** Headroom is about 2 MB in the worst case and real provider output is unverified. Any change of image size, format or provider needs the size check repeated.

**Sources:** [PR #114](https://github.com/funfordima/kids-books/pull/114), [merge commit](https://github.com/funfordima/kids-books/commit/ed66cfdc39d2bfa07287af0524fe165e85c9b66e), [Tester PASS](https://github.com/funfordima/kids-books/issues/102#issuecomment-7890856106).

## 2026-12-20 - Store Book Requests First And Fail Fast When The Queue Is Unavailable

**Decision:** `POST /books` stores the book and job, then enqueues with a 3-second deadline. A failed enqueue marks both failed and returns 503. Without `REDIS_URL` nothing is stored. Queue payloads carry identifiers only; the wizard config, including names, stays in `Book.config`.

**Consequences:** A request is never held while Redis reconnects, and a book is not shown as queued without a job. A stalled Redis can still accept a job late, so the worker must skip `FAILED` books.

**Open:** No retention or deletion rule for stored names. (The missing generation limit was closed by the 10-per-month entry above.)

**Sources:** [story #90](https://github.com/funfordima/kids-books/issues/90), [PR #111](https://github.com/funfordima/kids-books/pull/111), [merge commit](https://github.com/funfordima/kids-books/commit/3c2d9a6e26ad97793aa4d374e699913d47b41a2e), [Tester PASS](https://github.com/funfordima/kids-books/issues/98#issuecomment-7885692819), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/99#issuecomment-7885720107), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Serve Book Status From Stored State Behind Entitlement

**Decision:** Library, detail and job status read only the database, through one stored-to-public status mapping. The library list and book detail require entitlement; job status requires ownership only. Foreign, unknown and malformed ids return the same 404.

**Consequences:** The worker must update `Job.status` and `Book.status`. The pre-existing billing defect (an `ACTIVE` subscriber with a past `trialEndsAt` is refused) now also blocks reading books; no GitHub issue is filed for it yet.

**Sources:** [story #90](https://github.com/funfordima/kids-books/issues/90), [PR #111](https://github.com/funfordima/kids-books/pull/111), [merge commit](https://github.com/funfordima/kids-books/commit/3c2d9a6e26ad97793aa4d374e699913d47b41a2e), [Tester PASS](https://github.com/funfordima/kids-books/issues/98#issuecomment-7885692819), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/99#issuecomment-7885720107), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Use A 7-Day Stateless Session Without Server-Side Revocation

**Decision:** Parent sessions are signed, stateless cookies that last 7 days. There is no server-side revocation.

**Consequences:** Sign-out clears the browser cookie, but a copied cookie stays valid until it expires. A role change also waits for expiry. Rotating `AUTH_SESSION_SECRET` is the only way to end sessions early, and it ends all of them.

**Open:** Whether server-side revocation is needed is still a product decision.

**Sources:** [story #89](https://github.com/funfordima/kids-books/issues/89), [PR #109](https://github.com/funfordima/kids-books/pull/109), [merge commit](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b), [Tester PASS](https://github.com/funfordima/kids-books/issues/94#issuecomment-7883461137), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/95#issuecomment-7883493911), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Link Accounts By Verified Email Only When No Google Subject Exists

**Decision:** Parents are matched by Google subject first. An existing account with the same verified email is linked only if it has no Google subject; an account bound to another subject is never re-bound.

**Open:** Revisit before any seeded, imported, or admin account without a subject can exist. Google is authoritative for an address only for `@gmail.com` or hosted-domain accounts, so a verified flag can be stale for other domains. The review found this latent today because sign-in is the only code that creates users and it always sets a subject.

**Sources:** [story #89](https://github.com/funfordima/kids-books/issues/89), [PR #109](https://github.com/funfordima/kids-books/pull/109), [merge commit](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b), [Tester PASS](https://github.com/funfordima/kids-books/issues/94#issuecomment-7883461137), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/95#issuecomment-7883493911), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Restrict State-Changing Requests And CORS To The Frontend Origin

**Decision:** Credentialed CORS allows `APP_ORIGIN` only, and state-changing requests must carry `Origin: APP_ORIGIN`. The signed Stripe webhook at `/billing/webhook` is exempt.

**Rationale:** Cookie authentication needs protection against cross-site requests. The webhook is a server-to-server call authenticated by its Stripe signature instead of a cookie.

**Sources:** [story #89](https://github.com/funfordima/kids-books/issues/89), [PR #109](https://github.com/funfordima/kids-books/pull/109), [merge commit](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b), [Tester PASS](https://github.com/funfordima/kids-books/issues/94#issuecomment-7883461137), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/95#issuecomment-7883493911), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Assume One Public Origin Through A Reverse Proxy For #11

**Decision:** #11 is to serve the frontend and API from one public origin through a reverse proxy, keeping the session cookie host-only.

**Rationale:** The cookie must reach both the API and the Next.js server. A host-only cookie does not do that across separate production hosts.

**Open:** Not implemented. The #11 story text does not yet describe the proxy.

**Sources:** [story #11](https://github.com/funfordima/kids-books/issues/11), [story #89](https://github.com/funfordima/kids-books/issues/89), [PR #109](https://github.com/funfordima/kids-books/pull/109), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-12-20 - Add Gap Stories #89-#92 Ahead Of Steps 11 And 12

**Decision:** Sign-in ([#89](https://github.com/funfordima/kids-books/issues/89)), book persistence and status API ([#90](https://github.com/funfordima/kids-books/issues/90)), generation worker and private storage ([#91](https://github.com/funfordima/kids-books/issues/91)), and web reader, library, and PDF download ([#92](https://github.com/funfordima/kids-books/issues/92)) were added as stories. They are to be integrated in that order before [#11](https://github.com/funfordima/kids-books/issues/11), and #12 depends on #11.

**Rationale:** At `f131ef3` the Step 1-10 boundaries did not form a working product: nothing authenticated a parent, books and job status were deferred, no worker ran, and the built API did not start. #11 could not pass its health and smoke criteria.

**Sources:** [#11 blocked report](https://github.com/funfordima/kids-books/issues/11#issuecomment-7882931590) and [dependency order](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883108699).

## 2026-08-25 - Keep Public Template Publication System-Owned And Fail-Closed

**Decision:** Step 10 publishes public templates only through the backend `template-publication-v1` system workflow. Candidates must pass schema validation, deterministic privacy scanning, moderation, fingerprint uniqueness, semantic uniqueness below `0.90`, and final transaction-scoped catalog rechecks before any public template is created. Parents cannot invoke publication or override public fields, and admins can disable accepted templates but cannot force-publish failed candidates.

**Rationale:** Parent-authored ideas can improve the catalog only if personalized details never leak and uncertain duplicate/safety cases stay private. A single backend-owned pipeline keeps publication policy deterministic, auditable, and independent from client-controlled flags or thresholds.

**Sources:** [story #10](https://github.com/funfordima/kids-books/issues/10), [PR #87](https://github.com/funfordima/kids-books/pull/87), [reviewed head](https://github.com/funfordima/kids-books/commit/4da9ea2883287e51e0a1391528de3aa7bc73ed8a), [merge commit](https://github.com/funfordima/kids-books/commit/f131ef3a59ab19c8a701ffedaf77a8f91c135b29), [Tester PASS](https://github.com/funfordima/kids-books/issues/59#issuecomment-5408840217), [Reviewer evidence](https://github.com/funfordima/kids-books/issues/60#issuecomment-5408877377), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-08-25 - Version Template Publication Fingerprints, Semantics, And Audits

**Decision:** Step 10 records `pipelineVersion=template-publication-v1`, `fingerprintVersion=v1`, semantic version/model/threshold, moderation version, and sanitized reason codes in immutable publication audits. Accepted publication is fenced by a unique source-book/pipeline decision claim plus a transaction-scoped PostgreSQL advisory lock for final idempotency and catalog-readiness checks.

**Rationale:** Future algorithm, model, or threshold changes must be traceable and cannot silently mix catalog versions. Versioned audit metadata lets future contributors explain why a candidate was accepted, rejected, or held without storing source prose, names, raw vectors, prompts, provider responses, or child/family details.

**Sources:** [story #10](https://github.com/funfordima/kids-books/issues/10), [PR #87](https://github.com/funfordima/kids-books/pull/87), [template migration](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/migrations/20260825090000_template_publication/migration.sql), [template source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/templates), and [integration evidence](https://github.com/funfordima/kids-books/issues/10#issuecomment-5408933984).

## 2026-08-25 - Fence PDF Export Retries With Render Leases

**Decision:** Step 9 PDF export claims now carry a per-render UUID lease. Failed and stale pending retries must acquire work through conditional status/time/lease updates; READY and FAILED transitions require the current lease, and uploaded object keys include the lease so a late stale worker cannot overwrite another worker's completed PDF bytes or checksum.

**Rationale:** Stale retry recovery is necessary for crash-left `PENDING` rows, but it must not let old and new renderers clobber each other. Lease fencing keeps retries safe across backend processes and preserves the private export metadata contract.

**Sources:** [story #9](https://github.com/funfordima/kids-books/issues/9), [PR #85](https://github.com/funfordima/kids-books/pull/85), [CodeReviewer #56](https://github.com/funfordima/kids-books/issues/56), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-08-25 - Track Prisma Deepmerge Audit Finding Separately

**Decision:** Step 9 records the current production audit finding through Prisma -> `@prisma/config` -> `deepmerge-ts` in [tracker #86](https://github.com/funfordima/kids-books/issues/86) instead of applying npm's unsafe suggested remediation.

**Rationale:** `npm audit --omit=dev --json` reports three high and zero critical findings, while npm's fix path is a semver-major downgrade to Prisma 6.12.0 from the current Prisma 7.9.1 line. Downgrading the ORM to clear a transitive advisory would create higher implementation and compatibility risk than tracking the upstream remediation.

**Sources:** [tracker #86](https://github.com/funfordima/kids-books/issues/86), [PR #85](https://github.com/funfordima/kids-books/pull/85), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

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
