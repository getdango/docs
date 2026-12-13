# Local Files

Load CSV, JSON, JSONL, NDJSON, and Parquet files from your local filesystem into DuckDB.

---

## Quick Start

```bash
# 1. Add a file import source via the wizard
dango source add
# Select "File Import (CSV, JSON, Parquet)" and follow prompts

# 2. Copy your files into the source directory
cp customers.csv data/uploads/my_files/

# 3. Sync
dango sync my_files
```

That's it. Dango detects new files, infers the schema, and loads them into DuckDB.

---

## Supported Formats

| Extension | Format | DuckDB Reader |
|-----------|--------|---------------|
| `.csv` | Comma-separated values | `read_csv_auto` |
| `.json` | JSON (array of objects) | `read_json_auto` |
| `.jsonl` | JSON Lines (one object per line) | `read_json_auto` |
| `.ndjson` | Newline-delimited JSON | `read_json_auto` |
| `.parquet` | Apache Parquet (columnar) | `read_parquet` |

DuckDB's `auto` readers handle delimiter detection, type inference, and header detection automatically. No format configuration needed in most cases.

!!! tip "Mixed formats"
    A single source can contain files of different formats. Dango reads each file with the appropriate reader based on its extension. All files load into the same source schema.

---

## Directory Setup

When you add a `local_files` source, Dango creates a directory for your files:

```
your-project/
├── data/
│   └── uploads/
│       └── my_source/        ← Drop files here
│           ├── customers.csv
│           ├── orders.json
│           └── products.parquet
├── .dango/
│   └── sources.yml
└── warehouse.duckdb
```

The default directory is `data/uploads/{source_name}/`. You can specify a custom path during wizard setup or in `sources.yml`:

```yaml
sources:
  - name: external_data
    type: local_files
    local_files:
      directory: /path/to/shared/drive/exports
      file_pattern: "*.csv"
```

---

## File Pattern Matching

Control which files are loaded using glob patterns:

| Pattern | Matches |
|---------|---------|
| `*` | All supported files (default) |
| `*.csv` | Only CSV files |
| `*.json` | Only JSON files |
| `sales_*.csv` | CSV files starting with "sales_" |
| `2026-*.parquet` | Parquet files starting with "2026-" |

```yaml
sources:
  - name: sales_reports
    type: local_files
    local_files:
      directory: data/uploads/sales_reports
      file_pattern: "sales_*.csv"
```

Files that don't match the pattern are ignored during sync.

---

## How Loading Works

### File Classification

On each sync, Dango compares the current files in the directory against its metadata table and classifies each file:

| Classification | Condition | Action |
|---------------|-----------|--------|
| **New** | File not seen before | Load into DuckDB |
| **Updated** | File modification time changed | Reload (replace previous data) |
| **Unchanged** | File modification time matches | Skip (no action) |
| **Deleted** | File was loaded but no longer on disk | Remove that file's rows from the table (the table and its columns stay) |

This classification makes incremental syncs fast — only new and updated files are processed.

### Deleted, moved and renamed files

