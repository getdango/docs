# Windows

Installing and using Dango on Windows with PowerShell.

!!! warning "Windows is experimental"
    Treat Windows support as experimental. If something here does not work, please [open an issue](https://github.com/getdango/dango/issues).

---

## What Has Been Verified

Windows support in 1.0.15 was run by hand once, on one computer: Windows 11 Home, Windows PowerShell 5.1, Python 3.12.10, with Docker Desktop. Dango was installed from a GitHub zip of the 1.0.15 code (not with `install.ps1`). On that computer these steps worked:

- `dango init` in a new empty folder
- adding and syncing a CSV source, `dango run`, and a re-sync after editing the file (exact rows afterwards)
- `dango start` with Docker Desktop running: the web UI, sign-in, the health check and Metabase came up, and `dango stop` freed the port
- a sync killed by force (`Stop-Process -Force`) shortly after loading began: the next sync left exactly the right rows, none missing and none repeated (1,000,000 rows)
- Ctrl+C during a large load: it stopped promptly with no traceback, and the next sync left exactly the right rows

Other Windows versions, Python 3.11 and 3.13, ARM64, PowerShell 7 and sources other than CSV (for example Google Sheets and OAuth sources) have not been run by hand. Automated checks also run on GitHub's Windows Server image with Python 3.12, and cover:

- running `install.ps1` from Windows PowerShell with the answers supplied automatically, including the folder the global option adds to `PATH`
- `dango init`
- adding and syncing a CSV source, including non-ASCII text
- `dango run`
- starting, stopping and restarting `dango web`, and a second sync
- unit tests, without those that need a Linux server or Unix-only features

**Not covered by an automated Windows test:**

- dashboards and the dbt docs site on Windows beyond the single hand run above (Metabase answered on its port and the docs container was created; no Dango container was still running after `dango stop`), and restart
- `install.ps1` and the installer's interactive prompts run by hand
- closing the console window, or logging off during a sync
- a long sync being stopped at its time limit
- who can read secret files such as `.env` and `.dlt/secrets.toml`
- `dango remote` commands run from Windows against a real server
- opening and stopping notebooks

---

## Before You Start

- **Python 3.11, 3.12 or 3.13**, from [python.org](https://www.python.org/downloads/) or `winget install Python.Python.3.12`. Check "Add Python to PATH" in the python.org installer.
- **Docker Desktop**, if you want Metabase dashboards. You can sync and transform without it: see [Running Without Docker](../guides/without-docker.md).

---

## Run the Installer

In PowerShell, in the folder where you want your project:

```powershell
irm https://getdango.dev/install.ps1 | iex
```

The installer checks, in this order:

1. **Script execution policy.** If PowerShell does not allow scripts, it asks to set `RemoteSigned` for your user only. This needs no administrator rights. If a Group Policy forbids scripts, ask your administrator. The installer cannot override it.
2. **Python.** It looks for a 3.11&ndash;3.13 interpreter.
3. **Docker.** If it is missing or not running, you can choose to continue without it.

It then asks how to install (virtual environment or global) and whether to create a project. If the installer stops with an error, the window stays open so you can read it.

---

## Virtual Environment (Recommended)

A virtual environment keeps Dango and its libraries separate from other Python programs. The installer puts it in a `venv` folder.

**You need to activate it in every new PowerShell window** before `dango` works:

```powershell
Set-Location C:\path\to\my-analytics
.\venv\Scripts\Activate.ps1
dango --version
```

Your prompt shows `(venv)` while it is active.

If activation fails with a message about scripts being disabled, run this once:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

You can also skip activation and call the program by its path:

```powershell
.\venv\Scripts\dango.exe --version
```

In the Command Prompt (`cmd.exe`), activate with `venv\Scripts\activate.bat`.

---

## Global Install and PATH

A global install (`pip install --user`) puts `dango.exe` in your user's Python scripts folder. If Windows does not search that folder, the installer says so, offers to add it to your user `PATH`, and prints the manual steps if you decline. After a `PATH` change, **close PowerShell and open it again**.

If `dango` is still not found, ask Python which folder it uses for user installs:

```powershell
python -c "import sysconfig; print(sysconfig.get_path('scripts', 'nt_user'))"
```

Check that `dango.exe` is there, then add that folder to your `PATH` ("Edit environment variables for your account" in the Start menu), or run it by its full path:

```powershell
& "C:\full\path\to\dango.exe" --version
```

---

## How Windows Differs

- **Deploying does not run on Windows itself.** `dango deploy` and `dango remote push` send files with `rsync`, which Windows does not provide. They stop before creating or changing anything. Run them from WSL (Windows Subsystem for Linux), macOS or Linux.
- **Stopping a sync at its time limit ends it at once.** macOS and Linux first ask the sync to stop. See [Time Limits](../cli/source-sync.md#time-limits).
- **Closing the console window** is expected to end what was started from it, without the clean-up that Ctrl+C runs (not tested: the hand run force-killed a sync but did not close a console window). See [Limitations](../reference/limitations.md#known-issues-in-1015).
- **File permissions.** Dango creates files that hold secrets with owner-only permission bits (mode `0600`) on macOS and Linux. Windows does not enforce those bits: the files are protected by the permissions (ACLs) they inherit from their folder. Keep your project in a folder only you can read, for example under your user profile.
- **PowerShell commands.** Examples in these docs that use `source venv/bin/activate` become `.\venv\Scripts\Activate.ps1`.

---

## Install by Hand

If the installer does not work for you, follow [Manual Installation](installation.md#manual-installation).

## Related Pages

- [Installation](installation.md)
- [Restricted Networks](../guides/restricted-networks.md): corporate proxies and TLS-inspecting firewalls
- [Troubleshooting](troubleshooting.md)
