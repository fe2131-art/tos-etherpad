# Etherpad for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Etherpad](https://github.com/ether/etherpad-lite) — a real-time
collaborative document editor: several people edit the same pad at
once from any browser, each author's text shown live in their own
colour, with chat, revision history and export — for TerraMaster NAS
devices running TOS 7.0+.

Single container with its own built-in flat-file database. Packaged
from the official Etherpad Docker image on Docker Hub,
`etherpad/etherpad:3.3.22` (Apache License 2.0). There is no
administrator account by default and no default password; pads are
open to anyone who can reach the app unless the administrator
configures authentication (see the listing text for details).

## Package contents

The submitted package (`etherpad-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `etherpad-fe2131art.lang` | Multilingual listing text (26 languages) |
| `etherpad-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`etherpad/etherpad:3.3.22` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a node one-liner
probe of the server's own `/` page (the image ships no
curl/wget/python3/nc, only node).

Web UI port: **18110** (host) → 9001 (container). The package mounts
one folder: the TOS data folder as the server `var/` directory
(`/opt/etherpad-lite/var`, holding the dirty database with all pads,
authors and revision history). The image runs as its own `etherpad`
user (uid 5001) via its entrypoint, so the compose sets no `user:`
field.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/etherpad/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-etherpad#privacy-policy

## Licence

Upstream licence: Apache-2.0 (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
