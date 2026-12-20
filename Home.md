# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/1) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-12-20

**Stored book requests and owned reads ([#90](https://github.com/funfordima/kids-books/issues/90)) are integrated into `development`** through [PR #111](https://github.com/funfordima/kids-books/pull/111) at [`3c2d9a6`](https://github.com/funfordima/kids-books/commit/3c2d9a6e26ad97793aa4d374e699913d47b41a2e). Google sign-in and parent sessions ([#89](https://github.com/funfordima/kids-books/issues/89)) were integrated before it through [PR #109](https://github.com/funfordima/kids-books/pull/109).

Steps 1-10 are integrated, but the product does not yet work end to end. A parent's book request is now stored and queued, but **no worker runs, so books stay `queued`**. Stories [#91](https://github.com/funfordima/kids-books/issues/91) (worker and storage) and [#92](https://github.com/funfordima/kids-books/issues/92) (reader and download) are open and are prerequisites of [#11](https://github.com/funfordima/kids-books/issues/11); [#12](https://github.com/funfordima/kids-books/issues/12) depends on #11.

**Known open issues:**

- An `ACTIVE` subscriber with a past `trialEndsAt` gets 403 on creating, listing and reading books. Needs a fix before release; no GitHub issue is filed yet.
- Redis passwords with special characters do not work.
- `POST /books` has no generation limit.
- Startup accepts the public `AUTH_SESSION_SECRET` placeholder from `infra/docker/.env.example`; must be fixed before any deployment ([#11 precondition](https://github.com/funfordima/kids-books/issues/11#issuecomment-7883511243)).

Evidence: [Tester PASS](https://github.com/funfordima/kids-books/issues/98#issuecomment-7885692819), [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/99#issuecomment-7885720107), [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md). See [[Architecture]] for the design and [[Decision Log]] for decisions and open questions.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
