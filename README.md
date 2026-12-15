# CanSat Ground Control Software (GCS)

Browser-based ground control station for the **IN-SPACe CanSat & Model Rocketry
2026** competition (India Space Week). Pure HTML / CSS / vanilla JavaScript — no
build step, no framework, no bundler. It reads live telemetry from the CanSat
over the **Web Serial API** (or an optional WebSocket bridge), decodes it, and
drives real-time graphs, a GPS map, a 3D attitude cube, a live camera feed, a
mission-command console, an automatic 4-digit fault system, and CSV/PNG export.

---

## 1. Quick start (30 seconds, no hardware)

Web Serial and the camera (`getUserMedia`) only work from a **secure context**,
so you must serve the folder over `http://localhost` — opening `index.html`
as a `file://` URL will **not** work.

```bash
# from the project root:
py -m http.server 8000        # Windows (python launcher)
# or:  python -m http.server 8000
# or:  npx serve .
```

Then open **http://localhost:8000** in **Google Chrome or Microsoft Edge**
(Web Serial is not available in Firefox/Safari).

To see it run with zero hardware:

1. Click **▶ Simulate Telemetry** (top bar). A full synthetic flight
   (pad → ascent → apogee → descent → landing) streams at 5 Hz.
2. Pick a scenario from the dropdown (`nominal`, `fastdescent`, `gpsloss`,
   `sepfail`) then Simulate, or click **Inject Fault** to force the error
   code to `1111`.
3. Click **Export CSV** / **Export Graphs** to produce deliverable files.

> Browser too old / on Firefox? Use the **WebSocket bridge** instead — see §5.

---

## 2. Connecting real hardware

1. Flash the CanSat (see §6).
2. Serve over localhost and open in Chrome/Edge (§1).
3. Click **Connect Serial**, choose the CanSat's COM port, baud **115200**.
4. Click **Start** to open the streaming gate — telemetry now flows to every
   panel. **Stop** freezes the display (buffers are retained).

---

## 3. Architecture

![Architecture diagram](docs/architecture.png)

> Full write-up in **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)** (with a
> GitHub-rendered Mermaid version of the diagram above).

Telemetry has **one entry point and one event**. `parser.js` is the only module
that understands the wire format; every other module is a pure consumer that
listens for the `telemetry` CustomEvent on `document`. This keeps the wire
format in exactly one place. `video.js` is the exception that never joins that
bus: the camera uses `getUserMedia` on its own.

![Animated packet flow](assets/flow.svg)

The loop above is the happy path for one line. A ring marks the active step;
the blue dot is the downlink packet and the amber dot is an uplink command
(`sendCommand` in `serial.js`, falling back to `wsSend`).

```mermaid
flowchart LR
    subgraph airborne ["CanSat"]
        FW["cansat_firmware.ino<br/>BMP280, MPU-6050, GPS, servos"]
        SIMFW["cansat_simulator.ino<br/>same wire format, no sensors"]
    end
    FW --> LINE["$CSAT line, 5 Hz, 115200"]
    SIMFW --> LINE
    LINE --> PORT["PC serial port"]

    subgraph browser ["Browser GCS"]
        SERIAL["serial.js"]
        WS["websocket.js"]
        SIM["controls.js simulator"]
        PARSER["parser.js<br/>dispatchTelemetry"]
        BUS["CustomEvent telemetry"]
        CHARTS["charts.js"]
        MAP["map.js"]
        ORIENT["orientation.js"]
        ERR["error-codes.js"]
        MISSION["mission.js"]
        DATA["data-manager.js"]
        CTRL["controls.js<br/>Start / Stop / commands"]
    end

    PORT --> SERIAL
    PORT -->|"server/bridge.py"| WS
    SERIAL --> PARSER
    WS --> PARSER
    SIM --> PARSER
    PARSER --> BUS
    BUS --> CHARTS
    BUS --> MAP
    BUS --> ORIENT
    BUS --> ERR
    BUS --> MISSION
    BUS --> DATA
    CTRL -.->|"window.GCS.streaming"| PARSER
    CTRL -.->|"SEP CHUTE REDUND ARM ABORT PING TIME"| SERIAL
    CTRL -.-> WS
```

### What happens to one line

| Step | Code | Continues when | Stops when |
|------|------|----------------|------------|
| 1 | `cansat_firmware.ino` every 200 ms | Sensors are packed into `$CSAT,…*XX` (a failed barometer sends altitude, temperature and pressure as 0) | — |
| 2 | USB serial, or `server/bridge.py` | The line is copied unchanged | Bridge has no clients: the line is still read, just not delivered |
| 3 | `serial.js` read loop, `websocket.js` `onmessage`, or `controls.js` `simStep` | Each path calls `dispatchTelemetry(rawLine)` | Connect alone does nothing visible. **Start** must set `window.GCS.streaming` first. The in-GCS simulator calls `startStreaming()` itself |
| 4 | `parser.js` | `streaming` is true, the line does not start with `#`, it starts with `$CSAT`, the XOR checksum matches, and there are at least 19 comma tokens | Gate closed, firmware ACK (`# ACK` / `# PONG` / `# NAK`), bad checksum, or a short line. Those returns are silent to the panels |
| 5 | `parser.js` derive | Descent rate is `(prevAlt − alt) / dt` only when `0.05 s < dt < 2 s`. Error code is then four digits | Outside that `dt` window, `rateValid` is false and digit 1 stays `0` |
| 6 | `document` | `CustomEvent('telemetry', { detail })` | No second bus. Consumers do not call each other |
| 7 | Listeners | `charts.js`, `map.js` (plots only if `gpsFix`), `orientation.js`, `error-codes.js`, `mission.js`, `data-manager.js` | `video.js` is not a listener |

