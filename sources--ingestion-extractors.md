# Ingestion Extractors

Extractors live in `services/worker/kos_worker/extractors`. They convert user-provided or fetched sources into text, preview metadata, thumbnails, and source status updates.

| Extractor | Source types | Dependencies | Tests |
| --- | --- | --- | --- |
| `pdf.py` | `pdf` | `pypdf`, optional reportlab test fixtures | `tests/worker/test_pdf_extractor.py` |
| `image.py` | `image` | Pillow, filetype | `tests/worker/test_image_extractor.py` |
| `csv_ex.py` | `csv` | Python CSV/text handling | `tests/worker/test_csv_extractor.py` |
| `web.py` | `web` | `httpx`, BeautifulSoup, safe URL helper | `tests/worker/test_web_extractor.py` |
| `youtube.py` | `youtube` | `youtube-transcript-api` | `tests/worker/test_youtube_extractor.py` |
| `file_.py` | `file`, generic file-like inputs | filetype/text fallback behavior | worker tests |

## Worker State Transitions

```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> processing: worker starts
  processing --> ready: extraction succeeds
  processing --> error: extractor/client/parser error
  error --> pending: retry/reindex
```

Status is represented in `sources.ingestion_status` and `ingestion_jobs.status`. Errors should be persisted in `error_message` or job `error`, not hidden.

## Security Notes

All extracted text is untrusted. Web and YouTube inputs are external untrusted content; web fetches must pass URL safety. Uploaded files should never be executed. Parser libraries are not documented as sandboxed.
