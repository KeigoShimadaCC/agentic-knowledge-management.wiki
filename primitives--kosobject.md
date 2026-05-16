# KosObject

`KosObject` is the base SQLAlchemy model for `objects`.

| Field | Semantics |
| --- | --- |
| `id` | UUID primary key. |
| `user_id` | Owner; all user queries must scope by user. |
| `kind` | Application-validated discriminator. |
| `title` | Display title. |
| `description` | Optional summary. |
| `tags` | Text array. |
| `metadata_` / `metadata` | JSONB; SQLAlchemy uses `metadata_` because `metadata` is reserved. |
| `is_pinned` | User pin flag. |
| `is_archived` | Archive flag distinct from soft delete. |
| `ai_generated` | Marks AI-created derived objects and artifacts. |
| `deleted_at` | Soft delete marker. |

Pydantic schemas use aliases so external JSON exposes `metadata`, not `metadata_`.
