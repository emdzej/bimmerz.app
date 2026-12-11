# Tools

Two products, the research behind them, BMW's aftersales documentation, and the single-purpose apps that came
before.

## Products

| Tool | What it's for |
|---|---|
| [**PROBE**](./probe/) | Diagnose, code, flash and tune from one browser tab: INPA scripts and EDIABAS jobs, FA/FSW/PSW coding, SP-Daten, direct DS2 and bootmode flashing, XDF map editing. |
| [**NAVX**](./navx/) | New firmware and maps for the MK4 navigation, an emulator for it, and car functions on the stock unit. |

## Research

| Tool | What it's for |
|---|---|
| [**MS43 wiki**](./ms43-wiki/) | The M54 engine ECU documented: memory map, checksums, maps, DS2, fault codes, pinout. |
| [**MS42 wiki**](./ms42-wiki/) | The same reference for the M52TU's Siemens MS42. |
| [**BMS46 wiki**](./bms46-wiki/) | The same for the M43TU's BMS46, with its 256 KB flash. |
| [**TV module wiki**](./tv-module-wiki/) | BMW's TV tuner modules, both generations: hardware, firmware, I-Bus commands, diagnostic jobs, flash access. |
| [**MS43-EMU**](./ms43-emu/) | Run the MS43 engine ECU's firmware in a browser: move the sensors, watch injectors, coils and DS2, swap calibrations live. |
| [**XBUSX**](./xbusx/) | Watch and interact with the I-Bus / K-Bus comfort messages — IKE, lights, radio, doors, steering wheel. |

## Aftersales

| Tool | What it's for |
|---|---|
| [**TISX**](./tisx/) | Read repair procedures and technical bulletins (BMW's Technical Information System, in a modern browser). |
| [**ETKX**](./etkx/) | Look up any part — diagrams, numbers, supersession history. |
| [**WDSX**](./wdsx/) | Read wiring diagrams. Trace a circuit, follow pin numbers, find connectors. |

## Legacy (frozen)

These came first and now live on inside PROBE. They stay online for now but get no more updates.

| Tool | What it was for | Now |
|---|---|---|
| [**EDIABASX**](./ediabasx/) | Fault codes and diagnostic jobs against your ECUs. | PROBE's EDIABAS engine |
| [**INPAX**](./inpax/) | BMW's diagnostic scripts: live data, ECU configuration, test procedures. | PROBE → Diagnose |
| [**NCSX**](./ncsx/) | Read and write ECU coding. | PROBE → Code |
| [**NFSX**](./nfsx/) | Flash ECU firmware: IPO-driven, direct DS2, C167 bootmode. CLI and browser. | PROBE → Flash, and the `probe` CLI |
| [**TUNEX**](./tunex/) | Edit ECU firmware with TunerPro `.xdf` definitions. | PROBE → Tune |

## Web app vs self-hosted

[PROBE](./probe/), [XBUSX](./xbusx/), [NAVX](./navx/) and [MS43-EMU](./ms43-emu/) run as live web apps. They
read the BMW data they need from your own disk through the browser (or from a folder you serve yourself), reach
the cable through Web Serial, and upload nothing.

The aftersales tools — [TISX](./tisx/), [ETKX](./etkx/) and [WDSX](./wdsx/) — need a one-time import that's too
heavy for a browser (InstallShield archives, Transbase migrations, RTF decompression), and they serve BMW's own
data. The hosted copies sit behind a sign-in; with your own install, clone the repo, run the importer and serve
the viewer yourself.

The [MS43](./ms43-wiki/), [MS42](./ms42-wiki/), [BMS46](./bms46-wiki/) and [TV module](./tv-module-wiki/) wikis are plain documentation sites
and need nothing installed. [MS43-EMU](./ms43-emu/) brings its own firmware image: pick a file you own and it
never leaves your machine.
