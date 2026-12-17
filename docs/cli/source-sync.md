# Source & Sync

Add, manage, and sync data sources from the command line.

---

## Overview

The `dango source` commands manage your data source configurations, while `dango sync` loads data from those sources into your DuckDB warehouse.

**Commands covered on this page:**

- `dango source add` — Add a data source (interactive wizard)
- `dango source list` — List configured sources
- `dango source remove` — Remove a source
- `dango source edit` — Open config in editor
- `dango sync` — Load data from sources

---

## Adding Sources

### dango source add

Launch the interactive source wizard.

```bash
dango source add
```

The wizard supports 27+ sources across 9 categories:

| Category | Sources |
|----------|---------|
| Marketing & Analytics | Facebook Ads, Google Ads, Google Sheets, Google Analytics, and more |
| Business & CRM | HubSpot, Salesforce, Zendesk, Jira, and more |
| E-commerce & Payment | Stripe |
| Files & Storage | Notion, Email Inbox |
| Databases | MongoDB |
| Streaming | Kafka, Kinesis |
| Development | GitHub |
| Communication | Slack |
| Local & Custom | CSV, REST API |

**Wizard flow:**

1. Select source type from the categorized list
2. Provide a unique source name
3. Configure credentials (environment variable or secrets file)
4. Select resources/tables to sync
5. Set start date for incremental loading
6. Test connection (automatic)
7. Save configuration

```
Select source type:
  1. CSV files
  2. dlt Native (advanced)
  3. REST API
  4. Google Sheets
  ...

Source name (unique identifier): stripe_payments
API Key stored in environment variable: STRIPE_API_KEY
Start date (YYYY-MM-DD) [2024-01-01]: 2024-06-01

Testing connection...
✓ Connected to Stripe API
✓ Source added to .dango/sources.yml
```

!!! tip
    After adding a source, run `dango sync <source_name>` to load data, then `dango generate` to create staging models.

---

## Listing Sources

### dango source list

List all configured data sources with their status and last sync time.

```bash
dango source list [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--enabled-only` | Show only enabled sources |

**Example:**

```bash
dango source list
```

```
Configured Sources:

  ● stripe_payments (stripe) - Enabled
      Last synced: 2024-12-09 12:34:56
      Tables: charges, customers, subscriptions

  ● orders_csv (csv) - Enabled
      Last synced: 2024-12-08 18:45:12
      File: data/orders.csv

  ○ old_hubspot (hubspot) - Disabled
      Last synced: 2024-12-04 14:22:10
```

**Filter to enabled only:**

```bash
dango source list --enabled-only
```

---

## Removing Sources

### dango source remove

Remove a data source from configuration.

```bash
dango source remove SOURCE_NAME [OPTIONS]
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `SOURCE_NAME` | positional, required | Name of source to remove |
| `-y`, `--yes` | flag | Skip confirmation prompt |

```bash
dango source remove my_csv
dango source remove my_csv --yes
```

!!! warning
    This removes the source from `.dango/sources.yml`. It does **not** delete data already loaded into DuckDB. Use `dango db clean` to remove orphaned tables.

---

## Editing Sources

### dango source edit

Open `sources.yml` in your default editor (`$EDITOR`).

```bash
dango source edit [NAME]
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `NAME` | positional, optional | Hints at the section to focus on |

```bash
dango source edit              # Edit full sources.yml
dango source edit chess         # Edit with focus hint
```

!!! tip
    Set the `EDITOR` environment variable to your preferred editor: `export EDITOR=vim`

`dango source edit` checks the file before saving it. An edit that is valid YAML but not a valid `sources.yml` (for example `type: local_file`) is not saved: the command says what is wrong and leaves the original file as it was.

Source names are not case-sensitive (`Sales` is stored as `sales`), and two sources cannot share a name. A `sources.yml` with a repeated name (including names that differ only in case) fails to load with a message naming the duplicated names; run `dango source edit` and rename one entry. `dango validate` reports the duplicate directly.

