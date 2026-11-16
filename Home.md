# Omnix

A self-hosted workspace for mail, calendars, health, notes and projects, with daily weather, transport and headlines. Sign in through Pocket ID. Configure providers in **Settings → Integrations**.

> This guide includes the updates on [feat/live-sync-notifications](https://github.com/bizbazboz/Omnix/tree/feat/live-sync-notifications). Until that branch is merged and published, deploy its source build and matching companion build to use those features. Existing published images may not include them.

## Get started

1. [Install with Docker or CasaOS](Installation).
2. [Configure Pocket ID and your HTTPS tunnel origin](Pocket-ID).
3. [Connect mail](Mail-accounts), [calendars](Calendar) and [health](Health).
4. [Set up daily information](Daily) and [Govee lights](IoT).
5. [Pair the companion](Companion) and [enable Firebase notifications](Notifications-and-Firebase).
6. [Choose your homepage sections](Homepage).

## Tools

| Tool | What it does |
| --- | --- |
| [Homepage](Homepage) | Large clock, unread mail, steps, events and a daily briefing |
| [Mail](Mail-accounts) | Zoho or TLS IMAP/SMTP, aliases, folders, drafts and HTML messages |
| [Calendar](Calendar) | Aggregate private iCal subscriptions into agenda and calendar views |
| [Health](Health) | Activity, sleep, vitals, body, nutrition, workouts and browser-only walking routes |
| [Notes & Projects](Notes-and-Projects) | Nested pages, Markdown, linked content, issue boards and a completed issue archive |
| [Notebooks](Notebooks) | Highlighted code and in-browser Python/JavaScript execution |
| [Daily](Daily) | Weather, TfL line status and configurable news sources |
| [IoT](IoT) | Govee light controls and calendar-triggered actions |
| [Companion](Companion) | Full-screen Android WebView with QR pairing and system-browser OIDC |

## Administration

[Settings](Settings) · [Backups and upgrades](Operations) · [CI and releases](Development-and-CI) · [Troubleshooting](Troubleshooting)

The homepage is `/`. Product routes are `/email`, `/calendar`, `/health`, `/notes`, `/daily` and `/iot`. Configuration lives under `/settings`, which opens General. Application links do not use an `/app` prefix.

Provider secrets belong in browser setup and are encrypted in the database. Infrastructure secrets are generated into bind-mounted host folders; keep them out of Git and backups accessible only to operators.
