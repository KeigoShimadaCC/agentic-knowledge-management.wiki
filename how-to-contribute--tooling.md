# Tooling

## Package Managers and Build Tools

| Area | Tooling |
| --- | --- |
| Monorepo JS | `pnpm`, `pnpm-workspace.yaml`, root `package.json` |
| Web app | Next.js, React, TypeScript, Tailwind, Vitest |
| Python workspace | `uv`, root `pyproject.toml` workspace members |
| API package | Hatchling build backend, FastAPI, SQLAlchemy, Alembic |
| Worker package | Hatchling build backend, RQ, extractor dependencies |
| MCP package | Hatchling build backend, `mcp`, `httpx`, pydantic settings |
| Containers | `infra/docker-compose.yml`, Dockerfiles for API, worker, web |

## Lint, Format, Typecheck

| Command | Scope |
| --- | --- |
| `pnpm lint` | Frontend lint. |
| `pnpm typecheck` | TypeScript checks. |
| `cd services/api && uv run ruff check .` | API Python lint. |
| `cd services/api && uv run ruff format .` | API Python format. |

Ruff uses 100-character line length and rules `E`, `F`, and `I`.

## CI and Security Scans

The repo has test/build commands and Compose infrastructure. If CI workflows are present in `.github/workflows`, keep wiki command lists aligned with them. No dedicated pre-commit configuration or standalone security scan command is documented in the inspected repo; do not claim one exists.

## Release Tooling

No formal release tooling is documented. Use focused commits, update phase/progress docs, run layer-appropriate gates, and push wiki changes through the separate GitHub wiki repository.
