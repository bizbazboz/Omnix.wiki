# Omnix

Omnix is a self-hosted workspace for mail, calendars, health and notes. Connect Zoho Mail
or a TLS IMAP/SMTP account, aggregate iCal subscriptions and explore Google Health
data. Sign in through Pocket ID and manage connections in Settings → Integrations.

## Start here

1. [Install Omnix](Installation)
2. [Connect Pocket ID](Pocket-ID)
3. [Connect mail accounts](Mail-accounts)
4. [Review settings and permissions](Settings)
5. [Subscribe to calendars](Calendar)
6. [Connect Google Health](Health)
7. [Use Notes & Projects](Notes-and-Projects)
8. [Run notebook code cells](Notebooks)

## Operate and maintain

- [Backups, upgrades and recovery](Operations)
- [Tests, CI and GHCR publishing](Development-and-CI)
- [Troubleshooting](Troubleshooting)

Infrastructure credentials and encryption keys are generated into persistent
host folders under `./data`. Application registration, credentials and preferences
belong in the app.

## Application routes

The homepage is `/`. Applications use `/email`, `/calendar`, `/health` and `/notes`; configuration lives under `/settings`. Settings opens General by default. Existing saved links redirect to these canonical routes.
