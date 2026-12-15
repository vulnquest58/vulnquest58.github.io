---
layout: page
title: "LSB Red Plane - HackMyVM Writeup"
subtitle: "Challenge 086 is a classic LSB challenge with a planted decoy."
permalink: /ctf/writeups/challenges/forensics/086-lsb-red-plane/
category: forensics
challenge_name: "LSB Red Plane"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #086 — LSB Red Plane
- **Category:** Stego
- **Author:** @Kaali
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{I7_w45_3a5y_R1GH7}`

Challenge 086 is a classic LSB challenge with a planted decoy. The archive
contains one image, `EZPZ.png` (500x461, 8-bit RGB). Bit plane 0 of the red
channel, read row-major and MSB-first, spells the flag at the very start of
the stream. The PNG also carries a `tEXt` Comment that decodes (base64 ->
binary -> ROT13) to `NOT_A_FLAG{LSB}` - a deliberate red herring designed to
stop anyone who only inspects metadata.

---

## 📝 Description

The challenge page states:

> Format:HMV{_FLAG_}

and links `086.zip`, which contains `EZPZ.png`. No other hint is provided.

Triage summary:

- Image: 500x461 pixels, 8-bit truecolour RGB, non-interlaced.
- A `tEXt` chunk with key `Comment` whose value is base64.
- No appended data after `IEND`, no filename-level hints.

---

## 🔍 Analysis

### The metadata decoy

The `Comment` chunk decodes in two stages. Base64 first:

```
MDEwMDAwMDEgMDEwMDAwMTAgMDEwMDAxMTEgMDEwMTExMTEgMDEwMDExMTAgMDEwMTExMTEgMDEwMTAwMTEgMDEwMTEwMDEgMDEwMDExMTAgMDEwMTAxMDAgMDExMTEwMTEgMDEwMTEwMDEgMDEwMDAxMTAgMDEwMDExMTEgMDExMTExMDE=
```

The decoded bytes are ASCII groups of eight binary digits. Converting each
group from binary gives `ABG_N_SYNT{YFO}`, which is ROT13 of:

```
NOT_A_FLAG{LSB}
```

The name says it plainly: the metadata is bait. A real LSB payload lives in
the pixel data, not in a text chunk that any `strings` pass would surface.

### LSB extraction

Parsing the PNG with the standard library (`zlib` + unfiltering) and taking the
least-significant bit of every red sample in row-major order packs to ASCII
whose first 22 characters are the flag, followed by the remaining bit noise of
the image:

```
HMV{I7_w45_3a5y_R1GH7}....
```

The payload starts at pixel 0 with no offset; packing MSB-first is the natural
read order and matches on the first attempt.

---

## 💡 Solution / Approach

### Solver

`tools/solve_086.py` is stdlib-only. It unzips `artifacts/086.zip` in memory,
parses the PNG (chunk walk, `zlib` decompression, PNG filter reversal), decodes
and prints the metadata decoy for the record, then extracts the red-channel
bit-plane-0 stream and regex-matches the flag.

```powershell
python tools\solve_086.py
```

### Output

```
members         : ['EZPZ.png']
image           : 500x461 RGB
tEXt Comment    : base64 -> binary -> ROT13
decoy           : NOT_A_FLAG{LSB}
extraction      : red channel, bit plane 0, MSB-first
FLAG            : HMV{I7_w45_3a5y_R1GH7}
```

### Reliability Notes

This flag is recorded as `verified-derived` in the local flag master. The
solver reproduces the exact string from the bundled artifact with pure stdlib
PNG parsing, and the extraction is deterministic (row-major, MSB-first,
red plane 0). The `tEXt` Comment is documented as a decoy. No live submission
was performed, so the flag is confirmed by extraction rather than by an
`Accepted` response.

### Flag

```
HMV{I7_w45_3a5y_R1GH7}
```

---

## 📚 Lessons Learned

- Treat metadata that looks like an encoded hint with suspicion when an image
  is the whole puzzle: `NOT_A_FLAG{...}` is a strong tell, and decoding it
  costs seconds - then move on to the pixels.
- LSB data usually starts at the top-left pixel with no offset; if a
  straightforward plane-0 extraction yields noise, enumerate channel order
  (R, G, B, RGB-interleaved) and bit order (MSB vs LSB first) before assuming
  a wrong plane.
- Pure-stdlib PNG decoding is worth having: chunk walk + `zlib.decompress` +
  per-scanline filter reversal removes any dependency on PIL for LSB work.
- The leetspeak flag (`I7_w45_3a5y`) mirrors the decoy style; re-read
  character-by-character because `7`/`1` substitutions are easy to mistype.
- Red-channel-first is a common author habit in this challenge set; it paid
  off on the first extraction attempt.

---

## 🧾 Evidence

- Solver: `tools/solve_086.py`
- Bundled artifact: `artifacts/086.zip`
- Working copy of the image: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/086`
- Download: `https://downloads.hackmyvm.eu/challenges/086.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/086-LSB-Red-Plane)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
