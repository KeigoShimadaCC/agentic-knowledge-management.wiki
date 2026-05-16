# Ingestion Extractors

| Source Type | File | Behavior |
| --- | --- | --- |
| `pdf` | `extractors/pdf.py` | Uses `pypdf` for page text and page count; optional thumbnail attempt. |
| `image` | `extractors/image.py` | Uses Pillow for dimensions, EXIF-aware orientation, thumbnails. |
| `csv` | `extractors/csv_ex.py` | Uses Python `csv`; extracts headers, row count, preview rows. |
| `youtube` | `extractors/youtube.py` | Uses oEmbed metadata and `youtube-transcript-api` when captions exist. |
| `web` | `extractors/web.py` | Uses safe `httpx` fetch and BeautifulSoup for title, metadata, body text. |
| `file` | `extractors/file_.py` | Uses `filetype` to delegate to PDF/image where possible, otherwise generic metadata. |

Extractor failures should return structured error metadata and mark source ingestion `error`; they should not crash the worker process.
