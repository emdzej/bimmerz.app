# MS43-EMU

> The Siemens MS43 engine ECU, running in your browser. Real firmware, emulated sensors, observable outputs.

An emulator of the **Siemens MS43 DME** (BMW M54: E46 / E39 / E53 / E85). It runs the
ECU's own firmware on an emulated Infineon C167 and wraps it in a bench: sensors you can
move, injectors, coils and PWM outputs you can watch, and the K-line answering DS2 the way
the real unit does. Built for **testing tunes and patches without a car on the bench**.

## What it does

- **Boots the real firmware**: a complete C167 instruction set interpreter plus the peripherals
  the MS43 uses (timers, CAPCOM, PWM, ADC, serial ports, watchdog and the supervision module).
  No firmware routine is skipped or faked; the only patch is the optional immobiliser bypass.
- **Sensors in engineering units**: engine speed, cam phase, coolant and intake temperature,
  air flow, throttle, pedal, battery, brake switches, the four O2 sensors. The emulator turns
  them into the voltages and crank/cam edges the ECU would see, using the sensor curves from
  *your* image.
- **Outputs you can see**: six injectors, six coils (firing order 1-5-3-6-2-4), PWM channels
  and relays, on a scope together with the crank signal, cam signal and engine rotation.
- **DS2 on the K-line**: IDENT, fault memory and live data answered by the firmware itself,
  with the replies decoded in the console.
- **Base image and calibration**: pick any base image and, optionally, a separate calibration.
  The calibration can be swapped **while the ECU runs**.
- **Everything is a signal**: every input and output is a named signal that can also be driven
  and read from your own program over a WebSocket, from a CSV script, or through a real DS2
  tester on a serial adapter.

## How to use it

Open [**ms43-emu.bimmerz.app**](https://ms43-emu.bimmerz.app), drop your own 512 KB MS43 image on
the page and press **Boot ECU**. The image is read locally and never uploaded.

**No firmware is bundled.** The emulator needs an image you legally own. It was developed against
the stock `430069` (E46, M54B25, EU4).

## Status

Early (`0.1`). The stock 430069 firmware boots, answers DS2, decodes driven sensor inputs,
synchronises on the crank and cam signals, reports engine speed correctly, fires the coils and
injectors in order and runs the start-up sequence. Some faults remain after a start (control unit,
crank signal, segment time), and the A/C and clutch switches, VANOS cam inputs and a few PWM
channels are not modelled yet. The [developer guide](./developer) lists what is verified and what
is inferred.

## Links

- [Open the emulator](https://ms43-emu.bimmerz.app)
- [GitHub](https://github.com/emdzej/ms43-emu)
- [User guide](./user): boot, drive inputs, read outputs, swap calibration.
- [Developer guide](./developer): signals, WebSocket protocol, library, internals.
- [MS43 wiki](../ms43-wiki/): the memory map, checksums, maps, DS2 and pinout behind it.
