This guide covers certificate management for Cisco Catalyst Center (formerly DNA Center / DNAC).

## Overview

Catalyst Center connections use a fully automated workflow:
1. CSR is generated locally (Catalyst Center has no CSR generation API)
2. Certificate is requested from Let's Encrypt via DNS challenge
3. Certificate + private key are uploaded via multipart REST API
4. Catalyst Center handles service restart internally (no SSH required)

Key differences from other connection types:

| Feature | Catalyst Center | VOS | ISE | General |
|---------|----------------|-----|-----|---------|
| CSR Generation | Local (built-in wizard) | VOS API | Local wizard | Local wizard |
| Auth Method | Token-based | Basic Auth | Basic Auth | SSH |
| Cert Upload | Multipart REST API | API | REST API | SFTP |
| Service Restart | Automatic (internal) | SSH | Not needed | SSH command |
| SSH Required | No | Optional | No | Optional |

## Prerequisites

- Cisco Catalyst Center with HTTPS API access (port 443)
- Admin credentials with certificate management permissions
- DNS provider with API access (for automated DNS challenges)
- DNS A record pointing the CC hostname to its IP address

> **Note:** Catalyst Center's truststore already contains ISRG Root X1 and X2, so Let's Encrypt certificates are trusted without manual CA upload.

## Adding a Catalyst Center Connection

### Basic Info Tab

| Field | Description | Example |
|-------|-------------|---------|
| **Name** | Friendly name | `Catalyst Center Prod` |
| **Application Type** | Select `Cisco Catalyst Center` | `catalyst_center` |
| **Hostname** | CC hostname (without domain) | `cc-prod` |

### Authentication Tab

| Field | Description | Example |
|-------|-------------|---------|
| **Username** | Admin username | `admin` |
| **Password** | Admin password | `*****` |

### Certificate Tab

| Field | Description | Example |
|-------|-------------|---------|
| **Domain** | Domain name | `automate.builders` |
| **SSL Provider** | Certificate authority | `letsencrypt` or `zerossl` |
| **DNS Provider** | DNS service for challenges | `cloudflare` |
| **Alt Names** | Subject Alternative Names (optional) | `cc-vip.automate.builders` |
| **Used For** | Certificate usage on CC | `Controller`, `DR IPSec`, or `Both` |
| **Custom CSR** | CSR (use Generate CSR button or paste) | (see below) |
| **Private Key** | Matching private key | (auto-populated by wizard) |

### Advanced Tab

| Field | Description | Default |
|-------|-------------|---------|
| **Auto Renew** | Enable automatic renewal | `false` |
| **Enabled** | Connection participates in monitoring | `true` |

## Certificate Usage ("Used For")

Catalyst Center supports different certificate roles:

| Option | API Value | Description |
|--------|-----------|-------------|
| **Controller** | `server` | Web UI / controller interface certificate |
| **DR IPSec** | `ipsec` | Disaster Recovery IPSec tunnel certificate |
| **Both (Controller + DR IPSec)** | `server,ipsec` | Certificate used for both roles |

Select the appropriate role based on your deployment. Most single-site deployments only need **Controller**.

## CSR Generation

Catalyst Center does not have a CSR generation API. Instead, use one of these options:

### Option 1: Built-in CSR Wizard (Recommended)

1. Click **Generate CSR** next to the Custom CSR field
2. Fill in the wizard:
   - **Country Code** (2-letter, e.g., `US`)
   - **State/Province** (e.g., `California`)
   - **City/Locality** (e.g., `San Jose`)
   - **Organization** (optional)
   - **Key Size** — 2048-bit (recommended) or 4096-bit
3. Click Generate — the CSR and private key are automatically populated

### Option 2: External CSR Generation

Generate with OpenSSL:

```bash
openssl req -new -newkey rsa:2048 -nodes \
  -keyout cc-prod.automate.builders.key \
  -out cc-prod.automate.builders.csr \
  -subj "/C=US/ST=California/L=San Jose/O=My Org/CN=cc-prod.automate.builders"
```

Then paste the CSR and private key into the connection form.

### Option 3: Auto-Generation During Renewal

If no CSR is provided in the form, netSSL automatically generates one locally during certificate renewal. This is used by the auto-renewal system.

