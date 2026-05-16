# MCP Agent Write Flow

## Goal

Allow an MCP client to create or update KnowledgeOS state only through explicit local gates, API-side validation, rate limits, redaction, and audit records.

## Entry Points

| Surface | Entry point |
| --- | --- |
| MCP server | `cd services/mcp && MCP_ENABLED=true uv run kos-mcp` |
| Smoke test | `MCP_ENABLED=true MCP_ALLOW_WRITE_TOOLS=true uv run scripts/mcp_smoke.py` |
| Tool definitions | `services/mcp/kos_mcp/tools.py` |
| API client | `services/mcp/kos_mcp/client.py` |

## Data Flow

```mermaid
sequenceDiagram
  participant Agent as MCP Client
  participant MCP as kos-mcp
  participant API as FastAPI
  participant DB as Postgres
  participant R as Redaction

  Agent->>MCP: tools/list
  MCP-->>Agent: allowed tools
  Agent->>MCP: tools/call write tool
  MCP->>MCP: check allowlist + write gate + file gate
  MCP->>API: HTTP request with internal token/agent identity
  API->>API: auth/rate-limit/schema validation
  API->>DB: write objects/edges/sources/artifacts
  API->>DB: write agent_runs/object_revisions where applicable
  API-->>MCP: JSON response
  MCP->>R: redact sensitive keys
  MCP-->>Agent: redacted result
```

## Required Gates

| Gate | Setting/code |
| --- | --- |
| Server enabled | `MCP_ENABLED=true` |
| Tool registered | Tool is in `MCP_ALLOWED_TOOLS` |
| Write allowed | `MCP_ALLOW_WRITE_TOOLS=true` |
| File path access | `MCP_ALLOW_FILE_ACCESS=true` for `ingest_file` only |
| Internal API auth | Matching `MCP_INTERNAL_TOKEN` when configured |
| Rate limit identity | `X-KOS-Agent-Id` or shared-token-derived identity |

## Persisted State

Write tools can create/update pages, edges, sources, projects, resume bullet sets, interview stories, `agent_runs`, and `object_revisions`. Archive tools should use soft-delete/archive behavior rather than hard deletion.

## Trust Boundaries

MCP clients and model-generated arguments are untrusted. Keep write tools disabled unless a trusted local workflow needs them. Redaction must remain in place for tool responses.

## Related Tests

```bash
cd services/mcp && uv run pytest tests -v
cd tests && PYTHONPATH=../services/api uv run pytest api/test_mcp_auth.py api/test_mcp_writes.py -v
```

## Modification Entry Points

Add tool names in `services/mcp/kos_mcp/config.py`, schemas/dispatch in `tools.py`, API calls in `client.py`, and tests in `services/mcp/tests`. Add or update API-side tests for any write side effects.