Uplink is the reverse pipe, not a telemetry packet. Command buttons in
`controls.js` call `sendCommand(cmd)`, which writes `cmd + '\n'` to the open
Web Serial port, or to the WebSocket if serial is not writable. Firmware
answers with `# ACK <cmd>` (`PING` answers `# PONG`). `parser.js` drops every
`#` line.

### Mission phases

Flight phase is a number **in the packet** (`state`, 0–5). `mission.js` only
displays it (`PAD` through `RECOVERY`) and runs the mission clock. The
transitions below are decided on the CanSat.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PAD
    PAD --> ASCENT: baro altitude greater than 10 m
    ASCENT --> APOGEE: altitude falls more than 5 m from the previous sample
    APOGEE --> DESCENT: deploy separation if still attached, then state = 3
    DESCENT --> LANDING: altitude below 20 m
    LANDING --> RECOVERY: altitude below 5 m and almost still
    RECOVERY --> [*]
```

| State | Id | Firmware (`updateMissionState`) | In-browser simulator (`simStep`) |
|-------|----|----------------------------------|-----------------------------------|
| PAD | 0 | Boot, or `ARM` | Holds until `t > 1 s`, then climbs at 28 m/s |
| ASCENT | 1 | Barometric altitude `> 10 m` | Until altitude `>= 380 m` |
| APOGEE | 2 | Altitude `< previous − 5 m` | One step: sets `sep` (stays 0 for `sepfail`) and picks descent speed |
| DESCENT | 3 | Same cycle as apogee, after auto-separate | Until altitude `< 15 m`. Nominal vertical speed −9 m/s; `fastdescent` uses −16 |
| LANDING | 4 | Altitude `< 20 m` | Speed −2 m/s until altitude `<= 0.5 m` |
| RECOVERY | 5 | Altitude `< 5 m` and `abs(alt − prevAlt) < 0.5`, or `ABORT` | Terminal. The simulator interval stops |

`ABORT` deploys the parachute and forces state 5 from whatever phase the
firmware is in. `ARM` returns to PAD, clears both actuator latches, and drives
both servos back to 0. `REDUND` fires separation and parachute together.
`SEP` and `CHUTE` each fire one servo. None of these commands are required for
the automatic apogee separation.

Simulator scenarios only change `simStep` (they are not firmware modes):

| Scenario | Effect |
|----------|--------|
| `nominal` | Separate at apogee, descend near 9 m/s |
| `fastdescent` | Descent speed −16 m/s, so digit 1 goes to 1 during DESCENT |
| `gpsloss` | `gpsFix` is 0 while sim time is between 6 s and 14 s |
| `sepfail` | `sep` stays 0, so digit 3 goes to 1 from DESCENT onward |
| Inject Fault | One packet: DESCENT, no separation, parachute on, no GPS, primed out-of-range descent rate, so the code is `1111` |

### 4-digit code, as the parser sets it

Digit 1 is armed only in DESCENT (`missionState === 3`) and only with a valid
rate outside **8–10 m/s**. Digit 2 is `1` whenever `gpsFix` is false, in every
phase. Digit 3 is `1` when `missionState >= 3` and the payload is still
attached. Digit 4 is `1` whenever the parachute flag is set. `0000` means none
of those conditions hold.

Consumers subscribe independently:

| Module            | Panel / job                                             |
|-------------------|--------------------------------------------------------|
| `charts.js`       | Scrolling altitude / pressure / temp / descent / battery graphs |
| `map.js`          | Leaflet GPS track + live marker                        |
| `orientation.js`  | Three.js 3D attitude cube (complementary filter)       |
| `video.js`        | Live camera feed + snapshot                            |
| `error-codes.js`  | 4-digit fault banner + event log                       |
| `mission.js`      | Mission state, timer, telemetry read-outs, link stats  |
| `data-manager.js` | Session buffer, CSV export, localStorage persistence   |
| `controls.js`     | Streaming gate, uplink commands, clock, **simulator**  |

Script **load order** is fixed (`index.html`): `parser → serial → websocket →
charts → map → orientation → video → error-codes → mission → data-manager →
controls`. The full integration contract (field order, DOM id registry, global
names) lives in **`CONTRACT.md`** — read that before changing any interface.

---

## 4. The telemetry packet (18 fields)

```
$CSAT,seq,alt,temp,press,lat,lon,gpsAlt,gpsFix,ax,ay,az,gx,gy,gz,batV,state,sep,chute*XX
```

* `*XX` — XOR checksum (hex) over everything between `$` and `*`.
* `state` — 0 PAD · 1 ASCENT · 2 APOGEE · 3 DESCENT · 4 LANDING · 5 RECOVERY.
* `sep` / `chute` — payload-separation / emergency-parachute status (0/1).

Example: `$CSAT,42,312.5,24.8,980.3,13.082700,80.270700,318.0,1,0.020,-0.010,1.000,0.10,-0.20,0.00,3.82,2,1,0*XX`

### 4-digit error code (derived by the GCS, never sent on the wire)

| Digit | Fault              | Set to 1 when …                                   |
|-------|--------------------|---------------------------------------------------|
| d1    | Descent rate       | `state==3` and descent rate ∉ **[8, 10] m/s**     |
| d2    | GPS                | GPS unavailable (`gpsFix==0`)                      |
| d3    | Payload separation | `state>=3` and payload not separated              |
| d4    | Emergency parachute| parachute deployed                                |

`0000` = all nominal. The firmware keeps the code **off the wire** on purpose —
the GCS computes it in `parser.js` so the fault logic is testable in the browser.

---

## 5. WebSocket mode (optional fallback)

For browsers without Web Serial (Firefox/Safari) or when the radio is on another
machine, a Python bridge relays serial ↔ browser. The bridge is a **dumb,
lossless pipe** — the browser's `parser.js` still does all decoding.

```bash
pip install pyserial websockets
py server/bridge.py --list                       # discover ports
py server/bridge.py --port COM5 --baud 115200    # start the bridge
```

Then in the GCS click **Connect WebSocket** and accept `ws://localhost:8765`.

