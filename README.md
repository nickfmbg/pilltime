# PillTime PillBox firmware

Over-the-air (OTA) firmware updates for the **PillTime PillBox**, a smart
medication-reminder box built on the ESP32-C3. This repository holds no source
code: each firmware version is published here as a GitHub release, and the
PillTime phone app installs it on the box over your home Wi-Fi.

**Latest version: 2.7.0.** See [CHANGELOG.md](CHANGELOG.md) for every version.

## Updating a PillBox

1. Make sure the PillBox and your phone are on the same Wi-Fi network, and the
   app shows the box as connected.
2. Open the PillTime app and go to **Settings → PillBox update**. A dot on
   Settings means an update is waiting.
3. Tap **Install** and keep the box powered until it restarts (about a
   minute). The box shows the progress on its screen.

Your medicines, schedule, Wi-Fi details and language are kept through the
update.

If an update is interrupted or the download is damaged, the box rejects it and
keeps running the version it had. Just try again.

### Boxes that cannot update from the app

- **Firmware 2.0.x** has no over-the-air updates. Flash 2.1.0 or later by USB
  cable once; after that the app can update it.
- **A box that cannot join your Wi-Fi** cannot be reached by the app. Update it
  by USB cable (below).

## How it works

- The app checks this repository about every 12 hours by reading
  `https://github.com/nickfmbg/pilltime/releases/latest/download/manifest.json`.
- The manifest names the newest version, its image file, size and MD5 checksum,
  and short release notes in English and Georgian:

  ```json
  {
    "version": "2.7.0",
    "file": "pilltime-2.7.0.bin",
    "size": 1439728,
    "md5": "b9dd448970a4117d33e461fefece6079",
    "notes": { "en": "…", "ka": "…" }
  }
  ```

- The app only offers a version **newer** than the one on the box. A box is
  never offered an older version, even if a newer one was removed.
- The phone downloads the image, checks its size, and sends it to the box on
  the local network. The box checks the MD5 before installing it to its spare
  app partition, then restarts into it.

## Publishing a new version

Each release must have exactly these two assets, named as the manifest says:

| Asset | What it is |
|---|---|
| `pilltime-<version>.bin` | The firmware image (application only, not the merged flash image). |
| `manifest.json` | Version, file name, size, MD5 and release notes. |

1. Build both files with `sh firmware/release.sh "English notes" "ქართული შენიშვნები"`
   in the PillTime project. Raise `FW_VERSION` first, or no box will see the update.
2. Create a release with the tag `fw-<version>` (for example `fw-2.7.0`) and the
   title `Firmware <version>`.
3. Attach `pilltime-<version>.bin` and `manifest.json`.
4. Publish it as the **latest** release. The app only reads the latest one.

To withdraw a broken release, publish a fixed one with a higher version number.
Removing the latest release makes the app fall back to the previous latest, but
boxes that already installed the broken version stay on it until a newer one
appears.

## Flashing by USB cable

Use this for a first install, for a 2.0.x box, or for a box that cannot join
Wi-Fi. You need the PillTime project with Arduino CLI and the ESP32 core 3.3.8
(see `firmware/README.md` in the project).

- Board: **ESP32C3 Dev Module** (`esp32:esp32:esp32c3`)
- Partition scheme: **Minimal SPIFFS (1.9MB APP with OTA / 128KB SPIFFS)**
- PSRAM: disabled

```sh
sh firmware/setup-libs.sh
sh firmware/build.sh
arduino-cli upload -p <port> --fqbn "esp32:esp32:esp32c3:PartitionScheme=min_spiffs" firmware/pilltime
```

If the port does not appear, hold the **BOOT** button while plugging the box in.

## Hardware notes

- **Buzzer:** firmware 2.5.1 drives a **passive buzzer or small speaker** on
  GPIO10 with tones, like 2.4.x. Firmware 2.5.0 was the only version written for
  an **active** buzzer; a box built with an active buzzer will only crackle on
  2.5.1 and later.
- **Wi-Fi:** 2.4 GHz networks only (the ESP32-C3 has no 5 GHz radio), WPA2 or
  WPA2/WPA3 mixed mode.
- **Battery:** since 2.4.0 the box idles at about 35 mA: roughly 1.5 days on one
  1500 mAh 18650 cell.

## Security

Updates travel over HTTPS from GitHub to the phone, then over your local
network to the box. The MD5 checksum protects against a damaged download, not
against a hostile device: anyone who can reach the box on your Wi-Fi can send it
commands, including a firmware image. Keep your home Wi-Fi password private.

## Copyright and licence

© 2026 nikolozi zarkua. All rights reserved.

The PillTime app and PillBox firmware published in this repository's releases
are provided only for updating PillTime apps and PillBox devices. They are not
open source: you may not copy, modify, redistribute or sell them, in whole or
in part, without written permission.

PillTime uses open-source software from other authors under their own
licences; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
