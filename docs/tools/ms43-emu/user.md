# MS43-EMU: user guide

## Booting

1. Open [ms43-emu.bimmerz.app](https://ms43-emu.bimmerz.app).
2. Drop a **base image**: a full 512 KB MS43 flash dump.
3. Optionally drop a **calibration**: either a 64 KB dump of the calibration region
   (file offsets `0x70000`-`0x7FFFF`) or a full image whose calibration is taken. It replaces the
   calibration inside the base image.
4. Tick **Apply the community immobiliser bypass** unless you are testing the EWS itself. Without it the
   firmware keeps injection and ignition off. It is applied to the in-memory copy only, with checksums
   fixed. Your file is not changed.
5. Press **Boot ECU**.

Everything happens in your browser. Nothing is uploaded.

## Driving the ECU

**Start engine** cranks at 250 rpm for 1.5 s and then settles at 800 rpm. **Stop** sets the speed to zero.
**Reset ECU** is a power-on reset, **Pause** freezes virtual time, and the **speed** selector slows the
emulation to 0.5×, 0.25× or 0.1× (or speeds it up) so fast events become readable.

The **Inputs** column holds the sliders and switches. Values are in engineering units (°C, kg/h, %, V);
the emulator converts them to what the ECU pin sees. Some inputs are dimmed: they are not wired to a
peripheral model yet, so changing them does nothing. A ↺ button next to a value hands the signal back
to the plant model. The firmware filters sensor values, so a changed temperature takes a few seconds to
settle.

## Reading the outputs

- **Outputs**: injector and coil indicators, PWM duty and relay states.
- **Scope**: crank (60-2 wheel), cam, engine rotation (0-720°), the six injectors and the six coils. The
  window selector goes from 20 ms to 400 ms. Time is the ECU's virtual time, so edges are exact whatever
  the real-time ratio.
- **K-line (DS2)**: send **IDENT**, **Fault count**, **Read faults** or **Clear faults**, or type a frame
  (the checksum is added for you). Replies to IDENT and the fault reads are decoded: part and software
  numbers, then each fault with its text, flags (present, sporadic, emission relevant) and the
  environment values the ECU stored with it.

## Changing the calibration while it runs

**Load calibration...** in the toolbar replaces the calibration region of the running ECU. The sensor curves
are re-read at once. The firmware caches many calibration values in RAM at start-up, so **restart ECU**
(on by default) power-cycles it afterwards; untick it to see what the firmware does with a live change.
The new calibration is used as it is: its checksum is not fixed, and the ECU may reject a bad one.

## Connecting other things

The **Connect** section links the ECU to the outside world:

- **WebSocket**: your program runs a WebSocket server; the page connects to it and exposes every
  signal. Use it to drive the ECU from a script or test harness. Details in the
  [developer guide](./developer).
- **Serial K-line**: a real DS2 tester can talk to the emulated ECU through a USB serial or K-line adapter
  (Chrome or Edge on desktop; 9600 baud, 8E1).
- **Input script**: play a CSV of input changes against the ECU's clock, or record your slider moves
  into one and replay them exactly.

## Limits worth knowing

- It is an emulator, not a simulation of the engine: the crank and cam signals are generated from the
  speed you set, and nothing models combustion, so there is no feedback from the injectors to the air
  or lambda inputs.
- A few faults remain after a start, and some inputs are not modelled yet (see
  [status](./#status)).
- Treat it as a test bench for logic and tables, not as proof that a tune is safe in a car.
