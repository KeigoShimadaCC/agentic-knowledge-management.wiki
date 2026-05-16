# Contributing

Definition of done in this repo is broader than code compiles. A finished change should update tests, docs, and `PROGRESS.md` when behavior, schema, API, MCP tools, ingestion, or phase status changes.

## Conventions

| Area | Rule |
| --- | --- |
| Python | Python 3.12, Ruff line length 100, rules `E`, `F`, `I`. |
| Frontend | TypeScript, React components in PascalCase, hooks named `useThing.ts`. |
| API | Prefer service-layer functions over route-level business logic. |
| Data | Soft-delete user data; do not hard-delete. |
| Agents | Follow `CLAUDE.md` and `AGENTS.md`; update docs for behavior changes. |
| Commits | Conventional prefixes such as `feat(search):`, `fix:`, `test:`, `docs:`. |

Before handoff, run the relevant quality gates and summarize exact commands.
