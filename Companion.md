# Companion app

Download Android APKs from [GitHub Releases](https://github.com/bizbazboz/Omnix/releases). Main builds publish a separate preview app; `mobile-v*` tags produce privately signed production releases. PR/feature builds are Actions artifacts. An iOS simulator ZIP is for Simulator, not physical iPhone installation or iOS push.

## Pair and sign in

1. Deploy the updated server behind your existing HTTPS tunnel.
2. Open **Settings → Companion app** on the server.
3. In the app, scan its QR code or enter the HTTPS instance origin.
4. Complete Pocket ID sign-in in the system browser and approve **Connect this device**.
5. Select **Return to Omnix app**.

There are no six-digit codes or instance-confirmation popups. The connected workspace fills the WebView without a native URL/navigation toolbar. Android Back returns within the workspace. The QR includes an origin, not a credential. The approval is bound to the initiating app through a verifier and one-use grant. The existing server OIDC callback is reused; do not register the app scheme as a Pocket ID callback.

The same APK can pair with different installations and obtain Firebase public configuration from each server after authentication. No per-instance app `.env`, Firebase build secret or rebuilt APK is needed. See [Firebase notifications](Notifications-and-Firebase).

## Open production website links in Android

The **production** app claims HTTPS workspace links on `omnix.bizbazboz.uk`: the homepage, mail, calendar, health, notes, daily, IoT, settings and onboarding. Query strings and fragments are retained, including direct issue links. API/OIDC callback URLs are excluded so authentication remains in the browser. Preview builds do not claim production links.

The server publishes `/.well-known/assetlinks.json` without authentication or redirects. Its default SHA-256 certificate fingerprint matches the existing privately signed production APK. Administrators can update public signing fingerprints in **Settings → Companion app → Android App Links**, including overlapping certificates during signing-key rotation. These are public certificate hashes, never keystore passwords or private keys. Emptying the list removes the association after Android/cache refresh.

Deploy the updated server and install a matching production APK. Ensure the tunnel allows the public association file. Android performs domain verification; existing user defaults can override it. On a connected test device:

```sh
adb shell pm verify-app-links --re-verify com.bizbazboz.omnix
adb shell pm get-app-links com.bizbazboz.omnix
adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d 'https://omnix.bizbazboz.uk/notes'
```

Allow time for verification. Check Android **App info → Open by default** if links still open in the browser. Verified-link behavior requires a real installed APK and reachable website; protocol/unit tests alone do not prove device verification.

Other self-hosted origins still support QR pairing. To automatically claim another domain, a maintainer must add that domain to the Android manifest configuration, rebuild the APK and serve matching association data there; downloading runtime Firebase settings cannot add manifest domains.
