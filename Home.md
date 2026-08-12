# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-12

**Step 8 - secure Stripe subscription synchronization is integrated into `development`.**

[PR #84](https://github.com/funfordima/kids-books/pull/84) merged at [`2ec79bc`](https://github.com/funfordima/kids-books/commit/2ec79bcd3af27d208010c8717d19b61df9e8b8bc). Reviewed implementation head [`8ef2ddf`](https://github.com/funfordima/kids-books/commit/8ef2ddf113e7bbcf00929b417f09e6c50d17900d) adds backend-owned Stripe Checkout, $9.99 monthly subscription validation, one-time trial eligibility, raw-body webhook signature verification, unique webhook receipts, duplicate/retry handling, stale event protection, backend entitlement gating before book generation, and frontend billing routes that never grant access from a redirect alone.

Evidence: [parent #8](https://github.com/funfordima/kids-books/issues/8), [Developer #50](https://github.com/funfordima/kids-books/issues/50#issuecomment-5269820660), [Tester PASS #51](https://github.com/funfordima/kids-books/issues/51#issuecomment-5269823011), [CodeReviewer APPROVE #52](https://github.com/funfordima/kids-books/issues/52#issuecomment-5269836554), and [WikiCurator #53](https://github.com/funfordima/kids-books/issues/53).

Step 9 is the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
