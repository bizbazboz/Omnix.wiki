Open **Health** from the application list. Android Health Connect is the only live health integration. Google Health cloud support has been removed in [PR #65](https://github.com/bizbazboz/Omnix/pull/65), merged; upgrade the server to retire the old integration.

## Android Health Connect

Expanded Samsung-compatible readings are in [PR #66](https://github.com/bizbazboz/Omnix/pull/66), pending merge. Upgrade both server and companion after it is merged.

Upgrade both server and companion to use the expanded Samsung-compatible readings. Older APKs retain their original categories and cannot request the new ones.

1. Install the updated companion on Android 9+ and pair with your HTTPS Omnix instance. Android 14+ includes Health Connect; Android 9–13 needs the Health Connect app installed and updated. The companion itself now requires Android 8+ because the stable Health Connect SDK requires API 26.
2. In the companion, open **Settings → Integrations → Health from your phone**.
3. Select the main readings: steps, kilometres, weight, calories and workout time. Optional sleep, heart, body and nutrient values are under Additional readings. Select **Connect this phone** and grant only the categories you want in Android's permission screen.
4. Select **Sync phone now**. Confirm the selected/granted categories and last-sync time, then open Health or the homepage steps component.

No Health cloud key, Firebase configuration, app `.env` or extra OAuth client is required for phone health. Uploads use the current signed-in session and are scoped to that account. Daily readings and change cursors are encrypted in the server database. Only one phone is active per account; connecting another retains existing saved history.

The first sync reads the latest 28 daily buckets. Later syncs check Health Connect changes and replace affected-window totals rather than adding them. Android's aggregation API handles duplicate activity/sleep sources using the phone's source-priority settings. Sync runs on foreground return and every five minutes while the app is open. No background-health permission or continuous background sync is requested. Offline failures keep saved server readings and retry on the next foreground/manual attempt.

Phone readings replace overlapping archived days without adding totals. Different source timezones retain their original day boundaries. **Pause phone sync** keeps cached phone readings, marked stale. Revoking Android permissions stops future reads of those categories. **Forget phone data** removes only phone history; archived readings remain. Manage Android permissions separately.

## Existing Google Health installations

Back up the database and encryption key before upgrading. The automatic schema migration encrypts previously saved statistics into account-private, read-only history, deletes stored Google Health OAuth tokens and client registration, and removes the obsolete connection table. OAuth routes, setup controls and cloud sync jobs are removed. No Google Health API setup is needed or supported. This credential deletion cannot be reversed by downgrading; restoring a backup restores the old version and its credentials.

This does not delete original data from Google. You can also revoke Omnix's previous grant in your Google account's connected-app settings. Firebase notifications remain separate and continue to work.

Saved measurements can still be viewed under Health. The expanded integration supports 25 numeric readings from Health Connect; see the categories below. Detailed views appear only when saved readings are available. Apple Health is not supported.

## Reading your data

The Health overview shows steps, kilometres, latest recorded weight, calories burned and workout hours this week. Weeks run Monday–Sunday in the phone timezone. Charts show daily values. The homepage shows today's steps; hide or restore the component with Customize. Detailed readings, 7/28-day charts and keyboard-selectable history live under Health. Missing values stay as dashes. Archived and paused readings are labelled stale. All configuration is in **Settings → Integrations → Health from your phone**.

Sync runs while the companion is open. If readings are missing, check the categories granted in Android, the selected categories in Omnix, the active paired phone and the last-sync time. Use **Sync phone now** after correcting permissions or reconnecting. Physical-phone/OEM acceptance, Android 9–13 consent, offline recovery and timezone changes should be checked with your device.


## Samsung Health and available readings

The expanded integration includes steps, distance, total/active calories, exercise duration, sleep, weight, average heart rate, oxygen, systolic/diastolic pressure, glucose, body fat, basal metabolic rate, height, VO₂ max, average exercise power/speed, food energy, protein, carbohydrate, fat, fibre, sugar and sodium. Only selected and granted values are read and uploaded. Android grants related values such as nutrients by category; Omnix still uploads only the selected values.

Instant body/vital measurements use the latest reading in each phone-local day. Heart rate, power and speed use daily averages; energy and nutrients use daily totals. Exercise minutes are converted to hours once. Missing data remains a dash, and last-known weight shows its recorded date. Totals from overlapping sources are not added together. Revoked categories retain their saved history, marked stale. Permission changes reset the change cursor.

In Samsung Health, enable **Settings → Health Connect**, allow the desired categories and sync the watch with the phone. Samsung may share exercise distance and calories rather than its full daily activity-tracker totals. Availability depends on Samsung Health version and what it exports; see [Samsung's data mapping](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect). No Samsung cloud key is required. After updating the companion, select newly available categories and choose **Update phone access** to grant them.
