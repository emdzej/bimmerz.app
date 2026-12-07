# PROBE — user guide

PROBE runs in a Chromium-based browser (Chrome, Edge, Opera) at [probe.bimmerz.app](https://probe.bimmerz.app). It
installs as an app from the address bar if you want it offline. Nothing is uploaded: your BMW data is read where it
lies, and the cable is reached through Web Serial.

## The start screen

Three steps, each showing its state:

1. **Pick your data** — your BMW install (below). A tick when it's mounted.
2. **Connect the car** — the cable (below). Not needed for Tune or the offline tools.
3. **Pick a module** — Diagnose, Code, Flash or Tune.

The header holds the same controls on every screen: the module switch, the connection, the data source, Utilities,
Settings, the theme and Support.

## Your data

PROBE reads a BMW Standard Tools layout: the folder that holds `EDIABAS/`, `EC-APPS/` and `NCSEXPER/` (and, for
flashing, the SP-Daten folders such as `E46_v74`). Open it from the header's data button:

- **A local folder.** The browser asks once for read access; the next visit asks again with one click.
- **A remote folder** over HTTP(S). The server needs a `csfs-manifest.json` at the folder's root, written by
  `probe data manifest <folder>` (see the [developer guide](./developer)). Served from another site, it must send
  `Access-Control-Allow-Origin` (`*` or `https://probe.bimmerz.app`), and over HTTPS.
- **An imported zip**, copied into the browser's own storage (OPFS). Forget it from the same menu.

A link can hand PROBE a hosted folder: `https://probe.bimmerz.app/?data=https://your.server/bmw/` opens with it
and remembers it (append `#/inpa` and the like to land on a module). If you already use another source, PROBE asks
before switching.

## Connecting

The header's **Connect** opens the cable chosen in **Settings → Connection**:

- **Web Serial** — a K+DCAN (FTDI) cable, at the baud rate set there.
- **J2534** — an OpenPort 2.0.
- **Gateway** — `probe ediabas gateway` on another machine, for cables the browser can't time well.
- **Client** — a remote EDIABAS server, or the Bimmerz Connect relay.

When connected, the header shows the cable, a K-line light and an EDIABAS light (busy when a job runs); the power
button disconnects. Flash's low-level tools borrow the same line while they work and give it back afterwards.

## Diagnose

INPA scripts (`.IPO`) from `EC-APPS/INPA`. **Settings → Diagnose** picks the start: a script search (by chassis,
module or function), the INPA menu, or a plain list.

A running script fills the screen as INPA would: texts, gauges (the valid range is the green band; out of range turns
red), LEDs and the F-keys at the bottom (Shift for F11–F20; the keys work too, or digits 1–0). **Screenshot**
copies the screen. **Script search** goes back.

## Code

1. Pick the chassis.
2. **Vehicle identity**: read FA, ZCS and VIN from the car; edit them if needed. It stays at the top while you work.
3. Pick a coding module (filtered to what the FA says is installed, or browse them all).
4. Read the module, change functions, write it back. Hints in English come from `Translations.csv` in your data
   (NCS Dummy or BMW Coding Tool keep one).

FSW/PSW lists (`.MAN`) and shareable coding patches (`.ncsxpatch.yaml`) import and export from the module's toolbar.

## Flash

- **OEM flash** — from SP-Daten: **Modules** (by HWNR), then **Plan**, **Check**, **Backup**, **Flash**, **Verify**.
- **BIN files** — **Checksum** (MS42/MS43 CRC-16 and add-32) and **Patches** (VIN, immobiliser, ISN), offline.
- **Low level** — **Direct DS2** (MS42, MS43, GS20; BMS46 read-only) and **C167 bootmode** (bench, BOOT pin
  grounded). Each is three steps: identify, read, write.

Writing changes the ECU: the write buttons are red, and Bootmode checks the image size (512 KB) before it starts.

## Tune

Load a firmware image (drop it or browse). **Raw** is a hex view with the value under the cursor in every type and
bookmarks; **Structured** loads a TunerPro `.xdf` and lists its constants, flags, patches and tables. **Save** writes
the edited image.

## Utilities

- **INPA script editor** — write and compile `.IPS` (INPA, or NCS Expert's `cabi.h`), then run it in Diagnose.
- **INPA script patcher** — open an `.IPO` (from your data or a file) and change its texts, labels and constants, or
  apply a community patch from [ipo-community-patches](https://github.com/emdzej/ipo-community-patches). Only
  values change, never the code. A patch made for a different version of the script asks first. **Try in
  Diagnose** runs the result without saving; **Download .IPO** and **Save as patch** keep it.
- Links to XBUSX, MS43-EMU and the community patch repositories.

## Support

The lifebuoy at the end of the header sends a report and shows the answers (Messages). It carries what it's
about, where you were, the connection's state, the data source's kind, the browser and PROBE's version; the
recent log and a picture only if you add them. What's kept, and how to erase it:
[support privacy](/privacy).
