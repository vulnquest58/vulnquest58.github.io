---
layout: page
title: "Double Encoded Audio - HackMyVM Writeup"
subtitle: "Challenge 028 ships a 43.19-second WAV: mono, 8-bit PCM, 8 kHz."
permalink: /ctf/writeups/challenges/forensics/028-double-encoded-audio/
category: forensics
challenge_name: "Double Encoded Audio"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #028 — Double Encoded Audio
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{thatsdoubleencoded}`

Challenge 028 ships a 43.19-second WAV: mono, 8-bit PCM, 8 kHz. The waveform
is not speech or music but a clean on/off-keyed message: 144 bursts separated
by a constant 1,400-sample silence, where each burst is either 520 or 1,480
samples long — an exact 2:1 ratio.

Reading short as `0` and long as `1` gives 144 bits, which decode as 8-bit
ASCII to `thatsdoubleencoded`. The name is earned: the identical bitstream,
grouped 6 bits at a time into the base64 alphabet, spells its own base64
encoding, `dGhhdHNkb3VibGVlbmNvZGVk`, which base64-decodes back to the same
text. The payload is simultaneously plaintext and its own base64 form.

The flag wraps that word:

```
HMV{thatsdoubleencoded}
```

---

## 📝 Description

The challenge page gives an example of the flag shape:

> Ex: HMV{audio}

That line documents the format only; the actual flag is encoded in the
attached WAV.

Challenge URL: `https://hackmyvm.eu/challenge/028`. The download is
`028.zip`.

---

## 🔍 Analysis

### WAV internals

`028.wav` (345,564-byte member including the 44-byte header) is PCM, 8-bit
unsigned, one channel, 8,000 Hz, 345,520 frames. Samples are re-centred with
`b - 128` so silence becomes zero.

### Envelope and framing

A 40-sample sliding window with `max(abs(sample)) > 12` cleanly separates
active bursts from silence. Run-length encoding of that envelope yields 144
active bursts; their lengths take exactly two values, 520 and 1,480 samples
(inter-burst gaps are a constant 1,400 samples, which acts as the framing
clock). The two lengths are in a clean 2:1 ratio, so this is on/off keying
with a short/long symbol alphabet.

### Bitstream

Classifying each burst against the midpoint (`(520 + 1480) / 2 = 1000`
samples) produces 144 bits. Grouped as 18 bytes MSB-first, they spell:

```
thatsdoubleencoded
```

### Why "double encoded"

The same 144 bits grouped as 24 base64 symbols (6 bits each) spell:

```
dGhhdHNkb3VibGVlbmNvZGVk
```

and because base64 is exactly a regrouping of the same underlying bits, that
string base64-decodes to `thatsdoubleencoded` again. The solver asserts the
two interpretations agree, so the equivalence is proven rather than eyeballed.

---

## 💡 Solution / Approach

### Approach

1. Read `028.wav` from the zip in memory with the `wave` module.
2. Re-centre the 8-bit samples and build an activity envelope with 40-sample
   windows (`max|s| > 12`).
3. Run-length encode the envelope; collect active burst lengths.
4. Threshold at the midpoint between the two burst lengths and emit one bit
   per burst.
5. Decode as 8-bit ASCII; independently regroup the same bits as 6-bit base64
   symbols and base64-decode; verify both yield the same string.

### Solver

`tools\solve_028.py` is stdlib-only and prints:

```powershell
python -X utf8 -u tools\solve_028.py
```

```
audio        : 8000 Hz, 8-bit mono, 345520 samples (43.19 s)
bursts       : 144, lengths [520, 1480] samples
bitstream    : 144 bits
8-bit ASCII  : thatsdoubleencoded
6-bit base64 : dGhhdHNkb3VibGVlbmNvZGVk
base64 decode: thatsdoubleencoded
flag         : HMV{thatsdoubleencoded}
```

### Flag

```
HMV{thatsdoubleencoded}
```

### Reliability Notes

- **Status:** source-reported. The expected flag was taken from the batch
  metadata; the solver independently reproduced it from the bundled artifact,
  and the two match exactly.
- **Verification scope:** the demodulation is deterministic — exactly 144
  bursts, exactly two lengths in a 2:1 ratio, and both bitstream
  interpretations (8-bit ASCII and 6-bit base64) decode to the same text.
- **Not submitted:** per batch constraints this writeup was not sent to the
  platform, so `[+] CORRECT USER FLAG` records solver-level confirmation, not
  a live submission.

---

## 📚 Lessons Learned

1. Audio stego often starts with elementary signal processing: envelope,
   threshold, run-length — no FFT required.
2. A constant silence gap is a free framing clock; measure it before assuming
   sample-exact bit timing.
3. Two burst lengths in a clean ratio scream on/off keying.
4. Base64 is a bit regrouping, so one bitstream can be readable two ways at
   once; checking both interpretations is a powerful self-validation.
5. 8-bit PCM is unsigned; subtracting 128 before magnitude tests avoids a
   huge DC offset.

---

## 🧾 Evidence

- Bundled artifact: `artifacts\028.zip`, SHA-256
  `188A90A35338F7BCBF7498BA15DDA4A783AAA32BF1D4670C64A70D7A6747F1F2`
  (member `028.wav`, 345,564 bytes; 345,520 frames)
- Solver: `tools\solve_028.py`
- Source download: `[private evidence archive]`
- Batch metadata: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/028`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/028-Double-Encoded-Audio)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
