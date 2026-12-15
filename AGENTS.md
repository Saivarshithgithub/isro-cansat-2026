# AGENTS.md

## Project
- Static browser GCS (no build/bundler/framework): `index.html` + `css/style.css` + vanilla JS in `js/`. CDN deps: Leaflet, Chart.js, Three.js (see `index.html`).
- Also contains Arduino firmware/simulator (`arduino/`), optional Python serial↔WebSocket bridge (`server/bridge.py`), and sample-data generator (`data/generate_samples.py`).
- Source of truth for interfaces: `CONTRACT.md` (wire format, telemetry event shape, DOM id registry, globals, load order). Keep `CONTRACT.md`, `js/parser.js`, firmware/simulator, and `data/generate_samples.py` in sync when changing the packet or derived fields.

## Run / verify (no automated test/lint suite)
- Serve over localhost (Web Serial + camera require secure context; `file://` will not work):
  - `py -m http.server 8000` (or `python -m http.server 8000` / `npx serve .`) then open `http://localhost:8000` in Chrome/Edge.
- Manual smoke check: click `▶ Simulate Telemetry` (no hardware) and confirm charts/map/orientation/error-code/timer/CSV export behave; try scenario dropdown + `Inject Fault`.
- WebSocket fallback (Firefox/Safari or remote radio): `pip install pyserial websockets` then `py server/bridge.py --port COM5 --baud 115200` (discover ports with `--list`), connect GCS to `ws://localhost:8765`.
- Regenerate sample deliverables (mirrors parser contract/checksum/error-code logic): `py data/generate_samples.py` (writes `data/sample_*.txt`/`.csv`).

## Architecture invariants (read before editing)
- **One entry point, one event:** `js/parser.js` is the only decoder/validator/deriver. All inputs (`js/serial.js`, `js/websocket.js`, `js/controls.js` simulator) must call `dispatchTelemetry(rawLine)`. On success parser dispatches `CustomEvent('telemetry', {detail})` on `document`; consumers (`charts/map/orientation/error-codes/mission/data-manager`) subscribe independently and must not call each other. `js/video.js` is independent (camera), not on the telemetry bus.
- **Script load order is intentional** (`index.html`): `parser → serial → websocket → charts → map → orientation → video → error-codes → mission → data-manager → controls`. Parser defines the contract; controls wires UI last.
- **Streaming gate:** `window.GCS.streaming` (default false). Connecting a link does NOT start rendering; Start/Stop controls it. `dispatchTelemetry()` returns early when not streaming. Simulator starts streaming itself.
- **Wire format:** `$CSAT,seq,alt,temp,press,lat,lon,gpsAlt,gpsFix,ax,ay,az,gx,gy,gz,batV,state,sep,chute*XX` (18 data fields). `*XX` is XOR checksum over body between `$` and `*` (uppercase hex). Parser ignores `#` comment/ACK lines and tolerates extra trailing tokens.
- **Derived in GCS (never on wire):** `descentRate` = `(prevAlt-alt)/dt` only when `0.05s < dt < 2s` (`rateValid`); 4-digit `errorCode` = `[d1 descent-rate fault (DESCENT only, rateValid, outside 8–10 m/s), d2 no GPS fix, d3 not separated when state>=3, d4 parachute deployed]`. Preserve these phase/rate-valid guards to avoid false faults.
- **Uplink:** `sendCommand(cmd)` (`serial.js`, falls back to `wsSend()` in `websocket.js`) writes `cmd + '\n'`. Firmware responds with `# ACK <cmd>` / `# PONG` (ignored by parser). Confirm destructive commands (`CHUTE`/`ABORT`) in UI.

## Firmware / embedded notes
- Real firmware: `arduino/cansat_firmware/cansat_firmware.ino` (BMP280, MPU-6050, TinyGPS++, 2 servos; 5 Hz, 115200). Simulator: `arduino/cansat_simulator/cansat_simulator.ino` (same wire format/commands, no sensors).
- AVR `snprintf` may not support `%f`; firmware uses `dtostrf` for numeric fields. Keep checksum uppercase and field order/count identical to `CONTRACT.md`/parser.
- `server/bridge.py` is a dumb lossless serial↔WebSocket pipe; do not duplicate packet parsing there.

## Docs/layout pointers
- `README.md` = operator/developer overview; `docs/ARCHITECTURE.md` (+ `architecture.mmd`/`.png`) = design; `assets/flow.svg` = animated flow referenced by README.
- `.cursor/agents/readme-animator.md` exists for README diagram updates (edit only `README.md` and `assets/` per that agent's rules when using it).
