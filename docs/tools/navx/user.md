# NAVX — user guide

NAVX works on the BMW MK4 software from the V32 CD. It ships no BMW
software or data: it reads your own CD and writes modified copies.

::: tip Keep the stock CD
An unmodified V32 CD is the recovery path for every change below.
:::

## Web app

[tools.navx.bimmerz.app](https://tools.navx.bimmerz.app) runs in the browser;
nothing is uploaded.

### Choosing the source

Pick the source once at the top of the page:

- a **CD image** (`.iso`) — read in place, without loading it whole;
- a **CD folder** (the unpacked disc) or a **flash folder** written by
  `navx flash`;
- a single **`navboot`** file.

From a CD the app finds the software sets and the voice files. The bar
under the header shows the source and lets you switch the software set
or close it. The V32 CD has four sets, and the picker says which is which:

- **BMW — the cars (E38, E39, E46, E52, E53) · BMWC01S**: the one to
  use, and the default;
- **BMW — second set, smaller UI · BMWM01S**: fewer colour items, no
  start logo;
- **Not for BMW — OEM build · 0102/BMWOCN, 0103/BMWOCN**: a non-BMW
  build without the BMW car tables.

### Tools

All tools work on the same `navboot`:

| Tool | Does |
|---|---|
| **Colours** | the colour tables with BMW's own item names; themes E46 Amber and M Performance, applied to all tables or to one **colour set** (Settings → Colour set 1 or 2, e.g. a day and a night theme); the table picker shows which colour set and screen each table is for, and a badge names the set you are editing; a preview of the MENU and a map screen in the edited colours, in any of the navboot's languages (with your Language edits) |
| **Images** | icons and bitmaps, recoloured with the theme; **replace** any of them with your own picture — rombitmaps #14 (400×234) is the start screen; **Use bimmerz splash** puts the bimmerz emblem there (BMWC01S; **Back to stock** undoes it) |
| **Language** | the menu text: pick the language to **replace** and one to **translate from**, edit strings in place with a preview in the unit's menu font, or export **CSV** (opens in a spreadsheet) / JSON, translate, and import it. Polish letters (ą ć ę ł ń ś ź ż …) are added to the fonts when you save |
| **Modules** | the modules in the pool, with header and CRC checks |
| **Voices** | voice prompts, female and male: play words and phrases, export WAV, replace words. Each phrase shows in English what it says (the same prompt in every language), and you can search them; the hints come from listening and can be off, so play a phrase before relying on one |
| **Bodies** | the car drawn on Modern's Car screens, as a body file (.nxbd): a base outline plus a sprite for every door, lid, window and lamp, closed and open or on, each with its own place and size on the base (a window also has one for when its door is open too; a lamp can be rays or the lit part of the body), in a large size (Car › Status) and a small one (PDC). Set each sprite's frame (X/Y/W/H, the Frame tool, move, fit to drawing) and draw it by hand (pencil, eraser, line, rectangle, fill, undo), or paste or drop a picture onto it and set its scale, place and threshold (or keep only 1 px edges). Toggle doors, windows, lids and lamps to edit and preview the car in any state, in the theme colours. Open a body file, and save one: it's checked and read back first. Needs no navboot. Leave BMW's logos out of a body you share |

**Save navboot** writes the edited pool after re-checking every module.

### Emulator

The emulator boots the source's software like the car does: BMW logo,
then the main menu.

- Use the bezel: scroll on the dial to turn it, click to press, click the
  buttons. Click the drive's slot to insert a map disc, its eject key to
  take it out.
- **Navigation**: MK4 (DVD) or MK3 (CD). MK3 boots the Mk3 software that
  is also on the V32 CD (for hardware version 0127, the newest unit) to
  its own MENU; the
  dial and buttons work. MK3 runs on the emulated OS only (the emulated
  board is the MK4 board) and keeps its own settings memory. A Mk3 map CD image
  can go in its drive.
- **Monitor**: the 16:9 or the 4:3 on-board monitor (E46 with the cassette
  radio). The nav asks the monitor what it is at power on and uses the
  matching colours and dial direction, and the picture is shown at the
  panel's shape. A change applies at the next power on.
- **Boot the tools' navboot** runs your edits.
- **Disc drive**: insert a map DVD image (`.iso`). With it, GPS-Navigation
  opens destination input and reads the countries from the disc, and
  Map shows where the GPS puts the car.
- **Key**: ignition position.
- **Language**: the language the car is coded for (German, English UK/US,
  French, Italian, Spanish), applied at power on. As in the car, the nav
  shows the cluster's coded language when its voice is installed.
- **Car** panel (the **Car** tab on the right edge; it slides in over the
  side, so the bezel stays usable, and × or Esc closes it): the emulated car on the I-Bus — doors, windows, lids,
  lock, lights, reverse with parking distances, speed, rpm, temperatures,
  fuel and battery. Stock screens ignore most of it; the
  [car functions](./carbus) show it.
- **GPS** (in the Car panel): where the emulated car is. Choose a fixed
  position, this browser's location, a GPX file (played at 1–10×) or a
  route typed as `lat, lon` lines, driven at the speed you set. A map
  (OpenStreetMap) shows the car, the route or the track: click it to move
  the car (fixed) or add a waypoint (route), or paste a position, as
  `51.79942, 19.47181` or as map sites copy it (`51°47'57.9"N 19°28'18.5"E`).
  The map's tiles load from OpenStreetMap's servers, only while a GPS
  source is chosen.
  The nav receives it as from its own receiver, with wheel speed to match. Without
  GPS it stays at its default position near Wetzlar. Turns are not
  modelled well yet.
- **Rain/light sensor** (in the Car panel): the light level and reasons (twilight, darkness, tunnel…) the sensor reports to the light module.
- **Audio** (in the Car panel): an emulated radio with a CD changer and a
  tape. FM, AM, MODE, the presets and ◁ ▷ on the bezel work as in the car,
  and the nav shows the radio's screen (`FM 87.6`, `CD 1 Track 01`,
  `TAPE 1 >>`). Set stations, discs and tracks from the panel. Insert a
  tape there, then pick its side or state, including the two fault
  screens: TAPE ERROR and TAPE CLEAN.
