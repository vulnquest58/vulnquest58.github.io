---
layout: page
title: "Morse Code Audio - HackMyVM Writeup"
subtitle: "Challenge 031 ships a small archive containing 031.wav, a one-second-scale voice-less Morse transmission."
permalink: /ctf/writeups/challenges/misc/031-morse-code-audio/
category: misc
challenge_name: "Morse Code Audio"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #031 — Morse Code Audio
- **Category:** Misc
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{MORSEGIVESYOUTHEFLAG}`

Challenge 031 ships a small archive containing `031.wav`, a one-second-scale
voice-less Morse transmission. Decoding the tone envelope with a 50 ms timing
unit yields `MORSEGIVESYOUTHEFLAG`, enclosed as `HMV{MORSEGIVESYOUTHEFLAG}`.

The challenge is a warm-up in signal reading: the audio is clean, the timing is
regular, and a standard dot/dash decoder returns the text in one pass.

---

## 📝 Description

The challenge page states:

> Ex: HMV{audio}

and links `031.zip`, which contains `031.wav`. The example makes the flag shape
explicit; the puzzle is the audio.

Triage summary:

- WAV: 8 kHz, mono, 8-bit unsigned PCM, 11.39 seconds.
- A constant-amplitude tone gated on and off - no voice, no music.
- Timing unit: 50 ms.

---

## 🔍 Analysis

### Envelope extraction

The waveform is a square-ish tone around the middle of the 8-bit range, so a
10 ms RMS window cleanly separates tone from silence:

- dot: ~70 ms of tone
- dash: ~190 ms of tone
- intra-character gap: 50 ms
- inter-character gap: 170 ms
- word gap: 250 ms or more

A 10 ms window gives 5 windows per unit, 7 windows per dot, 19 per dash.
Thresholding at RMS > 5 over the 8-bit samples produces 108 runs.

### Decoding

Mapping runs to Morse with `dash >= 120 ms`, letter break at `>= 120 ms` of
silence and word break at `>= 250 ms` decodes the message directly:

```
MORSEGIVESYOUTHEFLAG
```

This is a single continuous word group, so no spaces appear in the final text.

---

## 💡 Solution / Approach

### Solver

`tools/solve_031.py` is stdlib-only. It unzips `artifacts/031.zip` in memory,
reads the WAV with the `wave` module, computes the 10 ms RMS envelope, segments
it into tone/silence runs, decodes Morse with a fixed alphabet table, removes
any inter-word spaces, and prints the flag.

```powershell
python tools\solve_031.py
```

### Output

```
[*] artifact     : artifacts/031.zip (031.wav)
[*] audio        : 8000 Hz, 1 ch, 8 bit, 11.39 s
[*] envelope     : 108 runs, unit ~10 ms windows, dash >= 12
[*] decoded      : MORSEGIVESYOUTHEFLAG
[+] FLAG         : HMV{MORSEGIVESYOUTHEFLAG}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The solver
deterministically reproduces the decoded text from the bundled artifact - the
audio explicitly transmits `MORSEGIVESYOUTHEFLAG` - and the strings agree. No
live submission was performed, so the flag is confirmed by decoding the
artifact and matching the published entry rather than by an `Accepted`
response.

### Flag

```
HMV{MORSEGIVESYOUTHEFLAG}
```

---

## 📚 Lessons Learned

- Envelope detection beats sample-level thresholding for audio Morse: a 10 ms
  RMS window is robust against the carrier phase and amplitude ripple.
- Morse timing scales linearly; measuring the shortest tone and silence gives
  the unit, and every other duration is a multiple of it.
- Decode to a normalised text form first, then strip separators - trying to
  preserve spaces during decoding invites off-by-one errors at word gaps.
- Even "trivial" misc challenges reward a reusable decoder: the same envelope
  routine works for any dot/dash transmission.

---

## 🧾 Evidence

- Solver: `tools/solve_031.py`
- Bundled artifact: `artifacts/031.zip`
- Working copy of the audio: `[private evidence archive]` (extracted)
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/031`
- Download: `https://downloads.hackmyvm.eu/challenges/031.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/031-Morse-Code-Audio)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
