# Setup And Access

## Verified Step 1 runtime

The authoritative Step 1 verification used:

- `node:22.23.1-bookworm-slim`
- image digest `sha256:53ada149d435c38b14476cb57e4a7da73c15595aba79bd6971b547ceb6d018bf`
- Node `v22.23.1`
- npm `10.9.8`

The root manifest declares Node `>=20.9.0` and npm `>=10.0.0`, but the exact independently verified path is Node 22.23.1. A reviewer recorded Node 20 patch-level toolchain alignment as a non-blocking follow-up; contributors should prefer the pinned Node 22 container until a broader runtime matrix is verified.

## Reproducible container workflow

1. Obtain the exact commit as a clean archive or clone.
2. Copy/extract it into the container's own filesystem.
3. Confirm there is no pre-existing `node_modules`.
4. Run `npm ci` from the committed lockfile.
5. Run the root gates and application smoke checks.

For authoritative checks from a Windows host, prefer a container-local checkout over a Windows bind-mounted working tree. Bind mounts can introduce host filesystem latency, locking, permissions, or incompatible `node_modules` behavior; a container-local archive keeps dependency installation and generated output on the Linux filesystem and makes failures easier to attribute to the candidate. This is why the Tester evidence identifies a “fresh container-local archive.”

## Commands

```text
npm ci
npm run build
npm run typecheck
npm run lint
npm test
npm run test:coverage
npx tsc --noEmit
npx vitest run --coverage
npm audit --audit-level=high
npm audit --omit=dev --audit-level=high
```

No external credentials are required for the Step 1 backend/frontend startup smoke.

## GitHub access

Agents use non-interactive token authentication and must never print or store credentials in issues, logs, commits, or this wiki. Canonical instructions: [Agent GitHub Access](https://github.com/funfordima/kids-books/blob/development/.github/AGENT_GITHUB_ACCESS.md).

## Sources

- [Developer evidence #22](https://github.com/funfordima/kids-books/issues/22#issuecomment-4962134326)
- [Tester evidence #23](https://github.com/funfordima/kids-books/issues/23#issuecomment-4962182609)
- [Reviewer evidence #24](https://github.com/funfordima/kids-books/issues/24#issuecomment-4962207927)
