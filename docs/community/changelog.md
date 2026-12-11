# Changelog

Version history and release notes for Dango.

---

## Version Numbering

Dango follows [Semantic Versioning](https://semver.org/):

- **MAJOR.MINOR.PATCH** (e.g., 1.0.0)
- **MAJOR**: Breaking changes
- **MINOR**: New features (backwards compatible)
- **PATCH**: Bug fixes

---

## Current Version

### v1.0.14

*Released: November 13, 2026*

**Status**: Stable

This release hardens access control, backups, cloud servers and the Metabase and notebook paths. Read "Before you upgrade" first.

#### Upgrade

| Installation | How to upgrade | Restart |
| --- | --- | --- |
| Local, recommended | `dango upgrade` | Not automatic: run `dango stop && dango start` afterwards |
| Local, direct pip | `python -m pip install --upgrade getdango` | Not automatic: run `dango stop && dango start` afterwards |
| Managed remote | `dango remote upgrade` | Automatic: the command stops, starts and health-checks the services |

**Before you upgrade**: Python 3.10 is no longer supported. Move to Python 3.11, 3.12 or 3.13 first; Pillow 13.0.0 or newer is now required. If your server uses a custom `MB_VERSION`, an administrator must first pin it with `dango-compose pin-metabase VERSION SHA256` as root on the server.

#### Security

Security advisories for the following fixes are published with this release:

- Notebook WebSocket connections on cloud servers now require a signed-in user with notebook permission (GHSA-f929-p2q2-cr9r).
- SQL queries, monitoring queries, agent-created models and Metabase's DuckDB connection can no longer read files on the server (GHSA-wfcx-9495-46q7).
- Agent-created sources can no longer reuse an existing credential or send it to an unvalidated host (GHSA-7fp5-4pqp-9r4r).
- An unreadable authentication setting no longer turns authentication off (GHSA-8hhf-mrw2-f633).
- `dango remote push` and `dango deploy` verify the server's pinned SSH host key for file transfers (GHSA-x2r8-3fx7-pgv8).
- Deploys without a domain require restricting web access by IP or explicitly accepting HTTP exposure (GHSA-7gwh-37gx-q49m).
- Restores remove stale write-ahead logs and fail on failed copies; backups fail when a copy fails (GHSA-w289-hqp6-m2w5).
- The notebook proxy no longer forwards Dango session cookies or API keys to the notebook server (GHSA-4fh5-vgx3-7m8v).
- With `auth.require_2fa`, users without TOTP get an enrollment-only session until setup is complete (GHSA-4fh5-vgx3-7m8v).
- Cloud servers require authentication even when the authentication setting file is missing or incomplete (GHSA-4fh5-vgx3-7m8v).

#### Added

- Cloud script and notebook isolation: scripts and the notebook server run as restricted operating-system users, and a server without isolation set up refuses to run them. `dango remote isolation status|disable|enable` inspects and changes the state.
- `dango remote upload LOCAL [REMOTE]` uploads one file into the server project's `data/` directory.
- `dango remote power-on` powers on a DigitalOcean server through the API when SSH cannot connect.
- `dango remote push --allow-empty` overrides the new refusal to mirror an empty local directory over a non-empty server copy.
- `dango deploy --allow-ip` (repeatable) restricts web access on DigitalOcean deploys without a domain; `--accept-http-exposure` acknowledges serving over plain HTTP.
- `dango validate` warns about models that read files or URLs, and about scripts that write to the warehouse or use undeclared environment variables.
- `dango init` asks one telemetry question covering Dango, dbt, dlt and Metabase.

#### Changed

- Python 3.10 is no longer supported; Dango requires Python 3.11 to 3.13.
- Backups now include all of `data/`, `notebooks/` and `scripts/`, plus the auth, schedule, monitor, script, PII-override and Dango state files and databases. Restores are stricter: `dango backup restore` refuses while Dango is running and never restores `.env` or `.dlt/secrets.toml`.
- `dango upgrade` copies `.dango/` databases and settings to `.dango/backups/pre-upgrade-<timestamp>/` before installing, and keeps the newest three.
- `dango remote migrate` is switched off; it refuses and prints the manual path.

#### Fixed

- Metabase imports no longer create a duplicate collection on every start. Empty duplicates left by earlier versions are archived on the first successful start after upgrading; collections are never deleted.
- Cloud: `dango remote upgrade` and resize recover from an interruption, and a server-side guard restarts `dango-web` if one is interrupted.
- Cloud deploy no longer creates a duplicate droplet when DigitalOcean accepts a create request but the reply is lost.
- Cloud: scheduled backups upload to Spaces on a server deployed with backups, and backup commands state whether an off-site copy exists.
- The SQL query endpoint interrupts a query that times out and allows at most four queries at once (HTTP 429 beyond that).
- `dango remote env set|get|list|delete` works on servers created by `dango deploy`.

#### Known issues

Windows is not supported in 1.0.14: the installer (`install.ps1`) failed in testing, and the web app and several local commands use calls that exist only on Unix. See [Limitations](../reference/limitations.md#windows).

---

### v1.0.13

*Released: October 8, 2026*

**Status**: Stable

#### Fixed

- Metabase renders again through Dango's `/metabase` page on new projects: the proxy no longer returns compressed JavaScript the browser could not read, which left the Dashboards tab blank.
- `dango init --skip-wizard` now ends with a working Metabase and honours `DANGO_ADMIN_PASSWORD`.
- `dango dashboard provision` uses the credential Dango already stores instead of asking for a Metabase password.
- A custom `metabase_port` now works end to end, including `dango start`, `dango metabase save` / `load` and `/api/config`.
- `.env` files Dango writes are owner-only (0600).
- Cloud: a lost Metabase admin credential on a server is reported, and `dango remote metabase-repair-admin` runs the repair over SSH.
- Cloud: `dango remote sync` reports a failed start, `dango remote reset-metabase` removes the credential files that exist, and `dango remote backup restore` handles file names with spaces and quotes.
- Cloud: `dango deploy` no longer fails on the first admin account, and checks that the chosen region and size are available before creating anything.
- Cloud: `dango remote push` no longer changes the server's ports or resets its cloud session limits.

#### Security

- The project id read from a server is validated before it is used in a remote command, and values written to root shell commands in the scheduled-backup job and in `remote rollback` / `remote backup restore` are shell-quoted.

#### Changed

- `dango init --skip-wizard` creates the admin as `admin@dango.test` when `DANGO_ADMIN_EMAIL` is not set (it was `admin@localhost`). Existing projects are unchanged.

---

### v1.0.12

*Released: October 5, 2026*

**Status**: Stable

#### Fixed

- Projects whose Metabase admin password in `.dango/metabase.yml` had gone stale no longer fail every start with "Metabase credential migration is incomplete". `dango start` now recognises the working credential Dango already stores for the linked admin and adopts it, without changing anything in Metabase.
- If every stored copy of the Metabase admin password is lost, `dango start` now restores admin access automatically using Metabase's own offline reset tool. Metabase restarts briefly; dashboards, questions and all other Metabase data are kept. `dango metabase repair-admin` runs the same repair on demand.
- The credential migration messages are now accurate: only problems that can fix themselves say "will retry on the next start", and a rejected credential is no longer retried (and failed) on every start.
- The Metabase admin account's password now has a single owner: user sync and `dango auth metabase-repair` no longer rotate it, and no code path stores a Metabase password that was never applied.

#### Removed

- Dango no longer deletes the Metabase Docker volume, and no longer suggests `docker volume rm`, when it cannot sign in to an existing Metabase. Nothing is deleted automatically.

---

### v1.0.11

*Released: October 4, 2026*

**Status**: Stable

#### Fixed

- `dango start` and `dango serve` now wait for Metabase to be ready before migrating a legacy Metabase admin password and before importing dashboards. In 1.0.10 these steps ran while Metabase was still starting, so on projects created before 1.0.10 the credential migration never completed ("Metabase credential migration is incomplete" on every start, with failed Metabase logins and a failed dashboard import in the output). Upgraded projects now complete the migration on their first start; no data was affected. Restarts with nothing to migrate are unchanged and do not wait.

#### Security

- The legacy Metabase admin password now actually moves out of `.dango/metabase.yml` into protected storage on the first start after upgrading, as intended in 1.0.10.

---

### v1.0.10

*Released: October 4, 2026*

**Status**: Stable

#### Added

- MCP server is now workflow-complete: about 50 tools in eight groups let a coding agent set up and operate a project, not just read it. Sources (`get_source_setup_schema`, `create_source` incl. importing a local file, `update_source`, `set_source_enabled`, `remove_source` with dry run, `validate_source`), models (`create_model`, `update_model`, `validate_model`, `remove_model`), docs (`docs_coverage`, `get_model_docs`, `get_source_docs`, `update_source_table_docs`, `generate_docs`), schedules (add/update/enable/remove/reload, reporting whether the running server picked the change up), diagnostics (`validate_project`, `get_logs`, `get_platform_status`, `get_warehouse_health`), governance (schema drift, PII scan/findings/overrides), and remote tools (`remote_status`, `remote_history`, `remote_logs`, `remote_query`, `remote_sync`, `remote_push`). `run_sync` and `run_transform` now match `dango sync` and `dango run`
- MCP tools never accept credentials: results report what to put in `.env` (or `dango oauth`) and redact anything that is not an environment variable name. `query` masks columns flagged as PII by name (a guardrail, not a security boundary). `remote_push` defaults to a dry run and needs `dry_run=False` and `confirm=True`. The remote tools are covered by automated tests but have not yet been verified against a live server
- The MCP server now sends usage `instructions` to the client, and a stdio integration test in CI guards the JSON-RPC stream against stray output
- Per-source `empty_sync_policy` (`block` or `allow`, default `block`) in `.dango/sources.yml`, a `dango sync --allow-empty-replace / --block-empty-replace` override for one run, a wizard prompt, and the same behavior for the web UI and scheduler
- `dango schedule status` now shows the real scheduler state (it was blank before)

#### Fixed

- Replace-mode syncs that return no rows no longer lose data: the protection now blocks the write before anything is dropped (previously it reported "data preserved" after the data was already gone), and dbt models are no longer marked stale when a sync was blocked
- `--full-refresh` on merge/append sources no longer drops the destination before extraction; a failed refresh leaves the existing data in place
- `local_files`/`csv` sources: a sync no longer empties the table when every source file is missing (it fails with the empty-sync message; `--allow-empty-replace` forces it); a file that returns after being removed reloads; two matching files with the same name in different folders are refused with a clear error instead of silently overwriting each other's rows
- Google Sheets: an empty or cleared range now follows `empty_sync_policy` instead of crashing the sync
- A scheduler job's configured timeout is honored for scheduled scripts; interrupts during native-source syncs are handled the same way as other sources
- Saving schedules no longer wipes webhook settings; removing one source no longer deletes the shared `[sources.<type>]` config another source of that type uses; editing a model no longer wipes its `schema.yml` tests, and `tests`/`data_tests` are never both written to one column
- `dango doctor`, the web UI, and MCP `run_doctor` check each source's own credential variable (no more false "missing" or false "ok"); `run_doctor` is always fresh
- `dango remote sync` without `--wait` now actually starts the sync on the server and reports a failed start
- PII scanning no longer flags a low-cardinality column (such as a two-value `region`) from a single spurious match
- `dango start` no longer hangs for up to two minutes, then fails with a timeout, when the Metabase data volume was created by an earlier Dango release (or the project was renamed): Docker Compose's "Recreate (data will be lost)?" prompt can no longer block startup, and your existing Metabase data is kept
- `dango remote upgrade` and the Docker rebuild step of `dango remote push` now run their Docker commands under the server's own Compose project name, so an upgrade can no longer start a second, empty Metabase alongside the real one

#### Security

- Metabase admin credentials are stored outside the project directory: the OS keychain where available, otherwise an owner-only file outside the project's sync and backup tree. Existing projects are migrated safely during `dango upgrade` and completed after startup, keeping the legacy copy until the protected one is verified
- Backup archives (cloud, scheduled, and local safety archives) no longer contain the Metabase administrator password, and archives from earlier versions are sanitized again on restore
- Sensitive local artifacts are gitignored in new and existing projects (applied during `dango init`, `dango upgrade`, and `dango start`), and Dango warns about local backup locations that may predate the protected format without opening, logging, or deleting them
- `.env` backups are created owner-only (`0600`) and covered by `.env*.backup` in `.gitignore`
- A literal secret pasted into a source's `*_env` field is never echoed in `dango doctor`, validation, or MCP results

#### Changed

- `local_files` imports through MCP accept `~/` paths and always land in `data/uploads/<source_name>/`; the legacy `csv` source type is steered to `local_files` for new sources (existing `csv` sources keep working)
- MCP marts model names are free-form (`fct_`/`dim_` is a suggestion), and `list_models` labels models by their directory

---

### v1.0.9

*Released: September 25, 2026*

**Status**: Stable

#### Fixed

- Docker project identity upgrades now preserve a pre-1.0.8 project's existing Metabase volume even when its containers were previously stopped or Docker Desktop is temporarily unavailable, preventing an accidental empty replacement Metabase instance
- `dango start` now recognizes each project's actual Compose-built Metabase image instead of incorrectly reporting every existing project as a first-time build
- If Docker Compose times out after services have already started, Dango retains those services instead of immediately tearing them down and shows captured Compose output for actionable diagnosis
- Cloud backup and scheduled backup operations now use the project's persisted Compose identity for Metabase volumes and remote lifecycle commands

---

### v1.0.8

*Released: September 22, 2026*

**Status**: Stable

#### Added

- Opt-in telemetry controls — anonymous first-run consent, `dango telemetry` CLI controls, and a matching `/settings/telemetry` page
- MCP server — project-aware setup for Claude Code, Cursor, and Windsurf, with 15 tools for reading project state and safely running common mutations
- `dango init` now creates matching `CLAUDE.md` and `AGENTS.md` guidance files for coding agents
- `dango validate` now flags missing or placeholder model and column descriptions
- BYOS/self-hosted deploys now warn when backups are not configured
- Data Pipeline Health dashboard now shows live sync history, dbt test results, and source counts
- `dango status` now reports MCP server status; `dango source inspect-state` and `dango docker-audit` add diagnostics for incremental state and Dango-managed Docker resources

#### Fixed

- Upgraded dbt-core, dbt-duckdb, Metabase, and the Metabase DuckDB JDBC driver to their 1.0.8-supported versions
- `dango generate` avoids unnecessary staging-model rewrites and protects manually customized models unless `--force` is supplied
- Sync progress now reports when data loading has completed and transforms are starting
- Metabase now consistently respects configured ports, refreshes connections/schema reliably after syncs and restarts, restores current exports, and fixes dashboard/card provisioning
- Docker project identity is now stable across project moves; start/stop commands avoid operating on another project's processes or containers
- CSV/local-files sources reject incompatible column types clearly, handle apostrophes in paths, and recover safely from transient DuckDB locks
- Google Sheets OAuth token refresh and current Google Console setup guidance are corrected
- Source-add prompts handle pasted Sheets URLs, Ctrl+C, skipped OAuth setup, and correct sync-command hints cleanly
- Script timeouts preserve prior output; per-script timeouts are configurable
- MCP transform operations now share the warehouse write lock, preventing concurrent-write corruption
- Telemetry settings no longer create project git diffs and now clearly describe machine-wide versus project scope

#### Security

- Removed guessable fallback credentials from Metabase provisioning
- Updated `postcss-selector-parser` to resolve Dependabot alert #7

#### Changed

- MCP setup is now project-scoped for Claude Code and Cursor where supported; `dango mcp remove` reverses configured integrations
- Telemetry prompts and status output now state ongoing-heartbeat and scope behavior plainly

---

### v1.0.7

*Released: August 27, 2026*

**Status**: Stable

#### Added

- `dango doctor` — credential health check across all configured sources; shows ✓ OK / ✗ Missing / Expired / Unknown at a glance
- Model wizard — interactive upstream table selection with CTE scaffold auto-generation; each selected table becomes a named CTE with `{{ ref(...) }}`
- Schedule wizard — weekday preset (Mon–Fri pre-selected) in `dango schedule add`; `dango schedule reload` applies config changes without restart
- Service account auth — `dango oauth google_sheets` and `dango oauth google_analytics` offer a choice between browser OAuth and JSON key file, useful for server deployments
- Script UI history — scheduled script runs now appear in the Scripts page with last run timestamp, status, and View Log link (previously always showed "not run")
- Script failure history — cancelled, timed-out, and pre-launch-failed script runs write history entries so failures are visible in the UI
- Secrets page partial masking — env var values show the last 4 characters (`****efgh`) instead of blanket `***`
- Metabase Collection hierarchy — nested collections preserved correctly across `dango metabase save` / `dango metabase load` roundtrips
- Column descriptions — default descriptions for columns in 7 high-value sources (Google Ads, GA4, Google Sheets, Stripe, HubSpot, Facebook Ads, BigQuery) visible in the catalog
- Notebook role access — editor role can open notebooks not created by them
- Scripts cloud sync — scripts and `scripts/requirements.txt` synced to remote server on `dango remote push`; invalid script paths rejected with a clear error

#### Fixed

- Scripts page: scheduled runs no longer permanently show "not run" — history file written after every scheduled execution
- Scripts page: View Log no longer 404s on scheduled runs — log files written to the correct path
- Secrets page: duplicate `/settings/variables` page removed; env vars consolidated into `/settings/secrets`; old URL redirects (301) automatically
- DuckDB lock conflicts on local: syncs now retry up to 5 times with 10s backoff when Metabase holds the DuckDB connection (previously failed immediately)
- Schedule reload: source-list changes now detected and applied; previously `dango schedule reload` only compared cron triggers
- Google Sheets: empty range now raises a clear error instead of silently bypassing empty-replace protection
- Service account validation: no longer returns valid when `google-auth` package is not installed
- Model wizard: duplicate CTE alias no longer generated when two upstream table names produce the same identifier
- Sort/filter UI: broken on Schedules, Scripts, and Catalog pages after a JS refactor — now fixed
- `InquirerPy` added to declared package dependencies — `dango oauth google_sheets` / `dango oauth google_analytics` no longer crash on fresh installs

#### Security

- PostCSS updated 8.5.10 → 8.5.26, resolving path traversal vulnerabilities in the CSS build toolchain (build-time only; not exploitable at runtime)

---

### v1.0.6

*Released: August 19, 2026*

**Status**: Stable — quality gate round

#### Added

- Script scheduling — cron-based scheduling for Python scripts in `scripts/` via `dango schedule add`
- Scripts tab in web UI — list, run, cancel, and view logs for scripts
- `dango transform seed` — runs dbt seeds; seed tables appear in catalog with row counts and profiling
- Python 3.13 support
- Schedule-aware staleness detection — sources with a schedule show a yellow "Stale" badge when last sync exceeds 2× the schedule interval
- Per-table empty-replace protection for multi-resource dlt sources
- Source and model row counts in web UI and catalog
- Configurable backup retention, secrets exclusion from backups
- Activity log deduplication and sync history gap prevention
- `dlt` upgraded from 1.24.0 to 1.28.1

#### Fixed

- Custom `dlt_native` sources in `custom_sources/` now auto-discovered without manual config
- Sources page crash when a dlt_native source has a `null` incremental capability
- `@dlt.source` decorator crash during import inspection
- "Incremental" sync mode label now derived from actual write_disposition in DuckDB
- Models page: "Run" button no longer overwrites Schema column
- Models page: "Last Run" column now sortable
- Catalog: tab navigation no longer freezes when viewing tables filtered by source
- Catalog: dbt docs 📖 link opens in new tab
- DbtLock scope narrowed to write phase — long-running API syncs no longer block concurrent sources
- DbtLock unlink race condition fixed
- Metabase kept running during sync extract phase
- Scheduled sync lock timeout aligned with direct sync (60s → 300s)
- Notebook startup hang fixed; admin restart now shows warning modal
- Scheduled sync "Unknown sync completed" toast fixed
- Column alignment and filter inputs improved across Sources, Models, Schedules pages
- DuckDB 1.5.2 → 1.5.4, Metabase JDBC driver 1.5.1.0 → 1.5.3.0, dbt-core 1.10.20 → 1.10.22

---

### v1.0.5

*Released: June 25, 2026*

#### Added

- Sync queue — concurrent syncs wait instead of failing, with queued status in the web UI
- WebSocket sync phase events — UI shows "Processing..." during post-sync hooks
- Structured logging to `.dango/logs/dango.log` with daily rotation and gzip compression
- `dango_version` field in activity log, audit log, and sync subprocess headers
- Schedules page: sources displayed as alphabetically sorted bullet list
- OAuth timeout with 120s limit, retry option, and provider-specific troubleshooting

#### Fixed

- OAuth credentials saved only after token exchange succeeds
- Cross-project port kill — `dango stop` scoped to current project
- Staging models generate explicit column lists instead of `SELECT *`
- Sync log filenames include source name and timestamp
- Notebook startup waits indefinitely for marimo to respond

---

### v1.0.4

*Released: June 15, 2026*

#### Added

- Global sync status indicator in UI header
- Activity log entries for CSV uploads, deletes, and manual schedule triggers
- "View in Metabase" link in catalog table detail
- Empty sync protection — replace-mode syncs that return 0 rows preserve existing data
- `--allow-empty-replace` CLI flag to override empty sync protection

#### Fixed

- OAuth wizard shows success only after actual tokens obtained
- Duplicate `sync_started` event emission removed

---

### v1.0.3

*Released: June 2026*

#### Fixed

- Metabase session bridging stability improvements
- Schedule execution reliability fixes
- OAuth refresh handling for long-running deployments

---

### v1.0.2

*Released: June 2026*

#### Fixed

- Cloud deployment stability fixes
- Remote backup and restore improvements
- Firewall and domain management fixes

---

### v1.0.1

*Released: June 2026*

#### Fixed

- Background Metabase schema sync on startup
- Port conflict detection improvements
- Initial sync reliability fixes

---

### v1.0.0b4

*Released: June 2026*

**Status**: Beta 4 — bug fix round

See [Upgrade Notes for b4](../guides/upgrade-b4.md) for breaking changes and upgrade steps.

#### Breaking Changes

- **GA4 column names:** Type suffixes removed (`sessions_integer` → `sessions`, `bounce_rate_float` → `bounce_rate`, etc.). Update custom dbt models referencing old names.
- **Google Ads / GA4 data types:** `date` columns now DATE (were VARCHAR/TIMESTAMPTZ), `clicks`/`impressions` now INTEGER (were VARCHAR). Requires `--full-refresh` per source.
- **GA4 default queries:** `events` and `conversions` now include `landingPage` dimension.

#### Fixes

- Scheduler now loads jobs from `schedules.yml` on startup
- Staging YML files (`sources_*.yml`) no longer overwritten on sync
- Cloud file sync now includes `custom_sources/` and `seeds/`
- Backups now include dbt models, custom sources, and `.env`
- Metabase dashboard export captures all cards
- Sync failures properly logged as errors with status in sync history
- OAuth wizard error handling improvements
- `resolve_install_source()` correctly detects PyPI installs

---

### v1.0.0

*Released: June 2026*

**Status**: First major release

This is the v1.0.0 release — a complete rewrite and expansion of the Dango platform, adding authentication, cloud deployment, a web UI, scheduled syncs, data governance, and notebooks.

#### Highlights

- **33 data sources** (up from 8 wizard-supported in v0.1.0), with 25 in the interactive wizard
- **Authentication** — password login, TOTP 2FA, API keys, three roles (admin/editor/viewer)
- **Cloud deployment** — automated DigitalOcean provisioning and Bring Your Own Server (BYOS) support
- **Web UI** — 16-page dashboard for monitoring syncs, health, data catalog, schedules, and secrets
- **Scheduled syncs** — APScheduler-based with cron expressions and webhook notifications
- **Data governance** — schema drift detection, PII scanning (Presidio), data catalog with column descriptions
- **Marimo notebooks** — integrated reactive notebooks with DuckDB snapshot isolation
- **Monitoring** — health metrics, sync history, capacity alerts
- **`dango dev` workflow** — branch-based dbt development with isolated databases
- **Snapshots** — SCD Type 2 change tracking via dbt snapshots, plus DuckDB point-in-time copies
- **Metabase SSO bridge** — automatic login through the Web UI

#### What's New by Area

**Authentication & Security (Phase 2)**

- Password authentication with bcrypt hashing
- TOTP-based two-factor authentication
- API key authentication for programmatic access
- Three user roles: admin, editor, viewer (29 permissions)
- Metabase SSO bridge — seamless login through Web UI
- Audit logging for security events
- Credential encryption for OAuth tokens

**Cloud Deployment (Phase 3)**

- `dango deploy` — automated DigitalOcean droplet provisioning
- BYOS (Bring Your Own Server) — deploy to any Ubuntu 22.04 server via SSH
- Caddy reverse proxy with automatic HTTPS (Let's Encrypt)
- Security hardening: fail2ban, SSH key-only, unattended-upgrades
- `dango remote push` — sync config and dbt models to server
- `dango remote logs`, `dango remote status`, `dango remote history`
- Deploy journal (append-only JSONL) with git guardrails

**Data Governance (Phase 4)**

- Schema drift detection — alerts when source schemas change
- PII scanning via Microsoft Presidio (targeted entity types)
- Data catalog — browsable table/column inventory
- Column descriptions (user-editable via Web UI)
- Monitor configuration via CLI and Web UI

**Scheduling (Phase 5)**

- APScheduler-based sync scheduling with cron expressions
- `dango schedule add/remove/list/enable/disable`
- Webhook notifications on sync success, failure, or stale data
- Configurable stale data thresholds
- Misfire grace handling for missed schedules

**Notebooks (Phase 6)**

- Marimo notebook integration
- Built-in templates (EDA, time series, funnel analysis, cohort analysis)
- DuckDB snapshot isolation — notebooks use read-only copies
- Launch from Web UI or CLI (`dango notebook open`)

**Web UI (Phase 7)**

- 16-page web dashboard at `http://localhost:8800`
- Dashboard page — sync status overview, health summary
- Sources page — source list, sync history, run syncs
- Models page — dbt model status, run transformations
- Health & Logs page — system health, disk usage, process status
- Catalog page — data catalog browser with search
- Monitoring page — schema drift, PII results, metrics
- Schedules page — manage sync schedules
- Notebooks page — launch and manage Marimo notebooks
- Secrets & Admin page — credential management, user administration

**CLI Additions**

- `dango init` — project initialization with admin password setup
- `dango deploy` / `dango remote push` — cloud deployment
- `dango auth` — user management (create, list, delete, reset-password)
- `dango oauth` — OAuth provider management
- `dango schedule` — sync scheduling
- `dango monitor` — monitoring and governance
- `dango notebook` — notebook management
- `dango dev` — branch-based dbt development
- `dango snapshot` — SCD Type 2 snapshots and DuckDB copies
- `dango upgrade` — in-place version upgrades with migrations
- `dango schedule webhook` — webhook notification management
- `dango config validate` — configuration validation

**Infrastructure**

- DuckDB version alignment checks (startup + pre-commit hook)
- Process separation — syncs run in subprocesses to prevent lock contention
- Single-worker uvicorn for cloud deployments (WebSocket compatibility)
- Smoke test suite (100+ checks)

#### Breaking Changes from v0.1.0

- `dango init` is now required before first use (sets up auth)
- Authentication is enabled by default (use `DANGO_ADMIN_PASSWORD` env var for automation)
- `dango sync --source SOURCE` syntax deprecated — use `dango sync SOURCE` (positional argument)
- Metabase credentials now randomly generated and stored in `.dango/metabase.yml`
- Project structure uses `.dango/` directory for configuration (migrated automatically)

---

## Previous Releases

### v0.1.0

*Released: December 17, 2025*

**Status**: MVP Release

- 8 wizard-supported data sources (CSV, Stripe, Google Sheets, GA4, Facebook Ads, Google Ads, REST API, dlt Native)
- 25+ additional sources via dlt native configuration
- Auto-generated dbt staging models
- DuckDB warehouse with incremental loading
- Metabase integration with auto-provisioned dashboards
- Dashboard export/import (`dango metabase save/load`)
- Web UI for monitoring
- OAuth authentication for Google and Facebook sources

### v0.0.5

*Released: December 8, 2025*

- `dango sync --dry-run` to preview without executing
- Unreferenced custom sources warning
- Better validation output (database check, model count)

---

## Upgrade Guide

### Upgrading to v1.0.0

```bash
# Upgrade the package
dango upgrade

# Initialize auth (required for v1)
dango init
```

After upgrading:

1. Set an admin password during `dango init`
2. Review your sources — the config format is unchanged, but new features are available
3. Access the Web UI at `http://localhost:8800` after running `dango start`

### General Upgrade

```bash
# Upgrade to latest
dango upgrade

# Or with pip directly
pip install --upgrade getdango
```

---

## Release Process

### How Releases Work

1. Features developed on feature branches off `main`
2. Merged to `main` after review
3. Tagged releases published to PyPI
4. Release notes added to this changelog

### Release Cadence

- **Patch releases**: As needed for bug fixes
- **Minor releases**: As features complete
- **Major releases**: When breaking changes are necessary

---

## Post-v1 Roadmap

Planned for future releases:

- Query performance logging and optimization insights
- Health history — 24h/7d trend dashboards
- Python task scheduler / reverse ETL
- REST API provider presets (Shopify, Stripe templates)
- OAuth callback unification
- DuckLake integration (pending maturity evaluation)

---

## Contributing

Want to contribute to the next release?

- [Report bugs](https://github.com/getdango/dango/issues/new)
- [Suggest features](https://github.com/getdango/dango/discussions)
- [Submit pull requests](https://github.com/getdango/dango/pulls)

See the [Contributing Guide](https://github.com/getdango/docs/blob/main/CONTRIBUTING.md) for details.

---

## Links

- [GitHub Releases](https://github.com/getdango/dango/releases)
- [PyPI Package](https://pypi.org/project/getdango/)
- [GitHub Issues](https://github.com/getdango/dango/issues)
