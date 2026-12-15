---
layout: page
title: "Undercover - HackMyVM Writeup"
subtitle: "Challenge 045 ships a zip that looks ordinary: one entry, image.png, a masked \"Anonymous\" figure on a transparent background with a pink diamond."
permalink: /ctf/writeups/challenges/forensics/045-undercover/
category: forensics
challenge_name: "Undercover"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #045 — Undercover
- **Category:** Stego
- **Author:** @rpj7
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{undercover}`

Challenge 045 ships a zip that looks ordinary: one entry, `image.png`, a masked
"Anonymous" figure on a transparent background with a pink diamond. The picture
is a decoy. The archive is a two-record dump: directly after the local file
data of `image.png`, before the central directory, sits a **second, unindexed
PNG** that no standard extractor will ever return. Carving that gap out of the
zip yields a 400x300 image that plainly reads:

```
HMV{undercover}
```

The name of the challenge is the hint: the flag is literally *under the cover*
of the zip structure — hidden in the bytes between the entries, not inside
them. The included solver is pure stdlib: it walks the local file headers,
carves the gap, decodes the hidden PNG by hand, and renders the transcript.

---

## 📝 Description

> Flag inside the zip.

Attachment: `045.zip` containing:

- `image.png` — 304x481 RGBA illustration (79,263 bytes): hooded figure, pink
  diamond outline, fully transparent background.

Triage:

- `zipfile`/`unzip` list exactly one entry; extraction succeeds and leaves no
  trace of anything else.
- The `image.png` itself is clean: valid chunk sequence, no text chunks, no
  trailing data after `IEND`, and exhaustive LSB/bit-plane and alpha-band
  analysis returns only natural anti-aliasing noise.
- The stored zip is **larger** than entry + headers: `79069` bytes of payload
  cannot account for the `83848`-byte file. The difference is the anomaly.

---

## 🔍 Analysis

### A zip with a shadow record

Walking the raw bytes shows one local file header at offset 0 and one central
directory record at offset 83735:

```
offset 0      PK\x03\x04  image.png (deflate, 79069 -> 79263 bytes)
offset 79108  (gap begins -- 4627 unindexed bytes)
offset 83735  PK\x01\x02  central directory, 1 entry
```

The local payload ends at `30 + 9 + 79069 = 79108`. The bytes from `79108` to
the central directory start with the magic `89 50 4E 47 0D 0A 1A 0A` — a full
PNG file living in the gap. Because zip readers trust the central directory for
the file list (and the file data offsets it stores), the gap is invisible to
every standard tool. The flag is *under cover* of the archive format itself.

### The hidden image

The carved blob is a well-formed PNG:

| Chunk | Size | Notes |
| --- | --- | --- |
| IHDR | 13 | 400x300, 8-bit RGBA |
| iCCP | 388 | embedded ICC profile |
| bKGD | 6 | white background |
| pHYs | 9 | 11811 x 11811 px/m |
| tIME | 7 | 2023-12-15 13:56:14 |
| tEXt | 25 | `Comment: Created with GIMP` (benign) |
| IDAT | 4066 | inflates to exactly 300 x (1 + 400x4) bytes |
| IEND | 0 | ends at gap offset 4618; 9 bytes of padding follow |

When composited on white it contains the flag text: `HMV{` and `}` in bold red,
`undercover` in bold black, 27 px tall.

### Why the decoy image is a dead end

The decoy `image.png` was analysed exhaustively and is clean:

- alpha histogram spread uniformly across 1-254 (anti-aliasing edges only —
  every intermediate-alpha pixel lies on the figure outline);
- per-row PNG filter bytes are a normal optimizer mix (filters 0/1/2/4) with a
  solid `zlib` stream;
- LSB/MSB extraction over every channel, interleaved and per-bit-plane order,
  contains no `HMV`, `PK` or other magic;
- the zip holds one entry, one central record, matching sizes/CRCs, no comment.

The decoy exists so that "open the image" feels finished. The real bytes are
between the records.

---

## 💡 Solution / Approach

### Carve the gap and render the transcript

1. Walk the local file headers: read name length, extra length and compressed
   size, and compute where the payload ends (`79108`).
2. Locate the central directory (`PK\x01\x02`) and treat everything between the
   payload end and that offset as the gap.
3. Find the PNG signature in the gap, walk the chunks to `IEND`, and slice the
   complete file out.
4. Decode the PNG with stdlib `zlib` and a hand-written scanline unfilter
   (all five filter types, RGBA8).
5. Separate red and black foreground pixels, count glyph runs, and render the
   transcript as ASCII art.

### Evidence

```
$ python -X utf8 -u tools\solve_045.py
artifact     : 045.zip (83848 bytes)
local entries: ['image.png']
zip gap      : 4627 unindexed bytes before the central directory
carved PNG   : offset 0 in gap, 4618 bytes
hidden image : 400x300 RGBA8
  chunk IHDR    13 bytes
  chunk iCCP   388 bytes
  ...
  chunk IDAT  4066 bytes
  chunk IEND     0 bytes

red glyph groups   : 5 (widths [18, 21, 20, 15, 15])
dark glyph groups  : 10 (widths [16, 16, 16, 16, 11, 15, 17, 17, 16, 11])

rendered transcript (bbox x37-321, y35-61):
###   ###  ####    ###  ###    ###    #####      ...
... (ASCII art of HMV{undercover}) ...

FLAG: HMV{undercover}
```

The glyph layout matches the flag template exactly: four red characters plus
the red closing brace (`H M V { }`), and ten black glyph runs whose widths
(16, 16, 16, 16, 11, 15, 17, 17, 16, 11 px) match the ten letters of
`undercover`.

### Reliability Notes

The flag is recorded as `source-reported` and cannot be verified by submitting
to the platform from this environment. It was validated locally by carving the
unindexed PNG from the zip gap and rendering its text (`HMV{` / `}` red,
`undercover` black), which reproduces the exact string `HMV{undercover}`. The
solver automates the carving, decoding and glyph-layout verification; the
transcription itself is read from the rendered image, exactly like the intended
manual solve. Trailing bytes after `IEND` (9 bytes) are embedder padding and
carry no data.

---

## 📚 Lessons Learned

1. A zip is a container with **two** file lists — local headers and the central
   directory — and they can disagree. Bytes between or after records belong to
   neither and are the classic hiding place for a shadow file.
2. Always compare archive size with the sum of indexed entries; a mismatch in
   the wrong direction means hidden bytes, not padding.
3. A convincing decoy image can absorb hours of pixel-level analysis. When LSB,
   alpha and metadata checks all come back clean, audit the *container*, not
   just the payload.
4. Group-glyph analysis (count and width of coloured runs) is a cheap way to
   programmatically corroborate a transcription without OCR.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/045`
- Download: `https://downloads.hackmyvm.eu/challenges/045.zip`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/045-Undercover)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
