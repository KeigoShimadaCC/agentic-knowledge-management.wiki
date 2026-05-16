# Known Limitations

This page lists current limits and non-goals so the wiki does not overstate production readiness.

## Deployment

| Limitation | Current state |
| --- | --- |
| Local-first default | The documented deployment is Docker Compose or direct local processes. |
| No documented HA plan | There is no high-availability, multi-region, or multi-instance production guide. |
| No public SaaS hardening guide | HTTPS, secure cookie deployment, stricter CORS, observability, backups, and incident response need a dedicated production plan before public exposure. |
| Local file dependency | `LIBRARY_ROOT` is canonical for uploaded/raw files; multi-instance deployments need shared durable storage. |

## Data and Indexes

| Limitation | Current state |
| --- | --- |
| Qdrant is rebuildable | Vector points are derived from Postgres chunks and can be lost/rebuilt. |
| Redis queue is operational state | Redis/RQ jobs coordinate work but are not canonical knowledge state. |
| Manual restore docs are limited | `scripts/backup.sh` creates backups; a fully scripted restore flow is not documented in this repo. |

## AI

| Limitation | Current state |
| --- | --- |
| AI can be disabled | Missing `OPENAI_API_KEY` returns controlled failures such as `ai_disabled`. |
| AI output is untrusted | Summaries, extracted objects, resume bullets, and interview stories are generated drafts and need evidence/provenance. |
| Structured JSON can fail | Chat/career structured AI paths can fail on malformed model output. |
| Costs are not fully tracked | `agent_runs.cost_usd` exists, but current AI client records `0` in inspected code paths. |

## MCP

| Limitation | Current state |
| --- | --- |
| MCP server is disabled by default | `MCP_ENABLED=false` by default. |
| Write tools are privileged | `MCP_ALLOW_WRITE_TOOLS=false` by default and should remain local/trusted. |
| File access is risky | `MCP_ALLOW_FILE_ACCESS=false` by default because `ingest_file` reads local paths. |
| Tool clients are untrusted | Tool arguments and model callers require validation, allowlists, rate limits, and redaction. |

## External Content and Security

| Limitation | Current state |
| --- | --- |
| URL ingestion is constrained | Only safe HTTP(S) URLs should be fetched; local/metadata/private targets are blocked. |
| DNS rebinding is not fully mitigated | `url_safety.py` explicitly notes this limitation. |
| File parsing is not sandboxed in docs | Extractors process user-provided files using parser libraries; no separate sandbox is documented. |

## Documentation Caveats

The wiki is generated from the working tree plus published wiki state. If the main repo is dirty or contains branch-local changes, pages should call that out rather than presenting branch-local behavior as stable.

Related pages: [Security](security), [Deployment](deployment), [Documentation Maintenance](reference--documentation-maintenance).
