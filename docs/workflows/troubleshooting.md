# Troubleshooting

Common issues and their solutions.

---

## Quick Diagnostics

Run these commands first:

```bash
# Check overall status
dango status

# Validate configuration
dango validate

# Check specific source
dango info --source my_source
```

---

## DuckDB Locks

### Symptom

Sync or dbt run fails with a message like this, or with "Could not acquire DbtLock":

```text
Another Dango process is using the warehouse (PID 12345): a sync, dbt run, notebook, web server or MCP session. Wait for it to finish, then run the command again. Run `dango status` to see what is running.
```

The process number is shown only when it is known.

### Cause

DuckDB allows only one writer process at a time. Dango enforces this with `DbtLock`, a file lock at `.dango/state/dbt.lock`. The lock holder's details are stored in `.dango/state/dbt.lock.json`:

```json
{
  "pid": 12345,
  "source": "stripe",
  "operation": "sync",
  "started_at": "2026-05-15T10:30:00",
  "hostname": "my-laptop"
}
```

### Diagnosis

```bash
# Check if a lock file exists
cat .dango/state/dbt.lock.json

# Check if the holding process is still running
ps -p <pid_from_json>
```

### Resolution

**If another sync is legitimately running** — wait for it to finish. Web UI syncs wait up to 5 minutes automatically.

**If the process crashed and left a stale lock:**

```bash
# Remove the stale lock files
rm .dango/state/dbt.lock .dango/state/dbt.lock.json

# Retry your operation
dango sync
```

!!! warning "Only Remove Locks If the Process Is Dead"
    Check `ps -p <pid>` first. Removing a lock while a sync is running can cause data corruption from concurrent DuckDB writes.

**DuckDB `read_only` does not prevent locks.** Even a `read_only=True` Python connection acquires a shared lock that blocks exclusive (write) locks from other processes. For Metabase, Dango uses a Docker `:ro` volume mount as the actual guard. For notebooks, use `dango snapshot db` to create an isolated read-only copy.

See [DuckDB Single-Writer](../core-concepts/duckdb.md) for the full locking model.

---

## OAuth Token Expiry

### Symptom

Sync fails with "Invalid token", "Token expired", or "Unauthorized" errors for OAuth-authenticated sources.

### Cause

OAuth tokens have limited lifetimes. Behavior varies by provider:

| Provider | Token Lifetime | Refresh |
|----------|---------------|---------|
| Google (Sheets, Analytics, Ads) | 1 hour | **Automatic** — dlt refreshes using the stored refresh token |
| Facebook (Ads) | 60 days | **Manual** — must re-authenticate before expiry |

### Diagnosis

```bash
# Check OAuth status for all sources
dango oauth check
```

This shows token validity, expiry dates, and warnings for tokens expiring within 7 days.

### Resolution

**Google sources** — tokens auto-refresh. If sync still fails:

```bash
# Re-authenticate to get a fresh refresh token
dango oauth setup google_sheets
```

**Facebook sources** — tokens expire after 60 days and cannot be auto-refreshed:

```bash
# Re-authenticate before the token expires
dango oauth setup facebook_ads
```

!!! tip "Set a Calendar Reminder"
    Facebook tokens expire silently after 60 days. Set a recurring reminder to run `dango oauth setup facebook_ads` before expiry.

See [OAuth](../security/oauth.md) for full provider details.

---

## Deploy Failures

### Symptom

`dango deploy` or `dango remote push` fails partway through.

### Cause

Cloud deployment has 10 sub-steps. Failures can occur at any step:

1. Generate SSH key pair
2. Upload SSH key to DigitalOcean
3. Provision droplet
4. Create firewall
5. Server setup (install Docker, Caddy, Python, systemd)
6. Sync project files
7. Push secrets
8. Create admin + enable auth
9. Setup backups (optional)
10. Start services + health check + initial sync

### Diagnosis

```bash
# Check server status
dango remote status

# View recent server logs
dango remote logs

# Check deploy history
dango remote history
```

### Common Failures and Fixes

**SSH timeout (step 5-6)**:
```bash
# Verify SSH connectivity
ssh -i .dango/cloud_key root@<droplet-ip> echo "Connected"

# If firewall is blocking, check DigitalOcean console
```

**Quota exceeded (step 3)**: Check your DigitalOcean account limits. The default droplet size is `s-2vcpu-4gb`.

