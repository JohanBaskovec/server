# Dev sites

Copies of everything, built from the `dev` branches, to try changes before they
go live. Behind a password (asked once per browser) and not in search engines,
except the API addresses "Organizer dev" uses.

| Address | Repository | Port |
|---------|------------|------|
| https://dev.johanbaskovec.fr | personal_website_terminal | 3103 |
| https://organizer-dev.johanbaskovec.fr | cloud: todo (and the page), /calendar/, /notes/ | 3100, 3101, 3102 |

## How a change gets there

1. Something is pushed or merged to `dev`.
2. GitHub Actions (`.github/workflows/dev.yml` in each app's repository) builds it and
   runs the tests. Only if everything passes, it publishes the programs as the
   release `dev-build`. GitHub also publishes a signed proof that it built each
   program from that commit, which `dev-update` and `deploy-live` check.
3. The server checks for a new build every 2 minutes (`dev-update.timer`),
   verifies its checksum and GitHub's proof for each program of that
   repository, installs it in `/opt/dev/bin` and restarts the apps. Without a
   proof (GitHub unreachable, or programs published by someone else), nothing
   is installed and it tries again at the next check.

The Android app comes along: see below.

It keeps the last 10 builds in `/opt/dev/builds/`, for going live.

voyage_voyage, claude_music and lecon-maraichage have no dev site: their builds
are checked the same way and only kept, for `deploy-live`. `lecon-maraichage`
has no `dev` branch and builds directly from `main` (`.github/workflows/build.yml`,
release `main-build`).

Going live is separate and manual: merge `dev` into `main` (except for
`lecon-maraichage`, which already builds on `main`), then run `deploy-live`
on the server, see [live.md](live.md).

## "Organizer dev", the Android app

The same build also makes an Android app with its own name, icon colour and
data (`fr.johanbaskovec.organizer.dev`), which uses the dev servers and can be
installed next to the real one. https://organizer-dev.johanbaskovec.fr links to
the newest one; install it over the previous one.

It's made like the real app, in the cloud repository: GitHub builds it, tests it on an emulator, then
signs it with a key that only GitHub has (job `sign-dev-app`, secrets
`DEV_KEYSTORE` and `DEV_KEYSTORE_PASSWORD` of the `dev-app` environment, which
only the `dev` branch may use), and puts it in the release `dev-build`. The
real app's key isn't involved. If the dev key is lost, make a new one (as in the
cloud repository's android/README.md, "Releases") and reinstall the dev app.

Set up once on GitHub: Settings > Environments > New environment `dev-app`,
"Deployment branches and tags": selected branches, `dev` only (no reviewers:
it runs by itself), and its two secrets: `DEV_KEYSTORE`, the key file as one
line of base64 (`base64 -w0 <file>`), and `DEV_KEYSTORE_PASSWORD`. Without
them, only that job fails: the dev servers are still updated.

The app can't enter the dev sites' password, so nginx lets the few addresses it
uses through without it (`etc/nginx/snippets/dev-api.conf`). Accounts are made in
the app, as with the real one.

## Separate from the live apps

The dev apps run as `webapps-dev`, with their own databases and accounts in
`/var/lib/dev/` (not backed up), their own session cookie (`session_dev`) and
limits on memory and CPU. The dev site runs as `website-dev`
(`dev@site.service.d/`), so it can't read the dev apps' data either. nginx only
passes them that cookie, never the live session. Contact form messages (dev.johanbaskovec.fr) are stored but not e-mailed.

## On the server

    systemctl start dev-update          # check for a new build now
    journalctl -u dev-update -n 20      # what was installed
    journalctl -u dev@todo -n 50        # an app's log

If an app no longer starts because `dev` was rewound to an older database
version, throw its data away:

    systemctl stop dev@todo && rm -r /var/lib/dev/todo && systemctl start dev@todo

The files: `etc/systemd/system/dev@.service`, `dev@site.service.d/`,
`dev-update.service` and `.timer`, `usr/local/sbin/dev-update`, `etc/dev/`.
nginx: see `etc/nginx/conf.d/dev.conf` for the password and its two files,
which aren't in git.
