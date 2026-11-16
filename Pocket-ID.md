Omnix uses an existing Pocket ID instance. It does not deploy a second identity
provider or create local password accounts.

## Register the first administrator

1. Open Omnix through its public HTTPS tunnel URL. A fresh installation opens setup.
2. Create a confidential OIDC client in Pocket ID. Restrict assigned users/groups.
3. Copy the callback shown by Omnix into Pocket ID. For example:

   ```text
   https://mail.example.com/api/v1/auth/callback
   ```

4. Retrieve the pairing code from the Docker host:

   ```sh
   docker compose exec api python -m app.operator setup-token
   ```

5. Enter the code, Pocket ID HTTPS issuer URL, client ID and secret in the wizard.
6. Choose admission for assigned client users or explicit subject identifiers.
7. Test discovery, then save and sign in through Pocket ID in the same browser.

Discovery testing verifies provider metadata and connectivity. Client credentials
and passkey authentication are verified during sign-in. The pairing cookie binds
the administrator claim to the browser that entered the operator code. An unrelated
browser cannot claim admin by simply signing in first. Setup locks after success.

Treat the pairing code like a password. Do not put it in an issue, screenshot or log.

## Change registration

An administrator can edit Settings → Authentication. Stored secrets are masked and
not returned by the API. Blank secret input retains the previous secret only when
the issuer and client ID are unchanged. Saving registration invalidates pending
sign-in transactions; existing sessions can be managed through Settings → Sessions.

PKCE, one-use state, nonce, signature, issuer, audience and expiry checks are enforced.
Identities use issuer plus subject, not an email address as an authentication key.

## Change the public hostname

Update the allowed callback in Pocket ID, then run the trusted host command:

```sh
docker compose exec api python -m app.operator set-origin https://mail.example.com
```

Also update the Zoho and Google Health callback registrations if those integrations
are configured. Copy their new callback URLs from Settings → Integrations.

Open the new hostname afterward. The command updates encrypted database settings
and invalidates pending sign-in flows. It does not change provider credentials or
mail data. Forwarded Host headers do not overwrite the stored origin.

Secure session cookies require the public HTTPS tunnel. Loopback HTTP is permitted
for local inspection; it is not a substitute for public HTTPS configuration.

[Official Pocket ID client guide](https://pocket-id.org/docs/setup/connect-an-app)

## HTTPS tunnel and session troubleshooting (OMN-8)

Configure the saved public origin as the **external HTTPS URL**, even when the tunnel forwards internally to plain HTTP. Open that public URL for setup and login. Register exactly `https://YOUR-HOST/api/v1/auth/callback` in Pocket ID and use the matching issuer/client. HTTP localhost sign-in cannot store the production Secure cookie correctly; forcing the browser onto the saved HTTPS origin fixes that deployment mismatch without weakening cookie or CSRF protections. Omnix does not need a local reverse proxy or TLS container when your tunnel already provides HTTPS.

For hostname changes use the operator `set-origin` procedure above, update provider callback registrations and sign in again. Do not trust arbitrary forwarded headers. If per-client rate limiting sits behind a tunnel, set `TRUSTED_PROXY_CIDRS` only to the actual tunnel peer ranges and use the supported canonical client-IP header; do not trust the entire internet or an arbitrary X-Forwarded-For chain.

Sessions have a seven-day sliding inactivity limit and a fixed 30-day maximum sign-in lifetime, rather than expiring every 30 minutes. Sessions may end earlier after revocation, admission-policy changes, sign-out or Redis state loss. Companion sign-in uses the same client and server callback through the system browser; API tokens cannot approve a device. See [Companion](Companion).
