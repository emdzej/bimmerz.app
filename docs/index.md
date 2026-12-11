---
layout: home

hero:
  name: bimmerz
  text: Modern tooling for your old cars.
  tagline: Open-source replacements for BMW's diagnostic, coding and documentation software. In a browser tab, on the OS you already have.
---

<script setup>
const probeShots = [
  { src: "/featured/probe/home.webp", caption: "One app: Diagnose, Code, Flash and Tune" },
  { src: "/featured/probe/diagnose.webp", caption: "Diagnose: MS43 analogue values from a bench ECU (no sensors, hence −48 °C)" },
  { src: "/featured/probe/code.webp", caption: "Code: a module read from the car, with English hints and the FA checked" },
  { src: "/featured/probe/flash.webp", caption: "Flash: direct DS2 on the same cable" },
  { src: "/featured/probe/tune.webp", caption: "Tune: hex view, or maps through an XDF" },
];
const navxShots = [
  { src: "/featured/navx/modern-home.png", caption: "Modern: new screens for the whole unit" },
  { src: "/featured/navx/app-dashx-drive.png", caption: "DashX: live engine data on the stock screen" },
  { src: "/featured/navx/app-engine-status.png", caption: "Engine: the DME's status, read by the unit itself" },
  { src: "/featured/navx/app-tune-curve.png", caption: "Tune: a curve, edited on the head unit" },
  { src: "/featured/navx/modern-gps.png", caption: "GPS status" },
];

const research = [
  { name: "MS43 WIKI", details: "The M54's engine ECU, documented: memory map, checksums, every map, DS2, fault codes, pinout.", link: "/tools/ms43-wiki/", open: "https://ms43-wiki.bimmerz.app", openLabel: "Read" },
  { name: "MS42 WIKI", details: "The same reference for the M52TU's Siemens MS42.", link: "/tools/ms42-wiki/", open: "https://ms42-wiki.bimmerz.app", openLabel: "Read" },
  { name: "BMS46 WIKI", details: "The M43TU's ECU: the 256 KB flash layout, 239 maps, checksums and DS2.", link: "/tools/bms46-wiki/", open: "https://bms46-wiki.bimmerz.app", openLabel: "Read" },
  { name: "TV MODULE WIKI", details: "BMW's TV tuner modules, both generations: hardware, firmware, I-Bus, diagnostic jobs, flash access.", link: "/tools/tv-module-wiki/", open: "https://tv-module-wiki.bimmerz.app", openLabel: "Read" },
  { name: "MS43-EMU", details: "The real MS43 firmware on an emulated C167. Move the sensors, watch injectors, coils and DS2.", link: "/tools/ms43-emu/", open: "https://ms43-emu.bimmerz.app" },
  { name: "XBUSX", details: "I-Bus and K-Bus, written down and implemented: IKE, lights, radio, doors, steering wheel.", link: "/tools/xbusx/", open: "https://xbusx.bimmerz.app" },
];

const aftersales = [
  { name: "TISX", details: "Repair procedures, service-position diagrams and technical bulletins.", link: "/tools/tisx/", open: "https://tisx.bimmerz.app", badge: "Sign-in" },
  { name: "ETKX", details: "Any part on the car: diagrams, current numbers, supersession history.", link: "/tools/etkx/", open: "https://etkx.bimmerz.app", badge: "Sign-in" },
  { name: "WDSX", details: "Wiring diagrams in a browser that works. Trace a circuit, follow the pins, keep it offline.", link: "/tools/wdsx/", open: "https://wdsx.bimmerz.app", badge: "Sign-in" },
];

const legacy = [
  { name: "EDIABASX", details: "Diagnostic jobs against your ECUs. Now PROBE's engine.", link: "/tools/ediabasx/", open: "https://ediabasx.bimmerz.app", badge: "Frozen" },
  { name: "INPAX", details: "INPA scripts in the browser. Now PROBE → Diagnose.", link: "/tools/inpax/", open: "https://inpax.bimmerz.app", badge: "Frozen" },
  { name: "NCSX", details: "ECU coding in plain English. Now PROBE → Code.", link: "/tools/ncsx/", open: "https://ncsx.bimmerz.app", badge: "Frozen" },
  { name: "NFSX", details: "Flashing: SP-Daten, direct DS2, C167 bootmode. Now PROBE → Flash.", link: "/tools/nfsx/", open: "https://nfsx.bimmerz.app", badge: "Frozen" },
  { name: "TUNEX", details: "Firmware editing with TunerPro XDFs. Now PROBE → Tune.", link: "/tools/tunex/", open: "https://tunex.bimmerz.app", badge: "Frozen" },
];
</script>

