---
layout: page
title: "Stockholm Archipelago - HackMyVM Writeup"
subtitle: "Challenge 037 asks where a photograph was taken and gives the latitude/longitude shape HMV{XX.XXXXXX,XX.XXXXXX}."
permalink: /ctf/writeups/challenges/osint/037-stockholm-archipelago/
category: osint
challenge_name: "Stockholm Archipelago"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #037 — Stockholm Archipelago
- **Category:** OSINT
- **Author:** @eMVee
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{58.967463,18.316396}`

Challenge 037 asks where a photograph was taken and gives the latitude/longitude
shape `HMV{XX.XXXXXX,XX.XXXXXX}`. The full-resolution image still carries GPS
tags in its EXIF block: `58°58'2.867"N, 18°18'59.027"E`. Converted to decimal
degrees and truncated to the advertised six places, the answer is
`HMV{58.967463,18.316396}` - a point in the Stockholm archipelago.

The challenge is a one-step metadata extraction: the camera wrote the answer
into the file.

---

## 📝 Description

The challenge page states:

> Find out where the photo was taken. Flag: HMV{XX.XXXXXX,XX.XXXXXX}

and links `037.zip`, which contains `osint.jpg` (5520 x 4140).

Triage summary:

- JPEG, 5520 x 4140, high-resolution landscape photograph.
- EXIF intact, including the GPS IFD.
- Scene shows rocky shoreline and water - Stockholm archipelago scenery, which
  the coordinates then confirm.

---

## 🔍 Analysis

### 1. EXIF acquisition

The GPS IFD stores latitude and longitude as three rationals (degrees, minutes,
seconds) plus hemisphere references:

| Tag | Value |
| --- | --- |
| GPSLatitude | 58/1, 58/1, 2.867/1 |
| GPSLatitudeRef | N |
| GPSLongitude | 18/1, 18/1, 59.027/1 |
| GPSLongitudeRef | E |

### 2. Converting to decimal degrees

The standard DMS-to-decimal conversion applies:

```
lat = 58 + 58/60 + 2.867/3600  = 58.967463  (N)
lon = 18 + 18/60 + 59.027/3600 = 18.316396  (E)
```

Both values round exactly to the six decimals the format requires.

### 3. Locating the point

The coordinate falls in the Stockholm archipelago, in the Nynäshamn area near
Torö, southeast of Stockholm. The photograph's rocky coastline is consistent
with that setting.

### 4. Building the flag

```
HMV{58.967463,18.316396}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_037.py` uses Pillow to read the EXIF GPS IFD. It verifies the
pinned ZIP and image hashes from `artifacts/037.zip` in memory, converts the
DMS rationals to decimal degrees, prints the intermediate values and the flag.

```powershell
python tools\solve_037.py
```

### Output

```
[*] challenge   : 037 (OSINT photo geolocation)
[*] evidence    : EXIF GPS metadata embedded in the photograph
[*] artifact    : artifacts/037.zip sha256 e051f19c6c52491a77a6e9b22f551093121548dc8baa3b3f8ae3b56f20d705e2
[+] zip hash    : matches the pinned value
[+] image       : osint.jpg sha256 b61e348ee169eaa5786924255e8321b2f0a33837607df12e2485754180a6e0d7
[*] gps         : latitude  58.0 58.0 2.867 N -> 58.967463
[*] gps         : longitude 18.0 18.0 59.027 E -> 18.316396
[*] location    : Stockholm archipelago, Sweden
[+] FLAG        : HMV{58.967463,18.316396}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The EXIF
GPS block is present in the attachment and the conversion is deterministic; the
six-decimal values match the format exactly. No live submission was performed,
so the documented value is confirmed by metadata extraction and cross-writeup
agreement.

### Flag

```
HMV{58.967463,18.316396}
```

---

## 📚 Lessons Learned

- Strip-check your own uploads: cameras and phones routinely embed GPS, and
  this challenge is exactly that failure mode.
- Parse the GPS IFD properly (rationals plus reference hemisphere) instead of
  regexing decimal strings from a rendered EXIF dump.
- Match the requested precision exactly; six decimal places is roughly 11 cm
  of latitude, far finer than the source rationals.

---

## 🧾 Evidence

- Solver: `tools/solve_037.py`
- Bundled artifact: `artifacts/037.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\osint.jpg`
- EXIF evidence screenshot: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/037`
- Download: `https://downloads.hackmyvm.eu/challenges/037.zip`
- OpenStreetMap at the coordinates:
  `https://www.openstreetmap.org/#map=13/58.967463/18.316396`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/037-Stockholm-Archipelago)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
