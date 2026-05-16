# KosObject

`KosObject` in `services/api/app/models/object.py` is the universal base record for first-class knowledge items.

## Persistence

| Field | Type/behavior |
| --- | --- |
| `id` | UUID primary key. |
| `user_id` | FK to `users.id`, cascade delete. |
| `kind` | String validated by `VALID_OBJECT_KINDS`. |
| `title` | Text, server default empty string. |
| `description` | Optional text. |
| `tags` | Postgres array of strings, default `{}`. |
| `metadata_` | SQLAlchemy attribute mapped to JSONB column `metadata`, default `{}`. |
| `is_pinned` | Boolean, default false. |
| `is_archived` | Boolean, default false. |
| `ai_generated` | Boolean, default false. |
| `created_at`, `updated_at` | Server timestamps. |
| `deleted_at` | Soft-delete timestamp. |

## Valid Kinds

`page`, `asset`, `note`, `bookmark`, `collection`, `source`, `chat`, `claim`, `task`, `project`, `resume_bullet_set`, `interview_story`.

## API Schemas

| Schema | Fields |
| --- | --- |
| `ObjectCreate` | `kind`, `title`, `description`, `tags`, `metadata` alias. |
| `ObjectUpdate` | Optional `title`, `description`, `tags`, `metadata`, `is_pinned`, `is_archived`. |
| `ObjectOut` | Object fields plus `ai_generated`, timestamps, `deleted_at`. |
| `IndexStatusOut` | `object_id`, `total_chunks`, `embedded_count`, `status`, `last_embedded_at`. |

## Specialization Pattern

Pages, assets, sources, chats, projects, resume bullet sets, and interview stories use the same UUID as a row in their specialization table. Service functions must update the base object and specialization together.
