# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-11

**Step 6 - safe configurable AI generation boundaries are integrated into `development`.**

[PR #81](https://github.com/funfordima/kids-books/pull/81) merged at [`9fb7d40`](https://github.com/funfordima/kids-books/commit/9fb7d40e2079b833c0b8bcd9dd65c146d7a6717a). Reviewed implementation head [`58505cd`](https://github.com/funfordima/kids-books/commit/58505cd4f2325373bcc7968150f25e948be3c3ed) adds provider-independent story/image generation ports, server-only OpenAI configuration, structured story validation, fail-closed moderation ordering, Step 5 picture-job enqueue integration, image prompt safety, and sanitized provider error mapping.

Evidence: [parent #6](https://github.com/funfordima/kids-books/issues/6), [Developer #42](https://github.com/funfordima/kids-books/issues/42), [Tester PASS #43](https://github.com/funfordima/kids-books/issues/43#issuecomment-5264371644), [CodeReviewer APPROVE #44](https://github.com/funfordima/kids-books/issues/44#issuecomment-5264375473), and [WikiCurator #45](https://github.com/funfordima/kids-books/issues/45).

Step 7 frontend book-creation flow is the next implementation dependency. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
