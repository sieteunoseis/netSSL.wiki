Automated certificate management for Cisco Identity Services Engine (ISE) via the ISE Open API.

## CSR Methods

netSSL supports three CSR sources for ISE certificates:

| Method                                 | CN Control            | Private Key      | Install API     | Auto-Renewal                         |
| -------------------------------------- | --------------------- | ---------------- | --------------- | ------------------------------------ |
| **Generate via ISE API** (recommended) | ISE node FQDN (fixed) | Stays on ISE     | Bind            | Yes                                  |
| **Paste from ISE GUI**                 | Any CN                | Stays on ISE     | Bind (one-time) | No — pending CSR consumed after bind |
| **Generate locally**                   | Any CN                | Stored in netSSL | Import          | Yes — keypair regenerated each cycle |

## Supported Roles

Public CA (Let's Encrypt, ZeroSSL) certificates support:

| Role                   | Supported | Notes          |
| ---------------------- | --------- | -------------- |
| Admin                  | Yes       | Port 443       |
| Portal (Guest/Sponsor) | Yes       | Port 8443/8445 |
| EAP Authentication     | Yes       | Port 443       |
| SAML                   | Yes       | Port 443       |

**Not supported** (require both `clientAuth` and `serverAuth` EKU): pxGrid, ISE Messaging (IMS), RADIUS DTLS. Use ISE's internal CA or a private CA for these.

## Prerequisites

### ISE-Side

1. **Enable Open API** — Administration > System > Settings > API Service Settings → enable API Service
2. **Create API admin user** — Administration > System > Admin Access > Administrators > Admin Users → add user with **Super Admin** role (e.g. `netSSL-API`)
3. **Import Let's Encrypt CA chain** to Trusted Certificates store:
   - [R12 intermediate](https://letsencrypt.org/certs/2024/r12.pem) (or whichever intermediate signed your cert)
   - [ISRG Root X1](https://letsencrypt.org/certs/isrgrootx1.pem)
     netSSL attempts auto-upload but ISE's XML parser sometimes chokes on the apostrophe in `O=Let's Encrypt` — pre-import via GUI is the safe path.
4. **Resolve self-signed CN conflict** (only if using API CSR + Bind for the admin cert):
   ISE ships with a default self-signed cert (CN=`<hostname>`). Bind returns 409 if a trusted cert with the same CN exists.
   Fix: System Certificates → "Default self-signed server certificate" → **Replace Self-Signed Certificate** with a different CN like `ise01.local`.

### DNS

Create A records for each FQDN that will appear in the cert (admin node, guest portal URL, sponsor portal URL):

```
ise01.example.com    → 192.168.20.148
guest.example.com    → 192.168.20.148
sponsor.example.com  → 192.168.20.148
```

If using Cloudflare, set DNS-only (gray cloud) — do not proxy ISE traffic.

## Adding an ISE Connection

### Basic Info

Select **Cisco ISE** as application type, give the connection a name.

### Authentication

- **ISE Admin Node (PAN)** — primary admin FQDN (`ise01.example.com`)
- **Username / Password** — API admin credentials

### Certificate Tab

The wizard hides everything until you pick a **CSR Source**, then reveals the relevant fields per method.

**Certificate Purpose** (multi-select)

| Purpose                                  | Port |
| ---------------------------------------- | ---- |
| Admin / EAP / SAML / DTLS / pxGrid / IMS | 443  |
| Guest Portal                             | 8443 |
| Sponsor Portal                           | 8445 |

Selecting Admin or EAP triggers a full ISE app-server restart on bind (10–20 min). Portal-only and EAP-only complete in <90s.

**Per-source defaults** when you pick a source on a fresh connection:

- API → admin + guest + EAP + sponsor
- GUI / Local → guest + sponsor

These can be toggled freely; manual changes are preserved when you switch sources.

**ISE Node FQDNs** — primary node + secondaries. All nodes are added as SANs automatically (the primary also serves as the CN for API mode).

**Local mode panel** (only when source = `Generate locally`):

- **Certificate CN** — embedded as the CSR subject CN
- **Subject Alternative Names** — comma-separated FQDNs added as SANs (CN is auto-included so you don't repeat it)
- **Key Size** — RSA 2048/3072/4096
- **Generate CSR & Key** button — opens the CSR wizard, returns CSR + private key into the textareas below
- The rest of the form (provider, JSON config) stays hidden until generation completes

**Decoded CSR summary** appears under the CSR PEM textarea for paste/local sources, showing CN, subject, SANs, key algo/size, signature algo so you can verify before saving.

**Import Configuration JSON** (collapsible Advanced)
Auto-generated from the purpose checkboxes. Notable fields:

| Field               | Notes                                                                                                                                                                         |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`              | Friendly name on ISE. For local mode, a timestamp suffix (`YYYYMMDD-HHMMSS`) is appended at import time so each renewal is unique.                                            |
| `portalGroupTag`    | Per-connection — built as `netSSL <conn name> <portal labels>`, sanitized to ISE's `^[a-zA-Z0-9 ._/-]*$` regex, capped 80 chars. Only emitted when a portal role is selected. |
| `_selectedPurposes` | Internal — preserves which purpose cards were ticked (guest/sponsor both map to `portal: true`, so role flags alone are ambiguous).                                           |

### Advanced Tab

- **Auto Renew Certificate** — requires API-based DNS provider
- **Enable Connection** — toggles dashboard visibility

## Renewal Flow

### API CSR + Bind

```
1. Generate CSR on ISE       POST /api/v1/certs/certificate-signing-request
2. Export CSR PEM            GET  /api/v1/certs/certificate-signing-request/export/{host}/{id}
3. ACME DNS-01 challenge     (automated via DNS provider)
4. Upload CA certs to ISE    POST /api/v1/certs/trusted-certificate/import (skipped if present)
5. Bind signed cert          POST /api/v1/certs/signed-certificate/bind
```

Private key never leaves ISE. Friendly name conflicts (409) auto-deleted and retried.

### Local CSR + Import

```
1. (Renewal only) Regenerate CSR + keypair from stored subject/SANs/keysize
2. Persist new CSR + key to the connection
3. ACME DNS-01 challenge
4. Upload CA certs to ISE
5. Import cert + private key      POST /api/v1/certs/system-certificate/import
```

Keypair rotation prevents ISE's HTTP 409 "duplicate public key" on re-import. Friendly name gets a fresh timestamp suffix each renewal so ISE's name-uniqueness check passes.

### Paste from ISE GUI

Same as API CSR + Bind for issuance, but the pending CSR on ISE is consumed after the first bind, so renewals don't work — use API CSR or Local for anything you want auto-renewed.

## Multiple Certificates on the Same ISE Node

ISE supports multiple system certificates per node, each with its own roles and portal group tag. Common pattern:

| Connection | Purpose                          | CSR Method     | CN                    |
| ---------- | -------------------------------- | -------------- | --------------------- |
| #1         | admin + EAP (+ optional portals) | API CSR + Bind | `ise01.example.com`   |
| #2         | guest portal                     | Local          | `guest.example.com`   |
| #3         | sponsor portal                   | Local          | `sponsor.example.com` |

Each gets a distinct `portalGroupTag` automatically (per-connection, derived from the connection name + selected portal purposes). Two API-CSR connections targeting the same node will collide on CN and overwrite each other — give the second one a different CN by switching to Local mode.

**Multi-zone DNS**: if the SANs span Cloudflare zones, configure all relevant zones via API Keys & Settings → Cloudflare → **Refresh Zones** and tick everything netSSL should manage. The backend longest-suffix-matches each FQDN to the right zone automatically.

**Admin role caveat**: only one connection should have `admin: true`. Bind triggers a full ISE restart; netSSL handles this gracefully (fire-and-forget) but you don't want it firing repeatedly.

## Monitoring Target

The dashboard probes a single (host, port) per connection. Priority:

| Purpose(s)                                     | Probe target                 |
| ---------------------------------------------- | ---------------------------- |
| Admin / EAP / SAML / DTLS / pxGrid / IMS       | first ISE node FQDN **:443** |
| Guest only or Guest + Sponsor                  | guest portal URL **:8443**   |
| Sponsor only                                   | sponsor portal URL **:8445** |
| `multi_use` legacy with no `_selectedPurposes` | all three ports checked      |

For local mode, the probe host comes from `ise_csr_config.commonName` (the CN you set), so the dashboard shows `→ <CN>` as a secondary line.

## Portal Configuration (One-Time)

After the first import, bind the ISE portal to the netSSL portal group tag:

1. Work Centers > Guest Access > Portals & Components > **Sponsor Portals** (or **Guest Portals**)
2. Edit the portal → **Portal Settings** → set **FQDN** to your portal URL
3. Set **Portal Certificate Group Tag** to `netSSL <conn name> <portal labels>` (the value auto-generated in the connection's import config JSON)
4. Save

Subsequent renewals replace the cert tagged with that group; no portal config change needed.

## Known Issues

### Self-Signed CN Conflict (409 on Bind)

`Failed to bind certificate because there are one or more trusted certificate(s) with the same subject name and issuer but having a different serial number`
ISE's default self-signed cert shares the CN. Replace it with a different CN (e.g. `ise01.local`) — see Prerequisites. netSSL also strips trust roles from conflicting certs before binding as a fallback.

### pxGrid / IMS / DTLS Need clientAuth EKU

Public CAs only issue `serverAuth`. netSSL strips these roles automatically when using LE. Use ISE's internal CA for these certs.

### ISE Apostrophe Bug

ISE's API may reject CA cert uploads containing apostrophes (`O=Let's Encrypt`). Workarounds:

1. Pre-import CA certs via the ISE GUI
2. Use ZeroSSL (no apostrophe in `O=`)

### ISE WAF

ISE requires `Referer` and `Origin` headers on mutating API calls. Handled automatically.

## Verification

```bash
# Admin (443)
openssl s_client -connect ise01.example.com:443 -servername ise01.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# Sponsor portal (8445)
openssl s_client -connect sponsor.example.com:8445 -servername sponsor.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# List ISE system certs
curl -sk -u netSSL-API:password \
  https://ise01.example.com/api/v1/certs/system-certificate/ise01.example.com | jq
```
