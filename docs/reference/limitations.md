# Limitations

Dango is honest about what it doesn't do yet. This page lists the real, current constraints — not vague caveats — along with whether each one is planned, and if so, roughly when.

**Essentially nobody outside the maintainer has run this in production yet.** Dango is early. Treat that as the headline limitation, not a footnote.

## Known limitations

| Limitation | Status |
|---|---|
| Single-writer concurrency — Marimo cannot do concurrent read-write with the rest of the platform today | **Planned.** Fixed by the Quack migration (DuckDB's concurrent read/write storage format), targeted for when DuckDB 2.0 stabilizes (~September 2026). Waiting on DuckDB upstream, not on Dango. |
| Cloud deploy is DigitalOcean-only for managed, automated provisioning | **Not planned.** Bring-your-own-server (BYOS) works with any provider today via manual setup. Automated wizards for AWS/GCP/Hetzner are only revisited on user demand from those providers — none yet. |
| 35 data sources, vs. Airbyte's 300+ | **Not scheduled.** Sources are added when a specific user asks for one, not on a fixed roadmap or schedule. |
| No SSO / SAML — admin login, 2FA, and API keys only | **Not planned.** Revisited on enterprise customer signal — none yet. |
| No streaming, CDC, or reverse ETL | **Not planned.** Out of scope for what Dango is; revisited only on user demand. |
| Chrome-tested only — Safari and Firefox are untested, not merely unverified | **Not scheduled.** Sits in the demand-driven backlog, pulled in on user signal rather than a committed date. |
| No encryption at rest on the server — the DuckDB file is unencrypted | **Planned, no date.** A real roadmap item, independent of the Quack migration. Not a typical small-team need today, so it's further out than the "not planned" items above. |
| Deploying model changes is blind — no `dango diff` or `dev --remote` yet | **Planned.** A core workflow gap, estimated at 3–4 weeks of work. |
| Windows support is experimental and only partly verified (see [Windows](../getting-started/windows.md#what-has-been-verified)) | **Not scheduled.** Gaps are picked up from user reports. |
| Scale ceiling is stated as "tested to X," not estimated | **Not scheduled.** Large-dataset performance testing hasn't been run past what's actually been exercised in practice — this isn't a number we're willing to invent. |
| Single project per server | **Not scheduled.** Multi-project-per-droplet sits in the demand-driven backlog. |
| BYOS deployments without a configured backup destination store backups locally only — if the server is lost, so are the backups | **Partially addressed, full fix planned.** Deploying without a backup destination now shows an explicit warning at deploy time. Full S3-compatible backup support for BYOS depends on two roadmap items — cloud storage configuration, then the BYOS backup destination itself — neither shipped yet. |

## Known issues in 1.0.15

Things you can hit in Dango 1.0.15 that are understood and not fixed in this release. Each entry says what to do.

| Issue | What to do |
|---|---|
| **A `dango sync` run in a terminal, and a sync started through MCP, have no time limit.** Syncs started by the web UI, a schedule, the file watcher or `dango remote sync` are limited (see [Time Limits](../cli/source-sync.md#time-limits)). | If a sync hangs, stop it yourself. |
| **Windows: closing the console window, logging off or shutting down during a sync ends it at once,** without the clean-up that Ctrl+C runs. This has not been tested on a real computer. In automated tests of a similar abrupt process exit, committed data stayed intact; on rare occasions Windows reported an access violation (`0xC0000005`) as the process ended. | Stop a sync with Ctrl+C and wait for it to finish before closing the window. If it was closed, run the sync again and check the tables. |
| **Windows: services started from a console window stay attached to it,** so closing the window is expected to stop the web server and file watcher. This has not been tested on a real computer. | Leave the window open while you use Dango, and start it again if it was closed. |
| **Windows: a failure at the instant the loading library (`dlt`) replaces one of its state files can duplicate rows** on the next sync, without a warning. | After a Windows sync that failed or was killed, check row counts. If rows are doubled, run `--full-refresh` for a source that can still return all its data. |
| **Windows: file paths returned by the MCP model tools use backslashes.** | If your script compares paths, convert the separators first. |
| **`dango run` while a sync is finishing can fail** because the warehouse is still in use. | Run it again once the sync has finished. |
| **One file that cannot be read keeps a file source reporting `partial`,** and the sync exits with status 1 each time. CSV files that are not UTF-8 are one cause. | Fix the file (for CSV, save it as UTF-8) or move it out of the folder. dbt is held back for that source until then. |
| **A file source follows folder links inside its data folder,** so it can load files from outside that folder, without a warning. | Check the data folder for links you did not intend, and remove them. |
| **CSV dates that can be read two ways are guessed for each file.** The sync warns, but two files can be read differently. | Write dates as `YYYY-MM-DD`, or set a [date format](../data-sources/local-files/index.md#date-formats) and run `--full-refresh`. |
| **A tab after a date in a CSV date column** makes a new column text, and an existing date column refuses the file. | Remove the tab from the file and sync again. |
| **A sync can keep failing with a missing-columns error** if an earlier version left one table with rows from two files of the same name and a column was added later with `--allow-schema-changes`. No rows are lost. | Run `dango sync <source> --full-refresh`. |
| **Deleting a file on the upload page can keep its rows** when they were loaded through a link with the same name. Later syncs report the broken link. | Remove the link from the data folder and sync again. |
| **Checking dates and times reads a large CSV file one extra time,** which adds a little to the sync (about a second of waiting in a test with files of a few hundred MB). | Nothing to do. |
| **A custom `dataset_name` on a `dlt_native` source gets no staging models.** Dango only generates them for `raw_<source name>`. | Leave `dataset_name` unset, or write the models yourself. |
| **Airtable fields whose names differ only in case, spaces or punctuation become one column,** which keeps the last value. The sync warns. | Rename one of the fields in Airtable and sync again. |
| **When one resource of an API source with several resources fails, the retry without it usually does not run,** and the whole source is reported as failed. | Fix the cause, or remove that resource from the source in `.dango/sources.yml`, then sync again. |
| **Running `dango dashboard provision` again creates another copy of the dashboard.** | Delete the extra copy in Metabase. |
| **An error raised by a dbt macro you wrote can carry table values** into the stored failure reason, logs and notifications. | Do not put row values in your own error messages. |
| **A secret inside an error message can be written as-is** to `.dango/logs/sync_*.log`, `.dango/marimo.log`, `dango.log` tracebacks, dbt output in the console and in MCP tool results (for example a connection string with its password that a source or library puts into its error). Through MCP it reaches your AI agent. | If you see a secret in such output, rotate it and delete the log. |
| **If `dango db clean` is force-killed just as it finishes, and you then add a source with the same name as one it removed,** that source's first sync can skip older rows without a warning. | Run that first sync with `--full-refresh`. |
| **Going back to 1.0.14 loads rows twice unless it uses the project's sync positions.** 1.0.14 reads dlt's machine-wide folder (`~/.dlt/pipelines`), which 1.0.15 no longer updates, so it continues from the position the project had when it was upgraded. 1.0.15 cannot undo rows loaded twice that way. When you upgrade again, the first sync of each source continues from the position the warehouse last loaded and says so, keeping the older one under `.dlt/pipelines.replaced-<time>-<id>/`; if neither position matches, the sync stops (see [Troubleshooting](../workflows/troubleshooting.md#sync-stopped-the-saved-sync-position-is-out-of-date)). | Before you run 1.0.14, set `DLT_DATA_DIR` to the project's `.dlt` folder for every command that can sync, `dango start` included (scheduled and web syncs run in it): in the project folder, `export DLT_DATA_DIR="$PWD/.dlt"` (PowerShell: `$env:DLT_DATA_DIR = "$PWD\.dlt"`), then `dango start` or `dango sync`. Unset it after you upgrade again. The `.dlt/pipelines.replaced-*` folders are never deleted automatically; delete them when you no longer need them. |
| **`orjson` 3.13.0, installed through `dlt`, has published security advisories with no fixed release yet.** It concerns JSON read from your data sources. | Connect only sources you trust, and upgrade Dango when a release with a fixed version is available. |
| **Some misspelled or misplaced settings are silently ignored.** `dango validate` warns about unknown keys inside a source block, but not everywhere. | Run `dango validate`, and check spelling against the [Configuration Reference](configuration.md). |
| **A table that first appears in a later sync is not added to a `sources_<source>.yml` file that you edited, or that an earlier version wrote.** | Add the table under `tables:` in that file. The sync names the file and the tables. |
| **Config files saved in a Windows code page with non-ASCII text fail to load.** Dango reads them as UTF-8. | Save the file again as UTF-8. |
| **Projects created before 1.0.15 keep their blocking generated `not_null` checks.** New inferred checks on ordinary columns only warn, but Dango does not rewrite schema files written by an earlier version. | If one fails a run on a column that may be blank, delete the check or set `severity: warn` in `dbt/models/staging/stg_<source>.yml`. |
| **`dango remote migrate` is switched off.** It refuses and prints the manual steps. It is expected to return in a later release. | Use `dango remote resize` to change size. To move servers, follow [Moving to a New Server](../deployment/server-operations.md#moving-to-a-new-server). There is a window with no server, so plan the downtime. |
| **Docker-group fallback on a server.** If the root-owned Compose helper cannot be installed, the server keeps Docker-group access for the service account and shows a warning; some Metabase build paths are then not covered by the helper's integrity checks. | Run `dango remote upgrade` to retry after fixing the cause named in the warning. `dango remote status` shows `Docker access: group (fallback)` while this applies. |
| **The Metabase driver file is not re-checked on cloud upgrade, rebuild or restart after a backup.** | Verify the origin of the driver file on a server and replace a suspect one before using those paths. |
| **BYOS host layout.** A widened `net.ipv4.ip_local_port_range` lets the notebook runner reach other local services in that range. | See the host-layout note on [Bring Your Own Server](../deployment/byos.md). |
| **A hand-edited or truncated backup archive can restore without error.** A restore does not check the manifest's file list against the archive. | Restore only archives you made yourself, and keep the downloaded copy unchanged. |
| **A server restore or rollback that is paused on your computer** (for example with Ctrl+Z) can leave server syncs refused while its connection stays open. | Let the command continue, or end it. |
| **A remote sync that ends with exit code 137 is reported as outcome unknown.** It can be the 60-minute limit or the server running out of memory, and sync history can show it as running for a day or more. | Check the server before you run it again. |
| **In a scheduled run of several sources, a source that never started because earlier ones used the whole time limit is recorded as failed** with the time limit message. | Raise `timeout_minutes`, or split the schedule. |
| **An interrupted venv rebuild can leave a large `/srv/dango/venv.untrusted-*` directory.** Dango does not delete it. | The next `dango remote upgrade` names it and prints the cleanup command to run as root once no upgrade is running. |
| **Server-side backup settings.** `include_secrets` and `spaces_retention` are read from `.dango/cloud.yml` on the server, which `dango remote push` does not upload; `on_server_retention` is shown by `dango remote backup config` but not read by any backup command. | See [Retention and secrets settings](../deployment/backups.md#retention-and-secrets-settings). |
| **With `auth.require_2fa`, a user who has not enrolled TOTP can enroll it with only their password.** Nothing else (an invite or an email check) gates the enrollment session. | After you turn `require_2fa` on, have every user enroll promptly, and review accounts that have not. See [Two-Factor Auth](../security/two-factor.md#when-2fa-is-required). |
| **A locked account cannot change its security settings.** While an account is locked by failed attempts, change-password, 2FA setup and API-key creation requests are refused, even with the correct password. | Wait for the lock to end, or run `dango auth unlock EMAIL`. |
| **An idle page stops receiving live updates** when its session times out (24 hours idle locally, 60 minutes on a cloud server by default), without asking you to sign in. | Reload the page and sign in. |
| **An open notebook connection of a user whose access was removed keeps streaming a cell that was already running.** After a demotion to Viewer, a logout or a deactivation, new cell runs are refused on a server and no new connection opens, and no other user's output reached the old connection in testing, but the connection stays open and keeps showing the output of a cell that was already running. Locally (`dango start`) Dango is not in the path: a browser that already holds Marimo's own cookie can keep running cells until Marimo restarts. Only someone who already had notebook execution (Editor or Admin) is affected. | The running cell finishes, or an admin restarts the notebook (`dango stop`, then start it again). A restart stops other users' running notebooks too, so Dango does not do it for you. |
| **Notebook pages are served from Dango's own web origin, and notebook code runs with Editor-level capability.** | Give the Editor and Admin roles only to people you trust with notebook execution. See [Users & Roles](../security/users-roles.md#security-boundaries). |
| **Metabase device-trust and timeout cookies are not passed through the `/metabase` proxy**; only the Metabase session cookie is. Not checked against every Metabase setting. | If Metabase asks you to re-verify a device or shows session oddities after upgrading, sign out of Dango and sign in again. |
| **A first DigitalOcean deploy can wait a long time at "Waiting for platform"** (one test waited about 17 minutes although the server was ready after about 90 seconds). Cause not found. | Check `dango remote status`; the deploy completed after the wait. |
| **The `fs.protected_hardlinks` check after a push warns instead of refusing.** Server setup refuses a host where it is not 1, but a push to a server whose setting changed later only warns. | Keep `fs.protected_hardlinks=1` (see [Bring Your Own Server](../deployment/byos.md#fsprotected_hardlinks-is-not-1)). |
| **If the SSH connection drops while `dango remote push` installs requirements,** the push can report a failure that does not reflect what happened on the server. | Push again. |
| **A fresh cloud deploy shows an error page for a short time.** For a few seconds after Caddy is installed it answers with its own default page, and until Dango is up (several minutes) it answers a short "Dango is starting" page (HTTP 503). | Wait for the deploy to finish; check `dango remote status`. |

## File sources in 1.0.15

Things to know about the file path recorded for each row of a `csv` or `local_files` source (see [Local Files](../data-sources/local-files/index.md#upgrading-from-1014-or-earlier)).

| Issue | What to do |
|---|---|
| **The first sync after upgrading can refuse** when rows were changed outside a sync, when two same-named files recorded by an earlier version are both still in the folder, or when your table already has a column named `_dango_file_path` (any letter case). Nothing is changed. | Follow the message: rename or move one file, rename your column, or run `dango sync <source> --full-refresh`. |
| **Changing `directory` (absolute or relative) to an unrelated folder** that holds a file at the same path below it, with the same size and a modified time that is not newer, reads that file as unchanged. | Run `dango sync <source> --full-refresh` after repointing. |
| **Going back to 1.0.14 writes empty file paths** for rows it loads. | Upgrade again; the next sync fills them. |

## Sync positions and restores in 1.0.15

Things to know about the saved sync position of each source (see [Troubleshooting](../workflows/troubleshooting.md#syncs-dango-stops-to-protect-your-data)).

| Issue | What to do |
|---|---|
| **On a cloud server, a deleted `.dlt/pipelines` folder is not detected.** The checks that stop a sync with no saved position, or with an out-of-date one after a downgrade, are off where `DLT_DATA_DIR` is set, which is how the server runs. The next sync starts from the beginning, and tables that add rows each sync get rows a second time. | Do not delete the folder. If it happened, run `dango sync <source> --full-refresh` for each source that can still return all its data. |
| **After a restore the first sync starts from the beginning** and can store rows the restored warehouse already holds a second time in tables that add rows each sync. Dango prints a note and does not stop the sync. | Run `dango sync <source> --full-refresh` after the restore, or check for repeated keys (see [Troubleshooting](../workflows/troubleshooting.md#after-a-restore-the-first-sync-starts-from-the-beginning)). |
| **A load that failed for good part-way stops plain syncs until a full refresh.** Rows the source no longer returns are lost by that refresh. | See [Troubleshooting](../workflows/troubleshooting.md#sync-stopped-an-earlier-load-failed-part-way). |
| **A full refresh that is stopped or fails while it replaces the tables, or just after, stops plain syncs of the source** (and of any source sharing its `pipeline_name`) until the full refresh is run again and finishes: the old position may still be saved, so a plain sync would read some rows again, and append tables would hold them twice. If Ctrl+C or a stop signal arrives just as the replacement is committed, the message says the tables "may already hold the refreshed rows". Deleting the stop file instead lets plain syncs run, with that risk of one extra copy. A `dlt_native` or `rest_api` source (or a built-in connector whose replace table keeps its position) whose sync fails after its load was written stops plain syncs instead (see [Troubleshooting](../workflows/troubleshooting.md#sync-stopped-an-earlier-load-failed-part-way)). | Run `dango sync <source> --full-refresh` again before the next plain sync. |
| **A dlt setting `LOAD__RAISE_ON_FAILED_JOBS=false` that you set yourself makes a failed load look successful:** Dango keeps the new position, and the rows of the failed jobs are skipped without a warning. | Do not set it. If you did, remove it and run `dango sync <source> --full-refresh` for the sources that synced with it. |
| **Two projects on one computer that share one `DLT_DATA_DIR`** share positions again. | Leave `DLT_DATA_DIR` unset on a computer where you run several projects. |
| **Two sources of the same connector that share a `pipeline_name` share one saved position,** so on plain syncs the second can miss rows the first already read. Syncs of such sources run one at a time (the second waits up to 300 seconds, then is refused with `already_running`), `--full-refresh` of either is refused, and every plain sync prints the `dango validate` warning. | Give each source its own `pipeline_name`, then run `dango sync <source> --full-refresh` for each. |
| **Removing a source whose name is another source's name plus `_fullrefresh_staging`, then fully refreshing the other source,** can delete the removed source's old tables. It needs that exact name. | Sync the removed source again if you add it back; nothing else is lost. |
| **Two sources that load into one shared dataset can overwrite each other's rows** when their primary keys overlap. Appending or merging into a shared table is allowed with a note on each sync. | Give each source its own dataset and run `--full-refresh` for each. |

## Windows

**Dango 1.0.14 does not support Windows.** The PowerShell installer failed in testing, and the web app and several local commands use calls that exist only on Unix, so installing by hand does not make it work.

**Windows support in 1.0.15 is experimental** and has not yet been run by hand on a real Windows computer. See [Windows](../getting-started/windows.md#what-has-been-verified) for what automated tests cover and what does not run there.

## What this page doesn't cover

Category-level positioning (Dango isn't a petabyte-scale platform, a streaming system, or an ML environment) lives on the marketing site. This page is the specific, technical version — the things you'd actually hit using Dango, not the category it's not competing in.
