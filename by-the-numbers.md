# By the Numbers

Counts were recomputed from the visible working tree on 2026-05-16, excluding common generated directories (`node_modules`, `.next`, `.venv`, caches). The main checkout was dirty and contained unrelated unresolved conflicts, so treat these as a working-tree snapshot rather than a clean release baseline.

| Metric | Count | Command |
| --- | ---: | --- |
| Repository files | 436 | `rg --files ... | wc -l` |
| Lines across Python/TypeScript/Markdown/config files | 63,438 | `rg --files -g '*.py' -g '*.ts' -g '*.tsx' -g '*.md' -g '*.yml' -g '*.yaml' -g '*.toml' -g '*.json' ... | xargs wc -l` |
| Test/spec files | 65 | `rg --files tests services/mcp/tests apps/web/src | rg '(^|/)(test_.*\\.py|.*\\.(test|spec)\\.(ts|tsx))$' | wc -l` |
| Alembic migration files | 11 | `find services/api/alembic/versions -name '*.py' -maxdepth 1 -print | wc -l` |
| Wiki pages after Phase 04B | 56 | `rg --files /private/tmp/agentic-knowledge-management.wiki -g '*.md' | wc -l` |

## Runtime/Package Counts

| Area | Count/details |
| --- | --- |
| API routers included from `router.py` | 14 domain routers plus base `/api/v1` router |
| MCP tools | 28 total: 14 read, 14 write |
| Object kinds | 12 |
| Canonical edge kinds | 11 |
| Legacy edge kinds | 6 |
| Source types | 8 |
| Docker services | 6: Postgres, Redis, Qdrant, API, worker, web |

## Recent Local Git History

The current checkout head during this wiki pass was `ade1233` on branch `phase-12a-mcp-registry`. Recent commits include inline editor AI and Phase 12 MCP connection planning; `origin/main` was at `d3180b3`.
