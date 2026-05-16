# Sources

This page covers input sources and external integrations, not the `sources` table alone.

| Integration | Trust / Boundary | Code |
| --- | --- | --- |
| File upload | User-provided, stored under `LIBRARY_ROOT` | `api/v1/assets.py`, `core/storage.py`, `core/library.py` |
| Source URLs | Untrusted external HTTP(S) | `core/url_safety.py`, `extractors/web.py`, `extractors/youtube.py` |
| OpenAI | External AI provider, opt-in | `ai/client.py`, `search/embedding.py` |
| Qdrant | Local rebuildable vector index | `search/qdrant_client.py` |
| Redis/RQ | Local transient queue/rate-limit state | `source_service.py`, `rate_limit.py`, worker tasks |
| Docker Compose | Local runtime wiring | `infra/docker-compose.yml` |
| Test fixtures | Controlled local input | `tests/fixtures`, `apps/web/src/test/msw` |

External fetched and user-provided content is untrusted. Do not render fetched snippets as HTML and do not fetch URLs without SSRF-oriented safety validation.
