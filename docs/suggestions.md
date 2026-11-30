# Suggestions

Ideas outside the current roadmap scope (`docs/relay-roadmap.md`). None of these
are commitments. Promote an idea into the roadmap only once the owner agrees to
it.

## Relay Side (VPS service, separate repo)

| Suggestion | Why |
|---|---|
| `GET /v1/health` with bearer auth: 200 for a valid token, 401 otherwise | Gives the device a cheap, unambiguous readiness probe that also checks the token. |
| Idempotent `POST /v1/clips` keyed on `recording_id`: a repeat returns the stored result | The device retries whenever a response is lost. Without this, a retry creates duplicate notes. |
| Return `413` / `422` for permanent failures, `5xx` / `429` for transient ones | Lets the device stop retrying clips that will never succeed. |
| Accept the `entries[]` shape `{ recording_id, recorded_at, tag, completed, transcript }` | Matches what the firmware can build from its sidecars without extra work. |
| Optional `Retry-After` header on `429` / `503` | The device backoff can honour it. |

## Firmware

| Suggestion | Why | Effort |
|---|---|---|
| Default the recording cap to 60 s instead of 120 s | Half the PSRAM, upload time, and transmit exposure. Most voice notes are short. | Trivial once the cap is a Kconfig option |
| `CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y` | Moves TLS buffers to PSRAM and frees internal RAM, which the framebuffers now crowd. | Config only, then hardware-verify |
| Stream queued uploads straight from the SD WAV instead of `LoadClip` into PSRAM | Removes the one-clip-in-memory constraint and the 3.84 MB allocation. SDMMC has no bus contention here. | Medium |
| Log internal and PSRAM heap at each upload start and end | Cheap evidence for the hardware watch list. | Trivial |
| Show the relay's `title` in the Notes, Todos, and sticky-note rows instead of the first transcript line | Uses data the relay already returns. | Small |
| Show the relay's `summary` on the Details page | Same as above. | Small |
| Show saved networks (read-only) on the on-device Wi-Fi page | Useful away from home without opening the portal. | Small |
| Remove the vestigial `kTouch*` constants and the `kTouchContact` cue | Touch was removed from this board. The leftovers mislead readers. | Small, cosmetic |
| Driver for the SHTC3 (already on the I2C bus) | Free temperature and humidity data, if wanted on the dashboard. | Medium, low priority |
| OTA updates served from the relay | The OTA partitions and rollback already exist. Would allow updates in the field without USB. | Large |
