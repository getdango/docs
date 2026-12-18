# Deduplication

How Dango handles duplicate records, and where to control it. Duplicates are handled in two places: when data is loaded into the raw layer, and in the dbt models built on top of it.

!!! warning "There is no `deduplication` setting in sources.yml"
    Earlier versions of this page showed a source-level `deduplication:` key. Dango does not have that setting: a `sources.yml` with it at source level fails to load, so delete the line if you added it. (Inside a `google_sheets:` block the key is accepted but does nothing.)

---

## Which Approach Should I Use?

| You want | Use |
|----------|-----|
| One current row per record, updated at load time | A source that merges on a primary key |
| The table to always match what the source returns now | A source that replaces its table |
| Every row ever received | A source that appends |
| The newest version per key from appended or repeated rows | A staging model with a `ROW_NUMBER()` filter |
| A history of how each record changed | A dbt snapshot |

---

## At Load Time

How rows are written to a raw table is decided by the source's write mode, not by a Dango setting:

| Write mode | What a sync does |
|------------|------------------|
| `merge` | Inserts new rows and updates rows with the same primary key |
| `replace` | Rewrites the table with what the sync returned |
| `append` | Adds the returned rows; existing rows are not changed |

Built-in connectors choose the write mode for each table. For a [REST API](rest-api.md) source you can set `primary_key` per endpoint. For your own Python source you set `write_disposition` and `primary_key` on each resource (see [Custom Sources](custom-sources.md#write-dispositions)). File sources track files rather than keys: see [Local Files](local-files/index.md).

See [Sync Modes](sync-modes.md) for which sources load incrementally.

---

## In Staging Models

When Dango generates a staging model, it adds a keep-the-latest filter only if the raw table has both:

1. an `updated_at` or `modified_at` column, and
2. a column whose name contains `id`.

The filter keeps the most recent row per ID. Otherwise the staging model passes rows through unchanged. Check the generated SQL: the ID column is picked by name, so it may not be your real key.

To change the behaviour, edit the staging model. [Staging Models: Deduplication Strategies](../transformations/staging-models.md#deduplication-strategies) has SQL for the common cases, including composite keys.

```sql
WITH ranked AS (
    SELECT *,
        ROW_NUMBER() OVER (
            PARTITION BY order_id
            ORDER BY updated_at DESC
        ) AS rn
    FROM {{ source('shop', 'orders') }}
)
SELECT * EXCLUDE (rn)
FROM ranked
WHERE rn = 1
```

---

## Keeping Change History

To record how a row changed over time (SCD Type 2), create a dbt snapshot:

```bash
dango snapshot add
```

Once a snapshot file exists in `dbt/snapshots/`, it also runs after each sync. See [Snapshots (SCD Type 2)](../transformations/snapshots.md).

---

## Related Pages

- [Sync Modes](sync-modes.md): incremental and full refresh, and how data is loaded
- [Staging Models](../transformations/staging-models.md): auto-generated models and how to customize them
- [Snapshots (SCD Type 2)](../transformations/snapshots.md): full guide to dbt snapshots
- [Adding Sources](adding-sources.md): set up a source
