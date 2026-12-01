# Oriel repository

| App | Server | Kodi add-on ID |
| --- | --- | --- |
| [Oriel](https://github.com/GR3ee3N/Oriel) | Plex | `script.oriel.oriel` |
| [Dormer](https://github.com/GR3ee3N/Oriel) | Jellyfin 10.10 or later | `script.oriel.dormer` |
| [Cupola](https://github.com/GR3ee3N/Oriel) | Silo | `script.oriel.cupola` |

The repository add-on installs and updates the apps and their dependencies
from their latest GitHub releases:

| Dependency | Kodi add-on ID |
| --- | --- |
| [Oriel display](https://github.com/GR3ee3N/oriel-display) | `vfs.oriel.display` |
| [Oriel framework](https://github.com/GR3ee3N/oriel-framework) | `script.module.oriel.framework` |
| [Oriel WebKit](https://github.com/GR3ee3N/oriel-webkit) | `script.module.oriel.webkit` |

## Status

> [!WARNING]
> **Experimental software.** CoreELEC or Kodi updates can break it.

No support is provided.

## Hardware

Requires an Amlogic device with a Mali GPU running CoreELEC 22
(Kodi 22, 64-bit). Tested on:

- Ugoos AM9 Pro (S905X5M, Mali-G310)
- Ugoos AM6B+ (S922X, Mali-G52)

Other devices and CoreELEC versions have not been tested.

## Installation

1. In Kodi, enable **Settings → System → Add-ons → Unknown sources**.
2. Go to **Settings → File manager → Add source**, enter
   `https://gr3ee3n.github.io/oriel-repository/` and name it **Oriel**.
3. Go to **Add-ons → Install from zip file → Oriel** and select
   `repository.oriel.zip`.
4. Go to **Add-ons → Install from repository → Oriel repository → Video add-ons**,
   select **Oriel**, **Dormer** or **Cupola**, then **Install**. Kodi also
   installs its dependencies.
