# Scripts

Local scripts live in `scripts/`. They are operational helpers rather than product runtime modules.

| Script | Command | Purpose |
| --- | --- | --- |
| `scripts/setup.sh` | `bash scripts/setup.sh` | Creates local KnowledgeOS directories and seeds `infra/.env`. |
| `scripts/backup.sh` | `bash scripts/backup.sh` | Backs up local state under `LIBRARY_ROOT`/configured paths. |
| `scripts/reindex.py` | `python scripts/reindex.py` | Rebuilds search/index data from canonical state. |
| `scripts/mcp_smoke.py` | `python scripts/mcp_smoke.py` | Smoke-checks MCP/API integration. |
| `scripts/run_tests.sh` | `bash scripts/run_tests.sh` | Convenience test runner. |

Scripts assume local developer credentials and paths. Do not use them as public web entry points. When changing scripts, update the relevant wiki page and `AGENTS.md`/`README.md` command lists if the command changes.
