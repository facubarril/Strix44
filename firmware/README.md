# Firmware

```
flash/    prebuilt .uf2 files, ready to drag and drop
config/   the ZMK config: shields, overlays, keymap, build matrix
```

`flash/` is the output. `config/` is what produced it, and what you edit when
you want to change the keymap, the pins or the build options.

## flash/

Built by GitHub Actions from `config/` and committed here so that building the
keyboard does not require a toolchain.

| File | Flash on | What it is |
| --- | --- | --- |
| `strix44_left-nice_nano_v2-zmk.uf2` | left half | central: runs the keymap, owns the BLE link to the host |
| `strix44_right-nice_nano_v2-zmk.uf2` | right half | peripheral: scans its half, sends key events and trackpad input over BLE |
| `settings_reset-nice_nano_v2-zmk.uf2` | either | wipes stored settings, pairing and Studio edits |

See [`flash/README.md`](flash/README.md) for the actual procedure, including
what to do when the halves refuse to pair.

## config/

A complete [ZMK](https://zmk.dev) config repository:

```
build.yaml                 GitHub Actions build matrix
config/
  west.yml                 ZMK v0.3 + the Cirque driver pin
  strix44.conf             settings shared by both halves
  strix44.keymap           the three layers
boards/shields/strix44/
  strix44.dtsi             matrix transform, physical layout, encoder, split pointing
  strix44_left.overlay     central: rows, columns, encoder
  strix44_right.overlay    peripheral: rows, columns, SPI, trackpad
```

It is self-contained on purpose. Copy the contents of `config/` to the root of a
new GitHub repository and the bundled workflow builds it as-is: the ZMK
reusable workflow expects `build.yaml` and `config/` at the repo root, which is
exactly this layout.

To rebuild locally instead, you need a ZMK workspace with `west` and the ARM
toolchain:

```sh
west init -l config
west update
west build -s zmk/app -b nice_nano_v2 -- -DSHIELD=strix44_left -DZMK_CONFIG=$PWD/config
```

The detailed explanation of the shields, the pins, the split setup and the
trackpad driver is in [`config/README.md`](config/README.md).

## Updating

`config/config/west.yml` pins the Cirque driver by commit. Keep that pin unless
you know what changed: the upstream fork writes `SleepInterval = 255` and the
trackpad never sleeps, which costs about 28 battery points overnight on the
right half. The pinned revision fixes it. The full story is in
[`config/README.md`](config/README.md#the-trackpad-bug-that-never-slept).

---

*The config and the driver patch were written with AI assistance and tested on
hardware. It may contain mistakes: check it against your own build.*
