`/settings` and `/app/settings` open General settings. The gear beside the user
profile in the sidebar opens Settings.

| Section | Available to | Purpose |
| --- | --- | --- |
| General | All users | Display name, device-default IANA timezone, clock format |
| General: workspace / mail access | Administrators | Workspace name and exact private mail host exceptions |
| Integrations | All users | Personal mail connections, iCal subscriptions and Google Health consent |
| Integrations: app registration | Administrators | Zoho and Google OAuth client credentials and secret rotation |
| Sessions | All users | View session count and sign out other sessions |
| Authentication | Administrators | Pocket ID registration and admission policy |
| Pipelines | Administrators | Sync scheduling, execution history and manual dispatch |
| System & storage | Administrators | Database, schema, queue and recent worker status |
| Administration | Administrators | Assign administrator roles to existing users |

Mail, Calendar and Health shortcuts open each integration section. Connect, renew
permissions or disconnect Google Health here; nutrition is optional and starts
unselected. Add, refresh or remove iCal subscriptions here. Product pages contain
readings, events and everyday controls rather than provider setup forms. See
[Calendar](Calendar) and [Health](Health) for the complete setup steps.

The overview shows the current time and date without a separate timezone label or
seconds counter. The timezone preference still controls the clock and calendar;
it defaults to the browser's IANA timezone.

Users join through Pocket ID. At least one administrator must remain. Sensitive
changes require an authenticated session, matching Origin and CSRF protection.

Application settings persist in the database. Sensitive settings and provider
credentials are encrypted using the infrastructure key in the host `data/app` directory.
The database connection and encryption key must exist before the application can
serve Settings, so they remain infrastructure configuration rather than editable
browser fields.
