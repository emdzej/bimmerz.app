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
- **A zip**, read in place: nothing is unpacked or copied, PROBE reads each file from the zip as it needs it, so a
  2 GB bundle opens in a second. The tree may sit at the zip's top or inside one folder. In Chrome, Edge and Opera the
  next visit asks again with one click, like a folder; other browsers forget it when the page closes.
- **A remote folder** over HTTP(S). The server needs a `csfs-manifest.json` at the folder's root, written by
  `probe data manifest <folder>` (see the [developer guide](./developer)). Served from another site, it must send
  `Access-Control-Allow-Origin` (`*` or `https://probe.bimmerz.app`), and over HTTPS.
- **A remote zip**: give the URL of a `.zip` instead of a folder. PROBE reads it with range requests (the zip's
  index, then the files it uses), never the whole archive, and needs no manifest. The server must honour `Range`
  and, from another site, allow CORS and expose `Content-Length` and `Content-Range`.
- **A zip copied into the browser** (OPFS), for working offline without the file; it takes the zip's unpacked size
  in browser storage. Forget it from the same menu.

Installs tend to be big and repetitive (the same scripts in INPA, NCS Expert and WinKFP; an SP-Daten set's SGBDs
already in EDIABAS). **Utilities → Data bundle builder** turns one or more of them into a minimal folder holding only
what PROBE reads (below).

A link can hand PROBE a hosted folder or zip: `https://probe.bimmerz.app/?data=https://your.server/bmw/` (or
`…/bmw.zip`) opens with it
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
A patch can also add parameters the factory data doesn't have, even a whole new coding block. They're marked
**custom** in the list and are read and written like the others. NCS Expert doesn't know them, so a `.MAN` made from
such a patch won't apply there.

## Flash

- **OEM flash** — from SP-Daten: **Modules** (by HWNR), then **Plan**, **Check**, **Backup**, **Flash**, **Verify**.
- **BIN files** — **Checksum** (MS42/MS43 CRC-16 and add-32) and **Patches** (VIN, immobiliser, ISN), offline.
- **Low level** — **Direct DS2** (MS42, MS43, GS20; BMS46 read-only) and **Bootmode** (bench, BOOT pin
  grounded). Each is three steps: identify, read, write. Bootmode has two boards: the **MS42 / MS43 ECU** and the
  **TV module (C165)**.

Writing changes the ECU: the write buttons are red, and Bootmode checks the image size (512 KB, or 256 KB for the
TV module) before it starts.

### The TV tuner module

BMW's analog TV tuner module (board 37137.010, a C165 with a 256 KB AMD flash) can be read and written on the bench
through its boot loader, without desoldering. It takes two adapters:

- **Your I-Bus or K-line cable** on the module's bus pin, powered from 12 V. It only sends.
- **A 5 V USB-to-serial adapter** with its RX on the processor's pin 20 and GND. It receives. Leave its TX
  unconnected. The module's bus chip blocks the processor's replies, so they're read straight from the pin.

Then, in **Flash → Bootmode → TV module (C165)**:

1. **Receive port:** choose the second adapter.
2. Power off, short the boot pad (next to a ground pad, outside the CPU shield), power on.
3. **Probe** wakes the module, starts the loader and shows the flash chip. If it says the firmware booted, the pad
   wasn't shorted: power-cycle and try again. A soldered jumper works better than tweezers.
4. Release the pad, then **Read**: the 256 KB flash to a file, about 10 minutes. Take a second read after another
   power-up and keep both: they should be identical.
5. **Write** asks first and says which sectors it will change. Drop a current read as well and it only rewrites the
   sectors that differ. It checks the flash chip before erasing anything.

Writing to the module hasn't been tried on hardware yet; reading has.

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
  It reads INPA's scripts and NCS Expert's (the older v1 format) alike.
- **Data bundle builder** — merge a BMW install and SP-Daten sets into one minimal data folder.
  1. **Sources**: open the base folder (or use your current data), then add folders or zips to merge in.
  2. **What will happen**: before and after, the SP-Daten sets, what each area keeps and leaves out, every reason
     with its files, scripts that move to where their format belongs, and conflicts (same file, different
     content) with a choice for each. Nothing is written yet.
  3. **Write it**: to a new, empty folder; as a zip (up to 4 GB); or by cleaning up the base in place, which lists
     what it writes and removes and asks you to confirm.

  It keeps EDIABAS's SGBDs and `EDIABAS.INI`, INPA's and NCS Expert's script and configuration folders, NCS coding
  data, one folder per SP-Daten set and the newest `Translations.csv`. It leaves out programs, drivers,
  documentation, WinKFP's program tree and every duplicate (compared by content). A set's SGBDs merge into
  `EDIABAS/Ecu` and its coding data into `NCSEXPER/DATEN/<chassis>`. Every bundle carries `csfs-manifest.json`,
  so it can be served over HTTP as it is. On a typical install: 2.5 GB down to 1.8 GB.
- Links to XBUSX, MS43-EMU and the community patch repositories.

## Support

The lifebuoy at the end of the header sends a report and shows the answers (Messages). It carries what it's
about, where you were, the connection's state, the data source's kind, the browser and PROBE's version; the
recent log and a picture only if you add them. What's kept, and how to erase it:
[support privacy](/privacy).
