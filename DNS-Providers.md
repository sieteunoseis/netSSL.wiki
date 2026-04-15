netSSL uses DNS-01 challenges to validate domain ownership. This requires API access to your DNS provider to automatically create and delete TXT records.

## Supported Providers

| Provider             | Status      | Required Keys                                                      |
| -------------------- | ----------- | ------------------------------------------------------------------ |
| **Cloudflare**       | Implemented | `CF_KEY`, `CF_ZONE`, `CF_ZONE_MAP` (auto-managed)                  |
| **AWS Route53**      | Implemented | `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_ZONE_ID`                  |
| **DigitalOcean**     | Implemented | `DO_KEY`                                                           |
| **Azure DNS**        | Skeleton    | `AZURE_SUBSCRIPTION_ID`, `AZURE_RESOURCE_GROUP`, `AZURE_ZONE_NAME` |
| **Google Cloud DNS** | Skeleton    | `GOOGLE_PROJECT_ID`, `GOOGLE_ZONE_NAME`                            |
| **Custom (Manual)**  | Implemented | None (no auto-renewal)                                             |

## How DNS Challenges Work

1. netSSL requests a cert from Let's Encrypt
2. LE returns a validation token
3. netSSL creates TXT record `_acme-challenge.<domain>` with the token
4. LE verifies the record
5. Cert is issued, TXT record deleted

All automated with API-based providers.

## Cloudflare

### API Key

Cloudflare Dashboard → profile icon → **My Profile** → **API Tokens** → view **Global API Key** (or create a scoped API Token with Zone:Read + DNS:Edit).

### Multi-Zone Setup (Recommended)

netSSL fetches your zones from the Cloudflare API and lets you pick which ones to manage. One `CF_KEY` covers all selected zones; `CF_ZONE` becomes a comma-separated list and netSSL auto-routes each FQDN to the correct zone via longest-suffix match.

1. API Keys & Settings → **Cloudflare** tab
2. Paste `CF_KEY` → **Save**
3. Click **Refresh Zones** (under the CF_ZONE label)
4. Checkbox list of all zones your key can read → tick the zones netSSL should manage
5. **Save Selection** — persists `CF_ZONE` (zone IDs) and `CF_ZONE_MAP` (zone name ↔ id cache)

Click **Refresh Zones** again any time you add/remove a zone in Cloudflare. netSSL does not poll; it only fetches when you click.

### Notes

- Set DNS records to **DNS only** (gray cloud) — do not proxy UC traffic (CUCM/ISE/ESXi)
- Single-zone tokens work the same way; the picker just shows one zone
- TXT records cleaned up automatically after validation

## AWS Route53

### Credentials

AWS Console → **IAM** → Users → create/select user → Security credentials → create access key.

### IAM Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets",
        "route53:GetChange",
        "route53:ListResourceRecordSets"
      ],
      "Resource": "arn:aws:route53:::hostedzone/YOUR_ZONE_ID"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ListHostedZones",
      "Resource": "*"
    }
  ]
}
```

### Hosted Zone ID

Route 53 → Hosted zones → select domain → copy **Hosted zone ID**.

| Setting          | Value                 |
| ---------------- | --------------------- |
| `AWS_ACCESS_KEY` | IAM Access Key ID     |
| `AWS_SECRET_KEY` | IAM Secret Access Key |
| `AWS_ZONE_ID`    | Hosted Zone ID        |

## DigitalOcean

API token: DigitalOcean Control Panel → **API** → **Tokens/Keys** → Generate New Token → **Write** scope.

| Setting  | Value                  |
| -------- | ---------------------- |
| `DO_KEY` | DigitalOcean API Token |

## Custom (Manual)

For providers without API support:

1. Start cert request → netSSL displays TXT record name + value
2. You manually create the record in your DNS provider
3. Click Verify in netSSL to proceed
4. After validation, manually delete the record

**No auto-renewal** with custom DNS.

## Configuring API Keys

Dashboard → gear icon (API Keys & Settings) → select provider tab → enter keys → Save. Stored in SQLite.

## Troubleshooting

| Issue                  | Check                                                                  |
| ---------------------- | ---------------------------------------------------------------------- |
| "DNS record not found" | API keys correct, zone ID matches the domain, user has write perms     |
| Propagation delay      | Normal 30–120s; netSSL polls via MXToolbox before submitting challenge |
| Repeated failures      | LE limits 5 failed validations/hour/domain — use staging for testing   |

## Choosing a Provider

| Consideration                     | Recommendation                   |
| --------------------------------- | -------------------------------- |
| Easiest setup, multi-zone support | Cloudflare (free tier)           |
| Already on AWS                    | Route53                          |
| Already on DigitalOcean           | DigitalOcean                     |
| No API available                  | Custom (manual, no auto-renewal) |
