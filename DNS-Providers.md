# DNS Providers

netSSL uses DNS-01 challenges to validate domain ownership with Let's Encrypt and ZeroSSL. This requires API access to your DNS provider to automatically create and delete TXT records.

## Supported Providers

| Provider | Status | Required API Keys |
|----------|--------|------------------|
| **Cloudflare** | Fully implemented | `CF_KEY`, `CF_ZONE` |
| **AWS Route53** | Fully implemented | `AWS_ACCESS_KEY`, `AWS_SECRET_KEY`, `AWS_ZONE_ID` |
| **DigitalOcean** | Fully implemented | `DO_KEY` |
| **Azure DNS** | Skeleton | `AZURE_SUBSCRIPTION_ID`, `AZURE_RESOURCE_GROUP`, `AZURE_ZONE_NAME` |
| **Google Cloud DNS** | Skeleton | `GOOGLE_PROJECT_ID`, `GOOGLE_ZONE_NAME` |
| **Custom (Manual)** | Fully implemented | None |

## How DNS Challenges Work

1. netSSL requests a certificate from Let's Encrypt
2. Let's Encrypt provides a validation token
3. netSSL creates a DNS TXT record: `_acme-challenge.your-domain.example.com` with the token value
4. Let's Encrypt queries DNS to verify the record exists
5. Once validated, the certificate is issued
6. netSSL deletes the TXT record

This entire process is automated when using an API-based DNS provider.

## Cloudflare

### Getting Your API Key

1. Log into [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Click your profile icon (top right) > **My Profile**
3. Go to **API Tokens** tab
4. Under **Global API Key**, click **View**
5. Copy the API key

### Getting Your Zone ID

1. In Cloudflare Dashboard, select your domain
2. Scroll down on the **Overview** page
3. Find **Zone ID** in the right sidebar under **API**
4. Copy the Zone ID

### Configuration

| Setting | Value |
|---------|-------|
| `CF_KEY` | Your Global API Key |
| `CF_ZONE` | Your Zone ID |

Enter these in the netSSL **API Settings** page.

### Cloudflare-Specific Notes

- Ensure DNS records are set to **DNS only** (gray cloud) — do not proxy traffic through Cloudflare for services like CUCM, ISE, or ESXi
- Cloudflare has additional methods for TXT record cleanup and verification
- TXT records are automatically cleaned up after validation

## AWS Route53

### Getting Your Credentials

1. Log into [AWS Console](https://console.aws.amazon.com)
2. Go to **IAM** > **Users** > Create or select a user
3. Create an access key under **Security credentials**
4. Note the **Access Key ID** and **Secret Access Key**

### Getting Your Hosted Zone ID

1. Go to **Route 53** > **Hosted zones**
2. Select your domain
3. Copy the **Hosted zone ID** from the details panel

### Required IAM Permissions

The IAM user needs these permissions:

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

### Configuration

| Setting | Value |
|---------|-------|
| `AWS_ACCESS_KEY` | Your IAM Access Key ID |
| `AWS_SECRET_KEY` | Your IAM Secret Access Key |
| `AWS_ZONE_ID` | Your Route53 Hosted Zone ID |

## DigitalOcean

### Getting Your API Token

1. Log into [DigitalOcean Control Panel](https://cloud.digitalocean.com)
2. Go to **API** > **Tokens/Keys**
3. Click **Generate New Token**
4. Give it a name and select **Write** scope
5. Copy the token

### Configuration

| Setting | Value |
|---------|-------|
| `DO_KEY` | Your DigitalOcean API Token |

## Custom (Manual DNS)

For DNS providers without API support, use the **Custom** provider. This requires manual intervention:

1. When you request a certificate, netSSL displays the TXT record name and value
2. You manually create the TXT record in your DNS provider's dashboard
3. Click "Verify" in netSSL to proceed
4. After validation, manually delete the TXT record

> **Important:** Custom DNS does **not** support auto-renewal. You must manually handle DNS challenges each time.

## Configuring API Keys

1. Open netSSL dashboard
2. Click the **gear icon** (API Settings) in the sidebar
3. Select your DNS provider from the dropdown
4. Enter the required API keys
5. Click **Save**

API keys are stored encrypted in the SQLite database.

## Choosing a DNS Provider

| Consideration | Recommendation |
|---------------|---------------|
| Most popular, easiest setup | **Cloudflare** (free tier available) |
| Already using AWS | **Route53** |
| Already using DigitalOcean | **DigitalOcean** |
| No API access to DNS | **Custom** (manual, no auto-renewal) |

## Troubleshooting

### DNS Propagation Delays

After creating a TXT record, it may take 30-120 seconds to propagate. netSSL uses [MXToolbox](https://mxtoolbox.com) to verify propagation before submitting the challenge.

### "DNS record not found" Error

- Verify your API keys are correct
- Check that the Zone ID matches the domain you're requesting a certificate for
- Ensure your DNS provider API user has write permissions

### Rate Limits

Let's Encrypt has a limit of **5 failed validations per hour per domain**. If DNS challenges are failing repeatedly, wait an hour before retrying. Use staging environment for testing.
