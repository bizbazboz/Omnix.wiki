# Companion app

Production identity for main builds and on-device diagnostics were merged in [PR #61](https://github.com/bizbazboz/Omnix/pull/61). Existing preview APKs need to be replaced with a production APK to gain production link filters.

Download **omnix-android.apk** from [GitHub Releases](https://github.com/bizbazboz/Omnix/releases). Main builds publish prereleases using the production package and private signing certificate; `mobile-v*` tags publish versioned releases with that same identity. PR/feature builds are Actions artifacts named **Omnix Preview**, using the separate `.preview` package and no production website filters. An iOS simulator ZIP is for Simulator, not physical iPhone installation or iOS push.

If you previously installed a separate preview APK, install the production APK and pair again. Disable notifications in the preview or uninstall it to avoid duplicate alerts. Old debug-signed installations using the production package must be uninstalled before installing the privately signed release. Keep the protected production signing key unchanged for future in-place upgrades.

## GPX files and phone health

[PR #65](https://github.com/bizbazboz/Omnix/pull/65), pending merge, requires Android 8+ (API 26) and adds native GPX saving plus read-only Health Connect. Upgrade server and companion together after merge. See [Health](Health) for Android Health Connect setup; it requires Android 9+ and no extra cloud credentials.

**Health → Walking loops → Export GPX** opens Android's Save-as document picker. Choose Downloads or another provider, then Save. Cancelling leaves the route available to export again and does not report a successful save. No broad storage permission is requested. On iOS, the native share sheet offers Save to Files or a compatible route app. Browser exports remain ordinary downloads. Native GPX exports are limited to 2 MB; routes are not uploaded to the server by exporting.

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

Within the Android companion, **Settings → Companion app → Link handling on this device** shows the installed package, Android's verification state for each domain and whether link handling is enabled. Use **Refresh status** after changing Android settings. **Open app settings** opens the OS controls. Preview packages intentionally have no verified production domains; changing server fingerprints cannot add missing manifest filters to a preview APK.

Other self-hosted origins still support QR pairing. To automatically claim another domain, a maintainer must add that domain to the Android manifest configuration, rebuild the APK and serve matching association data there; downloading runtime Firebase settings cannot add manifest domains.


## News reader and browser Open app prompt

Release status: PR #65, pending merge and upgrade of both server and companion.

HTTPS headlines from News and the homepage open in an in-app reader with a Nothing-style back/close header, actual publisher domain. BBC News receives a `.app` suffix on the article path before any query string or fragment; other publishers and browser links are unchanged. Back follows article history or returns to Omnix; Close immediately restores the existing workspace. Failed pages offer Retry and Open in browser. Web browsers retain new-tab behavior. The reader has no Omnix bridge or authenticated headers and blocks workspace navigation and unsupported schemes. Publisher restrictions still apply.

Mobile browsers show an optional **Open app** prompt on HTTPS workspace pages. It preserves the current path, query and fragment, offers installation fallback and GitHub Releases download, and remembers dismissal for the browser session. Hidden on desktop and inside the companion. The production companion is targeted; preview APKs use a different scheme and package. Generic custom-scheme handoff supports custom instances, rejects API/OIDC callbacks and cannot silently switch an existing pairing. The receiving app must be paired to that instance or not yet paired.

Android controls verified-link resolution and whether a chooser appears; the prompt provides an explicit website action. Automatic verified association still requires the matching manifest host and website association data. Android API 36 emulator checks cover reader navigation, failed-URL retry, blocked links, absent reader bridge, retained sign-in and query/fragment handoff. Physical release-domain verification and iOS acceptance remain device checks.


Inside the companion, the Omnix notification bell/inbox is hidden. Live sync, Firebase registration and native push notifications remain active. Browser notification controls remain available. BBC app-mode links use the real path, for example `https://www.bbc.co.uk/news/videos/c8p3vw4q6nzzo.app?source=rss`, rather than adding `.app` after the query. This also applies to BBC links followed inside the rebuilt reader.