## How Certificate Renewal Works

### Step 1: CSR

The system uses the CSR from the connection form (if provided) or generates one locally using node-forge. The CSR and private key are saved to the accounts folder.

### Step 2: DNS Challenge

Same as other connection types:
1. System creates a TXT record: `_acme-challenge.cc-prod.automate.builders`
2. Let's Encrypt validates the DNS record
3. System deletes the TXT record after validation

### Step 3: Certificate Upload

The certificate chain + private key are uploaded via multipart POST:

```
POST /dna/intent/api/v1/certificate?listOfUsers={server|ipsec|server,ipsec}
```

The upload is a multipart form with two files:
- `certFilePath` — Full certificate chain (leaf + intermediate + root)
- `pkFilePath` — Private key

### Step 4: Task Polling

Certificate import is asynchronous. After upload, the system polls:

```
GET /dna/intent/api/v1/task/{taskId}
```

Polling continues (every 3 seconds) until `endTime` is set in the task response, with a 2-minute timeout.

### Step 5: Service Restart

No action needed — Catalyst Center handles service restart internally after certificate import.

## Authentication

Catalyst Center uses token-based authentication:

1. **Token request:** `POST /dna/system/api/v1/auth/token` with Basic Auth
2. **Token caching:** Token is cached for ~55 minutes (CC tokens expire in 60 min)
3. **Subsequent requests:** Use `X-Auth-Token` header instead of Basic Auth
4. **Auto-refresh:** Token is automatically refreshed when it expires

## Certificate Chain

### Production

```
cc-prod.automate.builders (Leaf)
└── Let's Encrypt Intermediate (name rotates — check current chain with `openssl x509 -noout -issuer`)
    └── Let's Encrypt Root
```

### Trust Store

Catalyst Center's built-in truststore already includes ISRG Root X1 and X2, so no manual CA upload is needed for Let's Encrypt certificates. This is a significant advantage over VOS and ISE where CA certificates must be explicitly imported.

## Auto-Renewal

For automatic renewal, ensure:

1. **Enabled** = On (connection must be active)
2. **Auto Renew** = On
3. **DNS Provider** = Any API-based provider (not `custom`)

The cron job checks daily and renews certificates expiring within 7 days. If an existing certificate has 30+ days remaining, it is **reused** (re-uploaded to CC) without requesting a new one from Let's Encrypt.

No SSH configuration is needed — the entire flow is API-driven.

## Troubleshooting

### Authentication Fails (401)

**Causes:**
1. Wrong username/password
2. Account locked due to too many failed attempts
3. API access restricted by network policy

**Fix:** Verify credentials by testing manually:
```bash
curl -sk -X POST \
  -u admin:password \
  https://cc-prod.automate.builders/dna/system/api/v1/auth/token
```

### Certificate Upload Fails

**Cause:** Task reports an error after upload.

**Debug:** Check the renewal logs in the netSSL dashboard for the task failure reason. Common causes:
- Private key doesn't match the certificate
- Certificate format is invalid
- Certificate already exists with the same CN

### Task Polling Timeout

**Cause:** Certificate import taking longer than 2 minutes.

**Fix:** Check the Catalyst Center System Health dashboard for any issues. The certificate may still be processing — check CC GUI under **System** > **Settings** > **Certificates**.

### Verify Certificate

```bash
# Check certificate on Catalyst Center
openssl s_client -connect cc-prod.automate.builders:443 -servername cc-prod.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Expected output
# subject=CN = cc-prod.automate.builders
# issuer=C = US, O = Let's Encrypt, CN = <rotates, e.g. R12 or YR2 — not fixed>
# notBefore=...
# notAfter=...
```

### Check Certificate Expiration

```bash
echo | openssl s_client -connect cc-prod.automate.builders:443 2>/dev/null | openssl x509 -noout -dates
```

## Catalyst Center Admin Account

For netSSL to manage certificates, ensure the admin account has appropriate permissions:

1. Log into Catalyst Center
2. Navigate to **System** > **Users & Roles** > **Role Based Access Control**
3. Ensure the account has **Super Admin** or a role with certificate management permissions
4. The same credentials are used for both authentication and certificate operations
