# Agent Workflow

The project uses role separation. The [Projects board](https://github.com/users/funfordima/projects/2) is authoritative for status; issues hold acceptance criteria and role evidence; PRs hold implementation review; repository docs define executable governance; this wiki preserves durable summaries.

## Roles

| Role | Owns | Does not own |
|---|---|---|
| Orchestrator | Selects eligible work and coordinates roles | Product code or code review |
| ProjectManager | Refines parent stories and role subtasks | Product implementation |
| Developer | Feature-branch implementation | Authoritative test verdict or self-approval |
| Tester / QualityGate | Independent gates and PASS/FAIL evidence | Product implementation |
| CodeReviewer | Independent review verdict | Source edits or merge |
| Integrator / Release | Final readiness check and merge | Implementation or review |
| WikiCurator | Durable wiki knowledge and links | Board status, source, testing, review, or merge |

## Step 4 Workflow Recovery Lesson

On 2026-08-10, Step 4 exposed an orchestration failure: implementation and PR creation initially happened before the board and role gates were fully updated. Recovery added guardrails in [PR #79](https://github.com/funfordima/kids-books/pull/79):

- Resolve the repository-approved GitHub CLI first, including sibling-worktree `.tools/bin/gh.exe` discovery.
- Run GitHub access preflight before implementation.
- Read actual Project field IDs and Status options before moving items.
- Verify parent story, role subtasks, and PR are all present on the board.
- Use the real board states (`Todo`, `In Progress`, `Done`) rather than assuming conceptual columns.
- Do not report PR readiness without parent/subtask statuses, PR board linkage, exact SHA, Tester PASS, and CodeReviewer state.

The recovery loop was exercised: CodeReviewer returned REQUEST_CHANGES, Developer fixed the schema, Tester reran gates on the new SHA, and CodeReviewer re-reviewed before integration.

## Canonical Governance

- [Agent system operating model](https://github.com/funfordima/kids-books/blob/development/docs/AGENT_SYSTEM_OPERATING_MODEL.md)
- [Agent GitHub access](https://github.com/funfordima/kids-books/blob/development/.github/AGENT_GITHUB_ACCESS.md)
- [Orchestrator agent](https://github.com/funfordima/kids-books/blob/development/.github/agents/orchestrator.agent.md)
- [Step 4 parent #4](https://github.com/funfordima/kids-books/issues/4)
- [Step 4 PR #79](https://github.com/funfordima/kids-books/pull/79)
- [Tester PASS #35](https://github.com/funfordima/kids-books/issues/35#issuecomment-5235809894)
- [Reviewer APPROVE #36](https://github.com/funfordima/kids-books/issues/36#issuecomment-5235824025)
