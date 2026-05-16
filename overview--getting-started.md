# Getting Started

## Prerequisites

| Tool | Requirement |
| --- | --- |
| macOS | Target local runtime |
| Docker Desktop | Required for Compose services |
| Node.js | `>=20` |
| pnpm | `>=10` |
| Python | `>=3.12` |
| uv | Python workspace and test runner |

## First Run

```bash
bash scripts/setup.sh
docker compose -f infra/docker-compose.yml up -d
```

Open `http://localhost:3000`, create an account, and sign in. The API is published at `http://127.0.0.1:8001` in Docker Compose.

## Development Commands

| Task | Command |
| --- | --- |
| Start all workspace dev servers | `pnpm dev` |
| Build JS packages | `pnpm build` |
| Frontend typecheck | `pnpm typecheck` |
| Frontend lint | `pnpm lint` |
| API dev server | `cd services/api && uv run uvicorn app.main:app --reload --port 8000` |
| API lint/format check | `cd services/api && uv run ruff check . && uv run ruff format --check .` |
| Compose stack | `docker compose -f infra/docker-compose.yml up -d` |

## Tests

| Suite | Command |
| --- | --- |
| Web unit/component | `make test-unit` or `pnpm -F @kos/web test:run` |
| API and backend unit | `make test-api` |
| Worker extractors | `make test-worker` |
| MCP package | `make test-mcp` |
| Playwright E2E | `make test-e2e` or `pnpm test:e2e` |
| All suites | `make test-all` |

For E2E, start Compose with a sandbox library root:

```bash
LIBRARY_ROOT=$PWD/tests/e2e/.tmp/library docker compose -f infra/docker-compose.yml up -d --build
make test-e2e
```
