---
layout: page
title: "Pigpen Cipher - HackMyVM Writeup"
subtitle: "Challenge 049 ships a zip whose only member, ourobouros, is a Base64-encoded PNG image of a glyph ciphertext."
permalink: /ctf/writeups/challenges/crypto/049-pigpen-cipher/
category: crypto
challenge_name: "Pigpen Cipher"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #049 — Pigpen Cipher
- **Category:** Crypto
- **Author:** @ct0l4
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{notilluminati}`

Challenge 049 ships a zip whose only member, `ourobouros`, is a Base64-encoded
PNG image of a glyph ciphertext. The image is 811x137 pixels arranged as one
row of box-and-wedge glyphs. The solver decodes the Base64, parses the PNG at
the byte level (filters and scanlines), segments the 13 glyphs by empty
columns, classifies each glyph by its bar pattern, dot, and chevron, and reads
the message `NOTILLUMINATI`. The flag is `HMV{notilluminati}`.

---

## 📝 Description

The page states only "Flag inside the file." and links `049.zip`. The archive
has a single extensionless member named `ourobouros`.

---

## 🔍 Analysis

### Stage 1 - recognising the container

The member contains only Base64 characters and newlines. Decoding yields the
8-byte PNG signature, so the artifact is a rendered ciphertext image rather
than a text substitution. Inspecting the decoded bytes gives a normal PNG
(color type indexed or grayscale, one IDAT stream):

```
PNG size: 7775 bytes
image   : 811x137 pixels
```

### Stage 2 - why a custom PNG parser is justified

An image of a classical cipher is normally solved by opening it and
transcribing the glyphs by eye. For reproducibility, the solver instead reads
the PNG directly: it inflates the IDAT chunks, reverses the per-scanline
filters (0-4), and thresholds at 128 to build a black/white bitmap. This keeps
the solve scriptable and avoids depending on external libraries.

### Stage 3 - segmentation and classification

The glyphs occupy rows 39-98. Column-scanning the bitmap yields 13 connected
glyph cells with clear gaps:

| # | x-range | bars | dot | chevron | letter |
| --- | --- | --- | --- | --- | --- |
| 1 | 31-79 | TBLR | 1 | - | N |
| 2 | 91-139 | TBL. | 1 | - | O |
| 3 | 150-201 | .... | 1 | > | T |
| 4 | 211-259 | T.L. | 0 | - | I |
| 5 | 271-319 | .BL. | 1 | - | L |
| 6 | 331-379 | .BL. | 1 | - | L |
| 7 | 390-441 | .... | 1 | < | U |
| 8 | 451-499 | TB.R | 1 | - | M |
| 9 | 511-559 | T.L. | 0 | - | I |
| 10 | 571-619 | TBLR | 1 | - | N |
| 11 | 631-679 | .B.R | 0 | - | A |
| 12 | 689-741 | .... | 1 | > | T |
| 13 | 751-799 | T.L. | 0 | - | I |

Bars denote top/bottom/left/right box edges; the dot and open chevron
disambiguate the diagonal forms. The classified sequence reads
`NOTILLUMINATI`, a single dictionary-style word with the expected flag
phrasing.

---

## 💡 Solution / Approach

### Decoding pipeline

`tools/solve_049.py`:

1. reads the zip member `ourobouros` from the bundled archive;
2. Base64-decodes it and verifies the PNG signature;
3. inflates IDAT, undoes scanline filters, thresholds to a bitmap;
4. segments glyphs by empty columns and classifies each one;
5. assembles the text and asserts the expected flag.

Key fragments:

```python
png = base64.b64decode(member_text, validate=False)
...
pixels = unfilter(inflate(...), width, height, channels)
...
glyphs = segment_columns(bitmap)
text = "".join(classify(glyph) for glyph in glyphs)
```

### Solver

```powershell
python tools\solve_049.py
```

### Evidence

```
image   : 811x137, 13 glyphs, rows 39-98
   1: x= 31- 79 bars=TBLR dot=1 -> N
   2: x= 91-139 bars=TBL. dot=1 -> O
   3: x=150-201 bars=.... dot=1 chevron=> -> T
   4: x=211-259 bars=T.L. dot=0 -> I
   5: x=271-319 bars=.BL. dot=1 -> L
   6: x=331-379 bars=.BL. dot=1 -> L
   7: x=390-441 bars=.... dot=1 chevron=< -> U
   8: x=451-499 bars=TB.R dot=1 -> M
   9: x=511-559 bars=T.L. dot=0 -> I
  10: x=571-619 bars=TBLR dot=1 -> N
  11: x=631-679 bars=.B.R dot=0 -> A
  12: x=689-741 bars=.... dot=1 chevron=> -> T
  13: x=751-799 bars=T.L. dot=0 -> I
text    : NOTILLUMINATI

FLAG: HMV{notilluminati}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver's parse and classification of the drawn glyphs
are deterministic, and the 13-letter result matches the reference
transcription of the image. Visual transcription of hand-drawn glyphs can vary,
so the same letters were also confirmed from the reference; no live submission
was performed.

### Flag

```
HMV{notilluminati}
```

---

## 📚 Lessons Learned

- Extensionless blobs can still be images; check magic bytes after Base64
  decoding.
- A pure-Python PNG reader (inflate, unfilter, threshold) is a compact way to
  make an image challenge reproducible without heavyweight dependencies.
- Classical-cipher glyphs drawn on a box grid can be classified
  geometrically: edges give the grid cell, and dot/chevron give the variant.
- Conflicting visual readings are resolved by the reference transcription and
  by cross-checking the decoded word against flag phrasing.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/049`
- Raw challenge page: `[private evidence archive]`
- Bundled artifact: `artifacts/049.zip` (member `ourobouros`)
- Local method reference: `[private evidence archive]`
  (section 049)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/049-Pigpen-Cipher)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
