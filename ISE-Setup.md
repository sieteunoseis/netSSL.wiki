Automated certificate management for Cisco Identity Services Engine (ISE) via the ISE Open API.

## CSR Methods

netSSL supports two CSR sources for ISE certificates:

| Method                   | Primary Hostname (CN)                                                                                        | Private Key      | Install API | Auto-Renewal                         | Requirements                                                                                                                                     | Best For                                                                                            |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- | ----------------- | ----------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Generate via ISE API** | ISE node FQDN (fixed), and that FQDN is *always* added as a SAN too — a Cisco API requirement, not configurable | Stays on ISE     | Bind        | Yes                                    | The ISE admin node's own FQDN must be included in the certificate's SAN list — you can't request a cert covering only a portal hostname this way    | One combined certificate covering both the ISE admin interface and guest/sponsor portals on the same node |
| **Generate locally**     | Any CN you choose (e.g. your portal FQDN)                                                                       | Stored in netSSL | Import      | Yes — keypair regenerated each cycle   | None — the ISE node's own FQDN is *not* included unless you add it yourself as a SAN                                                                 | A dedicated guest/sponsor portal certificate, decoupled from the ISE admin interface                   |

> Since Chrome 58 (2017), browsers validate hostnames only against the SAN list — the CN is ignored. Whatever ends up as the Primary Hostname (CN) is always duplicated into the SAN list automatically for this reason.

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
3. **Import the Let's Encrypt CA chain** to Trusted Certificates store — after adding the connection, use the **Check ISE Trust** button (Connection → Tools tab) to see exactly which root/intermediate certs this specific chain needs and whether ISE already trusts them. Let's Encrypt runs multiple parallel root hierarchies that rotate over time (e.g. `ISRG Root X1`/`X2`, `Root YR`, `Root YE` and their intermediates as of mid-2026) — don't hardcode a specific intermediate name from an old guide; always check current values against [letsencrypt.org/certificates](https://letsencrypt.org/certificates/) or the Check ISE Trust tool.
   - netSSL attempts auto-upload, but ISE's Open API has a WAF rule that flags the apostrophe in `O=Let's Encrypt` as a possible SQL-injection pattern and blocks the request with `"Security Check Failed"` — this is a real ISE bug, not a netSSL one, and pre-importing the CA chain via the ISE GUI (Administration > System > Certificates > Trusted Certificates > Import) is the reliable workaround.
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
- Local → guest + sponsor

These can be toggled freely; manual changes are preserved when you switch sources.

**ISE Node FQDNs** — the ISE nodes the signed certificate is installed onto. These are deployment targets, not part of the certificate's identity — *except* in **Generate via ISE API** mode, where the primary node's FQDN is required as the certificate's Primary Hostname (CN) and SAN.

**Local mode panel** (only when source = `Generate locally`):

- **Primary Hostname (CN)** — embedded as the CSR subject CN, typically your portal FQDN
- **Subject Alternative Names** — comma-separated FQDNs added as SANs (CN is auto-included so you don't repeat it)
- **Key Size** — RSA 2048/3072/4096
- **Generate CSR & Key** button — opens the CSR wizard, returns CSR + private key into the textareas below
- The rest of the form (provider, JSON config) stays hidden until generation completes

**Decoded CSR summary** appears under the CSR PEM textarea once a local CSR is generated, showing CN, subject, SANs, key algo/size, signature algo so you can verify before saving. A **Certificate Preview** panel at the bottom of the tab also shows a live summary (CN, SANs, O/OU/L/ST/C) built from whatever's currently filled in, even before generating.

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

### ISE Apostrophe Bug — "Security Check Failed" (HTTP 400)

ISE's Open API runs a WAF-style input filter on mutating requests that flags an equals-sign-followed-by-apostrophe pattern (`='`) as a possible SQL-injection attempt. The apostrophe in `O=Let's Encrypt` — present in the CA cert's Issuer field — trips this filter and the upload is rejected with `"Security Check Failed"`, even though the certificate itself is completely valid. This is a real ISE bug (confirmed against multiple ISE versions), not a netSSL one.

Because the CA cert never actually gets uploaded, the *next* step — importing the identity certificate — typically fails right after with a **different** error: `"Failed to verify certificate path"` (HTTP 422), since ISE can't build a trust chain without that intermediate. If you see the 422, check the renewal log a few lines up for the 400 that caused it.

Workarounds:

1. Pre-import the CA chain via the ISE GUI (Administration > System > Certificates > Trusted Certificates > Import) — the GUI doesn't hit the same WAF filter as the Open API. Use **Check ISE Trust** (see below) to see exactly which certs are missing before doing this.
2. Use ZeroSSL instead of Let's Encrypt (no apostrophe in its `O=` field)

### ISE WAF

ISE requires `Referer` and `Origin` headers on mutating API calls. Handled automatically.

## Checking Trust Store Status

Every ISE+Let's Encrypt connection's **Tools** tab has a **Check ISE Trust** button. It:

- Walks this connection's actual downloaded certificate chain and checks each link against ISE's trust store, including bridging up to the self-signed root even though Let's Encrypt never sends that cert directly
- Cross-references every Let's Encrypt root/intermediate netSSL knows about (not just the ones this connection currently uses) against what's trusted on ISE, so you can pre-trust a rotation before it ever causes a renewal failure
- Is exactly the diagnostic the "Security Check Failed" and "Failed to Verify Certificate Path" errors above call for — run it first before manually poking around ISE's Trusted Certificates list

The known-CA list it checks against lives in `backend/src/data/le-intermediates.json` and refreshes automatically via a scheduled GitHub Action every 6 months (or run `npm run update-le-intermediates` manually).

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
