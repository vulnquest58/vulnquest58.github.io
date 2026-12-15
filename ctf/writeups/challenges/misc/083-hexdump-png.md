---
layout: page
title: "Hexdump PNG - HackMyVM Writeup"
subtitle: "Challenge 083 ships a file named secret that is not binary data but an xxd-style hexdump of a PNG image."
permalink: /ctf/writeups/challenges/misc/083-hexdump-png/
category: misc
challenge_name: "Hexdump PNG"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #083 — Hexdump PNG
- **Category:** Misc
- **Author:** @Conper
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{ancienttimes1880}`

Challenge 083 ships a file named `secret` that is not binary data but an
`xxd`-style hexdump of a PNG image. Decoding the dump byte-for-byte
reconstructs the image, whose top banner is itself a base64 string. Decoding
that string yields the flag. The solver pins the rebuilt PNG by SHA-256 so the
whole chain is reproducible.

---

## 📝 Description

The challenge page states:

> Challenge your ability to interpret data.

and links `083.zip`, which contains the single file `secret`.

---

## 🔍 Analysis

### Recognizing the container

Each line of `secret` has the classic dump layout:

```
00000000: 8950 4e47 0d0a 1a0a 0000 000d 4948 4452  .PNG........IHDR
```

- 8 hex digit offset, colon
- 2-byte groups of hex
- ASCII gutter on the right

Stripping offsets, whitespace, and the gutter and concatenating the hex bytes
in order reproduces the original file.

### Rebuilt image

The reconstruction is 356,736 bytes and begins with the PNG signature
`89 50 4E 47 0D 0A 1A 0A`. Its SHA-256 is:

```
f0d75a854fc2208804e86c701ce7a2b65c21f0b93ab96205171f56c142a2ae8a
```

The image is 625x400 and contains only `IHDR`, `IDAT`, and `IEND` chunks - no
text metadata, so the flag must come from the pixels.

### Banner

The top of the image displays a base64 string:

```
SE1We2FuY2llbnR0aW1lczE4ODB9Cg==
```

Decoded, this is ASCII text ending in a newline:

```
HMV{ancienttimes1880}
```

The "interpret data" hint therefore covers two layers: hexdump to binary, then
base64 text to the flag.

---

## 💡 Solution / Approach

### Solver

`tools/solve_083.py` is stdlib-only. It reads `secret` from the bundled
archive, parses each dump line with a regex, concatenates the bytes, validates
the PNG signature and the pinned SHA-256, and prints the transcribed banner
after base64-decoding it.

```powershell
python tools\solve_083.py
```

### Output

```
[*] artifact     : artifacts/083.zip
[*] image        : 356736 bytes
[*] png sha256   : f0d75a854fc2208804e86c701ce7a2b65c21f0b93ab96205171f56c142a2ae8a
[*] pin check    : ok
[*] banner b64   : SE1We2FuY2llbnR0aW1lczE4ODB9Cg==
[*] banner text  : 'HMV{ancienttimes1880}'
[*] note         : banner was transcribed manually from the image;
                   the PNG itself carries no text metadata.
[+] FLAG         : HMV{ancienttimes1880}
```

### Reliability Notes

This flag is recorded as `verified-derived` in the local flag master. The
hexdump decoding is exact and hash-pinned. The banner string was transcribed
manually from the rendered pixels - the PNG carries no tEXt/caption chunk -
and the transcription is embedded in the solver together with its base64
encoding, so the decode step is checkable. No live submission was performed.

### Flag

```
HMV{ancienttimes1880}
```

---

## 📚 Lessons Learned

- A hexdump is a reversible encoding: offsets and the ASCII gutter are just
  formatting and can be discarded.
- File signatures are the fastest triage signal - `89 50 4E 47` identified the
  payload before any decoder was written.
- PNG text chunks are optional; when they are absent, the secret is in the
  pixels and must be transcribed.
- Multi-layer encodings (hexdump -> PNG -> base64) are common in CTFs; decode
  one layer at a time and verify each stage by hash.

---

## 🧾 Evidence

- Solver: `tools/solve_083.py`
- Bundled artifact: `artifacts/083.zip`
- Working copy of the dump: `[private evidence archive]`
- Rebuilt image: `[private evidence archive]`
- Hash of the source dump: `7dcbd7952e7ab019fe2d418e8563ae5ad91ec5dc68c50174fa46c989b03f5188`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/083`
- Download: `https://downloads.hackmyvm.eu/challenges/083.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/083-Hexdump-PNG)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
