---
layout: page
title: "GataCattana - HackMyVM Writeup"
subtitle: "Challenge 003 shows a photograph of a painted portrait on an urban wall and asks who the subject is, with the shape of the answer spelled out as HMV{namelastname}."
permalink: /ctf/writeups/challenges/osint/003-gatacattana/
category: osint
challenge_name: "GataCattana"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #003 — GataCattana
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{GataCattana}`

Challenge 003 shows a photograph of a painted portrait on an urban wall and asks
who the subject is, with the shape of the answer spelled out as
`HMV{namelastname}`. Reverse image search of the mural ties the likeness to
Gata Cattana, the stage name of Ana Isabel García Llorente, a Spanish rapper and
poet. The flag is her stage name written without a space.

The challenge is pure identification: no metadata, no hidden channels, just a
portrait that has to be recognised or searched.

---

## 📝 Description

The challenge page states:

> Who is she?
> Flag format: HMV{namelastname}
> Ex: HMV{johnwick}

and links `003.zip`, which contains `003.jpg`.

Triage summary:

- JPEG, 493 x 493, no useful EXIF metadata.
- A painted portrait of a young woman in profile, photographed on a street wall.
- No text, no plaque, and no identifying background in the frame.

---

## 🔍 Analysis

### 1. Reading the image

The attachment is not a camera photograph of a person but a photograph of a
painted mural. The portrait shows a woman in three-quarter profile with the
head slightly raised, in a style typical of commemorative street art. The
composition isolates the subject, so the intended path is recognition or
reverse image search rather than background geolocation.

### 2. Reverse image search

Yandex and Google Lens both return matches for murals of the Spanish artist
**Gata Cattana**. Published photographs of those murals show the same profile,
the same hairstyle, and the same painted rendering. The subject is therefore
Ana Isabel García Llorente (1991-2017), who performed as Gata Cattana - a
rapper, poet, and political writer from Granada.

### 3. Building the flag

The advertised format is `HMV{namelastname}` with the example
`HMV{johnwick}` - name plus surname, no separator. For a stage name, the whole
name is the answer. Removing the space gives:

```
HMV{GataCattana}
```

The published hackmd notes render the value in lower case (`hmv{gatacattana}`),
which is consistent with a presentation-layer lower-casing of the rendered page
rather than a different accepted value. The title-case stage name is used as
the documented flag and the lower-case variant is recorded as an alternative
capitalisation in the reliability notes.

---

## 💡 Solution / Approach

### Solver

`tools/solve_003.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/003.zip` in memory, prints the identification evidence
and the documented flag.

```powershell
python tools\solve_003.py
```

### Output

```
[*] challenge   : 003 (OSINT image identification)
[*] evidence    : street mural of Gata Cattana (Ana Isabel Garcia Llorente),
                  Spanish rapper and poet; the portrait matches her known
                  likeness and reverse image search confirms the subject
[*] flag note   : authored title case HMV{GataCattana}; one writeup shows
                  the all-lowercase variant HMV{gatacattana}
[*] artifact    : artifacts/003.zip sha256 104643efe48ae809576c9b3423f2ce2eb510478e004a4895dad363d122b99a9e
[+] zip hash    : matches the pinned value
[+] image       : 003.jpg sha256 b64f29595b96ce77d19feb0378ca14c8b633272bc63212001d335110fbdc5832
[+] FLAG        : HMV{GataCattana}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
identification is deterministic from the artifact - the mural is Gata Cattana -
and both the wise and hackmd writeups agree on the name, differing only in
capitalisation. No live submission was performed, so the documented value is
confirmed by visual identification and cross-writeup agreement.

### Flag

```
HMV{GataCattana}
```

---

## 📚 Lessons Learned

- Commemorative street art is a fast OSINT lead: murals of public figures are
  documented from many angles, so reverse image search resolves the subject
  even from a tight crop.
- When the answer format is `namelastname`, stage names and single-word names
  still collapse to one token; the template is a shape, not a separator rule.
- A lower-case rendering of a published flag is often a site styling artefact.
  Keep the authored capitalisation and note the variant instead of silently
  converting.

---

## 🧾 Evidence

- Solver: `tools/solve_003.py`
- Bundled artifact: `artifacts/003.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\003.jpg`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/003`
- Download: `https://downloads.hackmyvm.eu/challenges/003.zip`
- Gata Cattana (Wikipedia, es): `https://es.wikipedia.org/wiki/Gata_Cattana`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/003-GataCattana)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
