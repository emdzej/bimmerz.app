# TV Module Wiki

> BMW's TV tuner modules, documented.

A reference for the **TV tuner module** behind the board monitor, in two generations that share the case and the
I-Bus address and little else:

- **6 911 221, SW 11**: an Infineon C165 with 256 KB of flash, a TDA8376 video processor, a TEA6420 audio matrix
  and a MEGATEXT teletext / OSD chip.
- **6 945 298, SW 12**: a Micronas SDA 6000 with its own display generator and graphics accelerator, 1 MB of
  flash, 8 MB of SDRAM and a small RTOS.

## What is in it

- **Hardware**: the chips, the pins for the bootstrap loader, and the I-Bus transceiver that gets in its way.
- **Reading the flash**: through the bootstrap loader, or over the I-Bus with the module's own diagnostic job 06.
- **Firmware**: boot flow, memory map, interrupts and, on SW 12, the RTOS tasks.
- **I-Bus commands and diagnostic jobs**: what each module listens to and what it does with it.
- **Camera and audio source**: where the camera input is switched, the PAL / NTSC bit, and the audio-source
  request to the radio.
- **Patching**: free space, hook points, and which routes into the flash exist on each module.
- **Downloads**: both flash images and the disassembly listings, with checksums.

## Links

- [Open the wiki](https://tv-module-wiki.bimmerz.app)
- [GitHub](https://github.com/emdzej/tv-module-wiki)
- [XBUSX](../xbusx/): the I-Bus messages the module exchanges with the rest of the car.

Not affiliated with BMW.
