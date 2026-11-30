# Relay and Away-From-Home Roadmap

Branch: `folloup-waveshare`. Target: Waveshare ESP32-S3-ePaper-3.97.

## Goal

1. Replace the Gemini integration with a self-hosted relay on a VPS. The relay is
   built and deployed separately and is not part of this repository.
2. Make the device usable away from home. Recording must always work, clips upload
   later when a known network appears, and more than one Wi-Fi network can be
   saved.

## Working Rules

- Do one roadmap item per commit, then stop so the owner can flash and test on
  hardware.
- Do not run builds unless the owner asks. When asked, use the existing `build/`
  folder and never create a new one.
- Read `AGENTS.md`, `docs/app-architecture.md`, `docs/auto-sleep.md`, and this
  file before changing anything.
- `main/app_shell.cpp` stays an orchestrator. Protocol, queue, retry, and settings
  logic belongs in components.
- Keep the code GPL-3.0. No API keys, relay URLs, or device tokens go in the
  repo. Kconfig defaults stay empty.
- Update `docs/` in the same commit as the code it describes.
- Leave the reTerminal Sticky lineage code alone unless it blocks an item.
- If anything in the sleep runtime is uncertain, flag it for hardware testing.
  Do not guess.

## Relay Contract

```text
POST {relay_url}/v1/clips
  Authorization: Bearer {device_token}
  multipart/form-data:
    audio         16 kHz mono 16-bit PCM WAV
    recording_id  string (archive id; relay must treat repeats as idempotent)
    recorded_at   ISO 8601
    tag           idea | todo | note   (optional; omitted = relay chooses)
  200 JSON: { recording_id, transcript, title, tag, summary }

GET  {relay_url}/v1/health
  Authorization: Bearer {device_token}
  200 = reachable and token valid; 401 = token invalid

POST {relay_url}/v1/summaries
  Authorization: Bearer {device_token}
  JSON: { kind: "notes" | "todos", entries: [...] }
  200 JSON: { summary }
```

Tag mapping between the relay and the firmware: `note` ↔ `RecordingTag::kNote`,
`todo` ↔ `RecordingTag::kTask`, `idea` ↔ `RecordingTag::kIdea`.

