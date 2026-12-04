# MS42 Wiki

> The Siemens MS42 engine ECU (BMW M52TU), documented.

A reference for the **Siemens MS42 DME** in the E46, E39, E36/Z3 and E38 with the M52TU engine. Same approach
as the MS43 wiki: every finding is tagged **[verified]** or **[inferred]**.

## What is in it

- **Memory map** of the 512 KB flash: boot, program, calibration and adaptation regions.
- **Checksums** with a verify-and-fix tool.
- **Map catalogue** built from the community `0110C6` XDF, grouped by category.
- **XDF coverage**: the program checked against the XDF with a C166 disassembler.
- **DS2 protocol and fault codes** from the production SGBD.
- **Hardware, pinout and flashing**, with the community XDFs and patchlist.

## Links

- [Open the wiki](https://ms42-wiki.bimmerz.app)
- [GitHub](https://github.com/emdzej/ms42-wiki)
- [NFSX](../nfsx/): read and flash an MS42 over K-line or in C167 bootmode.
- [MS43 wiki](../ms43-wiki/) · [BMS46 wiki](../bms46-wiki/)

The XDFs shipped with the wiki are by the MS4x Dev Team (GPL-3.0) and keep their own licence. Not affiliated
with BMW or Siemens. No firmware images are included.
