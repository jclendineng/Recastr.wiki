**Tools → Diagnostics → Database → Check Integrity** runs a SQLite integrity check and reports what it finds:

- **Quick check** (`PRAGMA quick_check`) - verifies every page's structure plus the search index. Seconds to a minute.
- **Full check** (`PRAGMA integrity_check`) - also cross-checks every index entry against its table. Considerably slower.

Both are read-only, so downloads and indexing keep running during a check. The check never repairs anything - what to do depends on what's damaged, and it's safest with Recastr stopped.

## Stop Recastr first: maintenance mode

Set `MAINTENANCE_MODE=true` on the container and restart it. Recastr then never starts - nothing has the database open - while the container stays up so you can `docker exec` into it. A small placeholder answers the web port (including `/healthcheck`) so health checks keep passing.

| Command | What it does |
| --- | --- |
| `/app/bin/db_backup [--no-compress] [dest]` | Raw backup of the database and its `-wal` file, zstd-compressed. Defaults to `/config/db/backups/recastr-<timestamp>.tar.zst`. Works even on a damaged database. |
| `/app/bin/db_check [file]` | Integrity and foreign-key check of the live database, or of a backup you pass. |
| `/app/bin/db_shell [sql]` | Raw `sqlite3` shell, or a one-shot query. **This can write.** |

**Always run `db_backup` before attempting a repair.**

## Search index damage

If the findings only name `media_items_search_index`, the damage is in the search index, which is rebuilt entirely from your media. This repair is lossless:

```bash
docker exec -it <container> /app/bin/db_shell "INSERT INTO media_items_search_index(media_items_search_index) VALUES('rebuild');"
```

## Anything else

Corruption in a real table has no in-place repair. Restore from a backup while in maintenance mode, deleting any stale `-wal`/`-shm` files next to the database, then run `/app/bin/db_check` to confirm it.

## Restart afterwards

Remove `MAINTENANCE_MODE` and restart. Repairing while Recastr is running doesn't clear the finding in the app - its open connections keep reporting the old damage until a restart - which is the main reason to repair with it stopped.
