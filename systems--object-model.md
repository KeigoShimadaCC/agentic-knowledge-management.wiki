# Object Model

The object model gives all first-class user knowledge a shared identity, ownership field, title/tags/metadata, timestamps, and soft-delete/archive behavior.

## Composition

```mermaid
erDiagram
  users ||--o{ objects : owns
  objects ||--o| pages : specializes
  objects ||--o| assets : specializes
  objects ||--o| sources : specializes
  objects ||--o| chats : specializes
  objects ||--o| projects : specializes
  objects ||--o| resume_bullet_sets : specializes
  objects ||--o| interview_story_records : specializes
  objects ||--o{ chunks : indexed_as
  objects ||--o{ edges : source
  objects ||--o{ edges : target
```

## Public Surface

| Surface | Files |
| --- | --- |
| REST | `services/api/app/api/v1/objects.py`, domain routers for specializations |
| Service logic | `services/api/app/services/object_service.py`, specialization services |
| Schemas | `services/api/app/schemas/object.py` |
| Frontend | `apps/web/src/lib/api.ts`, `useObjects.ts`, list/detail components |
| Tests | `tests/api/test_objects.py`, archive/restore tests |

## State Transitions

```mermaid
stateDiagram-v2
  [*] --> Active
  Active --> Archived: archive route / is_archived=true
  Active --> Deleted: delete route / deleted_at set
  Archived --> Active: restore
  Deleted --> Active: restore
```

Hard deletes are not the normal user-facing behavior. Preserve soft delete semantics when changing object services.

## Modification Rules

Add a new first-class item by adding an object kind, specialization table/model if needed, schemas, service functions that create both rows, router endpoints, frontend types/helpers, and tests. Keep `metadata` alias behavior intact.
