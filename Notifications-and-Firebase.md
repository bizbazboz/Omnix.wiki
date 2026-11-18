# Notifications and live sync

Omnix supports a private in-app notification inbox and Android companion push through **Firebase Cloud Messaging HTTP v1**. No Expo Push Service or Expo account is involved. Browser Web Push and physical iOS push are not supported by this setup.

## Firebase setup: server only

1. Create a Firebase project you control and enable its Firebase Cloud Messaging API (HTTP v1).
2. Register an Android app with package `com.bizbazboz.omnix`. Also register `com.bizbazboz.omnix.preview` if you use preview APKs.
3. Download the Android `google-services.json` public configuration. For both packages, upload both client files to the same server integration.
4. Create or select a service account with permission to send FCM messages (Firebase Cloud Messaging API Admin), and generate its JSON key.
5. Sign in to Omnix as an administrator. In **Settings → Integrations → Firebase**, upload the service-account JSON and public Android client configuration, then save.
6. Install the updated companion and pair with that instance. After sign-in, it downloads only the allowlisted public settings matching its own package and initializes Firebase at runtime.
7. In the companion's **Settings → Notifications**, enable notifications for this device and grant Android notification permission. Choose email/headline alerts and whether previews may appear on the lock screen.
8. Press **Send test**. Confirm delivery and tap it to verify the workspace opens. Then receive a real new email or headline and verify its direct link.

The private sending key stays encrypted in the server database. It is never downloaded by the app. Public client configuration is not a service-account credential. No app `.env`, bundled `google-services.json`, GitHub Firebase variable or per-install app rebuild is required. An existing pre-runtime-configuration companion needs one app update.

## Email rules and richer notifications

Release status: the rule editor is in [PR #65](https://github.com/bizbazboz/Omnix/pull/65), pending merge and server upgrade.

In **Settings → Notifications → Email rules**, add ordered rules for a mailbox, sender, domain and/or subject. The first matching rule chooses **Notify** or **Mute**. Fields in one rule are combined; empty fields match anything. A sender address is an exact, case-insensitive match. `@example.com` matches that exact sender domain, not its subdomains. Subject matching is a case-insensitive substring. Choose **Other emails → Mute** for an allowlist, or Notify for a blocklist. The master New email toggle still takes precedence.

Rules apply to new notification-inbox items and push delivery, including a fresh check before queued pushes send. Muting never prevents mailbox sync, deletes mail or marks it read. Already-created notification history is retained. Deleted/disconnected mailboxes must be replaced in rules before saving edits.

Full email detail is the default: sender, subject, mailbox, recipient and a short message preview. You can choose subject/mailbox or sender/subject/mailbox instead. **Show previews on the lock screen** remains off by default and must be enabled to show private details in push alerts. Without it, pushes use generic text. Message previews are shortened plain text; HTML scripts and styles are excluded. News alerts show the headline, a plain-text opening summary, publisher and additional headline count, with a direct link to the article. When a feed has no summary, the publisher remains visible. Test notifications describe the successful connection and open notification settings. Firebase setup remains unchanged.

## Behavior and privacy

Previews start disabled. Alerts and device registration belong to the authenticated account. Initial mail import does not flood the device with notifications. Taps open the corresponding workspace content in the existing full-screen WebView. Notification delivery is queued per device, retries temporary failures, and retires invalid FCM registrations. The server retains notification history for 30 days.

The app restores cached public Firebase options before native startup to support background delivery. Switching Firebase projects replaces the old token/configuration. Switching accounts, signing out or disabling push retires the old device registration; reconnect if the instance's Firebase project changes.

## Live sync and timing

An account-scoped event stream invalidates visible data after committed changes. Redis distributes events across workers, and polling remains a fallback if streaming is unavailable. This makes committed changes appear promptly; it does not make external providers instantaneous.

Mail polls every 15 seconds by default; administrators can adjust it in Pipelines. The worker's dispatch loop also adds a small delay. An optional signed Zoho webhook can trigger earlier fetching. Calendar and news refresh periodically (around one minute); Health Connect checks for changes on foreground return and every five minutes while the companion is open. Keep provider/device sync and network latency in mind.

## If a test does not arrive

Check Android permission and battery restrictions, the matching package in the uploaded client file, FCM API access, service-account project alignment, the server queue and device delivery status. Re-enable this device after correcting configuration. Use **Send test** before troubleshooting real provider arrival. Force-stopped apps and OS restrictions can delay or prevent background delivery. A queued test is not proof of receipt on the device.