- Deleting **some** of the files removes only those files' rows on the next sync.
- If **every** file is gone, or the only remaining files are empty, the sync would empty the table. With the default [empty-sync policy](../adding-sources.md#empty-sync-policy) (`block`) the sync fails and your existing rows are kept. Run `dango sync my_files --allow-empty-replace` if you really want the table cleared.
- A file that comes back (for example, moved back into the folder) is reloaded on the next sync.
- Two files matching your pattern must not share a name, even in different sub-folders (`2026-09/sales.csv` and `2026-10/sales.csv`). Dango refuses to sync until the names are unique, instead of letting one file overwrite the other's rows. Each row also records the file's path (see [Metadata Columns](#metadata-columns)), so you can tell files apart in your own queries once the names are unique.
- Moving a file to another folder (same name) loads it once under its new path and removes its rows under the old path in the same step. Nothing else is reloaded.
- Copying or moving the whole project folder does not reload anything: Dango follows the files to their new location. If the new location's path contains the source folder's name more than once (for example `/work/data/old/data/...` for a source folder `data`), every file of the copy is loaded once more on the first sync.
- Changing the source `directory` to another folder inside the project, or to a parent or sub-folder of the old one, is handled: rows keep the files they came from, with paths relative to the new folder. A file that is no longer inside the folder counts as a deleted file.

### Metadata Tracking

Dango maintains a `_dango_file_metadata` table in DuckDB that tracks every loaded file:

| Column | Type | Description |
|--------|------|-------------|
| `source_name` | VARCHAR | Source identifier |
| `file_path` | VARCHAR | Full path to the file |
| `file_key` | VARCHAR | The file's path inside the source folder (same value as `_dango_file_path` on its rows) |
| `file_size` | BIGINT | File size in bytes |
| `file_mtime` | TIMESTAMP | File modification timestamp |
| `rows_loaded` | BIGINT | Number of rows loaded |
| `status` | VARCHAR | `loaded`, `updated`, or `deleted` |
| `loaded_at` | TIMESTAMP | When the file was processed |
| `error_message` | VARCHAR | Error description (if load failed) |

Query the metadata table to see what files have been loaded:

```sql
SELECT file_path, rows_loaded, status, loaded_at
FROM _dango_file_metadata
WHERE source_name = 'my_files'
ORDER BY loaded_at DESC;
```

### Metadata Columns

Every loaded record gets five tracking columns appended:

| Column | Type | Description |
|--------|------|-------------|
| `_dango_filename` | VARCHAR | Name of the source file (e.g., `customers.csv`) |
| `_dango_file_path` | VARCHAR | Path of the source file relative to the source folder (e.g., `2026-09/customers.csv`), with `/` separators on every operating system. A file outside the folder (an absolute `file_pattern`) shows its full path |
| `_dango_file_mtime` | TIMESTAMP | File modification time when loaded |
| `_dango_loaded_at` | TIMESTAMP | When the record was loaded into DuckDB |
| `_dango_deleted` | BOOLEAN | `true` if the source file was deleted from disk |

These columns let you trace any record back to its source file and know when it was loaded. Do not name a column of your own `_dango_file_path`, in any letter case: Dango uses that name and refuses to sync a table that already has one it did not fill (see below).

### Upgrading from 1.0.14 or earlier

Rows loaded before 1.0.15 have no `_dango_file_path`. On the first sync after you upgrade, Dango fills it for every existing row and record of the source, in one step, without reloading any file. It works from the file records it already keeps: it checks that the rows match the records first, and changes nothing if it cannot prove that. A sync that is interrupted during the fill leaves the table as it was, and the next sync fills it.

The fill refuses in these cases. A refusal changes nothing and the message says what to do:

| Refusal | What it means | What to do |
|---------|---------------|------------|
| The rows do not match the files recorded as loaded | Rows were deleted or added outside a sync, or an earlier sync stopped part-way | `dango sync my_files --full-refresh` |
| Two or more files with the same name are recorded as loaded and are still in the source folder | An earlier version loaded both, and their rows cannot be told apart | Move or rename one of them out of the source folder, or run `--full-refresh` |
| The table already has a `_dango_file_path` column that Dango did not fill (any letter case) | Dango will not overwrite your column | Rename your column, as the message shows (`ALTER TABLE ... RENAME COLUMN ...` on the warehouse file), then sync again |
| Two files recorded as loaded have one file path | Their rows cannot be told apart | `--full-refresh` |
| The warehouse refused a change (a view in place of the table, a changed column type, a full disk) | The message names the error type only | Put the table back, or free disk space, and sync again; or `--full-refresh` |

If only one of several same-named files recorded by an earlier version is still in the folder, Dango treats the others as gone, and loads that file again in the same sync to replace the rows. It prints a line when it does.

**Going back to 1.0.14.** 1.0.14 ignores the two new columns, so it keeps working, but it writes empty paths for rows it loads. Running 1.0.15 again fills them at the next sync. 1.0.14 may print a schema-drift notice about the new column; nothing is lost. See also [Limitations](../../reference/limitations.md).

**Limit.** Dango decides that a file is unchanged from its size and modified time. If you point an absolute `directory` at an unrelated folder that holds a file with the same name, size and modified time as a file already loaded, that file is read as unchanged and its rows are not replaced. Run `dango sync my_files --full-refresh` after repointing the source to a different folder.

---

## Schema Handling

### Default: Strict Mode

By default, the schema is fixed on first load. If a subsequent file has different columns (new columns, missing columns, or type changes), the sync fails with a schema mismatch error. This prevents accidental data corruption from malformed files.

### Schema Evolution

Use the `--allow-schema-changes` flag to allow column additions:

```bash
dango sync my_files --allow-schema-changes
```

When enabled:

- **New columns** are added to the table (existing rows get NULL for the new column)
- **Missing columns** in new files are loaded as NULL
- **Type changes** still cause an error (e.g., a column changing from INTEGER to VARCHAR)

!!! warning "Schema evolution is per-sync"
    The `--allow-schema-changes` flag applies to the current sync only. Each sync that might encounter new columns needs the flag. This is intentional — schema changes should be a conscious decision.

---

## Configuration Reference

Full `sources.yml` configuration for a `local_files` source:

```yaml
sources:
  - name: my_files                    # Required: unique source name
    type: local_files                 # Required: source type
    enabled: true                     # Optional: toggle sync (default: true)
    description: "Monthly CSV exports from finance team"  # Optional

    local_files:
      directory: data/uploads/my_files  # Required: path to files
      file_pattern: "*"                 # Optional: glob pattern (default: "*")

    deduplication: none               # Optional: none | latest_only | append_only | scd_type2
```

### Key Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `directory` | Yes | `data/uploads/{name}` | Directory containing files to load |
| `file_pattern` | No | `*` | Glob pattern to filter files |
| `deduplication` | No | `none` | Deduplication strategy (see [Deduplication](../deduplication.md)) |

---

## Full Refresh

To reload all files from scratch (ignoring metadata state):

```bash
dango sync my_files --full-refresh
```

This clears the metadata table for the source and reloads every file in the directory. Use this when:

- You've manually edited files that were already loaded
- The metadata table is out of sync with actual file state
- You want to recompute `_dango_loaded_at` timestamps

---

## Verification

After syncing, verify your data loaded correctly:

```bash
# Check source status
dango source list

# Query the loaded data
dango db query "SELECT count(*) FROM raw_my_files.customers"

# Check file metadata
dango db query "SELECT * FROM _dango_file_metadata WHERE source_name = 'my_files'"
```

Or open Metabase and browse the `raw_my_files` schema.

---

## Troubleshooting

### "Unsupported file format: .xlsx"

Dango supports `.csv`, `.json`, `.jsonl`, `.ndjson`, and `.parquet` only. Export Excel files to CSV first:

- In Excel: File > Save As > CSV UTF-8
- Or use a command-line tool: `xlsx2csv input.xlsx output.csv`

### "Schema mismatch" error

A file has different columns than previously loaded files. Options:

1. **Fix the file** — ensure all files have consistent columns
2. **Allow schema changes** — `dango sync my_files --allow-schema-changes`
3. **Full refresh** — `dango sync my_files --full-refresh` to reload with the new schema

### "No files found matching pattern"

- Check that the directory path in `sources.yml` is correct
- Verify files exist: `ls data/uploads/my_source/`
- Check the `file_pattern` — `*.csv` won't match `.json` files
- Ensure files have a supported extension

### "All source files are missing or empty"

The sync would have removed every row, so Dango stopped and kept your data. Check that the files are still in the source directory and are not empty. If you meant to clear the table, run `dango sync my_files --allow-empty-replace`.

### "already has a column named _dango_file_path"

The table has a column with that name (in any letter case) that Dango did not fill. Rename it as the message shows, then sync again. See [Upgrading from 1.0.14 or earlier](#upgrading-from-1014-or-earlier).

### "Multiple files share the same file name"

Two files matched by `file_pattern` have the same name (for example in different monthly folders). Rename them so each name is unique (such as `2026-09-sales.csv`), or narrow `file_pattern` so each name matches once. Nothing is changed until you do.

### Files not loading on re-sync

If you copied files but they're classified as "unchanged":

- Dango uses file modification time (`mtime`) to detect changes
- Simply copying a file may preserve the original `mtime`
- Touch the file to update its timestamp: `touch data/uploads/my_source/file.csv`
- Or use `--full-refresh` to reload everything

---

## Related Pages

- [Adding Sources](../adding-sources.md) — wizard walkthrough for all source types
- [Source Catalog](../source-catalog.md) — complete list of all 35 sources
- [Sync Modes](../sync-modes.md) — incremental, full refresh, and date range options
- [Deduplication](../deduplication.md) — strategies for handling duplicate records
