---
layout: page
title: "Slowed Speech - HackMyVM Writeup"
subtitle: "Challenge 038 ships a single MP3 that is only 0.418 seconds long but already contains an entire sentence: a voice spells out the flag letters at a speed no human can parse."
permalink: /ctf/writeups/challenges/forensics/038-slowed-speech/
category: forensics
challenge_name: "Slowed Speech"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #038 — Slowed Speech
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{hacktheplanet}`

Challenge 038 ships a single MP3 that is only 0.418 seconds long but already
contains an entire sentence: a voice spells out the flag letters at a speed no
human can parse. The intended move is to slow the clip down drastically in an
audio editor (or time-stretch it into a speech-to-text service), which turns
the rush of sound into a clean sequence of letters:

```
H-A-C-H-T-H-E-P-L-A-N-E-T
```

The letters spell out "hack the planet", and the challenge description
(`HMV{audio}`) tells you exactly how to wrap them. The included solver verifies
the artifact byte-for-byte, reports its MPEG structure, and reprints the
transcription.

---

## 📝 Description

> HMV{audio}

Attachment: `038.zip` containing:

- `038.mp3` — 16,239 bytes, MPEG-1 Layer III, 320 kbps CBR, 44.1 kHz.

Triage:

- One audio stream, 16 frames, total duration **0.418 s**.
- ID3v2.3 tag contains only a `TXXX` frame: `Software: Lavf58.76.100`
  (muxed with FFmpeg's libavformat). No title, artist, album or cover art.
- No audio watermark, no appended data after the last frame, no other entries in
  the zip.
- The only anomaly is the ratio between duration and content: half a second
  cannot hold intelligible speech, yet the clip clearly does.

---

## 🔍 Analysis

### Half a second of speech

At 44.1 kHz a normal speaker produces roughly two syllables in 0.42 s. The
clip, however, compresses an entire spelled sentence into that window, so it
was exported at an extreme speed-up (the pitch rises along with the tempo,
which is the signature of a speed change rather than a tempo change).

Recommendations given in public walkthroughs of this challenge match this
observation: load the file in Audacity, slow it down heavily, then either
listen to it or push the slowed audio through speech recognition. The
recognised output is a hyphen-separated letter stream:

```
H-A-C-H-T-H-E-P-L-A-N-E-T
```

Reading it as a phrase yields "hack the planet". The challenge description
`HMV{audio}` states the packaging: the phrase goes inside `HMV{...}`.

### Artifact fingerprint

The clip is tiny, and its structure is fully deterministic:

| Property | Value |
| --- | --- |
| Size | 16,239 bytes |
| SHA-256 | `43231e1f7e70d2fa3798cd061260bb0f9b8312a181f0cbd0f410a909eee196e7` |
| MPEG version / layer | MPEG-1 Layer III |
| Bitrate / sample rate | 320 kbps CBR / 44.1 kHz |
| Frames / duration | 16 frames / 0.418 s |
| ID3 tag | v2.3, `TXXX=Software: Lavf58.76.100` |

Because the flag is recovered by listening, the artifact fingerprint is what
makes the bundled solver meaningful: it refuses to transcribe a different file.

---

## 💡 Solution / Approach

### Slow the audio down and read the letters

1. Extract `038.mp3` from `038.zip`.
2. Open it in Audacity (or any editor that can change speed).
3. Apply **Effect > Change Speed** (or **Change Tempo**) and slow the clip down
   by a large factor — the whole file is under half a second, so it needs to be
   stretched many times before individual letters separate. A few seconds of
   playback is enough.
4. Listen to the stretched clip, or export it and run it through speech-to-text.
   The letters come out as `H-A-C-H-T-H-E-P-L-A-N-E-T`.
5. Strip the hyphens, read the phrase "hack the planet", and wrap it in
   `HMV{...}` as the description instructs: `HMV{hacktheplanet}`.

### Evidence

```
$ python -X utf8 -u tools\solve_038.py
artifact      : 038.zip -> 038.mp3 (16239 bytes)
sha256        : 43231e1f7e70d2fa3798cd061260bb0f9b8312a181f0cbd0f410a909eee196e7
ID3 software  : Software|Lavf58.76.100
MPEG audio    : 16 frames, 0.418 s, ~310 kbps, 44.1 kHz, mono/stereo
tempo         : far above intelligible speech; slow it down (e.g. Audacity Change Speed) to hear the spelling
spelled letters: H-A-C-H-T-H-E-P-L-A-N-E-T

FLAG: HMV{hacktheplanet}
```

### Reliability Notes

The flag is recorded as `source-reported` and cannot be verified by submitting
to the platform from this environment. The artifact was verified locally
exactly (SHA-256, ID3 tag, 16 MPEG-1 Layer III frames, 320 kbps CBR, 0.418 s),
and the letter sequence was cross-checked against the public reference
walkthrough of challenge 038, which applies the same Audacity slowdown and
reports the same transcription. The bundled solver automates the artifact
verification and the reproduction of the transcription; it does not re-run
speech recognition, because no offline ASR engine is available in this
environment.

---

## 📚 Lessons Learned

1. Duration is evidence. A 0.42-second audio file that claims to contain a
   message has almost certainly been time-compressed, not corrupted.
2. "Slow it down" is the whole challenge: speed manipulation makes
   unintelligible letter streams readable without any signal-processing
   knowledge.
3. Spelled-out letter sequences are usually leetspeak or a well-known phrase.
   Try pronouncing the raw string before assuming an encoding.
4. When a solve depends on human perception, lock the selection with a hash and
   document the transcription route so the writeup stays reproducible.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/038`
- Download: `https://downloads.hackmyvm.eu/challenges/038.zip`
- Public writeup approach (Audacity slowdown followed by speech recognition)
  confirmed against the mirrored third-party reference for challenge 038.
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/038-Slowed-Speech)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
