# Architecture

## Step 1 monorepo candidate

The approved candidate at [`eeec659e`](https://github.com/funfordima/kids-books/commit/eeec659e31fd2195c72a0ec4e8ab73c66442d1e7) establishes one npm workspace and lockfile:

```text
apps/
  backend/       NestJS API scaffold
  frontend/      Next.js App Router scaffold and preserved design system
packages/
  shared/        @kids-books/shared typed contracts
```

The root builds `shared` before either consumer. Both applications import the built `SHARED_PACKAGE_VERSION` contract, proving workspace resolution without duplicating types.

## Responsibilities

| Workspace | Current responsibility | Explicitly deferred |
|---|---|---|
| `@kids-books/backend` | Minimal NestJS module, controller, service, HTTP startup | Auth, database, queues, AI, storage, billing |
| `@kids-books/frontend` | Minimal Next.js App Router application; retains existing design-system assets | Product flows and pages |
| `@kids-books/shared` | Buildable typed contract package consumed by both apps | Later domain schemas and SDK contracts |

Step 2 adds local PostgreSQL, Redis, and MinIO infrastructure only after Step 1 is integrated and the board makes it eligible. The broader baseline remains NestJS, Next.js, PostgreSQL/Prisma, Redis/BullMQ, Google OAuth, and MinIO/S3; see the [SDLC Requirements Override](https://github.com/funfordima/kids-books/blob/development/docs/SDLC_PLAN.md#requirements-override-2026-07-09).

## Root gates

The root exposes `npm run build`, `npm run typecheck`, `npm run lint`, `npm test`, and `npm run test:coverage`. Typed ESLint 9 runs independently from strict TypeScript across all workspaces. Vitest/V8 enforces at least 65% lines and branches per workspace.

Independent verification at the exact candidate reported 5/5 tests and 100% lines/branches in each workspace and in the literal root aggregate. Backend and frontend smoke probes returned HTTP 200 without external-service credentials. See [Tester PASS #23](https://github.com/funfordima/kids-books/issues/23#issuecomment-4962182609).

## Sources

- [Parent story and acceptance criteria #1](https://github.com/funfordima/kids-books/issues/1)
- [PR #13](https://github.com/funfordima/kids-books/pull/13)
- [Candidate `package.json`](https://github.com/funfordima/kids-books/blob/eeec659e31fd2195c72a0ec4e8ab73c66442d1e7/package.json)
- [Candidate project state](https://github.com/funfordima/kids-books/blob/eeec659e31fd2195c72a0ec4e8ab73c66442d1e7/docs/PROJECT_STATE.md)
