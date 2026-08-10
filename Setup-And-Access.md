# Setup And Access

## Local Service Configuration

Prerequisites are Docker Engine and Docker Compose v2. From the repository root, create the ignored active configuration from the committed local-only example:

```powershell
Copy-Item infra/docker/.env.example infra/docker/.env
```

Do not commit the active `.env`, reuse example values in production, or place personal, child, or product data in smoke fixtures.

## Application Quality Gates

The established root gates remain:

```text
npm ci
npm run build
npm run typecheck
npm run lint
npm test
npm run test:coverage
npm audit
```

Step 4's integrated candidate [`48289ad1`](https://github.com/funfordima/kids-books/commit/48289ad10c0269f45d4eb8311b0727fddf04055a) passed the root gates and `npm audit` with zero vulnerabilities after the Next.js 16.3.0 remediation. Tester evidence is recorded on [#35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894).

## GitHub Access

Agents use non-interactive authentication and must never print or store credentials in issues, logs, commits, or this wiki. Canonical instructions: [Agent GitHub Access](https://github.com/funfordima/kids-books/blob/development/.github/AGENT_GITHUB_ACCESS.md).

When using worktrees, the active worktree may not contain `.tools/bin/gh.exe`. Orchestrator must search sibling worktrees for the bundled CLI before falling back to PATH. For this workspace, the known bundled CLI path is `D:\projects\ai\kids-books\.tools\bin\gh.exe`.

## Sources

- [Local infrastructure guide](https://github.com/funfordima/kids-books/blob/development/infra/docker/README.md)
- [Step 4 Tester evidence #35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894)
- [Project state](https://github.com/funfordima/kids-books/blob/development/docs/PROJECT_STATE.md)