- Long presses work: hold a button for a second (MENU hold, storing a
  preset).

#### Emulated OS or emulated board

**Runs on** picks how the software runs. The setup row above the bezel
(software, runs on, navigation, monitor, language) applies at the next
power on.

- **Emulated OS (quick)**, the default, runs `navboot` on an emulated operating
  system: it starts in seconds and can boot the Tools' edited navboot.
- **Sound:** in both modes the unit's voice prompts come out of the
  browser's speakers, as the unit plays them. The voices for the chosen
  Language are installed with the software. The stock software only
  speaks during route guidance, so a plain boot is silent.
- **Emulated board (real boot)** runs the unit's own boot loader (`lowboot`) and BMW's
  OS-9000 kernel and drivers on a model of the board, as in the car. It
  is slower to start: the boot takes about 90 s of emulated time.
  - **First power on:** the CD's software is installed into an emulated
    flash, with the voices for the chosen Language plus German and
    English. After that the unit boots from that flash.
  - **Flash:** the whole flash is kept in this browser, per navigation
    unit and software set, so settings you change survive power off. It
    is saved at Power off, at ignition off and every 30 s while it
    changes. **Reset flash** forgets it, and the next power on installs
    the CD again. A flash kept from before the language change has no
    voices and stays German until you reset it.
  - **The CD after that:** as in the car, it's only needed to install.
    With a flash kept, power on boots it with no CD (**no CD** takes the
    CD out). A line above the unit says what power on will do: install
    the CD, boot the flash, or update it.
  - **Updating:** pick a CD image (`.iso`) of another version and power
    on with it in the drive, as in the car. The disc's loader installs
    it (about two minutes here), ejects the disc and shows "Update is
    complete! … Please remove CD and confirm with OK". Press OK (the
    right knob), as in the car: the unit saves its settings, shuts down
    properly and restarts into the new software about 5 s later; the
    saved settings stay. Untick **CD in
    the drive at power on** to boot the flash without updating. Going
    back works the same way: power on with the stock CD. The drive takes
    images only, not folders. **Reset flash** still starts over from
    scratch (and forgets the saved settings).
  - **Key off:** the unit saves its settings and switches itself off
    about a minute of its own time later, as in the car. The next boot
    then says "correct power-down". In a slow browser or a background
    tab this takes longer in real time; the panel waits for it (up to
    15 minutes, then it saves the flash as it is and says so).
  - **System monitor:** a line under the status shows what the running
    unit reports about itself:
    - CPU load: the time outside the kernel's idle loop. Near 100 % while
      it boots, about 5 % at the menu.
    - Memory: the kernel's own count of used and free RAM.
    - Flash use: code, data, voices and NVR, and the free space in
      flash. This line updates every 30 s and after each save.
  - **Serial console:** the panel shows the unit's serial port (t1,
    9600 baud). On the stock software it stays quiet. A disc made with
    `navx cd --console` writes the boot messages there. The line under it
    types into the port: Enter sends the line with CR, as a terminal
    does. With a NavX bench disc that's the bench firmware's shell
    (`help`, `ps`, `mdir`, …).
  - A lowboot of your own can be picked instead of the CD's.
  - Not yet: the edited navboot from the Tools isn't used (build an
    update CD with it instead, see below).