---

## Syncing Data

!!! tip "Web UI alternative"
    You can also trigger syncs from the **Sources** page in the Web UI. Navigate to `http://localhost:8800/sources` and click **Sync Now** on any source. See [Web UI — Sources](../web-ui/sources.md).

### dango sync

Load data from all sources (or a specific source) into DuckDB.

```bash
dango sync [SOURCE_NAME] [OPTIONS]
```

**Arguments:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `SOURCE_NAME` | positional, optional | Sync only this source |

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `--source TEXT` | deprecated | Use positional `SOURCE_NAME` instead |
| `--since TEXT` | date | Start date for incremental loading (YYYY-MM-DD) |
| `--until TEXT` | date | End date for incremental loading (YYYY-MM-DD) |
| `--backfill TEXT` | duration | Backfill duration (e.g. `7d`, `2w`, `1m`) |
| `--limit INTEGER` | number | Limit rows per source (dev testing) |
| `--full-refresh` | flag | Drop existing data and reload from scratch |
| `--dry-run` | flag | Show what would be synced without executing |
| `--allow-schema-changes` | flag | Allow CSV schema changes (add columns, NULL for missing) |
| `-y`, `--yes` | flag | Skip confirmation prompts |

**What happens during sync:**

1. Reads `.dango/sources.yml` for enabled sources
2. For each source: connects, fetches data (incremental or full), writes to DuckDB raw layer
3. Updates metadata (`_dlt_loads` table)
4. Logs progress and results

### Sync All Sources

```bash
dango sync
```

### Sync Specific Source

```bash
dango sync stripe_payments
```

### When a Sync Reports Failure

`dango sync` exits with status 1 when:

- a source fails to load;
- some files of a local files source cannot be read (the source is recorded as `partial`, and dbt is held back for it until the file is fixed or removed);
- the dbt transform fails or skips models, even though the data loaded. A failed test that causes models to be skipped counts. Failed tests that do not stop the build are listed, and the sync still succeeds.

A failed transform is reported once, with the reason and one `Suggested fix:` line. Run `dango run` for the full dbt output, or read `dbt/logs/dbt.log`.

### Incremental Loading

By default, syncs use incremental loading — only fetching new data since the last sync. Override the start date:

```bash
dango sync --since 2024-01-01
dango sync --until 2024-06-30
dango sync --since 2024-01-01 --until 2024-06-30
```

### Backfill

Backfill a relative time range:

```bash
dango sync --backfill 7d      # Last 7 days
dango sync --backfill 2w      # Last 2 weeks
dango sync --backfill 1m      # Last 1 month
```

### Full Refresh

Drop all existing data for the source and reload from scratch:

```bash
dango sync --full-refresh
```

!!! warning
    A full refresh replaces the source's tables with what the source returns now, so rows it can no longer return are lost. For large sources, it can take significant time and API quota.