---

## 6. Firmware

Two sketches under `arduino/`:

* **`cansat_firmware/`** — real flight firmware (BMP280 baro, MPU-6050 IMU,
  TinyGPS++, two servos for separation/parachute). 5 Hz, 115200 baud. Wiring and
  library list in `arduino/cansat_firmware/README.txt`.
* **`cansat_simulator/`** — hardware-free sketch that fabricates a full flight in
  the exact 18-field format. Upload to **any** Arduino (no sensors) to demo the
  GCS end-to-end over real serial. *(PDF Requirement 11.)*

Both accept the same uplink commands, each ACKed with `# ACK <cmd>`:
`SEP`, `CHUTE`, `REDUND`, `ARM`, `ABORT`, `PING` (→ `# PONG`), `TIME,<epoch>`.

---

## 7. Sample data & deliverables

`data/generate_samples.py` mirrors `parser.js` exactly (checksum + error-code
logic) and doubles as a cross-language contract check. Run:

```bash
py data/generate_samples.py
```

It writes:

| File                             | Contents                                              |
|----------------------------------|-------------------------------------------------------|
| `sample_telemetry_log.txt`       | Raw `$CSAT` lines, nominal flight                     |
| `sample_session.csv`             | 21-column parsed CSV (matches the Export CSV output)  |
| `sample_telemetry_fault_log.txt` | Raw lines, fault-injection demo                       |
| `sample_session_fault.csv`       | Fault CSV — exercises error digits d1/d2/d3           |

The CSV columns are:
`timestamp_ms, seq, altitude_m, temp_c, pressure_hpa, lat, lon, gps_alt_m,
gps_fix, ax_g, ay_g, az_g, gx_dps, gy_dps, gz_dps, battery_v, mission_state,
payload_sep, parachute, descent_rate_mps, error_code`.

---

## 8. Requirements checklist (PDF → files)

| # | Requirement                        | Where                                     |
|---|------------------------------------|-------------------------------------------|
| 1 | Serial communication / downlink    | `js/serial.js`, `js/websocket.js`         |
| 2 | Telemetry parsing + checksum       | `js/parser.js`                            |
| 3 | Real-time graphs                   | `js/charts.js` (Chart.js)                 |
| 4 | GPS tracking map                   | `js/map.js` (Leaflet + OSM)               |
| 5 | 4-digit error / fault system       | `js/parser.js` + `js/error-codes.js`      |
| 6 | 3D orientation view                | `js/orientation.js` (Three.js)            |
| 7 | Live video feed                    | `js/video.js` (`getUserMedia`)            |
| 8 | Mission control + uplink commands  | `js/mission.js`, `js/controls.js`         |
| 9 | Data logging + CSV/PNG export      | `js/data-manager.js`, `js/controls.js`    |
| 10| CanSat firmware                    | `arduino/cansat_firmware/`                |
| 11| Dummy-telemetry generator          | `arduino/cansat_simulator/` + in-GCS sim  |

---

## 9. Browser support

| Feature            | Chrome | Edge | Firefox | Safari |
|--------------------|:------:|:----:|:-------:|:------:|
| Web Serial         |   ✅   |  ✅  |   ❌ *  |  ❌ *  |
| Camera / snapshot  |   ✅   |  ✅  |   ✅    |  ✅    |
| Everything else    |   ✅   |  ✅  |   ✅    |  ✅    |

\* Use the WebSocket bridge (§5) for serial on Firefox/Safari.
Always serve over `http://localhost` — `file://` disables Web Serial and camera.
