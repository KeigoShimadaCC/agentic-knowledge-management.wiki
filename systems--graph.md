# Graph

The graph is stored in Postgres `edges`; Kuzu is documented as a future derived index, not a current runtime dependency.

## Edge Kinds

Canonical kinds are `links_to`, `cites`, `derives_from`, `mentions`, `supports`, `contradicts`, `related_to`, `summarizes`, `belongs_to_project`, `evidence_for`, and `created_from`.

Legacy accepted kinds are `link`, `embed`, `child`, `tag`, `related`, and `citation`. Aliases exist for `link -> links_to`, `related -> related_to`, and `citation -> cites`.

## Public Surface

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/edges` | Create or restore unique source-target-kind edge. |
| `GET /api/v1/edges` | List edges by optional filters. |
| `DELETE /api/v1/edges/{edge_id}` | Soft-delete edge. |
| `GET /api/v1/objects/{id}/edges` | Object-centered edge list. |
| `GET /api/v1/objects/{id}/backlinks` | Incoming edges. |
| `GET /api/v1/objects/{id}/related` | Depth-1 or depth-2 related traversal. |

Frontend graph entry points include `GraphPanel`, `BacklinksPanel`, `RelatedPanel`, `ObjectPicker`, and `LinkToModal`.
