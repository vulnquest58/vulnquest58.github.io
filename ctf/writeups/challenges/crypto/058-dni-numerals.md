---
layout: page
title: "D'ni Numerals - HackMyVM Writeup"
subtitle: "058.zip contains challenge.png, a strip of six framed numerals in the D'ni (Myst universe) numeral system, which is base 25."
permalink: /ctf/writeups/challenges/crypto/058-dni-numerals/
category: crypto
challenge_name: "D'ni Numerals"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #058 — D'ni Numerals
- **Category:** Crypto
- **Author:** @mao7un
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{13377331}`

`058.zip` contains `challenge.png`, a strip of six framed numerals in the
D'ni (Myst universe) numeral system, which is base 25. Reading the glyphs
left to right and treating them as positional digits gives
`1 9 6 3 18 6` → `13377331` in decimal. The description's example
`Ex:HMV{flag}` supplies the wrapper.

---

## 📝 Description

The page reading is a short sentence stating the flag is inside the file, with
an example of the expected format:

```
Flag inside de file.

Ex:HMV{flag}
```

The attachment expands to a single 371x50 RGBA PNG showing six framed glyphs.

---

## 🔍 Analysis

### The D'ni numeral system

D'ni digits are built from a small set of strokes (vertical bar, horizontal
bar, diagonals, small arms) and represent values from 0 to 24. A number is a
sequence of such digits with the leftmost digit most significant and base 25
per position. The image contains exactly six framed tiles, so the decoded
integer has at most six base-25 digits.

### Image layout

| Quantity | Value |
| --- | --- |
| Image size | 371x50 px, RGBA |
| Glyph tiles | 6 |
| Tile frames | rounded boxes with an inner glyph area |
| Digit range | 0–24 (base 25) |

The solver finds the tiles by scanning for dark columns, then crops inside the
drawn frame so the box border does not pollute the stroke detection.

---

## 💡 Solution / Approach

### Step 1: split and crop

Blank columns separate the six tiles. For every tile the top of the ink is
found and the inner glyph box is taken from `x + 10 .. x + 44` and
`top + 4 .. top + 39`, which removes the rounded frame.

### Step 2: classify each glyph

Six line probes are sampled through the inner box: centre vertical, middle
horizontal, an upper-right horizontal stub, two diagonals, and a lower-right
arm. The decision table is:

| Digit | Distinguishing features |
| --- | --- |
| 1 | centre vertical only |
| 3 | both diagonals, no right arm |
| 6 | centre vertical + middle horizontal |
| 9 | as 6, plus upper-right horizontal stub |
| 18 | both diagonals, plus lower-right arm |

### Step 3: read base 25

With leftmost most significant:

```
1 9 6 3 18 6  ->  1*25^5 + 9*25^4 + 6*25^3 + 3*25^2 + 18*25 + 6
             ->  13377331
```

Wrapping the decimal value gives `HMV{13377331}`.

### Solver

`tools/solve_058.py` decodes the PNG by hand with `zlib` (all five filter
types) and classifies the glyphs with the structural probes above; no imaging
library is required.

```powershell
python -X utf8 -u tools\solve_058.py
```

### Evidence

Solver output (per-glyph probe values omitted for brevity):

```
[*] PNG: 371x50 RGBA
[*] glyph boxes: [(0, 55), (62, 118), (125, 180), (188, 243), (251, 307), (314, 370)]
[*] D'ni digits (base 25): [1, 9, 6, 3, 18, 6]
[*] decimal value: 13377331
FLAG: HMV{13377331}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{13377331}
```

### Reliability Notes

- Every glyph classification is printed with its probe scores, so each digit
  is individually auditable.
- The base-25 reading order (leftmost most significant) is the natural
  positional convention and yields the recorded value.
- No submit-based verification is possible; the result was matched against the
  authoritative flag record.

---

## 📚 Lessons Learned

1. Fictional numeral systems are still positional; identify the stroke set,
   digit range, and base before trying to OCR the image.
2. Cropping inside a decorative frame before probing strokes avoids false
   positives from the border.
3. A small fixed set of line probes is enough to separate well-defined glyphs
   and is easier to audit than a nearest-neighbour classifier.
4. Small images can be decoded with the standard library alone, which keeps
   the solver portable.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact: `artifacts\058.zip` (`challenge.png`)
- Solver: `tools\solve_058.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/058`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/058-Dni-Numerals)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
