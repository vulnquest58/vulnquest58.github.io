---
layout: page
title: "Ascii Art QR - HackMyVM Writeup"
subtitle: "Challenge 019 ships a single 588-byte text file, 019.txt. It contains 11 lines of Unicode half-block glyphs (▀, ▄, █) separated by dots."
permalink: /ctf/writeups/challenges/forensics/019-ascii-art-qr/
category: forensics
challenge_name: "Ascii Art QR"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #019 — Ascii Art QR
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{asciiartt}`

Challenge 019 ships a single 588-byte text file, `019.txt`. It contains 11
lines of Unicode half-block glyphs (`▀`, `▄`, `█`) separated by dots. Each
text line is a pair of stacked pixel rows, so the 11 lines render a blank
margin row followed by a complete 21x21 QR symbol — a version-1 QR code drawn
in ASCII art.

Decoding used a dependency-free reader written for this writeup. The format
words in both copies agree on EC level L and mask 3 (15/15 modules), the data
modules unmask and de-interleave in the standard zigzag order to 26 codewords,
and the single byte-mode segment spells:

```
HMV{asciiartt}
```

One parsing detail matters: the final art line carries one extra trailing
space column (22 characters instead of 21). The solver asserts the overshoot
is whitespace before truncating to the 21-column grid.

---

## 📝 Description

The challenge page gives no hint beyond one line:

> Flag inside the file.

Challenge URL: `https://hackmyvm.eu/challenge/019`. The download is
`019.zip`.

---

## 🔍 Analysis

### Artifact inventory

`019.zip` contains one file, `019.txt` (588 bytes). The character inventory is
tiny: the space, the separator `.`, and the three half-block glyphs `▀`
(upper half), `▄` (lower half) and `█` (full block).

### The half-block trick

Each art line encodes two pixel rows: `▀` lights the upper row, `▄` the lower
row, `█` both, and a space neither. Splitting the file on `.` yields exactly
11 lines of 21 columns, which expand to 22 pixel rows of 21 columns. Row 0 is
blank; rows 1-21 form the QR symbol.

### Format verification

Rather than guessing a mask, the solver brute-forces the format word. For
every EC level (M, L, H, Q) and mask (0-7) it generates the 15-bit BCH word
(generator `0x537`, XOR `0x5412`), compares MSB-first and LSB-first readings
against both copies (around the top-left locator and split between the
top-right and bottom-left locators), and keeps the best agreement. Only EC
level L with mask 3 matches at 15/15 on copy 1 — no ambiguity.

---

## 💡 Solution / Approach

### Approach

1. Read `019.txt` from the zip in memory; split on `.`; normalize each line to
   21 columns (the last line has one trailing space).
2. Expand each half-block line into two rows of bits.
3. Drop the blank first row; keep the 21x21 QR.
4. Recover the format word (EC level and mask) by exhaustive BCH match.
5. Walk the zigzag data pattern from the bottom-right, two columns at a time,
   skipping function modules (locators, timing lines, format areas and the
   dark module).
6. Unmask with mask 3: `(row + column) % 3 == 0`.
7. Pack 208 bits into 26 codewords, keep the 19 data codewords (version 1, EC
   L), drop the terminator and padding, and parse the byte-mode segment.

### Solver

`tools\solve_019.py` is stdlib-only and prints:

```powershell
python -X utf8 -u tools\solve_019.py
```

```
art          : 11 lines, QR at rows 1-21 (21x21)
format       : EC level L, mask 3 (msb-first, copy-1, 15/15 modules)
codewords    : 26 x 8 bit
payload      : HMV{asciiartt}
flag         : HMV{asciiartt}
```

### Flag

```
HMV{asciiartt}
```

### Reliability Notes

- **Status:** source-reported. The expected flag was taken from the batch
  metadata; the solver independently reproduced it from the bundled artifact,
  and the two match exactly.
- **Verification scope:** both format copies match at 15/15, so the glyph grid
  is a complete, correctly oriented version-1 symbol; the decoded byte-mode
  payload equals the metadata flag.
- **Not submitted:** per batch constraints this writeup was not sent to the
  platform, so `[+] CORRECT USER FLAG` records solver-level confirmation, not
  a live submission.

---

## 📚 Lessons Learned

1. Text can be a pixel rendering; here the payload is an image encoded in
   characters, not the characters themselves.
2. Fixed-width art parsing must tolerate trailing whitespace but verify that
   the overshoot is whitespace before truncating — one stray column would
   otherwise shift the whole grid.
3. Brute-forcing the format word is cheap (32 candidates) and removes mask
   guesswork entirely.
4. The function-module mask must include the format areas and dark module;
   otherwise the zigzag read desynchronizes.
5. A single version-1 symbol needs no third-party QR library; the full decoder
   fits comfortably in the standard library.

---

## 🧾 Evidence

- Bundled artifact: `artifacts\019.zip`, SHA-256
  `B66ADB8C44E50C3B3C9DBD002E5D408F24424ED25E909CD5E09B5B118F07930A`
  (member `019.txt`, 588 bytes)
- Solver: `tools\solve_019.py`
- Source download: `[private evidence archive]`
- Batch metadata: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/019`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/019-Ascii-Art-QR)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
