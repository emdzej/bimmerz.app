# MS43 Wiki

> The Siemens MS43 engine ECU (BMW M54), documented.

A reference for the **Siemens MS43 DME** found in the E46, E39, E53 and E85 with the M54 engine: how the
512 KB flash is laid out, how it is checksummed, what every map does, and how to talk to the ECU. Each
statement is tagged **[verified]** or **[inferred]**, so you can tell a measurement from a hypothesis.

## What is in it

- **Memory map**: boot, program, calibration and adaptation regions, ECU-bus versus file addresses, ident fields.
- **Checksums**: every checksum the boot and program code verify, with a verify-and-fix tool.
- **Map catalogue**: every table, curve and constant in the community `430069` XDF, grouped by category.
- **XDF coverage**: the program disassembled with a purpose-built C166 disassembler and checked against the
  XDF: what the code reads but the XDF does not define, and the other way round.
- **DS2 and fault codes**: the job table, status blocks and fault codes from the production SGBD.
- **Hardware and pinout**: the C167 board, connectors and pins.
- **Tuning**: the community XDFs and patchlist, and reading and writing with [NFSX](../nfsx/).

## Links

- [Open the wiki](https://ms43-wiki.bimmerz.app)
- [GitHub](https://github.com/emdzej/ms43-wiki)
- [MS43-EMU](../ms43-emu/): runs the firmware this wiki describes, in a browser.
- [MS42 wiki](../ms42-wiki/) · [BMS46 wiki](../bms46-wiki/)

Not affiliated with BMW or Siemens. No firmware images are included.
