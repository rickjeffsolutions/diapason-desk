# Changelog

All notable changes to DiapasonDesk will be documented here.
Format loosely follows keepachangelog.com — loosely, because I keep forgetting the exact spec and I'm not going to look it up again at this hour.

---

## [2.7.1] — 2026-07-07

### Fixed

- **Tuning prediction drift** — the rolling average was silently dropping the last sample in every window when `sample_count % 8 == 0`. Caught this because Reinhilde's Steinway kept reading 2¢ flat at every octave boundary. Turns out it's been wrong since at least v2.5.0. Fixed in `predictor/rolling.go`, added a regression test. Sorry. (#DDK-1194)
- **Humidity alert thresholds** — the default upper bound was 72% RH but the UI was displaying 68% after a unit conversion bug introduced in 2.7.0 (#DDK-1201). These are now the same number. Wild concept I know.
  - Also: alerts were firing twice if the sensor polled faster than 500ms. Added a 1s debounce. Theo noticed this on the workshop fleet and I told him it was a feature. It was not a feature.
- **Fleet sync reliability** — reconnect backoff was not being respected after the first failed handshake. Devices would hammer the sync endpoint at ~200 req/s until manually restarted. This was bad. Jakub found it in prod on June 29, I've been fixing it since then. The exponential backoff now actually applies. Max retry interval capped at 90s (was 30s, wasn't enough for spotty hotel wifi apparently — see that email thread from the Antwerp workshop tour).
- Minor: `fleet/device_list.go` was sorting by `last_seen_unix` as a string instead of int64. Lexicographic sort of Unix timestamps. Absolutely incredible. How long has this been in here.

### Changed

- Humidity sensor polling interval now configurable per-device (default still 250ms). Requested in #DDK-1178, took way too long to get to, lo siento Valentijn.
- Tuning confidence score now shown in the sidebar even when < 0.4 instead of hiding. Users were confused when nothing showed up. Makes sense in retrospect.

### Known Issues

- Fleet sync still occasionally misreports firmware version on first connect. I cannot reproduce this consistently. Leaving it for 2.7.2 unless someone gives me reliable steps. (#DDK-1188 — open since May, slowly losing my mind)
- Dark mode on the calibration modal still has that padding issue on Windows 11. Yes I know. CR-2291.

---

## [2.7.0] — 2026-06-12

### Added

- Multi-instrument fleet view with per-device humidity overlays
- New tuning prediction engine (`predictor/v2`) — uses 32-sample history vs old 8-sample. Much more stable in rooms with HVAC cycling. Hat tip to the paper Søren linked in Slack.
- Alert threshold profiles (save/load from JSON). The format will probably change in 2.8, heads up.
- Basic REST API for fleet telemetry pull (no push yet, that's 2.8 or 2.9 depending on how the summer goes)

### Fixed

- Crash on startup if `config.yaml` was missing the `fleet` key (it's optional, we should not be panicking)
- Log rotation was not happening. Logs were just… growing. Forever. (#DDK-1143)

### Changed

- Dropped Go 1.20 support. We're on 1.22 now. If you're still on 1.20 somehow, please update.
- `DiapasonClient.Connect()` now returns a typed error instead of a generic string. Breaking change, sorry, should have put this in a minor bump — was too deep when I realized.

---

## [2.6.3] — 2026-04-02

### Fixed

- Tempo-compensation for tuning snapshots was using wall clock instead of monotonic. Caused bizarre artifacts when the laptop slept mid-session (#DDK-1099)
- Startup race condition on Windows (mutex was initialized too late). Big thanks to whoever reported this anonymously on the forum, I wish I knew who you were so I could buy you a coffee

---

## [2.6.2] — 2026-03-14

### Fixed

- nothing worked after the refactor, this release was a mistake, the next one fixed it
- (seriously though: fixed nil pointer in `sync/coordinator.go` that crashed fleet mode immediately on launch. My fault entirely.)

---

## [2.6.1] — 2026-03-14

> ⚠️ do not use this release. yanked. 2.6.2 is the fix.

---

## [2.6.0] — 2026-02-28

### Added

- Humidity alert system (beta) — thresholds configurable in Settings > Alerts. Defaults are conservative for now, will tune in 2.7.x based on field data
- Offline mode: DiapasonDesk now caches the last known fleet state locally and operates read-only when sync endpoint is unreachable
- Export calibration history to CSV (finally, asked for constantly, done now)

### Changed

- UI refresh — same layout, new fonts, sidebar slightly narrower by default
- Minimum macOS version bumped to 13 (Ventura). Sorry Catalina users. I know.

### Removed

- Legacy `.ddesk` project format (deprecated since v2.2). If you still have `.ddesk` files, v2.5.x can convert them. After that you're on your own.

---

## [2.5.2] — 2026-01-09

### Fixed

- Fleet list not refreshing after adding a device unless you closed and reopened the panel (#DDK-1044 — seriously Fatima said this was reported in October, how did I miss this)
- Temperature unit preference was reset on every app restart (the pref key was misspelled in constants. `TEMPRATURE`. Beautiful.)

---

## [2.5.1] — 2025-12-22

### Fixed

- patch release, just a signing cert renewal. Nothing changed. Merry christmas I guess.

---

## [2.5.0] — 2025-12-01

### Added

- Initial fleet management support (beta)
- Per-instrument calibration profiles
- Tuning prediction v1 (rolling average, 8-sample window)

### Notes

This is the one that introduced the bug fixed in 2.7.1. I didn't know that yet. Past-me was confident. Past-me was wrong.