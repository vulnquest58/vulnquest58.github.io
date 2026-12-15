---
layout: page
title: "Kyiv - HackMyVM Writeup"
subtitle: "Challenge 048 is a very tight crop of a vehicle registration plate and asks for a city in the shape HMV{city} (example HMV{madrid})."
permalink: /ctf/writeups/challenges/osint/048-kyiv/
category: osint
challenge_name: "Kyiv"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #048 — Kyiv
- **Category:** OSINT
- **Author:** @ct0l4
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{kyiv}`

Challenge 048 is a very tight crop of a vehicle registration plate and asks for
a city in the shape `HMV{city}` (example `HMV{madrid}`). The plate reads
`AA 3330 BP` under a blue-and-yellow band: it is a Ukrainian plate, and the
`AA` prefix is the Kyiv city registration code. The flag is `HMV{kyiv}`.

The challenge is a two-signal identification: plate format plus regional code.

---

## 📝 Description

The challenge page states:

> City?
> Ex: HMV{madrid}

and links `48.zip` (delivered as `048.zip` in this repository), which contains
`48.jpg` (173 x 40).

Triage summary:

- JPEG, 173 x 40 - a deliberate small crop.
- A single registration plate, white glyphs on white with the country band at
  the left edge.
- Blue and yellow band: the Ukrainian flag colours. No other context.

---

## 🔍 Analysis

### 1. Reading the plate format

The two-letter prefix followed by four digits and a two-letter suffix
(`AA 3330 BP`) is the Ukrainian civilian plate layout. The left band showing
blue over yellow confirms Ukraine.

### 2. Decoding the region prefix

In Ukraine's registration scheme, the first two letters encode the issuing
region: `AA` is assigned to the city of **Kyiv**. Other prefixes map to other
oblasts, so `AA` alone pins the city.

### 3. Building the flag

The advertised shape is `HMV{city}`; the city name as written in the primary
writeup is lower case:

```
HMV{kyiv}
```

The hackmd writeup reports `HMV{Kyiv}`; the wise (wh01s17) writeup reports the
lower-case form used here as the primary value.

---

## 💡 Solution / Approach

### Solver

`tools/solve_048.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/048.zip` in memory, prints the plate/region evidence and
the documented flag.

```powershell
python tools\solve_048.py
```

### Output

```
[*] challenge   : 048 (OSINT city identification)
[*] evidence    : Ukrainian plate AA 3330 BP; the AA prefix is the Kyiv
                  region code in Ukraine's vehicle registration system
[*] flag note   : the primary value is lower case; one writeup shows the
                  capitalised variant HMV{Kyiv}
[*] artifact    : artifacts/048.zip sha256 93df5383dd82e301c445987bdd3c904276b4f5a5c63551ebd0b5d4a6035acd66
[+] zip hash    : matches the pinned value
[+] image       : 48.jpg sha256 626c7317a8d1a73513f5eaf03d11888d7519887c20629e016fdac75b86fc2fe9
[+] FLAG        : HMV{kyiv}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The plate
format and `AA` prefix identify Kyiv unambiguously, and the two published
writeups agree on the city while differing in capitalisation. No live
submission was performed, so the documented value is confirmed by
identification and cross-writeup agreement.

### Flag

```
HMV{kyiv}
```

---

## 📚 Lessons Learned

- Registration plates are structured data: format, script, country band, and
  regional prefix each contribute, and a tiny crop is enough.
- National prefixes are not unique per country - read the flag colours too,
  since many European systems share the four-digit road-number pattern.
- Note the download naming: the site serves this artifact as `48.zip` while
  the repository stores it as `048.zip`; scripts should pin the hash, not the
  filename, when reconciling copies.

---

## 🧾 Evidence

- Solver: `tools/solve_048.py`
- Bundled artifact: `artifacts/048.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\48.jpg` (original download `48.zip` kept under
  `[private evidence archive]`)
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/048`
- Download: `https://downloads.hackmyvm.eu/challenges/48.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/048-Kyiv)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
