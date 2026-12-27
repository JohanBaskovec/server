# Going live

    deploy-live cloud        # todo, calendar and notes
    deploy-live site         # johanbaskovec.fr
    deploy-live voyage       # voyage.johanbaskovec.fr
    deploy-live maraichage   # maraichage.johanbaskovec.fr
    deploy-live studio       # studio.johanbaskovec.fr
    deploy-live try cloud    # only a trial of the newest dev build; changes nothing

Only run by hand, as root, when the change should really go live. For projects
with a `dev` branch, first merge `dev` into `main` without a new commit, so that
`main` is exactly what was tested. Not from the server, which can't write to
GitHub: from a computer or Termux, in the app's repository:

    git fetch && git push origin origin/dev:main

(`lecon-maraichage` has no `dev` branch: it builds directly from `main` via
`.github/workflows/build.yml` and release `main-build`.)

The server needs no GitHub access at all: it only reads public things (the
`main` commit, the builds and their proofs).

Nothing is built on the server: `dev-update` keeps the last 10 builds that
passed GitHub's tests (`/opt/dev/builds/<repository>/<commit>/`), and
`deploy-live` takes the one of `main`. If it isn't there, it says so and stops.
Voyage, maraichage and studio have no dev site: `dev-update` only checks and
keeps their builds, and the trial below is the first time they run on the server.

## What it does

0. **Origin:** GitHub publishes a signed Sigstore proof for each program it builds
   (`dev.yml` on `dev`, or `build.yml` on `main` for `lecon-maraichage`, via
   "attest-build-provenance"). `deploy-live` asks GitHub for the proof of each
   program, by its sha256, and verifies its cryptographic signature, Fulcio
   certificate, Rekor entry and OIDC workflow identity offline with
   `gh attestation verify --bundle` (no GitHub login needed): it stops if the
   program wasn't built on GitHub-hosted runners by the expected workflow and
   branch from this very commit. Builds made before this check have no proof:
   put a newer commit live. Needs `python3` and `gh` with `attestation verify`
   (from GitHub's official Debian repository `https://cli.github.com/packages`;
   Debian 13's packaged `gh` 2.46 is too old).
1. **Trial:** each new program starts on a copy of the live data, without a
   network, so it can't send the e-mails in it. For voyage, a copy of its
   database: a new version doesn't change its photos and videos. If one doesn't
   answer, it stops there: nothing was changed. The copy is deleted.
2. **Backup:** it stops the apps and saves the databases (not voyage's photos) and the old programs in
   `/var/backups/live/<repository>/<date>/` (root only, the last 5).
3. **New programs**, and the apps start again. They are away for a few seconds;
   the Android app keeps working offline in the meantime and syncs after.
4. **Check:** each app must answer, read its accounts and still run 5 seconds
   later. Otherwise the old programs come back. The data only goes back if the new
   programs changed its format, because the old ones can't read it any more; what
   was saved in those seconds is then lost. The same happens if it's interrupted.

`/var/backups/live/<repository>/live` has the commit that is live and since when.

## Checked from outside

The cloud repository's `.github/workflows/live-check.yml` checks every hour that the live sites serve
exactly the pages and scripts of a commit of `main` (`scripts/check-live.py`):
for the apps' servers, the page with the link to the Android app.
If not, the run fails and GitHub sends an e-mail: someone may have changed them
on the server. Also by hand: Actions > Live sites check > Run workflow.

Not included: changes to the configuration (service files, nginx: this
repository, with `server-config`), to be installed before, and the Android app.

## Going back later

If a problem only shows up later, put the previous programs back, for example
for the notes (this works as long as the data's format didn't change):

    install -m 755 /var/backups/live/cloud/<date>/notes /usr/local/bin/notes
    systemctl restart notes

`usr/local/sbin/deploy-live` in this repository. It reads where the programs and
databases are from the services themselves.
