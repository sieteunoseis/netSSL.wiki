This guide covers certificate management for Cisco Voice Operating System (VOS) platforms including CUCM, CUC, CER, and IM&P.

## Overview

VOS connections use a fully automated workflow:

1. CSR is generated via the VOS Platform API
2. Certificate is requested from Let's Encrypt via DNS challenge
3. CA certificates are uploaded to the VOS trust store
4. Identity certificate chain is uploaded via API
5. Tomcat service is optionally restarted via SSH

## Prerequisites

- VOS system with HTTPS API access (typically port 8443)
- Admin credentials (OS Administration username/password)
- DNS provider with API access (for automated DNS challenges)
- SSH access (optional, required for automatic service restart)

> **Password expiry:** CUCM's OS Admin/CLI accounts (`administrator`, `cert_administrator`, etc.) are subject to a password max-age policy. If the account netSSL uses expires, API calls and SSH restarts fail with auth errors. Disable expiry for that account at the CLI: `set password expiry user maximum-age disable <userid>` — see [[Troubleshooting#OS Admin Password Expired — API/SSH Auth Failures]].

## Adding a VOS Connection

### Required Fields

| Field                | Description                | Example                    |
| -------------------- | -------------------------- | -------------------------- |
| **Name**             | Friendly name              | `CUCM Publisher`           |
| **Application Type** | Select `vos`               | `vos`                      |
| **Hostname**         | System hostname            | `cucm01-pub`               |
| **Domain**           | Domain name                | `automate.builders`        |
| **Username**         | OS Admin username          | `administrator`            |
| **Password**         | OS Admin password          | `*****`                    |
| **SSL Provider**     | Certificate authority      | `letsencrypt` or `zerossl` |
| **DNS Provider**     | DNS service for challenges | `cloudflare`               |

### Advanced Settings

| Field            | Description                           | Default |
| ---------------- | ------------------------------------- | ------- |
| **Enable SSH**   | Allow SSH for service restart         | `false` |
| **Auto Restart** | Restart Tomcat after cert install     | `false` |
| **Auto Renew**   | Enable automatic renewal              | `false` |
| **Enabled**      | Connection participates in monitoring | `true`  |

> **Note:** Auto Restart requires Enable SSH to be turned on. The SSH credentials use the same username/password as the API.

## How Certificate Renewal Works

### Step 1: CSR Generation

The system generates a fresh CSR from the VOS API each time:

```
POST /platformcom/api/v1/certmgr/config/csr
```

Parameters: commonName (FQDN), keyType (RSA), keyLength (2048), hashAlgorithm (SHA256)

> **Important:** VOS does not accept cached CSRs — using a previously generated CSR causes HTTP 500 errors. The system automatically clears any cached CSRs before generating a new one.

### Step 2: DNS Challenge

1. System creates a TXT record: `_acme-challenge.cucm01-pub.automate.builders`
2. Let's Encrypt validates the DNS record
3. System deletes the TXT record after validation

### Step 3: CA Certificate Upload

Before uploading the identity certificate, the CA chain must be in the VOS trust store:

```
GET  /platformcom/api/v1/certmgr/config/trust/certificate?service=tomcat  (check existing)
POST /platformcom/api/v1/certmgr/config/trust/certificates               (upload missing)
```

The system checks which CA certs are already installed and only uploads missing ones (the Let's Encrypt intermediate and root — the specific names rotate over time, e.g. `R1x`/`E1x` or the newer `Root YR`/`Root YE` hierarchies).

### Step 4: Identity Certificate Upload

```
POST /platformcom/api/v1/certmgr/config/identity/certificates
```

Uploads only the **leaf certificate** for the `tomcat` service — the CA chain (intermediate + root) was already uploaded to the trust store in Step 3.

> **Requirement:** send the leaf only here. VOS validates every entry in the `certificates` array against the pending CSR's keypair, so including the intermediate/root causes CUCM to reject the upload with a misleading `"CSR public key and Certificate public key do not match"` error.

### Step 5: Service Restart (Optional)

If SSH is enabled and Auto Restart is on, the system connects via SSH and runs:

```
utils service restart Cisco Tomcat
```

The system monitors output for status patterns (`[STOPPING]`, `[STARTING]`, `[RUNNING]`) with a 5-minute timeout.

If SSH fails, the certificate is still installed — you'll just need to manually restart:

```bash
ssh admin@cucm01-pub.automate.builders
admin: utils service restart Cisco Tomcat
```

## Certificate Chain

### Production

```
cucm01-pub.automate.builders (Leaf)
└── Let's Encrypt Intermediate (name rotates — check current chain with `openssl x509 -noout -issuer`)
    └── Let's Encrypt Root
```

### Staging

```
cucm01-pub.automate.builders (Leaf)
└── (STAGING) Fake LE Intermediate X1
    └── (STAGING) Fake LE Root X1
```

## Auto-Renewal

For automatic renewal, ensure:

1. **Enabled** = On (connection must be active)
2. **Auto Renew** = On
3. **DNS Provider** = Any API-based provider (not `custom`)

The cron job checks daily and renews certificates expiring within 7 days. If an existing certificate has 30+ days remaining, it is **reused** (re-uploaded to VOS) without requesting a new one from Let's Encrypt.

## Troubleshooting

### CSR Generation Fails (HTTP 500)

**Cause:** Cached CSR on the VOS system.

**Solution:** The system auto-clears cached CSRs. If it still fails, manually clear via VOS API:

```
DELETE /platformcom/api/v1/certmgr/config/csr
```

### Certificate Upload Fails — "Trust store missing CA"

**Cause:** Intermediate or root certificate not in VOS trust store.

**Solution:** The system uploads CA certs automatically. If it fails, manually upload `intermediate.crt` and `root.crt` via VOS OS Administration > Security > Certificate Management > Upload Certificate/Certificate Chain.

### Service Restart Timeout

**Cause:** Tomcat restart taking longer than 5 minutes, or SSH connection issues.

**Solution:** Manually restart via SSH:

```bash
ssh admin@cucm01-pub.automate.builders
admin: utils service restart Cisco Tomcat
```

### Verify Certificate

```bash
# Check certificate on CUCM
openssl s_client -connect cucm01-pub.automate.builders:8443 -servername cucm01-pub.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Expected output
# subject=CN = cucm01-pub.automate.builders
# issuer=C = US, O = Let's Encrypt, CN = <rotates, e.g. R12 or YR2 — not fixed>
# notBefore=...
# notAfter=...
```
