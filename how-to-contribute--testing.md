# Testing

| Suite | Location | Command |
| --- | --- | --- |
| Web component/unit | `apps/web/src/**/__tests__` | `pnpm -F @kos/web test:run` |
| API integration | `tests/api` | `cd tests && PYTHONPATH=../services/api uv run pytest api/ -q` |
| Backend unit | `tests/unit` | `cd tests && PYTHONPATH=../services/api uv run pytest unit/ -q` |
| Worker extractors | `tests/worker` | `cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -q` |
| MCP package | `services/mcp/tests` | `cd services/mcp && uv run --extra dev pytest tests/ -q` |
| Playwright | `tests/e2e/specs` | `pnpm test:e2e` |
| All | Makefile | `make test-all` |

API tests use real FastAPI and Postgres. E2E should use `LIBRARY_ROOT=$PWD/tests/e2e/.tmp/library` so it never writes to the real local library.

When testing AI features, prefer mocked OpenAI clients or `OPENAI_API_KEY=sk-test-stub` where supported.
