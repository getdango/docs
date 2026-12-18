# Installation

This guide will help you install Dango on macOS, Linux, or Windows.

!!! warning "Windows is experimental"
    Windows support starts with Dango 1.0.15 and has been verified only partly; 1.0.14 does not support Windows. See [Windows](windows.md#what-has-been-verified) before you rely on it.

## Prerequisites

### Python 3.11–3.13 (Required)

!!! info "Recommended Version"
    **Python 3.12** is recommended by the installers; the contributor guide recommends 3.11. Python 3.10 users must create a new environment with a supported interpreter before upgrading. Fresh and upgraded installations require Pillow 13.0.0 or newer.

!!! note "Cloud servers"
    This applies to your own machine. A cloud server needs Python 3.11&ndash;3.13 for its own venv too, and Dango provides it: Ubuntu 24.04 uses its own Python 3.12; Ubuntu 22.04 (Python 3.10) gets a pinned, checksum-verified Python 3.12 that Dango installs under `/opt/dango/python`. See [Server Operations](../deployment/server-operations.md#upgrading-to-1014) and [BYOS](../deployment/byos.md#prerequisites).

**Check if you have Python:**

=== "macOS / Linux"

    ```bash
    # Try these commands in order:
    python3.12 --version  # Check for Python 3.12
    python3.11 --version  # Check for Python 3.11
    python3.13 --version  # Check for Python 3.13

    # Use Python 3.11, 3.12, or 3.13.
    ```

=== "Windows"

    ```powershell
    python --version     # Should show 3.11, 3.12, or 3.13
    ```

**Install Python if needed:**

=== "macOS"

    1. Install Homebrew (if you don't have it):
       ```bash
       /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
       ```

    2. Install Python:
       ```bash
       brew install python@3.11
       ```

    3. Verify:
       ```bash
       python3.11 --version
       ```

=== "Linux (Ubuntu/Debian)"

    On Ubuntu 24.04 and Debian 12, the distribution's own Python is in the supported range:

    ```bash
    sudo apt update
    sudo apt install python3 python3-venv python3-pip
    ```

    Ubuntu 22.04 ships Python 3.10, which is too old. Install Python 3.11, 3.12 or 3.13 separately (python.org, pyenv, uv or the deadsnakes PPA). If your release ships Python 3.14 or newer, which is not supported yet, install 3.13 the same way.

=== "Linux (Fedora)"

    ```bash
    sudo dnf install python3.13
    ```

=== "Windows"

    - Download from [python.org](https://www.python.org/downloads/), or run `winget install Python.Python.3.12`
    - **Important:** Check "Add Python to PATH" during installation

### Docker Desktop (Required)

!!! warning "Required For"
    Docker is required for Metabase dashboards and the dbt docs site, and by `dango start`. You can sync, transform and use the Web UI without it: see [Running Without Docker](../guides/without-docker.md).

**Install Docker Desktop:**

1. Download from [docs.docker.com/desktop](https://docs.docker.com/desktop/)
2. Install for your platform (macOS, Linux, or Windows)
3. Start Docker Desktop
4. Verify installation:

```bash
docker --version
```

### Disk Space Requirements

| Component | Space Required |
|-----------|----------------|
| Docker Desktop | ~4.5GB |
| Python packages | ~400MB |
| Dango platform | ~100MB |
| **Total Installation** | **~5GB** |

**Data Storage** (varies by data volume):

- Small datasets (< 100K rows): < 100MB
- Medium datasets (100K - 1M rows): 100MB - 1GB
- Large datasets (> 1M rows): 1GB+

!!! tip "Recommendation"
    Have at least **10GB free space** before installing.

### Supported Platforms

- macOS (Intel and Apple Silicon)
- Linux, with Python 3.11&ndash;3.13 available
- Windows 10/11 ([experimental](windows.md#what-has-been-verified))

---

## Verify Prerequisites

Before installing, verify you have everything:

=== "macOS / Linux"

    ```bash
    # Check Python (any of these should work):
    python3.12 --version  # 3.12.x ✓
    python3.11 --version  # 3.11.x ✓
    python3.13 --version  # 3.13.x ✓

    # Check Docker (required):
    docker --version

    # Check disk space:
    df -h .
    ```

=== "Windows"

    ```powershell
    python --version     # Should show 3.11, 3.12, or 3.13
    docker --version
    ```

---

## Installation Methods

### Quick Install (Recommended)

The bootstrap installer creates a project directory, sets up a virtual environment, and installs Dango automatically.

=== "macOS / Linux"

    ```bash
    curl -sSL https://getdango.dev/install.sh | bash
    ```

=== "Windows"

    ```powershell
    irm https://getdango.dev/install.ps1 | iex
    ```

!!! warning "Windows is experimental"
    The PowerShell installer is covered by automated tests on a Windows server image; it has not been run by hand on a Windows 10 or 11 desktop (a hand run on Windows 11 installed Dango from a zip instead). See [Windows](windows.md). If it fails, use the [manual installation](#manual-installation) steps with Python 3.11, 3.12 or 3.13.

Behind a corporate proxy or a TLS-inspecting firewall? Read [Restricted Networks](../guides/restricted-networks.md) first.

The installer will:

1. Check Python and Docker
2. Ask whether to install into a virtual environment (recommended) or globally
3. Ask whether to only install Dango, or also create a new project
4. Install Dango from PyPI, and run `dango init` if you asked for a project

### What the Installer Does

The installer looks at the folder you run it in:

| Scenario | What Happens |
|----------|--------------|
| **No Dango project here** | Asks for the install mode and whether to create a project. A new project goes in a new subdirectory with its own `venv` |
| **Dango project with a `venv`** | Offers to install, upgrade or cancel |
| **Dango project without a `venv`** (for example cloned from Git) | Offers to create the `venv` and install Dango; skips `dango init` |

If Docker is missing or not running, the installer asks whether to continue without it.

On Linux and macOS, a global install refuses to run inside an active virtual environment, and refuses a Python that the operating system marks as externally managed (PEP 668), such as the system Python on recent Debian and Ubuntu. Use the virtual environment option, or `pipx install getdango`.

### Security-Conscious Installation

If you prefer to inspect the installer first:

=== "macOS / Linux"

    ```bash
    # Download the installer
    curl -sSL https://getdango.dev/install.sh -o install.sh

    # Review what it does
    cat install.sh

    # Run when ready
    bash install.sh
    ```

=== "Windows"

    ```powershell
    # Download the installer
    Invoke-WebRequest -Uri https://getdango.dev/install.ps1 -OutFile install.ps1

    # Review what it does
    Get-Content install.ps1

    # Run when ready
    .\install.ps1
    ```

View the installer source: [install.sh](https://github.com/getdango/dango/blob/main/install.sh) | [install.ps1](https://github.com/getdango/dango/blob/main/install.ps1)

### Manual Installation

If you prefer to set things up yourself:

=== "macOS / Linux"

    ```bash
    # Create project directory
    mkdir my-analytics
    cd my-analytics

    # Create virtual environment
    python3 -m venv venv
    source venv/bin/activate

    # Install Dango
    pip install getdango

    # Initialize project
    dango init
    ```

=== "Windows"

    ```powershell
    # Create project directory
    New-Item -ItemType Directory -Path my-analytics
    Set-Location my-analytics

    # Create virtual environment
    python -m venv venv
    .\venv\Scripts\Activate.ps1

    # Install Dango
    pip install getdango

    # Initialize project
    dango init
    ```

---

## Verify Installation

After installation, verify Dango is working:

=== "macOS / Linux"

    ```bash
    # Activate virtual environment (if not already active)
    cd my-analytics
    source venv/bin/activate

    # Check version
    dango --version
    # Should show: dango, version X.X.X

    # Check installation
    dango validate
    ```

=== "Windows"

    ```powershell
    # Activate virtual environment (if not already active)
    cd my-analytics
    .\venv\Scripts\Activate.ps1

    # Check version
    dango --version
    # Should show: dango, version X.X.X

    # Check installation
    dango validate
    ```

---

## Upgrading Dango

### Using `dango upgrade` (Recommended)

The built-in upgrade command is the simplest way to stay up to date:

```bash
# Upgrade to the latest version
dango upgrade

# Upgrade to a specific version
dango upgrade --version 1.2.3

# Skip confirmation prompt
dango upgrade --yes
```

### Using the Bootstrap Script

If you installed with the bootstrap script, re-running it offers an upgrade option:

```bash
cd your-project
curl -sSL https://getdango.dev/install.sh | bash
# Select [u] to upgrade when prompted
```

### Using pip

=== "macOS / Linux"

    ```bash
    cd your-project
    source venv/bin/activate

    # Upgrade to latest version
    pip install --upgrade getdango

    # Clear shell command cache
    hash -r

    # Verify new version
    dango --version
    ```

=== "Windows"

    ```powershell
    cd your-project
    .\venv\Scripts\Activate.ps1

    # Upgrade to latest version
    pip install --upgrade getdango

    # Verify new version
    dango --version
    ```

### After Upgrading

```bash
# Validate project still works
dango validate

# Restart the platform
dango stop
dango start
```

!!! warning "Breaking Changes"
    Check [CHANGELOG.md](https://github.com/getdango/dango/blob/main/CHANGELOG.md) for breaking changes between versions.

---

## Uninstall

### Virtual Environment Installation

If you installed in a virtual environment (recommended), simply delete the project directory:

=== "macOS / Linux"

    ```bash
    rm -rf my-analytics/
    ```

=== "Windows"

    ```powershell
    Remove-Item -Recurse -Force my-analytics
    ```

That's it! Everything (venv, data, config) is contained in the project directory.

### Global Installation

If you installed globally:

**Step 1: Find which Python has Dango**

=== "macOS / Linux"

    ```bash
    # Check each Python version
    python3.11 -m pip list | grep getdango
    python3.12 -m pip list | grep getdango
    python3 -m pip list | grep getdango

    # Or find the command location
    which dango
    # Example output: /Users/you/Library/Python/3.11/bin/dango
    # This means use python3.11
    ```

=== "Windows"

    ```powershell
    # Check Python versions
    python -m pip list | findstr getdango
    py -3.11 -m pip list | findstr getdango
    ```

**Step 2: Uninstall Dango**

=== "macOS / Linux"

    ```bash
    # Use the Python version that has it (e.g., python3.11)
    python3.11 -m pip uninstall getdango
    ```

=== "Windows"

    ```powershell
    python -m pip uninstall getdango
    ```

### Remove Docker Containers (Optional)

If you're done with Dango entirely:

```bash
# List running containers
docker ps

# Stop Metabase container
docker stop <metabase-container-id>

# Remove Metabase image (saves disk space)
docker rmi metabase/metabase
```

---

## Next Steps

Now that Dango is installed:

1. **[Quick Start](quick-start.md)** — Get your first pipeline running
2. **[Your First Dashboard](first-dashboard.md)** — Build a Metabase dashboard
3. **[Troubleshooting](troubleshooting.md)** — If you encounter issues
4. **[Core Concepts](../core-concepts/index.md)** — Learn about Dango's architecture

---

## Need Help?

If installation fails:

1. Check the **[Troubleshooting](troubleshooting.md)** guide
2. Search [GitHub Issues](https://github.com/getdango/dango/issues)
3. Open a new issue with your error message
