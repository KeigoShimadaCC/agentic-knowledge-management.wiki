# Documentation Maintenance

This page keeps the wiki maintainable. Update it when the wiki structure, validation rules, or source-of-truth mapping changes.

## When to Update the Wiki

| Repo change | Wiki pages to check |
| --- | --- |
| New REST endpoint, schema, or router | [REST API](api--rest), [Frontend Client](api--frontend-client), [Data Models](reference--data-models), related workflow/runbook pages. |
| New MCP tool or MCP setting | [MCP Tools](api--mcp-tools), [MCP Tool Failures](runbooks--mcp-tool-failures), [MCP Agent Write Flow](workflows--mcp-agent-write-flow). |
| New model, migration, or enum/literal | [Data Models](reference--data-models), [Primitives](primitives), [Configuration](reference--configuration). |
| Ingestion or extractor behavior changes | [Sources](sources), [Ingestion Extractors](sources--ingestion-extractors), [Recover Worker Ingestion](runbooks--recover-worker-ingestion). |
| Search/chunk/Qdrant behavior changes | [Search and Indexing](systems--search-and-indexing), [Reindex Search](runbooks--reindex-search). |
| AI prompt/client/service behavior changes | [AI Interfaces](api--ai), [AI Workflows](systems--ai-workflows), [Debug AI Disabled](runbooks--debug-ai-disabled). |
| Docker, env, script, or deployment changes | [Deployment](deployment), [Configuration](reference--configuration), [Scripts](apps--scripts), [Restore and Backup](runbooks--restore-backup). |
| Security boundary changes | [Security](security), [Known Limitations](reference--known-limitations), affected MCP/source pages. |

## Source-of-Truth Map

| Wiki area | Primary repo sources |
| --- | --- |
| Overview/architecture | `README.md`, `docs/ARCHITECTURE.md`, `services/*`, `apps/web/src` |
| REST API | `services/api/app/api/v1`, `services/api/app/schemas`, `apps/web/src/lib/api.ts` |
| Data models | `services/api/app/models`, `services/api/alembic/versions`, `docs/schema.sql` |
| Runtime surfaces | `infra/docker-compose.yml`, `package.json`, service `pyproject.toml` files |
| Sources/ingestion | `services/api/app/services/source_service.py`, `services/worker/kos_worker`, `tests/worker` |
| Search | `services/api/app/search`, `services/api/app/services/search_service.py`, `scripts/reindex.py` |
| AI | `services/api/app/ai`, `services/api/app/services/*ai*`, `tests/api/test_ai.py` |
| MCP | `services/mcp/kos_mcp`, `services/mcp/tests`, `scripts/mcp_smoke.py` |
| Contribution/testing | `AGENTS.md`, `CLAUDE.md`, `Makefile`, `package.json`, `tests`, `apps/web` test config |
| Phase context | `project-phases`, `PROGRESS.md`, git history |

## Validation Checklist

Run this structural validation before committing wiki changes:

```bash
python3 - <<'PY'
from pathlib import Path
import re, sys
root = Path('/private/tmp/agentic-knowledge-management.wiki')
files = sorted(root.glob('*.md'))
errors = []
for p in files:
    h1 = sum(1 for line in p.read_text().splitlines() if line.startswith('# '))
    if h1 != 1:
        errors.append(f'{p.name}: {h1} H1s')
sidebar = (root / '_Sidebar.md').read_text()
linked = set(re.findall(r'\]\(([^)]+)\)', sidebar))
for p in files:
    if p.name != '_Sidebar.md' and p.stem not in linked:
        errors.append(f'{p.name}: not linked from sidebar')
stems = {p.stem for p in files}
for p in files:
    text = p.read_text()
    for target in re.findall(r'\[[^\]]+\]\(([^)]+)\)', text):
        if target.startswith(('http://', 'https://', '#', 'mailto:')):
            continue
        if target.endswith('.md'):
            errors.append(f'{p.name}: local link has .md: {target}')
        if '/' not in target and target not in stems:
            errors.append(f'{p.name}: missing local target {target}')
    if not text.strip():
        errors.append(f'{p.name}: empty')
print(f'pages={len(files)}')
if errors:
    print('\n'.join(errors))
    sys.exit(1)
print('validation ok')
PY
git -C /private/tmp/agentic-knowledge-management.wiki diff --check
```

## Recomputing Counts

If updating [By the Numbers](by-the-numbers), recompute counts from the repo instead of guessing. Exclude generated directories such as `node_modules`, `.next`, `.venv`, caches, and `__pycache__`.

## Publishing

```bash
git -C /private/tmp/agentic-knowledge-management.wiki status --short
git -C /private/tmp/agentic-knowledge-management.wiki add <changed-pages>
git -C /private/tmp/agentic-knowledge-management.wiki commit -m "docs(wiki): <summary>"
git -C /private/tmp/agentic-knowledge-management.wiki push
curl -I https://github.com/KeigoShimadaCC/agentic-knowledge-management/wiki
```

For Phase 04C, use:

```bash
git commit -m "docs(wiki): add operational runbooks and workflows"
```

## Planned/Future Labeling

Do not document planned features as current behavior. Use explicit wording such as `planned/future`, `branch-local`, or `not documented as production-ready`. If documenting from a dirty checkout, include the caveat in the affected page.
