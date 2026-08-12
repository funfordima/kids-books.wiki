# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-11

**Step 5 - BullMQ generation queue scaffold is integrated into `development`.**

[PR #80](https://github.com/funfordima/kids-books/pull/80) merged at [`a8b9a52`](https://github.com/funfordima/kids-books/commit/a8b9a52f0c446dec2fefa86b3da4b33dccf69967). Reviewed implementation head [`692d49b`](https://github.com/funfordima/kids-books/commit/692d49b6fa9fcf39aa1ce7116707f38412da22ba) adds provider-independent BullMQ book and picture queues, typed payload validation, deterministic job IDs, retry/retention policy, worker processor ports, progress/error lifecycle boundaries, and Step 6 handoff constraints.

Evidence: [parent #5](https://github.com/funfordima/kids-books/issues/5), [Developer #38](https://github.com/funfordima/kids-books/issues/38), [Tester PASS #39](https://github.com/funfordima/kids-books/issues/39#issuecomment-5259962691), [CodeReviewer APPROVE #40](https://github.com/funfordima/kids-books/issues/40#issuecomment-5259964918), and [WikiCurator #41](https://github.com/funfordima/kids-books/issues/41).

Step 6 AI generation provider boundaries are the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