**Docker build timeout (step 10)**: Docker image pulls can be slow on small droplets. The default timeout is 300 seconds. If builds consistently fail, try a larger droplet size.

**Health check fails (step 10)**: Services started but `/api/health` didn't respond in time.
```bash
# Check what's running on the server
dango remote status

# View application logs
dango remote logs
```

**Rollback after failure:**
```bash
# If a deploy fails after backup was taken, the backup is preserved
# Redeploy after fixing the issue
dango remote push
```

For full deployment documentation, see [DigitalOcean Deployment](../deployment/digitalocean.md).

---

## Port Conflicts

### Symptom

`dango start` fails with "Address already in use" or services don't respond.

### Cause

Another process is using one of Dango's ports.

### Diagnosis

Check each port:

```bash
# Web UI / API (default 8800)
lsof -i :8800

# Metabase (default 3000)
lsof -i :3000

# dbt docs (default 8081)
lsof -i :8081

# Marimo notebooks (default 7805)
lsof -i :7805
```

### Resolution

**Option 1: Stop the conflicting process**

```bash
# Kill the process using the port
kill <PID>
```

**Option 2: Change the port in Dango**

```yaml
# .dango/project.yml
platform:
  port: 8801            # Default: 8800
  metabase_port: 3001   # Default: 3000
  dbt_docs_port: 8082   # Default: 8081
  marimo_port: 7806     # Default: 7805
```

Then restart: `dango stop && dango start`

---

## Sync Queuing

### Symptom

Clicking "Sync Now" in the web UI shows "Another sync in progress" or sync hangs for several minutes before failing.

### Cause

DuckDB's single-writer constraint means only one sync can run at a time. There is no queue — concurrent sync attempts either wait or fail.

| Trigger | Behavior |
|---------|----------|
| CLI (`dango sync`) | Fails immediately if lock is held |
| Web UI (Sync Now) | Waits up to **5 minutes** for the lock, then fails |
| Scheduler | Waits up to **5 minutes** for the lock, then fails |

### Diagnosis

```bash
# Check what's holding the lock
cat .dango/state/dbt.lock.json

# Check sync status
dango status
```

### Resolution

**Wait for the current sync to finish.** The web UI shows real-time progress via WebSocket.