Open contract points are listed in [Decisions Pending](#decisions-pending).

## Status

| # | Item | Status |
|---|---|---|
| 1 | Plan | Done. Waiting on the decisions below. |
| 2 | Relay client | Not started |
| 3 | Recording cap to 120 s | Not started |
| 4 | Multiple Wi-Fi networks | Not started |
| 5 | Offline upload queue | Not started |
| 6 | Display sleep keeps content, UK timezone default | Not started |

Update this table as each item is committed and tested on hardware.

## Item 2: Relay Client

**Scope.** Replace the Gemini transcription and summary calls with the relay
endpoints. The relay URL and device token are stored in NVS and set through the
Wi-Fi portal, with sdkconfig fallbacks. The status-bar "ready" icon shows whether
the relay is reachable. If the user did not pick a tag, use the one the relay
returns.

**New**
- `components/relay_service/`, modelled on `gemini_service`, owns:
  - Settings precedence: NVS first, then `CONFIG_FOLLOWUP_RELAY_URL` /
    `CONFIG_FOLLOWUP_RELAY_DEVICE_TOKEN`, then none.
  - Portal routes `GET|PATCH /api/settings/relay`, `POST /api/settings/relay/reset`,
    and `GET /api/runtime/relay`, registered through the existing `wifi_service`
    route registrar.
  - The readiness probe: `GET {relay_url}/v1/health` with the bearer token, run on a
    Wi-Fi connected event (Q1).
  - `UploadClip(...)`: a multipart body with a precomputed Content-Length, streamed
    from the PSRAM chunks.
  - `Summarize(kind, entries)`.
  - The masked token (last 4 characters only) in snapshots. The full token is
    never returned.

**Modified**
- `transcription_service`: calls the relay. The result gains `title`, `tag`, and
  `summary`.
- `summary_service.cpp`: sends `entries[]` to the relay. Delete the on-device prompt
  building, `countTokens`, chunking, and rollup.
- `recording_session_service`: add an **Auto** tag option (Q3).
- `recording_archive_service`: sidecar `version: 2` adds `title`, `summary`, and
  `tag_source` (`user` | `relay`). v1 sidecars must still load.
- `main/status_bar_runtime.cpp` and `epaper_ui/status_bar.h`: rename
  `show_gemini_icon` to `show_relay_icon`.
- `main/summarize_page_runtime.cpp` and `main/app_shell.cpp` (wiring swap only).
- `main/Kconfig.projbuild` and `sdkconfig.defaults` (empty relay values).
- `webserver/src/portal/providerKeys.ts` and related files, plus the rebuilt bundle
  in `components/wifi_service/portal/` (Q5).
- Docs: add `docs/relay-service.md` and delete `docs/gemini-service.md`. Update
  `docs/app-architecture.md` and `webserver/README.md`.

**Removed:** `components/gemini_service/`.

**Hardware test checklist**
- [ ] Portal saves the URL and token. Reboot keeps them. Reset falls back to
      sdkconfig.
- [ ] Ready icon appears with a good token, disappears with a bad token, and
      disappears when the relay is down.
- [ ] A clip tagged by the user keeps the user's tag. A clip tagged Auto takes the
      relay's tag.
- [ ] Notes and Todos summaries render.
- [ ] Log free internal heap before and after the first TLS upload.

## Item 3: Recording Cap

**Scope.** Raise `kMaxRecordingMs` from 10 s to 120 s and check that PSRAM and the
WAV export cope.

**Analysis**
- 120 s × 16 kHz × 2 B = 3.84 MB, held as 8 KB PSRAM chunks, plus a 32 KB pre-roll
  buffer. This fits in 8 MB PSRAM.
- Worst case is about 7.7 MB, if the last take (`s_last_clip`) is still held while
  the queue worker loads another 120 s clip. Rule: only one full clip may be
  resident at a time.
- WAV export to SDMMC writes chunk by chunk, and SD has no bus shared with the
  display. No problem expected.
- **Review playback replays the whole take before the tag menu and cannot be
  skipped** (`recording_session_service.cpp`, the `PlayClip` call). A 120 s take
  would hold the user for two minutes. Make any button stop playback and jump to
  the tag menu.
- Upload time on a phone hotspot is about 15–40 s plus relay processing. The client
  timeout must be about 120 s, not Gemini's 30 s.

**Recommendation:** make the cap a Kconfig option,
`FOLLOWUP_MAX_RECORDING_SECONDS`, defaulting to 120. **60 s is the safer value** if
the hardware tests show refresh or memory trouble.

**Modified:** `recording_service.cpp`, `recording_session_service.cpp` (skippable
review), `main/Kconfig.projbuild`, `sdkconfig.defaults`, and
`docs/app-architecture.md` (which says "10-second max").

**Hardware test checklist**
- [ ] A full 120 s take records, replays, and the replay can be skipped.
- [ ] The tag menu works after a skip. The clip saves and the WAV plays from
      Details.
- [ ] Log free PSRAM before and after recording.

## Item 4: Multiple Wi-Fi Networks

**Scope.** Store up to 5 SSID/password pairs, connect to the strongest known
network, and manage the list from the portal.

**Design**
- NVS holds one versioned blob of 5 slots. On first boot, migrate the legacy
  `ssid`/`password` keys into slot 0 and erase them.
- On boot, on disconnect, or on a background retry: scan, intersect the results
  with the saved list, and connect to the network with the highest RSSI. If that
  fails, try the next one.
- **Never scan while connected.** ec73a49 fixed a scan tearing down a live
  connection. There is no roaming.
- `ConnectToNetwork(..., save_on_success)` adds or updates a slot. When the list is
  full, evict the least recently connected network.
- The reconnect budget (`kMaxReconnectAttempts = 10`, then `s_reconnect_suspended`)
  currently stops for good. Add a slow background retry: about every 5–10 min
  while clips are pending, otherwise less often. Without it the offline queue
  never drains away from home.
- Portal adds `GET /api/networks` (SSIDs only, never passwords) and
  `POST /api/networks/forget`. `/api/configure` adds a network to the list.

**Modified:** `wifi_service.{h,cpp}`, `webserver/src/portal/*` and the bundle,
optionally `main/wifi_page_runtime.cpp`, and docs.

**Hardware test checklist**
- [ ] The legacy single network migrates and still connects.
- [ ] With two known networks in range, the device joins the stronger one.
- [ ] Forget works from the portal.
- [ ] Away from home, it reconnects to a hotspot without user action.

## Item 5: Offline Upload Queue

**Scope.** Recording must always succeed without Wi-Fi. Mark clips pending in their
JSON sidecar, upload them when a network appears, survive reboot, retry with
backoff, and show a pending count on screen.

**Design**
- New `components/clip_sync_service/` owns the pending scan at boot, the single
  upload worker, backoff, and the pending count with its change events.
- Sidecar fields: `pending`, `attempts`, `next_retry_unix`, and `last_error`. The
  sidecar is the source of truth, so the queue survives a reboot without extra
  NVS state.
- Backoff: 30 s, 2 min, 10 min, 30 min, then hourly. Reset backoff on a Wi-Fi
  connected event. Permanent failures (401, 413, 422) stop retrying and surface an
  error.
- The worker loads one clip at a time with `LoadClip`, and only when no other full
  clip is resident (see Item 3).
- **Radio and refresh coexistence:** pause between body chunks while
  `display_service::IsRefreshInProgress()`, using the same pattern as
  `wifi_service::SetScanDeferProvider`.
- Add a sleep blocker while an upload is in flight.
- The pending count goes on the status bar next to the relay icon (Q6). Refresh
  only when the count changes. While the display is asleep, hold the update until
  wake.

**Modified:** `recording_archive_service` (`ListPending()`, `ApplyRelayResult()`),
`recording_session_service` (mark pending and hand off), `main/app_shell.cpp`
(wiring), `main/status_bar_runtime.cpp`, `epaper_ui/status_bar.{h,cpp}`,
`main/device_sleep_runtime.cpp` (blocker), `docs/auto-sleep.md`, and
`docs/app-architecture.md`.

**Flag for hardware test (sleep runtime):**
- Not yet confirmed: is Wi-Fi stopped or just left idle before
  `esp_light_sleep_start()`?
- `wifi_service::RecoverAfterLightSleep` skips recovery once the reconnect loop has
  given up. The background retry from Item 4 is what covers that case.

**Hardware test checklist**
- [ ] Record with Wi-Fi off: the clip saves, the count goes up, and it survives a
      reboot.
- [ ] Turn Wi-Fi on: the queue drains, transcripts and titles appear, and the count
      returns to 0.
- [ ] Kill the relay mid-upload: backoff happens and nothing is duplicated.
- [ ] Upload during page navigation: no panel banding or brownout.
- [ ] The device does not light-sleep mid-upload, and the queue resumes after wake.

## Item 6: Display and Defaults

**Scope.** Keep the sticky notes on the panel during display sleep and light sleep
rather than refreshing to blank. Default the timezone to UK.

**Finding:** the code already does not blank the screen.
- `EnterDisplaySleep()` and `EnterLightSleep()` do a partial status-bar refresh to
  show the sleep icon, then put the SSD1677 into deep sleep, which keeps the image.
- `docs/auto-sleep.md` steps 1–2 and 6–7 describing a refresh to blank are out of
  date.
- What is left depends on Q4: (A) doc fix only, or (B) show the follow-up
  sticky-note overlay before sleeping.

**Timezone**
- `sdkconfig.defaults` changes to `CONFIG_FOLLOWUP_DEFAULT_TIMEZONE_NAME="UK"`.
  The `UK` entry already exists in `timezone_service` as
  `GMT0BST,M3.5.0,M10.5.0`.
- `sdkconfig` is untracked, so an existing local `sdkconfig` keeps the old value.
  A timezone saved in NVS overrides both.

## Cross-Cutting Risks

| Risk | Mitigation |
|---|---|
| Upload radio activity overlapping an e-paper refresh browns out or bands the panel | Defer between chunks while a refresh is in progress. Hardware-verify. |
| Internal RAM: the framebuffers moved to internal RAM (80a1203, about 96 KB), and Wi-Fi plus TLS need internal heap too | Log the heap. If tight, use `CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC`. |
| Upload succeeds but the response is lost, so the device retries | The relay must be idempotent on `recording_id`. |
| `recorded_at` while the RTC is invalid | Send it anyway and log it. |
| A portal change needs a Vite build (`webserver/` → `components/wifi_service/portal/`) | Q5 |

## Decisions Pending

| # | Question | Recommendation |
|---|---|---|
| Q2 | Shape of each item in summary `entries[]` | `{ recording_id, recorded_at, tag, completed, transcript }` |
| Q4 | Item 6: doc fix only (A), or switch to the sticky-note overlay before sleep (B)? | Owner's call |
| Q5 | May agents run `npm run build` in `webserver/` for portal changes? | Owner's call |
| Q6 | Where to show the pending count? | Status bar, next to the relay icon |

## Decisions Made

| # | Decision | Date |
|---|---|---|
| Q1 | Relay adds `GET /v1/health` with bearer auth: 200 for a valid token, 401 for an invalid one. The firmware probes it for the ready icon. | 2026-11-30 |
| Q3 | Add an **Auto** tag option, first and focused in the tag menu. Auto omits `tag` from the upload and uses the relay's tag (`tag_source: relay`). | 2026-11-30 |

When the owner answers a question, record the decision here and move it out of
this table.

See also: `docs/known-issues.md` and `docs/suggestions.md`.
