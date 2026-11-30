# CLAUDE.md

@AGENTS.md

## What This Repo Is

FolloUp is ESP-IDF C++17 firmware for a voice-note e-paper device. GPL-3.0.

- **`folloup-waveshare` is the working branch.** It targets the Waveshare
  ESP32-S3-ePaper-3.97: AXP2101 PMIC, ES8311 codec, QMI8658 IMU, PCF85063 RTC,
  SSD1677 800x480 panel on its own SPI3 bus, SDMMC MicroSD, and buttons only (no
  touch).
- `main` is the original reTerminal Sticky port. Do not base work on `main`.

The board reference is `docs/waveshare-epaper-hardware-spec.md`. The architecture
is in `docs/app-architecture.md`. Parts of the architecture doc still describe the
Sticky; `docs/known-issues.md` lists where it is wrong.

## Current Effort

We are replacing Gemini with the owner's self-hosted relay and making the device
usable away from home. The plan, the relay contract, per-item file lists,
hardware test checklists, and open decisions are all in
**`docs/relay-roadmap.md`**. Read it before starting any roadmap item. Then:

- Check its Status table to find the next item.
- Check its Decisions Pending table. Do not implement anything that depends on
  an unanswered question. Ask the owner instead.
- After committing an item, update the Status table. Record any decisions the
  owner made.

Related files:
- `docs/known-issues.md`: bugs and stale docs found while planning.
- `docs/suggestions.md`: out-of-scope ideas. Not commitments.

## Workflow Rules

- **One roadmap item per commit, then stop.** The owner flashes and tests on
  hardware before the next item starts.
- **Never run a build unless the owner asks.** When asked, use the existing
  `build/` folder.
- The web portal is a Vite app in `webserver/`, compiled into
  `components/wifi_service/portal/`. Rebuilding it counts as a build. See the
  roadmap's Decisions Pending table before running `npm run build`.
- **No secrets in the repo.** Relay URL, device token, Wi-Fi credentials, and API
  keys come from NVS (set via the portal) or a local, untracked `sdkconfig`. Kconfig
  defaults in `sdkconfig.defaults` stay empty.
- Update `docs/` in the same commit as the code it describes.
- Leave reTerminal Sticky lineage code alone unless it blocks a roadmap item.
- **Sleep runtime** (`main/device_sleep_runtime.cpp`, `device_sleep_service`,
  `display_service` sleep paths, `wifi_service::RecoverAfterLightSleep`): if
  unsure, flag it for hardware testing rather than guessing.

## Hardware Constraints That Bite

- **Radio vs. e-paper refresh.** Wi-Fi TX overlapping a panel refresh causes
  brownout and banding. Scans are already deferred through
  `wifi_service::SetScanDeferProvider`. Any sustained network transmit, such as
  uploads, must defer the same way.
- **Framebuffers live in internal RAM** (80a1203). PSRAM reads go through the cache,
  and that cache is disabled during flash writes, which corrupted refreshes. Do
  not move the framebuffers back to PSRAM. Watch internal heap headroom for TLS.
- **PSRAM is 8 MB.** A 120 s clip at 16 kHz mono 16-bit is 3.84 MB. Only one full
  clip may be held in memory at a time.
- **`BOOT` / `GPIO0` is both the record button and a light-sleep wake source.**
  Wake-press suppression exists for this reason. Do not bypass it.

## Owner Preferences

- British English in code comments, docs, and commit messages.
- Be direct. Offer options with a recommendation. Use tables for comparisons.
- The owner is an experienced engineer. Do not explain ESP-IDF, Git, or embedded
  fundamentals.
