# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/1) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-12-21

**The web reader, library and Download PDF control ([#92](https://github.com/funfordima/kids-books/issues/92)) are integrated into `development`** through [PR #121](https://github.com/funfordima/kids-books/pull/121) ([`b0d3668`](https://github.com/funfordima/kids-books/commit/b0d3668bc4057e295713e813b8bc07209b5bb1b4)). A parent can open a book at `/book/[id]`, watch it fill in, and download the PDF. Defaults are unconfirmed owner decisions, see [[Decision Log]]; details in [[Architecture]]. Remaining: [#11](https://github.com/funfordima/kids-books/issues/11) and [#12](https://github.com/funfordima/kids-books/issues/12) plus the pre-release list below.

**The generation worker, private image storage, PDF export on stored images and the monthly book limit ([#91](https://github.com/funfordima/kids-books/issues/91)) are integrated into `development`** through [PR #112](https://github.com/funfordima/kids-books/pull/112) ([`76ebd83`](https://github.com/funfordima/kids-books/commit/76ebd830fa6d63fe2ec2990d9d0051ff9a0f1a34)), [PR #113](https://github.com/funfordima/kids-books/pull/113) ([`b13cb6f`](https://github.com/funfordima/kids-books/commit/b13cb6fb48904f411014b58a54eb2686a7753435)) and [PR #114](https://github.com/funfordima/kids-books/pull/114) ([`ed66cfd`](https://github.com/funfordima/kids-books/commit/ed66cfdc39d2bfa07287af0524fe165e85c9b66e)).

With deterministic fake providers, a request now becomes a ready, illustrated book that can be exported as a PDF. It has not been verified with real OpenAI, AWS S3 or Google sign-in, and nothing is deployed. [#12](https://github.com/funfordima/kids-books/issues/12) depends on #11 (#11 is no longer blocked by #92).

**Product limit (owner decision, 2026-12-20):** 10 books per month for each subscriber. How they are counted is an assumption, see [[Decision Log]].

**Open before release:**

- Fixed in [#115](https://github.com/funfordima/kids-books/issues/115) ([PR #120](https://github.com/funfordima/kids-books/pull/120), [`4d8b30d`](https://github.com/funfordima/kids-books/commit/4d8b30da77b75b423e7e0c3b1978e390d7526f01)): an `ACTIVE` subscriber after the trial is no longer refused. **Before release, an operator must run the billing backfill** for rows stored with no period end, or those parents stay refused ([[Setup And Access]]). Follow-ups are listed in [[Architecture]].
- Startup accepts the public `AUTH_SESSION_SECRET` placeholder from `infra/docker/.env.example` ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243)).
- Image moderation and the retention of child and character names are undecided.
- The full list of worker, storage and PDF limits is in [[Architecture]].

Evidence for the final slice: [Tester PASS](https://github.com/funfordima/kids-books/issues/102#issuecomment-7890856106), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/103#issuecomment-7890883359), [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
