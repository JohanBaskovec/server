# Valhalla: voyage's track on the streets

[Valhalla](https://github.com/valhalla/valhalla) computes routes on the
OpenStreetMap map. Voyage asks it, for each stretch between two GPS points,
which street or path was followed, so that the public map draws it instead
of a straight line through the buildings (it keeps the straight line when
there's no path: forest, beach, train...). Voyage keeps each answer in its
database: Valhalla is only asked about new points, a few times an hour. If
it's stopped, voyage keeps the straight lines and catches up when it's back.

| Unit | What | User |
|------|------|------|
| `valhalla` | answers voyage on `127.0.0.1:8002`, and only this machine | made at each start (`DynamicUser`) |
| `valhalla-map` (`.timer`: the 3rd of each month) | downloads France from [Geofabrik](https://download.geofabrik.de/europe/france.html) (≈ 5 GB), builds the tiles, checks them, then `valhalla-restart` makes Valhalla take them | `valhalla` |

- **Programs:** Debian has none. `valhalla-image` takes the files of
  Valhalla's official image, at a fixed version (by digest), and puts them in
  `/opt/valhalla/root`. The units run them there with systemd's
  `RootDirectory=`, sandboxed like the other services. No container runs:
  podman is only used by `valhalla-image`, to download.
- **Map:** `/var/lib/valhalla/tiles.tar` and `valhalla.json`, made by
  `valhalla-map`. The new map is built in `/var/lib/valhalla/build/`, and
  only replaces the old one once a walk in Paris follows its streets: if
  anything fails, the old map stays. Nothing there to back up: it's all
  rebuilt from OpenStreetMap.
- **Resources:** the build takes an hour or more, at low priority, on two
  cores at most, under 5 GB of memory, with ≈ 20 GB of disk during it. Then
  Valhalla reads the map from disk as needed, under 2 GB of memory.

## Installing it (once)

As root:

    apt install podman
    useradd --system --no-create-home --shell /usr/sbin/nologin valhalla
    install -d -o valhalla -g valhalla -m 755 /var/lib/valhalla
    server-config install /usr/local/sbin/valhalla-image /usr/local/lib/valhalla/build-map \
        /etc/systemd/system/valhalla.service /etc/systemd/system/valhalla-map.service \
        /etc/systemd/system/valhalla-map.timer /etc/systemd/system/valhalla-restart.service
    valhalla-image
    systemctl enable valhalla valhalla-map.timer
    systemctl start valhalla-map     # the first map: an hour or more
    journalctl -fu valhalla-map      # to follow it (Ctrl-C leaves it running)

Once it says `new map in place`, Valhalla runs:

    curl -s 127.0.0.1:8002/status

Then voyage uses it (the line `VOYAGE_VALHALLA_URL` of
`/etc/voyage/voyage.env`):

    server-config install /etc/voyage/voyage.env
    systemctl restart voyage

## Later

- **A new map** comes by itself each month; for one now:
  `systemctl start valhalla-map`.
- **If a monthly build fails** (`systemctl status valhalla-map`), the old map
  stays: the journal says why (`journalctl -u valhalla-map`).
- **Another Valhalla version:** see the top of `valhalla-image`.
- **Removing it:** remove `VOYAGE_VALHALLA_URL` from voyage.env and restart
  voyage, then `systemctl disable --now valhalla valhalla-map.timer`, and
  remove `/opt/valhalla`, `/var/lib/valhalla` and the user `valhalla`.
