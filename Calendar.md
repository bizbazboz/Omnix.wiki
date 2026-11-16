Open **Settings → Integrations → iCal subscriptions**. Choose **Add calendar**, give it a name and paste
the private iCal subscription URL from your provider. You can add up to 30 feeds.
HTTPS links and `webcal://` links are supported; webcal is fetched over HTTPS.

Subscriptions are read-only. Create or change events with the original provider.
Feed URLs often contain access tokens, so Omnix encrypts them in the database and
does not return the full URL to the browser after saving it. Event caches are also
encrypted. Each user sees only their own subscriptions and events.

## Calendar, agenda and dashboard

Month view shows a Monday-first calendar with previous/next month and Today
controls. Select a day to see all its events, or select an event for its details.
Multi-day and all-day events appear on every applicable day. Month navigation
covers the previous and next eleven months within the subscription cache window.
Use the Month/Agenda view controls to switch views; the sidebar changes application pages. Calendar
pages scroll within the main workspace, including long agendas. The calendars
toggle hides or restores calendar visibility filters and remembers that layout choice.

The agenda combines all subscribed calendars. Use the checkboxes to hide feeds and
choose the next 7, 30 or 90 days. Times use your timezone and clock preferences;
all-day events retain their original calendar dates. Recurring events, exceptions,
moved occurrences and cancelled events are handled by the iCalendar parser.

Overview shows the next four events over seven days, including ongoing events.
Select Calendar from the sidebar's application list to open its navigation.
Manage calendars opens subscription setup in Settings → Integrations. **All applications** returns to the app list while keeping the current
page open. Mail folders and mailbox controls appear only inside Mail.

## Refresh and troubleshooting

The worker fetches new subscriptions immediately, then refreshes every 15 minutes.
The refresh button queues an update; manual refresh is limited to once a minute
per feed. Leave the worker and scheduler running. The feed shows its last successful
update or an error. Failed updates retain the last successful events, and a dashboard
notice identifies stale calendars. Remove and re-add a subscription in Settings → Integrations to replace its URL.

Only public HTTPS hosts on port 443 are fetched. Redirect destinations receive the
same checks; private, loopback and link-local addresses are blocked. URLs are resolved
and the connection is pinned to a validated address with TLS hostname verification.
Feeds are limited to 2 MiB. Parsing runs separately with CPU, memory and time limits;
the cache includes up to 5,000 occurrences per feed over the previous and next
370 days, where the subscription supplies those events. Oversized or invalid feeds show a refresh error instead
of replacing a valid cache.

If events do not appear, confirm the link is an iCalendar subscription rather than
a webpage or login link, and check that its token has not expired. Error messages
do not disclose the private URL. Removing a calendar removes its cached events;
it does not change the provider's calendar.
