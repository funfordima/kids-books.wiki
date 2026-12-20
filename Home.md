# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/1) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-12-20

**Google sign-in and parent sessions ([#89](https://github.com/funfordima/kids-books/issues/89)) are integrated into `development`** through [PR #109](https://github.com/funfordima/kids-books/pull/109) at [`fa78e9b`](https://github.com/funfordima/kids-books/commit/fa78e9b2180c3a4a1cc2ffbc47595d244b11771b).

Steps 1-10 are integrated, but the product does not yet work end to end. Stories [#90](https://github.com/funfordima/kids-books/issues/90) (book persistence), [#91](https://github.com/funfordima/kids-books/issues/91) (worker and storage), and [#92](https://github.com/funfordima/kids-books/issues/92) (reader and download) are open and, with #89, were set as prerequisites of [#11](https://github.com/funfordima/kids-books/issues/11); [#12](https://github.com/funfordima/kids-books/issues/12) depends on #11.

**Open before any deployment:** startup accepts the public `AUTH_SESSION_SECRET` placeholder from `infra/docker/.env.example` ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243)).

Evidence: [Tester PASS](https://github.com/funfordima/kids-books/issues/94#issuecomment-7883461137), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/95#issuecomment-7883493911), [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md). See [[Architecture]] for the design and [[Decision Log]] for decisions and open questions.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
