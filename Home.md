netSSL is a certificate lifecycle management tool for Cisco UC platforms (CUCM, CUC, ISE) and general SSH-accessible systems (ESXi, PiKVM, Linux servers). It automates Let's Encrypt and ZeroSSL certificate issuance, installation, and renewal.

## Supported Connection Types

| Type | Description | Installation Method |
|------|-------------|-------------------|
| **VOS** | Cisco CUCM, CUC, CER, IM&P | API upload + SSH restart |
| **ISE** | Cisco ISE Admin & Guest Portal | REST API import |
| **General** | ESXi, PiKVM, Linux, any SSH host | SFTP upload + command restart |

## Quick Start

1. **Configure DNS Provider** — Set up API keys for your DNS provider (Cloudflare, Route53, DigitalOcean) in the API Settings page. See [[DNS Providers]].
2. **Add a Connection** — Click "Add Connection" on the dashboard. Select your application type and fill in the required fields.
3. **Request Certificate** — Click the certificate icon on the connection card to generate a Let's Encrypt certificate via DNS challenge.
4. **Enable Auto-Renewal** — Toggle `Auto Renew` in the connection's advanced settings to enable automatic renewal before expiration.

## Guides

- [[VOS Setup]] — Cisco CUCM/CUC certificate management
- [[ISE Setup]] — ISE Admin and Guest Portal certificates
- [[General Setup]] — ESXi, PiKVM, and Linux server certificates
- [[DNS Providers]] — Configuring Cloudflare, Route53, DigitalOcean
- [[Troubleshooting]] — Common issues and verification commands

## Environment Configuration

### Staging vs Production

| Setting | Staging (Default) | Production |
|---------|-------------------|------------|
| `LETSENCRYPT_STAGING` | `true` | `false` |
| Certificates | Not trusted by browsers | Trusted by browsers |
| Rate limits | Generous | [Strict limits](https://letsencrypt.org/docs/rate-limits/) |
| Use case | Testing & development | Live deployments |

> **Recommendation:** Always test with staging first, then switch to production once your workflow is verified.

### Required Environment Variables

```bash
LETSENCRYPT_STAGING=true          # true for staging, false for production
LETSENCRYPT_EMAIL=you@example.com # Email for Let's Encrypt registration
ACCOUNTS_DIR=./accounts           # Certificate storage directory
```

## Docker Deployment

### Docker Compose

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
      - LOG_MAX_SIZE=${LOG_MAX_SIZE:-20m}
      - LOG_MAX_FILES=${LOG_MAX_FILES:-14d}
      # ... see .env.example for all options
    volumes:
      - ./db:/app/backend/db              # Persist database
      - ./accounts:/app/backend/accounts  # Persist certificates
      - ./logs:/app/backend/logs          # Persist log files
    restart: always
```

### Volume Directory Setup

The container runs as `appuser` (UID 100, GID 101). Host-mounted volumes must be writable by this user:

```bash
# Create directories
mkdir -p db accounts logs

# Set ownership to match container's appuser:appgroup
sudo chown -R 100:101 db accounts logs
sudo chmod -R 755 db accounts logs
```

> **Important:** If you copy files into these directories (e.g., migrating a database or accounts from another instance), you must fix ownership afterward:
> ```bash
> sudo chown -R 100:101 db/ accounts/ logs/
> ```
> Without this, the container will get `EACCES: permission denied` errors when writing certificates, logs, or database changes.

To verify the UID/GID inside a running container:
```bash
docker exec netssl-dashboard id appuser
# Expected: uid=100(appuser) gid=101(appgroup)
```

## Certificate Storage

Certificates are stored per-connection in isolated directories:

```
accounts/
├── connection-1/
│   ├── staging/
│   │   ├── letsencrypt.json      # LE account file
│   │   ├── certificate.pem       # Domain certificate (leaf)
│   │   ├── private_key.pem       # Private key
│   │   ├── fullchain.pem         # Full chain (leaf + intermediate + root)
│   │   ├── chain.pem             # CA certs only (intermediate + root)
│   │   ├── intermediate.crt      # Intermediate cert (R11/R12/R13)
│   │   ├── root.crt              # Root cert (ISRG Root X1)
│   │   └── domain.example.com.crt/.key
│   ├── prod/
│   │   └── (same structure)
│   └── renewal.log
```

## Auto-Renewal

The auto-renewal cron runs daily (configurable via `CERT_CHECK_SCHEDULE`). A connection is eligible when:

- `is_enabled` = true
- `auto_renew` = true
- `dns_provider` is NOT `custom` (manual DNS doesn't support auto-renewal)
- Certificate expires within `CERT_RENEWAL_DAYS` days (default: 7)

Existing certificates valid for 30+ days are **reused** — no new Let's Encrypt request is made. The existing cert is simply re-deployed to the target system.

## Let's Encrypt Rate Limits

| Limit | Amount | Period |
|-------|--------|--------|
| Certificates per registered domain | 50 | Per week |
| Duplicate certificates (same domain set) | 5 | Per week |
| Failed validations | 5 | Per hour |

Use staging environment for testing to avoid hitting production rate limits.
