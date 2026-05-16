# Sources and Integrations

Sources are user-provided or fetched content represented by `objects.kind = "source"` plus a `sources` specialization row. They are untrusted input.

| Integration/source | Type values | Trust tier | Auth | Parser/client | Notes |
| --- | --- | --- | --- | --- | --- |
| Uploaded PDF | `pdf` | User-provided untrusted file | Browser session | `kos_worker/extractors/pdf.py` using `pypdf` | Requires `asset_id`; text/page count are derived. |
| Uploaded image | `image` | User-provided untrusted file | Browser session | `kos_worker/extractors/image.py`, Pillow/filetype helpers | Stores dimensions/preview metadata where available. |
| Uploaded CSV | `csv` | User-provided untrusted file | Browser session | `kos_worker/extractors/csv_ex.py` | Extracted text/preview should not be trusted as code. |
| Generic file/audio/video | `file`, `audio`, `video` | User-provided untrusted file | Browser session | `file_.py` and file metadata paths | File bytes live under `LIBRARY_ROOT`; raw bytes are not streamed through MCP source reads. |
| Web URL | `web` | External untrusted network content | Browser session to create; outbound HTTP(S) fetch | `kos_worker/extractors/web.py`, `httpx`, BeautifulSoup | URL is validated for SSRF safety; no durable TTL cache is documented. |
| YouTube URL | `youtube` | External untrusted network/transcript content | Browser session to create; outbound transcript API | `kos_worker/extractors/youtube.py`, `youtube-transcript-api` | Transcript availability can fail based on video/caption settings. |
| OpenAI | AI service | External model/provider | `OPENAI_API_KEY` | `services/api/app/ai/client.py`, `services/api/app/services/*ai*` | Model output is untrusted and should be treated as generated content with provenance. |
| Qdrant | Vector index | Internal derived index | Local service | `services/api/app/search/qdrant_client.py` | Rebuildable from Postgres chunks. |
| Redis/RQ | Queue | Internal ephemeral state | Local service | API enqueue + worker consume | Jobs can be retried/rebuilt from canonical records. |
| MCP clients | Automation clients | External/untrusted callers | `MCP_INTERNAL_TOKEN`, allowlists, write gates | `services/mcp/kos_mcp` | Redaction and write gates protect API-side data. |

## Source Creation Rules

`SourceCreate` in `services/api/app/schemas/source.py` enforces two location rules:

| Source group | Required field |
| --- | --- |
| File-backed: `pdf`, `image`, `video`, `audio`, `csv`, `file` | `asset_id` |
| URL-backed: `youtube`, `web` | `url` |

URL-backed sources call `validate_safe_http_url` and reject non-HTTP(S), embedded credentials, blocked local/metadata hosts, non-global IP addresses, and overlong URLs.

## State and Cache Behavior

There is no documented TTL cache for sources. Extracted content is persisted in Postgres (`sources.extracted_text`, metadata fields) and files/raw payloads live under `LIBRARY_ROOT`. Qdrant vectors are derived from chunks and can be rebuilt.

## Test Fixtures

| Fixture/test area | Path |
| --- | --- |
| Worker extractor tests | `tests/worker/test_pdf_extractor.py`, `test_web_extractor.py`, `test_youtube_extractor.py`, `test_csv_extractor.py`, `test_image_extractor.py` |
| Source API tests | `tests/api/test_sources.py` |
| Search eval cases | `tests/fixtures/search_eval_cases.json` |
| Chat fixtures | `tests/fixtures/chats/*` |
