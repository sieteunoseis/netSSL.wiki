# ISE Setup (Admin & Guest Portal)

This guide covers certificate management for Cisco Identity Services Engine (ISE), including both Admin and Guest/Sponsor Portal certificates.

## Overview

ISE connections support two certificate use cases:

| Subtype | Use Case | Portal Port |
|---------|----------|-------------|
| **Admin** | ISE administration interface | 443 |
| **Guest Portal** | Guest/Sponsor self-service portals | 8443 (guest) / 8445 (sponsor) |

The workflow:
1. CSR is generated (built-in wizard or ISE API)
2. Certificate is requested from Let's Encrypt via DNS challenge
3. CA certificates (intermediate + root) are imported to ISE trust store
4. Identity certificate is imported to ISE node(s)
5. Portal FQDN is updated in ISE admin (manual step for Guest Portal)

## Prerequisites

- Cisco ISE deployment with admin access
- ISE Open API enabled (Administration > System > Settings > API Service Settings)
- API admin account with appropriate permissions
- DNS A records pointing portal FQDNs to ISE node IPs
- DNS provider with API access (for automated DNS challenges)

## DNS Configuration

Create DNS A records pointing to your ISE node(s):

```
ise-admin.automate.builders    → 10.10.20.77    # Admin portal
guest1.automate.builders       → 10.10.20.77    # Guest portal (node 1)
guest2.automate.builders       → 10.10.20.78    # Guest portal (node 2)
sponsor.automate.builders      → 10.10.20.77    # Sponsor portal
```

> **Important:** Set proxy status to **DNS only** (gray cloud) in Cloudflare — do not proxy ISE traffic.

## Adding an ISE Connection

### Required Fields

| Field | Description | Example |
|-------|-------------|---------|
| **Name** | Friendly name | `ISE Guest Portal` |
| **Application Type** | Select `ise` | `ise` |
| **Application Subtype** | `admin` or `guest` | `guest` |
| **Portal URL** | Full ISE portal URL | `https://guest1.automate.builders:8443` |
| **ISE Nodes** | Comma-separated node IPs/FQDNs | `10.10.20.77, 10.10.20.78` |
| **Username** | ISE API admin username | `netSSL-API` |
| **Password** | ISE API admin password | `*****` |
| **SSL Provider** | Certificate authority | `letsencrypt` or `zerossl` |
| **DNS Provider** | DNS service for challenges | `cloudflare` |

### CSR Options

| Field | Description |
|-------|-------------|
| **ISE Certificate** | Paste a pre-generated CSR, or use the Generate CSR button |
| **ISE Private Key** | Paste the matching private key |

> **Tip:** Use the built-in **Generate CSR** button to create a CSR and private key directly in netSSL. This fills both fields automatically.

### ISE Certificate Import Config (Optional)

JSON configuration controlling which ISE services use the certificate:

```json
{
  "admin": false,
  "eap": false,
  "radius": false,
  "pxgrid": false,
  "ims": false,
  "portal": true,
  "portalGroupTag": "Default Portal Certificate Group"
}
```

## How Certificate Renewal Works

### Step 1: CSR

The system uses the CSR from the `ISE Certificate` field. This can be:
- Generated via the built-in CSR wizard
- Generated externally (OpenSSL, csrgenerator.com)

### Step 2: DNS Challenge

Same as VOS — creates `_acme-challenge.{domain}` TXT record, validates, then deletes.

### Step 3: Trust Store Import

CA certificates are imported to **all configured ISE nodes**:

```
POST /api/v1/certs/trusted-certificate/import
```

Both the intermediate certificate (R11/R12/R13) and root certificate (ISRG Root X1) are uploaded. The system continues even if some nodes fail — partial success is acceptable.

Results are logged per node:
- ✅ Node 10.10.20.77: CA certificates imported successfully
- ⚠️ Node 10.10.20.78: Already exists (skipped)
- ❌ Node 10.10.20.79: Connection timeout

