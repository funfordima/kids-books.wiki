# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-10

**Step 4 - Prisma core schema is integrated into `development`.**

[PR #79](https://github.com/funfordima/kids-books/pull/79) merged at [`87b0f1a5`](https://github.com/funfordima/kids-books/commit/87b0f1a50ee4421d97d6fc0ea0e9dfeb2eeb469c). Reviewed implementation head [`48289ad1`](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a) adds the Prisma/PostgreSQL core schema, initial migration, database boundary, stricter rating and ownership constraints, Next.js audit remediation, and orchestrator board-gate hardening.

Evidence: [parent #4](https://github.com/funfordima/kids-books/issues/4), [Developer #34](https://github.com/funfordima/kids-books/issues/34), [Tester PASS #35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894), [CodeReviewer APPROVE #36](https://github.com/funfordima/kids-books/issues/36#issuecomment-5235824025), and [WikiCurator #37](https://github.com/funfordima/kids-books/issues/37).

Step 5 queue work is the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
