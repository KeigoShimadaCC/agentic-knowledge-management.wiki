# Development Workflow

1. Read `CLAUDE.md`, `AGENTS.md`, `PROGRESS.md`, and the relevant `docs/` or `project-phases/` file.
2. Check `git status --short --branch` and avoid touching unrelated user changes.
3. Make a narrow plan with affected files, risks, and verification commands.
4. Implement in the smallest coherent unit.
5. Run targeted tests first, then broader gates when the blast radius justifies it.
6. Update docs and `PROGRESS.md` when behavior or phase state changes.
7. Commit with a clear conventional message after verification.

## Common Recipes

| Change | Where to Start |
| --- | --- |
| New object kind | `core/object_kinds.py`, model/schema/service/router, Alembic, docs/data model. |
| New endpoint | `schemas`, service module, thin router, `docs/API.md`, API tests. |
| New MCP tool | `services/mcp/kos_mcp/tools.py`, `client.py`, `config.py`, MCP tests, docs. |
| New UI flow | API client, hook, component route, Vitest/Playwright as appropriate. |
