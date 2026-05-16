# Auth and Sessions

KnowledgeOS uses local username/password auth and an httponly cookie named `kos_session`.

## Flow

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  participant P as Postgres
  B->>A: POST /api/v1/auth/register or /login
  A->>P: Store user and session token hash
  A-->>B: Set httponly kos_session cookie
  B->>A: Authenticated /api/v1 request
  A->>P: Hash cookie token and load session/user
  A-->>B: User-scoped response
```

## Interfaces

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/auth/register` | Create local user unless `ALLOW_OPEN_REGISTRATION=false`. |
| `POST /api/v1/auth/login` | Verify bcrypt password and create session. |
| `POST /api/v1/auth/logout` | Clear cookie and invalidate session. |
| `GET /api/v1/auth/me` | Return current user. |

`SESSION_SECRET` is currently reserved for future CSRF or signed URLs. Session integrity is DB-backed through random opaque tokens stored as SHA-256 hashes in `sessions.token_hash`.
