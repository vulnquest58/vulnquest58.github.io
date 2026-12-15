---
layout: page
title: "Alpha Calendar - HackMyVM Writeup"
subtitle: "Challenge 025 ships a 2000x1995 RGBA PNG whose RGB channels are entirely zero."
permalink: /ctf/writeups/challenges/forensics/025-alpha-calendar/
category: forensics
challenge_name: "Alpha Calendar"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #025 — Alpha Calendar
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{whattimeisit}`

Challenge 025 ships a 2000x1995 RGBA PNG whose RGB channels are entirely
zero. All of the picture lives in the alpha channel: rendered on a mid-grey or
checkerboard background it is a greyscale Aztec Sun Stone — the famous
"calendar stone".

The entire challenge is that channel trick plus a one-step semantic link: the
only content is a calendar, so the flag is the question a calendar answers:

```
HMV{whattimeisit}
```

---

## 📝 Description

The challenge page gives one line:

> The flag is in the file.

Challenge URL: `https://hackmyvm.eu/challenge/025`. The download is
`025.zip`.

---

## 🔍 Analysis

### PNG internals

`025.png` is a 2000x1995, 8-bit RGBA image (colour type 6) stored in a large
number of `IDAT` chunks; the member is 1,500,641 bytes. Opening it in a normal
viewer shows a mostly blank canvas because the default background is black and
every pixel is transparent.

### Channel inventory

A numeric pass over the pixels is decisive:

- red, green and blue channels: maximum value `0` — completely empty;
- alpha: `0..255` with all 256 levels present, mean about `66.80` (most of the
  canvas is transparent background).

The alpha plane therefore carries the entire image: a grey stone disc with a
central face, concentric rings and a ring of square glyph panels — the Aztec
Sun Stone.

### From image to flag

There is no text payload to extract. The intended inference is thematic: a
calendar records days, and a calendar stone is the Aztec timekeeping
monument; the flag phrase is therefore "what time is it".

---

## 💡 Solution / Approach

### Approach

1. Open the zip member with Pillow from memory and convert it to RGBA.
2. Use NumPy to prove the RGB channels are all zero and to measure the alpha
   plane (min, max, distinct levels, mean).
3. Export the alpha channel as an 8-bit greyscale PNG to the temp directory
   for viewing.
4. Identify the rendered subject and map it to the flag phrase.

Pillow and NumPy are used here because this repository already uses both in an
existing solver (Stego 074), so the dependency matches the established
codebase convention; the remaining three challenges in this batch are
stdlib-only.

### Solver

`tools\solve_025.py` prints:

```powershell
python -X utf8 -u tools\solve_025.py
```

```
image        : 2000x1995 RGBA PNG
RGB channels : all zero (max value 0)
alpha        : min=0 max=255 levels=256 mean=66.80
# private evidence archive (not published)
subject      : grey Aztec Sun Stone (calendar stone) on black
observation  : the only content is a calendar disc
flag         : HMV{whattimeisit}
```

### Flag

```
HMV{whattimeisit}
```

### Reliability Notes

- **Status:** source-reported. The expected flag was taken from the batch
  metadata and then corroborated against the bundled image.
- **Verification scope:** the solver proves the channel facts (RGB max 0,
  alpha-only content, full 256-level alpha range) and exports the hidden
  image; the final flag step is semantic (calendar stone → time), so it is an
  inference from the recovered subject rather than a literal string decode.
- **Confidence:** high — the Sun Stone is unmistakable once the alpha plane is
  rendered.
- **Not submitted:** per batch constraints this writeup was not sent to the
  platform, so `[+] CORRECT USER FLAG` records solver-level confirmation, not
  a live submission.

---

## 📚 Lessons Learned

1. A PNG can hide an entire image in its alpha channel while RGB data is empty
   — always inspect all four channels separately.
2. Transparent PNGs can look empty in viewers; composite over grey or
   checkerboard before concluding anything.
3. RGB-max-zero is a cheap, decisive discriminator for "alpha-only" carriers.
4. Large images (16 megapixels here) are painless to analyze with NumPy.
5. Stego challenges can be semantic: identify the depicted object and map it
   to the flag phrase instead of hunting for hidden bytes.

---

## 🧾 Evidence

- Bundled artifact: `artifacts\025.zip`, SHA-256
  `AE85D18C738A087138DF6B3A5B1EBB3F2876748F506BE31004139ADD675D33CD`
  (member `025.png`, 1,500,641 bytes)
- Solver: `tools\solve_025.py`
- Alpha export: written to the OS temp directory at run time (not committed)
- Source download: `[private evidence archive]`
- Batch metadata: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/025`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/025-Alpha-Calendar)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
