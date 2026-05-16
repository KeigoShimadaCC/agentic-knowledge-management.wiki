# Restore and Backup Runbook

## Symptom

You need a backup before risky work, need to identify canonical state, or need to reason about restoring a local KnowledgeOS instance.

## Likely Causes

| Cause | What it means |
| --- | --- |
| Local phase work is risky | Capture Postgres and `LIBRARY_ROOT` before migrations or data-shape changes. |
| Qdrant data is missing | Qdrant is derived and can be rebuilt from Postgres chunks. |
| Library files are missing | Uploaded files/raw chats/extracted files live under `LIBRARY_ROOT`; Postgres alone is incomplete. |

## Commands to Verify

```bash
docker compose -f infra/docker-compose.yml ps
bash scripts/backup.sh
ls -lah ~/KnowledgeOS/backups
```

`scripts/backup.sh` writes a timestamped directory under `~/KnowledgeOS/backups/<YYYYmmdd-HHMMSS>`.

## What the Backup Contains

| File | Meaning |
| --- | --- |
| `postgres.dump` | `pg_dump -Fc` custom-format logical backup for the configured Postgres DB. |
| `library.tar.gz` | Compressed copy of `LIBRARY_ROOT`, excluding `tmp/`. |
| `qdrant-snapshot.json` | Best-effort Qdrant snapshot metadata. |
| `qdrant-snapshot-skipped.txt` | Written when Qdrant collection/service is unavailable. |
| `README.txt` | Backup contents and canonical-state note. |

## Source Files to Inspect

| File | Why |
| --- | --- |
| `scripts/backup.sh` | Backup behavior and paths. |
| `infra/docker-compose.yml` | Service names, ports, volumes, and `LIBRARY_ROOT` binding. |
| `services/api/app/config.py` | `DATABASE_URL`, `LIBRARY_ROOT`, `QDRANT_COLLECTION`. |

## Safe Fix Path

1. Run `bash scripts/backup.sh`.
2. Confirm `postgres.dump` exists and is non-empty.
3. Confirm either `library.tar.gz` or `library-missing.txt` exists.
4. Treat Postgres plus library tarball as canonical.
5. Rebuild Qdrant/search later using [Reindex Search](runbooks--reindex-search).

## Unsafe Actions to Avoid

| Avoid | Reason |
| --- | --- |
| Deleting `LIBRARY_ROOT` | It contains canonical uploaded/raw files. |
| Treating Qdrant as the only search source | Qdrant is rebuildable derived state. |
| Running destructive Docker volume deletion without a backup | It can remove canonical Postgres data. |
| Restoring only Qdrant | It does not restore objects, sessions, sources, or files. |

## Related Validation

```bash
curl -sf http://127.0.0.1:8001/api/v1/health
docker logs kos-api
docker logs kos-worker
```

Related pages: [Deployment](deployment), [Data Models](reference--data-models), [Known Limitations](reference--known-limitations).
