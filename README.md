# CanSat Ground Control Station (GCS)

Browser-based ground control station for the **IN-SPACe CanSat & Model Rocketry 2026** (India Space Week). Pure **HTML / CSS / vanilla JavaScript** — no build step, no framework, no bundler.

It reads live CanSat telemetry (Web Serial or an optional WebSocket bridge), validates it, and drives real-time graphs, a GPS map, a 3D attitude view, a live camera feed, mission commands, a 4-digit fault system, and CSV/PNG export.

![How telemetry flows](assets/flow.svg)

## Quick start (no hardware, ~30 seconds)

> Web Serial and the camera (`getUserMedia`) need a **secure context**. Serve over `http://localhost` — opening `index.html` as `file://` will not work.

```bash
# from the project root
py -m http.server 8000        # Windows (or: python -m http.server 8000 / npx serve .)
```

Open **http://localhost:8000** in **Chrome or Edge** (Web Serial is not supported in Firefox/Safari; use the WebSocket bridge below).

1. Click **▶ Simulate Telemetry** — a full synthetic flight (PAD → ASCENT → APOGEE → DESCENT → LANDING → RECOVERY) streams at 5 Hz.
2. Pick a scenario (`nominal`, `fastdescent`, `gpsloss`, `sepfail`) or click **Inject Fault** (forces error code `1111`).
3. Click **Export CSV** / **Export Graphs** to save deliverables.

## How it works

**One entry point, one event.** `js/parser.js` is the only module that understands the wire format. Every input feeds the same function, and every panel listens to the same event:

- **Inputs →** `serial.js` (Web Serial), `websocket.js` (bridge), or the built-in simulator in `controls.js` all call `dispatchTelemetry(rawLine)`.
- **Parser →** `parser.js` gates on `window.GCS.streaming` (Start/Stop), validates the XOR checksum, parses 18 fields, derives descent rate + the 4-digit error code, then dispatches `CustomEvent('telemetry')` on `document`.
- **Outputs →** `charts.js`, `map.js`, `orientation.js`, `error-codes.js`, `mission.js`, `data-manager.js` subscribe independently (no panel calls another). `video.js` is separate (camera only).
- **Uplink →** command buttons call `sendCommand()` (`serial.js`, falls back to WebSocket) and write `CMD\n`; firmware replies with `# ACK ...` / `# PONG` (comment lines are ignored by the parser).

Script load order is fixed in `index.html`: `parser → serial → websocket → charts → map → orientation → video → error-codes → mission → data-manager → controls`. The full integration contract (field order, DOM ids, globals) is in [`CONTRACT.md`](CONTRACT.md).

## Telemetry packet (18 fields)

```text
$CSAT,seq,alt,temp,press,lat,lon,gpsAlt,gpsFix,ax,ay,az,gx,gy,gz,batV,state,sep,chute*XX
```

- `*XX` — XOR checksum (hex) over everything between `$` and `*`.
- `state` — `0 PAD · 1 ASCENT · 2 APOGEE · 3 DESCENT · 4 LANDING · 5 RECOVERY`.
- `sep` / `chute` — payload-separation / emergency-parachute status (`0/1`).
- Example: `$CSAT,42,312.5,24.8,980.3,13.082700,80.270700,318.0,1,0.020,-0.010,1.000,0.10,-0.20,0.00,3.82,2,1,0*XX`

### 4-digit error code (derived by the GCS, not sent on the wire)

| Digit | Fault | Becomes `1` when |
|---|---|---|
| d1 | Descent rate | `state == 3` (DESCENT) and rate not in **8–10 m/s** (only when a valid rate sample exists) |
| d2 | GPS | `gpsFix == 0` |
| d3 | Payload separation | `state >= 3` and payload not separated |
| d4 | Emergency parachute | parachute deployed |

`0000` = nominal. The code is computed in `parser.js` (not transmitted) so the fault logic stays testable in the browser.

## Connect real hardware

1. Flash the CanSat (see [Firmware](#firmware)).
2. Serve over localhost and open in Chrome/Edge.
3. Click **Connect Serial**, pick the CanSat COM port, baud **115200**.
4. Click **Start** to open the streaming gate (Connect only opens the link). **Stop** freezes the display; buffers are kept.

## WebSocket bridge (optional fallback)

For browsers without Web Serial (Firefox/Safari) or a remote radio. The bridge is a **dumb, lossless pipe** — the browser still does all decoding.

```bash
pip install pyserial websockets
py server/bridge.py --list                       # discover ports
py server/bridge.py --port COM5 --baud 115200    # ws://localhost:8765
```

Then click **Connect WebSocket** in the GCS and accept `ws://localhost:8765`.

## Firmware

Two sketches under `arduino/` (both 5 Hz, 115200 baud, same packet/command set):

- **`cansat_firmware/`** — real flight firmware (BMP280 baro, MPU-6050 IMU, TinyGPS++, two servos for separation/parachute). Wiring/libs: `arduino/cansat_firmware/README.txt`.
- **`cansat_simulator/`** — no-sensor flight simulator for any Arduino; emits the exact 18-field format for end-to-end demo over real serial.

Uplink commands (ACKed with `# ACK <cmd>`): `SEP`, `CHUTE`, `REDUND`, `ARM`, `ABORT`, `PING` (`# PONG`), `TIME,<epoch>`.

## Sample data

`data/generate_samples.py` mirrors `parser.js` (checksum + error-code logic) and acts as a cross-language contract check:

```bash
py data/generate_samples.py
```

Generates `data/sample_telemetry_log.txt`, `data/sample_session.csv` (nominal) and `data/sample_telemetry_fault_log.txt`, `data/sample_session_fault.csv` (fault demo, exercises d1/d2/d3). CSV columns match Export CSV: `timestamp_ms, seq, altitude_m, temp_c, pressure_hpa, lat, lon, gps_alt_m, gps_fix, ax_g, ay_g, az_g, gx_dps, gy_dps, gz_dps, battery_v, mission_state, payload_sep, parachute, descent_rate_mps, error_code`.

## Project layout

| Path | Purpose |
|---|---|
| `index.html`, `css/style.css`, `js/` | GCS app (UI + parser/serial/ws/charts/map/orientation/video/error/mission/data/controls) |
| `CONTRACT.md` | Integration contract (wire format, event shape, DOM ids, globals) |
| `arduino/` | Real firmware + no-sensor simulator |
| `server/bridge.py` | Optional serial↔WebSocket bridge |
| `data/` | Sample generator + sample logs/CSVs |
| `docs/` | `ARCHITECTURE.md`, `architecture.mmd/.png` (detailed design) |

## Browser support

| Feature | Chrome | Edge | Firefox | Safari |
|---|:---:|:---:|:---:|:---:|
| Web Serial | ✅ | ✅ | ❌* | ❌* |
| Camera / snapshot | ✅ | ✅ | ✅ | ✅ |
| Everything else | ✅ | ✅ | ✅ | ✅ |

\* Use the WebSocket bridge for serial on Firefox/Safari. Always serve over `http://localhost`.
