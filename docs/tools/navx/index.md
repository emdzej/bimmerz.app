# NAVX

> Tools for the BMW MK4 navigation computer — edit the software on the
> V32 CD, run it in an emulator, and add your own functions to the stock
> unit.

The MK4 is the DVD-era navigation computer in the boot of an E38, E39,
E46, E52 or E53. Its software lives on an update CD, and for twenty years
the only way to touch it was NavTweak and NavSpeak, two Windows tools from
2006. I wanted the same on any OS — and then I wanted more than colours.

So what does NAVX do? First — it reads and edits the V32 software: the
module pools, colour tables, icons and bitmaps, and the voice prompts.
Second — it runs that software in an emulator, in your browser, with a
working BMBT, an I-Bus and a car around it. Third — it builds an update CD
with new code inside, so the stock unit gains functions it never had: a
car screen with doors, windows, lights and central locking, a parking
distance view in reverse, and driving data the on-board computer doesn't
show. No extra box behind the dash.

![The car screen, drawn by the stock unit](/navx/car-controls.png)

Is it safe? The writers re-check every module before saving. The first car
disc still bricked a unit: one module's size wasn't a multiple of four, the
kernel crashed on every boot, and that takes a flash programmer to fix. Now
every disc boots on an emulated board first — BMW's own boot loader and
kernel, the emulator's "emulated board" — before it goes near a car. The stock CD
is the way back to stock software, as long as the unit still boots. If you
try it, let me know.

**The products** — the firmware and the maps have their own site:
[navx.bimmerz.app](https://navx.bimmerz.app). Both are coming soon, and
you can join the beta there.

## How to use it

**In your browser** — [tools.navx.bimmerz.app](https://tools.navx.bimmerz.app). Open
the V32 CD image (or a `navboot`) once, then use the **Tools** (colours,
images, modules, voices) or the **Emulator**. Everything stays on your
machine.

**On the command line** — the `navx` CLI does the same and more: themes,
voice export/import, building modules from C, and building the modified
update CD. See the [user guide](./user).

**The new firmware** — the car functions are in the user guide's
[Car functions](https://navx.bimmerz.app/guide/car); building a car disc
from the command line is in [Car functions: building a disc](./carbus).

**Build your own apps** — the NavX SDK compiles C into programs for the
unit, with the app interfaces, a UI library and the guidelines for the new
screens. The code isn't public yet; the documentation is, at
[sdk.navx.bimmerz.app](https://sdk.navx.bimmerz.app).

**A new look** — Modern, our own screens for the whole unit, operated
with the knob alone: see [Using Modern](https://navx.bimmerz.app/guide/modern).

**Diagnostics on the unit** — I'm working on INPA running on the nav
itself: BMW's diagnostic test procedures on the car's own screen, with
the knob, built on [INPAX](/tools/inpax/), my INPA
interpreter. INPA talks to the modules over the K-line, the car's
diagnosis line, not the I-Bus, so the unit needs a K-line cable to the
diagnostic socket. The INPA scripts come
from your own install, not from me. It opens on its own start screen with the cars a MK4 came in, and it's drawn in NavX's modern look. Work in progress, no date yet — but it already runs real scripts on the emulated unit and reads a real MS43 engine module: identification, fault memory and live values.

**Engine diagnosis without INPA** — the Engine app talks to the engine's
DME directly over the same K-line, with no SGBD or INPA files: live
values, the fault memory in plain English with what the engine was doing
when each fault was stored, and actuator tests (fuel pump, fan, DISA,
idle speed…). The MS43 (M54) and the MS42 (M52TU) so far; the MS45 and
the M62's BMS46 later. It already runs on the bench unit against a real MS43. More at
[navx.bimmerz.app/apps/engine](https://navx.bimmerz.app/apps/engine).

**Coding and flashing, later** — after INPA, the same idea for
[NCSX](/tools/ncsx/) (coding) and [NFSX](/tools/nfsx/) (reading and
writing ECUs). Both need the K-line too, through a small ESP32 dongle,
and a computer on the other end to keep what's read: ECU images and
coding backups stay there, and nothing is written without a backup
first. On the roadmap, not started.

## Links

- [navx.bimmerz.app](https://navx.bimmerz.app) — the firmware and the maps; join the beta.
- [tools.navx.bimmerz.app](https://tools.navx.bimmerz.app) — the browser tools and the emulator.
- [control.navx.bimmerz.app](https://control.navx.bimmerz.app) — NavX Control: the unit over its serial port, in the browser.
- [GitHub](https://github.com/emdzej/navx) — source, docs, issues.
- [User guide](https://navx.bimmerz.app/guide) · [Tools reference](./user) · [Building a car disc](./carbus) · [Developer guide](./developer)
- [SDK documentation](https://sdk.navx.bimmerz.app) — the toolchain, the app interfaces and the UI guidelines.
