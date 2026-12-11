# Usermods

Modifications made and shared by other Strix44 builders: a different encoder
knob, a new case part, feet, a holder, a keymap, a firmware tweak — anything
that worked on a real build and might help someone else.

These are not part of the main design and are not tested by the author. Each
one is the responsibility of the person who shared it: read its notes before
you print or flash anything.

## Mods

| Mod | Author | What it does |
| --- | --- | --- |
| *none yet* | | |

## Adding a mod

1. Fork the repository and create a folder here named after the mod, in
   lowercase with hyphens: `usermods/low-encoder-knob/`.
2. Put your files in it: STLs, STEP or `.sc` sources, `.keymap` or `.overlay`
   files, whatever the mod needs.
3. Add a `README.md` in that folder with:
   - what the mod does and why you made it;
   - which half and which original part it replaces or adds to;
   - extra parts it needs (screws, inserts, wire) and print settings, if they
     differ from [`stls/README.md`](../stls/README.md);
   - at least one photo of it on your build;
   - your name or handle, and a link if you want one.
4. Add a row to the table above.
5. Open a pull request.

Keep each mod in its own folder and do not change files outside `usermods/` in
the same pull request: fixes to the main design are welcome too, but as a
separate pull request or issue.

## License

By contributing a mod you agree to release it under the same license as the
rest of the hardware, [CC BY-NC-SA 4.0](../LICENSE). If your mod is a remix of
someone else's work, credit them in its README and make sure their license
allows it.
