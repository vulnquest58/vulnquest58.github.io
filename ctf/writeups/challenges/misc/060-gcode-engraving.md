---
layout: page
title: "G-Code Engraving - HackMyVM Writeup"
subtitle: "Challenge 060 ships a CNC engraving program (060.txt) that contains no flag string at all."
permalink: /ctf/writeups/challenges/misc/060-gcode-engraving/
category: misc
challenge_name: "G-Code Engraving"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #060 — G-Code Engraving
- **Category:** Misc
- **Author:** @rpj7
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{engraving_a_trophy_for_kerszi}`

Challenge 060 ships a CNC engraving program (`060.txt`) that contains no flag
string at all. The path data is the secret: rasterizing every cutting move
(`Z <= 0`) as a 2D line drawing reveals the flag engraved in the tool path.
The machine Y axis points opposite to the image axis, so the render must be
flipped vertically before the text becomes readable.

---

## 📝 Description

The challenge page states:

> Flag inside the file.

and links `060.zip`, which contains `060.txt` - a G-code program.

---

## 🔍 Analysis

### G-code structure

The program consists of modal `G0` (rapid) and `G1` (cut) moves with optional
`X`, `Y`, `Z` and feedrate `F` words:

- `Z > 0` marks travel above the workpiece (not engraved).
- `Z <= 0` marks a cutting move; the X/Y path is what gets drawn.

There are 1,219 parsed moves. Bounds are approximately X 0.0-7.264 and
Y -0.0646-0.2254, a very wide, short strip - typical of text drawn in a single
line. Because the coordinate range is small, rendering at 500 px per unit
yields a 3672x185 pixel image, which is comfortably readable.

### Coordinate transform

The machine's Y axis is inverted relative to screen coordinates, so a direct
plot produces upside-down text. Mapping each point as
`cy = (max_y - y) * scale + margin` corrects it. The completed engraving reads
`HMV{engraving_a_trophy_for_Kerszi}`.

### The case of the name

The engraved glyph is an uppercase `K`, while the flag master records
`kerszi` in lowercase. The value is recorded exactly as published; both
spellings refer to the same name, and HackMyVM wrappers are conventionally
case-insensitive, but no live submission was made to confirm tolerance. This
discrepancy is disclosed rather than silently normalized.

---

## 💡 Solution / Approach

### Solver

`tools/solve_060.py` is stdlib-only (no PIL). It reads `060.txt` from the
bundled archive, parses the modal moves, drops all non-cutting moves, flips Y,
draws the tool path into an in-memory RGB buffer with a DDA line rasterizer,
and prints the SHA-256 of the raw pixel buffer as a geometry pin. A second
run verifies the pinned digest before printing the transcribed flag.

```powershell
python tools\solve_060.py
```

### Output

```
[*] artifact     : artifacts/060.zip
[*] moves        : 1219
[*] render       : 3672x185 px (Y axis mirrored)
[*] raster sha256: 067b6b31b799301a92f68e4b9cc65b3d176279ea7f99b563e66db0063e6df103
[*] pin check    : ok
[*] note         : glyph for the name is engraved with a capital K;
                   the published flag records it in lowercase.
[+] FLAG         : HMV{engraving_a_trophy_for_kerszi}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The value
is artifact-derived: the rasterized engraving was transcribed visually, and
the solver pins the exact raster with SHA-256 so the transcript can be
reproduced. The published flag spells the name in lowercase while the
engraving renders an uppercase `K`; the published value is documented
verbatim, with the glyph case noted here. No live submission was performed.

### Flag

```
HMV{engraving_a_trophy_for_kerszi}
```

---

## 📚 Lessons Learned

- Not every secret is a string: geometry, timing, and layout can encode data.
- Modal G-code state persists across lines, so a parser must track X/Y/Z until
  they are overridden.
- Rapid moves (`Z > 0`) must be excluded or the drawing fills with travel
  lines.
- Axis orientation matters: a mirrored engraving is unreadable until the Y
  axis is flipped.
- Pin derived renders by hash so a visual transcript stays reproducible.

---

## 🧾 Evidence

- Solver: `tools/solve_060.py`
- Bundled artifact: `artifacts/060.zip`
- Working copy of the program: `[private evidence archive]`
- Rendered proof: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`
- Third-party corroboration: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/060`
- Download: `https://downloads.hackmyvm.eu/challenges/060.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/060-GCode-Engraving)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
