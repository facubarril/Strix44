# Strix44 — ZMK config

A split, hand-wired, 44-key keyboard: a Corne-style 3×6 layout with four thumb
keys per half, ZMK on nice!nano v2, a Cirque Pinnacle trackpad on the right half
and an EC11 encoder on the left.

This directory is the `zmk-config`: the shields, the overlays, the keymap and
the `west.yml` that pins the trackpad driver.

```
build.yaml                     GitHub Actions build matrix
config/
  west.yml                     west manifest (ZMK + the Cirque driver fork)
  strix44.conf                 settings shared by both halves
  strix44.keymap               keymap and layers
  trackpad_test.keymap         minimal keymap for testing the trackpad alone
boards/shields/strix44/
  strix44.dtsi                 matrix, transform and physical layout
  strix44_left.overlay         central: rows, columns, encoder
  strix44_left.conf            central: Studio, pointing, peripheral battery
  strix44_right.overlay        peripheral: rows, columns, SPI, glidepoint node
  strix44_right.conf           peripheral: pointing + SPI
  strix44.zmk.yml              shield metadata
zephyr/module.yml              board_root, so the shields are found
```

## Hardware

| Part     | Detail                                                                   |
| -------- | ------------------------------------------------------------------------ |
| MCU      | nice!nano v2 (nRF52840), one per half                                    |
| Matrix   | 4 rows × 6 columns per half, `diode-direction = "row2col"`               |
| Trackpad | Cirque Pinnacle (TM040040), SPI at 1 MHz, `dr-gpios` as an interrupt     |
| Encoder  | EC11 with push button, left half (RC(4,0))                               |
| Battery  | 250 mAh Li-ion pouch per half                                            |
| Split    | BLE; the left half is the central, the right one is the peripheral and forwards pointing |

Trackpad pins, mapped to the `pro_micro` aliases:

| Signal    | Alias            | Pin                 |
| --------- | ---------------- | ------------------- |
| SCK       | `pro_micro_sck`  | —                   |
| MOSI      | `pro_micro_mosi` | —                   |
| MISO      | `pro_micro_miso` | —                   |
| CS        | D18              | P1.15               |
| DR        | D19              | P0.02               |
| RST       | —                | not used            |
| 3V3 / GND | —                | 3.3 V from the nice!nano |

The trackpad has no reset line. It only resets on a power cycle (USB unplugged
**and** the power button latched off), because its registers survive as long as
it has 3.3 V.

## Keymap

Three layers: `BAS`, `LOW`, `RAI`. The encoder does volume up and down
(`C_VOL_UP` / `C_VOL_DN`) and its push button is `C_MUTE`, on every layer. The
full keymap is in `config/strix44.keymap`; the layer layout is meant to be
edited from ZMK Studio, not by hand.

## Build and flash

The build runs on GitHub Actions with the matrix in `build.yaml`:

| Artifact              | Contents                                               |
| --------------------- | ------------------------------------------------------ |
| `strix44_left`        | central, with the `studio-rpc-usb-uart` snippet         |
| `strix44_right`       | peripheral, the daily-driver firmware                   |
| `strix44_right_debug` | peripheral + `zmk-usb-logging` + `INPUT_LOG_LEVEL_DBG`  |
| `settings_reset`      | wipes stored settings (for re-pairing)                  |

To flash: double-tap reset on the board, a `NICENANO` volume appears, drag the
`.uf2` onto it.

The debug build exposes its log over USB:

```sh
while :; do cat /dev/serial/by-id/usb-ZMK_Project_*-if00; sleep 0.5; done
```

To log the input driver at debug level you have to use the
`CONFIG_INPUT_LOG_LEVEL_DBG=y` choice; `-DCONFIG_INPUT_LOG_LEVEL=4` is rejected
because the symbol has no prompt.

## Power and sleep

Both halves deep sleep after a period of inactivity:

```conf
CONFIG_ZMK_SLEEP=y
CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=1800000   # 30 min
```

Deep sleep is **independent per half**: the peripheral sleeps on its own even
while the central is awake. A keypress on either half wakes it (`wakeup-source`
on the kscan).

The trackpad uses the Pinnacle's native low-power mode (`sleep;` in the
overlay): it stops scanning about 5 s after the finger leaves and wakes on its
own when touched, with no help from the host. There is no `wake_on_type`
variant; it was removed once the native sleep started working (see below).

## The trackpad bug that never slept

Reference material for anyone using petejohanson's `cirque-input-module` driver
with a Pinnacle.

### Symptom

The right half lost **~28 battery points in 9.5 h** with the keyboard asleep,
while the left half stayed at 100%. Swapping the cells ruled out the battery:
the drain followed the position, not the cell.

Measured with a multimeter in series with the trackpad's 3V3: **1.65 mA steady**
at rest, with 1.95 mA peaks every ~30 s (recalibration) and 2.7 mA when a finger
was on it. According to the TM040040 datasheet at 3.3 V:

