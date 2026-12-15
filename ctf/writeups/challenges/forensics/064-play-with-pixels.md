---
layout: page
title: "Play with Pixels - HackMyVM Writeup"
subtitle: "Challenge 064 is a parity-based image steganography puzzle. The attachment contains a photo, challenge.png, and a skeleton PIL script, decodesteg.py, whose pixel loop does nothing and whose comment asks \"Can you find the flag hidden in the image?\"."
permalink: /ctf/writeups/challenges/forensics/064-play-with-pixels/
category: forensics
challenge_name: "Play with Pixels"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #064 — Play with Pixels
- **Category:** Stego
- **Author:** @rpj7
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Play_with_Pixels}`

Challenge 064 is a parity-based image steganography puzzle. The attachment
contains a photo, `challenge.png`, and a skeleton PIL script, `decodesteg.py`,
whose pixel loop does nothing and whose comment asks "Can you find the flag
hidden in the image?". The visible whiteboard in the photo gives the predicate
away: `isEven(R+G+B)`.

The carrier was normalized so that almost every pixel has an **even** sum of
its R, G and B channel values, and the hidden message was then drawn by
flipping selected pixels to an **odd** sum. Rendering the parity of each pixel
as a black/white bitmap (even = black, odd = white) reveals three lines of
text, the last of which is the flag:

```
HMV{Play_with_Pixels}
```

`solve_064.py` reproduces this with the Python standard library only: it decodes
the PNG with `zlib`, builds the channel-sum parity bitmap, segments the text
lines into glyphs, and classifies each glyph against a small embedded bitmap
font atlas with Hamming distance.

---

## 📝 Description

The challenge page lists the name as `064` with the description:

```
Flag inside the file.
```

The attachment `064.zip` (337,165 bytes) contains two files:

```
challenge.png   (336,604 bytes)
decodesteg.py   (461 bytes)
```

`decodesteg.py` is a stub: it opens the photo, loops over every pixel, and
copies `(R, G, B)` through unchanged. The only hint is the trailing comment:

```python
# Can you find the flag hidden in the image?
# may need to 'pip3 install pillow' if not installed
```

The photo itself shows two people at a whiteboard, and the whiteboard reads
`isEven(R+G+B)` — the transformation the stub is missing.

---

## 🔍 Analysis

### File inspection

```text
$ python -X utf8 -c "from PIL import Image; im = Image.open('challenge.png'); print(im.mode, im.size, im.info)"
RGB (680, 389) {'Comment': 'hint:You will need to write something yourself'}
```

The PNG is a plain 8-bit RGB image. Its only metadata is a `tEXt` Comment
chunk: `hint:You will need to write something yourself`. That is guidance, not
a payload — treating it as the answer is a dead end.

### The skeleton decoder

The shipped script is deliberately empty inside the pixel loop. The whiteboard
in the photo supplies the missing line: test `isEven(R + G + B)`. A quick
histogram over all 264,520 pixels shows the intent:

| Channel-sum parity | Pixels |
| --- | --- |
| even | 248,402 |
| odd | 16,118 |

A natural photo would split roughly 50/50 between even and odd sums. Here more
than 93% of the pixels are even, which means the carrier was re-quantized so
that parity could carry one bit per pixel, and the 16,118 odd pixels are the
ones that were flipped to draw the message.

### Recovering the bitmap

Two rendering conventions are possible; both work, but inverting the colors is
what makes the text readable in the reference writeup:

- even-sum pixel = `(0, 0, 0)` (black, background);
- odd-sum pixel = `(255, 255, 255)` (white, glyph).

The resulting bitmap contains exactly three text lines, tightly cropped:

```text
Well done
you found the flag
HMV{Play_with_Pixels}
```

The bottom line is the flag. Note that this is **not** LSB steganography: the
payload is not a bit stream of ASCII in the low bit of one channel. It is a
pixel-level parity channel where the message is literally rendered as
typography, and the extraction problem becomes a (tiny) OCR problem.

---

## 💡 Solution / Approach

### Approach

`tools/solve_064.py` walks the artifact end to end with no third-party
dependencies:

1. open `artifacts/064.zip` and read `challenge.png` in memory;
2. decode the PNG in pure Python (`zlib` + PNG filter reconstruction,
   filters 0-4);
3. compute the parity mask: `True` where `(R + G + B) % 2 == 1`;
4. segment the mask into text rows by horizontal projection, then into glyphs
   by vertical projection (empty columns separate characters);
5. classify every glyph against an embedded bitmap font atlas using Hamming
   distance on the top-left-aligned bitmaps;
6. join each line and print the one matching `HMV{...}`.

The font atlas is embedded as 17 packed bitmaps extracted from this
challenge's own rendering, so classification is font-exact and the solver needs
no OCR engine. Only the glyphs used on the flag line are in the atlas;
characters on the two decoy lines simply never match and are irrelevant because
the solver filters on the `HMV{...}` pattern.

### Running the solver

From the challenge folder:

```powershell
python -X utf8 -u tools\solve_064.py
```

Output:

```
HMV{Play_with_Pixels}
```

`solve_064.py --version` prints `solve_064.py 1.0`.

### Evidence

The bitmap recovered from the parity channel is unambiguous: segmentation
produces exactly 21 glyph boxes on the bottom line, matching the 21 characters
of `HMV{Play_with_Pixels}` one-to-one. Classification distances are zero for
every glyph except the second `P`, which scores 27 Hamming bits out of a
~1,500-bit glyph due to one-pixel subpixel hinting variation — far below any
wrong-character match (hundreds of bits).

The result matches the mirrored reference writeup, which renders the same
parity bitmap and reads the same flag from the image.

### Failed first approaches

| Attempt | Result |
| --- | --- |
| LSB of the red channel (bit plane 0) | Noise; this challenge has no LSB payload |
| LSB of G and B planes | Noise as well |
| Read the `tEXt` Comment as the answer | `hint:You will need to write something yourself` — a hint, not a flag |
| Run the shipped skeleton unmodified | Copies each pixel verbatim; saves an identical photo |
| Threshold the image by brightness | Shows the people and the whiteboard, not the hidden text |
| Treat odd/even sums as a raw ASCII bit stream | Bit order and framing are meaningless; the payload is typography, not text bytes |

The key insight is that the parity of R+G+B acts as a one-bit-per-pixel
grayscale canvas, not as a serial data channel.

### Reliability Notes

The flag master status for this challenge is `source-reported`. Verification
performed here:

- the flag was recovered directly from the shipped artifact by our independent
  pure-Python solver, not copied from the reference;
- the rendered parity bitmap shows the flag as a separate, fully legible third
  text line;
- the reference writeup arrives at the identical string via the same even/odd
  rendering;
- no platform submission was made from this environment, so acceptance is
  taken from the authoritative flag master rather than observed.

---

## 📚 Lessons Learned

1. "Flag inside the file" does not imply LSB. Channel-sum parity is a distinct
   one-bit-per-pixel channel that survives RGB re-quantization.
2. Hints can be diegetic: the predicate `isEven(R+G+B)` was written on a
   whiteboard inside the carrier photo itself.
3. Metadata `tEXt` chunks are usually breadcrumbs; a Comment saying "write
   something yourself" describes the missing code, not the secret.
4. Parity histograms are a fast tell: a natural photo sits near 50/50, while a
   parity-normalized carrier is heavily skewed (here 93.9% even).
5. When the payload is rendered text, the extraction problem becomes OCR.
   Template matching against a font atlas derived from the same rendering is
   exact and dependency-free.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Local artifact: `[private evidence archive]`
  (members `challenge.png` 336,604 bytes, `decodesteg.py` 461 bytes)
- Solver: `tools\solve_064.py` (validated with `python -m py_compile`)
- Bundled artifact: `artifacts\064.zip`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/064`
- Mirrored third-party reference: `[private evidence archive]`
  (documents the `isEven(R+G+B)` rendering that recovers the text)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/064-Play-With-Pixels)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