**If the lock is stale** (process crashed), see [DuckDB Locks](#duckdb-locks) above.

**Schedule syncs to avoid overlap.** If multiple sources sync on overlapping schedules, stagger their cron expressions. Use `dango schedule add` (interactive wizard) to create schedules with different times:

- Source 1: every 6 hours starting at midnight (`0 0,6,12,18 * * *`)
- Source 2: every 6 hours starting at 1 AM (`0 1,7,13,19 * * *`)

---

## Schema Drift

### Symptom

After a sync, dbt transformations are skipped with a message about schema drift requiring attention.

### Cause

Dango runs a post-sync hook that compares the current schema against a stored baseline. When it detects **breaking changes**, it blocks dbt to prevent SQL errors from running against a changed schema.

**Breaking changes** (block dbt):
- Column removed
- Column type changed

**Additive changes** (logged, don't block):
- New column added

### Diagnosis

```bash
# View drift report for all sources
dango governance drift-report

# Check which sources need attention
dango governance drift-report --needs-attention
```

### Resolution

Review the drift report and accept the new schema:

```bash
# Accept the current schema as the new baseline
dango governance accept my_source
```

After accepting, the next sync will run dbt normally.

??? info "How Schema Drift Detection Works"
    The post-sync hook compares column names and types in `raw_{source}` schemas against a stored baseline. When breaking drift is detected, the baseline is NOT updated (frozen state) — the same breaking events are re-detected on every sync until you explicitly accept. This prevents dbt from silently running against a schema it wasn't designed for.

For full details, see [Schema Drift](../scheduling-monitoring/schema-drift.md).

---

## Metabase Connection Issues

### Symptom

Metabase shows "Database connection failed", tables don't appear, or queries return errors.

### Diagnosis

```bash
# Check if Metabase container is running
docker ps | grep metabase

# Check Metabase container logs
docker logs $(docker ps -q --filter name=metabase)

# Verify DuckDB file exists
ls -la data/warehouse.duckdb
```

### Common Issues and Fixes

**Docker container not running:**
```bash
dango stop
dango start
```

**Tables not showing after sync:**
```bash
# Force Metabase to re-scan the database schema
dango metabase refresh
```

**Driver version mismatch:**
If you see errors about incompatible database files, the DuckDB Python library and Metabase JDBC driver versions have diverged. Check `dango status` for version alignment warnings. See [Metabase Workflows > DuckDB Driver Version](metabase-workflows.md#duckdb-driver-version).

**SSO / login issues:**
Dango bridges authentication to Metabase automatically. If SSO fails:

1. Check that `dango start` completed without auth errors
2. Verify `.dango/auth.db` exists
3. Try restarting: `dango stop && dango start`

**DuckDB locked by Metabase (cloud):**
On cloud deployments, the Docker volume mount should be `:ro`. If Metabase is holding a write lock, verify the Docker Compose configuration uses a read-only mount.

---

## WebSocket Issues

### Symptom

The web UI shows stale data, sync progress doesn't update in real time, or you see "Connection lost — try refreshing your browser".

### Cause

WebSocket connections can drop due to network interruptions or proxy timeouts.

### Resolution

**Refresh the browser.** This re-establishes the WebSocket connection and fetches the latest state.

**Proxy/reverse proxy timeout:** If using Caddy or nginx in front of Dango, ensure WebSocket upgrade headers are passed through. Dango's default Caddy configuration handles this automatically.

---

## Guard Rails

### Symptom

`dango start` or `dango remote push` shows warnings or requires confirmation.

### Cause

Dango includes safety checks to prevent common mistakes.

### Warning: "This looks like a cloned project"

**Trigger:** Project has `sources.yml` but no `warehouse.duckdb` — typical after `git clone`.

**Fix:** Run `dango sync` to load data before starting.

### Warning: "This project is deployed to {target}"

**Trigger:** Starting locally when a cloud deployment exists.

**What it means:** Your local instance is completely separate from the cloud. Changes here don't affect the cloud server.

**Skip the prompt:**
```bash
dango start --yes
```

### Warning: Git guardrails on deploy

**Trigger:** `dango remote push` when not on the expected branch or with uncommitted changes.

**Skip with explicit flags:**
```bash
# Deploy from a non-main branch
dango remote push --allow-branch

# Deploy with uncommitted changes
dango remote push --allow-dirty

# Override an existing deploy lock (not recommended)
dango remote push --force
```

---

## Sync Issues

### Sync Fails Immediately

**Symptom**: `dango sync` fails without starting

**Check configuration**:
```bash
dango validate
```

**Common causes**:

| Error | Solution |
|-------|----------|
| "Source not found" | Check source name in `sources.yml` |
| "Invalid configuration" | Review source-specific settings |
| "Missing credentials" | Check `.dlt/secrets.toml` |

### Sync Hangs or Times Out

**Symptom**: Sync runs but doesn't complete

**Solutions**:

```bash
# Enable debug logging
RUNTIME__LOG_LEVEL=DEBUG dango sync my_source

# Reduce scope with date range
dango sync my_source --since 2024-01-01
```

### Partial Sync / Missing Data

**Symptom**: Some records not appearing

**Check**:
1. Date range filters in source config
2. API rate limits (check logs)
3. Incremental state issues

**Reset incremental state**:
```bash
# Force full refresh
dango sync my_source --full-refresh
```

---

## Authentication Issues

### API Key Invalid

**Symptom**: 401/403 errors during sync

**Check**:
```bash
# Verify secrets file exists and has values
cat .dlt/secrets.toml
```

**Common issues**:
- Key copied with extra whitespace
- Wrong key (test vs live)
- Key revoked or expired

### Google OAuth "Access Denied"

**Symptom**: Can't complete OAuth flow

**Solutions**:
1. Ensure correct scopes are enabled in Google Cloud Console
2. Check OAuth consent screen configuration
3. Verify redirect URI matches exactly

---

## dbt Issues

### Models Fail to Run

**Symptom**: `dango run` fails with SQL errors

**Debug**:
```bash
# Get detailed error
cd dbt && dbt run --select failing_model --debug

# Check compiled SQL
cat dbt/target/compiled/*/models/**/failing_model.sql
```

**Common causes**:

| Error | Solution |
|-------|----------|
| "Relation does not exist" | Run `dango sync` first |
| "Column not found" | Source schema changed — check [Schema Drift](#schema-drift) |
| "Syntax error" | Review SQL in model file |

### Staging Models Not Generated

**Symptom**: No models in `dbt/models/staging/`

**Check**:
```bash
# Verify sync completed
dango status

# Manually trigger generation
dango generate
```

### Circular Dependencies

**Symptom**: "Circular dependency" error

**Solution**:
1. Check model refs: `grep -r "ref(" dbt/models/`
2. Draw dependency graph: `dbt docs generate && dbt docs serve`
3. Refactor to break cycle

---

## Database Issues

### DuckDB Connection Failed

**Symptom**: Can't connect to database

**Check**:
```bash
# Verify file exists
ls -la data/warehouse.duckdb

# Test connection
duckdb data/warehouse.duckdb "SELECT 1"
```

**Solutions**:
```bash
# If corrupted, restore from backup
cp backups/warehouse.duckdb data/

# Or clean and re-sync
dango db clean
dango sync
```

### Disk Space Full

**Symptom**: Sync or queries fail with disk errors

**Check**:
```bash
df -h .
du -sh data/
```

**Solutions**:
```bash
# Remove old backups
rm -rf backups/*.duckdb

# Clean database
dango db clean

# Compact DuckDB
duckdb data/warehouse.duckdb "VACUUM"
```

---

## Docker Issues

### Containers Won't Start

**Symptom**: `dango start` fails

**Check**:
```bash
# Docker running?
docker info

# Port conflicts?
lsof -i :3000  # Metabase
lsof -i :8800  # Web UI
```

**Solutions**:
```bash
# Clean Docker state
docker system prune

# Remove Dango containers
docker rm -f $(docker ps -aq --filter name=dango)

# Retry
dango start
```

### Out of Memory

**Symptom**: Containers killed, OOM errors

**Solution**: Increase Docker memory in Docker Desktop settings.

---

## Log Locations

### Finding Logs

| Component | Location |
|-----------|----------|
| Dango CLI | `.dango/logs/` |
| Audit log | `.dango/logs/audit.jsonl` |
| Sync status | `.dango/state/sync_status_*.json` |
| dlt pipelines | `.dlt/pipelines/*/runtime.log` |
| dbt | `dbt/logs/` |
| Metabase | `docker logs metabase` |

### Reading Logs

```bash
# Recent Dango logs (JSON lines format)
ls -lt .dango/logs/ | head -5
cat .dango/logs/activity.jsonl | tail -20

# dbt logs
cat dbt/logs/dbt.log | tail -100

# Search for errors
grep -i "error" .dango/logs/activity.jsonl
```

---

## Getting Help

### Gather Information

Before asking for help, collect:

```bash
# Version info
dango --version
dbt --version
python --version

# Configuration (sanitize secrets!)
cat .dango/sources.yml
cat .dango/project.yml

# Error logs
cat .dango/logs/activity.jsonl | tail -50
```

### Support Channels

1. **GitHub Issues**: [github.com/getdango/dango/issues](https://github.com/getdango/dango/issues)
2. **Discussions**: [github.com/getdango/dango/discussions](https://github.com/getdango/dango/discussions)

### Issue Template

````markdown
**Describe the issue**
What happened vs what you expected

**Steps to reproduce**
1. Run `dango ...`
2. See error

**Environment**
- Dango version: X.X.X
- OS: macOS/Linux/Windows
- Python version: X.X

**Logs**
```
Paste relevant log output
```

**Configuration** (sanitize secrets!)
```yaml
Paste relevant config
```
````

---

## Common Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| "Source not enabled" | Source disabled in config | Set `enabled: true` |
| "Pipeline failed" | dlt sync error | Check dlt logs |
| "Compilation error" | dbt SQL invalid | Check model SQL |
| "Connection refused" | Service not running | Run `dango start` |
| "Permission denied" | File access issue | Check file permissions |
| "Dango does not sync a project here" | Project is in the home folder | See [the project is in your home folder](#sync-stopped-the-project-is-in-your-home-folder) |
| "which uses the same dlt pipeline" | Another source on the same pipeline is syncing | See [a sync waits for another source](#a-sync-waits-for-another-source-then-is-refused) |
| "Rate limit exceeded" | API throttling | Wait and retry |
| "Could not acquire DbtLock" | Another sync running | See [DuckDB Locks](#duckdb-locks) |
| "Schema drift requires attention" | Breaking schema change | See [Schema Drift](#schema-drift) |
| "has no saved sync position for it" | Saved sync state is missing | See [no saved sync position](#sync-stopped-no-saved-sync-position) |
| "its dataset_name changed from" | Source moved to another dataset | See [moved to another dataset](#sync-stopped-the-source-moved-to-another-dataset) |
| "Plain syncs of '...' are stopped" | An earlier load failed part-way | See [load failed part-way](#sync-stopped-an-earlier-load-failed-part-way) |
| "A restore ... did not finish" | A restore was interrupted | See [restore did not finish](#sync-stopped-a-restore-did-not-finish) |
| "OAuth token expired" | Token needs refresh | See [OAuth Token Expiry](#oauth-token-expiry) |

---

## Cloud API Provider IP Blocking

### Symptom

A data source works locally but returns 403 errors when syncing on a cloud deployment.

### Cause

Some API providers (e.g., chess.com) block requests from cloud provider IP ranges (DigitalOcean, AWS, GCP) to prevent scraping. Your local IP is allowed, but your server's IP is not.

### Resolution

- **Try a different data source** for initial cloud testing
- **Contact the API provider** about allowlisting your server's IP address
- **Use a residential proxy** if the provider offers no allowlisting mechanism

This is not a Dango issue — it affects any tool making API calls from cloud infrastructure.

---

## Syncs Dango stops to protect your data

Dango 1.0.15 stops a sync in a few situations where carrying on would load rows twice, skip rows or remove another source's rows. A stopped sync loads nothing. The message says why and which command to run. Do not delete folders under `.dlt/` to get past a stop: it does not help, and on a server it makes the next sync load rows a second time.

!!! note "Where Dango keeps its sync positions"
    Dango remembers how far each source has been read in `<project>/.dlt/pipelines`. Dango 1.0.14 and earlier kept these positions in one folder for the whole computer (`~/.dlt/pipelines`), so two projects with a source of the same name shared one. In 1.0.15 each project has its own folder. The first sync after you upgrade copies the positions that belong to this project into it and prints which ones; the old folder is left as it was. The folder has its own `.gitignore` so it is never committed. Dango's backup archives do not include it. Do not edit or delete the project's folder.

    You can delete `~/.dlt/pipelines/<name>` once every project on this computer that used it has synced with 1.0.15. Delete it sooner and a project that has not synced yet has no position to copy, so its sync stops (see below) until a full refresh. Keep it if you may go back to 1.0.14 without `DLT_DATA_DIR` (see [Limitations](../reference/limitations.md#known-issues-in-1015)).

### Sync stopped: no saved sync position

**Symptom:** a sync fails with "was not synced: the warehouse already holds its data (...), but this project has no saved sync position for it". Nothing was loaded.

**Cause:** the warehouse already has rows for this source, but this project has no record of how far they were read. Starting from the beginning would load rows that are already there a second time. This happens when the project folder was copied or moved without `.dlt/pipelines`, when the position was made by another project folder (before 1.0.15 every project on a computer kept its positions together), or when the folder was deleted.

**Resolution:** run a full refresh of that source. It reloads every table from the source and replaces the old rows:

```bash
dango sync my_source --full-refresh
```

Rows the source no longer returns are lost, so check first that it can still return everything you need. If the message says the warehouse could not be read, run the sync again when nothing else is using the warehouse.

A source whose tables are all replaced on every sync, or merged on a primary key, is not stopped, because loading it again changes nothing. A full refresh is never stopped by this check. See [Limitations](../reference/limitations.md#sync-positions-and-restores-in-1015) for where the check does not apply.

### Sync stopped: the saved sync position is out of date

**Symptom:** a sync fails with "was not synced: neither this project's saved sync position (...) nor the one in ~/.dlt/pipelines/... is the position the warehouse last loaded", or "... cannot be used in its place". Nothing was loaded. After going back to 1.0.14 and upgrading again you may instead see a note "continuing from the saved sync position in ~/.dlt/pipelines/...: it is the one the warehouse last loaded": that sync is correct and needs nothing.

**Cause:** Dango 1.0.14 ran on this project (or the machine-wide folder was changed by hand) after 1.0.15 saved its position, and neither position is the one the warehouse last loaded, or the newer one was made in another project folder, is a link or cannot be read.

**Resolution:** run `dango sync my_source --full-refresh` (rows the source no longer returns are lost). If the message says the warehouse could not be read, run the sync again when no other sync, dbt run or tool is writing it. This check does not run on a server.

### Sync stopped: the source moved to another dataset

**Symptom:** a sync fails with "its dataset_name changed from X to Y, and X still holds its table(s) ...". Nothing was loaded.

**Cause:** you changed the `dataset_name` of a `dlt_native` source. A normal sync carries on from the saved position and would load only new rows into the new dataset, which would then lack the rows loaded so far. If another source also loads into the old dataset, those old rows are the only copy of this source's history, and a later full refresh of the other source could remove them.

**Resolution:** run `dango sync my_source --full-refresh`, which loads all of the source's rows into the new dataset, or set `dataset_name` back to the old value. If the message says the warehouse could not be read, run the sync again when nothing else is using it.

### Sync stopped: an earlier load failed part-way

**Symptom:** a sync fails with "Plain syncs of 'my_source' are stopped: an earlier sync's load failed for good after part of it was written to the warehouse". The message lists the tables that may hold rows twice or lack rows, and the load id of the rows that were written (column `_dlt_load_id`). After a sync that failed once its load was written (for example the Metabase restart or a check after the load failed), the text says instead "an earlier sync failed after its load was written to the warehouse, and the position from before that sync was put back"; the resolution is the same.

**Cause:** one table of a load failed for good (dlt does not retry it) after other tables had already been written. Whichever saved position the next plain sync used would either store the written rows a second time or skip the rows that failed.

**Resolution:** fix the cause shown in the source's sync history (a permission problem, a full disk, a column the warehouse rejects), then run:

```bash
dango sync my_source --full-refresh
```

This reloads the tables, which repairs them, and plain syncs run again. Rows the source no longer returns are lost. The message also names the stop file: deleting only that file lets plain syncs run again without a refresh, but rows that did not load may stay missing and rows may be stored twice. If several sources share one dlt `pipeline_name`, a full refresh is refused; the message then tells you to give each source its own `pipeline_name` first.

### Sync stopped: a restore did not finish

**Symptom, on your computer:** a sync fails with "A `dango backup restore` of this project did not finish". **On a server:** a sync fails with "A restore of this server did not finish", `dango remote status` prints "Restore not finished" in red, and the MCP `remote_status` tool returns `restore_unfinished`.

**Cause:** a restore replaced the warehouse but was killed, or lost its connection, before it put the saved sync positions back in step. Syncing now could skip or duplicate rows.

**Resolution:**

- On your computer: run `dango stop`, then the `dango backup restore ... --yes` command the message prints (or restore another backup that includes the warehouse). `dango backup` lists your backups, including the safety backup taken before the unfinished restore.
- On a server: from your computer, run the same restore again. The message also shows `dango remote rollback --backup <path>`, which puts the server back as it was before that restore. If you ran the restore again and it failed, its own error names the backup from before the earlier unfinished restore and the backup from before this run, and says which to use if the earlier restore did complete.

When a restore finishes, it removes its marker and syncs run again. If no backup is left, the message names the marker file you can delete to sync anyway; rows loaded since the backup may then be missing or loaded twice.

### After a restore, the first sync starts from the beginning

**Symptom:** after `dango backup restore` or a server restore, the first sync of an incremental source prints a yellow "Note: '...' is starting from the beginning: a restore set its saved sync position aside".

**Cause:** a restore always sets the saved position aside, because that position may be newer than the restored warehouse, and giving it back would skip the rows loaded since the backup. Tables that add rows each sync (append) can get rows the restored warehouse already holds a second time. Nothing is deleted and the sync is not stopped.

**Resolution:** if the source can still return its full history, run `dango sync my_source --full-refresh`, which reloads the tables cleanly. Otherwise check the tables for repeated keys after the sync: `SELECT <key>, COUNT(*) FROM <schema>.<table> GROUP BY <key> HAVING COUNT(*) > 1`.

### A full refresh is refused because rows are waiting to load

**Symptom:** `dango sync my_source --full-refresh` fails with "rows from an earlier failed sync are still waiting to load for <resource>, which this full refresh ... would discard". Nothing was changed.

**Cause:** an earlier sync extracted rows for a resource and failed before loading them. A full refresh that does not reload that resource would throw those rows away.

**Resolution:** run `dango sync my_source` without `--full-refresh` so they load, then run the full refresh again. If that sync keeps failing on them, run the full refresh with that resource included instead: it reloads the resource from the start and replaces the waiting rows. If you removed the resource from the source, add it back under `resources:` in `.dango/sources.yml` for that one full refresh, and remove it again afterwards. Do not delete the pipeline folder instead: on your computer the plain sync and the full refresh are then both refused, and on a server the next sync loads rows a second time. `--allow-empty-replace` is the only other way past the refusal, and it empties the table.

### A full refresh failed after replacing the tables

**Symptom:** a full refresh of a database or API source ends with "replaced its tables, but then failed before it saved the new sync position" (or "Stopped after the full refresh of ... replaced its tables"). If Ctrl+C or a stop signal arrived just as the replacement was committed, and Dango cannot tell whether it went through, the message says the tables "may already hold the refreshed rows while the saved sync position is still the old one". A later plain sync is refused with "Plain syncs of 'my_source' are stopped: a full refresh of it did not finish".

**Cause:** the refresh was stopped (an error, Ctrl+C, a time limit or a kill) while it replaced the tables or just after, before it saved the new position. The refreshed data may already be in place, but the old position is still saved. A plain sync would then read the rows added since the previous sync again, and tables that add rows each sync (append) would store them twice. So Dango refuses plain syncs of the source, and of any source that shares its `pipeline_name`, until the full refresh has been run again and has finished. Dango writes this stop just before it replaces the tables; if it cannot write it, nothing is replaced.

**Resolution:** run `dango sync my_source --full-refresh` again. When it finishes, plain syncs run again. Rows the source no longer returns are lost by a full refresh, so check first that it can still return what you need. If the message says the position was saved, there is nothing to do.

### Sync stopped: the project is in your home folder

**Symptom:** every sync fails with "This project is in <folder>, so its .dlt/pipelines is dlt's machine-wide folder ... Dango does not sync a project here" (`error_type` `project_in_shared_dlt_folder` in the sync history and MCP results), and `dango init` in your home folder refuses.

**Cause:** a project made in the home folder by an earlier version used dlt's machine-wide `~/.dlt/pipelines` as its own, so `dango source remove`, `dango db clean` and `--full-refresh` could delete or rewrite the saved sync state of other dlt pipelines and of 1.0.14 projects. 1.0.15 deletes, moves and rewrites none of it, refuses a local `dango backup restore` of such a project (nothing is restored) and refuses every sync of it. Run as root, root's own home folder is not counted. A server layout with `DLT_DATA_DIR=<project>/.dlt` is unaffected.

**Resolution:** make a new folder for the project and copy into it only the files the message lists. Leave everything else in the home folder's `.dango` and `.dlt` where it is: they also hold Dango's machine-wide files and other pipelines' state. Then run `dango sync` in the new folder. A source whose saved position stayed behind is refused there with the way on (`dango sync <source> --full-refresh`).

### A sync waits for another source, then is refused

**Symptom:** a sync prints that it is waiting for another sync of a source that uses the same dlt `pipeline_name`, then, after 300 seconds, fails with `already_running` and loads nothing: "Source 'x' was not synced: a sync of source 'y', which uses the same dlt pipeline 'p', was still running ... after waiting 300 seconds".

**Cause:** sources that share a `pipeline_name` share one pipeline folder, so only one of their syncs runs at a time (the name is compared without regard to letter case). The second sync waits up to 300 seconds for the first to finish. Sources with no dlt pipeline (`csv`, `local_files`) take no such lock.

**Resolution:** run the sync again when the first has finished. To stop sources waiting for each other, give each its own `pipeline_name` (`dango validate` warns about a shared one). A `--full-refresh` of a source whose `pipeline_name` is shared is refused until you do.

### "Saved position moved up to the data waiting to load"

A sync can be killed after dlt has saved the rows it extracted but before it saved its new position (a Windows file lock, for example). The next sync moves the saved position up to those waiting rows first, prints this line, and loads them, so the rows are not extracted twice. There is nothing to do. If the position cannot be written, the sync stops with "Nothing was synced for '...'" and asks you to close whatever may use the pipeline folder (another sync, a virus scanner, a backup tool). Run the sync again.

---

## Next Steps

- [Performance](performance.md) - Optimize slow operations
- [Backup & Restore](backup-restore.md) - Recovery procedures
- [Community](../community/index.md) - Get help
