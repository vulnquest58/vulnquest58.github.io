---
layout: page
title: "Somalia - HackMyVM Writeup"
subtitle: "Challenge 034 is a photograph of the Somali national flag, and the advertised format HMV{country} asks for the country name."
permalink: /ctf/writeups/challenges/osint/034-somalia/
category: osint
challenge_name: "Somalia"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #034 — Somalia
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Somalia}`

Challenge 034 is a photograph of the Somali national flag, and the advertised
format `HMV{country}` asks for the country name. The design is unambiguous: a
light blue field with a single white five-pointed star at its centre. The flag
is `HMV{Somalia}`.

The challenge is a pure recognition exercise - no metadata, no hidden channels.

---

## 📝 Description

The challenge page states:

> HMV{country}

and links `034.zip`, which contains `034.jpg` (482 x 301).

Triage summary:

- JPEG, 482 x 301, flat lighting, no EXIF of interest.
- A plain light blue rectangle with one centred white five-pointed star.
- No text, no emblems, no canton, and no surrounding context.

---

## 🔍 Analysis

### 1. Identifying the design

The attachment is a national flag: a light blue field with a white five-pointed
star centred on it. The combination is unique among national flags - no other
country uses a light blue field with a single centred star. It is the flag of
**Somalia**, adopted on 12 October 1954, with the blue said to derive from the
United Nations flag and the star standing for the five regions inhabited by
Somalis.

### 2. Ruling out near matches

- The Star and Crescent combinations (Turkey, Tunisia, Pakistan) all include a
  crescent, absent here.
- Micronesia uses a comparable blue field with four white stars, not one.
- The flag of the United Nations has a white globe emblem, not a lone star.

The single-star light blue design therefore resolves to Somalia without
ambiguity.

### 3. Building the flag

The description advertises `HMV{country}`; the country name in its standard
English capitalisation is `Somalia`:

```
HMV{Somalia}
```

Unlike several other OSINT entries in this category, both published writeups
agree on this value, so no capitalisation conflict is recorded.

---

## 💡 Solution / Approach

### Solver

`tools/solve_034.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/034.zip` in memory, prints the flag-recognition evidence
and the documented flag.

```powershell
python tools\solve_034.py
```

### Output

```
[*] challenge   : 034 (OSINT country identification)
[*] evidence    : the photograph is the national flag of Somalia
                  (light blue field, white five-pointed star)
[*] artifact    : artifacts/034.zip sha256 6ca978743747bdc2444bb11cd134dbfbb1c91948e6f5f641b4ca530c6822cbca
[+] zip hash    : matches the pinned value
[+] image       : 034.jpg sha256 f3861c9b3a8de2937c05886f2fc959263a447368e46e4c03471edd55854fd5ff
[+] FLAG        : HMV{Somalia}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The design
identification is unambiguous and both published writeups agree. No live
submission was performed, so the documented value is confirmed by flag
recognition and cross-writeup agreement.

### Flag

```
HMV{Somalia}
```

---

## 📚 Lessons Learned

- National flags are a finite identification space; memorised distinctive
  designs (single centred star on a plain field) resolve instantly.
- Near matches matter: checking Micronesia, the UN flag, and star-and-crescent
  designs eliminates every alternative in seconds.
- Recognition challenges reward a reference sheet; a vexillology lookup table
  prevents the common one-word mistake.

---

## 🧾 Evidence

- Solver: `tools/solve_034.py`
- Bundled artifact: `artifacts/034.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\034.jpg`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/034`
- Download: `https://downloads.hackmyvm.eu/challenges/034.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/034-Somalia)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
