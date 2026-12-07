# PROBE

> BMW diagnostics, coding, flashing and tuning in one browser tab.
> [Open PROBE ↗](https://probe.bimmerz.app) · [Source on GitHub ↗](https://github.com/emdzej/probe)

PROBE is what EDIABASX, INPAX, NCSX, NFSX and TUNEX became. They were five apps that shared a cable, a data
folder and most of their code, and you had to connect and pick your install five times. Now there's one header
with one connection and one data source, and four modules that use them.

![PROBE's start screen](/featured/probe/home.webp)

## The modules

**Diagnose** runs INPA scripts (`.IPO`) and EDIABAS jobs over K-line and D-CAN. INPA screens are drawn on a
canvas, gauges, LEDs and F-keys included, and there's a script search across your whole install.

**Code** reads and writes coding: the FA, FSW/PSW, TRC and MAN files, with the community translations from your
install turned into plain-English hints. Start from the chassis, read the vehicle identity, pick a module.

**Flash** covers the OEM path from SP-Daten (plan, check, backup, flash, verify) and the low-level ones: direct
DS2 for MS42, MS43 and GS20 (BMS46 read-only), and C167 bootmode on the bench. The direct tools borrow the
header's K-line instead of opening their own, so there's still only one connection.

**Tune** edits firmware: a hex view with type interpretation and bookmarks, or structured editing through a
TunerPro `.xdf` definition.

## What you need

A Chromium-based browser (Chrome, Edge, Opera) for Web Serial, a K+DCAN cable, and your own BMW install: a
local folder, a remote folder described by a `csfs-manifest.json` (`probe data manifest <folder>` writes one), or
an imported zip. PROBE ships none of BMW's data and uploads nothing.

## Licence

Free software under the [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), with a
[commercial licence](https://github.com/emdzej/probe/blob/main/COMMERCIAL.md) for uses the AGPL doesn't fit.
