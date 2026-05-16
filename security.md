# Security

KnowledgeOS is local-first but still treats user inputs, fetched web content, and agent outputs as untrusted.

## Boundaries

| Boundary | Rule |
| --- | --- |
| Filesystem | Application file writes stay under `LIBRARY_ROOT`. |
| Deletes | User-owned data uses soft deletes. |
| Sessions | Browser auth uses httponly `kos_session`; only token hashes are stored. |
| MCP | Disabled by default; requires `MCP_ENABLED=true` and internal token. |
| MCP writes | Disabled by default; require `MCP_ALLOW_WRITE_TOOLS=true`, rate limits, audit. |
| URL ingestion | SSRF defenses in `validate_safe_http_url` reject non-HTTP(S), credentials, localhost, private/non-global IPs, and blocked metadata hosts. |
| Secrets | secret redaction prevents API keys, session secrets, internal tokens, and password hashes from appearing in API or MCP responses. |
| AI | External AI calls happen only on explicit AI-backed features. |

## Not Defended

This is not a multi-tenant SaaS hardening model. It assumes a trusted local machine and loopback-only services. LAN exposure, public hosting, and arbitrary remote users require additional review.
