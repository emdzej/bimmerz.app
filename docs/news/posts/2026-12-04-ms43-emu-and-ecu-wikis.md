---
date: 2026-12-04
title: "MS43-EMU, and the MS42, MS43 and BMS46 wikis join bimmerz"
tags: [ms43-emu, ms43-wiki, ms42-wiki, bms46-wiki, announcement]
---

<PostHeader />

Four new projects now live under bimmerz.app: an emulator for the MS43 engine ECU and three reference wikis for the engine ECUs it belongs to.

---

**MS43-EMU** runs the Siemens MS43's own firmware on an emulated C167 in your browser: [ms43-emu.bimmerz.app](https://ms43-emu.bimmerz.app). Move the sensors, watch the injectors and coils fire on a scope next to the crank and cam signals, ask it for fault codes over DS2 and see them decoded, and swap the calibration while it runs. The WebSocket bridge, a serial K-line bridge for a real DS2 tester and CSV input scripts let you drive it from your own tools. You bring your own firmware image; none is bundled. [Overview](/tools/ms43-emu/).

**The wikis** document the ECUs themselves, with every finding tagged verified or inferred: [MS43](https://ms43-wiki.bimmerz.app) (M54), [MS42](https://ms42-wiki.bimmerz.app) (M52TU) and [BMS46](https://bms46-wiki.bimmerz.app) (M43TU). Memory maps, checksums, map catalogues checked against the code, DS2 jobs, fault codes and pinouts. They moved from emdzej.pl to bimmerz.app, so update any old links.
