# Running Without Docker

What you can do on a machine where Docker cannot be installed or is not running, and what you give up.

---

## What Works and What Does Not

| Works without Docker | Needs Docker |
|----------------------|--------------|
| `dango init` | `dango start` (the full local platform) |
| Adding sources and `dango sync` | Metabase dashboards |
| dbt models: `dango run` | The dbt docs site |
| The Web UI, through `dango web` | |

Dango runs Metabase and the dbt docs site in Docker containers. Everything else runs in your Python environment.

---

## Start the Web UI with `dango web`

From your project folder, with the virtual environment active:

```bash
dango web --host 127.0.0.1 --port 8800
```

Then open `http://localhost:8800`. Press Ctrl+C to stop.

- Without `--port`, `dango web` uses port **8080**, not the 8800 that `dango start` uses.
- Without `--host`, it listens on **all network interfaces** (`0.0.0.0`), so other machines on your network can reach the sign-in page. When local authentication is turned off with `dango auth disable`, it listens on `127.0.0.1` only. Use `--host 127.0.0.1` unless you want network access.

At startup it loads your `.env` file, applies pending database migrations and prepares the dbt schemas. If another Dango process is using the warehouse, it waits and says so.

Sign in with the admin account you created during `dango init`. If the project has no admin account, the server creates one and prints its temporary password.

---

## Limits

`dango web` is a smaller mode than `dango start`:

- **No dashboards.** The Metabase pages show that Metabase is unavailable, and the dbt docs link returns an error.
- **No automatic sync of changed files.** The file watcher is not started. Run `dango sync` yourself, or use [schedules](../scheduling-monitoring/scheduled-syncs.md), which run while the web server runs.
- **No browser is opened,** and nothing is downloaded or started for Metabase.
- It runs in the foreground of your terminal.

To query your data without Metabase, use a [notebook](../notebooks/index.md), a DuckDB client, or SQL in your own tools. Open `data/warehouse.duckdb` read-only so you do not block syncs.

---

## Related Pages

- [Restricted Networks](restricted-networks.md): proxies and Docker problems
- [Reverse Proxy](../deployment/reverse-proxy.md): letting others reach the Web UI
- [CLI Reference](../cli/cli-reference.md)
