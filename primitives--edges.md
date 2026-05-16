# Edges

`Edge` records connect two `objects` rows. They power backlinks, related-object traversal, citations, structured chat outputs, and career project evidence.

## Persistence

| Field | Type/behavior |
| --- | --- |
| `id` | UUID primary key. |
| `user_id` | FK to `users.id`. |
| `source_id` | FK to source `objects.id`. |
| `target_id` | FK to target `objects.id`. |
| `kind` | String edge kind. |
| `weight` | Float, default 1.0. |
| `metadata_` | JSONB column `metadata`. |
| `created_at` | Server timestamp. |
| `deleted_at` | Soft-delete timestamp. |

Unique constraint: `(source_id, target_id, kind)`.

## Edge Kinds

Canonical kinds: `links_to`, `cites`, `derives_from`, `mentions`, `supports`, `contradicts`, `related_to`, `summarizes`, `belongs_to_project`, `evidence_for`, `created_from`.

Legacy kinds: `link`, `embed`, `child`, `tag`, `related`, `citation`.

Aliases: `link -> links_to`, `related -> related_to`, `citation -> cites`.

## API Schemas

`EdgeCreate` accepts `source_id`, `target_id`, `kind`, optional `weight`, and `metadata`. `EdgeOut` serializes `metadata` from `metadata_`. `EdgeWithObjectsOut` includes source/target object summaries and direction. `RelatedObjectOut` returns traversal distance, score, and via edges.
