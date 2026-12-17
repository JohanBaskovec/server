# Working on this repository

The configuration of the VPS (nginx, systemd services, backups, dev and live
deploys), laid out as on the server's disk. Read `README.md` first.

This repository is public, and the server reads it without a key: never commit
secrets, passwords, IP addresses or personal data, nor put them in comments or
commit messages. Secrets stay on the server (`/etc/credstore/`, ...).

## Rules

- Nothing here reaches the server by itself, and nothing should: the owner
  installs each change with `server-config install`, over SSH, after reading
  it. Never add anything that makes the server fetch and apply this
  repository on its own.
- Cloud sessions can't and shouldn't reach the server. When something must
  happen there, push the change and give the owner the exact commands
  (`server-config install FILE`, then what to restart, and any one-time step
  such as creating a user or moving data).
- A change to a file is a change to the server: keep each service as
  sandboxed as it is (users, `ProtectSystem`, `InaccessiblePaths`...), and
  keep the apps' data out of reach of the site and of the dev copies.
- The apps' repositories (cloud, personal_website_terminal) test some of these
  files: cloud's `android/e2e/test_android.py` runs nginx with
  `etc/nginx/` (from this repository's `main`). Change them together.
- Work on a branch; `main` is what `server-config` compares the server with.
  The owner merges into `main` (on GitHub, after reading the diff).
- Commit messages: what changes on the server, then why, in plain words.
