# Agent Workflow

The project uses role separation. The [Projects board](https://github.com/funfordima/kids-books/projects) is authoritative for status; issues hold acceptance criteria and role evidence; PRs hold implementation review; repository docs define executable governance; this wiki preserves durable summaries.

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

## Branch flow

- `main`: stable branch; no direct implementation.
- `development`: integration branch.
- `feature/N-short-title`: one feature branch per implementation story.
- The Integrator merges only after required role evidence is complete.

Step 1 uses `feature/sdlc-step-1-bootstrap` and [PR #13](https://github.com/funfordima/kids-books/pull/13), targeting `development`.

## Canonical governance

- [Agent system operating model](https://github.com/funfordima/kids-books/blob/development/docs/AGENT_SYSTEM_OPERATING_MODEL.md)
- [Wiki knowledge-base specification](https://github.com/funfordima/kids-books/blob/development/docs/WIKI_KNOWLEDGE_BASE_SPEC.md)
- [SDLC plan](https://github.com/funfordima/kids-books/blob/development/docs/SDLC_PLAN.md)
- [Step 1 parent #1](https://github.com/funfordima/kids-books/issues/1) and role evidence [#22](https://github.com/funfordima/kids-books/issues/22), [#23](https://github.com/funfordima/kids-books/issues/23), [#24](https://github.com/funfordima/kids-books/issues/24), [#25](https://github.com/funfordima/kids-books/issues/25)
