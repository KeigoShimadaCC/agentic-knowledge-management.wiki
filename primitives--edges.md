# Edges

Edges connect two objects for graph traversal and evidence.

| Field | Semantics |
| --- | --- |
| `source_id` | Origin object. |
| `target_id` | Target object. |
| `kind` | Relationship kind validated by `core/edge_kinds.py`. |
| `weight` | Numeric confidence/ranking weight. |
| `metadata` | JSONB relationship metadata. |
| `deleted_at` | Soft delete marker. |

The database has a uniqueness constraint over `(source_id, target_id, kind)`. Creating a duplicate edge is idempotent and can restore a soft-deleted duplicate.

Common relationships: `page -> source` with `cites`, `source -> asset` with `derives_from`, object-to-project evidence with `belongs_to_project`.