For a database or API source with tables that are appended to or merged, the reload goes into a separate staging area first. The old tables are replaced together only after it succeeds. Your indexes on the replaced tables are made again in the same step. If the new rows break an index (for example a `UNIQUE` index), or no longer have a column it uses, the refresh fails and changes nothing; the message names the index and gives the `DROP INDEX` statement that removes it. For file sources, see [Local Files](../data-sources/local-files/index.md#what-a-full-refresh-does). A full refresh is also the way on when Dango stops a plain sync to protect your data (no saved sync position, a moved `dataset_name`, a load that failed part-way): see [Troubleshooting](../workflows/troubleshooting.md#syncs-dango-stops-to-protect-your-data).

### Staging Model Failures

If a source's data loads but its staging models cannot be generated, the sync still counts as a success and the exit code does not change. The reason is printed and saved in the sync history, and the source's history in the Web UI shows it in a yellow row.

### Row Counts in Sync Messages

The number in a sync message is the row count, after the sync, of the tables this sync loaded into. It is not the number of rows this run added. A table the sync did not load into (for example an append table that got no new rows) is not counted, so the number can be lower than the total the source holds. The messages read "N rows in the tables this sync loaded" (CLI, activity log, schedule log, Slack "Rows in the tables this sync loaded" and the source history column header). The value stored in the history is unchanged.

### Time Limits

A sync never limits itself. A limit applies only when something else starts the sync for you.

| How the sync was started | Limit |
|--------------------------|-------|
| `dango sync` in a terminal (macOS, Linux and Windows) | None. Press Ctrl+C to stop it. |
| MCP `run_sync` | None |
| Web UI, including the first sync after a deploy | 60 minutes |
| File watcher | 60 minutes |
| [Schedule](../scheduling-monitoring/scheduled-syncs.md) | `timeout_minutes`, 60 by default |
| `dango remote sync` and MCP `remote_sync` | 60 minutes for the whole command (load, dbt and the steps after it), enforced on the server, with or without `--wait`; it cannot be raised |

At the limit the sync and the processes it started are stopped. On macOS and Linux the sync is first asked to stop, and is killed if it has not ended after 60 seconds. On Windows it is ended at once.

### One Sync per Source at a Time

Two syncs of the same source cannot run at once (a double click on Sync, a schedule, `dango sync`, the file watcher or an agent). A second start fails at once for that source, loads and changes nothing, and says that a sync of the source is already running, with that process's ID and start time. Other sources in the same run still sync. Run it again when the first sync has finished. The file watcher, and a file upload that asked for a sync, run the refused source again by themselves, once, when its sync has ended; a click on Sync in the Web UI is not repeated. The guard is released when the syncing process ends, however it ends.

Syncs of two dlt sources that share a `pipeline_name` also do not run at the same time. The second says so and waits up to 300 seconds for the first to finish; if the first is still running then, the second is refused with `already_running` and changes nothing. See [Troubleshooting](../workflows/troubleshooting.md#a-sync-waits-for-another-source-then-is-refused).

### Dev Mode

Limit rows per source for quick testing:

```bash
dango sync --limit 1000
```

### Dry Run

Preview what would be synced without executing:

```bash
dango sync --dry-run
```

### CSV Schema Changes

Allow schema changes when syncing CSV files (new columns added, missing columns treated as NULL):

```bash
dango sync --allow-schema-changes
```

---

## Common Workflows

### Initial Setup

```bash
# Add a source
dango source add

# Sync data
dango sync stripe_payments

# Generate staging models
dango generate --all

# Run transformations
dango run
```

### Daily Operations

```bash
# Sync all sources and run transformations
dango sync && dango run

# Sync with backfill for missed data
dango sync --backfill 3d && dango run
```

### Schema Changes

When a source adds new columns:

```bash
# For CSV: allow new columns
dango sync my_csv --allow-schema-changes

# Regenerate staging models to pick up new columns
dango generate --all
```

---

## Troubleshooting

??? info "Sync fails with connection error"
    Check that credentials are correctly set in your environment or `.dlt/secrets.toml`. Run `dango oauth check` for OAuth sources or verify API keys are exported.

??? info "Sync is slow"
    Use `--limit` for development. For production, ensure incremental loading is configured (check `start_date` in source config). Avoid `--full-refresh` unless necessary.

??? info "Orphaned tables after removing a source"
    Run `dango db status` to see orphaned tables, then `dango db clean` to remove them.

??? info "CSV schema changed"
    Use `--allow-schema-changes` to handle added/removed columns. New columns get NULL for historical rows; removed columns keep existing data.

---

## Related Pages

- [CLI Reference](cli-reference.md) — Quick reference for all commands
- [Transform & Model](transform-model.md) — dbt transformations after syncing
- [Schedule Commands](schedule-commands.md) — Automate sync schedules
- [OAuth Commands](oauth-commands.md) — Set up OAuth for Google/Facebook sources
