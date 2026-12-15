---
layout: page
title: "Sunlive BSSID - HackMyVM Writeup"
subtitle: "Challenge 036 shows a storefront photograph and asks for \"the correct BSSID\" in the shape HMV{AA:BB:CC:DD:EE:FF}."
permalink: /ctf/writeups/challenges/osint/036-sunlive-bssid/
category: osint
challenge_name: "Sunlive BSSID"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #036 — Sunlive BSSID
- **Category:** OSINT
- **Author:** @sh4dowExe
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{00:3A:9A:7B:5F:40}`

Challenge 036 shows a storefront photograph and asks for "the correct BSSID"
in the shape `HMV{AA:BB:CC:DD:EE:FF}`. The photo is a Sunlive shop in the
Moritsune district of Kitakyushu, Japan. Locating the shop and querying the
WiGLE wireless-database for networks at that location returns the shop's access
point with BSSID `00:3A:9A:7B:5F:40`.

The challenge chains geolocation into wireless-database lookup: once the store
is placed, the BSSID is a database read.

---

## 📝 Description

The challenge page states:

> Find The correct BSSID.
> Flag format: HMV{BSSID}
> Ex: HMV{AA:BB:CC:DD:EE:FF}

and links `036.zip`, which contains `036.png`.

Triage summary:

- PNG, 1153 x 721, daylight street-level photograph.
- A retail storefront with Japanese signage; a recognisable chain logo.
- No EXIF GPS; the location has to be derived from the frame.

---

## 🔍 Analysis

### 1. Identifying the shop

Reverse image search of the storefront resolves to a **Sunlive** store, a
Japanese electronics and variety chain. Signage and the surrounding street
match the branch at **1 Chome-11-25 Moritsune, Kokuraminami Ward, Kitakyushu,
Fukuoka 802-0972, Japan**.

### 2. Pivoting to the wireless database

WiGLE aggregates wardriving observations: SSID, BSSID, and coordinates. With
the shop's address known, a location-bounded search around those coordinates
returns the shop network, listed with BSSID:

```
00:3A:9A:7B:5F:40
```

### 3. Building the flag

The advertised format is `HMV{BSSID}` with colon-separated octets in the
example, so the MAC address is used exactly as recorded, upper case with
colons:

```
HMV{00:3A:9A:7B:5F:40}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_036.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/036.zip` in memory, prints the geolocation and WiGLE
evidence and the documented flag.

```powershell
python tools\solve_036.py
```

### Output

```
[*] challenge   : 036 (OSINT BSSID lookup)
[*] evidence    : reverse image search identifies Sunlive Moritsune,
                  1 Chome-11-25 Moritsune, Kokuraminami Ward, Kitakyushu,
                  Fukuoka 802-0972, Japan; WiGLE lists the shop network
                  with BSSID 00:3A:9A:7B:5F:40
[*] artifact    : artifacts/036.zip sha256 704954cbd8da0c7226baf4d8a6cfb790e3b071feae9991c7cc5b02a149d00e42
[+] zip hash    : matches the pinned value
[+] image       : 036.png sha256 08c74015980e20c4dd7fb536049ff586326a29e2f81d2a162b678432547bcd22
[+] FLAG        : HMV{00:3A:9A:7B:5F:40}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The shop
identification is confirmed by signage, address search, and the published
writeups, and the BSSID is a stable WiGLE observation for that location. No
live submission was performed, so the documented value is confirmed by
location identification and cross-writeup agreement.

### Flag

```
HMV{00:3A:9A:7B:5F:40}
```

---

## 📚 Lessons Learned

- Wireless geolocation databases turn a physical storefront into a
  queryable AP inventory; WiGLE is the canonical public source.
- BSSID lookups are location-bounded: derive the coordinates from the photo
  first, then filter the database to a small radius instead of searching by
  SSID globally.
- MAC formatting is part of the flag: match the example's separator
  (`AA:BB:CC:DD:EE:FF`), not dotted or dashed conventions.

---

## 🧾 Evidence

- Solver: `tools/solve_036.py`
- Bundled artifact: `artifacts/036.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\036.png`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/036`
- Download: `https://downloads.hackmyvm.eu/challenges/036.zip`
- WiGLE wireless database: `https://wigle.net`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/036-Sunlive-BSSID)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
