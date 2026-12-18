# Restricted Networks

Installing and running Dango behind a corporate proxy or a firewall that inspects HTTPS traffic, and fixing Docker DNS problems.

---

## What Needs Network Access

| Host | Used for |
|------|----------|
| `getdango.dev` | The installer scripts |
| `pypi.org`, `files.pythonhosted.org` | Installing and upgrading Dango and source dependencies |
| `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` | The Metabase DuckDB driver and the spaCy language model |
| `registry-1.docker.io` (Docker Hub) | Docker base images |
| `downloads.metabase.com` | The Metabase download during the Docker image build |
| `extensions.duckdb.org` | DuckDB extensions, for example `httpfs` at the first dbt run |
| `hub.getdbt.com` | `dbt deps` packages |

The image build also installs system packages from the base image's Linux package repositories. Your data sources need their own API hosts. The main repository also keeps a [list of outbound connections](https://github.com/getdango/dango/blob/main/docs/network-egress.yml), including [telemetry](../security/telemetry.md), which you can turn off.

---

## Proxy

Python, pip and most libraries read the standard proxy variables. Set them in your shell before installing or running Dango:

=== "macOS / Linux"

    ```bash
    export HTTPS_PROXY=http://proxy.example.com:8080
    export HTTP_PROXY=http://proxy.example.com:8080
    export NO_PROXY=localhost,127.0.0.1
    ```

=== "Windows"

    ```powershell
    $env:HTTPS_PROXY = "http://proxy.example.com:8080"
    $env:HTTP_PROXY = "http://proxy.example.com:8080"
    $env:NO_PROXY = "localhost,127.0.0.1"
    ```

Keep `localhost` and `127.0.0.1` in `NO_PROXY` so Dango's local services are not sent to the proxy. Dango has not been tested end to end behind a proxy.

---

## Certificate Errors

If your network inspects HTTPS, downloads fail with a certificate error, because the proxy presents a certificate signed by your organisation's own authority. Ask your IT team for that **root certificate** as a `.pem` or `.crt` file. Do not turn certificate checks off.

=== "macOS / Linux"

    ```bash
    export SSL_CERT_FILE=/path/to/org-root.pem
    export REQUESTS_CA_BUNDLE=/path/to/org-root.pem
    ```

=== "Windows"

    ```powershell
    $env:SSL_CERT_FILE = "C:\certs\org-root.pem"
    $env:REQUESTS_CA_BUNDLE = "C:\certs\org-root.pem"
    ```

- `SSL_CERT_FILE` is read by Python's `ssl` module and by pip.
- `REQUESTS_CA_BUNDLE` is read by the `requests` library.
- These variables replace the default certificate list. If your proxy does not inspect every site, use one file that holds both the public root certificates and your organisation's.

These set the variables for the current window only. Add them to your shell profile (or your Windows user environment variables) to keep them.

### pip only

```bash
pip install --cert /path/to/org-root.pem getdango
```

The `PIP_CERT` environment variable does the same. pip 24.2 and later also uses the operating system's certificate store, so installing the root certificate there can be enough. See [pip's HTTPS certificate documentation](https://pip.pypa.io/en/stable/topics/https-certificates/).

When Dango's own downloads fail certificate checks (for example the DuckDB driver, source dependencies or the language model), it prints these instructions. Some tools, such as DuckDB's extension download, use their own HTTP code and may not read these variables.

---

## Docker Behind a Proxy

Docker does not read your shell's certificate variables. The Docker engine downloads the base images and the Metabase file itself.

1. Add the root certificate to the **host's** trust store (macOS: Keychain Access; Windows: Trusted Root Certification Authorities; Linux: your distribution's CA tool).
2. Restart Docker Desktop, or the Docker service.
3. If Docker needs the proxy, configure it in Docker Desktop's settings or in the engine's configuration.

See Docker's [CA certificates guide](https://docs.docker.com/engine/network/ca-certs/). If a step inside an image build still fails certificate checks, that guide also shows how to add the certificate inside the image.

---

## Docker Build Cannot Resolve Host Names

If the Metabase image build fails with an error such as `Temporary failure in name resolution`, `could not resolve host` or `no such host`, containers probably cannot reach a DNS server that works on your network.

**1. Check the host.** Make sure the machine itself is online and can resolve names.

**2. Diagnose.** From the project folder:

```bash
docker build --network host -f Dockerfile.metabase .
```

If this succeeds where the normal build fails, the problem is Docker's container networking, not your connection. Use it only as a test: it does not produce the image that `dango start` uses.

**3. Set a DNS server for Docker.** Add the `dns` key to the engine configuration, with a server your network allows:

```json
{
  "dns": ["10.0.0.53"]
}
```

- **Docker Desktop:** Settings > Docker Engine, edit the JSON, then apply and restart.
- **Linux:** edit `/etc/docker/daemon.json` (keep any existing keys), then `sudo systemctl restart docker`. Restarting stops running containers.

Then run `dango start` again.

---

## The PII Scan's Language Model

PII scanning downloads a spaCy language model the first time it runs. If that download is blocked, only the PII scan is skipped. See [PII Scanning](../scheduling-monitoring/pii-scanning.md#the-language-model).

---

## Related Pages

- [Installation](../getting-started/installation.md)
- [Running Without Docker](without-docker.md)
- [Troubleshooting](../getting-started/troubleshooting.md)
