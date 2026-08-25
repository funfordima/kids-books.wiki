# Kids Books Knowledge Base

Durable project memory for [funfordima/kids-books](https://github.com/funfordima/kids-books). The [DarkFactory SDLC board](https://github.com/users/funfordima/projects/2) remains the source of truth for live work status; this wiki summarizes architecture, decisions, and operating lessons.

## Current As Of 2026-08-25

**Step 9 - secure PDF export is implemented on PR #85 and awaiting final integration gates.**

[PR #85](https://github.com/funfordima/kids-books/pull/85) adds backend-owned PDF export and download routes, Step 8 entitlement gating, ready-book snapshot validation, deterministic content/layout versions, duplicate-render avoidance, render-lease-fenced stale/failed retry recovery, hardened Puppeteer/Chromium rendering, private lease-specific PDF storage metadata, short-lived signed downloads, image asset bounds, and a pinned non-root backend PDF renderer runtime.

Evidence: [parent #9](https://github.com/funfordima/kids-books/issues/9), [Developer #54](https://github.com/funfordima/kids-books/issues/54#issuecomment-5400626860), [Tester PASS #55](https://github.com/funfordima/kids-books/issues/55#issuecomment-5400660482), [CodeReviewer #56](https://github.com/funfordima/kids-books/issues/56), [WikiCurator #57](https://github.com/funfordima/kids-books/issues/57), and [dependency tracker #86](https://github.com/funfordima/kids-books/issues/86).

Step 10 is blocked until Step 9 is merged into `development`. Eligibility and live status remain governed by the board and Orchestrator.

## Pages

- [[Architecture]]
- [[Agent Workflow]]
- [[Decision Log]]
- [[SDLC Progress]]
- [[Setup And Access]]

## Safety Boundary

Do not place credentials, tokens, secrets, or sensitive child/family data in this wiki.
