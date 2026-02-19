# General Setup (ESXi, PiKVM, Linux)

This guide covers certificate management for general SSH-accessible systems — VMware ESXi, PiKVM, Linux servers, or any host that accepts certificate files via SFTP.

## Overview

General connections support two deployment modes:

| Mode | Requirements | Description |
|------|-------------|-------------|
| **SSH/SFTP Upload** | SSH access + remote paths configured | Automated: uploads cert files via SFTP, runs restart command |
| **Manual Download** | None | Manual: download cert files from netSSL and deploy yourself |

The workflow:
1. Provide a CSR (use the built-in generator or bring your own)
2. Certificate is requested from Let's Encrypt via DNS challenge
3. Certificate files are uploaded via SFTP to configured paths (or made available for download)
4. Optional restart command is executed on the remote system

## Prerequisites

- Custom CSR (generated via netSSL wizard or externally)
- DNS provider with API access (for automated DNS challenges)
- For SSH/SFTP deployment:
  - SSH access to the target system
  - Username and password
  - Known file paths for certificate and key on the remote system

## Adding a General Connection

### Required Fields

| Field | Description | Example |
|-------|-------------|---------|
| **Name** | Friendly name | `ESXi Host` |
| **Application Type** | Select `general` | `general` |
| **Hostname** | System hostname | `esxi01` |
| **Domain** | Domain name | `automate.builders` |
| **SSL Provider** | Certificate authority | `letsencrypt` or `zerossl` |
| **DNS Provider** | DNS service for challenges | `cloudflare` |
| **Custom CSR** | Certificate Signing Request | (use Generate CSR button) |

### SSH/SFTP Settings (Advanced Tab)

| Field | Description | Example |
|-------|-------------|---------|
| **Enable SSH** | Enable SFTP certificate deployment | `true` |
| **Username** | SSH username | `root` |
| **Password** | SSH password | `*****` |
| **Remote Certificate Path** | Where to upload the certificate | `/etc/vmware/ssl/rui.crt` |
| **Remote Key Path** | Where to upload the private key | `/etc/vmware/ssl/rui.key` |
| **Remote Chain Path** | Where to upload the full chain (optional) | `/etc/vmware/ssl/castore.pem` |
| **Restart Command** | Command to restart services (optional) | See examples below |

## CSR Generation

Use the built-in **Generate CSR** button on the Add/Edit Connection form:

1. Click **Generate CSR** next to the Custom CSR field
2. Fill in the wizard:
   - **Country Code** (2-letter, e.g., `US`)
   - **State/Province** (e.g., `California`)
   - **City/Locality** (e.g., `San Francisco`)
   - **Organization** (optional)
   - **Key Size** — 2048-bit (recommended) or 4096-bit
3. Click Generate — the CSR and private key are automatically populated

Alternatively, generate externally with OpenSSL:

```bash
openssl req -new -newkey rsa:2048 -nodes \
  -keyout esxi01.automate.builders.key \
  -out esxi01.automate.builders.csr \
  -subj "/C=US/ST=California/L=San Francisco/O=My Org/CN=esxi01.automate.builders"
```

Then paste the CSR and private key into the connection form.

## Example Configurations

### VMware ESXi

| Field | Value |
|-------|-------|
| **Remote Certificate Path** | `/etc/vmware/ssl/rui.crt` |
| **Remote Key Path** | `/etc/vmware/ssl/rui.key` |
| **Restart Command** | `/etc/init.d/hostd restart && /etc/init.d/vpxa restart` |

ESXi uses `keyboard-interactive` SSH authentication (not standard password auth). netSSL supports this automatically.

### PiKVM (KVMD)

| Field | Value |
|-------|-------|
| **Remote Certificate Path** | `/etc/kvmd/nginx/ssl/server.crt` |
| **Remote Key Path** | `/etc/kvmd/nginx/ssl/server.key` |
| **Restart Command** | `/etc/init.d/S99kvmd-nginx restart` |

