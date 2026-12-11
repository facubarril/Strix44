# Assets

Images used by the READMEs.

## Photos

| File | What it shows |
| --- | --- |
| `strix44-main.jpg` | main presentation photo of both finished halves |
| `strix44-pair-angled.jpg` | both halves finished, light blue left with the encoder knob, orange right with the trackpad |
| `strix44-pair-top.jpg` | the same pair from above, showing the stagger and the thumb clusters |
| `right-half-plate.jpg` | the right half assembled: switch plate screwed onto the base with the three M3 screws |
| `right-half-inside.jpg` | the right half open: switch plate, nice!nano, battery and trackpad |

All four are 1600 px wide and under 450 KB. Keep new photos in that range:
GitHub serves the original file, so a 3 MB phone photo costs every visitor 3 MB
on page load. Something like this is enough:

```sh
magick photo.jpg -resize '1600x1600>' -strip -interlace Plane -quality 82 out.jpg
```

## Slicer screenshots

| File | What it shows |
| --- | --- |
| `print_orientation.png` | the right half's case parts on the OrcaSlicer plate, turned the way they print: base bottom-down, switch plate flat, knob and stopper face-down |
| `support_painting.png` | one keycap on its side, with the painted support in green under the stem |

They come straight out of the slicer, so they are dark. Keep them under ~300 KB
and leave the background alone: the grid is what makes the orientation readable.

## Wiring diagrams

| File | What it shows |
| --- | --- |
| `strix44-wireframe.svg` | a top-view presentation of one half: 22-key Corne layout, pointing device area, power switch and reset |
| `wiring-matrix.svg` | the 4×6 matrix of the right half: rows `D6`–`D9`, columns `D0`–`D5`, thumb row |
| `wiring-matrix-left.svg` | the same matrix on the left half, columns mirrored (`D5` pinky → `D0` index) |
| `wiring-rows.svg` | the four row buses, one per row, each ending on its nice!nano pin |
| `wiring-columns.svg` | the six column buses with the keys of each column, ending on `D0`–`D5` |
| `wiring-diode.svg` | one key, its diode and the `row2col` direction |
| `wiring-trackpad.svg` | the Cirque TM040040 to nice!nano pinout |
| `wiring-encoder.svg` | the EC11 pins seen from below, their nice!nano pins, the side tabs to cut, and how to straighten the pins |
| `keymap.svg` | the three layers side by side, with the encoder push outside the matrix |

`wiring-matrix.svg`, `wiring-matrix-left.svg`, `wiring-rows.svg` and
`wiring-columns.svg` share the same layout: the right half is the reference,
where the columns read left to right in the devicetree. The left one is the
mirror image, same pins, same fingers.

These are hand-written SVG, not exported from a tool: open one in a text editor
and the coordinates are readable. They have a white background on purpose, so
they stay legible on GitHub's light and dark themes.

If you change a pin in the shield overlays, update the matching diagram — the
drawings and the devicetree are two copies of the same truth, and nothing
checks that they agree.

## Photos worth adding

Not required, but a build guide is much easier to follow with them:

- a switch soldered to its diode, close enough to see the band;
- the keycap plate in the slicer, the whole plate rather than one cap;
- the underside of the plate with the rows and columns finished, before the
  controller goes in;
- the encoder in its pocket, pins straightened, wired to `D19`/`D20`/`D21`;
- the power button in series with the battery;
- the reset tact switch soldered across the nice!nano's reset pads;
- the finished keyboard on a desk, in use.

---

*Written with AI assistance, like the rest of the docs here. It may contain
mistakes: check it against your own build.*
