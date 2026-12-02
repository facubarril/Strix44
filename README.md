# Strix44

<p align="center">
  <img src="assets/strix44-pair-angled.jpg" alt="The two halves of the Strix44: a light blue left half with an encoder knob and an orange right half with a Cirque trackpad, both with white keycaps" width="100%">
</p>

**Strix44** is a 44-key split keyboard: three rows of six columns plus four thumb
keys per half, hand-wired, wireless, and 3D printed. The right half carries a
Cirque trackpad; the left half has a rotary encoder.

Everything you need to build one is in this repository: the STLs, the editable
CAD, firmware you can flash today and the ZMK config you can change tomorrow.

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
  - [Trackpad](#trackpad)
  - [Encoder](#encoder)
  - [Battery and power switch](#battery-and-power-switch)
- [Keymap](#keymap)
- [Trackpad power](#trackpad-power)
- [Credits](#credits)
- [License](#license)

## Specs

| Spec | Value |
| --- | --- |
| **Layout** | 3×6 + 4 thumbs per half, 44 keys total, Corne-style stagger |
| **MCU** | nice!nano v2 (nRF52840), one per half |
| **Firmware** | ZMK v0.3, wireless split over Bluetooth LE |
| **Pointing** | Cirque Pinnacle TM040040 trackpad, SPI, right half |
| **Encoder** | EC11 with push button, left half |
| **Switches** | Gateron low-profile, MX-compatible stem (standard MX keycaps fit) |
| **Case** | 3D printed, M3 heat-set inserts, 165 × 111 × 14 mm per half |
| **Battery** | 250 mAh LiPo per half |
| **Layers** | 3, editable in ZMK Studio over USB |

## Repository layout

```
stls/        3D printable parts, ready to slice
  L/  R/       case parts per half
  keycaps/     keycaps + the OrcaSlicer project
originals/   editable CAD (STEP and SolidCraft .sc)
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
| 2 | 250 mAh LiPo pouch cell | `lipo 250mah jst ph 2.0` | [AliExpress](https://www.aliexpress.com/w/wholesale-lipo-250mah-jst-ph-2.0.html) · [Adafruit](https://www.adafruit.com/search?q=lipo+250mah) |
| 44 | Gateron low-profile switches, MX-compatible stem | `gateron low profile 2.0 switch` | [AliExpress](https://www.aliexpress.com/w/wholesale-gateron-low-profile-2.0-switch.html) · [Mechboards](https://mechboards.co.uk/) |
| 44 | 1N4148 diodes | `1n4148 diode do-35` | [AliExpress](https://www.aliexpress.com/w/wholesale-1n4148-diode.html) · [LCSC](https://www.lcsc.com/search?q=1N4148) |
| 1 | Cirque TM040040 trackpad (Pinnacle) | `TM040040` | [Mouser](https://www.mouser.com/c/?q=TM040040) · [AliExpress](https://www.aliexpress.com/w/wholesale-cirque-trackpad-40mm.html) |
| 1 | EC11 rotary encoder with push button | `ec11 encoder switch` | [AliExpress](https://www.aliexpress.com/w/wholesale-ec11-encoder-switch.html) · [LCSC](https://www.lcsc.com/search?q=EC11) |
| 1 | SPDT slide switch, for power | `ss12d00 slide switch` | [AliExpress](https://www.aliexpress.com/w/wholesale-ss12d00-slide-switch.html) |
| 2 | JST-PH 2.0 plug for the battery | `jst ph 2.0 2 pin` | [AliExpress](https://www.aliexpress.com/w/wholesale-jst-ph-2.0-2-pin.html) |
| 10 | M3 × 3 × 4 heat-set inserts (5 per half) | `m3 heat set insert 3x4` | [AliExpress](https://www.aliexpress.com/w/wholesale-m3-heat-set-insert-3x4.html) |
| 10 | M3 × 7 mm screws | `m3 7mm screw` | [AliExpress](https://www.aliexpress.com/w/wholesale-m3-7mm-screw.html) |
| — | 24–28 AWG wire, solder, optional 2.54 mm headers | `28 awg silicone wire` | [AliExpress](https://www.aliexpress.com/w/wholesale-28-awg-silicone-wire.html) |

The links are searches, not specific listings: stock and prices move, and most
of these parts come from many sellers. Swap in the exact listing once you find
one you like.

### Sourcing notes

- **Switches.** Gateron low-profile exists in two generations with different
  stems. You need the one with the **MX-compatible stem**, the same one MX
  keycaps fit; the older generation uses a smaller stem and the keycaps here
  will not seat. If the listing does not say "MX compatible", assume it is not.
- **Trackpad.** It must be the **Pinnacle** ASIC. The 40 mm round GlidePoint
  modules also exist in I2C-only and older-controller variants, which the driver
  will not talk to. Check that the listing says SPI, and check what comes in the
  box: most ship as a bare flex cable, so you need either a 12-pin 0.5 mm FFC
  connector or a steady hand to solder the flex directly.
- **Battery.** Cheap pouch cells often arrive with the JST-PH wires swapped.
  Check the polarity with a multimeter before plugging anything in; reversed
  polarity destroys the nice!nano. Also measure the cell, "250 mAh" packs vary
  a lot in size and the bay is not generous.
- **Inserts.** The pockets are 3.8 mm, so a 4 mm insert is a press fit before
  you melt it in. Too loose and it spins; too tight and it cracks the boss.
- **Diodes.** Either package works. Through-hole is easier for a hand-wired
  build; SMD works if you bend the legs flat against the switch.
- **Inserts and screws.** Each half has five M3 insert positions: three hold
  the switch plate down, and two in the base are free for angled feet or other
  accessories. Only the three are needed to close the case, so the 10 + 10 in
  the table covers both halves with spares.

## Build

### 1. Print the parts

Each half needs a base, a switch plate, and the two button caps. The left half
adds the encoder knob, the right half the trackpad stopper — see
[`stls/README.md`](stls/README.md) for the per-half list, orientation and
support notes.

Keycaps are printed from the OrcaSlicer project in `stls/keycaps/`. One half is
23 caps (22 keys plus a spare) on two plates; print the project twice.

### 2. Wire it

This is the part that decides whether the keyboard works. Read
[Wiring](#wiring) below before you pick up the iron. If you have never soldered
a keyboard, watch Joe Scotto's
[hand-wiring walkthrough](https://www.youtube.com/watch?v=hjml-K-pV4E&list=PLBD2IS_t_iWa8je2CEx1DR3BNfuu5ajdQ&index=1&t=732s)
first — it covers tinning, diode orientation, and how to keep the matrix tidy.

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

Solder the switches into the plate, then screw the plate to the base with three
M3 × 7 mm screws per half into the heat-set inserts.

<p align="center">
  <img src="assets/right-half-plate.jpg" alt="The right half with its switch plate screwed onto the base, three M3 screws visible" width="100%">
</p>

The battery and the nice!nano sit in the base; the trackpad is held by the
stopper on the right half.

## Wiring

Each half is an independent 4×6 matrix, and both halves use the **same pins in
the same order**: `D0` is the index column and `D5` the pinky on both. What
changes is only the order the columns are listed in the devicetree — the left
overlay lists them backwards — because the two halves are physically mirrored.
Solder them the same way and the firmware takes care of the rest.

<p align="center">
  <img src="assets/wiring-matrix.svg" alt="Matrix pin map: rows D6 to D9, columns D0 to D5" width="100%">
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

### Trackpad

The trackpad lives on the right half and talks SPI. It is the only part with no
reset line, which matters later (see [Trackpad power](#trackpad-power)).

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

The encoder is on the left half only, and it is not part of the matrix:

| Encoder | nice!nano | |
| --- | --- | --- |
| `A` | `D19` | |
| `B` | `D20` | |
| push, one leg | `D21` | read with a pull-up |
| `C` (common) | `GND` | |
| push, other leg | `GND` | |

The push button is wired as a direct GPIO key in the shield overlay, so it gets
its own matrix position, `RC(4,0)`, outside the 4×6 grid. In the keymap it is
bound to `C_MUTE`, so pressing the knob mutes the host.

### Battery and power switch

The switch goes **in series with the battery positive**:

```
battery +  ──[ slide switch ]──  B+ pad
battery −  ─────────────────────  GND pad
```

Do not use the JST connector on the board together with a switch: the connector
and the `B+`/`GND` pads are the same net, so the board would stay powered with
the switch off. Pick one. The `B+`/`GND` pads are the ones that let you switch
the power.

## Keymap

Three layers: `BAS`, `LOW` and `RAI`. The `LOW` layer holds the number row and
the Bluetooth controls, `RAI` holds the symbols.

```
|  TAB |  Q  |  W  |  E  |  R  |  T  |   |  Y  |  U   |  I  |  O  |  P  | BKSP |
| CTRL |  A  |  S  |  D  |  F  |  G  |   |  H  |  J   |  K  |  L  |  ;  |  '   |
| SHFT |  Z  |  X  |  C  |  V  |  B  |   |  N  |  M   |  ,  |  .  |  /  | ESC  |
                |LALT | GUI | SPC | LWR |   | RSE | ENT  | ALT |RGUI |
```

The thumbs on the left are `LALT`, `LGUI`, `SPACE`, `LWR` from outside in; on
the right, `RSE`, `ENT`, `RALT`, `RGUI` from inside out. The encoder's push
button is the ninth position of that bottom row: `MUTE`.

The encoder does volume up and down on every layer, and its push button is
`C_MUTE` on every layer.

You do not need to edit the keymap file to change the layout: connect the left
half over USB, open [ZMK Studio](https://zmk.studio), and edit the layers live.
Changes are stored on the board. The file in `firmware/config/config/strix44.keymap`
is the compiled-in default, used on a fresh flash or after a settings reset.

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

## License

Everything in this repository is released under
[CC BY-NC-SA 4.0](LICENSE): you may share and adapt it for non-commercial
purposes, as long as you credit the author and keep the same license.

The keycap models are a remix of the Nijuni keycaps by Dr. Agon Smith. If you
reuse them, follow the original's license as well.
