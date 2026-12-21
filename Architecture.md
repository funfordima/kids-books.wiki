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

## Generation Queue Architecture

Step 5 was integrated through [PR #80](https://github.com/funfordima/kids-books/pull/80) at [`a8b9a52`](https://github.com/funfordima/kids-books/commit/a8b9a52f0c446dec2fefa86b3da4b33dccf69967). Reviewed head [`692d49b`](https://github.com/funfordima/kids-books/commit/692d49b6fa9fcf39aa1ce7116707f38412da22ba) adds the provider-independent BullMQ queue scaffold.

| Area | Decision |
|---|---|
| Queue separation | Book generation and picture generation use separate queue names and typed payload schemas. |
| Payload privacy | Queue payloads carry identifiers, schema version, operation version, and correlation ID only; no prompts, child/family details, provider payloads, binaries, signed URLs, or secrets are enqueued. |
| Idempotency | Job IDs are deterministic from queue type, schema version, operation version, and target ID, without colon characters. Repeated logical operations reuse the same BullMQ job ID; explicit operation-version changes create new IDs. |
| Retry and retention | Jobs use three total attempts, BullMQ exponential backoff with a 1000 ms base, and 86400-second age-based terminal retention for completed and failed jobs. |
| Processor ports | Workers dispatch to injected book/picture processor ports. Processors receive a typed progress context and cannot directly persist state through Prisma in Step 5. |
| Lifecycle boundary | Queue lifecycle events cover queued, active, progress, completed, and failed states with job/target/correlation identifiers, attempts, sanitized errors, and bounded progress percent. |
| Redis lifecycle | Redis config is server-side and validated from `REDIS_URL`; invalid protocol or database path fails closed. Queue resources close through Nest shutdown hooks. |

Step 5 intentionally does not add OpenAI, DALL-E, prompt construction, storage upload, direct Prisma job persistence, HTTP generation endpoints, frontend polling, or production worker deployment. Step 6 supplies the provider-aware generation processors on top of these ports.

## AI Generation Safety Architecture

Step 6 was integrated through [PR #81](https://github.com/funfordima/kids-books/pull/81) at [`9fb7d40`](https://github.com/funfordima/kids-books/commit/9fb7d40e2079b833c0b8bcd9dd65c146d7a6717a). Reviewed head [`58505cd`](https://github.com/funfordima/kids-books/commit/58505cd4f2325373bcc7968150f25e948be3c3ed) adds safe, configurable generation boundaries.

| Area | Decision |
|---|---|
| Provider configuration | OpenAI API key, text model, image model, moderation model, and timeout are server-only environment config. Defaults are currently `gpt-5.1`, `gpt-image-1`, and `omni-moderation-latest`, but domain services depend on ports rather than model literals. |
| Story validation | Book config validation covers age band, story type matrix, educational subtype requirement, page count 8/12/16, bounded personalization, and prompt-injection delimiting. |
| Structured output | Text generation uses a Responses structured-output adapter plus local exact title/page schema validation and ordered page-count checks. |
| Moderation order | Parent free text is moderated before text generation. Generated title, page text, and illustration descriptions are moderated before persistence and picture enqueue. Image prompts are moderated before image provider calls. |
| Persistence and queue | Approved story persistence and picture enqueue are ports. Persistence happens before one idempotent Step 5 picture job per saved page. Queue/persistence failures are retryable and do not claim a book is ready. |
| Image boundary | Picture jobs load approved page/style data, build child-safe no-text prompts, report Step 5 lifecycle progress, and call an image provider port. Production storage/upload remains out of scope. |
| Error safety | Validation, safety, schema, empty/malformed provider output, timeout, 429, 4xx, and unknown provider failures map to stable sanitized error codes and retryability. Raw provider bodies, prompts, keys, PII, and stack traces are not logged or persisted by these boundaries. |

All automated tests use mocks/fakes for provider, persistence, and queue ports. No live paid provider call is required for the Step 6 gate.

## Frontend Product Foundation

Step 7 was integrated through [PR #83](https://github.com/funfordima/kids-books/pull/83) at [`b6c71a9`](https://github.com/funfordima/kids-books/commit/b6c71a96254789bfe6aa1929bb367244a338b1a8). Reviewed head [`3ee5146`](https://github.com/funfordima/kids-books/commit/3ee5146da8932c3d5d025a8346a5236f5d94f2cc) adds the accessible Next.js product foundation.

| Area | Decision |
|---|---|
| Public routes | `/`, `/pricing`, `/templates`, `/login`, and `/auth/callback` are honest App Router boundaries. Pricing does not start Stripe Checkout yet; templates and auth surfaces show backend-driven states. |
| Protected routes | `/dashboard`, `/library`, and `/create` call the backend session boundary and redirect unauthenticated users to `/login` with a normalized same-origin return path. Protected content is not rendered before session success. |
| Frontend backend client | `apps/frontend/src/lib/backend-client.ts` centralizes `NEXT_PUBLIC_API_BASE_URL`, `credentials: "include"`, timeout/cancellation, typed success/error unions, safe status mapping, and schema-safe book submission. |
| Shared wizard contract | `@kids-books/shared` exports Zod contracts for age bands, pronouns, page counts, age/story matrix, educational subtype requirement, settings, illustration styles, book wizard config, and safe return paths. |
| Wizard state | The five-step book wizard stores parent-entered personalization in component memory only, validates through the shared contract, disables duplicate submission, and sends one typed backend request. |
| Honest states | Empty/error/unauthorized/rate-limit/unavailable states use accessible status and error panels. The UI does not fabricate books, call OpenAI/image providers directly, store tokens, or persist child data in browser storage. |
| Scope boundary | Stripe billing, PDF export, public-template publication, live OAuth/session exchange, and production deployment remain later work. |

## Stripe Billing Architecture

Step 8 was integrated through [PR #84](https://github.com/funfordima/kids-books/pull/84) at [`2ec79bc`](https://github.com/funfordima/kids-books/commit/2ec79bcd3af27d208010c8717d19b61df9e8b8bc). Reviewed head [`8ef2ddf`](https://github.com/funfordima/kids-books/commit/8ef2ddf113e7bbcf00929b417f09e6c50d17900d) adds secure subscription synchronization.

| Area | Decision |
|---|---|
| Checkout ownership | The frontend starts checkout only through the backend. The backend validates the configured monthly Stripe Price as active, USD, $9.99, and recurring monthly before creating a hosted subscription checkout session. |
| Trial policy | Trial eligibility is derived server-side from local subscription history. Eligible parents receive one seven-day trial; repeat trials are suppressed. |
| Payment privacy | The app never handles raw card details, CVC, provider secrets, client secrets, raw webhook payloads, or webhook signatures in persistent storage. Checkout remains hosted by Stripe. |
| Webhook verification | The Nest app enables raw request bodies so Stripe webhooks are verified with the raw body, `Stripe-Signature`, and the server-only webhook secret before side effects. |
| Webhook receipts | Verified events are stored by unique Stripe event ID with safe metadata only. Completed duplicates are acknowledged without side effects; failed duplicates return retryable service-unavailable responses. |
| Reconciliation | Subscription lifecycle and invoice events retrieve the current provider Subscription before local entitlement changes. Events older than the local `latestEventCreatedAt` are recorded as ignored with `stale_event` and cannot overwrite newer local state. |
| Entitlement gating | Book creation calls backend billing entitlement checks and fails closed unless the latest local subscription state is active or trialing and unexpired. Frontend success redirects only display backend verification results; redirects do not grant access. Bounds are described in "Entitlement bounds" below. |
| Scope boundary | Refunds, proration, customer portal, multiple plans, production Stripe account or Price creation, deployment, and live payment verification remain later work. |

### Entitlement bounds

Fixed by [#115](https://github.com/funfordima/kids-books/issues/115) ([PR #120](https://github.com/funfordima/kids-books/pull/120), [`4d8b30d`](https://github.com/funfordima/kids-books/commit/4d8b30da77b75b423e7e0c3b1978e390d7526f01)). `BillingService.getEntitlement` is the single decision point for book create, list and read, PDF export, the billing entitlement endpoint and checkout-success verification.

- `TRIALING` is allowed until the trial end (`trial_end`).
- `ACTIVE` is allowed until the current period end. `trial_end` is never used for `ACTIVE` (Stripe keeps it after the trial converts; it caused the 403).
- Sync reads the period from the Stripe subscription items, where the pinned API version provides it, not from the subscription object. With several items the latest end wins; with none the bound is missing.
- A missing bound fails closed: `TRIALING` without a trial end or `ACTIVE` without a period end is refused.
- The comparison is strict `<`: access ends at the bound. There is no grace period, so a late renewal webhook can briefly refuse a paying parent.
- Every other status is refused (`subscription_required`); a past bound gives `subscription_expired`.
- `trialStartedAt` and `trialEndsAt` are still stored and `hasUsedTrial` is unchanged. No schema change.

Rows written before the fix may hold a null `currentPeriodEnd` and stay refused until the backfill runs (see [[Setup And Access]]).

Evidence: Tester [#117 PASS](https://github.com/funfordima/kids-books/issues/117#issuecomment-7906125653), CodeReviewer [#118](https://github.com/funfordima/kids-books/issues/118#issuecomment-7906175412).

## PDF Export Architecture

Step 9 was integrated through [PR #85](https://github.com/funfordima/kids-books/pull/85) at [`aa35e0a`](https://github.com/funfordima/kids-books/commit/aa35e0abd9a6b8502490bcea4cd3eecabfc92129). Reviewed head [`e4ed31e`](https://github.com/funfordima/kids-books/commit/e4ed31ea8c3e018a6a9265829abbecc2b89d183d) adds backend-owned secure PDF export for ready books.

| Area | Decision |
|---|---|
| Access control | Export creation and download both require authenticated parent context and Step 8 entitlement checks. Download requests recheck owner/book/export scope before issuing a signed URL. |
| Snapshot integrity | The backend loads a ready-book snapshot, validates a nonempty contiguous page sequence, computes a deterministic SHA-256 content version, and pairs it with `pdf-layout-v1` for cache identity. |
| Idempotency | `(bookId, contentVersion, layoutVersion)` is unique in Prisma. Existing ready exports are reused, fresh pending exports fail closed as in-progress, and failed or stale pending records retry only through conditional status/time/lease-claim updates. READY and FAILED transitions require the current render lease. |
| Rendering | HTML is built server-side from escaped book/page content. The Puppeteer renderer disables JavaScript, intercepts requests, aborts external requests, bounds render/PDF time, enforces print CSS sizing, supports configured Chromium executable paths, and cleans up browser resources. |
| Resource bounds | PDF export enforces maximum pages, bytes, render concurrency, stale-pending age, and PNG/JPEG/WebP width/height/pixel limits before Chromium decodes image assets. Missing or unavailable images used deterministic placeholders (since #114 only a page with no recorded image does). |
| Storage (local-directory adapters replaced by [PR #114](https://github.com/funfordima/kids-books/pull/114), see below) | PDFs are stored as private lease-specific objects under validated owner/book/version keys. Including the render lease in the object key prevents stale workers from overwriting another worker's completed PDF bytes/checksum. Metadata stores bucket/key, SHA-256, byte size, content type, and attachment disposition; raw PDF binaries and public URLs are not stored in the database. |
| Runtime | `infra/docker/backend-pdf-runtime.Dockerfile` pins `node:22.23.1-bookworm-slim`, Debian Chromium `151.0.7922.173-1~deb12u1`, and `PDF_EXPORT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium`. The image runs as the unprivileged `node` user by default so Chromium sandboxing can remain enabled. `.dockerignore` excludes `.env`, `.git`, dependencies, and generated output from Docker build context. |
| Scope boundary | Step 9 does not add AI regeneration, public sharing, reader redesign, production S3 adapter wiring, deployment, or billing behavior beyond entitlement checks. |

## Public Template Publication Architecture

Step 10 was integrated through [PR #87](https://github.com/funfordima/kids-books/pull/87) at [`f131ef3`](https://github.com/funfordima/kids-books/commit/f131ef3a59ab19c8a701ffedaf77a8f91c135b29). Reviewed head [`4da9ea2`](https://github.com/funfordima/kids-books/commit/4da9ea2883287e51e0a1391528de3aa7bc73ed8a) adds the backend-owned public template publication workflow.

| Area | Decision |
|---|---|
| Pipeline ownership | Only a system actor can run `template-publication-v1` against a ready private source book. Parent-facing APIs cannot publish or override publication fields. |
| Candidate safety | Generalized candidates are schema-validated, scanned for direct identifiers and source-specific details, and moderated before fingerprinting or publication. Malformed, privacy-hit, flagged, unavailable, or unknown moderation results fail closed to non-public decisions. |
| Fingerprint v1 | Public-template uniqueness starts from canonical normalized metadata under `fingerprintVersion=v1`, using stable ordering, lowercase/trim/collapsed whitespace, sorted sets, normalized archetypes/objectives/plot keys, and no IDs, prose, prompts, vectors, names, source text, or audit data. |
| Semantic v1 | A provider-independent semantic signature port computes versioned signatures and compares every active public catalog template at cosine threshold `0.90`. Missing/stale catalog signatures, provider failures, invalid dimensions, NaN scores, or version mismatches block auto-publication. |
| Decision rule | Acceptance requires no fingerprint collision and all semantic scores below `0.90`. Fingerprint collision plus high similarity is duplicate rejection; either signal alone is review-required rejection; safety and technical uncertainty receive specific non-public reasons. |
| Race safety | The Prisma repository uses a transaction-scoped PostgreSQL advisory lock for the final source/version idempotency check, active-catalog recheck, decision recomputation, accepted-template create, and immutable audit write. |
| Audit privacy | `template_publication_audits` stores internal IDs, actor type/ID, pipeline/fingerprint/semantic/moderation versions, booleans/counts, threshold/max score/matched public IDs, reason codes, timestamps, and retry lineage only. It does not store source ideas, names, public prose, prompts, provider responses, or raw vectors. |
| Admin boundary | Admins may disable accepted public templates through an authenticated boundary, but cannot force-publish a candidate that failed privacy, moderation, uniqueness, or catalog-readiness checks. |
| Scope boundary | Step 10 does not add frontend catalog expansion, manual review UI, recommendation/ranking, provider/model changes beyond existing ports, vector database infrastructure, billing/PDF changes, or deployment. |

## Sign-In And Parent Session Architecture

Story [#89](https://github.com/funfordima/kids-books/issues/89) was integrated through [PR #109](https://github.com/funfordima/kids-books/pull/109) at [`fa78e9b`](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b). Reviewed head [`c13c647`](https://github.com/funfordima/kids-books/commit/c13c6476f415e65a2d03cd4aa0e4aa2dceab3497) adds Google sign-in, the parent session, and an API that starts from its built output.

### Sign-in flow

1. `GET /auth/google/start` sets a 10-minute `HttpOnly` state cookie and redirects to Google. The signed `state` carries the validated same-origin return path and a nonce that must match that cookie, so it only works in the browser that started sign-in.
2. The callback requires a matching, unexpired `state` and a verified email, then creates or updates one parent.
3. The API sets the session cookie and returns the browser to the validated path. A failure creates no session or user record and lands on `/login` with a generic error.
4. `GET /auth/session` returns only the user id and display name. `POST /auth/logout` clears the cookie.

### Session and request protection

| Area | Decision |
|---|---|
| Session | Stateless HMAC-signed token, 7-day lifetime, no server-side revocation. Session and OAuth state tokens use separate derived keys and strict claim validation. The token is signed, not encrypted, and carries the parent id, email, display name, and role. |
| Cookie | `HttpOnly`, `SameSite=Lax`, `Secure` on HTTPS, host-only (no `Domain` attribute). |
| Server-side frontend check | Protected Next.js pages forward only the session cookie to the API. |
| Account matching | By Google subject first. An existing account is linked by verified email only when it has no Google subject; an account bound to another subject is never re-bound. |
| CORS | Credentialed, `APP_ORIGIN` only. |
| Origin check | State-changing requests must carry `Origin: APP_ORIGIN`. The one exemption is the exact path `/billing/webhook`, which is authenticated by the Stripe signature. |
| Startup | The API exits non-zero, naming the variable and printing no values, when required configuration is missing or invalid. |

Required API variables (names only): `DATABASE_URL`, `APP_ORIGIN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`, `AUTH_SESSION_SECRET` (at least 32 characters), `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_MONTHLY_PRICE_ID`. The frontend reads `NEXT_PUBLIC_API_BASE_URL`.

### Deployment assumption for #11

The frontend and API are to be served from **one public origin through a reverse proxy**, so the host-only cookie reaches both. `APP_ORIGIN` is that origin, `NEXT_PUBLIC_API_BASE_URL` and `GOOGLE_CALLBACK_URL` point at the proxied API, and the Stripe webhook must reach the API as `/billing/webhook` with no trailing slash. This is not built yet. Local development relies on cookies being shared across `localhost` ports.

### Open before deployment

**The public `AUTH_SESSION_SECRET` placeholder in `infra/docker/.env.example` is accepted at startup.** The repository is public, so anyone could forge a session, including an admin one, against an instance started with a copied example file. Startup must reject the placeholder, or the example value must be left empty, before any deployment ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243)). Other open items are listed in the [[Decision Log]] and [[SDLC Progress]].

## Book Requests, Owned Reads And Job Status

Story [#90](https://github.com/funfordima/kids-books/issues/90) was integrated through [PR #111](https://github.com/funfordima/kids-books/pull/111) at [`3c2d9a6`](https://github.com/funfordima/kids-books/commit/3c2d9a6e26ad97793aa4d374e699913d47b41a2e). Reviewed head [`038726e`](https://github.com/funfordima/kids-books/commit/038726ee940701e0b3fedc0a64aa7527e4ad7dc5). No schema change or migration.

### Request lifecycle

1. The wizard calls `POST /books` (previously `/generation/books`, which did not exist).
2. The API checks the session and entitlement, then validates the body with the shared wizard schema; unknown fields are rejected.
3. It stores a `DRAFT` book owned by the parent together with a `QUEUED` book-generation job. The full wizard config, including child and character names, is kept in `Book.config` for the worker.
4. It enqueues an identifier-only payload on `generation.book`, records the queue job id and returns `{ bookId, status: "queued" }`.

The queue fails fast: without `REDIS_URL` the request returns 503 and stores nothing; if enqueueing does not succeed within 3 seconds, the book and job are marked failed (`QUEUE_UNAVAILABLE`) and the request returns 503. A job the queue never confirmed reads as failed after 30 seconds. An invalid `REDIS_URL` stops startup.

### API contract

| Route | Returns | Access |
|---|---|---|
| `POST /books` | 201 `{ bookId, status: "queued" }`; 400 invalid request; 503 queue or storage unavailable | Session and entitlement |
| `GET /books` | The parent's books, newest first: `id`, `title` (placeholder `Untitled book`), `status` | Session and entitlement |
| `GET /books/:bookId` | The list fields plus `pagesReady`, `totalPages` and `pages` (`pageNumber`, `text`, `imageState`) | Owner with entitlement |
| `GET /jobs/:jobId` | `id`, `kind`, `status`, `attemptsMade`, `maxAttempts`, sanitized `errorCode` | Owner; no entitlement needed |

A missing session gives 401 and a missing entitlement 403. Foreign, unknown and malformed ids give the same 404. `ARCHIVED` books are not returned. The list has no pagination.

### Status mapping

Defined in one place, [`books/book-status.ts`](https://github.com/funfordima/kids-books/blob/development/apps/backend/src/books/book-status.ts). Public statuses are `queued`, `generating`, `completed` and `failed`, and reads use stored state only.

| Stored state | Public book status |
|---|---|
| Book `READY` | `completed` |
| Book `FAILED`, no book job, job never confirmed, or job `FAILED`, `CANCELED` or `EXPIRED` | `failed` |
| Book `DRAFT` with job `QUEUED` | `queued` |
| Anything else | `generating` |

The worker and monthly limit that #90 left open were delivered by #91, described below.

## Generation Worker, Private Storage And Monthly Limit

Story [#91](https://github.com/funfordima/kids-books/issues/91) was integrated in three slices, with no schema change or migration.

| Slice | PR | Reviewed head | Merge commit |
|---|---|---|---|
| Monthly limit | [#112](https://github.com/funfordima/kids-books/pull/112) | [`535d387`](https://github.com/funfordima/kids-books/commit/535d38721321460df4ac648b7744e520d5d5737e) | [`76ebd83`](https://github.com/funfordima/kids-books/commit/76ebd830fa6d63fe2ec2990d9d0051ff9a0f1a34) |
| Worker and private images | [#113](https://github.com/funfordima/kids-books/pull/113) | [`47ca514`](https://github.com/funfordima/kids-books/commit/47ca514c1c3cdfb5fe5c0e14425d4d16fa9e6601) | [`b13cb6f`](https://github.com/funfordima/kids-books/commit/b13cb6fb48904f411014b58a54eb2686a7753435) |
| PDF export on stored images | [#114](https://github.com/funfordima/kids-books/pull/114) | [`88a671e`](https://github.com/funfordima/kids-books/commit/88a671e4b404af0274613c65c49f195a9bff8126) | [`ed66cfd`](https://github.com/funfordima/kids-books/commit/ed66cfdc39d2bfa07287af0524fe165e85c9b66e) |

### Pipeline

1. The worker is a separate process (`node apps/backend/dist/worker.js`) that opens no port and consumes the book and picture queues.
2. Story stage: claim the book job, moderate the stored config, generate and moderate the story, save title, pages and pending pictures in one transaction, enqueue one picture job per page.
3. Picture stage: generate each image (`1024x1024`) and store it under `users/{userId}/books/{bookId}/pictures/`. Only bucket and key are stored. The last picture makes the book `READY`.
4. The owner's book detail returns signed image URLs (300 s by default).
5. PDF export reads those images and writes the PDF to the same private bucket (MinIO locally, S3 in production). A recorded image that cannot be read fails the export with 503 instead of becoming a placeholder.

### Failure states

| Situation | Result |
|---|---|
| Flagged input, story or picture prompt | One attempt, nothing flagged is stored, book `FAILED` with a safe code |
| Timeout, rate limit, provider 5xx or storage error | Three attempts with exponential backoff from 1 s, then `FAILED`; a retry reuses saved pages |
| Any picture fails for good | The whole book is `FAILED`; no placeholders |
| Queue job exhausted or lost while the book is still queued | Checked at startup and every 30 s; fails with `GENERATION_FAILED` or `GENERATION_QUEUE_FAILED` |
| `GENERATING` with no progress for 30 minutes | `FAILED` |
| Late or duplicate job for a `READY`, `FAILED` or `ARCHIVED` book | No provider call, no write |

### Monthly limit

`POST /books` locks the parent's user row, then counts and inserts in one `READ COMMITTED` transaction. At 10 it stores and enqueues nothing and returns 429 `BOOK_MONTHLY_LIMIT_REACHED` with `resetsAt`; the wizard shows the message. The entitlement check (403) runs first.

### Open items and limits

None is resolved. Items are from the Tester ([#102](https://github.com/funfordima/kids-books/issues/102)) and CodeReviewer ([#103](https://github.com/funfordima/kids-books/issues/103)) records unless noted.

| Area | Open item |
|---|---|
| Billing backfill | The backfill re-reads at most 200 rows per run, and rows that cannot be fixed (for example a subscription deleted in Stripe) are scanned again each run, so they can starve fixable rows. **No issue filed** |
| Billing backfill | The CLI exits silently on a bootstrap failure such as a missing `DATABASE_URL`, with no message. **No issue filed** |
| Billing | The owner has not confirmed the [#115](https://github.com/funfordima/kids-books/issues/115) assumptions: no grace period, strict `<` boundary, a missing bound fails closed, latest end among several items, backfill instead of reconcile-on-read. **No issue filed** |
| Security | The public example `AUTH_SESSION_SECRET` is accepted at startup ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243), from #89) |
| Content safety | Generated images are moderated at prompt level only; decide before public release |
| Privacy | Retention and deletion of child and character names is undecided. Images of failed books also stay in storage, and the story title (which may contain a name) is stored as PDF object metadata |
| PDF size | Worst case (16 noise images at 1024x1024) leaves about 2 MB under the 50 MiB limit. Real provider output, including image size, is unverified; larger or non-square images would exceed the limit on every retry |
| PDF recovery | A `READY` export whose object is missing is never re-rendered; download returns 503 until the database is fixed by hand |
| Dependency | BullMQ 6.9.0 was one day old when adopted (6.0.11 workers could stop consuming after a Redis outage; fix first in 6.3.3). Decide before release whether to keep it |
| Production (#11) | Redis needs persistence: a Redis that loses data fails every queued book. API storage credentials need put, get and delete on the bucket; uploads of up to 50 MiB share a 30 s timeout |
| Production (#11) | `S3_ENDPOINT` must be reachable by browsers; a containerised worker needs an init process; use a UTC PostgreSQL server (timestamps shift otherwise, pre-existing) |
| Capacity | No per-parent request rate limit; 1000 simultaneous requests from one parent caused 503s for other parents too |
| Capacity | The 30-minute check can fail books waiting in a long backlog |
| Limit accounting | Books failed by the worker still count toward the 10 |
| Worker | A failed `completed` write on the last attempt fails an otherwise processed book; a `dall-e-*` image model override would fail every book; paid calls can repeat after storage or database faults (at most 3 attempts) |
| Small | The `S3_*` comment in `infra/docker/.env.example` does not mention PDF export |

Not verified: real OpenAI, AWS S3, Google sign-in, the Linux PDF runtime image, a production deployment. The frontend export control is described in the Web Reader section below.

## Web Reader, Library And PDF Download

Integrated through [PR #121](https://github.com/funfordima/kids-books/pull/121) at [`b0d3668`](https://github.com/funfordima/kids-books/commit/b0d3668bc4057e295713e813b8bc07209b5bb1b4) (reviewed head `e26d7e5`). Frontend only: no backend, schema or migration change.

| Area | Behaviour |
|---|---|
| Library | `/library` lists the parent's books with a text status badge (Waiting to start, Being written, Ready, Could not be created) and a link named `Open book: <title>`. No pagination. |
| Reader | `/book/[id]` is a server component that checks the session and reads `GET /books/:id` with the forwarded cookie. A malformed id is a 404 with no API call. A client reader shows pages in order with previous/next and "Page X of N"; a page whose picture is not ready shows a labelled placeholder. |
| Polling | While a book is queued or generating, the browser re-fetches every 3 s (never two at once), pauses while the tab is hidden, looks again when visible, keeps the last good content on a failed look, and stops on completed, failed, 401/403/404 or unmount. |
| Stall limit | Polling stops 10 minutes after the page opened (`DEFAULT_STALL_LIMIT_MS` in `lib/book-poller.ts`; optional `NEXT_PUBLIC_BOOK_STALL_LIMIT_MS`). The reader then shows Refresh and "Create a new book"; there is no automatic retry. |
| Signed image URLs | Image links expire. When a picture fails to load the reader re-fetches the book once for fresh links and does not loop. Links live only in the current response; they are never logged or put in an app URL. |
| Download PDF | Shown only on a completed book. One click runs `POST /books/:id/pdf-exports` (70 s client timeout; button disabled with a "Preparing your PDF" message; duplicate clicks ignored), then `GET .../download`, then starts the download at once through a hidden anchor. A fresh signed URL is fetched on every click. |
| No plain link | By design there is no visible fallback link: the signed URL is never shown or stored. If the download does not start, the parent chooses Download PDF again. |
| Error mapping | 401 redirects to `/login?returnTo=/book/<id>`; 403 shows a subscription notice with a pricing link (also on `/library`); 404 shows a generic not-found view; 409 means the PDF is already being prepared; 422 "cannot be exported"; 503 or timeout "We couldn't prepare the PDF"; anything else is retryable with Refresh. Messages are generic. |
| Accessibility | One polite live region announces page and status changes and "Connection restored"; focus returns to the Download PDF button after a download; `prefers-reduced-motion` disables page animation. |
| Failed books | A failed book shows whatever pages exist under a notice. |

### Frontend test tooling

Dev dependencies, pinned: `jsdom` 29.1.1, `@testing-library/react` 16.3.3, `@testing-library/dom` 10.4.2 and `axe-core` 4.14.1 in `apps/frontend`, plus `react` and `react-dom` 19.2.4 as root dev dependencies. Why the root pin: the root had hoisted React 18 (pulled in for Prisma Studio), so Testing Library rendered with a different React than the frontend; pinning 19.2.4 at the root leaves one copy. Component tests opt in to jsdom per file (`// @vitest-environment jsdom`); other tests stay on node. axe runs through `src/test-utils/axe.ts` and reports serious and critical findings only; jsdom does not compute colour contrast. `npm audit` totals did not change (35, 20 production).

### Not verified and known warnings

Not verified: real Google sign-in, real OpenAI, real S3, Firefox and Safari, a screen reader, and the 10-minute stall and 70 s timeout in real time (a shortened stall limit was exercised). axe in real Chromium over the library and reader states at 1280, 375 and 320 px was clean; the not-found view has no h1 (moderate, unchanged).

Reviewer warnings, non-blocking and unresolved:

- The download accepts `http:` URLs as well as `https:` (needed for local MinIO); consider restricting to `https:` in production.
- The server-rendered reader HTML contains short-lived signed image URLs (inherent to server rendering).
- Two reader effects carry an `eslint-disable` for `react-hooks/exhaustive-deps`, justified by comments but fragile.

## Sources

- [Step 4 story #4](https://github.com/funfordima/kids-books/issues/4)
- [Step 4 PR #79](https://github.com/funfordima/kids-books/pull/79)
- [Step 4 schema](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/schema.prisma)
- [Step 4 migration](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/migrations/20260809121500_core_entities/migration.sql)
- [Step 5 story #5](https://github.com/funfordima/kids-books/issues/5)
- [Step 5 PR #80](https://github.com/funfordima/kids-books/pull/80)
- [Step 5 queue source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/jobs)
- [Step 6 story #6](https://github.com/funfordima/kids-books/issues/6)
- [Step 6 PR #81](https://github.com/funfordima/kids-books/pull/81)
- [AI provider decision](https://github.com/funfordima/kids-books/blob/development/docs/AI_PROVIDER_DECISION.md)
- [Step 6 generation source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/generation)
- [Step 7 story #7](https://github.com/funfordima/kids-books/issues/7)
- [Step 7 PR #83](https://github.com/funfordima/kids-books/pull/83)
- [Step 7 frontend source](https://github.com/funfordima/kids-books/tree/development/apps/frontend/src/app)
- [Step 7 shared wizard contract](https://github.com/funfordima/kids-books/blob/development/packages/shared/src/index.ts)
- [Step 8 story #8](https://github.com/funfordima/kids-books/issues/8)
- [Step 8 PR #84](https://github.com/funfordima/kids-books/pull/84)
- [Step 8 billing source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/billing)
- [Step 8 billing frontend](https://github.com/funfordima/kids-books/tree/development/apps/frontend/src/app/billing)
- [Step 9 story #9](https://github.com/funfordima/kids-books/issues/9)
- [Step 9 PR #85](https://github.com/funfordima/kids-books/pull/85)
- [Step 9 PDF source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/pdf-exports)
- [Step 9 runtime Dockerfile](https://github.com/funfordima/kids-books/blob/development/infra/docker/backend-pdf-runtime.Dockerfile)
- [Step 9 project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
- [Step 10 story #10](https://github.com/funfordima/kids-books/issues/10)
- [Step 10 PR #87](https://github.com/funfordima/kids-books/pull/87)
- [Step 10 template source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/templates)
- [Step 10 schema](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/schema.prisma)
- [Step 10 migration](https://github.com/funfordima/kids-books/blob/development/apps/backend/prisma/migrations/20260825090000_template_publication/migration.sql)
- [Step 10 project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
- [Dependency security tracker #86](https://github.com/funfordima/kids-books/issues/86)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
- [Story #89](https://github.com/funfordima/kids-books/issues/89)
- [PR #109](https://github.com/funfordima/kids-books/pull/109)
- [Sign-in source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/auth)
- [Origin check source](https://github.com/funfordima/kids-books/blob/development/apps/backend/src/common/origin-check.ts)
- [Startup configuration check](https://github.com/funfordima/kids-books/blob/development/apps/backend/src/common/environment.ts)
- [Story #90](https://github.com/funfordima/kids-books/issues/90)
- [PR #111](https://github.com/funfordima/kids-books/pull/111)
- [Books source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/books)
- [#90 Tester PASS](https://github.com/funfordima/kids-books/issues/98#issuecomment-7885692819)
- [#90 CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/99#issuecomment-7885720107)
- [Story #91](https://github.com/funfordima/kids-books/issues/91)
- [Generation source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/generation), [PDF export source](https://github.com/funfordima/kids-books/tree/development/apps/backend/src/pdf-exports)
- [#91 Tester evidence](https://github.com/funfordima/kids-books/issues/102) and [CodeReviewer evidence](https://github.com/funfordima/kids-books/issues/103)
- [Story #92](https://github.com/funfordima/kids-books/issues/92)
- [PR #121](https://github.com/funfordima/kids-books/pull/121)
- [Reader and library source](https://github.com/funfordima/kids-books/tree/development/apps/frontend/src)
- [#92 Tester PASS](https://github.com/funfordima/kids-books/issues/106#issuecomment-7913141034) and [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/107#issuecomment-7913210517)
