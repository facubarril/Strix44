# Strix44 - Handwired, Wireless, Split keyboard

<p align="center">
  <img src="assets/strix44-main.jpg" alt="The two halves of the Strix44: a light blue left half with an encoder knob and an orange right half with a Cirque trackpad, both with white keycaps" width="100%">
</p>

**Strix44** is a 44-key split keyboard: three rows of six columns plus four thumb
keys per half, hand-wired, wireless, and 3D printed. The left half has a rotary
encoder; the right half has a Cirque trackpad. Both halves are prepared for an
encoder, so the trackpad is optional.

Everything you need to build one is in this repository: the STLs, the editable
CAD, firmware you can flash today and the ZMK config you can change tomorrow.

This is a non-commercial, source-available project. You are welcome to build,
study and adapt it under the license and third-party notices below.

Once it is built you do not reflash it to change the layout: the keymap is
live-editable from [ZMK Studio](https://zmk.studio) over USB.

> [!NOTE]
> **Written with AI.** The text of these READMEs and the firmware (the ZMK
> config and the trackpad driver patch) were produced with the help of an AI
> assistant, working from the author's design, measurements and testing on a
> real build. The hardware, the CAD and the BOM were checked against that build,
> but mistakes can still slip through: verify pinouts and part numbers before
> you order or solder. If you find an error, open an issue.

## Contents

- [Specs](#specs)
- [Repository layout](#repository-layout)
- [Bill of materials](#bill-of-materials) · [Sourcing notes](#sourcing-notes)
- [Build](#build)
  - [1. Print the parts](#1-print-the-parts)
  - [2. Wire it](#2-wire-it)
  - [3. Flash the firmware](#3-flash-the-firmware)
  - [4. Assemble](#4-assemble)
- [Wiring](#wiring)
  - [Diodes](#diodes)
  - [Trackpad (optional)](#trackpad-optional)
  - [Encoder](#encoder)
  - [Battery, power and reset](#battery-power-and-reset)
- [Keymap](#keymap)
- [ZMK Studio](#zmk-studio)
- [Trackpad power](#trackpad-power)
- [Usermods](#usermods)
- [Credits](#credits)
- [License](#license)

## Specs

<p align="center">
  <img src="assets/strix44-wireframe.svg" alt="Top-view wireframe of one Strix44 half showing the 22-key Corne layout, pointing device area, power switch and reset button" width="100%">
</p>

| Spec | Value |
| --- | --- |
| **Layout** | 3×6 + 4 thumbs per half, 44 keys total, Corne-style stagger |
| **MCU** | nice!nano v2 (nRF52840), one per half |
| **Firmware** | ZMK v0.3, wireless split over Bluetooth LE |
| **Pointing** | Cirque Pinnacle TM040040 trackpad, SPI, right half (optional) |
| **Encoder** | EC11 with push button, left half; the right half takes one too |
| **Switches** | Gateron KS-33 (Low Profile 2.0), MX-compatible stem, 3.2 mm travel |
| **Case** | 3D printed, M3 heat-set inserts, 165 × 111 × 14 mm per half |
| **Battery** | 250 mAh LiPo, 411645 cell (4.1 × 16 × 45 mm), one per half |
| **Layers** | 3, editable live in ZMK Studio over USB, no reflash |

## Repository layout

```
stls/        3D printable parts, ready to slice
  L/  R/       case parts per half
  keycaps/     keycaps + the OrcaSlicer project
originals/   editable CAD (STEP and SolidCraft .sc)
usermods/    modifications shared by other builders
firmware/
  flash/      prebuilt .uf2 files, ready to drag and drop
  config/     the ZMK config: shields, overlays, keymap
assets/      photos and wiring diagrams
```

`stls/` is about 40 MB and `originals/` about 17 MB, almost all of it the
parametric SolidCraft document. Clone shallow (`--depth 1`) if you only want
the STLs.

## Bill of materials

| Qty | Part | Search for | Where |
| --- | --- | --- | --- |
| 2 | nice!nano v2 | `nice!nano v2` | [nicekeyboards.com](https://nicekeyboards.com/) · [Typeractive](https://typeractive.xyz/) · [Mechboards](https://mechboards.co.uk/) |
| 2 | 250 mAh LiPo, 411645 cell (4.1 × 16 × 45 mm) | `lipo 411645 250mah` | [AliExpress](https://www.aliexpress.com/w/wholesale-411645-lipo-battery.html) · [Adafruit](https://www.adafruit.com/search?q=lipo+250mah) |
| 44 | Gateron KS-33 low-profile switches (Low Profile 2.0), MX-compatible stem | `gateron ks-33` | [AliExpress](https://www.aliexpress.com/w/wholesale-gateron-ks-33.html) · [Gateron](https://www.gateron.com/products/gateron-ks-33-low-profile-20-switch-set) · [Keebio](https://keeb.io/products/gateron-ks-33-low-profile-2-0-switches) |
| 44 | 1N4148 diodes | `1n4148 diode do-35` | [AliExpress](https://www.aliexpress.com/w/wholesale-1n4148-diode.html) · [LCSC](https://www.lcsc.com/search?q=1N4148) |
| 1 | Cirque TM040040 trackpad (Pinnacle), optional | `TM040040` | [Mouser](https://www.mouser.com/c/?q=TM040040) · [AliExpress](https://www.aliexpress.com/w/wholesale-cirque-trackpad-40mm.html) |
| 1 | EC11 rotary encoder with push button (a second one if you skip the trackpad) | `ec11 encoder switch` | [AliExpress](https://www.aliexpress.com/w/wholesale-ec11-encoder-switch.html) · [LCSC](https://www.lcsc.com/search?q=EC11) |
| 2 | Latching push button, 8 × 8 mm DPDT (LPB-880), for power | `lpb-880` | [Arlex](https://www.arlex.com.ar/detalle.php?p=LPB-880) · [AliExpress](https://www.aliexpress.com/w/wholesale-8x8-latching-push-button-dpdt.html) |
| 2 | Tact switch 6 × 6 × 5.1 mm, 2 pins, for reset | `tact switch 6x6x5.1 2 pin` | [AliExpress](https://www.aliexpress.com/w/wholesale-tact-switch-6x6x5-1.html) · [LCSC](https://www.lcsc.com/search?q=6x6x5.1%20tact) |
| 2 | JST-PH 2.0 plug for the battery | `jst ph 2.0 2 pin` | [AliExpress](https://www.aliexpress.com/w/wholesale-jst-ph-2.0-2-pin.html) |
| 10 | M3 × 3 × 4 heat-set inserts (5 per half) | `m3 heat set insert 3x4` | [AliExpress](https://www.aliexpress.com/w/wholesale-m3-heat-set-insert-3x4.html) |
| 10 | M3 × 7 mm screws | `m3 7mm screw` | [AliExpress](https://www.aliexpress.com/w/wholesale-m3-7mm-screw.html) |
| — | 24–28 AWG wire, solder | `28 awg silicone wire` | [AliExpress](https://www.aliexpress.com/w/wholesale-28-awg-silicone-wire.html) |

The links are searches, not specific listings: stock and prices move, and most
of these parts come from many sellers. Swap in the exact listing once you find
one you like.

### Sourcing notes

- **nice!nano.** It goes in **without headers**: there is no room in the case for
  a socketed controller. Solder the wires straight to the pads, or use the
  castellated edges if you prefer. If you bought a board with headers already
  soldered on, desolder them before you start.
- **Switches.** Gateron low-profile exists in two generations, and only one fits:
  the **KS-33** (sold as *Low Profile 2.0*). It has a standard MX cross stem, so
  MX keycaps work, and it is what the plate cutouts are sized for. The older
  KS-27 (*Low Profile 1.0*) has a smaller stem and a different footprint, and
  Kailh Choc does not fit either. If the listing does not say KS-33, assume it is
  not.
- **Trackpad.** It must be the **Pinnacle** ASIC. The 40 mm round GlidePoint
  modules also exist in I2C-only and older-controller variants, which the driver
  will not talk to. Check that the listing says SPI, and check what comes in the
  box: most ship as a bare flex cable, so you need either a 12-pin 0.5 mm FFC
  connector or a steady hand to solder the flex directly.
- **Battery.** The bay is cut around the **411645** pouch cell: 4.1 mm thick,
  16 mm wide, 45 mm long, about 47 mm with the wires folded back. Capacity is a
  bad guide here — a "250 mAh" pack in any other size will not fit — so match the
  cell code. Cheap cells often arrive with the JST-PH wires swapped; check the
  polarity with a multimeter before plugging anything in, because reversed
  polarity destroys the nice!nano.
- **Power button.** The LPB-880 is a **latching** push button (press on, press
  again off), 8 × 8 mm, DPDT. It is not a slide switch. You use one pole and
  leave the other three pins unconnected; any 8 × 8 mm latching DPDT button will
  do if you cannot find that exact part.
- **Encoder.** EC11 shafts come in several lengths, and most are too long for
  the knob: the build in the photos uses one with a **15 mm** shaft, cut about
  4 mm shorter with a hacksaw, which leaves about **11 mm**. Yours may end up
  a different length, so the grip of `Encoder Knob.stl` may need adjusting to
  fit it — see [`stls/README.md`](stls/README.md#encoder-knob).
- **Reset button.** A 6 × 6 × 5.1 mm tact switch with **two** legs, soldered
  across the reset pads on the back of the nice!nano. The four-leg version is
  the common one but it does not sit flat on the pads.
- **Diodes.** Either package works. Through-hole is easier for a hand-wired
  build; SMD works if you bend the legs flat against the switch.
- **Inserts and screws.** The pockets are 3.8 mm, so a 4 mm insert is a press
  fit before you melt it in: too loose and it spins, too tight and it cracks the
  boss. Each half has five positions — three hold the switch plate down, two in
  the base are free for angled feet or other accessories — but only the three
  are needed to close the case, so the 10 + 10 in the table covers both halves
  with spares.

## Build

### 1. Print the parts

Each half needs a base, a switch plate, and the two button caps. The left half
adds the encoder knob, the right half the trackpad stopper — see
[`stls/README.md`](stls/README.md) for the per-half list and the print settings.

Nothing needs supports: the only preparation is turning the parts over, and
[`stls/README.md`](stls/README.md) has a screenshot of the plate with every piece
in its print orientation.

Keycaps are printed from the OrcaSlicer project in `stls/keycaps/`, on their
side and with the tree supports already painted. One half is 23 caps (22 keys
plus a spare) on two plates; print the project twice.

### 2. Wire it

This is the part that decides whether the keyboard works. Read
[Wiring](#wiring) below before you pick up the iron. If you have never soldered
a keyboard, watch Joe Scotto's
[hand-wiring walkthrough](https://www.youtube.com/watch?v=hjml-K-pV4E&list=PLBD2IS_t_iWa8je2CEx1DR3BNfuu5ajdQ&index=1&t=732s)
first — it covers tinning, diode orientation, and how to keep the matrix tidy.

> [!IMPORTANT]
> **Solder outside the case.** Whenever you can, place the parts in the base
> without soldering, measure and cut each wire to length, then take everything
> out and solder on the bench. There is little room inside, and the iron melts
> the printed plastic on contact.
>
> The switches are the exception: they are soldered clipped into the switch
> plate, but with the plate off the base. Keep the iron away from the plastic.

Leave a little slack when you measure, enough to open the keyboard with the
plate and the base side by side.

### 3. Flash the firmware

The prebuilt files in [`firmware/flash/`](firmware/flash/) are ready to use:

| File | Half |
| --- | --- |
| `strix44_left-nice_nano_v2-zmk.uf2` | left (central) |
| `strix44_right-nice_nano_v2-zmk.uf2` | right (peripheral) |
| `settings_reset-nice_nano_v2-zmk.uf2` | either, to wipe stored settings |

Double-tap the reset button on the board, wait for the `NICENANO` drive to
appear, and drag the `.uf2` onto it. The board reboots on its own.

Flash the left half first, then the right. They pair automatically; if they do
not, flash `settings_reset` on both and start over.

### 4. Assemble

By this point everything should already be soldered, [outside the
case](#2-wire-it): here you only put the parts in place. Once they are in, screw
the plate to the base with three M3 × 7 mm screws per half into the heat-set
inserts.

<p align="center">
  <img src="assets/right-half-plate.jpg" alt="The right half with its switch plate screwed onto the base, three M3 screws visible" width="100%">
</p>

The encoder sits in its pocket on the floor of the base, with its pins
[straightened flat against the case and its side tabs cut off](#encoder).

The battery and the nice!nano sit in the base; the trackpad is held by the
stopper on the right half.

## Wiring

Each half is an independent 4×6 matrix, and both halves use the **same pins in
the same order**: `D0` is the index column and `D5` the pinky on both. What
changes is only the order the columns are listed in the devicetree — the left
overlay lists them backwards — because the two halves are physically mirrored.
Solder them the same way and the firmware takes care of the rest.

<p align="center">
  <img src="assets/wiring-matrix.svg" alt="Right half matrix: D0 is the index column, D5 the pinky, rows D6 to D9" width="100%">
</p>

The left half is the same matrix, mirrored:

<p align="center">
  <img src="assets/wiring-matrix-left.svg" alt="Left half matrix: D5 is the pinky column, D0 the index, rows D6 to D9" width="100%">
</p>

| Signal | Pins | Notes |
| --- | --- | --- |
| Rows | `D6` `D7` `D8` `D9` | top row to thumb row |
| Columns | `D0` … `D5` | `D0` is the index column, `D5` the pinky |
| Thumbs | rows `D9`, columns `D0`–`D3` | `D0` innermost, `D3` outermost |

The two diagrams below are the same matrix pulled apart: one wire per row, one
wire per column, each ending on its pin of the nice!nano.

<p align="center">
  <img src="assets/wiring-rows.svg" alt="Row wiring: D6 to the top row, D7 to the home row, D8 to the bottom row, D9 to the thumbs" width="100%">
</p>

<p align="center">
  <img src="assets/wiring-columns.svg" alt="Column wiring: D0 to the index column through to D5 at the pinky" width="100%">
</p>

Both diagrams use the right half as the reference, where the columns read left to
right. On the left half the picture is mirrored, but the pin for a given finger
does not change.

### Diodes

Every key sits between its row and its column, with a diode in series. The
matrix is configured as `row2col`, so the current flows **from the row, through
the switch, through the diode, into the column**. The banded end of the diode
(the cathode) faces the column.

<p align="center">
  <img src="assets/wiring-diode.svg" alt="A switch in series with a diode, the cathode band facing the column" width="100%">
</p>

Getting one diode backwards does not break the keyboard — it makes exactly one
key dead while every other key in its row and column works. That is the first
thing to check if a single key does nothing.

### Trackpad (optional)

The trackpad lives on the right half and talks SPI. It is optional: both halves
have the mounting points and the free pins for a rotary encoder, so you can
leave it out and put a second encoder on the right instead.

Doing that is a wiring change plus a small config change: the shipped right-half
firmware has no encoder node. `D19`, `D20` and `D21` are free once the trackpad
is not wired, and the encoder block in `strix44_left.overlay` is the template to
copy into `strix44_right.overlay`.

The trackpad is the only part with no reset line, which matters later (see
[Trackpad power](#trackpad-power)).

<p align="center">
  <img src="assets/wiring-trackpad.svg" alt="Cirque trackpad wiring: VDD to 3V3, GND to GND, SCK to D15, SI to D16, SO to D14, SS to D18, DR to D19" width="100%">
</p>

| Module | nice!nano | |
| --- | --- | --- |
| `VDD` | `3V3` | 3.3 V only |
| `GND` | `GND` | |
| `SCK` | `D15` | SPI clock |
| `SI` | `D16` | MOSI, into the module |
| `SO` | `D14` | MISO, out of the module |
| `SS` | `D18` | chip select, active low |
| `DR` | `D19` | data ready, active high, interrupt |

`SCL`, `SDA` and `B1`–`B3` stay unconnected. Keep the SPI wires short; a long
bundle next to the matrix picks up noise and the trackpad starts reporting
phantom movement.

### Encoder

The encoder is not part of the matrix. It needs three pins, and they are the
same three on either half:

<p align="center">
  <img src="assets/wiring-encoder.svg" alt="EC11 encoder wiring, seen from below: Out A to D19, GND to GND and Out B to D20 on the three-pin side; Switch to D21 and GND to GND on the two-pin side. The two wide side tabs are cut off. A side view shows the pins straightened flat against the base" width="100%">
</p>

| Encoder | nice!nano | |
| --- | --- | --- |
| `Out A` | `D19` | three-pin side, outer pin |
| `GND` | `GND` | three-pin side, middle pin; `C` or *common* in some datasheets |
| `Out B` | `D20` | three-pin side, other outer pin |
| `Switch` | `D21` | two-pin side, read with a pull-up |
| `GND` | `GND` | two-pin side |

**Straighten the pins before you solder.** The encoder sits in a pocket on the
floor of the base, open on the two sides where the pins come out. They ship
pointing down, so bend them outward with pliers until they stick straight out
and lie flat against the case; otherwise the encoder does not sit flat. Do it
gently and only once: the pins snap if you work them back and forth.

**Cut off the two wide metal tabs** on the other two sides. They are only there
to anchor the encoder to a PCB, carry no signal, and get in the way of the
pocket walls. Flush cutters are enough.

**Solder it outside the case.** Put the encoder in its pocket to measure the
wires, then take it out to solder them: the pins end up right against the
plastic of the base.

The two pins on the switch side are interchangeable. `Out A` and `Out B` are
not: if the knob turns the volume the wrong way, swap those two wires.

**Optional: remove the steps.** If you prefer a knob that turns smoothly, without
the clicks (*detents*), they are easy to remove from an EC11. This
[video by DaveandSueB](https://www.youtube.com/watch?v=YYPsISzesLs) shows how. Do
it before you solder the encoder; the wiring and the firmware stay the same.

The `Switch` pin is wired as a direct GPIO key in the shield overlay — on the
left half in the shipped firmware — so it gets its own matrix position, `RC(4,0)`,
outside the 4×6 grid. In the keymap it is bound to `C_MUTE`, so pressing the knob
mutes the host.

### Battery, power and reset

The power button is latching, and it goes **in series with the battery
positive**:

```
battery +  ──[ LPB-880, one pole ]──  B+ pad
battery −  ─────────────────────────  GND pad
```

Press to latch it on, press again to latch it off. It is DPDT, so use one pole
(common plus one throw) and leave the other three pins unconnected.

Do not use the JST connector on the board together with the button: the
connector and the `B+`/`GND` pads are the same net, so the board would stay
powered with the button off. Pick one. The `B+`/`GND` pads are the ones that let
you switch the power.

Solder the buttons and the battery wires [outside the case](#2-wire-it) too:
measure them in place first, then take them out.

The reset switch is a 6 × 6 × 5.1 mm tact switch soldered across the two reset
pads on the back of the nice!nano. The printed `Reset Btn.stl` is the cap that
reaches it through the case, so you can double-tap reset to enter the bootloader
without opening the keyboard.

## Keymap

Three layers: `BAS`, `LOW` and `RAI`. The `LOW` layer holds the number row, the
arrows and the Bluetooth controls; `RAI` holds the symbols.

<p align="center">
  <img src="assets/keymap.svg" alt="The three layers: BAS with letters, LOW with numbers, arrows and Bluetooth, RAI with symbols" width="100%">
</p>

The thumbs on the left are `LALT`, `LGUI`, `SPACE`, `LWR` from outside in; on
the right, `RSE`, `ENT`, `RALT`, `RGUI` from inside out. The small key to the
right of each panel is the encoder push, `RC(4,0)`, outside the matrix: `MUTE`
on every layer, because the other two layers pass it through.

Turning the encoder clockwise raises the volume and counter-clockwise lowers it
on every layer.

You do not need to edit the keymap file to change the layout: see
[ZMK Studio](#zmk-studio) below. The file in
`firmware/config/config/strix44.keymap` is the compiled-in default, used on a
fresh flash or after a settings reset.

## ZMK Studio

The keymap is live-editable, and that is the biggest quality-of-life feature of
this build: no toolchain, no rebuild, no reflash to move a key.

There are two clients, and they come from the same place:

- **Web app:** [zmk.studio](https://zmk.studio) opened in a Chromium-based
  browser — Chrome, Edge or Brave. It needs Web Serial over USB and Web
  Bluetooth for the wireless link; Firefox implements neither.
- **Desktop app:** from [zmk.studio/download](https://zmk.studio/download), for
  Linux, macOS and Windows.

Either way you talk to the **left** half, which is the central. The right half is
a peripheral and has nothing to connect to.

**Over USB** — plug the left half in, pick the serial port, edit. This is the
path that works everywhere, on both clients.

**Over Bluetooth** — pair the left half with the computer as usual, then connect
Studio to it over BLE. The desktop app can do that on all three platforms; the
web app only on Linux. The ZMK docs keep the current
[capability table](https://zmk.dev/docs/features/studio#capabilities).

Every change is written to the board as you make it, so it survives a reboot or
a battery swap.

Two things that trip people up:

- **One endpoint at a time.** If the left half is connected over both USB and
  Bluetooth, Studio and the keyboard should be on the same one. The easy route
  is USB: with the cable in, the keyboard types over USB and Studio is talking
  to that same link.
- **`studio_unlock`.** If the editor says the keyboard is locked, the `RAI` layer
  has a `studio_unlock` key on both thumb clusters. Studio re-locks itself when
  you disconnect.

A `settings_reset` wipes the Studio edits together with the BLE bonds, and the
keymap falls back to the compiled-in default.

## Trackpad power

The trackpad has its own low-power mode and drops to about 40 µA a few seconds
after your finger leaves it. Getting there took a driver fix: the upstream fork
of the Cirque driver wrote `SleepInterval = 255` and woke the sensor back up
right after putting it to sleep, so the right half quietly burned ~28 battery
points overnight while the left half stayed at 100%.

The fix is pinned in `firmware/config/config/west.yml`. Two things to know:

- **The Pinnacle's registers are volatile.** They survive a reset button press
  and a USB unplug, because the sensor has its own 3.3 V rail. Only a real power
  cycle clears them: unplug USB **and** switch the board off for a few seconds.
  Reflashing alone does not apply the new sleep settings.
- **The fix is in the firmware you flash.** If you build from scratch, keep the
  `cirque-input-module` revision in `west.yml` — moving it back to the upstream
  fork brings the bug back.

The full measurement, the register-level explanation and the traps of probing
it with a multimeter are in
[`firmware/config/README.md`](firmware/config/README.md#the-trackpad-bug-that-never-slept).

## Usermods

[`usermods/`](usermods/) collects modifications made by other builders: a
different knob, a new case part, a tweaked keymap, anything that worked on a
real build. If you changed something, open a pull request — see
[`usermods/README.md`](usermods/README.md) for how to add one.

## Credits

- **[Joe Scotto](https://www.youtube.com/@joe_scotto)** — hand-wiring videos.
  The [soldering walkthrough](https://www.youtube.com/watch?v=hjml-K-pV4E&list=PLBD2IS_t_iWa8je2CEx1DR3BNfuu5ajdQ&index=1&t=732s)
  linked above is the one to watch first.
- **[ZMK](https://zmk.dev)** — the firmware, and the nice!nano support.
- **[petejohanson/cirque-input-module](https://github.com/petejohanson/cirque-input-module)**
  — the Cirque driver this repo pins, with the sleep fix on top.
- **Dr. Agon Smith** — the
  [Nijuni keycaps](https://www.printables.com/model/429659-nijuni-ergonomic-sculpted-keycaps-kailh-choc),
  designed for Kailh Choc. The caps in `stls/keycaps/` are a remix for
  MX-compatible stems; get the original if your switches are Choc.
- **[SolidCraft](https://solidcraft.io)** — the parametric CAD in `originals/`.
- **James Barnardo** — the [Longhaul](https://www.dafont.com/longhaul.font)
  typeface used for the keyboard's name on the switch plate.

## License

The original Strix44 hardware design, CAD, STL files, documentation and images
are released under [CC BY-NC-SA 4.0](LICENSE): you may share and adapt them for
non-commercial purposes, as long as you credit the author and keep the same
license.

The firmware includes ZMK, the Cirque driver module and other third-party
components. Those components remain under their original licenses; this
repository does not relicense them. The keycap models are a remix of the Nijuni
keycaps by Dr. Agon Smith. If you reuse them, follow the original's license as
well.
