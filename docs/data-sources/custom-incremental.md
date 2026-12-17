# Custom Incremental Sources

How to load data that arrives over time, such as folders of exports or documents you parse yourself, without losing track of what has been loaded.

---

## Choose an Approach

| Your data | Use |
|-----------|-----|
| CSV, JSON, JSONL or Parquet files dropped into a folder | [Local Files](local-files/index.md): Dango tracks the files for you |
| An API with an "updated since" filter or a growing ID | A custom source with `dlt.sources.incremental` |
| Documents you parse yourself (PDF, text, spreadsheets in odd layouts) | A custom source that parses every file and replaces the table |

---

## What Local Files Does for You

A [local files](local-files/index.md) source keeps a record of each file it has loaded. On the next sync it:

- loads **new** files
- reloads files whose modification time or size has **changed** (see [File Classification](local-files/index.md#file-classification))
- skips **unchanged** files
- removes the rows of files you **deleted**

It reads `.csv`, `.json`, `.jsonl`, `.ndjson` and `.parquet` files. Other files, such as PDFs, are skipped. If every file has disappeared, the sync is blocked rather than emptying the table. If some files fail to load, the sync is recorded as `partial`, exits with status 1, and tries them again next time.

---

## Custom Sources Do Not Track Files

A Python source in `custom_sources/` (see [Custom Sources](custom-sources.md)) gets **no file tracking**. Each sync runs your code from the top, and your code decides what to read.

### Keep your position in dlt, not in a side file

Do not record "what I have processed" in a file of your own. A side file is written separately from the data, so if a load fails after your code updated it, the next run skips data that never arrived. Use dlt's state, which dlt stores with the pipeline:

- For a date, timestamp or growing ID, use [`dlt.sources.incremental`](custom-sources.md#incremental-loading).
- For anything else, use `dlt.current.resource_state()`:

```python
import dlt


@dlt.source
def exports_api():
    @dlt.resource(name="exports", write_disposition="append")
    def exports():
        done = dlt.current.resource_state().setdefault("done", [])
        for export_id in list_export_ids():  # your code
            if export_id in done:
                continue
            yield from fetch_export(export_id)  # your code
            done.append(export_id)

    return exports
```

---

## Parsing Documents: Parse Everything, Then Replace

For document folders of modest size, the simplest reliable design keeps no state at all: parse every file on every sync and replace the table. A corrected file, a deleted file or a fixed parser takes effect on the next sync.

```python
# custom_sources/statements.py
from pathlib import Path

import dlt

DOCUMENTS = Path(__file__).resolve().parent.parent / "data" / "documents"


def parse_document(path: Path) -> list[dict]:
    """Your parser. Return one dict per row; raise if the file cannot be read."""
    rows = []
    for line_number, line in enumerate(path.read_text(encoding="utf-8").splitlines(), 1):
        date, amount = line.split(",")
        rows.append(
            {"file": path.name, "line": line_number, "date": date, "amount": float(amount)}
        )
    if not rows:
        raise ValueError(f"No rows parsed from {path.name}")
    return rows


@dlt.source
def statements():
    @dlt.resource(name="lines", write_disposition="replace")
    def lines():
        for path in sorted(DOCUMENTS.glob("*.txt")):
            yield parse_document(path)

    return lines
```

```yaml
# .dango/sources.yml
sources:
  - name: statements
    type: dlt_native
    enabled: true
    dlt_native:
      source_module: statements
      source_function: statements
```

```bash
dango sync statements
```

Two points matter:

- **Fail loudly.** Raise an error when a file cannot be parsed. If you skip it silently, a replaced table quietly loses that file's rows.
- **Build paths from `__file__`,** as above, so they do not depend on the working directory. (Dango runs a `dlt_native` source from the project root; running your script some other way may not.)

If a sync finds no rows at all for a replaced table that had data, for example because the folder was moved, the sync fails and keeps the existing data. See [Empty-sync policy](adding-sources.md#empty-sync-policy).

---

## Manual Corrections

Do not edit the raw tables. They are rewritten by syncs. Keep corrections separately and apply them in dbt:

- A small list that you edit by hand works well as a **dbt seed**:

    ```bash
    dango seed add corrections.csv
    dango seed list
    dango run
    ```

    Run `dango run` after adding or editing a seed. The automatic dbt run after a sync only builds the models that depend on the synced sources, so it does not load seeds.

- Corrections that come from another system can be their own small source.

Then combine them in an intermediate model:

```sql
-- dbt/models/intermediate/int_statement_lines.sql
SELECT
    l.file,
    l.line,
    l.date,
    COALESCE(c.amount, l.amount) AS amount
FROM {{ source('statements', 'lines') }} AS l
LEFT JOIN {{ ref('corrections') }} AS c
    ON c.file = l.file AND c.line = l.line
```

---

## Settings to Keep Unique

- Give each `dlt_native` source its own `pipeline_name`. Leaving it unset uses the source name, which is already unique. Two sources that share one share saved positions: their syncs run one after the other (the second waits up to 300 seconds, then is refused with `already_running`), and a `--full-refresh` of either is refused.
- Leave `dataset_name` unset unless you need it. The default schema is `raw_<source name>`. Do not point two sources at the same one.
- Treat the `raw` and `raw_*` schemas, including those ending in `_staging`, as Dango's own. Put your own tables elsewhere.

---

## Related Pages

- [Custom Sources](custom-sources.md)
- [Deduplication](deduplication.md)
- [Sync Modes](sync-modes.md)
