---
layout: page
title: "QR So Special - HackMyVM Writeup"
subtitle: "Challenge 030 hides a flag in a PNG that looks like an ordinary pixel-art plant."
permalink: /ctf/writeups/challenges/forensics/030-qr-so-special/
category: forensics
challenge_name: "QR So Special"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #030 — QR So Special
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{qrsospecial}`

Challenge 030 hides a flag in a PNG that looks like an ordinary pixel-art plant.
The image is in fact a version-1 QR code (21x21 modules) drawn without its three
position-detection ("finder") patterns. A complete 7x7 finder pattern floats
above the code. Copying that floating finder into the three empty corners — the
repair a GIMP user would perform by hand — turns the picture into a scannable QR
code that decodes to:

```
HMV{qrsospecial}
```

The included solver performs the entire process with the Python standard
library: it inflates the PNG, samples the module grid, pastes the finder into
the three corners, and decodes the QR bitstream itself.

---

## 📝 Description

> The image contains the flag.

Attachment: `030.zip` containing:

- `030.png` — 856x360 RGB image, two colours only (2186 bytes).

Triage:

- No PNG text chunks, no metadata, no appended data.
- The pixels form a 20x20 checkerboard-like grid at a module pitch of 7.9 px,
  which does not look like a valid QR code: there are no finder patterns in the
  top-left, top-right or bottom-left corners.
- The grid is the body of a version-1 QR code (21x21 modules) whose corner
  finder patterns were deliberately omitted.

---

## 🔍 Analysis

### A QR without finders

A complete QR symbol needs three 7x7 finder patterns plus their white
separators. In `030.png` the body occupies modules (1,1)-(20,20) of the
underlying 21x21 grid, and on top of the image sits a perfect 7x7 finder
pattern, detached from the body:

```
#######
#.....#
#.###.#
#.....#
#######
```

The detached component sits above QR columns 7-13, and a single 8x8 pixel
module (a piece of the data area) is also detached at module (row 12, col 0).
Everything else is one connected "plant" blob.

Direct decoders (zxing-cpp, OpenCV, pyzbar) all fail on the raw image because
the three finder patterns required by the specification are absent.

### Reconstructing the missing corners

The intended repair is the one described in public GIMP walkthroughs of this
challenge: open the image, copy the floating finder pattern and paste it into
the top-left, top-right and bottom-left corners, then scan the result.

The grid geometry is derived from the pixels:

- module pitch: 7.9 px (55 px finder width / 7 modules);
- body origin (QR module 0,0): (344.1, 96.1) px;
- floating finder origin: (400.3, 35.3) px.

Sampling the 21x21 grid and copying the finder into the three corners (with
white separators) makes both zxing-cpp and OpenCV decode the image to
`HMV{qrsospecial}`. The pasted finders are the only change required — the data
area was never damaged.

---

## 💡 Solution / Approach

### Repair and decode

The solver bundles the repair and a from-scratch version-1 QR decoder, so no
third-party QR library is needed:

1. Inflate the PNG (8-bit RGB, non-interlaced) and threshold to black/white.
2. Sample the 21x21 module grid at the measured origin and pitch, and sample
   the floating 7x7 finder.
3. Paste the finder into the three corners and blank the separators.
4. Brute-force the eight QR mask patterns over the data modules, reconstruct
   the codeword stream in the standard zig-zag order, and parse byte-mode
   segments.

The repaired grid before decoding:

```
#######.......#######
#.....#..#.##.#.....#
#.###.#..#..#.#.###.#
#.###.#.#.##..#.###.#
#.###.#.#.#...#.###.#
#.....#...###.#.....#
#######.#.#.#.#######
.........####........
##...###.#..#...##...
###.##.####..#...#..#
.#########.####..###.
..##.#.#...###.####..
#....##...##...##.##.
........#.#....####..
#######.#.#####....#.
#.....#.##.#.##..##.#
#.###.#...#.####.#...
#.###.#..##....##..#.
#.###.#..##.###.#..##
#.....#.##.###.#.##..
#######.#.###.##.#.#.
```

### Evidence

```
$ python -X utf8 -u tools\solve_030.py
artifact     : 030.zip -> 030.png
floating 7x7 finder sampled from the PNG:
#######
#.....#
#.###.#
#.....#
#######
...
mask pattern 5: 'HMV{qrsospecial}'

FLAG: HMV{qrsospecial}
```

### Reliability Notes

The flag is recorded as `source-reported` and cannot be verified by submitting
to the platform from this environment. It was validated locally by decoding the
self-repaired image with two independent decoders (zxing-cpp and OpenCV) and
again by the bundled stdlib-only solver, which reproduces the exact string
`HMV{qrsospecial}` (QR mask pattern 5, version 1, byte mode, 16 characters).

---

## 📚 Lessons Learned

1. A picture that "looks like" a QR but will not scan is often a QR with a
   missing functional element, not a corrupted payload. Check the three finder
   patterns and the timing patterns first.
2. Positioning components (finder patterns, alignment patterns) can be moved
   around as decoys. Matching the module pitch of the decoy to the body is the
   giveaway that it is meant to be pasted back.
3. QR data survives as long as the function patterns are restored; the data
   area and its error-correction bytes need no repair.
4. A small, focused decoder (mask brute force + byte-mode parser) is easy to
   implement with the standard library and makes the solution fully
   reproducible.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/030`
- Download: `https://downloads.hackmyvm.eu/challenges/030.zip`
- GIMP-style repair approach confirmed against public walkthroughs of
  HackMyVM 030.
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/030-QR-So-Special)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
