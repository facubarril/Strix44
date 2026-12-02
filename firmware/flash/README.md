# Flashing

Three files, one procedure. No toolchain, no drivers on Linux or macOS.

| File | Flash on |
| --- | --- |
| `strix44_left-nice_nano_v2-zmk.uf2` | left half |
| `strix44_right-nice_nano_v2-zmk.uf2` | right half |
| `settings_reset-nice_nano_v2-zmk.uf2` | either half, when you need a clean slate |

## Procedure

1. Plug the half into USB.
2. **Double-tap the reset button.** The board reboots into its bootloader and a
   drive called `NICENANO` shows up.
3. Drag the `.uf2` onto that drive. The board flashes and reboots by itself; the
   drive disappears.

Do the left half first, then the right. There is no order dependency in the
firmware, but flashing the central first means it is already listening when the
peripheral comes up.

If the drive does not appear, the double-tap was too slow or too fast. It is a
double tap, not a long press: two short presses inside about half a second.

## Pairing

The two halves find each other on their own the first time they boot with the
same firmware. If they do not:

1. Flash `settings_reset` on **both** halves.
2. Flash the real firmware back on both.
3. Power-cycle both (power off, power on).

`settings_reset` wipes the stored BLE bonds and the ZMK Studio edits. The
keymap reverts to the compiled-in default, which is what you want when a board
is in a weird state.

To pair with a new computer, hold the `BT_CLR` key on the `LOW` layer, then use
`BT_SEL 0` … `BT_SEL 4` to pick a profile.

## Charging

**The power button must be latched on to charge.** It sits in series with the
battery, so with it off the cell is not connected to the charger at all. A
nice!nano stops charging on its own at 4.2 V, so leaving it plugged in overnight
is safe.

The charge LED is on the board, not on the case, so you may not see it once the
keyboard is assembled. Charging from a wall adapter takes about 2.5 hours from
half charge.

## ZMK Studio

Connect the **left** half and open [zmk.studio](https://zmk.studio) in a
Chromium-based browser (Chrome, Edge or Brave) — or install the desktop app from
[zmk.studio/download](https://zmk.studio/download). You can edit the layers live
and the changes are stored on the board. This is the recommended way to change
the layout: no rebuild, no flash.

Over USB, pick the serial port. Over Bluetooth, pair the left half as usual and
connect Studio to it over BLE — the desktop app does that on any platform, the
web app only on Linux.

The `RAI` layer has a `studio_unlock` key on both thumb clusters, in case the
editor asks you to unlock.

## The trackpad, after flashing

Flashing does not reset the trackpad. The Pinnacle has its own 3.3 V rail and
keeps its registers through a reset button press and a USB unplug. If you are
flashing to pick up a trackpad driver change, finish with a real power cycle:

```
unplug USB → power off → wait 5 s → power on
```

Skipping that step is the difference between the fix applying and the sensor
staying awake all night.

---

*Written with AI assistance, like the rest of the docs here. It may contain
mistakes: check it against your own build.*
