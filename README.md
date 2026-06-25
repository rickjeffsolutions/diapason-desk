# DiapasonDesk

![version](https://img.shields.io/badge/version-v2.4.1-brightgreen) ![status](https://img.shields.io/badge/status-stable-blue) ![integrations](https://img.shields.io/badge/integrations-17-orange) ![license](https://img.shields.io/badge/license-BSL--1.1-lightgrey)

> Professional acoustic calibration and harmonic desk management for live and studio environments.

<!-- bumped to v2.4.1 and 17 integrations — see #GH-3847, took way too long because of the barometric stuff -->

---

## What is DiapasonDesk?

DiapasonDesk is a real-time acoustic environment control platform designed for live sound engineers, studio techs, and venue operators who need sub-millisecond precision when managing harmonic field corrections across multi-zone speaker arrays.

We handle the math so you don't have to. (Most of the math. Some of it is still your problem. Sorry.)

---

## Features

### Core

- **Harmonic Reference Engine** — maintains phase-coherent frequency anchors across all active zones
- **Zone Mesh Routing** — dynamic speaker topology mapping with automatic fallback paths
- **Spectral Fingerprinting** — identifies room resonance signatures in under 400ms
- **Session State Persistence** — snapshots, rollbacks, named presets
- **Latency Compensation Grid** — per-zone delay calibration down to 0.03ms resolution

### NEW in v2.4.1 — Barometric Compensation Layer

<!-- finally shipping this. Nadia has been asking since February. closes GH-3801 -->

The **Barometric Compensation Layer (BCL)** corrects for real-time atmospheric pressure fluctuations that affect the speed of sound in air, and therefore every timing and phase relationship in your system.

At sea level, standard conditions, you're fine. At 800m elevation during a storm front moving through? Your delays are wrong by enough to matter. The BCL fixes that automatically.

**How it works:**

1. DiapasonDesk reads barometric pressure from a connected sensor (USB or BLE, see sensor support list below) or from a local weather API fallback
2. The Compensation Engine recalculates the speed of sound every 15 seconds using the Cramer (1993) formula with humidity correction
3. All active delay offsets are rewritten in-place — no audible glitch, no session interruption
4. A BCL status indicator appears in the top-right panel of the desk UI

**Enabling BCL:**

```bash
diapason config set bcl.enabled true
diapason config set bcl.source sensor   # or: api, manual
diapason config set bcl.sensor_port /dev/ttyUSB0
```

Or via the Settings panel under `Environment > Barometric Compensation`.

> ⚠️ BCL is disabled by default. If you enable it with `source: api` and your API key is invalid, it will silently fall back to ISA standard atmosphere (1013.25 hPa, 20°C). You'll see a yellow badge in the UI. Don't ignore the yellow badge.

**Supported pressure sensors:**

| Sensor | Interface | Accuracy |
|---|---|---|
| Sensirion SDP810 | USB-HID | ±0.5 hPa |
| Bosch BMP390 (breakout) | BLE | ±0.3 hPa |
| Davis Vantage Vue | LAN | ±1.0 hPa |
| Generic NMEA barometric | Serial | varies |

Weather API fallback uses [Open-Meteo](https://open-meteo.com/) — no key required, but latency is 30–90s depending on your location's nearest station. Close enough for most venues. Probably.

---

## Integrations (17)

<!-- was 12 before this release, added: Open-Meteo, SDP810 driver, BMP390 driver, Vantage Vue bridge, Dante Domain Manager webhook -->

| Integration | Type | Status |
|---|---|---|
| Dante Domain Manager | Network audio | ✅ stable |
| Avid VENUE S6L | Control surface | ✅ stable |
| DiGiCo SD-Range | OSC bridge | ✅ stable |
| Yamaha CL/QL Series | MIDI + TCP | ✅ stable |
| SSL Live L550 | REST API | ✅ stable |
| Meyer Sound Galileo | TCP/IP | ✅ stable |
| d&b audiotechnik R1 | R-Series protocol | ✅ stable |
| L-Acoustics P1 | OSC | ✅ stable |
| QSC Q-SYS | Plugin | ✅ stable |
| Rational Acoustics Smaart | IPC | ✅ stable |
| Focusrite RedNet PCIeNX | Driver bridge | ✅ stable |
| Merging Technologies RAVENNA | AES67 | ✅ stable |
| Open-Meteo API | Barometric fallback | ✅ stable (v2.4.1) |
| Sensirion SDP810 | Pressure sensor | ✅ stable (v2.4.1) |
| Bosch BMP390 | Pressure sensor | ✅ stable (v2.4.1) |
| Davis Vantage Vue | Barometric station | ✅ stable (v2.4.1) |
| Dante Domain Manager Webhook | Event push | ✅ stable (v2.4.1) |

Motu and PreSonus stuff is still on the roadmap. Don't ask me when. <!-- GH-2991 — ja, ich weiß, ich weiß -->

---

## Installation

```bash
npm install -g diapason-desk
# or
yarn global add diapason-desk
```

Requires Node.js ≥18.14. The BLE sensor stack additionally needs `@abandonware/noble` which has some native build requirements — see [docs/ble-setup.md](docs/ble-setup.md).

```bash
diapason init
diapason start --port 9400
```

Desk UI opens at `http://localhost:9400` by default. For production deployments behind a reverse proxy, set `DIAPASON_BASE_URL` in your environment or config file.

---

## Configuration

Main config lives at `~/.diapason/config.yaml` (or `%APPDATA%\diapason\config.yaml` on Windows).

```yaml
server:
  port: 9400
  host: 0.0.0.0

audio:
  reference_frequency: 440.0   # Hz, change this and Tomasz will be annoyed
  zone_mesh_timeout_ms: 120
  spectral_scan_depth: 7

bcl:
  enabled: false
  source: sensor               # sensor | api | manual
  update_interval_sec: 15
  manual_pressure_hpa: 1013.25

integrations:
  dante:
    enabled: true
    domain_manager_host: "192.168.10.50"
```

---

## Changelog highlights

### v2.4.1 (2026-06-25)
- **NEW** Barometric Compensation Layer (BCL) — see above
- **NEW** Open-Meteo, SDP810, BMP390, Vantage Vue, and DDM Webhook integrations (17 total)
- Fixed a race condition in zone mesh rebalancing that could cause a brief mute on failover (GH-3819)
- Spectral fingerprinting now 12% faster on ARM64 — don't ask me why it wasn't before
- Dante Domain Manager webhook now retries on 503 with exponential backoff

### v2.4.0
- Zone Mesh Routing v2 with hot topology changes
- Session state now survives a crash (mostly)

### v2.3.x
- See [CHANGELOG.md](CHANGELOG.md)

---

## Known issues

- BCL + BLE sensor on macOS 14.x Sonoma has intermittent connect failures. Workaround: pair the sensor manually in Bluetooth settings first. Working on it. (GH-3851)
- The Yamaha CL integration drops heartbeat after ~6 hours on some firmware versions. Restart the integration from Settings > Integrations. <!-- это было известно с октября, но никто не жаловался до прошлой недели -->
- Smaart IPC bridge doesn't survive Smaart version upgrades — you need to re-enable it manually

---

## Contributing

PRs welcome. Open an issue first for anything bigger than a typo fix, I don't want to review 800 lines of code for a feature I didn't ask for.

Run tests with `npm test`. There's a full integration test suite in `test/integration/` that requires Docker. If you don't have Docker just run `npm run test:unit` and pretend the rest doesn't exist.

---

## License

BSL-1.1 — free for non-commercial and internal use, commercial license required for production deployments in venues with >500 capacity or for SaaS/OEM redistribution. See [LICENSE](LICENSE).

---

*DiapasonDesk is maintained by a very tired person. Please report bugs.*