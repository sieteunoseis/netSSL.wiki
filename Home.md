netSSL is a certificate lifecycle management tool for Cisco UC platforms (CUCM, CUC, ISE, Catalyst Center) and general SSH-accessible systems (ESXi, PiKVM, Linux). It automates Let's Encrypt and ZeroSSL issuance, installation, and renewal.

## Supported Connection Types

| Type                | Platforms                               | Install Method                     |
| ------------------- | --------------------------------------- | ---------------------------------- |
| **VOS**             | Cisco CUCM, CUC, CER, IM&P              | API upload + SSH restart           |
| **ISE**             | Cisco ISE Admin + Guest/Sponsor Portals | REST API bind/import               |
| **Catalyst Center** | Cisco Catalyst Center (formerly DNAC)   | Token-auth REST + multipart upload |
| **General**         | ESXi, PiKVM, Linux, any SSH host        | SFTP + command restart             |

## Quick Start

1. **Configure DNS Provider** — API Keys & Settings → select provider → enter keys. See [[DNS Providers]].
2. **Add a Connection** — Dashboard → Add Connection → pick application type → fill fields.
3. **Request Certificate** — Click the certificate icon on the connection card.
4. **Enable Auto-Renewal** — Advanced tab → toggle Auto Renew.

## Guides

- [[VOS Setup]] — CUCM / CUC / IM&P
- [[ISE Setup]] — Admin + Guest + Sponsor portal certs (API, GUI paste, or local CSR)
- [[Catalyst Center Setup]] — DNAC
- [[General Setup]] — ESXi / Linux / any SSH host
- [[DNS Providers]] — Cloudflare (multi-zone picker), Route53, DigitalOcean
- [[Troubleshooting]] — common issues + verification commands

## Environment

### Staging vs Production

| Setting               | Staging (default) | Production                                          |
| --------------------- | ----------------- | --------------------------------------------------- |
| `LETSENCRYPT_STAGING` | `true`            | `false`                                             |
| Browser-trusted       | No                | Yes                                                 |
| Rate limits           | Generous          | [Strict](https://letsencrypt.org/docs/rate-limits/) |

Test with staging first, flip to production once your workflow works.

### Required Env Vars

```bash
LETSENCRYPT_STAGING=true          # false for production
LETSENCRYPT_EMAIL=you@example.com # LE registration email
ACCOUNTS_DIR=./accounts           # Certificate storage
```

## Docker Deployment

```yaml
services:
  app:
    image: ghcr.io/sieteunoseis/netssl:latest
    container_name: netssl-dashboard
    ports:
      - "3400:80"
    environment:
      - LETSENCRYPT_STAGING=${LETSENCRYPT_STAGING:-false}
      - LOG_TO_FILE=${LOG_TO_FILE:-true}
      # see .env.example for all options
    volumes:
      - ./db:/app/backend/db
      - ./accounts:/app/backend/accounts
      - ./logs:/app/backend/logs
    restart: always
```

### Volume Permissions

Container runs as `appuser`. Host-mounted volumes need matching ownership — UID may vary between builds, so check first:

```bash
docker exec netssl-dashboard id appuser    # e.g. uid=102 gid=103
mkdir -p db accounts logs
sudo chown -R 102:103 db accounts logs
sudo chmod -R 755 db accounts logs
```

Admin → Diagnostics inside netSSL shows the process UID/GID and tests read/write on each mount.

## Reverse Proxy (WebSocket Required)

Real-time renewal progress uses WebSockets. Reverse proxy must pass Upgrade headers.

**Nginx Proxy Manager**: enable **Websockets Support** toggle on the host's Details tab.

**Nginx manual**:

```nginx
location / {
    proxy_pass http://localhost:3400;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_read_timeout 86400s;
}
```

**Traefik v2+**: works out of the box. Standard labels, no extra config.

**Caddy**: works out of the box. `reverse_proxy localhost:3400` is enough.

Verify at Admin → Diagnostics → WebSocket Status (green = connected).

## Certificate Storage

Per-connection, separated by env:

```
accounts/connection-<id>/{staging|prod}/
├── certificate.pem       # Leaf
├── private_key.pem       # Key
├── fullchain.pem         # Leaf + intermediate + root
├── chain.pem             # Intermediate + root only
├── intermediate.crt
├── root.crt
├── letsencrypt.json      # LE account
└── renewal.log
```

## Auto-Renewal

Cron runs daily (configurable via `CERT_CHECK_SCHEDULE`). A connection renews when:

- `is_enabled = true`
- `auto_renew = true`
- `dns_provider` != `custom`
- Cert expires within `CERT_RENEWAL_DAYS` (default 7)

Certs valid for 30+ days are **reused** (no new LE request) and re-deployed.

## Let's Encrypt Rate Limits

| Limit                                    | Amount | Period |
| ---------------------------------------- | ------ | ------ |
| Certificates per registered domain       | 50     | Week   |
| Duplicate certificates (same domain set) | 5      | Week   |
| Failed validations                       | 5      | Hour   |

Use staging for testing.
