# Editable CAD

Two files, two different jobs.

| File | Size | What it is |
| --- | --- | --- |
| `Strix44.step` | 4.6 MB | the finished model, both halves, as a dumb solid (AP242) |
| `Strix44.sc` | 12 MB | the parametric source, a SolidCraft document |

Both contain the whole keyboard: base, switch plate, buttons, encoder knob and
trackpad stopper.

## `Strix44.step`

Import it into any CAD package — FreeCAD, Fusion, Onshape, SolidWorks, Rhino —
when you want the geometry and nothing else. It is the exported result, so you
can measure it, boolean it, or use it as a reference to model against.

What you cannot do is change a parameter: the timeline, the constraints and the
feature history are gone. A wall thickness that was `d17` in the original is
just a number in a mesh of faces now.

## `Strix44.sc`

This is the actual source. Open it at [solidcraft.io](https://solidcraft.io) in
the browser (it runs as a web app, no install) or in the desktop build, and you
get the feature timeline back: sketches, extrudes, patterns, fillets, in the
order they were built.

The document carries a few hundred parameters named `d1`, `d2`, … that drive
that timeline. Change one — a key spacing, a wall thickness, the controller
cutout — and the whole model rebuilds. That is the file to open if you want to:

- move the controller, the battery or the trackpad to another spot;
- change the thumb cluster;
- adapt the case to a different board;
- thicken a wall that cracked.

Export a new STEP or STL from SolidCraft when you are done.

### Notes on the parameters

The parameter names are generated, not semantic: `d17` is not "wall thickness"
unless you decide it is. The names survive edits, so the fastest way to find
the one you care about is to change a value, watch what moves, and undo.

There is no unit system to convert: the document is in millimetres throughout.

### Font

The keyboard's name on the switch plate uses
[Longhaul](https://www.dafont.com/longhaul.font) by James Barnardo, from
dafont.com. Install it before you edit that text, or the CAD will fall back to
another typeface.

---

*Written with AI assistance, like the rest of the docs here. It may contain
mistakes: check it against your own build.*
