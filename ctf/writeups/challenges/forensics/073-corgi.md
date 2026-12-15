---
layout: page
title: "Corgi - HackMyVM Writeup"
subtitle: "Challenge 073 is a hint-less LSB steganography task. The attached PNG contains no metadata, appended data, or visible text, and conventional LSB extraction (one bit plane applied equally to every channel) returns noise."
permalink: /ctf/writeups/challenges/forensics/073-corgi/
category: forensics
challenge_name: "Corgi"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-10
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #073 — Corgi
- **Category:** Stego
- **Author:** @tao
- **Difficulty:** Not rated by the platform
- **Flag:** `hmv{youreallyknowLSBbro}`

Challenge 073 is a hint-less LSB steganography task. The attached PNG contains no
metadata, appended data, or visible text, and conventional LSB extraction (one
bit plane applied equally to every channel) returns noise. The payload is stored
in a **mixed-bit-plane interleaved stream**: bit 0 of the red channel, bit 1 of
the green channel, and bit 2 of the blue channel, interleaved in RGB order and
packed MSB-first. That stream begins directly with the flag:

```
hmv{youreallyknowLSBbro}
```

The mixed-plane layout is the entire difficulty of the challenge. Once the plane
tuple `(R0, G1, B2)` is enumerated, the flag is recovered without a key.

---

## 📝 Description

> Find the flag. Format: hmv{}

Attachment: `073.zip` containing `073.png`.

Triage of the carrier:

- PNG chunks: `IHDR`, `tIME`, `IDAT`, `IEND` only.
- No `tEXt`, `iTXt`, `zTXt`, or `eXIf` metadata.
- No data after `IEND`; ZIP comment empty.
- Decoded image: 1600 x 1600 RGB, 8 bits per channel.
- Visual inspection: AI-generated corgi, no readable text on the tag, harness,
  or background.

---

## 🔍 Analysis

Conventional extraction attempts were negative:

| Test | Result |
| --- | --- |
| Same bit plane for all RGB channels (planes 0-7, RGB/BGR/permutations, C/F, both pack orders) | No flag |
| Per-channel planar streams (R/G/B, planes 0-7) | No flag |
| Known-key XOR (`do_you_like_xor?`, 074 flag, 074 ciphertext, phrases) | Key-repeat artifacts only |
| Parity, plane XOR, comparison, 2/3/4-bit symbol grouping | No flag |
| Filter-byte and IDAT-byte scans, nested-file signatures | No flag |
| `stegano`, `stepic`, `stegpy`, OpenStego candidate passwords | No flag |
| QR/barcode and visual text inspection | No flag |

The payload is not in a single plane across all channels. The carrier uses one
plane per channel:

| Channel | Bit plane |
| --- | --- |
| Red | 0 |
| Green | 1 |
| Blue | 2 |

Bits are read per pixel in RGB order, row-major (`order='C'`), and packed
MSB-first with no XOR key.

---

## 💡 Solution / Approach

### Solver

```python
import numpy as np
from PIL import Image

CARRIER = r"073.png"

image = np.asarray(Image.open(CARRIER).convert("RGB"))
bits = np.empty(image.shape[:2] + (3,), dtype=np.uint8)
bits[:, :, 0] = (image[:, :, 0] >> 0) & 1  # R plane 0
bits[:, :, 1] = (image[:, :, 1] >> 1) & 1  # G plane 1
bits[:, :, 2] = (image[:, :, 2] >> 2) & 1  # B plane 2

stream = bits.ravel(order="C")
data = np.packbits(stream, bitorder="big").tobytes()
print(data[:data.index(b"}") + 1].decode())
```

### Output

```
hmv{youreallyknowLSBbro}
```

The first 24 bytes of the packed stream are:

```
hmv{youreallyknowLSBbro}
```

The remaining stream is non-printable LSB noise.

### Flag

```
hmv{youreallyknowLSBbro}
```

Submission response: `[+] CORRECT USER FLAG`.

---

## 📚 Lessons Learned

1. A stego carrier can use a different bit plane per channel. Enumerating
   `(R_plane, G_plane, B_plane)` tuples is cheap and should precede key-based
   attacks when no hint is supplied.
2. Searching only for a four-byte prefix produces chance hits in random data.
   Always validate a printable body terminating in `}`.
3. The absence of metadata and visible text does not imply encryption. In this
   case the payload was raw LSB data in an unusual layout.

---

## 🧾 Evidence

- Solver: `[private evidence archive]`
- Mixed-plane enumeration: `[private evidence archive]`
- Verification: `[private evidence archive]`
- Accepted submission: `[private evidence archive]`
- Accepted flag file: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/073`
- Download: `https://downloads.hackmyvm.eu/challenges/073.zip`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/073-Corgi)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