## Command line

```sh
git clone https://github.com/emdzej/navx && cd navx
pnpm install && pnpm build
pnpm navx <command> …
```

| Command | Does |
|---|---|
| `navx modules <navboot>` | list the modules in a pool |
| `navx verify <navboot>` | check header parity and CRC of every module |
| `navx colours <navboot> [--module rom_col] [--json]` | dump a colour table with item names |
| `navx theme <navboot> -o <out> [--theme amber\|m] [--preview <file.html>]` | recolour all colour tables, icons and bitmaps |
| `navx theme <navboot> -o <out> --set 1\|2 [--theme amber\|m] [--images]` | recolour only the tables of colour set 1 or 2; icons stay unless `--images` (both sets share them) |
| `navx image list <navboot>` | icons and bitmaps: index, format, size |
| `navx image replace <navboot> rombitmaps 14 start.png -o <out> [--fit]` | replace an image (here the start screen), encoded in the entry's own format |
| `navx extract <navboot> <module> -o <file>` | write one module to a file |
| `navx add <navboot> <module-file> -o <out>` | append a module; the pool grows by its size |
| `navx lang export <navboot> Lng_English -o en.csv` | every menu string by id, as CSV (id, source, text) or JSON |
| `navx lang import <navboot> pl.csv --into Lng_Hollands -o <out>` | your translation in place of the language you pick; the fonts get the letters it uses |
| `navx voice info` / `export` / `import` | voice prompt files (`.csf`, female and male): list, export every word as WAV plus `phrases.json`; import replaces words, adds new ones (`NNN.wav` past the last) and takes an edited `phrases.json` (each phrase's words in spoken order) |
| `navx cd --iso <stock.iso> [--add <module>]… [--console] --version NNNN -o <out.iso>` | update CD with modules added and the version changed; `--console` makes the serial port the console (permanent on a unit, see below) |
| `navx cd --iso <stock.iso> --mk3-add <module>… -o <out.iso>` | the same for the MK3 software on the disc: modules added to every MK3 set |
| `navx cd --iso <disc.iso> … --apps <dir> -o <out.iso>` | apps the unit can install from the disc, in a new `APPS` folder: the folder's `APPS.TXT` (one app a line, with `version=` and `section=apps\|diagnostics\|games`) and its files. Each app is checked as the unit would check it, and `sha=` is filled in. Nothing already on the disc moves |
| `… --apps <dir> --auto <FILE,…>` | those apps are marked `auto`: the unit installs them by itself after the disc's update, once (#199; needs the navxd that does it) |
| `navx mk3 --cd <iso> [--expect <module>]` | install the disc's MK3 software on the emulated MK3 with its own CD loader, then boot the unit from the flash it wrote (emulator only, not checked on a car) |
| `navx flash --cd <iso or dir> <flashdir>` | install the CD's software into an emulated flash |
| `navx boot --flash <dir> [--cd <iso or dir>]` | boot the unit in the emulator |
| `navx run [--cd …] <module> [args…]` | run one program module in the emulator |
| `navx lowboot --cd <iso> --flash <dir> --kernel` | boot a disc on the board model, as the emulated board does in the web app: which bootfile lowboot starts, and whether its kernel comes up; `--wav <file>` records what the speech output plays |
| `navx nand info\|ls\|get\|fix-navboot <dump> …` | inspect and repair a programmer's dump of the unit's NAND flash |
| `navx serial ports` / `navx serial <port> shell\|load\|run\|unload\|delete\|apps\|info` / `navx serial bridge <unit-port> <cable-port>` | the unit's serial port with the NavX bench firmware: its shell, the unit's status (`info`: versions, RAM, disk space, file sizes, error log; also one at a time: `ver` (with which copy of each bench part runs, the flash copy or the navboot's), `mem`, `df`, `files`, `size <path>`, `temp` (the board temperature reading, raw), …; when the unit's flash doesn't answer, the commands that use it say "flash locked" until the next boot; `save` stores the unit's settings before you pull power, `reboot` restarts it, `ls <dir>` lists the unit's flash, `sum <path> --local <file>` checks a file on the unit against your copy), program modules uploaded into the unit's RAM (`load --flash` installs one in flash too, so it's loaded again at every boot; `delete` takes it off; `install <navxdup>` puts the flash copies of the bench firmware's own parts on, for later updates over the serial port; with the next bench firmware `update <dir>` sends a whole set of parts and data files, committed together so a failure or a power cut leaves the old set, then reboots and checks each part, `parts` lists them, `part <name> off\|on\|delete` switches one off (kept, not started), back on, or deletes it, `base` shows the navboot's frozen base (version, features, software set, disc), `start` shows whether this boot ran the stock start list or the one in `start.txt` (`start set <file>` checks one and puts it on, `start stock` goes back to the stock list, both from the next boot; a boot that doesn't stay up falls back to stock), `shot <out.png>` fetches the last screenshot (hold the clock button on the BMBT: the screen flashes white and the unit keeps it; `--take` takes one first; `--rate 57600` is faster; the colour key, where the map or video shows through, comes out as a grey checker), `log shellx` prints the new firmware's own log (it has no console of its own), `beat on|off` turns the once-a-second heartbeat line on t1 on or off for debugging (as the Setup switch; off by default), and `safe` boots the unit without its flash copies: start it, then power the unit on), and a bridge from t1 to a K+DCAN cable so an app on the unit reaches the car's modules (nothing else written to flash; needs an RS-232 adapter, see [Connecting to the serial port](#connecting-to-the-serial-port)). The bench firmware isn't released yet |

### NavX Control

[control.navx.bimmerz.app](https://control.navx.bimmerz.app) does what
`navx serial` does, in the browser. **Updates** come as one file, a NavX update (.zip): open it on the **Update** tab, and Control checks it was signed by NavX, compares it with the unit and sends only what differs (the firmware as one step, then a restart, then the apps). If anything stops it, install the same file again and it carries on where it stopped; the unit keeps its look (Classic or Modern). Also: the unit's state and screenshots (**Take screenshot**, or **Fetch screenshot** for the last one held on the clock button, with a PNG download), the modules in its
RAM (load, run, unload, install in flash), the flash parts and updates,
the start list (with a **Classic / Modern** switch that restarts the unit), its flash read-only, the shell, and a bridge from t1 to a
K+DCAN cable on the same computer, so INPAX on the unit reaches the car's
DS2 modules without a K-Link. **Build the INPAX disc** (on the start
screen, or the INPAX disc tab) needs no unit: pick the folder that holds
`EC-APPS` and `EDIABAS`, and it saves the disc image (our INPAX apps and
start script with your INPA files; a CD cut to what the start script's cars
reach, or a DVD with everything), read back file by file before it says
done. The same disc as navx-apps `tools/disc-inpax.mjs [--cd]`, written
with navx-emu's ISO 9660 writer. It needs Web Serial
(Chrome, Edge or Opera on a computer) and the adapter below. **Try a demo
unit** shows it without one. Never connect while the unit installs from a
disc.

### Themes

The **Themes** tab manages the shell's themes on the unit. **Read the
unit's themes** shows its eight theme slots and the theme each colour
set uses (Set 1 and Set 2, as Settings › Set 1 / Set 2 theme on the unit).
Then:

- **install** a theme NavX ships (M inspired) or one of your own, made
  with the SDK's `navx-theme` (**Add a theme file**). It goes into a free
  slot, or replaces the slot that has the same theme;
- pick each set's theme, or the built-in one;
- **preview** any theme, by day or night, on Home or Settings. The picture
  is drawn by the shell's own code, so it is what the unit shows;
- **Write to the unit** sends the changes together and the screen changes
  once they're in; **remove** frees a slot at once.

Control checks every file before sending it, as the unit would: a broken
file, an old theme without an id, or a second copy of a theme already
installed is refused. It needs the navxd that reads files back; with an
older one the tab shows the slots by size only and can't tell which theme
each set uses. The same tab is on a NavX Link's own page.

### Bodies

The **Bodies** tab puts car bodies on the unit: the car drawn on Modern's
Car screens (Car › Status, Home and PDC). **Read the unit's bodies** shows
its eight body slots and the body the Car screens draw. Then:

- **install and use** a body NavX ships (the E46 Touring) or one you made
  in tools.navx › Bodies (**Add a body file**). It goes into a free slot,
  or replaces the slot with the same body, and the Car screens draw it once
  it's in;
- pick which installed body the Car screens draw, or leave it to the
  unit's own pick (Settings › Body on the unit, with its built-in cars);
- **preview** a body closed, with everything open, or with the lights on,
  drawn as the unit draws it;
- **remove** frees a slot at once.

Control checks every body file before sending it, as the unit does. A
slot shows its body's name when Control has the same file (a shipped one,
or one you added on this page). Removing a body needs the newest navxd;
with an older one, replace the slot instead.

### Capturing the I-Bus

Some car features can only be mapped from a car that has them, such as the
aux heater. If yours has one and you'd like to help, you can record what
the car's modules say on the I-Bus and send us the file. You need the
serial cable below, or a [NavX Link](./link).

1. In NavX Control, open the **I-Bus** tab and press **Start** (57600 is
   the right rate for the cable). The unit sends what it hears on the
   I-Bus, decoded as it arrives. It only listens: nothing is sent to the
   car.
2. Narrow it down if you like: a filter takes hex addresses or device
   names, e.g. `RAD, IKE`. **Pause view** stops the scrolling while
   recording goes on.
3. Use the feature as usual. Press **Marker** (with a note if you want,
   e.g. "heater on") each time you do something, so we can line your
   actions up with the frames.
4. **Stop**, then **Save…**. The file is plain text, one frame per line
   (time, direction, from, to, the decoded message, the frame in hex),
   with your markers in between.

The capture keeps running while you look at other tabs. What they would
send to the unit waits until you stop it. I-Bus frames can carry the car's
VIN and mileage, and Control says so before it saves: look the file over
before you send it to anyone. The unit needs the navxd update that
streams the I-Bus; **Try a demo unit** shows the tab with a made-up bus.

### Connecting to the serial port

The serial tools (`navx serial`, NavX Control) talk to the
unit's own serial port. You need a **USB RS-232 adapter**: we use the
[Waveshare USB TO RS232/485](https://www.waveshare.com/usb-to-rs232-485.htm),
wired to the screw terminals on its RS-232 side. The port is at RS-232 level, not TTL, so a
3.3 V or 5 V USB-TTL adapter won't read it.

The port is on the purple 18-pin connector **X1312** of the
navigation computer:

| X1312 pin | Signal | Adapter terminal |
|---|---|---|
| 8 | TX, the unit sends | RXD |
| 9 | RX, the unit receives | TXD |
| 17 | TX ground | GND |
| 18 | RX ground | GND |

Connect both grounds: with only one, our adapter picked up crosstalk.
An RS-232 adapter with a DB9 plug works the same way: RXD is pin 2, TXD
pin 3, GND pin 5.
The line runs at **9600 baud, 8N1**, with no handshake. Then check the
link:

```
$ navx serial ports
$ navx serial /dev/cu.usbserial-XXXX ver
```

*Measured on our spare unit with the adapter above.*

### Installing an app over the serial port

With the bench firmware on the unit, an app goes on from a laptop, with no
disc. This session is from our spare unit (port name shortened):

```
$ navx serial /dev/cu.usbserial-XXXX ver
software 1017 (BMWC01S), navboot 11941492 (11.39 MB), navxd crc a5a829, carbus crc 7b46b1, launcher crc e01351

$ navx serial /dev/cu.usbserial-XXXX load hello --flash --run
  10%   20%   30%   40%   50%   60%   100%
loaded hello (installed in flash): 3784 bytes, crc 105ac8, 5.7 s at 9600
running hello: pid 50

$ navx serial /dev/cu.usbserial-XXXX load dashx --rate 57600 --flash
  0%   10%   20%   30%   40%   50%   60%   70%   80%   90%   100%
loaded dashx (installed in flash): 32372 bytes, crc 4291a9, 11.3 s at 57600

$ navx serial /dev/cu.usbserial-XXXX apps
dashx                           32372  loaded  flash
hello                            3784  loaded  flash

$ navx serial /dev/cu.usbserial-XXXX sum /pm/compunit/navx/apps/app0 --local hello
/pm/compunit/navx/apps/app0  crc32 1ed2604f, hello 1ed2604f: same

$ navx serial /dev/cu.usbserial-XXXX reboot
saved; the unit is restarting

$ navx serial /dev/cu.usbserial-XXXX shot --take --rate 57600 screen.png
screen.png: 400×234, taken 0 s ago (6467 bytes, crc32 …)

$ navx serial /dev/cu.usbserial-XXXX listen
…
NAVX flash apps in 3 s; a key on t1 skips them
NAVX flash hello loaded 3784
NAVX flash dashx loaded 32372
NAVX flash apps 2
```

Both apps then show up on the unit's Apps screen and start from there. An
Apps screen opened in the first seconds after boot, before `flash apps`, can
show them a moment later. Each upload is checked (size, parity, CRC) and
read back from the flash before it counts as installed; a failed one leaves
the old copy. A key on t1 in those 3 seconds boots without the flash apps.

### Replacing the start screen

The picture shown while the unit boots is a 400 × 234 GIF (rombitmaps
#14). Make your own at exactly that size (or let the tool scale it), use
few colours — the unit shows 256 at most — and replace it in the web app
or with `navx image replace`. A picture that compresses worse than BMW's
makes the `rombitmaps` module, and so the `navboot`, grow; the tool says
so. It is a single still picture: the unit has no boot animation.

**Use bimmerz splash** on that image's tile puts the bimmerz emblem there
in one click, opaque on dark grey and smaller than BMW's picture, so the
`navboot` keeps its size. Boot the edited navboot in the emulator to see
it at power on. The same picture shows on 16:9 and 4:3 monitors.

### Translating the menus

The unit has seven menu languages and no room is kept for more, so a
translation **replaces** one of them: choose one you don't use, and pick
it on the unit (Settings → Language) to see yours. Export the language
you translate from as CSV, fill in the `text` column (keep the `id`
column; rows left empty keep the old text) and import it. Letters
Latin-1 lacks, like Polish ą ć ę ł ń ś ź ż, are drawn from each font's
own glyphs and added to the fonts; the language and font modules grow,
so the `navboot` does too. Longer words may not fit their place on the
screen: boot the saved navboot in the emulator and look. The spoken
prompts are separate (the Voices tool). The language's code (`GB`, `D`,
…) stays the slot's own, so the unit treats it as the language it
replaced; in the language list, change that language's short name (for
Deutsch, string 1.348 `D`) to show yours.

### Recording a voice

Every voice has the same 1029 phrases (the male voices the first 248),
and a phrase number is the same prompt in every language; each language
has its own words and splits a phrase into them its own way. To make a
voice in another language: use the English hints in the Voices tool as
the script, export a voice with `navx voice export`, record your words
as `NNN.wav` (new words numbered after the last one), set each phrase's
words in `phrases.json`, and `navx voice import` it. Keep the file near
the size of the voice it replaces (the unit's flash holds three voices).
An edited voice hasn't been played on a unit yet.

### Putting changes on the unit

For a changed `navboot` (theme, images), replace `V_2/RR/0101/BMWC01S/app_sw/navboot`
in a copy of the CD tree and burn it, or use `navx cd` for added modules.
The unit installs software only when the disc's `sw_rel.tbl` version
differs from the one in flash; `navx cd` changes it for you.

Before a disc goes into the car, boot it on the board model:
`navx flash --cd out.iso <dir>`, then `navx lowboot --cd out.iso --flash <dir> --kernel`.
It must reach the kernel without restarting. A module of the wrong size
passes the CRC checks but crashes the kernel on every boot, and then
no CD can help: the unit has to be recovered by rewriting its flash
chip.

`--console` is permanent: once a unit has installed it, no disc turns
the serial console off again, and the stock CD leaves the dealer
diagnostics off (a disc with `DiagnosticsMode=1` brings them back).

## Support

The **Support** button at the top of the web app writes to us. Pick what it's about and say what happened. You can
attach the emulator's console and a picture of its screen; black out what the picture shouldn't show. Give an email
only if you want an answer by email. Answers show up under **Support › Messages**, where you can also download or
erase everything kept about you. What's kept and for how long: [Bimmerz support: privacy](/privacy).
