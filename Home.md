# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-12

**Step 7 - accessible Next.js product foundation is integrated into `development`.**

[PR #83](https://github.com/funfordima/kids-books/pull/83) merged at [`b6c71a9`](https://github.com/funfordima/kids-books/commit/b6c71a96254789bfe6aa1929bb367244a338b1a8). Reviewed implementation head [`3ee5146`](https://github.com/funfordima/kids-books/commit/3ee5146da8932c3d5d025a8346a5236f5d94f2cc) adds public pricing/templates/login/callback routes, fail-closed protected dashboard/library/create routes, typed frontend backend/auth clients, shared Zod wizard contracts, and a five-step in-memory book configuration wizard with honest loading/error/success states.

Evidence: [parent #7](https://github.com/funfordima/kids-books/issues/7), [Developer #46](https://github.com/funfordima/kids-books/issues/46#issuecomment-5269268060), [Tester PASS #47](https://github.com/funfordima/kids-books/issues/47#issuecomment-5269296738), [CodeReviewer APPROVE #48](https://github.com/funfordima/kids-books/issues/48#issuecomment-5269308340), and [WikiCurator #49](https://github.com/funfordima/kids-books/issues/49).

Step 8 secure Stripe subscription synchronization is the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