| State                   | Datasheet  | Measured    |
| ----------------------- | ---------- | ----------- |
| Active (finger)         | 2.9 mA     | 2.7 mA      |
| **Idle (no finger)**    | **1.7 mA** | **1.65 mA** |
| Sleep (no finger, ~5 s) | 40 µA      | —           |

So the sensor was in **Idle**, not Sleep. The low-power bit (`SYS_CFG` bit 2)
was set — the log confirmed it with `Sleep already on (sys_cfg 0x04)` — and the
ASIC still did not sleep.

### Cause

The fork wrote `SleepInterval` (`0x0C`) = **255**, and did it **after** enabling
sleep. Two problems in one line:

1. **255 is outside the factory scheme.** The ASIC ships with `0x49` (73) and
   `SleepTimer` at `0x27` (39), which match the datasheet: scan every ~3 s and
   enter sleep after ~5 s without a finger. The fork overwrote it with 3.5× that
   value, a value the ASIC does not document and apparently ignores.
2. **Every SPI transfer wakes the Pinnacle.** The last operation of init was a
   write to `0x0C`, a wake-up right after putting it to sleep.

Comparison with the official Zephyr driver (`drivers/input/input_pinnacle.c`,
the successor of this fork):

|                        | Zephyr upstream            | fork                   |
| ---------------------- | -------------------------- | ---------------------- |
| `SleepInterval` (0x0C) | never written              | writes 255             |
| `SleepTimer` (0x0D)    | never written              | never written          |
| Sleep bit              | last operation of init     | before two more writes |

Three more init defects can leave the ASIC in Active (~2.7 mA) forever, which is
the "sometimes it is dumb" behaviour:

3. **The reset starts a self-calibration** and the fork configured the ASIC
   after a fixed 20 ms without waiting for it. Upstream waits for `SW_CC` first.
   Configuring it mid-calibration is how it ends up tracking a phantom finger:
   Active, no `DR`, no movement, until the next power cycle.
4. **`DR` is edge triggered**, but nothing guaranteed it was low when the
   interrupt was armed. A packet already pending at that point produces no edge,
   so it is never read and the ASIC keeps believing the finger is down.
5. **`in_int` was set to `true` instead of `false`**, so every report did an
   extra `STATUS1` write — one extra SPI transfer per movement.

### Fix

In the `cirque-input-module` fork, branch `fix/sleep-readback`:

- Do not write `SleepInterval` / `SleepTimer`: they stay at their factory value.
- Read and log them (`SleepInterval 0x49 SleepTimer 0x27`) for diagnostics.
- Enable sleep as the **last** operation of init.
- Wait for `SW_CC` after the reset (bounded, 4 × 50 ms) and clear it afterwards.
- Drain a pending `DR` packet after arming the interrupt, and clear `STATUS1`
  when a report has nothing to send (`DR` is a level line, only `STATUS1`
  clears it).
- Guard against spurious `0xFF` reads (a failed transfer) and read back the
  sleep bit so init cannot report success without having written it.
- Bound the forced-recalibration wait instead of looping forever.
- Re-assert the sleep bit on `PM_DEVICE_ACTION_SUSPEND`, as a cheap last resort.

Result on hardware: **1.65 mA → 0.04 mA** at rest (41× less, ~39 mAh/day →
<1 mAh/day), back to 1.7 mA when touched, asleep again within seconds.

This repo pins the fork by SHA in `config/west.yml`; once the fix lands on the
fork's `main`, changing the revision is enough.

### Traps

- **The registers are volatile.** A board that ran the old firmware keeps
  `SleepInterval = 255` until a real power cycle (USB out + power off for 2 s).
  Flashing is not enough.
- **Measuring with a multimeter in series distorts the boot.** The shunt can
  prevent the calibration peak and the ASIC ends up in Active, believing there
  is a finger. If the reading does not drop, power-cycle and measure again
  before suspecting the firmware.
- **Use the mA range, not µA.** The µA range has more internal resistance and at
  2 mA it drops the rail enough to reset the board.
- The ASIC reports `FW ID 0x00` on this module (the official driver expects
  `0x07` and would abort). It blocks nothing; it just indicates a different
  firmware variant.

## Battery reporting

The peripheral's battery level arrives over BLE via the `BAS proxy`
(`CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING/PROXY`) and is exposed as
a second Battery Service. That is why the host shows two batteries: one per
half.

ZMK computes the percentage as `% = mv*2/15 - 459`: 0% is 3.44 V and 100% is
4.19 V. Below 3.44 V the keyboard keeps working (the cell cuts out near 3.0 V)
but the indicator stays at 0%.

Two consequences worth knowing:

- The top of the range is clamped. A freshly charged cell sits at 4.20–4.25 V,
  so both halves read 100% for the first hour while the surface charge relaxes,
  even though the voltage is already dropping.
- A few points of difference between halves is normal; a gap of 20–30 points
  after a night is not, and points at the trackpad.

---

*This document and the config it describes were written with AI assistance and
tested on hardware. They may contain mistakes: check them against your own
build.*
