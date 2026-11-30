# Known Issues

Defects and stale documentation found on `folloup-waveshare` while planning
`docs/relay-roadmap.md`. These were found by reading the code and docs. None of
them has been reproduced on hardware unless stated.

Fix an issue in the roadmap item that touches it, or as its own small commit. When
an issue is fixed, delete it from this file.

## Firmware Behaviour

| # | Area | Issue | Impact | Planned fix |
|---|---|---|---|---|
| B1 | `recording_session_service.cpp` (review `PlayClip`) | The review replays the whole take before the tag menu and cannot be skipped. | Harmless at 10 s. At 120 s the user waits two minutes to tag. | Roadmap Item 3: any button stops playback and opens the tag menu. |
| B2 | `wifi_service.cpp` (`kMaxReconnectAttempts = 10`, `s_reconnect_suspended`) | After 10 failed reconnects the loop stops until the user acts. `RecoverAfterLightSleep` then also skips recovery. | Away from home the device never rejoins a network on its own, so pending uploads never drain. | Roadmap Item 4: slow background retry. |
| B3 | `recording_session_service` tag menu | Tag choice is mandatory (Note / Task / Idea / Discard). There is no "let the backend decide" option. | Blocks "use the relay's tag if the user did not pick one". | Roadmap Item 2: add an Auto option. |
| B4 | `recording_service` `s_last_clip` lifetime | The last take stays in PSRAM after it is archived. | At 120 s, this plus a queued clip loaded for upload is about 7.7 MB of the 8 MB PSRAM. | Roadmap Items 3 and 5: release after save; only one full clip in memory at a time. |
| B5 | `sdkconfig.defaults` | Default timezone is `North_America_Eastern`. | Wrong time for a UK user until the portal is used. | Roadmap Item 6. |

## Stale or Incorrect Documentation

| # | File | Issue |
|---|---|---|
| D1 | `docs/auto-sleep.md` (Stages, Display Sleep, light-sleep steps 6–7) | Says the panel "refreshes to a blank screen" before sleep. The code does a partial status-bar refresh to show the sleep icon, then deep-sleeps the SSD1677. It does not blank. |
| D2 | `docs/auto-sleep.md` (Deferred FIFO section) | Refers to the Sticky's shared `GPIO7` interrupt line. On this board, QMI8658 INT2 is `GPIO40`, the PMIC IRQ is `GPIO38`, and `GPIO7` is `SD_D1`. |
| D3 | `docs/auto-sleep.md` (end of the Light Sleep section) | Garbled sentence: "...rather than GPIO button events chord and then requires explicit confirmation...". This is left over from the Sticky text. |
| D4 | `docs/gemini-service.md` | Says transcription, file upload, and text generation are "not yet ported". All three exist in `gemini_service.cpp`. Will be superseded by `docs/relay-service.md`. |
| D5 | `docs/gemini-service.md`, `docs/waveshare-epaper-hardware-spec.md` | Absolute links to `/Users/tieuvong/...` (a previous developer's machine). The hardware spec also links a non-existent `components/board_epaper/epaper_board.cc`. |
| D6 | `docs/app-architecture.md` (`storage_service` section) | Still lists the Sticky's shared SPI pins (`GPIO13/14/12`) and the "SD first, then display" startup rule. On this board, SD is SDMMC and `GPIO13` is `I2S_MCLK`. |
| D7 | `docs/app-architecture.md` (Task Mapping, auto-sleep notes) | Says bench defaults are 10 s and 30 s. Kconfig and `sdkconfig.defaults` are 180 s and 1800 s. |
| D8 | `docs/app-architecture.md` (Configuration) | Says `sdkconfig` "captures the resolved configuration". `sdkconfig` is no longer tracked (f0b56e9). |
| D9 | `docs/app-architecture.md` (Current Scope table) | Lists the reTerminal Sticky RTC as PCF85063. Its driver on `main` is `pcf8563`. Also, the "IMU: —" cell for the Sticky is wrong: it had an LSM6DS3. |
| D10 | `AGENTS.md` | Mentions "BQ27220 integration". This board uses an AXP2101 and has no BQ27220. |

## Hardware Watch List

Not confirmed as bugs. Check during roadmap hardware tests.

- **Radio and e-paper coexistence.** Scans are already deferred during refreshes
  because they caused brownout and banding. Sustained upload transmit has not
  been tested against refreshes yet.
- **Internal heap.** The framebuffers are in internal RAM (80a1203). Measure the
  headroom for a TLS handshake during a relay upload.
- **Wi-Fi state across light sleep.** Not confirmed whether the radio is stopped
  or just left idle before `esp_light_sleep_start()`.
