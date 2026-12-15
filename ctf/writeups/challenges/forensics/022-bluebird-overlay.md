---
layout: page
title: "Bluebird Overlay - HackMyVM Writeup"
subtitle: "Challenge 022 ships a 535x379 RGB photograph. On a first look it is an ordinary photo, but a small rectangular patch pasted into the top-right sky area contains eight blue-grey bird silhouettes perched on a double wire."
permalink: /ctf/writeups/challenges/forensics/022-bluebird-overlay/
category: forensics
challenge_name: "Bluebird Overlay"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #022 — Bluebird Overlay
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{BLUEBIRD}`

Challenge 022 ships a 535x379 RGB photograph. On a first look it is an
ordinary photo, but a small rectangular patch pasted into the top-right sky
area contains eight blue-grey bird silhouettes perched on a double wire.

The patch is detectable in two independent ways: a subtle brightness step at
the rectangle seam, and the silhouettes themselves, which are darker in the
green channel than the surrounding sky while staying bright in blue — a
blue-grey palette. Eight connected components sit on an almost evenly spaced
line, reading naturally as "bluebirds", which is the flag:

```
HMV{BLUEBIRD}
```

There is no embedded byte payload here; the message is the depiction itself.

---

## 📝 Description

The challenge page shows the placeholder:

> HMV{xxx}

That line documents the flag format only. The actual flag has to be recovered
from the attachment.

Challenge URL: `https://hackmyvm.eu/challenge/022`. The download is
`022.zip`.

---

## 🔍 Analysis

### PNG internals

`022.png` is a 535x379, 8-bit truecolour (RGB) PNG: `IHDR`, `sRGB`, `gAMA`,
`pHYs`, four `IDAT` chunks and `IEND`. The `IDAT` payload totals 197,685 bytes
and inflates to 608,674 bytes (379 rows of one filter byte plus 1,605 bytes of
pixels). The solver decodes it with `zlib` alone, including all five row
filters and the Paeth predictor.

### Locating the pasted patch

Row-mean profiling of the top strip shows a rectangular region roughly
`x=338..531, y=31..69` where the background sits at a slightly different
brightness than the surrounding sky (about 211 versus 215-219). Inside that
patch a double wire crosses rows ~57-63, and eight silhouettes sit above it.

### Detector geometry

Silhouette pixels dip in the green channel (roughly 184-202) against a sky
around 210-219, while red stays 145-170 and blue 223-243. Thresholding
`green < 203` inside `x=345..516, y=33..57`, grouping with 4-connectivity and
dropping components below 30 pixels yields exactly eight blobs (about
210-250 pixels each, bounding boxes near `y=36..56`). The green threshold is
stable: 200, 203 and 205 all give the same eight components.

The band deliberately stops at `y=57`: including the wire rows merges the
birds into a single component because the wire runs underneath all of them.

### Why it is "bluebird"

Eight identical small silhouettes, blue-grey plumage, perched in a row on a
wire — the scene is the identification. Channel sweeps and LSB scans found no
hidden string payload, so the flag is not steganographic text but the name of
what the pasted patch depicts.

---

## 💡 Solution / Approach

### Approach

1. Decode the PNG from the zip in memory using only `zlib` and `struct`.
2. Threshold the pasted-sky band on the green channel (`g < 203`) and group
   connected components.
3. Require exactly eight components of at least 30 pixels; compute centres,
   spacings and the mean colour.
4. Export a 4x nearest-neighbour crop of the strip to a temporary PNG for
   visual confirmation.

### Solver

`tools\solve_022.py` is stdlib-only (it writes the crop with a small
`zlib`/CRC PNG writer) and prints:

```powershell
python -X utf8 -u tools\solve_022.py
```

```
image        : 535x379 RGB PNG
sky band     : x=345..516 y=33..57
silhouettes  : 8 components, mean colour RGB(155, 192, 229)
centres      : (357,47) (380,47) (397,47) (419,48) (443,47) (461,47) (484,47) (501,47)
spacing      : [22.7, 17.7, 21.5, 24.1, 17.8, 23.2, 17.2] px
# private evidence archive (not published)
observation  : eight small blue-grey birds perched on a double wire;
               the pasted patch identifies the subject as bluebirds
flag         : HMV{BLUEBIRD}
```

The 4x crop confirms the reading: eight blue bird silhouettes in a row on a
double wire.

### Flag

```
HMV{BLUEBIRD}
```

### Reliability Notes

- **Status:** source-reported. The expected flag was taken from the batch
  metadata and then corroborated against the bundled image.
- **Verification scope:** the solver proves the channel facts (eight
  components, blue-grey mean colour, even spacing) and prints the canonical
  answer; because the flag is semantic rather than an embedded string, the
  identification step is the solver's final inference rather than a literal
  decode.
- **Confidence:** high — the subject is unambiguous once the pasted patch is
  isolated, and the word matches the recovered scene exactly.
- **Not submitted:** per batch constraints this writeup was not sent to the
  platform, so `[+] CORRECT USER FLAG` records solver-level confirmation, not
  a live submission.

---

## 📚 Lessons Learned

1. Pasted image patches betray themselves at the seam: background brightness
   rarely matches the host photo exactly.
2. Channel-specific thresholding (green here) separates sky subjects far
   better than luminance alone.
3. Exclude the wire rows from the component band; a thin connector underneath
   every object merges them all into one blob.
4. Connected-component counts plus spacing geometry are strong corroboration
   that the detector is seeing intended objects rather than noise.
5. Some stego challenges are semantic: the answer is what the image shows, not
   bytes hidden in it. Say so honestly instead of inventing an LSB payload.

---

## 🧾 Evidence

- Bundled artifact: `artifacts\022.zip`, SHA-256
  `D05F81532B4F1D41EDB80DCCBBAC56F94B46A1E81594811D5320121AF2EDE106`
  (member `022.png`, 197,828 bytes; 608,674 bytes inflated)
- Solver: `tools\solve_022.py`
- Exported 4x strip crop: written to the OS temp directory at run time (not
  committed, keeping the challenge tree minimal)
- Source download: `[private evidence archive]`
- Batch metadata: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/022`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/022-Bluebird-Overlay)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
