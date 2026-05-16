# Tooling

| Tool | Purpose |
| --- | --- |
| pnpm | JS workspace scripts and Next.js tooling. |
| uv | Python workspace, dependency sync, tests, scripts. |
| Ruff | Python lint and format. |
| Vitest | Frontend unit/component tests with jsdom and MSW. |
| pytest | API, unit, worker, and MCP package tests. |
| Playwright | Browser E2E flows. |
| Alembic | Database migrations in `services/api/alembic/versions`. |
| Docker Compose | Local integrated runtime. |

CI in `.github/workflows/ci.yml` runs lint/typecheck, backend tests, frontend tests, and E2E after installing Chromium and starting Compose with `OPENAI_API_KEY=sk-test-stub`.
