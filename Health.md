Open **Health** from the application list. Google Health API v4 remains available for Google Health/Fitbit/Pixel cloud data. Android Health Connect is a separate, read-only phone source; enabling it does not delete or replace your Google connection.

## Android Health Connect

Release status: this section describes [PR #65](https://github.com/bizbazboz/Omnix/pull/65), pending merge. Upgrade both server and companion after it is merged; older APKs cannot read Health Connect.

1. Install the updated companion on Android 9+ and pair with your HTTPS Omnix instance. Android 14+ includes Health Connect; Android 9–13 needs the Health Connect app installed and updated. The companion itself now requires Android 8+ because the stable Health Connect SDK requires API 26.
2. In the companion, open **Settings → Integrations → Health from your phone**.
3. Select steps, distance, exercise duration and/or sleep. Select **Connect this phone** and grant only the categories you want in Android's permission screen.
4. Select **Sync phone now**. Confirm the selected/granted categories and last-sync time, then open Health or the homepage steps component.

No Health cloud key, Firebase configuration, app `.env` or extra OAuth client is required for phone health. Uploads use the current signed-in session and are scoped to that account. Daily readings and change cursors are encrypted in the server database. Only one phone is active per account; connecting another retains existing saved history.

The first sync reads the latest 28 daily buckets. Later syncs check Health Connect changes and replace affected-window totals rather than adding them. Android's aggregation API handles duplicate activity/sleep sources using the phone's source-priority settings. Sync runs on foreground return and every five minutes while the app is open. No background-health permission or continuous background sync is requested. Offline failures keep saved server readings and retry on the next foreground/manual attempt.

Choose the preferred source for overlapping days. Values are never added across phone and Google. Phone readings can fill missing Google days. Daily buckets from different source timezones are kept on their original boundaries rather than converted or combined; Google history stays stored independently. Phone history can remain visible as stale data while sync is paused or permissions are revoked. **Forget phone data** removes only the synced phone history; manage Android permissions separately. Existing Google history is retained.

The initial phone integration exposes only the four selected read categories. Other Health views continue to use any available Google data. Apple Health and physical iOS health syncing are not included. Real-phone acceptance should include permitted versus denied categories, timezone changes, permission revocation, offline recovery and reconnecting a device.

The Health page contains readings and history. Connection credentials, category
permissions and disconnection are managed in **Settings → Integrations**, under **Google Health** or **Health from your phone**.
The homepage shows today's steps as a compact summary; hide or restore it with Customize. Detailed readings and trends live under Health. Missing readings remain a dash and stale readings are labelled.
The detailed chart supports 7/28 days, a numerical scale and keyboard-selectable days.

## Google setup

1. In Google Cloud, enable **Google Health API** for a project you control.
2. Create a **Web application** OAuth client. Register the callback URL shown under
   **Settings → Integrations → Google Health → Google app setup**, using your public HTTPS tunnel origin.
3. Configure the consent screen and add your Google account as a test user while
   the project is in testing. Add the scopes listed below to its allowed data access.
4. Save the client ID and secret in Omnix's Google app setup form as an administrator.
   They are encrypted in the database; no environment variables are required.
5. Open the Google Health mobile app and link its profile to your Google account.
6. In Settings → Integrations → Google Health, choose the categories to share, select **Connect Google Health**, and
   complete Google's consent screen.

Google documents the Cloud/test-user steps and access requirements in its
[setup guide](https://developers.google.com/health/setup). Restricted scopes can
require Google verification for wider use; personal/testing exceptions depend on
Google's current rules. Google testing-mode refresh tokens expire after seven days,
so a testing connection can require renewed consent.

The callback path is `/api/v1/health/google/callback`. The URL shown by Omnix uses
the existing saved public origin. Register that exact URL in Google Cloud.
Pocket ID continues to provide Omnix sign-in; Google consent connects health data.

## Read-only categories

| Category | Google scope suffix | Statistics |
| --- | --- | --- |
| Activity | `googlehealth.activity_and_fitness.readonly` | Steps, distance, total/active energy, zone minutes, floors, elevation, VO₂ max and workouts |
| Sleep | `googlehealth.sleep.readonly` | Sleep duration, sleep period, awake time and available deep/light/REM/restless stage summaries |
| Measurements | `googlehealth.health_metrics_and_measurements.readonly` | Resting/average/minimum/maximum heart rate, HRV, oxygen, breathing, night skin temperature, weight, body fat and glucose |
| Nutrition · optional | `googlehealth.nutrition.readonly` | Food energy, protein, carbohydrates, fat, fibre, sugar, sodium and logged water |

Each scope starts with `https://www.googleapis.com/auth/`. No Google write scope
is requested. Users can decline a category without blocking the others. Renew
consent in Settings → Integrations → Google Health to change the shared categories.

## Statistics and history

Health has seven views: **Overview**, **Activity**, **Sleep**, **Vitals**, **Body**,
**Nutrition** and **Workouts**. Use the Health sidebar or the page tabs to navigate.
The collector supports 36 daily metrics. Availability depends on the device, logs,
Google account and permissions; unrecorded values remain missing.

Sleep includes available stage-duration summaries, grouped by wake-up day and
including naps. Classic-only sessions may have total duration without deep/light/REM.
Workouts includes recorded sessions with active duration, distance, energy, average
heart rate and steps where supplied. Session notes and GPS data are not requested.

Nutrition is **off by default**. Add `googlehealth.nutrition.readonly` to the Google
Cloud consent configuration, then select Nutrition in Settings → Integrations →
Google Health and choose **Update permissions**. Existing connections keep working
without this permission. No new environment variables are needed.

Each metric page displays daily cards and interactive 7/28-day history. Expand **Daily readings** for the individual values. Select a metric,
then a day/bar or the previous/next day controls. Missing data appears as a dash;
a recorded zero remains zero. A category without permission says **Not shared**.
Failed refreshes retain saved points and mark them stale. Dates and units follow
the API's recorded civil days; distance is converted from millimetres to kilometres
and weight from grams to kilograms. Water is converted from millilitres to litres; sodium from grams to milligrams. Body composition and glucose rollups are daily averages. Sleep uses Google's asleep summary, not time
in bed. Active zone minutes are already earned/weighted values and are not doubled
again by Omnix. Device support and supplied records determine which cards have data.

The worker refreshes a 28-day cache every 30 minutes. Related metrics share bounded API reads within a sync, which has a 180-second request budget. Manual refresh is limited to
once a minute. A successful OAuth connection queues its first read immediately.
API pagination is bounded, and daily aggregations use at most fourteen days per
request. Provider errors never become fabricated readings.

## Privacy, storage and removal

Each user's connection and statistics are stored separately in encrypted database
columns. Administrators can configure the shared Google app registration but
cannot use these endpoints to view another user's readings. Secrets, health values
and provider error bodies are not included in operational job logs.

Disconnect deletes the local connection and cache and attempts to revoke the
Google token. If revocation cannot be confirmed, remove Omnix from the connected
apps in your Google Account. Original device readings remain in Google Health.
Late callbacks and in-flight syncs cannot restore disconnected data. Backups can
still contain encrypted historical data; apply your normal backup retention policy.

## Troubleshooting

- **Unconfigured:** an administrator must save the Google web client registration.
- **Client ID or secret rejected:** use the matching credentials from the same Google **Web application** OAuth client. Omnix trims accidental whitespace when saving pasted credentials. Save again and start a fresh connection.
- **Authorization code rejected:** return to Settings → Integrations → Google Health and start a new connection; callback codes expire and are single use. Reloading the callback cannot retry the exchange.
- **Offline access missing:** remove Omnix from your Google account connections, then connect again and approve access.
- **Redirect mismatch:** use the exact HTTPS callback shown in Omnix.
- **Google access denied:** check API enablement, test-user membership, allowed
  scopes and the Google Health profile link in the mobile app.
- **Not shared:** renew consent and enable that category if desired.
- **No reading:** check whether the device/app has synced that metric to Google.
- **Reconnect:** Google access expired or was revoked; consent must be renewed.

Production never includes sample patient readings. Tests and browser previews use
synthetic fixtures isolated from the deployed database.

## Walking routes

Open **Health → Walking**. Choose a start location using search and set a target distance or speed/time goal. The browser downloads OpenStreetMap pedestrian network data and computes loop candidates locally. It favours disjoint return paths and avoids repeated edges where the network permits. The map, route calculation and GPX export run in the browser; routes are not stored in the Omnix backend. Internet access is required for map/network data. Sparse networks can require retracing or produce no suitable loop. Inspect routes before following them; map access information can be incomplete.

Android Health Connect companion sync is a separate planned ticket (OMN-53); it has not replaced the Google integration in this version.
