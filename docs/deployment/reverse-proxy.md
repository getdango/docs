# Reverse Proxy

Letting other people reach a Dango that runs on your own machine or server, over HTTPS, through Tailscale, Caddy or nginx.

!!! info "You may not need this"
    [Cloud deployments](index.md) already set up HTTPS with Caddy. This page is for a Dango you run yourself. These setups are a pattern, not something Dango's automated tests exercise: check sign-in, live updates and dashboards after you set one up.

---

## The Pattern

Dango listens only on the local machine, and the proxy on the same machine is the only way in.

1. **Bind Dango to `127.0.0.1`.** `dango start` does this by default. With `dango web` or `dango serve`, pass `--host 127.0.0.1`.
2. **Keep authentication enabled.** Never put a proxy in front of a project where you ran `dango auth disable`.
3. **Pass the original `Host` header through.** Dango compares it with the browser's `Origin` for live updates and notebooks. It does not read `X-Forwarded-Host`.
4. **Allow WebSocket upgrades.** Live updates and notebooks use them.
5. **Send `X-Forwarded-For` and `X-Forwarded-Proto`.** Dango's web server reads them from a proxy on `127.0.0.1`, which is how it knows the browser used HTTPS.
6. **Serve it at the root of a host name,** not under a sub-path such as `/dango/`.

The examples use port 8800, the default for `dango start` and `dango serve`. `dango web` uses 8080 unless you pass `--port`.

---

## Tailscale

[Tailscale Serve](https://tailscale.com/kb/1242/tailscale-serve) publishes a local port over HTTPS to the devices in your tailnet only:

```bash
tailscale serve --bg http://127.0.0.1:8800
```

It prints the address to open. Use `tailscale serve`, not `tailscale funnel`, which publishes to the whole internet.

---

## Caddy

```caddy
dango.example.com {
    reverse_proxy 127.0.0.1:8800
}
```

Caddy passes `Host` through, sets the `X-Forwarded-*` headers and handles WebSockets by default.

---

## nginx

nginx does none of that by default, so set it explicitly. Put the `map` block in the `http` context:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    server_name dango.example.com;

    ssl_certificate     /etc/ssl/dango.example.com.crt;
    ssl_certificate_key /etc/ssl/dango.example.com.key;

    # nginx limits request bodies to 1 MB by default; Dango accepts files up to 100 MB,
    # so allow for the form overhead
    client_max_body_size 110m;

    location / {
        proxy_pass http://127.0.0.1:8800;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 3600s;
    }
}
```

Use `$http_host`, not `$host`: it keeps the port, which matters if you listen on a port other than 443.

---

## Sign-In Rate Limits

Dango's web server takes the browser's address from `X-Forwarded-For` when the request comes from a proxy on `127.0.0.1`, so each user gets their own sign-in rate limit as long as the proxy sends that header (step 5). If your proxy does not, all users share one limit. You can also list the proxy explicitly, in `.dango/project.yml`:

```yaml
auth:
  rate_limit:
    trusted_proxies: ["127.0.0.1"]
```

If the file already has an `auth:` section, add `rate_limit` under it. Restart Dango afterwards.

---

## Related Pages

- [Authentication](../security/authentication.md)
- [Security Hardening](../security/hardening.md)
- [Running Without Docker](../guides/without-docker.md)
