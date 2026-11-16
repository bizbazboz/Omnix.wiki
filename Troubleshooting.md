## Setup or sign-in

- Open the public HTTPS tunnel URL before registration. The displayed callback must
  exactly match the provider's registration, including scheme, hostname and path.
- Check the provider's issuer URL, certificate and container network access if
  discovery fails. Discovery alone does not verify client credentials.
- If setup is locked, sign in as an administrator. The setup-token command is
  intentionally unavailable once an administrator exists.
- After moving hostnames, follow the operator steps in [Pocket ID](Pocket-ID).
- Secure cookies and matching-Origin checks are required. Do not work around them
  by weakening cookie, TLS, certificate or CSRF settings.

## Mail connections

- Choose the Zoho data center containing the account and allow that region in the
  client. Approve offline access so refresh tokens can be issued.
- For a revoked/expired grant, reconnect from Settings → Integrations. Test region
  checks reachability, not the complete OAuth lifecycle.
- Use an app password where the IMAP/SMTP provider requires one. Check TLS ports,
  server certificates and SMTP sender/username agreement.
- A private mail host requires an explicit administrator exception. Do not allow
  arbitrary private network targets merely to hide a configuration error.

## Mail or workers appear stale

Check `docker compose ps`, then inspect bounded API/worker/scheduler logs. Confirm
PostgreSQL and Redis are healthy. Settings → Pipelines shows dispatch history and
allows safe manual runs. Automatic sync can be disabled independently of outbox
processing. Automatic mail sync indexes the latest 200 messages per provider
folder. Use **Load older** from the last indexed page to queue more history.

For uncertain sends, inspect the provider Sent folder before retrying. Do not
interpret provider acceptance as proof of recipient delivery.

## Calendar

Add and remove subscriptions in Settings → Integrations → iCal subscriptions.
Refresh is available there and in the calendar visibility panel. Check that the
private link supplies iCalendar data and has not expired. Private-network hosts,
unsupported ports and oversized feeds are rejected. Failed refreshes retain the
last successful event cache; see [Calendar](Calendar).

## Google Health

Configure the web OAuth client, callback and permissions in Settings → Integrations
→ Google Health. Match the callback exactly and use credentials from the same
Google Cloud client. Pasted whitespace is trimmed when saving. Start a fresh
connection after correcting credentials; callback codes expire and are single-use.

Nutrition needs its separate read-only scope enabled in Google Cloud and explicit
consent in Omnix. **Not shared**, **No reading** and **Saved · stale** have different
meanings: missing permissions, absent device/log data and an unsuccessful refresh.
The worker refreshes the 28-day cache every 30 minutes. Manual refresh is limited
to once a minute. Check the mobile app/device sync if readings remain empty.
See [Health](Health) for scopes, seven views and setup troubleshooting.

## Publishing or package pulls

A GHCR image appears only after the main/tag verification and publishing workflow
succeeds. Check Actions for the failing job and use its logs/security artifact.
For private packages, sign Docker into GHCR using an account allowed to read the
package. Never paste credentials into an issue or wiki page.

## Reporting a bug

Include the relevant version/commit, failing step and a redacted error. Exclude
pairing codes, OAuth secrets/tokens, cookies, backups, email bodies and private
account information. Use sample addresses such as `person@example.invalid`.

## Notifications or companion links

Use [Firebase setup and Send test](Notifications-and-Firebase) to separate device delivery problems from provider sync. Confirm the uploaded Android configuration matches the installed package and sending project. A successful queue response does not prove device receipt.

For verified website links, check `/.well-known/assetlinks.json`, the production package/signing certificate and Android Open by default settings. Preview APKs intentionally do not claim the production website. See [Companion](Companion) for device verification commands.

## Missing completed issues

Done issues move automatically into the project's **Archive**. Their comments and direct links remain. Open one and change its status to bring it back. API consumers must opt into history with `include_archived=true`. This differs from deleting an issue, which is permanent.
