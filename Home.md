# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current milestone

**Step 3 - backend boundary foundation: active on draft PR #77 after Tester PASS and CodeReviewer APPROVE.**

[PR #77](https://github.com/funfordima/kids-books/pull/77) currently carries candidate [`aa6857c0`](https://github.com/funfordima/kids-books/commit/aa6857c0fc04a52461c444adb06dfa48dd30e757) for [parent story #3](https://github.com/funfordima/kids-books/issues/3). It establishes typed NestJS auth/users/books/templates/jobs boundaries, fail-closed protected routes, validation, and explicit deferred-operation errors. It is not integrated until the board and PR complete.

**Latest integrated milestone:**

**Step 2 — local PostgreSQL, Redis, and MinIO infrastructure: integrated into `development`.**

[PR #71](https://github.com/funfordima/kids-books/pull/71) merged at [`56031d17`](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f). The exact implementation head was [`d923a476`](https://github.com/funfordima/kids-books/commit/d923a476cd7f223062bd5ddff95886e3b9250b95), with [Tester PASS](https://github.com/funfordima/kids-books/issues/27#issuecomment-5171040970) and [CodeReviewer APPROVE](https://github.com/funfordima/kids-books/issues/28#issuecomment-5175172969).

The infrastructure dependency for Step 3 is now available. This does not mean Step 3 or any later product work has started or completed; eligibility and live status remain governed by the board and Orchestrator.

- [Parent story #2](https://github.com/funfordima/kids-books/issues/2)
- [Developer #26](https://github.com/funfordima/kids-books/issues/26)
- [Tester #27](https://github.com/funfordima/kids-books/issues/27)
- [CodeReviewer #28](https://github.com/funfordima/kids-books/issues/28)
- [WikiCurator #29](https://github.com/funfordima/kids-books/issues/29)
- [Deferred upstream advisory tracker #70](https://github.com/funfordima/kids-books/issues/70)
- [Active Step 3 parent #3](https://github.com/funfordima/kids-books/issues/3)
- [Active Step 3 PR #77](https://github.com/funfordima/kids-books/pull/77)
- [Canonical project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
- [Canonical local infrastructure guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md)

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
