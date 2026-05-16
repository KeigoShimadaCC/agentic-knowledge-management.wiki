# Chat Import

Chat import turns ChatGPT, Claude-like Markdown, Markdown labels, and plain text transcripts into durable `chat` objects.

## Import Flow

1. `POST /api/v1/chats/import` accepts multipart file upload or pasted JSON/text.
2. `chat_parser.py` normalizes turns into role, author, content, timestamps, and metadata.
3. `chat_storage.py` writes raw content under `library/chats`.
4. The API creates `objects.kind="chat"` plus a `chats` row.
5. Import and restore enqueue normal search reindexing.

## Structured Summary Flow

Structured import is explicitly user-triggered:

1. `POST /api/v1/chats/{id}/structured-summary` generates and validates JSON.
2. The preview is stored on `chats.structured_summary` and audited.
3. `POST /api/v1/chats/{id}/structured-summary/apply` creates or reuses `claim` and `task` objects and edges back to the chat.

Concepts and suggested links remain in the summary unless a concrete object system exists.
