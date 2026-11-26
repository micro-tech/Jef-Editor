# JEF Editor

A browser-based editor for `.jef` (Janome Embroidery Format) files. Open a design, edit the stitches, preview the sew-out, and save a valid `.jef` — all client-side, nothing is uploaded.

## Use it

- **Hosted:** https://muse.ai/s/jef-editor-xhxp6xcxlcx0uxfxxn/lBB69zYDJjoYYXMp_WD5ki9R5k7SJFyNvQCAv8idSg4
- **Offline:** download `jef-editor.html` and open it in any modern browser. It is a single self-contained file.

## Features

- Open `.jef` via file picker or drag-and-drop; demo flower and blank design included
- Canvas render over a 10 mm grid with hoop outline (50x50, 110x110, 126x110, 140x200, 200x200 mm), with an overflow warning
- Select (click / drag / marquee / arrow-key nudge), Pen (stitch / jump points), Erase
- Insert colour change; colour-block list with per-block stitch counts and re-threading from the Janome palette
- Stats: stitches, size, thread length, jumps
- Transforms: scale, flip, rotate 90°, centre; undo / redo
- Animated sew-out preview with scrub slider
- Save downloads a valid `.jef` with a recomputed header

## Import

The editor also opens other embroidery formats and converts them into an editable design that saves as `.jef`:

- **Stitch formats:** `.pes`, `.pec`, `.dst`, `.exp`, `.vp3`, `.xxx`, `.hus`, `.sew`, `.u01`
- **Vector:** `.svg` — paths are traced into running stitches (~2.5 mm spacing); filled shapes come in as outlines

Colours are mapped to the nearest Janome palette entry. Formats with no thread colours (DST, EXP, U01) get placeholder colours per block — set them from the Janome palette. The import status message says what was lost in conversion.

## Format notes

- `.jef` is Janome's binary format (little-endian, no magic). Stitches are 2-byte signed (dx, dy) deltas in 0.1 mm units, Y negated. Colour changes and jumps are `0x80` commands; the file ends with `0x80 0x10`.
- The writer splits any delta over 127 into multiple records and recomputes the header (stitch-data offset, colour count, point count, hoop, extents) on save.
- JEF has no explicit trim command; a zero-length jump is used where a trim is needed.