> **Note:** PiKVM uses BusyBox — `systemctl` is not available. Use `/etc/init.d/` scripts instead.

### Linux Server (nginx)

| Field | Value |
|-------|-------|
| **Remote Certificate Path** | `/etc/ssl/certs/mysite.crt` |
| **Remote Key Path** | `/etc/ssl/private/mysite.key` |
| **Remote Chain Path** | `/etc/ssl/certs/mysite-fullchain.pem` |
| **Restart Command** | `systemctl restart nginx` |

### Linux Server (Apache)

| Field | Value |
|-------|-------|
| **Remote Certificate Path** | `/etc/ssl/certs/mysite.crt` |
| **Remote Key Path** | `/etc/ssl/private/mysite.key` |
| **Remote Chain Path** | `/etc/ssl/certs/mysite-chain.pem` |
| **Restart Command** | `systemctl restart apache2` |

## How SFTP Upload Works

When SSH is enabled and paths are configured:

1. **Connect** — SSH connection established using configured credentials
2. **Backup** — Existing files are backed up with timestamp suffix (e.g., `rui.crt.bak.2025-02-19T14-30-45Z`)
3. **Upload** — New certificate files uploaded via SFTP:
   - `certificate.pem` → Remote Certificate Path
   - `private_key.pem` → Remote Key Path
   - `fullchain.pem` → Remote Chain Path (if configured)
4. **Restart** — Restart command executed (if configured)
5. **Verify** — Results logged for review

If SSH connection fails, the certificate files remain available for manual download from the netSSL dashboard.

### Supported SSH Algorithms

netSSL supports a broad range of SSH algorithms for compatibility with older systems:

| Type | Algorithms |
|------|-----------|
| Key Exchange | diffie-hellman-group14-sha256, diffie-hellman-group14-sha1, diffie-hellman-group-exchange-sha256 |
| Cipher | aes256-ctr, aes192-ctr, aes128-ctr, aes256-cbc, aes192-cbc, aes128-cbc |
| HMAC | hmac-sha2-256, hmac-sha2-512, hmac-sha1 |
| Host Key | ssh-rsa, ecdsa-sha2-nistp256/384/521 |

## Manual Download (No SSH)

If SSH is not enabled, certificates are saved to disk and available for download from the netSSL dashboard:

1. Run certificate renewal from the dashboard
2. Click the download icon on the connection card
3. Files available:
   - `certificate.pem` — Domain certificate
   - `private_key.pem` — Private key
   - `fullchain.pem` — Full certificate chain
   - `domain.example.com.crt` / `.key` — Alternate format

Then deploy manually:

```bash
# Example: SCP to ESXi
scp certificate.pem root@esxi01.automate.builders:/etc/vmware/ssl/rui.crt
scp private_key.pem root@esxi01.automate.builders:/etc/vmware/ssl/rui.key
ssh root@esxi01.automate.builders "/etc/init.d/hostd restart && /etc/init.d/vpxa restart"
```

## Auto-Renewal

For automatic renewal with SSH deployment:

1. **Enabled** = On
2. **Auto Renew** = On
3. **Enable SSH** = On
4. **Remote paths** configured
5. **DNS Provider** = Any API-based provider (not `custom`)

The system will automatically renew and deploy certificates before they expire.

## Verification

### Check Certificate on Remote Host

```bash
# ESXi
openssl s_client -connect esxi01.automate.builders:443 -servername esxi01.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# nginx/Apache
openssl s_client -connect mysite.automate.builders:443 -servername mysite.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# PiKVM (default port 443)
openssl s_client -connect pikvm.automate.builders:443 -servername pikvm.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

### Check Certificate Expiration

```bash
echo | openssl s_client -connect esxi01.automate.builders:443 2>/dev/null | openssl x509 -noout -dates
```

### View Renewal Logs

Check the connection's renewal logs in the netSSL dashboard (click "View Logs" on the connection card) or inspect the log file directly:

```
accounts/connection-{id}/renewal.log
```
