Common issues and solutions for netSSL certificate management.

## Docker Permission Issues

### EACCES: Permission Denied on Accounts/DB/Logs

**Symptom:** `EACCES: permission denied, open '/app/backend/accounts/connection-3/prod/certificate.csr'`

**Cause:** The container runs as `appuser`. Host-mounted volumes must be writable by this user. This commonly happens after copying files from another machine via `scp`.

**Fix:**

```bash
# 1. Check the actual UID/GID (may vary between builds)
docker exec netssl-dashboard id appuser
# Example output: uid=102(appuser) gid=103(appgroup)

# 2. Fix ownership using the UID:GID from above
sudo chown -R 102:103 db/ accounts/ logs/
sudo chmod -R 755 db/ accounts/ logs/
```

> **Tip:** Always run `chown` after copying files into the mounted volumes. No container restart needed — the fix takes effect immediately. You can also verify permissions from the **Admin > Diagnostics** page.

## Certificate Issues

### Certificate Not Trusted by Browser

**Symptom:** Browser shows "Not Secure" or certificate warning after installation.

**Causes:**

1. **Using staging certificates** — Staging certs are not trusted by browsers
   - Check: Is `LETSENCRYPT_STAGING=true`?
   - Fix: Set `LETSENCRYPT_STAGING=false` and re-request the certificate
