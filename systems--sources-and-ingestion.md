# Sources and Ingestion

Sources promote external material into first-class knowledge objects. A source has an `objects` row with `kind="source"` and a `sources` row with `source_type`, URL or asset reference, status, extracted text, thumbnail, preview data, and errors.

## Ingestion Flow

```mermaid
stateDiagram-v2
  [*] --> pending: POST /api/v1/sources
  pending --> running: worker claims job
  running --> ready: extractor succeeds
  running --> error: extractor fails
  error --> pending: retry/new job
```

## Source Types

| Type | Input | Extractor |
| --- | --- | --- |
| `pdf` | Uploaded PDF asset | `extractors/pdf.py` |
| `image` | Uploaded image asset | `extractors/image.py` |
| `csv` | Uploaded CSV asset | `extractors/csv_ex.py` |
| `youtube` | YouTube URL | `extractors/youtube.py` |
| `web` | HTTP/HTTPS URL | `extractors/web.py` |
| `file` | Generic uploaded file | `extractors/file_.py` |

API creation enqueues an RQ job through Redis. Worker completion enqueues search reindexing.
