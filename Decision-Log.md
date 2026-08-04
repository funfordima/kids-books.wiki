# Decision Log

## 2026-08-04 — Defer unresolved Next.js transitive advisories to #70

**Decision:** Step 2 may complete because it introduced no new high or critical dependency finding relative to the integrated application baseline, while the three inherited high production-graph findings through Next.js 16.2.12, PostCSS 8.4.31, and Sharp 0.34.5 remain open in [tracker #70](https://github.com/funfordima/kids-books/issues/70).

**Rationale:** The available forced npm proposal would downgrade to incompatible Next.js 9, and no supported stable upstream remediation was available for the tested Step 2 candidate. Forced downgrade, unsupported overrides, suppression, and a false remediation claim were rejected.

**Boundary:** This is an explicit postponement, not remediation, production risk acceptance, or evidence that the affected dependency paths are production-safe. The tracker must remain open and the advisories must be re-evaluated before Phase 5 deployment/go-live. Eligibility for remediation requires a supported upstream release, authoritative advisory correction, or separately approved supported architecture/security path.

**Sources:** [story #2](https://github.com/funfordima/kids-books/issues/2), [tracker #70](https://github.com/funfordima/kids-books/issues/70), [Tester PASS](https://github.com/funfordima/kids-books/issues/27#issuecomment-5171040970), [Reviewer APPROVE](https://github.com/funfordima/kids-books/issues/28#issuecomment-5175172969), [PR #71](https://github.com/funfordima/kids-books/pull/71), [integration commit](https://github.com/funfordima/kids-books/commit/56031d17e97e9c7b56c9881e11a859f22972861f), and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).

## 2026-08-04 — Local services use isolated Compose infrastructure

**Decision:** Provide PostgreSQL, Redis, and MinIO as the only Step 2 Compose services, with pinned images, service health checks, loopback-only configurable host ports, authentication-aware local settings, and independent named volumes.

**Rationale:** Later backend work needs reproducible local database, queue, and S3-compatible dependencies without introducing application containers or Steps 3+ implementation. Configurable host ports allow safe resolution of local conflicts; for example, PostgreSQL can use host port `15432` while retaining container port `5432`.

**Operational consequence:** Normal stop/start and container recreation preserve data. Volume deletion is a separate, warned destructive operation. Active `.env` files remain ignored and local example values are not production credentials.

**Sources:** [story #2](https://github.com/funfordima/kids-books/issues/2), [Compose definition](https://github.com/funfordima/kids-books/blob/development/infra/docker/compose.yaml), and [operator guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md).

## 2026-07-13 — Step 1 framework baseline at integration

**Decision:** Step 1 integrated a supported Next.js App Router, React, and NestJS workspace baseline rather than the stale Next.js 14 table entry.

**Rationale:** The SDLC Requirements Override is version-neutral and supersedes the stale table entry. Audit results are time-sensitive; the later Step 2 audit disposition above supersedes any implication that the dependency graph remains free of high findings.

**Sources:** [Step 1 PR #13](https://github.com/funfordima/kids-books/pull/13), [Step 1 integration](https://github.com/funfordima/kids-books/commit/08c7bc8d0eaed658356442f37c9a70f8aced2028), and [SDLC plan](https://github.com/funfordima/kids-books/blob/development/docs/SDLC_PLAN.md).

## 2026-07-13 — Authoritative Step 1 runtime

**Decision:** Use the pinned `node:22.23.1-bookworm-slim` container and npm 10.9.8 for reproducible Step 1 verification. Prefer a container-local checkout for authoritative checks initiated from Windows.

**Rationale:** This isolates Linux dependency and generated-file behavior from Windows bind-mount effects. The package manifest's broader Node minimum remains a compatibility declaration, not evidence of a verified runtime matrix.

**Sources:** [Developer #22](https://github.com/funfordima/kids-books/issues/22), [Tester #23](https://github.com/funfordima/kids-books/issues/23), and [Reviewer #24](https://github.com/funfordima/kids-books/issues/24).

## 2026-07-13 — Root quality-gate semantics

**Decision:** Lint and typechecking are independent root gates. Backend/shared use typed ESLint 9 flat configuration; the root strict TypeScript project covers application, shared, and co-located test sources. Vitest/V8 thresholds are 65% lines and branches.

**Rationale:** Gate names must perform their stated work over real source. Reviewer and Tester feedback corrected earlier aliases and an empty root TypeScript check.

**Sources:** [Step 1 PR #13](https://github.com/funfordima/kids-books/pull/13) and [project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md).
