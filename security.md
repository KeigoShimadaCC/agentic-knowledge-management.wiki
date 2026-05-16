# Security

KnowledgeOS is designed as a local-first system. It has meaningful local hardening, but it is not documented as a multi-tenant public SaaS security boundary.

## Trust Boundaries

| Boundary | Defenses | Gaps/notes |
| --- | --- | --- |
| Browser to API | Session cookie, `get_current_user`, per-user query scoping | Configure `COOKIE_SECURE=true` when served over HTTPS. |
| Session storage | Raw session tokens are stored only as hashes in `sessions.token_hash` | `SESSION_SECRET` is reserved; current auth is opaque token based. |
| User uploads | Stored under `LIBRARY_ROOT`; metadata in Postgres | Uploaded/extracted content is untrusted. Do not execute it. |
| External URL ingestion | `validate_safe_http_url`, DNS resolution, global IP requirement, redirect validation, max URL/body limits | DNS rebinding is explicitly not fully mitigated in code comments. |
| MCP read tools | Tool allowlist and response redaction | MCP clients are untrusted readers; redact secrets before returning data. |
| MCP write tools | `MCP_ALLOW_WRITE_TOOLS`, internal token support, rate limits, agent ID header | Write tools are disabled by default and should stay local/private. |
| File ingest via MCP | `MCP_ALLOW_FILE_ACCESS=false` by default | Enabling allows local path reads by tool input; restrict client access. |
| AI/model output | Agent runs record provenance; structured outputs are validated by schemas where used | Model output is untrusted and can be wrong; do not treat as verified fact without evidence. |
| Secrets | Do not expose API keys, session secrets, password hashes, or env vars through API/MCP responses | `redaction.py` exists for MCP response redaction. |

## SSRF and Outbound Access

`services/api/app/core/url_safety.py` rejects:

- Schemes other than `http` and `https`.
- Embedded username/password credentials.
- `localhost`, loopback, wildcard, metadata, and Kubernetes service hostnames.
- Literal or resolved IP addresses that are not globally routable.
- Redirect chains that exceed `DEFAULT_MAX_REDIRECTS`.
- Bodies larger than `DEFAULT_MAX_BODY_BYTES`.

The same ideas appear in MCP URL ingest safeguards in `services/mcp/kos_mcp/tools.py`.

## Secret Redaction

`services/mcp/kos_mcp/redaction.py` recursively redacts sensitive keys in dict/list responses before returning to MCP callers. API code also has `services/api/app/core/redaction.py` for server-side redaction helpers.

## What Is Not Defended

| Area | Status |
| --- | --- |
| Public internet hosting | Not documented as the default deployment target. Add HTTPS, secure cookies, stricter CORS, secret management, backups, and observability before exposing it. |
| Malicious file parsing | Extractors process untrusted files; there is no documented sandbox around parser libraries. |
| Full DNS rebinding protection | Code comments explicitly say URL safety does not fully mitigate DNS rebinding. |
| Multi-instance consistency | Redis/Postgres/Qdrant support services exist, but no distributed lock or HA deployment guide is documented. |
| AI correctness | AI outputs are generated suggestions, summaries, or drafts; evidence/provenance is required for trust. |

## Security Tests

| File | Coverage |
| --- | --- |
| `tests/unit/test_url_safety.py` | API URL safety rules. |
| `tests/worker/test_url_safety.py` | Worker URL safety behavior. |
| `tests/api/test_auth.py` | Registration/login/current user behavior. |
| `tests/api/test_mcp_auth.py` | Internal MCP token behavior. |
| `services/mcp/tests/test_tools.py` | MCP tool gates and redaction behavior. |
