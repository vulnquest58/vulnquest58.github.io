---
layout: page
title: "Animated GIF Text - HackMyVM Writeup"
subtitle: "Challenge 032 hides the flag in an animation: 032.gif is a GIF89a of six full-canvas frames, and each frame paints one fragment of the flag in the middle of the canvas - HMV, {, gif, are, fun, }."
permalink: /ctf/writeups/challenges/misc/032-animated-gif-text/
category: misc
challenge_name: "Animated GIF Text"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #032 — Animated GIF Text
- **Category:** Misc
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{gifarefun}`

Challenge 032 hides the flag in an animation: `032.gif` is a GIF89a of six
full-canvas frames, and each frame paints one fragment of the flag in the
middle of the canvas - `HMV`, `{`, `gif`, `are`, `fun`, `}`. Playing the
animation in sequence reads `HMV{gifarefun}`.

There is no metadata trick, no appended payload, and no steganographic channel
in the pixel bits - the flag is simply visible, but only if you look at the
frames as an ordered sequence rather than the first (or last) frame alone.

---

## 📝 Description

The challenge page states:

> Flag in the file.

and links `032.zip`, which contains `032.gif`. The hint is literal: the flag is
inside the file, rendered as image content.

Triage summary:

- GIF89a, 856x360, global 256-colour table, 6 frames, no local colour tables.
- No comment extension, no plain-text extension, no application extension
  besides the `NETSCAPE2.0` looping block.
- Each frame is a full-canvas repaint on a white background.

---

## 🔍 Analysis

### Frame inventory

Parsing the container and decoding each LZW stream yields six complete frames of
308,160 palette indices each. Rendering them in a contact sheet shows one text
fragment per frame:

| # | Fragment | Position |
| --- | --- | --- |
| 0 | `HMV` | top-left |
| 1 | `{` | near-left |
| 2 | `gif` | left-centre |
| 3 | `are` | centre |
| 4 | `fun` | right-centre |
| 5 | `}` | far-right |

Concatenating the fragments in playback order gives the flag. The layout is a
single sentence split across frames, not six alternatives.

### Why the frames are the intended channel

- The six fragments concatenate to a well-formed `HMV{...}` flag with a
  plausible payload (`gifarefun`), and the payoff is a pun on the challenge
  itself.
- Every frame fully repaints the canvas, so the animation only makes sense as a
  sequence; a static viewer shows one fragment at a time and invites a closer
  look.
- There is no other candidate channel: no textual data survives a `strings`
  pass, and the palette is trivial.

---

## 💡 Solution / Approach

### Solver

`tools/solve_032.py` is stdlib-only. It unzips `artifacts/032.zip` in memory,
walks the GIF block structure, decodes each frame's LZW stream with a
self-contained decoder, and verifies each frame's pixel bitmap with SHA-256.
The six fingerprints pin the exact frames that were examined; the text
fragments were transcribed visually from those frames (no OCR), and the solver
assembles them in playback order.

```powershell
python tools\solve_032.py
```

### Output

```
[*] artifact     : artifacts/032.zip (032.gif)
[*] frames       : 6 unique full-canvas frames
[*] frame 0      : HMV
[*] frame 1      : {
[*] frame 2      : gif
[*] frame 3      : are
[*] frame 4      : fun
[*] frame 5      : }
[*] assembled    : HMV{gifarefun}
[+] FLAG         : HMV{gifarefun}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The frame
text is transcribed visually from the decoded bitmaps; no OCR was used, which
is why the solver pins every frame's SHA-256 before assembling the string. The
assembly is deterministic, but the transcription step is human and is disclosed
here. No live submission was performed, so the flag is confirmed by frame
inspection and matching the published entry rather than by an `Accepted`
response.

### Flag

```
HMV{gifarefun}
```

---

## 📚 Lessons Learned

- Animated formats carry data in the time axis: always enumerate frames and
  inspect a contact sheet before assuming a single-frame image.
- Full-canvas repaints are an easy authoring pattern; compare frames
  pixel-by-pixel to isolate what each frame adds.
- A stdlib GIF LZW decoder is ~70 lines and removes any PIL dependency for
  frame-level analysis, which is valuable on locked-down hosts.
- When a visual channel is the answer, pin the pixels with hashes and disclose
  the human transcription step - reproducibility without pretending to OCR.

---

## 🧾 Evidence

- Solver: `tools/solve_032.py`
- Bundled artifact: `artifacts/032.zip`
- Extracted frames: `[private evidence archive]` and `032_frame_*.png`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/032`
- Download: `https://downloads.hackmyvm.eu/challenges/032.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/032-Animated-GIF-Text)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
