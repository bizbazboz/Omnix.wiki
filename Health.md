Open **Health** from the application list. Android Health Connect is the only live health integration. Google Health cloud support has been removed in [PR #65](https://github.com/bizbazboz/Omnix/pull/65), pending merge and upgrade.

## Android Health Connect

Release status: this section describes [PR #65](https://github.com/bizbazboz/Omnix/pull/65), pending merge. Upgrade both server and companion after it is merged; older APKs cannot read Health Connect.

1. Install the updated companion on Android 9+ and pair with your HTTPS Omnix instance. Android 14+ includes Health Connect; Android 9–13 needs the Health Connect app installed and updated. The companion itself now requires Android 8+ because the stable Health Connect SDK requires API 26.
2. In the companion, open **Settings → Integrations → Health from your phone**.
3. Select steps, distance, exercise duration and/or sleep. Select **Connect this phone** and grant only the categories you want in Android's permission screen.
4. Select **Sync phone now**. Confirm the selected/granted categories and last-sync time, then open Health or the homepage steps component.

No Health cloud key, Firebase configuration, app `.env` or extra OAuth client is required for phone health. Uploads use the current signed-in session and are scoped to that account. Daily readings and change cursors are encrypted in the server database. Only one phone is active per account; connecting another retains existing saved history.

The first sync reads the latest 28 daily buckets. Later syncs check Health Connect changes and replace affected-window totals rather than adding them. Android's aggregation API handles duplicate activity/sleep sources using the phone's source-priority settings. Sync runs on foreground return and every five minutes while the app is open. No background-health permission or continuous background sync is requested. Offline failures keep saved server readings and retry on the next foreground/manual attempt.

Phone readings replace overlapping archived days without adding totals. Different source timezones retain their original day boundaries. **Pause phone sync** keeps cached phone readings, marked stale. Revoking Android permissions stops future reads of those categories. **Forget phone data** removes only phone history; archived readings remain. Manage Android permissions separately.

## Existing Google Health installations

Back up the database and encryption key before upgrading. The automatic schema migration encrypts previously saved statistics into account-private, read-only history, deletes stored Google Health OAuth tokens and client registration, and removes the obsolete connection table. OAuth routes, setup controls and cloud sync jobs are removed. No Google Health API setup is needed or supported. This credential deletion cannot be reversed by downgrading; restoring a backup restores the old version and its credentials.

This does not delete original data from Google. You can also revoke Omnix's previous grant in your Google account's connected-app settings. Firebase notifications remain separate and continue to work.

Saved measurements can still be viewed under Health. New data is limited to the four selected Health Connect categories: steps, distance, exercise duration and sleep. Other categories show archived readings where available. Apple Health is not supported.

## Reading your data

The homepage shows today's steps; hide or restore the component with Customize. Detailed readings, 7/28-day charts and keyboard-selectable history live under Health. Missing values stay as dashes. Archived and paused readings are labelled stale. All configuration is in **Settings → Integrations → Health from your phone**.

Sync runs while the companion is open. If readings are missing, check the categories granted in Android, the selected categories in Omnix, the active paired phone and the last-sync time. Use **Sync phone now** after correcting permissions or reconnecting. Physical-phone/OEM acceptance, Android 9–13 consent, offline recovery and timezone changes should be checked with your device.
