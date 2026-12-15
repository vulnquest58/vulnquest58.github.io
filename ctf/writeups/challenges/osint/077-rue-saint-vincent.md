---
layout: page
title: "Rue Saint-Vincent - HackMyVM Writeup"
subtitle: "Challenge 077 is an OSINT geolocation task. The attachment is a photograph of a printed poster showing a view down a Montmartre staircase toward the northern Paris skyline."
permalink: /ctf/writeups/challenges/osint/077-rue-saint-vincent/
category: osint
challenge_name: "Rue Saint-Vincent"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-10
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #077 — Rue Saint-Vincent
- **Category:** OSINT
- **Author:** @josemlwdf
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Rue_Saint-Vincent}`

Challenge 077 is an OSINT geolocation task. The attachment is a photograph of a
printed poster showing a view down a Montmartre staircase toward the northern
Paris skyline. Reverse image search and stock-photo metadata identify the
staircase as the **Rue du Mont-Cenis** stairs between Rue Paul-Feval and Rue
Saint-Vincent, in the 18th arrondissement.

The poster itself does not show a readable street name. A higher-resolution
stock photograph of the same corner shows the blue Paris street plaque at the
base of the red-brick building. The visible plaque is on the Rue Saint-Vincent
face of the corner and reads:

```
RUE
SAINT VINCENT
```

The accepted flag is:

```
HMV{Rue_Saint-Vincent}
```

The advertised template `HMV{xxx_xxxx-xxxxxxx}` is misleading: `Saint` has five
letters, not four. The actual flag uses `Rue_Saint-Vincent`.

---

## 📝 Description

> Name of the street?
> Flag: HMV{xxx_xxxx-xxxxxxx}

Attachment: `077.zip` containing `Building.jpg`.

Triage of the carrier:

- `Building.jpg` is 3072 x 4096, JPEG, EXIF `Software = MediaTek Camera Application`.
- No GPS coordinates in EXIF.
- ZIP comment and entry comments are empty.
- No data after the JPEG EOI marker.
- The image is a photograph of a printed poster, not the original stock image.
- Visible scene: red-brick corner building on the left, white buildings on the
  right, a tree in the center, a no-entry sign, an orange awning, and a distant
  skyline toward the Plaine Saint-Denis.

---

## 🔍 Analysis

### 1. Reverse image search

Yandex reverse image search of the stock-photo preview returned Paris/Montmartre
tags, including `paris street montmartre paris france` and `paris rooftops`.
Related results exposed the stock image and its captions:

| Source | Identifier | Caption/Location |
| --- | --- | --- |
| Alamy | `DM9X0N` | `RUE MONT CENIS, BUTTE MONTMARTRE, 18TH ARRONDISSEMENT, PARIS, FRANCE` |
| Alamy | `R9M9M1` | `Rue du Mont Cenis, Montmartre, Paris, France` |
| iStock | `gm508399107` | Apartment buildings in Paris; description mentions Rue de Mont-Cenis looking north |
| Depositphotos | `36520849` | Apartment buildings in Paris, by `marchello74` |

The Depositphotos preview matches the poster scene. The stock image is therefore
the same view, and the staircase is on Rue du Mont-Cenis.

### 2. Geolocation

Nominatim and OSM data place the pedestrian/stair section of Rue du Mont-Cenis at
approximately `48.8882, 2.3418`. The staircase has 54 steps between Rue
Paul-Feval and Rue Saint-Vincent. The poster view looks north/downhill toward the
Plaine Saint-Denis skyline. The red-brick building is the corner building at
Rue du Mont-Cenis and Rue Saint-Vincent.

At this point the obvious answer appeared to be `Rue du Mont-Cenis`. That
candidate and its common separators/capitalisations were rejected by the
challenge checker. The template was the clue to the discrepancy: it describes a
3-4-7 name, while `Mont-Cenis` does not fit.

### 3. Reading the street plaque

The poster does not show a readable plaque. A higher-resolution stock photograph
of the same corner, Bigstock `120183833` (1500 x 1113), shows a blue Paris street
plaque at the lower-left corner of the red-brick building.

The plaque has two text lines:

```
RUE
SAINT VINCENT
```

This is the Rue Saint-Vincent plaque on the cross-street face of the corner
building. The modern Rue du Mont-Cenis plaque on the perpendicular face uses a
three-line layout:

```
RUE
DU
MONT-CENIS
```

The visible two-line plaque is therefore the cross street, **Rue
Saint-Vincent**, not Rue du Mont-Cenis. The flag template's `xxxx` group is a
typo for `Saint` (five letters), which explains the earlier false lead.

---

## 💡 Solution / Approach

### Flag

```
HMV{Rue_Saint-Vincent}
```

Submission response:

```
[+] CORRECT USER FLAG
```

### Key evidence

- Poster scene matches the Rue du Mont-Cenis stairs looking north toward Rue
  Saint-Vincent.
- Alamy `DM9X0N` explicitly captions the area as Rue Mont-Cenis, Butte
  Montmartre.
- Alamy `R9M9M1` gives the location as Rue du Mont Cenis, Montmartre.
- Bigstock `120183833` shows the blue plaque on the corner building.
- The plaque has two lines (`RUE` / `SAINT VINCENT`), matching the
  Rue Saint-Vincent design rather than the three-line Mont-Cenis plaque.

---

## 📚 Lessons Learned

1. A challenge template can contain a counting error. When a visually confirmed
   answer is rejected, compare the template against the candidate name and
   consider a typo in the challenge text.
2. At a corner, determine which face a plaque is mounted on. The street named by
   the plaque is not always the street from which the photograph was taken.
3. Higher-resolution copies of the same stock photo can reveal small details
   such as street plaques that are unreadable in the challenge attachment.
4. A two-line versus three-line plaque layout can distinguish adjacent street
   signs when the text is too small for OCR.

---

## 🧾 Evidence

- Accepted submission: `[private evidence archive]`
- Accepted flag file: `[private evidence archive]`
- Catalogue refresh: `[private evidence archive]`
- Challenge archive: `[private evidence archive]`
- Extracted image: `[private evidence archive]`
- Poster geolocation notes: `[private evidence archive]`,
  `[private evidence archive]`, `[private evidence archive]`
- Reference plaque photographs:
  - `[private evidence archive]`
  - `[private evidence archive]`
  - `[private evidence archive]`
- Reference stock images:
  - `[private evidence archive]`
  - `[private evidence archive]`
- Verification tool: `tools/verify_077.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/077`
- Download: `https://downloads.hackmyvm.eu/challenges/077.zip`
- Alamy `DM9X0N`: `https://c8.alamy.com/comp/DM9X0N/rue-mont-cenis-butte-montmartre-18th-arrondissement-paris-france-DM9X0N.jpg`
- Alamy search: `https://www.alamy.com/search.html?qt=DM9X0N`
- iStock: `https://www.istockphoto.com/photo/apartment-buildings-in-paris-gm508399107-45479686`
- Depositphotos: `https://depositphotos.com/photo/apartment-buildings-in-paris-36520849.html`
- Bigstock: `https://www.bigstockphoto.com/image-120183833/stock-photo-paris-streets`
- Berlioz Montmartre corner photographs: `http://www.hberlioz.com/Paris/BPHMontmartre.html`
- Rue Saint-Vincent plaque: `https://commons.wikimedia.org/wiki/File:Plaque_Rue_Saint_Vincent_-_Paris_XVIII_(FR75)_-_2021-08-03_-_1.jpg`
- Rue du Mont-Cenis plaque: `https://commons.wikimedia.org/wiki/File:Plaque_Rue_Mont_Cenis_-_Paris_XVIII_(FR75)_-_2024-08-04_-_1.jpg`
- OpenStreetMap location: `https://www.openstreetmap.org/#map=19/48.8882/2.3418`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/077-Rue-Saint-Vincent)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
