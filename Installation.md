## Requirements

- Docker Engine and Docker Compose v2 on an amd64 or arm64 host.
- An existing Pocket ID instance reachable through HTTPS.
- An HTTPS tunnel that can reach Omnix's HTTP listener.

No reverse proxy or TLS container is bundled. No environment file is required.

## Start from source

```sh
git clone https://github.com/bizbazboz/Omnix.git
cd Omnix
docker compose up -d --build --wait
```

The single `compose.yml` starts PostgreSQL, Redis, the API/frontend, a worker and a
scheduler. Init creates infrastructure secrets once; migrations run before the API.
Only HTTP is published, at `127.0.0.1:8080` by default. PostgreSQL and Redis are on
an internal network. State is kept in host folders using bind mounts; no named Docker volumes are used.

Point the existing tunnel at `http://127.0.0.1:8080` if it runs on this host.
If it runs on another host or Docker network, choose a bind address reachable by
that tunnel and restrict access at the host firewall. A loopback listener is not
reachable from an unrelated container's loopback address.

## Optional infrastructure overrides

| Variable | Default | Purpose |
| --- | --- | --- |
| `HTTP_PORT` | `8080` | Host HTTP port |
| `BIND_ADDRESS` | `127.0.0.1` | Host listener address |
| `OMNIX_IMAGE` | `omnix:local` | Locally built or CI-published application image |
| `OMNIX_DATA_DIR` | `./data` | Host directory containing persistent data and infrastructure secrets |

These can be supplied by the shell or an optional environment file. Do not place
Pocket ID, Zoho or Google OAuth credentials in them. No hostname variable is needed.

## Use a published image

After a successful main-branch CI publication, the image is
`ghcr.io/bizbazboz/omnix:latest`. For private packages, authenticate Docker to GHCR
with an account/token allowed to read that package. Never put the token in Compose.

With `compose.yml` in the working directory, set `OMNIX_IMAGE` to the published
image and run:

```sh
docker compose up -d --no-build --pull always --wait
```

In a POSIX shell, set it with `export OMNIX_IMAGE=ghcr.io/bizbazboz/omnix:latest`.
In PowerShell, use `$env:OMNIX_IMAGE='ghcr.io/bizbazboz/omnix:latest'`.
Pin a version or digest for controlled upgrades. `latest` is created only by a
successful CI run; this guide does not imply that an unpublished image exists.

## First launch

1. Open the public HTTPS tunnel URL before configuring identity.
2. Follow [Pocket ID setup](Pocket-ID). The paired first sign-in creates the admin.
3. Complete the system and workspace steps.
4. Configure optional mail, iCal and Android Health Connect integrations in Settings → Integrations.
   Follow [mail setup](Mail-accounts), [Calendar](Calendar) and [Health](Health).

React derives callback URLs from the current browser origin. Protected setup saves
that origin in the encrypted registration. Application configuration survives
container recreation because it is stored in PostgreSQL.

## Host data layout

The default data directory is next to `compose.yml`:

```text
data/
  app/                 encryption key and operator pairing code
  postgres/            PostgreSQL database files
  redis/               Redis snapshots and append-only log
  secrets/db/          generated database password
  secrets/redis/       generated Redis password and configuration
```

Containers create these folders on first launch. Settings and provider tokens live
in PostgreSQL; the key needed to decrypt them lives in `data/app`. Application
services mount key/secret directories read-only. Init alone writes infrastructure
secrets and never replaces existing values.

To store data elsewhere, set `OMNIX_DATA_DIR` to a private host path before launch.
For example, a POSIX shell can use `export OMNIX_DATA_DIR=/srv/omnix/data`;
PowerShell can use `$env:OMNIX_DATA_DIR='D:/Omnix/data'`. Relative paths resolve
from the Compose project directory. Paths belong to the Docker daemon host, which
matters for remote Docker contexts.

Keep the data directory private to the host administrator. Preserve container file
owners and modes on Linux; do not make it world-writable to fix a permission error.
On Windows use host ACLs to restrict the directory. The default `data/` and `backups/`
paths are excluded from Git and Docker build contexts. If you choose another path
inside the checkout, exclude it from both before deploying.

An existing named-volume installation must follow [the migration steps](Operations#move-an-existing-named-volume-installation) before starting this Compose file.
Pointing an existing installation at an empty folder creates fresh storage; it does
not migrate its database or encryption key automatically.

`docker compose down` leaves bind-mounted data on the host. Removing the host data
folder destroys persisted state, regardless of whether containers are running.
