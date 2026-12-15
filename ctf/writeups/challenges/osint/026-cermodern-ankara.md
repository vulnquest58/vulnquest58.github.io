---
layout: page
title: "CerModern Ankara - HackMyVM Writeup"
subtitle: "Challenge 026 shows a wide photograph of a modern building with a large sign, and asks for the country in the shape HMV{country}."
permalink: /ctf/writeups/challenges/osint/026-cermodern-ankara/
category: osint
challenge_name: "CerModern Ankara"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #026 — CerModern Ankara
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{turkey}`

Challenge 026 shows a wide photograph of a modern building with a large sign,
and asks for the country in the shape `HMV{country}`. The sign reads
`CERMODERN`, which identifies the CerModern contemporary arts centre in Ankara.
The country is Turkey.

The puzzle is a single-hop identification: read the sign, search the name,
return the country.

---

## 📝 Description

The challenge page states:

> Country?
> Ex: HMV{france}

and links `026.zip`, which contains `026.jpg` (1655 x 749).

Triage summary:

- JPEG, 1655 x 749, clean daylight shot.
- A modern industrial-style building with a large facade sign: `CERMODERN`.
- No GPS metadata; the sign is the intended lead.

---

## 🔍 Analysis

### 1. Reading the sign

The most legible element in the frame is the sign `CERMODERN`. It is distinctive
enough to search directly; no image search is strictly required.

### 2. Identifying the institution

Searching the name returns **CerModern**, Ankara's modern and contemporary art
centre, housed in the restored historic TCDD maintenance workshops in the
Altındağ district of Ankara. Published photographs of the building match the
attachment: same shed-roof workshop architecture, same facade treatment, same
lettering.

### 3. Building the flag

The institution is in Ankara, the capital of Turkey, so the country answer is
`turkey`. The flag uses the lower-case form:

```
HMV{turkey}
```

The hackmd writeup records the capitalised variant `HMV{Turkey}`; the wise
writeup reports the lower-case form used here as the primary value.

---

## 💡 Solution / Approach

### Solver

`tools/solve_026.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/026.zip` in memory, prints the sign/identification
evidence and the documented flag.

```powershell
python tools\solve_026.py
```

### Output

```
[*] challenge   : 026 (OSINT location identification)
[*] evidence    : the sign on the building reads CERMODERN, the CerModern
                  contemporary arts centre in Ankara, Turkey
[*] flag note   : the primary value is lower case; one writeup shows the
                  capitalised variant HMV{Turkey}
[*] artifact    : artifacts/026.zip sha256 b11243de3a9dcfd471f383b422cd08c1e9bcc5ed0c255eec4ba13361e01d2bf4
[+] zip hash    : matches the pinned value
[+] image       : 026.jpg sha256 9547ca72ec896d0e7e7d36a5c7e801e689480e5261c4caeb53f7aa08be880875
[+] FLAG        : HMV{turkey}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
institution identification is unambiguous from the sign, and the two published
writeups agree on the country, differing only in capitalisation. No live
submission was performed, so the documented value is confirmed by
identification and cross-writeup agreement.

### Flag

```
HMV{turkey}
```

---

## 📚 Lessons Learned

- A legible facade sign turns a geolocation problem into a plain text search;
  always read the frame for text before reaching for image search.
- Institutional names are more discriminating than architecture style: many
  cities have converted industrial buildings, but only one has CerModern.
- Lower-case flags in writeups usually reflect the platform's rendering; keep
  the stronger source's form and record the variant.

---

## 🧾 Evidence

- Solver: `tools/solve_026.py`
- Bundled artifact: `artifacts/026.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\026.jpg`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/026`
- Download: `https://downloads.hackmyvm.eu/challenges/026.zip`
- CerModern: `https://cermodern.org`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/026-CerModern-Ankara)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
