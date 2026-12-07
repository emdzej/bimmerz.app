# MS43-EMU: developer guide

TypeScript monorepo under the [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), with a [commercial licence](https://github.com/emdzej/ms43-emu/blob/main/COMMERCIAL.md) for uses it doesn't fit: [github.com/emdzej/ms43-emu](https://github.com/emdzej/ms43-emu).

| Package | What it is |
|---|---|
| `@ms43-emu/core` | C167 CPU, bus, peripherals, signal hub, protocol and session code. No Node or browser APIs |
| `@ms43-emu/ws-server` | Node WebSocket server around a signal hub |
| `@ms43-emu/cli` | `info`, `run` (headless) and `serve` (real-time ECU + WebSocket) |
| `@ms43-emu/web` | The Svelte 5 app. The emulation runs in a Web Worker |

## Signals

Every input and output is a named signal with a unit, a range and a `bound` flag (whether a peripheral
model really uses it).

**Inputs** (engineering units): `engine_rpm`, `cam_phase_deg`, `battery_v`, `terminal15`, `coolant_temp_c`,
`intake_temp_c`, `airflow_kgh`, `throttle_pct`, `pedal_pct`, `lambda_pre_b1_v` ... `lambda_post_b2_v`,
`brake_switch`, `brake_test_switch`. ADC voltages are derived through the sensor curves of the loaded image.

**Outputs**: `inj_1`..`inj_6` (1 = open, pins `P2.0`-`P2.5`, active low), `ign_1`..`ign_6` (1 = dwell, falling edge =
spark, `P2.6`-`P2.11`), `idle_valve` and `pwm_0`..`pwm_3`, relays, raw `pin.*`, and the observation signals
`crank_signal`, `cam_signal` and `crank_angle_deg`. K-line bytes use `kline_rx` / `kline_tx`.
Every change carries a virtual-time stamp in microseconds.

## WebSocket protocol (v1, JSON)

Client to server: `set {id,value}`, `release {id}`, `subscribe {ids|"*", events?, minIntervalMs?}`,
`kline {data: hex}`, `control {cmd: pause|resume|reset}`. Server to client: `hello` (all signals and current
values), `update` (coalesced), `events` (every change, timestamped), `kline`, `error`, `ack`.

Two ways to attach:

```bash
# the CLI is the ECU, your program is the client (binds to 127.0.0.1)
PATCHES=immo-bypass MS43_IMAGE=/path/to/430069.bin pnpm --filter @ms43-emu/cli start serve 8765
```

or, from the web app, **Connect**: your program runs the WebSocket *server* and the page connects to it and
speaks the ECU side of the same protocol. Browsers only allow `ws://` from the https page to `localhost`;
other hosts need `wss://`.

## Library

```ts
import { Machine, Ms43Image, bindInputs, PATCHES, applyPatch } from "@ms43-emu/core";

const m = new Machine(new Ms43Image(applyPatch(bytes, PATCHES["immo-bypass"]!)));
const inputs = bindInputs(m);            // hub signals -> ADC pins and switches
m.hub.set("terminal15", 1, "ext");
m.hub.set("engine_rpm", 800, "ext");
m.hub.onChange((e) => { if (e.id.startsWith("inj_")) console.log(e.t, e.id, e.value); });
m.runFor(2_000_000);                      // 2 s of virtual time
m.image.loadCalibration(newCal);          // swap calibration live
inputs.reload();                          // re-read the sensor curves
```

`runFor` advances virtual time only; the host paces it against the wall clock.

## How it is built

- The CPU interprets the full C167 instruction set against a bus that maps flash from the image (read live,
  so a calibration swap is visible at once).
- The firmware's scheduler runs from a PWM-driven 5 ms task and an event-flag dispatcher, so the PWM module
  is modelled, not faked. Missing it was what kept the injectors off in early builds.
- The supervision module is modelled as the SPI master the firmware expects. The crank generator produces a
  60-2 wheel from `engine_rpm` and `cam_phase_deg` on CAPCOM channels.
- Findings are tagged **[verified]** or **[inferred]** in the repo's `DESIGN.md`.

## Tests

The firmware is the oracle: end-to-end tests drive inputs and read results back over DS2 and the signal hub.
They need `MS43_IMAGE=<stock 430069 image>` and are skipped without it. No firmware is ever committed.

```bash
pnpm install && pnpm build
MS43_IMAGE=/path/to/430069.bin pnpm test
```

## Known gaps

Fault 100 (control unit) and faults 83 and 244 (crank signal, segment time) remain after a start; fault 115 is
expected until a throttle adaption. A/C and clutch switches, the VANOS exhaust cam inputs and the function of PWM
channels 0 and 1 are not mapped yet.
