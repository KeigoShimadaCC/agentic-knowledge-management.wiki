# Testing

Testing spans API integration tests, unit tests, worker extractor tests, MCP package tests, frontend Vitest/MSW tests, and Playwright E2E specs.

## Test Layout

| Area | Path | Notes |
| --- | --- | --- |
| API integration | `tests/api/test_*.py` | Real FastAPI + Postgres fixtures. |
| Python unit | `tests/unit/test_*.py` | Pure service/parser/security helpers. |
| Worker | `tests/worker/test_*.py` | Extractors and worker URL safety. |
| MCP package | `services/mcp/tests/test_*.py` | Tool/config/client behavior. |
| Frontend unit/component | `apps/web/src/**/__tests__`, `*.test.ts(x)` | Vitest, Testing Library, MSW. |
| E2E | `tests/e2e/specs/*.spec.ts` | Playwright expects an app at `http://localhost:3000`. |
| Fixtures | `tests/fixtures`, `apps/web/src/test/msw` | Chat/import/search and frontend mock data. |

## Commands

| Command | Use |
| --- | --- |
| `cd tests && PYTHONPATH=../services/api uv run pytest api/ unit/ -v` | API plus Python unit suite. |
| `cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -v` | Worker tests. |
| `cd services/mcp && uv run pytest tests -v` | MCP package tests. |
| `pnpm test:web` | Frontend Vitest suite. |
| `pnpm typecheck` | TypeScript validation. |
| `pnpm lint` | Frontend lint. |
| `pnpm test:e2e` | Playwright E2E from `tests/e2e`. |
| `make test-all` | Repository-level aggregate test target. |

## Patterns

API tests use async patterns and Postgres fixtures from `tests/api/conftest.py`. Frontend tests use MSW handlers from `apps/web/src/test/msw`. Worker tests prefer fixtures/mocks over live internet. MCP tests should verify both allowlist registration and write-tool gating.

When a change crosses layers, run targeted tests first, then the broader gate for that layer.
