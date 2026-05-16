# How to Contribute

Contribution work should be phase-grounded, tested, and scoped to the subsystem being changed. `AGENTS.md` and `CLAUDE.md` are agent-facing rules for this repo.

## Definition of Done

| Change type | Done means |
| --- | --- |
| API/schema/model | Service logic updated, Alembic migration added if persistence changes, API tests added/updated, frontend types updated if exposed. |
| Frontend | UI and hooks updated, TypeScript passes, lint passes, browser flow checked at `http://localhost:3000` when relevant. |
| Worker/extractor | Extractor/task updated, fixture or mocked test added under `tests/worker`, failure status behavior checked. |
| MCP tool | Config/tool/client updates, write gates preserved, redaction considered, MCP tests added, API tests added for write behavior. |
| Docs/wiki | Commands, env vars, paths, class/function names verified against source; `_Sidebar.md` stays complete for wiki pages. |

## Repo Rules That Matter

| Rule | Source |
| --- | --- |
| Do not hard-delete user data; use soft deletes. | `AGENTS.md`, service patterns |
| Keep user files under `~/KnowledgeOS/` or `LIBRARY_ROOT`. | `AGENTS.md`, `core/library.py`, Docker volumes |
| Prefer service-layer functions over route-level business logic. | `AGENTS.md`, `services/api/app/services` |
| Treat Postgres plus local files as canonical; Qdrant/Kuzu-style indexes are rebuildable. | `AGENTS.md` |
| Never expose secrets, API keys, session secrets, password hashes, or MCP env vars. | `AGENTS.md`, redaction/security helpers |
| Keep `PROGRESS.md` synchronized before handoff/commit for project work. | `AGENTS.md` |

## Main Commands

| Command | Purpose |
| --- | --- |
| `bash scripts/setup.sh` | Seed local directories/env. |
| `docker compose -f infra/docker-compose.yml up -d` | Start local stack. |
| `pnpm dev` | Run workspace dev servers. |
| `pnpm build` | Build packages. |
| `pnpm lint` | Frontend lint. |
| `pnpm typecheck` | TypeScript checks. |
| `cd services/api && uv run ruff check . && uv run ruff format .` | Python lint/format. |
| `cd tests && PYTHONPATH=../services/api uv run pytest api/ unit/ -v` | API/unit tests. |

See [Development Workflow](how-to-contribute--development-workflow), [Testing](how-to-contribute--testing), [Debugging](how-to-contribute--debugging), [Patterns](how-to-contribute--patterns-and-conventions), and [Tooling](how-to-contribute--tooling).