### Step 4: Identity Certificate Import

The domain certificate + private key are imported to all ISE nodes:

```
POST /api/v1/certs/system-certificate/import
```

At least one node must succeed for the renewal to be marked successful.

### Step 5: Portal Configuration (Manual — Guest Portal Only)

After the first certificate import, update the ISE portal settings:

1. Navigate to **Work Centers** > **Guest Access** > **Portals & Components** > **Guest Portals**
2. Select your Guest Portal
3. Update **FQDN** from IP address to domain name (e.g., `guest1.automate.builders`)
4. Select the imported certificate under **Certificate Template**
5. Click **Save**

For Sponsor Portal: same process under **Sponsor Portals** (default port 8445).

> **Note:** This manual step is only needed once. Subsequent renewals automatically replace the certificate.

## Known Issues

### Let's Encrypt Apostrophe Bug

**Issue:** Cisco ISE's XML-based API rejects certificate uploads containing apostrophes in the subject or issuer fields. Let's Encrypt certificates include `O=Let's Encrypt` which contains an apostrophe.

**Impact:** Trust certificate upload fails with "Security Check Failed" (HTTP 400).

**Workarounds:**
1. **Use ZeroSSL** as your SSL provider instead of Let's Encrypt — ZeroSSL certificates don't contain apostrophes
2. **Manually upload** the trust certificates (ISRG Root X1 and R11/R12/R13) via ISE GUI, then let netSSL handle identity certificate import
3. **Check if trust certs are already installed** — if they're already in the ISE trust store from a previous manual upload, the identity cert import will succeed

**Reference:** [Cisco Community Discussion](https://community.cisco.com/t5/identity-services-engine-ise/ise-3-2-p7-fails-to-install-certificate-with-let-s-encrypt/m-p/5115129)

### Root Certificate Not in Chain

Let's Encrypt may only provide the intermediate certificate in the chain. netSSL automatically extracts and includes ISRG Root X1 when it's missing.

### Multi-Node Clusters

Certificate import is attempted on all nodes in the `ISE Nodes` list. If some nodes fail:
- The renewal is still marked successful if at least one node succeeds
- Failed nodes are logged with error details
- Retry by running renewal again

## Certificate Chain

### Production

```
guest1.automate.builders (Leaf)
└── R11/R12/R13 (Let's Encrypt Intermediate)
    └── ISRG Root X1 (Let's Encrypt Root)
```

### Trust Store Requirements

ISE requires **both** CA certificates in its trust store before accepting an identity certificate:

| Certificate | Subject | Required |
|-------------|---------|----------|
| Intermediate | `CN=R12, O=Let's Encrypt` | Yes |
| Root | `CN=ISRG Root X1, O=Internet Security Research Group` | Yes |

## Verification

### Test DNS Resolution

```bash
nslookup guest1.automate.builders
```

### Test Certificate

```bash
# Guest portal (port 8443)
openssl s_client -connect guest1.automate.builders:8443 -servername guest1.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Admin portal (port 443)
openssl s_client -connect ise-admin.automate.builders:443 -servername ise-admin.automate.builders 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

### Check Certificate Expiration

```bash
echo | openssl s_client -connect guest1.automate.builders:8443 2>/dev/null | openssl x509 -noout -dates
```

### Check ISE Trust Store via API

```bash
curl -sk -u admin:password https://ise-node:443/api/v1/certs/trusted-certificate | python3 -m json.tool
```

## ISE API Admin Account Setup

For netSSL to manage certificates, create a dedicated API admin account in ISE:

1. Navigate to **Administration** > **System** > **Admin Access** > **Administrators** > **Admin Users**
2. Click **Add** > **Create an Admin User**
3. Set username (e.g., `netSSL-API`) and password
4. Assign admin group: **Super Admin** (or a custom group with certificate management permissions)
5. Enable the ISE Open API: **Administration** > **System** > **Settings** > **API Service Settings** > Enable **API Service**