2. **Missing CA certificates** — Intermediate or root cert not installed
   - Fix (VOS): netSSL uploads CA certs automatically. Check renewal logs for trust store errors.
   - Fix (ISE): Use the **Check ISE Trust** button (Connection → Tools tab) to see exactly which intermediate/root certs are missing — the specific names rotate over time (see [[ISE Setup#Checking Trust Store Status]]).
   - Fix (General): Use `fullchain.pem` instead of `certificate.pem` in your web server config.

### Certificate Reuse — "No New Certificate Generated"

**Symptom:** Renewal completes quickly without requesting a new cert from Let's Encrypt.

**Explanation:** This is expected behavior. If an existing certificate has **30+ days** until expiration, netSSL reuses it instead of requesting a new one. The existing cert is re-deployed to the target system.

**Force new certificate:** Wait until the certificate has fewer than 30 days remaining, or manually delete the certificate files from `accounts/connection-{id}/[staging|prod]/`.

### Rate Limit Exceeded

**Symptom:** Let's Encrypt returns a rate limit error.

**Limits:**

| Limit                              | Amount | Period   |
| ---------------------------------- | ------ | -------- |
| Certificates per registered domain | 50     | Per week |
| Duplicate certificates             | 5      | Per week |
| Failed validations                 | 5      | Per hour |

**Fix:**

1. Wait for the rate limit window to pass
2. Use staging environment (`LETSENCRYPT_STAGING=true`) for testing
3. Check that DNS challenges are succeeding (failed challenges count against limits)

### Checking Your Current Usage

Let's Encrypt doesn't expose an API for checking remaining quota before you hit it — the only way to see actual issuance history is via public Certificate Transparency logs.

- **[crt.sh](https://crt.sh/?q=example.com)** — search issued certs for a domain. Filter by `entry_timestamp` to count certs issued in the last 7 days (duplicate-cert limit) or the registered domain in the last week (per-domain limit).
- **[letsdebug.net](https://letsdebug.net/)** — diagnoses common ACME failures (DNS, CAA records, rate limits) *before* you request a cert, so you can catch a problem without spending a rate-limit attempt on it.

Count certs issued for a domain (and subdomains) in the last 7 days via crt.sh's JSON API:

```bash
curl -s "https://crt.sh/?q=example.com&output=json" | python3 -c "
import json, sys
from datetime import datetime, timedelta
data = json.load(sys.stdin)
cutoff = datetime.utcnow() - timedelta(days=7)
recent = {r['serial_number'] for r in data
           if datetime.fromisoformat(r['entry_timestamp'].split('.')[0]) > cutoff}
print(f'{len(recent)} certs logged for example.com in the last 7 days')
"
```

> **Note:** crt.sh is a community-run service and occasionally returns `502` under load — retry rather than assuming your domain has a problem.

## DNS Issues

### DNS Challenge Fails — "Record Not Found"

**Causes:**

1. **Wrong API keys** — Verify credentials in API Settings
2. **Wrong Zone ID** — Ensure Zone ID matches the domain
3. **Insufficient permissions** — API user needs write access to DNS records
4. **Propagation delay** — TXT record hasn't propagated yet (usually 30-120 seconds)

**Debug:**

```bash
# Check if TXT record exists
dig TXT _acme-challenge.your-domain.example.com +short

# Or use nslookup
nslookup -type=TXT _acme-challenge.your-domain.example.com
```

### DNS Not Resolving — Host Not Found

**Causes:**

1. Missing A record for the hostname
2. DNS propagation hasn't completed (can take up to 48 hours for new records)
3. Cloudflare proxy enabled (should be DNS-only / gray cloud for UC services)

**Fix:**

```bash
# Verify DNS resolution
nslookup your-host.example.com

# Check with specific DNS server
nslookup your-host.example.com 8.8.8.8
```

## SSH Issues

### SSH Connection Failed

**Symptom:** "Permission denied" or timeout when connecting via SSH.

**Causes:**

1. **Wrong credentials** — Verify username/password
2. **SSH not enabled** on target system
3. **Firewall blocking** port 22
4. **Algorithm mismatch** — Older systems may not support modern algorithms

**Debug:**

```bash
# Test SSH connection manually
ssh -v username@hostname

# Check which auth methods are supported
ssh -o PreferredAuthentications=none username@hostname 2>&1
```

### ESXi SSH — "keyboard-interactive" Auth

ESXi uses `keyboard-interactive` authentication instead of standard `password` auth. netSSL handles this automatically, but if you have issues:

1. Ensure SSH is enabled on ESXi: Host > Actions > Services > Enable SSH
2. Verify the root password is correct
3. Check ESXi lockdown mode is not blocking SSH

### SFTP Upload Fails

**Symptom:** SSH connects but file upload fails.

**Causes:**

1. **Invalid remote path** — Directory doesn't exist on remote system
2. **Permission denied** — User doesn't have write access to the target directory
3. **Disk full** — No space on remote system

**Fix:** Verify the path exists and is writable:

```bash
ssh username@hostname "ls -la /path/to/directory/"
```

## VOS-Specific Issues

### CSR Generation Fails (HTTP 500)

**Cause:** Cached CSR on the VOS system.

**Fix:** netSSL auto-clears cached CSRs. If it persists, the VOS API may be temporarily unavailable — wait and retry.

### Certificate Upload Fails

**Cause:** CA certificates missing from VOS trust store.

**Fix:** Check renewal logs — CA certs should be uploaded automatically. If they fail, manually upload via VOS OS Administration > Security > Certificate Management.

### Tomcat Restart Timeout

**Cause:** Service restart taking longer than 5 minutes.

**Fix:** Restart manually:

```bash
ssh admin@cucm-host.example.com
admin: utils service restart Cisco Tomcat
```

### OS Admin Password Expired — API/SSH Auth Failures

**Symptom:** VOS API calls or SSH-triggered Tomcat restarts start failing with authentication errors for a connection that previously worked. `show account` at the CUCM CLI still lists the account, but login with the stored credentials fails.

**Cause:** CUCM enforces a password max-age policy on OS Administration/CLI accounts (`administrator`, `cert_administrator`, etc. — see `show account` output). Once the password hits its max age it expires, and API/SSH auth using that account's credentials fails until it's reset. netSSL surfaces this as a generic auth failure, not an expiry-specific error.

**Fix:**

1. SSH/console into the CUCM CLI as a privilege-4 account (e.g. `administrator`).
2. Reset the expired account's password:
   ```
   set password user <userid>
   ```
3. Update the new password in the netSSL connection's Username/Password fields.
4. Disable expiry for that account so it doesn't silently break again:
   ```
   set password expiry user maximum-age disable <userid>
   ```
   (Confirm exact syntax for your release with `help set password expiry user maximum-age` — this is documented in Cisco's CLI Reference Guide → Set Commands.)

> **Tip:** Whichever OS Admin account a VOS connection uses, disable password expiry for it up front (see [[VOS Setup#Prerequisites]]) — expired credentials break both cert operations and SSH restarts with no expiry-specific warning in the netSSL UI.

## ISE-Specific Issues

### "Security Check Failed" (HTTP 400)

**Cause:** ISE's Open API runs a WAF-style filter that flags the apostrophe in `O=Let's Encrypt` as a possible SQL-injection pattern and blocks the upload — not an XML parsing issue, a real ISE bug. This almost always fires on the CA-cert upload step, right before a `"Failed to verify certificate path"` (422) failure on the next step, since the chain never actually got uploaded.

**Workarounds:**

1. Run **Check ISE Trust** (Connection → Tools tab) to see exactly which cert is being rejected
2. Pre-import that CA cert via the ISE GUI (Administration > System > Certificates > Trusted Certificates > Import — the GUI doesn't hit the same WAF filter)
3. Use **ZeroSSL** instead of Let's Encrypt (no apostrophe in its `O=` field)

See [[ISE Setup#Known Issues]] for details.

### "Failed to Verify Certificate Path" (HTTP 422)

**Cause:** ISE can't build a trust chain — intermediate and/or root certificate missing from trust store. Often the downstream symptom of a "Security Check Failed" a few lines earlier in the renewal log (see above).

**Fix:**

1. Run **Check ISE Trust** (Connection → Tools tab) — it walks this connection's actual chain and tells you exactly which cert is missing, rather than guessing
2. Import the missing cert via Administration > System > Certificates > Trusted Certificates
3. Re-run renewal

### ISE API Returns 401

**Causes:**

1. **Wrong credentials** — Verify username/password for the API admin account
2. **API not enabled** — Enable ISE Open API in Administration > System > Settings > API Service Settings
3. **Password changed** — If you updated the password in ISE, update it in netSSL too
4. **Account locked** — Too many failed attempts may lock the account

### "Connection Refused" on Portal Port After Cert Install

**Symptom:** netSSL shows "Connection refused — the host is not accepting connections on this port" for an ISE connection after successfully installing a certificate.

**Cause:** The certificate was installed on ISE, but the portal hasn't been configured to use it yet. ISE doesn't automatically serve a portal on a new FQDN — you need to assign the certificate and FQDN to the portal in ISE admin.

**Fix:**

1. Wait for ISE to finish restarting (if admin role was included — takes 10-20 minutes)
2. In ISE admin, go to **Work Centers > Guest Access > Portals & Components**
3. Select the appropriate portal (Guest Portal, Sponsor Portal, etc.)
4. Under **Portal Settings**:
   - Set the **FQDN** to the portal URL (e.g., `sponsor.example.com`)
   - Set the **Portal Certificate Group Tag** to the per-connection tag netSSL generated (format: `netSSL <conn name> <portal labels>`, visible in the connection's Import Configuration JSON)
5. Click **Save**

**Monitored ports by purpose:**

| Purpose            | Default Port |
| ------------------ | ------------ |
| Admin              | 443          |
| Guest Portal       | 8443         |
| Sponsor Portal     | 8445         |
| EAP Authentication | 443          |

> **Note:** This is a one-time setup per portal. Subsequent certificate renewals automatically replace the cert bound to the same portal group tag — no ISE portal reconfiguration needed.

### Local CSR Import 409 — "duplicate public key" or "Friendly Name already exists"

**Symptom (renewal):** ISE rejects `POST /api/v1/certs/system-certificate/import` with HTTP 409.

**Causes + fixes:**

- **Duplicate public key** — same keypair reused on re-import. Handled automatically: netSSL regenerates the CSR + keypair from the stored subject on every renewal for local-mode connections. Nothing to do unless the rotation itself fails (check renewal log for "Regenerated local CSR + keypair").
- **Friendly Name already exists** — ISE enforces name uniqueness for imports. Handled automatically: a timestamp suffix (`YYYYMMDD-HHMMSS`) is appended to the import `name` field. Old certs stay on ISE for rollback; prune manually via System Certificates when comfortable.

### ISE `portalGroupTag` Rejected — "must match regex"

**Symptom:** `POST .../certs/certificate-signing-request` returns 400: `portalGroupTag, must match "^[a-zA-Z0-9 ._/-]*$"`.

**Cause:** ISE restricts the tag to alphanumerics, spaces, `.`, `_`, `/`, `-`. Anything else (`+`, `:`, etc.) rejected.

**Fix:** netSSL sanitizes automatically on new saves. If you're seeing this on an older connection, edit and re-save so the tag regenerates with the sanitizer.

### ISE Multi-Node — Partial Failure

**Symptom:** Certificate imported to some nodes but not all.

**Fix:** Re-run renewal — the system will retry all nodes. Already-installed certs on successful nodes will be skipped or updated.

## Catalyst Center Issues

### Authentication Fails (401)

**Cause:** Wrong credentials, locked account, or API access restricted.

**Fix:** Verify credentials:

```bash
curl -sk -X POST \
  -u admin:password \
  https://cc-host.example.com/dna/system/api/v1/auth/token
```

### Certificate Upload Fails

**Cause:** Task error after multipart upload.

**Debug:** Check renewal logs for the task failure reason. Common causes:

- Private key doesn't match the certificate
- Certificate format is invalid
- Certificate already exists with the same CN

**Fix:** Check the Catalyst Center GUI under **System** > **Settings** > **Certificates** for import status.

### Task Polling Timeout

**Cause:** Certificate import taking longer than 2 minutes.

**Fix:** Check CC System Health. The certificate may still be processing — verify in the CC GUI.

See [[Catalyst Center Setup]] for the full guide.

## General Debugging

### View Renewal Logs

1. **Dashboard:** Click "View Logs" on a connection card
2. **File:** Check `accounts/connection-{id}/renewal.log`
3. **Server console:** Watch real-time logs from the backend process

### Verify Certificate on Remote Host

```bash
# Check certificate details
openssl s_client -connect hostname:port -servername hostname 2>/dev/null | openssl x509 -noout -subject -issuer -dates

# Check expiration only
echo | openssl s_client -connect hostname:port 2>/dev/null | openssl x509 -noout -dates

# Full certificate chain
openssl s_client -connect hostname:port -servername hostname -showcerts 2>/dev/null
```

### Check Certificate Files on Disk

```bash
# View certificate subject and expiration
openssl x509 -in accounts/connection-1/prod/certificate.pem -noout -subject -issuer -dates

# Verify certificate matches private key
openssl x509 -noout -modulus -in certificate.pem | openssl md5
openssl rsa -noout -modulus -in private_key.pem | openssl md5
# (Both MD5 hashes should match)
```

### Staging vs Production

| Issue                   | Check                                                            |
| ----------------------- | ---------------------------------------------------------------- |
| Certs not trusted       | Is `LETSENCRYPT_STAGING=true`?                                   |
| Rate limits hit         | Switch to staging for testing                                    |
| Wrong intermediate cert | Staging uses "Fake LE Intermediate"; production's intermediate name rotates over time — check with **Check ISE Trust** (ISE) or `openssl x509 -noout -issuer` (others) rather than assuming a fixed name |

### Log Locations

| Log             | Location                               |
| --------------- | -------------------------------------- |
| Server console  | Backend stdout/stderr                  |
| Renewal history | `accounts/connection-{id}/renewal.log` |
| Dashboard logs  | Logs page (real-time WebSocket feed)   |
