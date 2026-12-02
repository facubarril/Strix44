# Assets

Images used by the READMEs.

## Photos

| File | What it shows |
| --- | --- |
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

## Wiring diagrams

| File | What it shows |
| --- | --- |
| `wiring-matrix.svg` | the 4×6 matrix of one half: rows `D6`–`D9`, columns `D0`–`D5`, thumb row |
| `wiring-rows.svg` | the four row buses, one per row, each ending on its nice!nano pin |
| `wiring-columns.svg` | the six column buses with the keys of each column, ending on `D0`–`D5` |
| `wiring-diode.svg` | one key, its diode and the `row2col` direction |
| `wiring-trackpad.svg` | the Cirque TM040040 to nice!nano pinout |

`wiring-matrix.svg`, `wiring-rows.svg` and `wiring-columns.svg` all use the
right half as the reference: it is the one whose columns read left to right in
the devicetree. The left half is mirrored physically, but the pin for a given
finger is the same.

These are hand-written SVG, not exported from a tool: open one in a text editor
and the coordinates are readable. They have a white background on purpose, so
they stay legible on GitHub's light and dark themes.

If you change a pin in the shield overlays, update the matching diagram — the
drawings and the devicetree are two copies of the same truth, and nothing
checks that they agree.

## Photos worth adding

Not required, but a build guide is much easier to follow with them:

- a switch soldered to its diode, close enough to see the band;
- the underside of the plate with the rows and columns finished, before the
  controller goes in;
- the encoder and its push button wired to `D19`/`D20`/`D21`;
- the power switch in series with the battery;
- the finished keyboard on a desk, in use.
