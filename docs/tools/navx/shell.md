# New firmware

> A new look for the whole unit: the stock modules that do the work stay,
> the screens you use are replaced. Work in progress — nothing to install yet.

The [car functions](./carbus) add screens to BMW's software. This goes
further. What if the MENU, the radio screen, the settings and the pop-ups
were all ours, drawn the same way, and the stock parts — the kernel, the
drivers, the I-Bus plumbing — just kept doing their job underneath?

That's the plan. Today it's a working mockup called shellx: it runs as an
app from the Apps menu, in the emulator and on a real unit, with made-up
data where the real data isn't wired yet. The screenshots below come
straight from the emulator, pixel for pixel.

![shellx's home screen in an E46](/navx/shell/advert-v8.jpg)

*A mockup: the car photo is retouched and the screen is pasted in. The
screen itself isn't drawn by hand, though — it's shellx's real output,
captured from the software running in the emulator.*

And here it is on a real unit:

<div style="position:relative;padding-top:56.25%;margin:1em 0">
  <iframe src="https://www.youtube-nocookie.com/embed/w4YjZ5OKI8k?start=44" title="shellx running on a real MK4 unit" style="position:absolute;inset:0;width:100%;height:100%;border:0" allow="accelerometer; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

[Watch on YouTube](https://www.youtube.com/watch?v=w4YjZ5OKI8k&t=44s)

## Two flavours

Not everyone wants the same thing, so the firmware comes in two.

**Classic** keeps BMW's software as it is and adds what NAVX already does:
apps, updates over the serial port, the car screen. BMW's navigation stays,
and so do the OpenStreetMap discs we're building for it.

**Modern** replaces BMW's screens with these. The stock modules the unit
needs keep running; the rest is ours. Full GPS navigation isn't in it —
your phone does that better, and I'd rather not pretend otherwise. What's
there instead is a GPS page (below).

## Home

The menu sits on the left, the selected function on the right, live:
Audio, Car, Phone, Apps, Games, Television, Navigation, Diagnostics and
Settings.
Seven rows fit; the list scrolls for the eighth, with a marker on the
right. Phone and Television only show up when the car actually has them —
a phone module (or, later, our ESP32 dongle) or a TV module heard on the
bus. Pressing Television switches to the TV picture the way the stock unit
does, and MENU brings the shell back.

![Home: the menu and the radio beside it](/navx/shell/home.png)

On Settings, the right side sums up what's set: day and night, the theme,
the language, the units, the Bluetooth changer, the Link and the version.
It's for reading only; press to open the settings themselves.

![Home › Settings: what is set, at a glance](/navx/shell/home-settings.png)

## Turn and press, nothing else

Everything works with the knob alone: turn to move, press to choose.
MENU always takes you home, as on the stock unit. Back is not a button —
it's the first stop on every screen, the ‹ next to the title, so you turn
to it and press. There's nothing you have to hold.

One shortcut, on Home only: **hold the knob** for a second and the quick
actions open: **Day / Night** (overrides the light sensor) and **Monitor
off** (the screen goes dark; press the knob or MENU to bring it back,
and the parking view still comes up) and **Restart** (press it twice; the
same as Settings › Restart, which waits while an update is being
written). Back, MENU, or five seconds close them. Home doesn't show a hint for it, to stay clean, so this is the place
it's written down.

![Quick actions on Home](/navx/shell/quick-actions.png)

Why so strict? Because three inputs are easy to get from somewhere else.
The steering-wheel buttons could drive the same screens later, without a
second way of doing things.

## Split or full screen

A function opens beside the menu or on the whole screen, whichever suits
it, and the expand icon switches between the two. Back steps up one level:
full, split, home.

## Audio

The radio screen is a display, not a remote. The BMBT's own buttons already
tune, seek and store presets, and they go to the radio directly — so the
screen doesn't repeat them. It shows what the radio reports and nothing it
doesn't: a large frequency, the band and which preset is playing. A row
of preset boxes would only repeat the buttons, so it isn't there.

The radio's own CD player and the CD changer are two sources, and the
shell keeps them apart. The changer's screen (the CDC tab, or BT when a
Bluetooth adapter takes its place) shows the disc, the track and how many
discs the magazine holds; there's no CD text, because the changer doesn't
send any. The built-in player (the CD tab) shows its track: from the player's own
status on the bus, or else from what the radio writes on its display
("TR 01"), or that no disc is in.
Radios that send their "now playing" as a screen title, with the band and
preset in the header, show the same way, on FM and on AM (medium and long
wave too, in kHz); while the radio isn't playing, the page says "No title
from the radio", and when you switch it off, "Radio off".

The radio's own screens show on the Audio page when the radio sends them,
under its frequency and header, and close when the radio closes them:
TONE (balance, fader, treble and bass, with the row the radio is setting),
SEL (seek low or high sensitivity, scan, manual tuning) and INFO (the
radio's list, such as TP and RDS; the dial picks a row and the radio acts
on it). The BMBT's buttons still do the work; the screen shows what the
radio reports.

![The radio on the full screen](/navx/shell/audio-full.png)

![The CD changer](/navx/shell/audio-cd.png)

![The radio's own CD player](/navx/shell/audio-radio-cd.png)

Adapters that pose as the CD changer, BlueBus-style ones for example, can
put a menu of their own on the nav. That works here too, drawn in the
same style: their title, their status fields and their list. Picking
from the list follows once the shell may send to the car; for now it
shows the menu only.

The INFO and SELECT buttons on the wide monitor stay the radio's, as on
the stock unit: the shell leaves them alone. If the monitor switches
itself off because it got too hot, a note says so.

![An adapter's own menu](/navx/shell/radio-screen.png)

Tune the radio or skip a track while you're on another screen, and a
short note at the bottom shows what's playing now for three seconds. The
knob keeps working on the screen underneath; press to open Audio. It
gives way to parking, doors and messages, and Settings › Audio overlay
turns it off. When the radio retunes by itself (to a stronger
frequency of the same station), no note shows.

![A new station while on the Car screen](/navx/shell/audio-note.png)

Press TONE or SELECT on the radio while you're on another screen, or in
an app, and a panel over the lower half shows what the radio is setting:
bass, treble, fader and balance as bars (the one the knob changes
framed), or the search mode. The radio takes the knob itself while its
menu is open, so the screen underneath doesn't move. The panel goes when
the radio closes its menu, 8 seconds after the last change, or on MENU.
Over parking it's a small panel between the distance arcs. On the
radio's own screen nothing changes.

![The radio's TONE menu over the I-Bus monitor](/navx/shell/tone-overlay.png)

The same note at the bottom shows the volume when you turn it, on the
BMBT or the steering wheel, on any screen including Audio: which way, and
by how many steps. The radio sets the volume and doesn't say the level,
so the note can't show one. It also says "Radio off" when you switch the
radio off, and "Radio on" with what plays when it comes back.

## Car

The car and the on-board computer are one place, in five parts. **Status**:
doors, windows, the sunroof, boot and bonnet, the lock and the lights. **Trip**: range, consumption, average
speed, arrival, the speed limit and the stopwatch — the cluster's own
values. Opening Trip asks the cluster for them, as the stock Computer page
does; recalculating, setting the limit and running the stopwatch go to the
cluster too. Anything the car hasn't sent yet shows as –; the shell never fills in values of its own. Without carbus's I-Bus ring on the unit nothing from the car can come in, and Car and Audio say "No car data". **Data**: coolant, battery, outside temperature, speed and revs.
**Comfort**: the comfort features NavX's carbus does for the car, each
turned on or off and set up here: the comfort blinker (how many blinks a
tap gives) and the parking lamps with the key on (see [carbus: Comfort
features](./carbus#comfort-features)). Only what your car's carbus can do
is listed; every feature is off until you turn it on. A change shows
"Saving…" until carbus has kept it on the unit. Without NavX's carbus from
the flash the page says so. The car's own choices (the door note, the PDC view, the
body, the speed units) are in Settings, with everything else.
**Coding**: opens the Coding app, an app of its own on the unit's
flash; without it the tab says to install it. It shows the unit's own coding and lets you change a few of its
settings. The country code offers only the values we've checked on a
unit: Standard, Emergency (a red Emergency row in MENU) and Warning (a
driver warning page at start); any other value shows as "other" and is
kept as it is. Nothing is written until you apply. Applying lists every change
first; a risky one asks a second time and says what could stop working.
The unit then restarts and asks "Keep the new coding?" with Undo
selected; if you don't keep it within a few seconds, the old coding comes
back by itself. The coding of the car's light module, body module and PDC
can be read and shown, never changed; each read asks before it talks to
the module. It needs NavX's carbus from the flash.

![Car › Comfort](/navx/shell/car-comfort.png)

![Car: doors, windows and the lock](/navx/shell/car-status.png)

![Car: the trip values](/navx/shell/car-trip.png)

The car on these screens is your body, picked in Settings: twelve of
them — the E46 Sedan, Coupé, Convertible, Touring and Compact, the E39
Sedan and Touring, the E38, X5, Z8, X3 and Z4 — each at its real length
and width, with the right doors, roof, tailgate or open cockpit. The
outlines are traced from plan-view blueprints by
[getoutlines.com](https://getoutlines.com) (CC BY 4.0); only the
coordinates are kept.

NavX Control can also install drawn bodies, made in tools.navx's Bodies
tool. The first is an E46 Touring, drawn in more detail. A drawn body
lists first in Settings › Body. On Car › Status it shows open doors swung
out in red, an open bonnet or tailgate in yellow, and short rays at the
lamps when the lights are on. PDC uses its own smaller drawing. A
sunroof shows only while it's open, so cars without one never show it.

![Car › Status with a drawn body: two doors and the tailgate open, the lights on](/navx/shell/body-file-status.png)

![PDC with a drawn body](/navx/shell/body-file-pdc.png)

![E38](/navx/shell/body-e38.png)

![E39 Touring](/navx/shell/body-e39-touring.png)

![X5](/navx/shell/body-e53-x5.png)

![Z4](/navx/shell/body-e85-z4.png)

## Phone

![Phone: Notifications, Contacts and Favourites beside the menu](/navx/shell/phone.png)

One Phone page, whatever the phone is. A phone module in the car — BMW's
or a BlueBus — builds its own screens and sends them as text for the
stock nav to draw; it doesn't hand over contacts as such. Modern reads
those screens instead and fills its own: the directory becomes
Contacts, the phone's top-8 becomes Favourites, and the call shows who,
the state and the time. Picking a contact makes the phone hold it, and
the TEL button dials, as in the stock software. A screen we can't map
yet shows as a plain list.

![Contacts](/navx/shell/contacts.png)

![A contact with several numbers](/navx/shell/contact-numbers.png)

With a NavX Link up, Phone is on Home too, also without a phone module
(the car's own phone wins when there's one). The Link Lite brings the
iPhone's notifications, so its Phone page has Notifications: messages,
mail and the calls among them: a missed call, or one ringing now, with Answer and Decline.
Each row's icon says what it is: an envelope for a message (an SMS, a
chat, a mail), the phone for a call or voicemail.
It says plainly that there's no phonebook or dialling: the Lite shows
the phone's notes only. The full Link will add the phonebook and recent
calls. All of it works with the knob; the steering-wheel buttons will
be a shortcut on top, never the only way.

![Phone through the Link Lite: Notifications with a missed call, a mail and an SMS](/navx/shell/link-phone.png)

*The phone-module screens above are a mockup from the emulator, with
made-up names.*

## Settings without holding buttons

Press a value and its choices appear beside it, with Cancel at the end.
Turn to choose, press to take it. Leave it for 15 seconds and nothing
changes. What you choose is kept on the unit: a restart or a night parked
brings the same settings back. Restart and the Tests page aren't kept.

**Notification sound** is the sound when a phone notification comes
through the NavX Link: Off, Chime, Soft or Bells. It plays through the
nav's own audio, the way the guidance speaks, at the radio's volume.
Choosing one plays it once. The sounds are our own; nothing of BMW's
audio is used.

The clock and dates follow the car: when the instrument cluster is set
to the 12-hour clock or month/day dates (the stock Set screen's Clock
and Date), NavX's status bar and apps show them that way too.

**Clock** (24 h or 12 h) and **Date** (dd.mm or mm/dd) set them in the
car, as the stock Set screen does: the cluster changes, and NavX
follows. Like stock, picking 12 h also switches the date to mm/dd, and
24 h back to dd.mm; Date can then be changed on its own. Your other
cluster settings (distance, consumption, temperature) stay as they are.

**Brightness** sets the screen's brightness the way the stock Set
screen does, from −10 to +10: each step goes to the board monitor at
once, and Cancel puts the last value back.

**Sound volume** is how loud our sounds play. **Nav**, the default,
follows the nav's own volume (the stock Navi. volume, which the
guidance uses); 1 to 15 sets one of its own. The radio plays our
sounds at that volume, the way it plays the guidance. Each step plays
the chime while you choose, as the stock volume setting does. A sound starts a moment after it's asked for (the
radio switches over first). A sound never cuts into the guidance: asked while it
speaks, it plays right after.

**Tests** has its own page: Message, Door note, Park distance and
Bluetooth track each show made-up content at a press. Bluetooth track
puts a made-up track in the bottom note, whatever is playing. Sound
plays the notification sound (or Chime) and says what happened: Played,
or why not (a sound is already playing, the sound file isn't on the
unit, or the unit's NavX needs an update).

![Settings › Tests: the door note](/navx/shell/settings-demo.png)

**Input** says what a game pad's buttons and a keyboard's keys do on the
unit, once they're paired with the NavX Link. They work straight away:
the pad's d-pad turns the knob, A presses it, B goes back a screen,
Start and the Xbox button are MENU; on a keyboard, the arrows turn,
Enter presses, Esc goes back, Home is MENU. To change one, pick **Learn
a key**, press the button or key, then choose what it does (Knob left or
right, Press, MENU, MENU hold, Back, or nothing). **Reset to defaults**
puts every key back. Holding a turn key keeps turning; holding the press
key for a second is a long press, like the knob. Apps on their own
screen (EDIABAS, the I-Bus monitor) take the same keys. A game (NES)
takes its pad for itself while it runs; the Xbox button still gets you
out.

![Settings › Input](/navx/shell/settings-input.png)

**Link** is the NavX Link board on the unit's t1 port. The first row
names it (Link Lite or Link) with its firmware version, and the help
beside it gives its Wi-Fi access point. Below it:

- **Wi-Fi** on or off. Off also takes the Link's access point away, and
  NavX Control over Wi-Fi with it; over USB it stays.
- **Bluetooth** on or off.
- **USB port**: what the Link's USB-C port gives an app on a computer:
  the unit's console, the I-Bus, the K-line, or nothing (see
  [the USB-C port](./link#the-usb-c-port)). While an app has it open,
  the row says "in use". A Link whose firmware doesn't report it shows
  "—".
- **Discoverable** for 2, 5 or 10 minutes, so a phone or a gamepad can
  find the Link and pair. The row counts the minutes left.
- **Devices** counts the paired ones and the ones the last search found.
  The devices themselves are in the panel beside the list, not rows of
  their own. Press the row and the panel takes the focus: **Search**
  looks for what's near that can pair, a found device pairs at a press,
  and a paired one (connected or not) offers Connect or Disconnect, and
  Forget. **‹ Back** (or the back button) returns to the list.

Each change goes to the Link and shows its answer ("Paired", "Wait: the
Link is busy", why it failed). The K-line comes first: while a
diagnosis tool uses it, a change waits and the row offers **Send anyway**,
which interrupts the K-line to send it. Without a Link the page says "No Link";
a unit whose navxd is too old to talk to the Link says it needs an
update.

While a computer records the I-Bus through the unit (NavX Control's
I-Bus tab, see [Capturing the I-Bus](./user#capturing-the-i-bus)), the
page has one more row, **I-Bus on t1**, with or without a Link: press it
to stop the stream. In raw mode (an I-Bus app has the cable), Home ›
Settings says so too, and the Link can't be changed until it's stopped;
a unit restart always ends it.

![Settings › Link: the devices in the side panel after a search](/navx/shell/settings-link.png)

![Setting the speed limit](/navx/shell/settings-edit.png)

**Language** is a setting too: Unit follows the nav's own language, or
pick English, Polski or Deutsch. Apps follow the same choice, and numbers,
dates and units come from Settings, not from the language.

**About**, the last row, shows the NavX version on the unit and who
built it.

**Service**: hold MENU for 8 seconds on Settings, as on the stock unit's
Set screen. The page shows the software, what the shell hears on the bus
(which modules, carbus's data), GPS and the car's sensor values, for
checking a car or a bench.

![Settings › About](/navx/shell/about.png)

## Navigation, honestly

Instead of route guidance, a GPS page: your speed in large numbers, heading on a compass,
coordinates, altitude and satellites, from the unit's own GPS receiver
(Settings › GPS receiver turns it off). Without a fix it says "No GPS fix".
Coming later: saving places (home, the car park, wherever) with an arrow
and the distance to them, and a trip log you can copy off over the serial
port; the picture shows the demo's made-up places.

![The GPS page](/navx/shell/gps.png)

## Diagnostics

The tools that are on the unit: the apps on the disc's list and the ones
loaded into the unit's flash or memory that are marked as diagnosis tools
(`diag` in the apps list; Engine, INPAX, the I-Bus monitor and the system
monitor are). They're listed here only, and every other app under Apps
only. Background services, marked hidden, aren't shown anywhere, and
neither are apps marked `classic` (listed by the Classic launcher only,
such as Coding, which the shell opens from Car › Coding). Nothing
is listed that isn't there; with none it says "No tools installed". Tools that talk to the car over the K-line
(INPA, coding, ECU flashing) need the diagnosis cable.

MENU leaves a tool and the shell goes home at once; the tool gets up to
4 seconds to finish (Engine, for one, first stops an actuator test that's
running) before it's ended.

![Diagnostics: the tools on the unit](/navx/shell/diagnostics.png)

## Apps on the unit

Apps, Games and Diagnostics list what the unit has: the apps on its flash,
then the ones on the disc in the drive, marked **on CD**. An app's disc's
list says which of the three it goes in. Press an app to start it.

Hold the knob on an app for its menu:

- **On the flash:** Start, App info, Uninstall (press twice: it asks
  first), and what the disc offers for it, if the disc has it too:
  **Update to** a newer version, **Downgrade to** an older one (asks
  first), **Reinstall** the same version, **Replace from CD** when a
  version isn't known (asks first), or **Installed** when the disc's is
  the same. A newer one on the disc shows in the list as **update on CD**.
- **On the disc only:** Install to flash (with its size and the free
  flash), Start from CD, App info.

App info shows the version, the size, what the app needs (a game pad,
the K-line cable…) and a line about it. Installing copies the app from the
disc to the flash, checks it, and keeps the old state if anything fails or
the power goes; the app is there at once, no restart. A running app can't
be removed or replaced. This is also how apps get onto a unit after the
first NavX update: they come on the update disc.

Settings › Apps shows the free flash, the background parts that have no
row of their own, and **Remove CD apps**, which removes every app that
came from a disc (it asks first).

![Hold the knob on an app: its menu](/navx/shell/app-menu.png)

## Games: NES

**NES** (under Games) plays a NES game on the whole screen. You bring
the game: your own ROM, put on the unit. NavX ships none. A game with
battery saves keeps them on the unit between drives. There's no sound.

It plays with game pads only. The knob and the BMBT buttons don't play.
Pair a Bluetooth pad with the NavX Link Lite or Link (Settings › Link ›
Devices), or use NavX Control's pad input from a computer. The first two
connected pads are players 1 and 2. With no pad connected, the game
waits on a **Connect a game pad** screen and starts once a pad connects.
If a pad drops out mid-game, the game pauses on the same screen. On a
unit whose NavX can't read pads yet, the screen says so.

MENU ends the game and takes you back to the shell.

## Update discs

A BMW software update disc works with Modern too: put it in while the unit
runs, or leave it in and switch on, as with the stock software. Modern
checks that the disc is for this unit (its own software set) and carries a
version the installer would load: another version than the installed one.
Then it says "Updating from the disc", and about five seconds later the
unit restarts into the disc's installer, the same way stock does it. A disc
for another set is left alone, and so is a disc with the version already
installed, so a disc left in after its update doesn't start it again.

## Pop-ups, notifications and parking

Door and window notes appear over whatever is on the screen, and reverse
gear brings up the parking distance view. Notifications — an SMS from the
phone, a call or mail, or a note from the firmware itself — arrive the same way: press to
read, turn to dismiss. While you're moving, you only see who it's from;
the text waits until you stop (or a setting says otherwise). What you
missed stays under Phone › Notifications, with a bell and the count in
the status bar. With a phone
module in the car, the nav only learns that an SMS arrived (the phone's
icon), so the note says "A new message on the phone"; message texts come
with our own adapter.

**iPhone notifications** come through the NavX Link Lite once the iPhone
is paired with it (Settings › Link › Discoverable, then allow
notifications on the phone). Each one pops up the same way, with the app
beside the title. A call offers Answer and Decline; other notes offer
Clear when the phone allows it. The answer goes back to the phone, and a
note cleared on the phone leaves the screen and the list. While a
diagnosis tool has the K-line, the note offers Send anyway instead.

![A call from the iPhone, through the Link Lite](/navx/shell/link-call.png)

![A door note](/navx/shell/door-note.png)

![A message arriving](/navx/shell/message.png)

![Parking distance](/navx/shell/pdc.png)

## Day, night and old screens

Every screen has a night version, used after dark. These monitors are
twenty years old — blacks are grey and whites lean warm — so every colour
pair is checked against that, and text stays readable on the real LCD, not
just in a screenshot.

![The radio at night](/navx/shell/audio-night.png)

Prefer a sportier look? Settings has **M inspired**: a thin
light-blue, dark-blue and red stripe under the status bar and a blue
focus, on the same dark background, and it passes the same contrast
checks. A theme is a small file, so more can be added later without a
new firmware: the unit takes up to eight on its flash. NavX Control's
**Themes** tab installs and removes them, shows each one as the unit draws
it, and picks the theme of each set ([NavX Control](./user#themes)).

Each colour set has its own theme: Settings › Set 1 theme and Set 2
theme. Night colours picks the set used after dark; by day the shell uses
the other one, so you can have M inspired by day and the standard amber
at night, or the same theme in both. Each list shows the built-in Default
first, then the themes installed on the unit, with the one in use marked.
With none installed it says so: Default is the only choice. Home ›
Settings shows the theme once when both sets use it, or both names.

![M inspired: home](/navx/shell/home-m.png)

![Settings › Theme](/navx/shell/settings-theme.png)

## The font

The stock fonts are BMW's, and a font scaled down from a computer font
looks mushy at this size — uneven strokes, holes between letters. So the
text is drawn in a bitmap font of our own, pixel by pixel on the unit's
400 × 234 grid. It covers the accented letters of the European languages
written in Latin script — Polish, Czech, Hungarian, German, French, Nordic
and the rest — and names that don't fit end in "…" rather than shrinking.

The apps use the same font. It's one part in the unit's flash, shared by
all of them, not a copy inside each app, which keeps every app about 20 KB
smaller. An app started on a unit without that part doesn't open; its log
says the font part is missing (exit status 221). A NavX update installs
it.

## Alongside BlueBus

A car may already have a [BlueBus](https://www.bluebus.dev/). The new
firmware must never fight it:

- It plays the CD changer or the phone on the I-Bus only when nothing
  else answers there, so an installed BlueBus keeps both roles. With
  BlueBus playing, the Audio page shows Bluetooth and BlueBus's track text.
- Features both can do (comfort indicators, welcome and follow-me-home
  lights, auto lock, cluster texts) are off on our side, with the hint
  "BlueBus does this", once BlueBus is detected or Settings › "BlueBus
  installed" is on. The user can still switch ours on.
- It never writes to the cluster's number display while BlueBus does.

*Planned: how BlueBus is recognised on the bus is being worked out; none
of this has run in a car with a BlueBus yet.*

## For developers

Apps draw inside the same frame: the shell owns the status bar, the knob
and the pop-ups, and an app draws its area. The guidelines, the SDK and
the API are documented at [sdk.navx.bimmerz.app](https://sdk.navx.bimmerz.app).

If you have ideas for a screen, let me know.
