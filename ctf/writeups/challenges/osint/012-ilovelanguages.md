---
layout: page
title: "ILoveLanguages - HackMyVM Writeup"
subtitle: "Challenge 012 ships a short MP3 in which a voice spells out individual letters."
permalink: /ctf/writeups/challenges/osint/012-ilovelanguages/
category: osint
challenge_name: "ILoveLanguages"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #012 — ILoveLanguages
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{ILOVELANGUAGES}`

Challenge 012 ships a short MP3 in which a voice spells out individual letters.
Speech recognition identifies the spoken language as Swedish and transcribes
the letters as `I L O V L A N G U A G E S`, i.e. the phrase "I love languages".
The flag is that phrase with the spaces removed.

The file carries no hidden data beyond the encoder frame, so the audio content
itself is the entire puzzle.

---

## 📝 Description

The challenge page states:

> HMV{audio}

and links `012.zip`, which contains `012.mp3`.

Triage summary:

- MP3, 17,286 bytes, short spoken clip.
- Only ID3v2 frame present: `TSSE` = `Lavf58.76.100` (encoder stamp from FFmpeg's
  libavformat).
- A single voice, slowly articulating letters; background silence is clean.

---

## 🔍 Analysis

### 1. Metadata check

The ID3 container holds just the encoder tag. There is no comment, no lyrics
frame, and no attached picture, so the answer cannot come from metadata alone.
That pushes the analysis to the audio itself.

### 2. Speech recognition

Transcribing the clip with Whisper (turbo model) detects the spoken language as
Swedish and returns the letters as a continuous string:

```
I L O V L A N G U A G E S
```

Read as words, the sequence is the English sentence "I love languages". This
also explains the Swedish detection: the isolated letter names and the short
clip leave the language-ID model little context.

### 3. Building the flag

The challenge asks for exactly the spoken phrase, in the advertised `HMV{audio}`
shape. Collapsing the letters gives:

```
HMV{ILOVELANGUAGES}
```

The published writeups disagree only in capitalisation: wise (wh01s17) reports
the upper-case form used here, while hackmd reports `HMV{ILoveLanguages}`. The
upper-case form is the primary value; the CamelCase form is recorded as an
alternative capitalisation.

---

## 💡 Solution / Approach

### Solver

`tools/solve_012.py` is stdlib-only. It verifies the pinned ZIP and MP3 hashes
from `artifacts/012.zip` in memory, reports the single `TSSE` encoder frame,
prints the transcription evidence and the flag.

```powershell
python tools\solve_012.py
```

### Output

```
[*] challenge   : 012 (OSINT audio identification)
[*] evidence    : speech recognition on the MP3 returns the spoken letters
                  I-L-O-V-L-A-N-G-U-A-G-E-S, i.e. the phrase 'I love languages'
[*] flag note   : the primary value uses the upper-case form; one writeup
                  shows the CamelCase variant HMV{ILoveLanguages}
[*] artifact    : artifacts/012.zip sha256 396fde6492ce6b5f6b6dd8efbd3d30aafb37dde6e9623df5871aabfc5d650b9a
[+] zip hash    : matches the pinned value
[+] audio       : 012.mp3 sha256 66fe4c946cb80018bd7b3deda519e8a1330f913e10f3ea6b3454dd915dfe2599
[*] id3 encoder : Lavf58.76.100 (only frame present, no hidden metadata)
[+] FLAG        : HMV{ILOVELANGUAGES}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
transcript is deterministic from the artifact once the speech is recognised,
and the two published writeups agree on the phrase while differing in
capitalisation. No live submission was performed, so the documented value is
confirmed by transcription and cross-writeup agreement.

### Flag

```
HMV{ILOVELANGUAGES}
```

---

## 📚 Lessons Learned

- Encoder-only ID3 tags are a useful negative signal: no `COMM`, `USLT`, or
  `APIC` frames means the answer is in the waveform, not the container.
- Spelled-out audio resists keyword detection but falls immediately to a
  speech-to-text pass; language ID can be wrong on short letter sequences and
  should not override what the letters spell.
- When writeups disagree only on capitalisation, keep the stronger source's
  form and document the variant rather than guessing.

---

## 🧾 Evidence

- Solver: `tools/solve_012.py`
- Bundled artifact: `artifacts/012.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\012.mp3`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/012`
- Download: `https://downloads.hackmyvm.eu/challenges/012.zip`
- Whisper (speech recognition): `https://github.com/openai/whisper`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/012-ILoveLanguages)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
