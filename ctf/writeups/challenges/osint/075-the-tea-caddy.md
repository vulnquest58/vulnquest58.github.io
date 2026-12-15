---
layout: page
title: "The Tea Caddy - HackMyVM Writeup"
subtitle: "Challenge 075 shows a Paris street corner and asks for the name of the shop whose black board on the lower right of the frame is empty."
permalink: /ctf/writeups/challenges/osint/075-the-tea-caddy/
category: osint
challenge_name: "The Tea Caddy"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #075 — The Tea Caddy
- **Category:** OSINT
- **Author:** @josemlwdf
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{The_Tea_Caddy}`

Challenge 075 shows a Paris street corner and asks for the name of the shop
whose black board on the lower right of the frame is empty. Reverse image
search identifies the source stock photograph (Depositphotos 13245599), and a
clearer version of the same shot reads the shop sign next to the green house
at 14 Rue de l'Abbé Grégoire, 75006 Paris: **The Tea Caddy**. The
advertised format `HMV{Xxx_Xxx_Xxxxx}` matches the three-word name with
underscores.

The challenge is a stock-photo pivot: the same scene exists in higher quality
elsewhere, which resolves text unreadable in the supplied crop.

---

## 📝 Description

The challenge page states:

> What's the name of the place with the empty black board on the right bottom
> of the image.
> Flag like: HMV{Xxx_Xxx_Xxxxx}

and links `075.zip`, which contains `75.jpg` (1,678,207 bytes).

Triage summary:

- JPEG, large file, street-level view of a Paris intersection.
- Lower right: a black board (empty) mounted next to a green-painted house.
- The supplied frame crops or blurs the adjoining shop signage.

---

## 🔍 Analysis

### 1. Reading the scene

The photograph shows a classic Paris street corner: cream stone facades, a
corner café, and a small shopfront beside a green-painted house on the right.
The empty black board at the lower right is the identifier the prompt uses - the
name that should be on it belongs to the shop operating from that frontage.

### 2. Stock-photo pivot

Reverse image search returns the original stock image: **Depositphotos
13245599**. Stock agencies host the same frame at higher resolution, and the
agency page (and its watermarked preview) shows more of the scene than the
challenge crop.

### 3. Identifying the shop

In the clearer frame, the shop beside the green house carries a sign reading
**The Tea Caddy**. The address resolves to **14 Rue de l'Abbé Grégoire, 75006
Paris** - the tea shop still operating at that frontage in the
Saint-Germain-des-Prés area.

### 4. Building the flag

The format `HMV{Xxx_Xxx_Xxxxx}` maps directly to the three words of the shop
name, separated by underscores and capitalised as written:

```
HMV{The_Tea_Caddy}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_075.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/075.zip` in memory, prints the stock-photo and address
evidence and the documented flag.

```powershell
python tools\solve_075.py
```

### Output

```
[*] challenge   : 075 (OSINT shop identification)
[*] evidence    : reverse image search identifies Depositphotos image
                  13245599; the clearer frame shows the shop with the
                  empty black board beside the green house at
                  14 Rue de l'Abbe Gregoire, 75006 Paris - the sign
                  reads The Tea Caddy
[*] artifact    : artifacts/075.zip sha256 f96568a24ce2a7996e78a61f1848a778e704d36d0396d160550f356b948b5f03
[+] zip hash    : matches the pinned value
[+] image       : 75.jpg sha256 35989931c04c2c74d2f90d3bba04b7b0a099c6aec8ba65c1151bdaaec27c7402
[+] FLAG        : HMV{The_Tea_Caddy}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The stock
image identifies the exact frame and the clearer version reads the sign
directly; the shop name matches the advertised format cleanly. No live
submission was performed, so the documented value is confirmed by the image
pivot and cross-writeup agreement.

### Flag

```
HMV{The_Tea_Caddy}
```

---

## 📚 Lessons Learned

- Geotag-free street photos often exist as stock images; pivoting to the
  agency version upgrades resolution and reveals cropped signage.
- The prompt's "empty black board" is an anchor: find the shop that occupies
  that frontage, not just any business in the frame.
- Format templates leak structure (`Xxx_Xxx_Xxxxx` = three words), which
  confirms the identification before you commit to the flag.

---

## 🧾 Evidence

- Solver: `tools/solve_075.py`
- Bundled artifact: `artifacts/075.zip`
- Working copy: `[private evidence archive]` and
  `...\extracted\75.jpg`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/075`
- Download: `https://downloads.hackmyvm.eu/challenges/075.zip`
- Depositphotos source image: `https://depositphotos.com/home.html?qview=13245599`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/075-The-Tea-Caddy)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
