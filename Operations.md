## Host data and backups

The single `compose.yml` uses host bind mounts, not named Docker volumes. Its root
is `./data`, or the directory selected by `OMNIX_DATA_DIR`:

| Host folder | Contents |
| --- | --- |
| `app/` | Encryption key and initial administrator setup token |
| `postgres/` | PostgreSQL data files |
| `redis/` | Redis persistence files |
| `secrets/db/` | Database password |
| `secrets/redis/` | Redis password and server configuration |

The encryption key and database must be backed up as one recovery set. Losing the
key makes stored provider credentials unreadable. Restrict access to the entire
host data root. Neither that directory nor backups belong in Git or container
images. The default `data/` and `backups/` locations are ignored by both.

## Consistent backups

Stop writers, take a PostgreSQL dump, then stop the remaining stateful services
before copying their files. Example commands assume the default project directory:

```sh
docker compose stop api worker scheduler
mkdir -p backups
docker compose exec -T postgres pg_dump -U omnix -d omnix -Fc -f /tmp/omnix.dump
docker compose cp postgres:/tmp/omnix.dump ./backups/omnix.dump
docker compose stop postgres redis
```

Now archive the complete host data root, preserving owners, modes and symlinks on
Linux and protecting the backup on your host. A POSIX example for the default path:

```sh
sudo tar -czpf "backups/omnix-data-$(date +%Y%m%d-%H%M%S).tar.gz" -C data .
docker compose up -d --wait
```

If `OMNIX_DATA_DIR` is set, archive that directory instead of `data`. On Windows,
use a backup tool suitable for Docker Desktop's host-mounted storage and retain a
consistent PostgreSQL dump alongside the encryption key. Do not copy a live
PostgreSQL directory as a substitute for a consistent backup.

Test restoration into a separate host data directory and Compose project. Restore
all infrastructure secrets with the matching database; do not generate replacement
passwords or a new encryption key over the restored set. Never point destructive
test fixtures at a restored production database.

## Move an existing named-volume installation

Do this before starting the bind-mount version of Compose against an empty folder:

1. Record the old project and actual volume names with `docker inspect`/`docker volume ls`.
2. Stop API, worker and scheduler. Take a database dump and protect a copy of the
   existing encryption key and infrastructure secrets.
3. Stop PostgreSQL and Redis cleanly. Keep all old named volumes intact.
4. Choose an empty host data root. Copy the contents of the old volumes to the
   corresponding host folders. For the original `omnix-production` installation:

   | Old volume | New folder |
   | --- | --- |
   | `omnix-production_app-data` | `app/` |
   | `omnix-production_postgres-data` | `postgres/` |
   | `omnix-production_redis-data` | `redis/` |
   | `omnix-production_db-secret` | `secrets/db/` |
   | `omnix-production_redis-secret` | `secrets/redis/` |

5. Copy from stopped, read-only source mounts. Preserve ownership, permissions and
   file contents. PostgreSQL physical files require the same PostgreSQL major
   version; for a major upgrade use a supported dump/restore procedure instead.
6. Set `OMNIX_DATA_DIR` if needed and start `docker compose up -d --wait`.
7. Verify readiness, administrator sign-in, account/message counts and the existing
   provider registration. Restart once to check persistence.

Keep the original volumes and backup until the migrated installation has been
validated. Do not run `docker volume prune` or delete the old storage during the
cutover. If startup fails, stop the new containers, preserve the failed host data
for diagnosis and restore the original mounting configuration before rolling back.
Never mount an empty directory over data and assume Docker will copy it for you.

## Upgrade

Back up before upgrades. For source installations:

```sh
git pull --ff-only
docker compose up -d --build --wait
```

Image deployments set `OMNIX_IMAGE` to a chosen tag/digest and use
`docker compose up -d --no-build --pull always --wait`. Migrations run before the
API starts. Container rollback does not roll back a database migration. Keep the
same data root and matching secrets across upgrades. `docker compose down` does
not remove host data; manually deleting that directory does.

## Pipelines and health

Settings → Pipelines controls automatic sync, shows execution history and allows
individual dispatch. Sync retries with backoff. Unknown send outcomes never retry
automatically; check the provider Sent folder before resending. Persisted queued
records can be dispatched again after a broker interruption.

```sh
docker compose ps
docker compose logs --tail=80 api worker scheduler redis
```

Settings → System & storage shows database/schema/queue and recent worker status.
Readiness is `/api/health/ready`. Do not include credentials, pairing codes, tokens,
cookies or message bodies in shared logs.

## Redis persistence recovery

Stop Redis and back up the entire `redis/` host folder before any repair. Check a
copy with `redis-check-aof` using the manifest reported by Redis. Repair can discard
recent sessions and queue updates after the last valid byte. Assess that loss
before applying a repaired copy. Keep the original archive and verify Redis/API/
workers after restart. Never delete the host folder or weaken persistence checks
as a shortcut.

## Live events and push workers

Keep Redis, API, worker and scheduler running. Event streams deliver account-scoped invalidations after commits; polling is a fallback. Mail and notification delivery use durable records so a broker outage can be recovered. The Notifications screen exposes recent delivery status and Send test. Backups must include the database's encrypted Firebase sending registration with the matching encryption key. Revoke and rotate leaked sender credentials in the provider and upload replacements through Integrations.

Migration `0012` backfills existing Done tickets into the completed issue Archive. Reopening clears the archive marker; no issue content is deleted. Test upgrades against a separate backup restoration before production changes.
