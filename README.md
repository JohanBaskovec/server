# The server

The configuration of the VPS that runs johanbaskovec.fr, the Organizer apps
(https://organizer.johanbaskovec.fr) and their dev copies. Each file is where it
goes on the server: `etc/nginx/sites-available/organizer.johanbaskovec.fr` is
`/etc/nginx/sites-available/organizer.johanbaskovec.fr`.

The programs come from their own repositories, built and tested by GitHub:
[cloud](https://github.com/JohanBaskovec/cloud) (the apps' servers and the
Android app) and
[personal_website_terminal](https://github.com/JohanBaskovec/personal_website_terminal)
(johanbaskovec.fr). This repository has only what's around them.

No secret is here, nor anything that must stay private: the repository is
public, so that the server can read it without a GitHub key.

## Changing the configuration

The server never takes anything from here by itself: whoever can push here
mustn't be able to change the server. A change is made here first, then
installed on the server, by hand, as root:

    server-config                 # what differs between the server and main
    server-config diff FILE       # the difference, for one file
    server-config install FILE    # shows it, asks, installs, checks nginx or reloads systemd

`install` keeps the old file in `/var/backups/server-config/`; if nginx refuses
the new configuration, it puts the old files back by itself. It says which
services to restart, and how to enable a new site. `--ref BRANCH` compares with
another branch, to try a change before it's on `main`.

`server-config check` also lists the files of `/etc/nginx/` and `/etc/dev/` that
aren't here (secrets, or old files to remove) and the sites that aren't enabled.

Installed once (read it first: it runs as root):

    curl -fsSL https://raw.githubusercontent.com/JohanBaskovec/server/main/usr/local/sbin/server-config -o /usr/local/sbin/server-config
    chmod 755 /usr/local/sbin/server-config

Then it updates itself like any file: `server-config install /usr/local/sbin/server-config`.

## What runs

| Service | What | User | Port |
|---------|------|------|------|
| `todo`, `calendar`, `notes` | the Organizer apps' servers (cloud) | `webapps` | 3000–3002 |
| `site` | johanbaskovec.fr (personal_website_terminal) | `website` | 3003 |
| `ntfy` | push notifications to the owner's phone | `_ntfy` | 3004 |
| `dev@todo`, `dev@calendar`, `dev@notes` | the dev copies of the apps | `webapps-dev` | 3100–3102 |
| `dev@site` | the dev copy of the site | `website-dev` | 3103 |
| `voyage` | voyage.johanbaskovec.fr, a travel diary ([voyage_voyage](https://github.com/JohanBaskovec/voyage_voyage)), settings in `etc/voyage/voyage.env`; its accounts and zones with `voyage-admin` | `voyage` | 8471 |
| `valhalla` | routes on the OpenStreetMap map, for voyage's track ([docs/valhalla.md](docs/valhalla.md)) | dynamic | 8002 |
| `videos` | videos.johanbaskovec.fr, public video hosting in `/var/www/videos` + token-protected chunked `/upload/` API (`usr/local/bin/videos-upload`) | `videos` | 3005 |
| `maraichage` | maraichage.johanbaskovec.fr, organic manual market-gardening course ([lecon-maraichage](https://github.com/JohanBaskovec/lecon-maraichage)) | `maraichage` | 3006 |
| `studio` | studio.johanbaskovec.fr, real-time collaborative C/WASM music studio ([claude_music](https://github.com/JohanBaskovec/claude_music)), token in `/etc/credstore/studio-token` | `studio` | 3007 |
| (nginx only) | crypto.johanbaskovec.fr, static files in `/var/www/crypto-steps` ([crypto_course](https://github.com/JohanBaskovec/crypto_course), `make web`) | | |

All behind nginx (`etc/nginx/`), itself behind Cloudflare.

- **Users:** the apps share one accounts database, so they run as one user.
  The site, with its public contact form, has its own: it can't read the apps'
  data. Same for voyage, videos, maraichage, and for the dev copies, which can't read the
  live data either.
- **Programs:** built by GitHub from the `dev` branches (or `main` for
  single-branch repos like `lecon-maraichage`), fetched by the server
  (`dev-update`) and put live by hand (`deploy-live`). GitHub has no access to
  the server.
- **nginx:** one file per site in `sites-available/` (enabled by symlinks in
  `sites-enabled/`), Cloudflare real-IP and login rate limiting in `conf.d/`.
- **TLS:** Cloudflare Origin Certificate in `/etc/ssl/cloudflare/` (not here).
  Cloudflare SSL mode must be "Full (strict)".
- **Firewall (ufw):** SSH from anywhere (rate limited); ports 80/443 only from
  Cloudflare's IP ranges (cloudflare.com/ips-v4, /ips-v6).
- **Secrets**, not here: `/etc/credstore/` (the site's mailbox password, ntfy's
  token, videos' upload token, root only), `/etc/nginx/dev.htpasswd` and
  `/etc/nginx/dev-gate.conf` (the dev sites' password).
- **ntfy** (Debian package), `etc/ntfy/server.yml` and
  `etc/systemd/system/ntfy.service.d/`: behind nginx at ntfy.johanbaskovec.fr.
  Everything is denied by default; users are managed with
  `runuser -u _ntfy -- ntfy user|access|token --config /etc/ntfy/server.yml`:
  `johan` (phone app) may only read the `alerts` topic, `server` may only write
  it, with a token in `/etc/credstore/ntfy-alert-token` (root only).
- **The contact form's alert** (`contact-mail-alert`): a push notification when
  messages from johanbaskovec.fr haven't been e-mailed for an hour.

## More

- [docs/dev.md](docs/dev.md): the dev sites, updated from the `dev` branches by `dev-update`.
- [docs/live.md](docs/live.md): going live with `deploy-live`.
- [docs/backup.md](docs/backup.md): the nightly backups of the databases, and restoring one.
- [docs/valhalla.md](docs/valhalla.md): Valhalla and its map of France, for voyage's track.

## Made once

The site's own users, if they don't exist yet:

    useradd --system --no-create-home --shell /usr/sbin/nologin website
    useradd --system --no-create-home --shell /usr/sbin/nologin website-dev

Before installing `site.service` and `contact-mail-alert.service` with these
users, give them their data (the services stopped):

    systemctl stop site contact-mail-alert.timer dev@site
    chown -R website:website /var/lib/site /var/lib/contact-mail-alert
    chown -R website-dev:website-dev /var/lib/dev/site
    install -d -o website -g website -m 700 /var/backups/site

The `videos` user, storage directory, and upload bearer token (for
`videos.johanbaskovec.fr`):

    useradd --system --no-create-home --shell /usr/sbin/nologin videos
    install -d -o videos -g videos -m 755 /var/www/videos
    install -d -o root -g root -m 700 /etc/credstore
    (umask 077 && openssl rand -hex 32 > /etc/credstore/videos-upload-token)

Voyage used to be deployed by GitHub over SSH, as a user `voyage-deploy`
allowed to run a script as root. `deploy-live voyage` replaces it: once the
new `voyage.service` is installed and `deploy-live voyage` has worked once,
remove the old way:

    userdel -r voyage-deploy
    rm /etc/sudoers.d/voyage-deploy /usr/local/sbin/voyage-deploy /usr/local/bin/voyage.prev

The user `voyage` and `/var/lib/voyage` stay: they're its data.

The `maraichage` user and backup directory (for `maraichage.johanbaskovec.fr`):

    useradd --system --no-create-home --shell /usr/sbin/nologin maraichage
    install -d -o maraichage -g maraichage -m 700 /var/lib/maraichage /var/backups/maraichage

The `studio` user, state directory, and access bearer token (for `studio.johanbaskovec.fr`):

    useradd --system --no-create-home --shell /usr/sbin/nologin studio
    install -d -o studio -g studio -m 700 /var/lib/studio
    install -d -o root -g root -m 700 /etc/credstore
    (umask 077 && openssl rand -hex 32 > /etc/credstore/studio-token)

