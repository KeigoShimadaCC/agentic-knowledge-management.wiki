# Object Model

The object model centers on `KosObject` in `services/api/app/models/object.py`. Every visible knowledge item gets a row in `objects`; type-specific data goes into a specialization table or `objects.metadata`.

## Object Kinds

| Kind | Storage |
| --- | --- |
| `page` | `pages` |
| `asset` | `assets` |
| `source` | `sources` |
| `chat` | `chats` |
| `project` | `projects` |
| `resume_bullet_set` | `resume_bullet_sets` |
| `interview_story` | `interview_story_records` |
| `claim`, `task` | Generic `objects` rows with metadata |
| `note`, `bookmark`, `collection` | Reserved generic kinds |

`VALID_OBJECT_KINDS` lives in `core/object_kinds.py`. `objects.kind` is a `String(32)`, not a database enum, so validation is application-owned.

## Lifecycle

Objects are soft-deleted with `deleted_at`. Archive uses `is_archived`. Normal list/search flows exclude deleted records.
