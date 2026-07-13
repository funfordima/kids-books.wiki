# Decision Log

## 2026-07-13 — Supported audit-safe framework baseline

**Decision:** Step 1 uses Next.js 16.2.10 with React 19.2.4 and NestJS 11.1.28.

**Rationale:** The live Step 1 story requires a currently supported, audit-safe Next.js App Router release. The SDLC Requirements Override is version-neutral and supersedes the stale Next.js 14 table entry. The original dependency graph had blocking high/critical findings; the candidate has zero high/critical findings in complete and production dependency graphs.

**Accepted residual:** Two moderate findings remain through Next.js-pinned PostCSS 8.4.31. npm's forced suggestion would downgrade to incompatible Next.js 9.3.3, so it is not accepted. Continue monitoring upstream fixes.

**Sources:** [planning correction](https://github.com/funfordima/kids-books/issues/1#issuecomment-4961846937), [candidate](https://github.com/funfordima/kids-books/commit/eeec659e31fd2195c72a0ec4e8ab73c66442d1e7), [Tester PASS](https://github.com/funfordima/kids-books/issues/23#issuecomment-4962182609), [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/24#issuecomment-4962207927).

## 2026-07-13 — Authoritative Step 1 runtime

**Decision:** Use the pinned `node:22.23.1-bookworm-slim` container and npm 10.9.8 for reproducible Step 1 verification. Prefer a container-local checkout for authoritative checks initiated from Windows.

**Rationale:** The exact candidate was independently installed and verified in a clean container-local archive. This isolates Linux dependency and generated-file behavior from Windows bind-mount effects. The package manifest's broader Node minimum remains a compatibility declaration, not evidence of a verified runtime matrix.

**Sources:** [Developer evidence](https://github.com/funfordima/kids-books/issues/22#issuecomment-4962134326), [Tester PASS](https://github.com/funfordima/kids-books/issues/23#issuecomment-4962182609), [Reviewer follow-up](https://github.com/funfordima/kids-books/issues/24#issuecomment-4962207927).

## 2026-07-13 — Root quality-gate semantics

**Decision:** Lint and typechecking are independent root gates. Backend/shared use typed ESLint 9 flat configuration; the root strict TypeScript project covers actual application, shared, and co-located test sources. Vitest/V8 thresholds are 65% lines and branches.

**Rationale:** A prior candidate aliased backend/shared lint to TypeScript and an earlier root `npx tsc --noEmit` checked no project. Reviewer and Tester feedback established that gate names must perform their stated work over real source.

**Sources:** [Developer correction](https://github.com/funfordima/kids-books/issues/22#issuecomment-4962134326), [Tester PASS](https://github.com/funfordima/kids-books/issues/23#issuecomment-4962182609), [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/24#issuecomment-4962207927).
