# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-25

**Step 10 - public template publication is integrated into `development`.**

[PR #87](https://github.com/funfordima/kids-books/pull/87) merged at [`f131ef3`](https://github.com/funfordima/kids-books/commit/f131ef3a59ab19c8a701ffedaf77a8f91c135b29). Reviewed implementation head [`4da9ea2`](https://github.com/funfordima/kids-books/commit/4da9ea2883287e51e0a1391528de3aa7bc73ed8a) adds backend-owned public template publication for ready private books through the versioned `template-publication-v1` pipeline. Publication is system-only, fail-closed, privacy-scanned before moderation, fingerprinted with normalized metadata, checked against active public templates with semantic threshold `0.90`, protected by a transaction-scoped final recheck, and recorded through sanitized immutable audits.

Evidence: [parent #10](https://github.com/funfordima/kids-books/issues/10), [Developer #58](https://github.com/funfordima/kids-books/issues/58), [Tester PASS #59](https://github.com/funfordima/kids-books/issues/59#issuecomment-5408840217), [CodeReviewer evidence #60](https://github.com/funfordima/kids-books/issues/60#issuecomment-5408877377), [integration evidence](https://github.com/funfordima/kids-books/issues/10#issuecomment-5408933984), [WikiCurator #61](https://github.com/funfordima/kids-books/issues/61), and [dependency tracker #86](https://github.com/funfordima/kids-books/issues/86).

Step 11 is the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
