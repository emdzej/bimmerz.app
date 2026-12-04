# BMS46 Wiki

> The BMW BMS46 engine ECU (M43TU), documented.

A reference for the **BMS46 DME**, as used in the E46 316i and 318i with the M43TU engine: a smaller 256 KB
flash and a different map structure from the MS4x family.

## What is in it

- **Memory map**: boot, NV, calibration and program regions of the 256 KB flash, field by field, each tagged
  verified or inferred.
- **239 maps**: every map struct with its ROM and 32 KB-partial address, axes, output and physical scaling.
- **Checksums**: the CRC-16/ARC descriptor scheme recovered from the boot code, with a verify-and-fix tool.
- **Pinout and DS2 protocol**.
- **TunerPro XDFs**, generated for the full and the 32 KB partial images.

Built on the map and variable definitions by **Bartek0x00** and the DS2 ROM reader by **XeTK**; read support
lives in [NFSX](../nfsx/).

## Links

- [Open the wiki](https://bms46-wiki.bimmerz.app)
- [GitHub](https://github.com/emdzej/bms46-wiki)
- [MS43 wiki](../ms43-wiki/) · [MS42 wiki](../ms42-wiki/)

Not affiliated with BMW. No firmware images are included.