<ProductFeature
  name="PROBE"
  logo="/featured/probe/logo.svg"
  badge="Free software · AGPL-3.0"
  tagline="Diagnose, code, flash and tune a BMW from one browser tab."
  :shots="probeShots"
  url="probe.bimmerz.app"
  href="https://probe.bimmerz.app"
  hrefLabel="Open PROBE"
  secondary="/tools/probe/"
  secondaryLabel="What's inside"
>

For a while these were five separate apps. They shared a cable, a data folder and most of their code, so now they share a window: connect once in the header, point it at your BMW install once, and every module uses both.

- **Diagnose** INPA scripts and EDIABAS jobs, K-line and D-CAN
- **Code** FA, FSW/PSW, TRC and MAN files
- **Flash** SP-Daten, direct DS2, C167 bootmode
- **Tune** hex view and TunerPro XDF maps

</ProductFeature>

<ProductFeature
  name="NavX"
  logo="/featured/navx/logo.svg"
  badge="In beta"
  tagline="A 20-year-old head unit, reborn."
  :shots="navxShots"
  frame="bmbt"
  reverse
  href="https://navx.bimmerz.app"
  hrefLabel="See NavX"
  secondary="https://navx.bimmerz.app/beta"
  secondaryLabel="Join the beta"
>

New firmware and maps for the MK4 navigation in the E38, E39, E46, E52, E53, E83 and E85. Keep it stock, improve where it makes sense.

- **Classic** BMW's software, plus your car at a glance and parking distance
- **Modern** new, easy screens for the whole unit
- **Apps** engine diagnosis, EDIABAS, INPA, I-Bus monitor
- **Maps** OpenStreetMap for the stock navigation

</ProductFeature>

<ToolGrid
  id="research"
  title="Research"
  intro="What I learned taking the ECUs and the buses apart, written down so nobody has to do it twice. Plain sites, nothing to install."
  :tools="research"
/>

<ToolGrid
  id="aftersales"
  title="Aftersales"
  intro="BMW's service documentation, in a browser instead of a VM. They serve BMW's own data, so the hosted copies sit behind a sign-in; with your own install you can host them yourself."
  :tools="aftersales"
/>

<div class="home-prose">

## Why bimmerz exists

EDIABAS, INPA, NCS Expert, TIS, ETK, WDS — BMW built them for Windows, and some of them only really run on XP. On a modern machine that means a VM and a fragile chain of legacy drivers, just to read a fault code or change a coding setting.

Most owners want exactly that: read the fault, change the setting, look up the part. That should fit in a browser tab. So I port the tools, the file formats and the protocols piece by piece, and they run wherever a modern browser does.

None of it ships BMW's data. Every `.prg`, `.ipo`, coding file, document or diagram the apps read comes from an install you own, on your machine.

## Right to repair

Every project here exists because owners shouldn't be locked out of fixing what they own. Dealer-only software, paywalled documentation and proprietary cables aren't laws of nature; they're choices. [repair.eu](https://repair.eu) says it better than I do.

</div>

<ToolGrid
  id="legacy"
  title="Legacy tools"
  intro="The single-purpose apps PROBE grew out of. They stay online for now but get no more updates; new work happens in PROBE."
  :tools="legacy"
  muted
/>

<div class="home-prose">

## Licence

Each project says it in its own `LICENSE`; here is the short version.

**PROBE** and **MS43-EMU** are free software under the [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html). Use them, change them, share them, run them as a service: keep the copyright and the attribution, and offer your changes under the same licence. If that doesn't fit what you're building, a commercial licence is available ([PROBE](https://github.com/emdzej/probe/blob/main/COMMERCIAL.md), [MS43-EMU](https://github.com/emdzej/ms43-emu/blob/main/COMMERCIAL.md)).

**TISX**, **ETKX**, **WDSX** and the legacy tools are under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0/): free for personal and other non-commercial use.

The **wikis** are [MIT](https://opensource.org/license/mit).

</div>
