# Printable parts

Everything here is ready to slice. The models are in millimetres and exported in
their assembly position, so most of them need turning over before they sit on
the bed — [Case parts](#case-parts) has a screenshot of the plate.

## What to print per half

| Part                                    | Left | Right | Notes                                                             |
| --------------------------------------- |:----:|:-----:| ----------------------------------------------------------------- |
| `L/Base.stl` · `R/Base.stl`             | ✓    | ✓     | bottom shell; holds the nice!nano, the battery and the M3 inserts |
| `L/Matrix.stl` · `R/Matrix.stl`         | ✓    | ✓     | switch plate, one per half                                        |
| `L/On-Off Btn.stl` · `R/On-Off Btn.stl` | ✓    | ✓     | cap for the latching power button                                 |
| `L/Reset Btn.stl` · `R/Reset Btn.stl`   | ✓    | ✓     | cap that reaches the 6 × 6 mm reset tact switch through the case  |
| `Encoder Knob.stl`                      | ✓    | ✓     | knob for the EC11; on the right, only if you skip the trackpad    |
| `Trackpad Stopper.stl`                  | —    | ✓     | holds the Cirque module in place                                  |

`L/` and `R/` are **mirror images**. The right half was designed first and the
left one is its mirror, so every part has a counterpart on the other side. They
ship as two folders only so the file names tell you which side a part goes on:
print one of each.

## Case parts

There is no shipped slicer profile for the case, only for the keycaps. These
settings work well on an Ender-3 class printer with a 0.4 mm nozzle:

| Setting             | Value           |
| ------------------- | --------------- |
| Layer height        | 0.2 mm          |
| Walls               | 3               |
| Top / bottom shells | 4               |
| Infill              | 20–30 %, gyroid |
| Supports            | none            |
| Material            | PLA or PETG     |

Every part prints without supports. The only preparation is turning the pieces
over: most are exported in their assembly position, so they arrive standing up
or on their side. The screenshot below is the right half's set already laid out
the way it prints — base bottom-down with the opening up, switch plate flat, the
knob and the stopper face-down, the two button caps upright.

<p align="center">
  <img src="../assets/print_orientation.png" alt="OrcaSlicer plate with the right half's parts: base, switch plate, encoder knob, trackpad stopper and the two button caps, all turned to sit flat">
</p>

- **Base:** bottom-down, opening up. It is already at z = 0. The M3 insert holes
  are blind pockets; do not enlarge them unless your inserts really do not fit,
  they are meant to be a press fit before you melt them in.
- **Matrix:** print flat, exactly as exported. The switch holes are vertical, so
  nothing needs to hold up an overhang. The cutouts are for **Gateron KS-33**
  (Low Profile 2.0): Choc and standard MX switches have a different footprint
  and will not clip in.
- **Buttons and knob:** flat face down, open side up.
- **Trackpad stopper:** flat face down.

The case in the photos is PLA. Matte filament hides layer lines better than
glossy, and the surface finish survives the inserts better.

## Encoder knob

The knob is a press fit on the EC11's D-shaped shaft. EC11 encoders are sold
with several shaft lengths, and most are too long for this knob: the build in
the photos uses one with a **15 mm** shaft, cut about 4 mm shorter with a
hacksaw. That leaves about **11 mm**, and the knob is sized for that.

Measure your shaft before you print. If it ends up longer or shorter, the grip
of the knob — the depth of the shaft hole — may need adjusting so the knob seats
firmly without bottoming out or sitting too high. Edit it in
[`originals/Strix44.sc`](../originals/) and export a new STL. Cut the shaft with
the encoder unsoldered, and clean the burr off with a file so the knob slides on.

## Switch plate lettering

The *Strix44* name on the switch plate is set in
[Longhaul](https://www.dafont.com/longhaul.font) by James Barnardo, from
dafont.com. You only need the font to change or regenerate the lettering in
the CAD; the STLs already have it.

## Angled feets

The last adition to the case are angles feets. They're the first iteration for proof of concept and for me to try them out, check if I like them and the angle - wich is 10 deg. So I know they look horrible, but I wanted to still make them available for anyone who whants to try them. I will probably improve them in a near future.

For them I used two M3 × 3 × 4 inserts on the backside of the base, and two M3 x 7 mm screws. I recomend to screw them slowly until you break the caps of the base, or just use smaller screws if you have.

![OrcaSlicer plate with the right half's parts: base, switch plate, encoder knob, trackpad stopper and the two button caps, all turned to sit flat](../assets/angled-feets.jpg)

## Heat-set inserts

There are five M3 insert positions per half: three under the switch plate, and
two in the base that are free for angled feet or other accessories. The inserts
are M3 × 3 × 4, and the screws that go with them are M3 × 7 mm.

Melt them in from the inside of the base with a soldering iron set around
250 °C, straight and level, and let them cool before you test the screw. A
crooked insert makes the plate sit proud on one corner.

This is the only step where the iron should touch the base. Do all the wiring
[outside the case](../README.md#2-wire-it).

## Keycaps

The keycaps are a remix of the [Nijuni keycaps by Dr. Agon
Smith](https://www.printables.com/model/429659-nijuni-ergonomic-sculpted-keycaps-kailh-choc),
redesigned for MX-compatible stems — the Gateron KS-33 in the BOM. The originals
are for Kailh Choc; if that is what your switches are, get the original instead.

The caps print **on their side**, not the way they sit on the keyboard. That
turns the layer lines vertical, running across the top of the cap instead of
along it, so the weak direction of the print ends up away from both the stem and
your fingertip.

| File                     | Caps per half |
| ------------------------ | ------------- |
| `nijuni_angled.step`     | 12            |
| `nijuni_flat.stl`        | 6             |
| `nijuni_home.stl`        | 1             |
| `nijuni_thumb_short.stl` | 3             |
| `nijuni_thumb_long.stl`  | 1             |
| **Total**                | **23**        |

That is 22 keys plus one spare. `Print profile - one side.3mf` already has all
of them laid out on two plates, oriented, with the supports painted — open it in
OrcaSlicer, slice it, and print the project twice, once per half. Do not reset
the support painting: the tree supports are placed by hand under the stems.

<p align="center">
  <img src="../assets/support_painting.png" alt="A keycap on its side in OrcaSlicer, with the painted support in green under the stem">
</p>

If your slicer drops the painting, that is what it looks like: one green patch
under the stem, on the face that would otherwise print in mid-air. Nothing else
on the cap needs support.

The profile targets an Ender-3 V3 SE with a 0.4 mm nozzle, PLA Matte, 0.1 mm
layers, 3 walls, 40 % crosshatch infill, a 5 mm outer brim and tree supports at
30°. The printer profile is named *Custom Pause* and maps pause to `M600`, a
manual filament change — that is how the two-colour sets were made. Keep it in
mind if you slice the project as-is in a single colour.

A 0.1 mm layer height is not decoration: the stem is the part that fails. If a
cap feels loose, print that one again at 0.08 mm before you blame the switch.

---

*Written with AI assistance, like the rest of the docs here. It may contain
mistakes: check it against your own build.*
