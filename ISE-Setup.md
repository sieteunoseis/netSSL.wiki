This guide covers automated certificate management for Cisco Identity Services Engine (ISE) using Let's Encrypt via the ISE Open API.

## Overview

netSSL supports two certificate installation methods for ISE:

| Method                 | How It Works                                                                        | Private Key Location                |
| ---------------------- | ----------------------------------------------------------------------------------- | ----------------------------------- |
| **API CSR + Bind**     | CSR generated on ISE via API, signed by Let's Encrypt, bound back to ISE            | Stays on ISE (never leaves the box) |
| **Local CSR + Import** | CSR generated locally by netSSL, signed by Let's Encrypt, imported with private key | Stored in netSSL, uploaded to ISE   |

The **API CSR + Bind** method is recommended because the private key never leaves ISE.

### Supported Certificate Roles

ISE certificates can serve multiple roles. Public CA certificates (Let's Encrypt, ZeroSSL) support the following:

| Role               | Supported | Notes                                  |
| ------------------ | --------- | -------------------------------------- |
| Admin              | Yes       | ISE admin portal (port 443)            |
| Portal             | Yes       | Guest/Sponsor portals (port 8443/8445) |
| EAP Authentication | Yes       | 802.1X authentication                  |
| SAML               | Yes       | SAML SSO                               |

The following roles are **not supported** with public CA certificates and are not available in netSSL:

| Role                | Why Not Supported                                                              |
| ------------------- | ------------------------------------------------------------------------------ |
| pxGrid              | Requires both clientAuth and serverAuth EKU — public CAs only issue serverAuth |
| ISE Messaging (IMS) | Requires both clientAuth and serverAuth EKU                                    |
| RADIUS DTLS         | Requires clientAuth EKU                                                        |

> **Note:** For pxGrid, IMS, and RADIUS DTLS, use ISE's internal CA or a private CA that issues dual-purpose certificates.

## Prerequisites

### ISE Configuration

1. **Enable ISE Open API**
   - Navigate to **Administration > System > Settings > API Service Settings**
   - Enable **API Service**

2. **Create an API Admin Account**
   - Navigate to **Administration > System > Admin Access > Administrators > Admin Users**
   - Click **Add > Create an Admin User**
   - Set username (e.g., `netSSL-API`) and a strong password
   - Assign admin group: **Super Admin** (or a custom group with certificate management permissions)

3. **Import Let's Encrypt CA Certificates to Trust Store**

   ISE must trust the Let's Encrypt certificate chain before it will accept a signed certificate. Import these to the ISE trust store (**Administration > System > Certificates > Trusted Certificates > Import**):

   | Certificate  | Subject                         | Download                                                     |
   | ------------ | ------------------------------- | ------------------------------------------------------------ |
   | Intermediate | `CN=R12, O=Let's Encrypt, C=US` | [R12](https://letsencrypt.org/certs/2024/r12.pem)            |
   | Root         | `CN=ISRG Root X1`               | [ISRG Root X1](https://letsencrypt.org/certs/isrgrootx1.pem) |

   > **Important:** Check which intermediate signed your certificate (R11, R12, R13, etc.) and ensure that specific intermediate is in the trust store. netSSL will attempt to upload these automatically, but manual pre-import avoids issues with ISE's XML parser and the apostrophe in "Let's Encrypt" (see [Known Issues](#known-issues)).

4. **Resolve Self-Signed Certificate Conflict** (Critical for API CSR + Bind method)

   ISE ships with a default self-signed certificate (CN=`<hostname>`) in both the System and Trusted certificate stores. The bind API returns **409** if a trusted certificate with the same CN already exists.

   The self-signed cert often can't be deleted directly because it's referenced by the ISE Internal CA certificate (#00003) in a circular dependency.

   **Fix:** Replace the default self-signed system certificate with one using a different CN:
   1. Navigate to **Administration > System > Certificates > System Certificates**
   2. Select the "Default self-signed server certificate"
   3. Click **Replace Self-Signed Certificate** (or generate a new self-signed cert)
   4. Set the CN to something that won't conflict (e.g., `ise01.local`)
   5. Submit

   This updates both the system and trusted certificate stores, removing the CN conflict. The self-signed cert isn't serving any purpose once you install a real certificate.

### DNS Configuration

Create DNS A records pointing to your ISE node(s):

```
ise01.automate.builders    → 192.168.20.148    # ISE node
guest1.automate.builders   → 192.168.20.148    # Guest portal URL
portal.automate.builders   → 192.168.20.148    # Sponsor portal URL
```

> **Important:** If using Cloudflare, set proxy status to **DNS only** (gray cloud) — do not proxy ISE traffic.

## Adding an ISE Connection in netSSL

### Step 1: Basic Info

Select **Cisco ISE** as the application type and give your connection a name.

![netSSL ISE Basic Info](images/ise/netssl-ise-basic-info.png)

### Step 2: Authentication

Enter your ISE Primary Admin Node (PAN) FQDN and the API admin credentials.

| Field                    | Description                    | Example                   |
| ------------------------ | ------------------------------ | ------------------------- |
| **ISE Admin Node (PAN)** | FQDN of the Primary Admin Node | `ise01.automate.builders` |
| **Username**             | ISE API admin username         | `netSSL-API`              |
| **Password**             | ISE API admin password         | `*****`                   |

![netSSL ISE Authentication](images/ise/netssl-ise-authentication.png)

### Step 3: Certificate Configuration

The certificate tab lets you configure what the certificate is for, which nodes to include, and how to generate the CSR.

![netSSL ISE Certificate Tab](images/ise/netssl-ise-certificate-tab.png)

#### Certificate Purpose

Select what the certificate will be used for. This determines which ISE service roles are assigned during import:

| Purpose                | Port | Roles Assigned     |
| ---------------------- | ---- | ------------------ |
| **Multi-Use**          | 443  | Admin, Portal, EAP |
| **Admin**              | 443  | Admin              |
| **Guest Portal**       | 8443 | Portal             |
| **Sponsor Portal**     | 8445 | Portal             |
| **EAP Authentication** | 443  | EAP                |
| **SAML**               | 443  | SAML               |

#### ISE Node FQDNs

The primary node where the CSR is generated. The first node becomes the certificate's Common Name (CN).

#### Additional SANs

Additional Subject Alternative Names to include in the certificate. For portal certificates, this is typically the portal URL (e.g., `guest1.automate.builders`).

#### SSL & DNS Provider

- **SSL Provider:** `Let's Encrypt` (recommended) or `ZeroSSL`
- **DNS Provider:** Your DNS provider with API access (e.g., `Cloudflare`)

#### CSR Source

- **Generate via ISE API (Recommended):** netSSL generates the CSR on ISE via the Open API. The private key stays on ISE. The signed certificate is bound back to the pending CSR.
- **Paste from ISE GUI:** Manually generate a CSR in the ISE GUI, copy the PEM, and paste it into netSSL.

#### ISE GUI CSR Generation (Reference)

If generating the CSR manually in the ISE GUI, navigate to **Administration > System > Certificates > Certificate Signing Requests > Generate Certificate Signing Requests**:

![ISE CSR Generation - Multi-Use](images/ise/ise-csr-multi.png)

Add all required SANs (the ISE node FQDN is automatically included):

![ISE CSR SAN Configuration](images/ise/ise-csr-san.png)

#### Advanced: Import Configuration JSON

The collapsible JSON section at the bottom shows the exact configuration that will be sent to ISE when importing/binding the certificate. This is auto-generated based on your purpose selection but can be manually edited for advanced use cases.

Key fields in the import config:

| Field                          | Purpose                                                                                                                                                                                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`                         | **Certificate friendly name on ISE.** ISE uses this as a unique key — two certificates with the same name on the same node will overwrite each other. netSSL auto-generates descriptive names based on selected purposes (e.g., "netSSL Admin + EAP Authentication + Guest Portal"). |
| `portalGroupTag`               | Which ISE portal certificate group this cert belongs to. Portals reference certs by group tag.                                                                                                                                                                                       |
| `portal`, `admin`, `eap`, etc. | Role flags — which ISE services use this certificate.                                                                                                                                                                                                                                |
| `allow*` flags                 | Controls whether ISE allows replacing existing certs, transferring portal tags, etc.                                                                                                                                                                                                 |

#### Cloudflare Zone ID Override

When using Cloudflare as the DNS provider, the global `CF_ZONE` setting is used for DNS-01 challenges by default. If your certificate includes SANs on a **different Cloudflare zone** (e.g., `sponsor.otherdomain.com` while the default zone is `example.com`), enter the target zone ID in the **Cloudflare Zone ID Override** field.

You can find your Zone ID in the Cloudflare dashboard under **Overview** for the target domain (right sidebar, "API" section).

> **Note:** The Cloudflare API token must have DNS Edit permissions on both zones.

### Step 4: Advanced Settings

- **Auto Renew Certificate:** Enable to automatically renew before expiration (requires API-based DNS provider)
- **Enable Connection:** Toggle connection visibility on the dashboard

![netSSL ISE Advanced Tab](images/ise/netssl-ise-advanced-tab.png)

## How Certificate Renewal Works

### API CSR + Bind Flow

This is the default and recommended flow when CSR Source is set to "Generate via ISE API":

```
1. Generate CSR on ISE          POST /api/v1/certs/certificate-signing-request
2. Export CSR PEM                GET  /api/v1/certs/certificate-signing-request/export/{host}/{id}
3. Request cert from LE          ACME DNS-01 challenge (automated via DNS provider API)
4. Upload CA certs to ISE        POST /api/v1/certs/trusted-certificate/import (skips if already present)
5. Bind signed cert to CSR       POST /api/v1/certs/signed-certificate/bind
```

**Key details:**

- The private key **never leaves ISE** — ISE generates the key pair when creating the CSR
- If a CSR with the same Friendly Name already exists (409), netSSL automatically deletes it and retries
- CA certificates are fingerprint-matched — if already present in the trust store, the upload is skipped
- The bind uses the leaf certificate only (not the full chain)

### Local CSR + Import Flow

Used when CSR Source is set to "Paste from ISE GUI" or when the bind flow fails:

```
1. Use provided/pasted CSR       (from ISE GUI or local generation)
2. Request cert from LE           ACME DNS-01 challenge
3. Upload CA certs to ISE         POST /api/v1/certs/trusted-certificate/import
4. Import cert + key to ISE       POST /api/v1/certs/system-certificate/import
```

> **Note:** This method requires the private key to be available. When using a CSR from the ISE GUI, the private key stays on ISE and isn't available for the import API — use the API CSR + Bind method instead.

## ISE Trust Store Requirements

ISE requires the complete CA chain in its trust store before accepting a certificate:

```
ise01.automate.builders (Leaf — bound/imported as system cert)
└── R12 (Let's Encrypt Intermediate — must be in trust store)
    └── ISRG Root X1 (Let's Encrypt Root — must be in trust store)
```

netSSL automatically uploads CA certificates and skips any that are already present (fingerprint match).

## Multiple Certificates on the Same ISE Node

ISE supports multiple system certificates on the same node, each serving different roles and portal group tags. This is useful when you want separate certificates for different portals (e.g., guest portal on `guest.example.com` vs sponsor portal on `sponsor.otherdomain.com`).

### How ISE Identifies Certificates

ISE uses two keys when matching certificates:

1. **Friendly name** — If you import or bind two certificates with the **same name** on the same node, the second one overwrites the first.
2. **Subject (CN)** — The bind API matches by Common Name. If two certificates share the same CN, the bind **replaces** the existing cert regardless of the friendly name.

> **Critical:** When using the **API CSR + Bind** method, ISE generates the CSR with the node's FQDN as the CN (e.g., `ise01.example.com`). If two connections target the same ISE node and both use API CSR + Bind, they will have the same CN and **the second bind will overwrite the first certificate**.

**To avoid this:** The second certificate must use a **different CSR method** (local CSR generation or paste from GUI) with a different CN (e.g., `sponsor.otherdomain.com` instead of `ise01.example.com`). Use the **import API** instead of bind for the second cert — import matches by friendly name, not subject.

| Connection   | CSR Method         | CN                        | Install Method | Safe?                            |
| ------------ | ------------------ | ------------------------- | -------------- | -------------------------------- |
| Connection 1 | API CSR + Bind     | `ise01.example.com`       | Bind           | Yes                              |
| Connection 2 | API CSR + Bind     | `ise01.example.com`       | Bind           | **No — overwrites Connection 1** |
| Connection 2 | Local CSR + Import | `sponsor.otherdomain.com` | Import         | Yes — different CN               |

### Setting Up Multiple Certificates

Create a **separate netSSL connection** for each certificate. Each connection must have a **unique name** in the Advanced Import Configuration JSON.

netSSL v2.3.2+ auto-generates descriptive names based on your purpose selection:

| Connection   | Selected Purposes        | Auto-Generated Name                                |
| ------------ | ------------------------ | -------------------------------------------------- |
| Connection 1 | Admin, EAP, Guest Portal | `netSSL Admin + EAP Authentication + Guest Portal` |
| Connection 2 | Sponsor Portal           | `netSSL Sponsor Portal`                            |

Each connection also needs its own **portal group tag** so ISE assigns the certificate to the correct portal:

**Connection 1 — Admin + EAP + Guest Portal:**

```json
{
  "name": "netSSL Admin + EAP Authentication + Guest Portal",
  "admin": true,
  "eap": true,
  "portal": true,
  "portalGroupTag": "Guest Portal Certificate Group",
  ...
}
```

**Connection 2 — Sponsor Portal only:**

```json
{
  "name": "netSSL Sponsor Portal",
  "admin": false,
  "eap": false,
  "portal": true,
  "portalGroupTag": "Sponsor Portal Certificate Group",
  ...
}
```

### Multi-Zone DNS Challenges

If your certificates span different DNS zones (e.g., `guest.example.com` on one Cloudflare zone and `sponsor.otherdomain.com` on another), use the **Cloudflare Zone ID Override** field on the connection that targets the non-default zone. The global `CF_ZONE` setting handles the default zone; the override handles the alternate zone.

### Admin Role and ISE Restarts

When a certificate includes the **admin** role, binding it triggers a **full ISE application server restart** (10-20+ minutes). Plan accordingly:

- Only one connection should have `admin: true` — typically the main connection
- Portal-only and EAP-only binds reload only the specific service and complete in under 90 seconds
- netSSL handles admin role timeouts gracefully — the bind is fire-and-forget, and the certificate is applied once ISE finishes restarting

### Duplicate Name Warning

netSSL v2.3.2+ warns you when saving a connection if another ISE connection targets the same node with the same certificate name. Update the `name` field in the Advanced Import Configuration JSON to make it unique.

## Known Issues

### Self-Signed Certificate Conflict (409 on Bind)

**Error:** `Failed to bind certificate because there are one or more trusted certificate(s) with the same subject name and issuer but having a different serial number`

**Cause:** ISE's default self-signed cert has the same CN as the certificate you're trying to bind. The self-signed cert exists in the trusted certificate store and can't be deleted due to a circular dependency with the ISE Internal CA cert.

**Fix:** Replace the self-signed cert with a different CN (e.g., `ise01.local`). See [Prerequisites](#resolve-self-signed-certificate-conflict-critical-for-api-csr--bind-method).

netSSL also attempts to automatically resolve this by stripping trust roles from conflicting certificates before binding.

### pxGrid and ISE Messaging Roles Require clientAuth EKU

**Error:** `Certificate for pxGrid/IMS must contain both client and server authentication in the Extended Key Usage (EKU) extension`

**Cause:** Let's Encrypt certificates only include `serverAuth` in their EKU. ISE requires both `serverAuth` and `clientAuth` for pxGrid and ISE Messaging roles.

**Fix:** netSSL automatically strips pxGrid and IMS roles when using Let's Encrypt. For these roles, you need a certificate from a CA that issues dual-purpose certificates, or use ISE's internal CA.

### Let's Encrypt Apostrophe in Subject

**Issue:** ISE's API may reject certificate uploads containing apostrophes in the subject or issuer fields. Let's Encrypt certificates include `O=Let's Encrypt` which contains an apostrophe.

**Impact:** Trust certificate upload fails with "Security Check Failed" (HTTP 400).

**Workarounds:**

1. **Manually pre-import** the CA certificates (ISRG Root X1 and R12) via the ISE GUI — netSSL will skip the upload if they're already present
2. **Use ZeroSSL** as your SSL provider — ZeroSSL certificates don't contain apostrophes

### ISE WAF Security Check

**Error:** `Security Check Failed` (HTTP 400) on POST/PUT/DELETE requests.

**Cause:** ISE's web application firewall requires `Referer` and `Origin` headers on mutating API requests.

**Fix:** This is handled automatically by netSSL — `Referer: https://<hostname>/admin/` and `Origin: https://<hostname>` headers are included on all non-GET requests.

## Verification

### Test Certificate via CLI

```bash
# Admin portal (port 443)
openssl s_client -connect ise01.automate.builders:443 -servername ise01.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Guest portal (port 8443)
openssl s_client -connect guest1.automate.builders:8443 -servername guest1.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

### Check ISE Trust Store via API

```bash
curl -sk -u netSSL-API:password https://ise01.automate.builders/api/v1/certs/trusted-certificate | python3 -m json.tool
```

### Check ISE System Certificates via API

```bash
curl -sk -u netSSL-API:password https://ise01.automate.builders/api/v1/certs/system-certificate/ise01.automate.builders | python3 -m json.tool
```

## Portal Configuration (Guest/Sponsor — One-Time Setup)

After the first certificate import, update the ISE portal settings to use the new certificate:

1. Navigate to **Work Centers > Guest Access > Portals & Components > Guest Portals**
2. Select your Guest Portal
3. Under **Portal Settings**, update the **FQDN** to your portal URL (e.g., `guest1.automate.builders`)
4. Under **Portal Certificate**, select the imported certificate group tag (e.g., `My Default Portal Certificate Group`)
5. Click **Save**

For Sponsor Portal: same process under **Sponsor Portals** (default port 8445).

> **Note:** This manual step is only needed once. Subsequent renewals automatically replace the certificate bound to the same portal group tag.
