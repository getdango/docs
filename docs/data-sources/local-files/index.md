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

DuckDB's `auto` readers handle delimiter detection, type inference, and header detection automatically. No format configuration needed in most cases. In CSV files, write dates as `YYYY-MM-DD` so they cannot be read two ways.

Only the five extensions above are loaded. A tab- or pipe-separated file is read if it is named `.csv` (the delimiter is detected); files named `.tsv` or `.psv` are skipped with a note. The extension is matched without regard to letter case (`DATA.CSV` is a CSV file), but see [File Pattern Matching](#file-pattern-matching) for how the pattern itself is matched.

CSV files must be UTF-8 (a UTF-8 byte-order mark is fine). In Excel, use **Save As > CSV UTF-8 (Comma delimited)**. The plain "CSV (Comma delimited)" choice on Windows uses the Windows code page and fails with "the file is not UTF-8 encoded (convert it to UTF-8 and sync again)". "Unicode Text" (UTF-16) files are not read.

A CSV row with fewer fields than the header gets empty values for the missing fields. A row with more fields than the header fails that file. A CSV file that holds only blank lines counts as a file with no rows.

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

Details of how a pattern is matched:

- **`**` reaches every level.** `**/*.csv` matches CSV files in the source folder and in folders at any depth below it. A pattern that ends in `**` matches every file below the folder. Use `*/*.csv` to match only files exactly one folder down (before 1.0.15, `**` matched one level of folders only and not the folder itself).
- **Letter case follows the operating system.** On macOS and Linux file names and patterns are case-sensitive, so `*.csv` does not match `DATA.CSV`; write the pattern to match (`*.[cC][sS][vV]`) or rename the file. On Windows the match ignores case.
- **Hidden files and folders are skipped.** A name that starts with a dot is matched only by a pattern part that itself starts with a dot, and `**` does not enter hidden folders.
- **Some matches are left out on purpose:** Excel lock files (`~$name.csv`, noted in the sync output), folders, a link to a file that cannot be reached, and a path that is the same real file as another match (a link beside its target).
- **File names must be unique** across the folders a pattern reaches, because rows are tracked by file name. If two matched files share a name, the sync is refused and nothing is changed (see Troubleshooting).
- **Unreadable files make the sync `partial`.** A file that cannot be read or loaded (a link that cannot be followed, a bad encoding, a value that does not fit the table) is named in the sync result with the reason. The other files still load, their rows stay, and the next sync tries the failed files again. If no file loads, the sync is reported as an error.

---

## How Loading Works

### File Classification

On each sync, Dango compares the current files in the directory against its metadata table and classifies each file:

| Classification | Condition | Action |
|---------------|-----------|--------|
| **New** | File not seen before | Load into DuckDB |
| **Updated** | File modification time or size changed | Reload (replace previous data) |
| **Unchanged** | File modification time and size match | Skip (no action) |
| **Deleted** | File was loaded but no longer on disk | Remove that file's rows from the table (the table and its columns stay) |

This classification makes incremental syncs fast — only new and updated files are processed.

A loaded file is loaded again when its modified time is newer, its size differs, or its modified time is more than two seconds older than the one recorded (for example a file copied in with its original time). A difference of exactly a time-zone step (15 minutes up to 26 hours) is not treated as a change. A file with the same size and time is not looked at again.

### Deleted, moved and renamed files

- Deleting **some** of the files removes only those files' rows on the next sync.
- If **every** file is gone, or the only remaining files are empty, the sync would empty the table. With the default [empty-sync policy](../adding-sources.md#empty-sync-policy) (`block`) the sync fails and your existing rows are kept. Run `dango sync my_files --allow-empty-replace` if you really want the table cleared.
- A file that comes back (for example, moved back into the folder) is reloaded on the next sync.
- Two files matching your pattern must not share a name, even in different sub-folders (`2026-09/sales.csv` and `2026-10/sales.csv`). Dango refuses to sync until the names are unique, instead of letting one file overwrite the other's rows. Each row also records the file's path (see [Metadata Columns](#metadata-columns)), so you can tell files apart in your own queries once the names are unique.
- Moving a file to another folder (same name) loads it once under its new path and removes its rows under the old path in the same step. Nothing else is reloaded.
- Copying or moving the whole project folder does not reload anything: Dango follows the files to their new location. One exception: if the project was copied or moved before its first sync with 1.0.15 and the new location's path contains the source folder's name more than once (for example `/work/data/old/data/...` for a source folder `data`), every file of the copy is loaded once more on that first sync, replacing its earlier rows.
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

**Limit.** Dango decides that a file is unchanged from its path below the source folder, its size and its modified time. If you change `directory` (absolute or relative) to an unrelated folder that holds a file at the same path below it, with the same size and a modified time that is not newer than the one recorded, that file is read as unchanged and its rows are not replaced. Run `dango sync my_files --full-refresh` after repointing the source to a different folder.

---

## Column Types

Dango decides each column's type once, when the table is first built, and all files share it.

### First load

Every column gets one type for all of its files, chosen before any file loads. The type is the one DuckDB reads from each file's first 20,480 rows. Dango also checks values further down: a value past that sample that does not fit the type found there (a decimal among whole numbers, `007`, a time among dates, or text among numbers) is not changed or rounded.

When the files of a CSV column do not all read it the same way, Dango keeps every value exactly as written:

- **Numbers stay numbers when nothing changes.** `10` in one file and `10.5` in another make a `DOUBLE` column (`10.0` and `10.5`). Whole numbers up to 2^53 (9007199254740992) and decimals of up to 15 significant digits that print back as written qualify.
- **Dates and date-and-times become `TIMESTAMP` only when nothing changes.** ISO dates (`2026-01-02`) get midnight; ISO date-and-times must have no time-zone offset.
- **Anything else is text, exactly as written.** This covers ids above 2^53 or 20 digits long beside decimals, leading zeros (`007`), plus signs (`+5`), exponents (`1e5`), values such as `0.00001` that DuckDB would print back differently, and dates written day-first or month-first. Models that use such a column need a cast; `max`, `min` and `ORDER BY` on it use text order.
- **JSON** files are not widened. A whole number in one JSON file and a decimal in another, a number then a list, or text in a number column is refused by file name. Object columns get the fields of every file.

Dango tells you when it chose text for a column (`Column <name> is text, exactly as written`).

### Later files and plain syncs

A plain `dango sync` never changes a column's type. A later file whose column has another type loads only when every value survives being converted to the table's type and back (`10.0` into a whole-number column is fine; a leading `+` is not a change). If any value would change or cannot be converted, the value is never coerced: the sync stops with a column type mismatch error that names the file, the column and the type (never a value). Rows already loaded stay. The message points at `--full-refresh`.

A later CSV file whose column would be read as text loads into an existing `DOUBLE` or `TIMESTAMP` column when every value passes the same lossless check.

### Date formats

Dates written like `03/04/2026` can be read two ways: 3 April or 4 March. With nothing set, DuckDB guesses the order for each file, and reads a two-digit year such as `05/06/26` as the year 2005. Two files from the same export can then load with different orders and no message.

Declare how your files write dates in `.dango/sources.yml`:

```yaml
sources:
  - name: sales
    type: local_files
    local_files:
      directory: data/uploads/sales
      date_format: '%d/%m/%Y'
      timestamp_format: '%d/%m/%Y %H:%M:%S'
```

`dango source add` asks when the files it samples have dates that can be read either way; the default keeps the earlier behaviour. An agent can set the same two values with `create_source` or `update_source`.

With a format set:

- Every column whose values are all dates (or date-and-times) is read with that layout. `%Y` means four digits and `%y` two, so `05/06/26` does not match `%d/%m/%Y`.
- A file with a value that does not match fails with a message naming the column, the setting and the row (never the value). Other files still load, and the sync is reported as partial (or as an error when no file loads).
- Columns that hold only `YYYY-MM-DD` values are read as before.
- Dates written with dots are recognised as `D.M.YYYY` (four-digit year) unless the format itself contains a dot; `10.4.12` and `2026.4.3` could be version numbers and are left to DuckDB.
- A column with any text that is not a date stays text. A column that is empty in the first 20,000 rows is still read with the format.
- All date columns of a source must use the declared layout (columns of `YYYY-MM-DD` excepted). A source whose files use different layouts needs one source per layout.
- Fractional seconds (`%f`) cannot be declared.
- Columns read with a declared format are not given the lossless `DOUBLE` / `TIMESTAMP` choice described above.

With no format set, nothing changes in how files are read, and the sync warns when dates can be read two ways (day and month both 12 or below, a two-digit year, or files that DuckDB reads in different orders). `dango status`, `dango validate` and the MCP `validate_source` show the latest warning until the next sync that loads CSV files without a warning, or until a format that covers them is set.

Setting a format does not change rows that are already loaded. To reload the files with the new setting, run `dango sync <source> --full-refresh`.

---

### When the table and the file records disagree

Before a plain sync (`dango sync` without `--full-refresh`, including scheduled and web syncs), Dango compares the rows in `raw_<source>.<source>` with what it recorded for each loaded file, matching on the file name. If the row counts differ, or files are recorded as loaded but the table does not exist, the sync fails and changes nothing. This happens when rows were deleted or added outside a sync (for example with SQL), the table was dropped by hand, or an earlier sync stopped part-way. The message names the files concerned (up to five), or the missing table.

| Situation | What to run |
|-----------|-------------|
| The files are still in the folder | `dango sync my_files --full-refresh` |
| No file of the source is left | Put the files back and run `--full-refresh`, or run `dango sync my_files --allow-empty-replace` to empty the table |

A full refresh rebuilds the table from the files in the folder: rows you added by hand are gone afterwards, and rows you deleted by hand come back. To filter or correct rows and keep the change, do it in a [dbt staging model](../../transformations/staging-models.md). `--allow-empty-replace` does not override the refusal while any file is left. A source with `empty_sync_policy: allow` empties the table without the flag once no file is left.

**First sync after upgrading to 1.0.15:** the check applies straight away, so a mismatch left by an earlier version or by a manual edit shows up then, even on a source that synced without errors before. A table that has no `_dango_filename` column is not checked.

If a full refresh by 1.0.14 or earlier was killed part-way, the rows may be only in `raw_<source>.<source>_pre_refresh_backup`. The message then names that table, and the full refresh keeps it.

### Temporary tables left by earlier versions

A file load that was killed in an earlier version could leave a `_temp_<source>_<number>` table in the warehouse. After a successful sync, Dango removes such a copy only when all of its rows are already in the source's table, and prints one line for each table it removes. Other tables are kept. 1.0.15 loads files through temporary tables that never reach the warehouse file.

## Changing a Column's Type or Schema

After the first load the table's columns are fixed. Pick the command by what you need:

| You want to | Run | What it does |
|-------------|-----|--------------|
| Accept new columns in new files | `dango sync my_files --allow-schema-changes` | Adds new columns (existing rows get NULL), loads missing columns as NULL. Does **not** change an existing column's type. Applies to that run only. |
| Change a column's type, drop a column, or reload under a new date format | `dango sync my_files --full-refresh` | Rebuilds the whole table from every file in the folder. |

### What a full refresh does

- It asks for confirmation first (`--yes` skips the prompt; without a terminal, `--yes` is required).
- The files load into a separate build table, and the live table is replaced only at the end, in one step. If the refresh fails or is refused, the previous table and its file records are unchanged.
- **Types:** a column keeps the live table's type when every new value fits it unchanged. A type changes only when a value does not fit, and Dango prints one line per changed column, for example `Column type changed: amount: BIGINT -> DOUBLE. Models that use the column may need a cast.` The changes are also listed in the sync result.
- **Indexes:** your indexes on the table are made again on the new table in the same step. If the new rows break a `UNIQUE` index, or an index uses a column the new files no longer have, the refresh fails and changes nothing. The message names the index and gives the `DROP INDEX` statement; drop the index (or fix the files) and run the refresh again. A foreign key from another table to the source table also blocks the swap, and the message says how to clear it.
- **dbt models:** the refresh replaces the raw table. Models and views you wrote are not edited, so a model that depended on a column's old type may need a cast or a rerun (`dango run`).
- If a column was added earlier with `--allow-schema-changes` and the files' column sets still differ, a full refresh fails and keeps the previous data.

### A typical flow

1. A sync is refused with a column type mismatch (or you want a different type).
2. Look at the message: it names the file and column. If the file is wrong, fix it and run `dango sync my_files`.
3. If the table's type should change, run `dango sync my_files --full-refresh` and read the printed `Column type changed` lines.
4. If dbt models use the column, cast it there or run `dango run` and check them.

There is no per-column `column_types` setting yet, so you cannot force a column to a type. To control a type, cast it in a dbt staging model.

!!! warning "`--allow-schema-changes` is per sync"
    The flag applies to the current sync only. New columns in two files that disagree about their type follow the rules in [Column Types](#column-types) (the lossless `DOUBLE` / `TIMESTAMP`, else text), and each file is checked against the new columns it adds.

---

## Schema Handling

By default, the set of columns is fixed on first load. If a later file has different columns (new or missing), the sync fails with a schema mismatch error naming the columns, and no data is loaded. This prevents accidental data corruption from malformed files. Use `--allow-schema-changes` to accept added columns, or `--full-refresh` to rebuild; see [Changing a Column's Type or Schema](#changing-a-columns-type-or-schema).

A column named `_dango_filename`, `_dango_file_mtime`, `_dango_loaded_at` or `_dango_deleted` (any letter case) is reserved. A file that has one fails with a message telling you to rename it.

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
      date_format: '%d/%m/%Y'           # Optional: how dates are written (see Date formats)
      timestamp_format: '%d/%m/%Y %H:%M:%S'  # Optional: how date-and-times are written
```

### Key Fields

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `directory` | Yes | `data/uploads/{name}` | Directory containing files to load. When the source wizard or an agent (MCP `create_source` / `update_source`) sets it, it must be inside the project, and a path with `..` after a folder that does not exist yet (for example `new/../x`) is refused: write the folder directly. A path you set by hand in `sources.yml` is not checked this way. |
| `file_pattern` | No | `*` | Glob pattern to filter files |
| `date_format` | No | not set | How the dates in the files are written, as a `strptime` layout such as `'%d/%m/%Y'` (day first), `'%m/%d/%Y'` (month first) or `'%d/%m/%y'` (two-digit year). When set, every column whose values are all dates is read this way. |
| `timestamp_format` | No | not set | The same for date-and-time columns, for example `'%d/%m/%Y %H:%M:%S'` or `'%m/%d/%Y %I:%M %p'`. |

---

## Full Refresh

To reload all files from scratch (ignoring metadata state):

```bash
dango sync my_files --full-refresh
```

This rebuilds the table from every file in the directory and replaces the live table in one step; see [Changing a Column's Type or Schema](#changing-a-columns-type-or-schema) for what it does to column types, indexes and models. Use it when:

- You've manually edited files that were already loaded
- The metadata table is out of sync with actual file state
- You want to recompute `_dango_loaded_at` timestamps
- A column's type has to change, or you set a `date_format`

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
2. **Allow schema changes** — `dango sync my_files --allow-schema-changes` (adds columns only)
3. **Full refresh** — `dango sync my_files --full-refresh` to rebuild the table from all files

### "Column type mismatch detected"

A later file has a value that would change (a decimal in a whole-number column, `01234` in a number column, a time in a date column) or cannot be converted to the column's type. The sync stops with this error and nothing is coerced; rows already loaded stay. Fix the file, or run `dango sync my_files --full-refresh` to rebuild the table from all files.

### "the file is not UTF-8 encoded"

The CSV was saved in another encoding, usually the Windows code page. Convert it to UTF-8 (in Excel, Save As > CSV UTF-8) and sync again.

### "No files found matching pattern"

- Check that the directory path in `sources.yml` is correct
- Verify files exist: `ls data/uploads/my_source/`
- Check the `file_pattern` — `*.csv` won't match `.json` files
- Ensure files have a supported extension

### "All source files are missing or empty"

The sync would have removed every row, so Dango stopped and kept your data. Check that the files are still in the source directory and are not empty. If you meant to clear the table, run `dango sync my_files --allow-empty-replace`.

### "already has a column named _dango_file_path"

The table has a column with that name (in any letter case) that Dango did not fill. Rename it as the message shows, then sync again. See [Upgrading from 1.0.14 or earlier](#upgrading-from-1014-or-earlier).

### "The rows of ... do not match the files recorded as loaded"

The table was changed outside a sync, or an earlier sync stopped part-way. See [When the table and the file records disagree](#when-the-table-and-the-file-records-disagree).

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
- [Deduplication](../deduplication.md) — where duplicate records are handled
