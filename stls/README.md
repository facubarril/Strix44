# Printable parts

Everything here is ready to slice. The models are in millimetres and exported in
their assembly position, so most of them do **not** sit on the bed when you
import them — use *Lay on face* in your slicer and check the preview before
printing.

## What to print per half

| Part | Left | Right | Notes |
| --- | :---: | :---: | --- |
| `L/Base.stl` · `R/Base.stl` | ✓ | ✓ | bottom shell; holds the nice!nano, the battery and the M3 inserts |
| `L/Matrix.stl` · `R/Matrix.stl` | ✓ | ✓ | switch plate, one per half |
| `L/On-Off Btn.stl` · `R/On-Off Btn.stl` | ✓ | ✓ | cap for the power slide switch |
| `L/Reset Btn.stl` · `R/Reset Btn.stl` | ✓ | ✓ | extension that lets you reach the reset button through the case |
| `Encoder Knob.stl` | ✓ | — | knob for the EC11 |
| `Trackpad Stopper.stl` | — | ✓ | holds the Cirque module in place |

`L/` and `R/` are not mirror images of each other: the thumb cluster, the
controller cutout and the switch plate are all different. Print the matching
pair.

The two halves are otherwise symmetric, so if you want a matched set print one
half, flip the plate, and check the fit before committing to the second.

## Case parts

There is no shipped slicer profile for the case, only for the keycaps. These
settings work well on an Ender-3 class printer with a 0.4 mm nozzle:

| Setting | Value |
| --- | --- |
| Layer height | 0.2 mm |
| Walls | 3 |
| Top / bottom shells | 4 |
| Infill | 20–30 %, gyroid or cubic |
| Supports | tree/organic, only where the slicer asks |
| Material | PLA or PETG |

- **Base:** prints bottom-down, opening up. It is already at z = 0. The M3
  insert holes are blind pockets; do not enlarge them unless your inserts
  really do not fit, they are meant to be a press fit before you melt them in.
- **Matrix:** print flat, exactly as exported. The switch holes are vertical,
  so no supports are needed inside them; supports are only for the small
  overhangs at the edges.
- **Buttons and knob:** flat face down, open side up.
- **Trackpad stopper:** flat face down.

The case in the photos is PLA. Matte filament hides layer lines better than
glossy, and the surface finish survives the inserts better.

## Heat-set inserts

There are five M3 insert positions per half: three under the switch plate, and
two in the base that are free for angled feet or other accessories. The inserts
are M3 × 3 × 4, and the screws that go with them are M3 × 7 mm.

Melt them in from the inside of the base with a soldering iron set around
250 °C, straight and level, and let them cool before you test the screw. A
crooked insert makes the plate sit proud on one corner.

## Keycaps

The keycaps are a remix of the [Nijuni keycaps by Dr. Agon
Smith](https://www.printables.com/model/429659-nijuni-ergonomic-sculpted-keycaps-kailh-choc),
redesigned for MX-compatible stems. The originals are for Kailh Choc — if that
is what your switches are, get the original instead.

| File | Caps per half |
| --- | --- |
| `nijuni_angled.step` | 12 |
| `nijuni_flat.stl` | 6 |
| `nijuni_home.stl` | 1 |
| `nijuni_thumb_short.stl` | 3 |
| `nijuni_thumb_long.stl` | 1 |
| **Total** | **23** |

That is 22 keys plus one spare. `Print profile - one side.3mf` already has all
of them laid out on two plates, oriented, with the supports painted — open it in
OrcaSlicer, slice it, and print the project twice, once per half. Do not reset
the support painting: the tree supports are placed by hand under the stems.

The profile targets an Ender-3 V3 SE with a 0.4 mm nozzle, PLA Matte, 0.1 mm
layers, 3 walls, 40 % crosshatch infill, a 5 mm outer brim and tree supports at
30°. The printer profile is named *Custom Pause* and maps pause to `M600`, a
manual filament change — that is how the two-colour sets were made. Keep it in
mind if you slice the project as-is in a single colour.

A 0.1 mm layer height is not decoration: the stem is the part that fails. If a
cap feels loose, print that one again at 0.08 mm before you blame the switch.
