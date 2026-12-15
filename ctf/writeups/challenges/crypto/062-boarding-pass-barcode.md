---
layout: page
title: "Boarding Pass Barcode - HackMyVM Writeup"
subtitle: "The attachment is a boarding pass image containing two Code 128 barcodes."
permalink: /ctf/writeups/challenges/crypto/062-boarding-pass-barcode/
category: crypto
challenge_name: "Boarding Pass Barcode"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #062 — Boarding Pass Barcode
- **Category:** Crypto
- **Author:** @BlackCage
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{1_l0v3_c0d3_128}`

The attachment is a boarding pass image containing two Code 128 barcodes.
One barcode is clean and decodes to `SEAT: HMV{1_l0v3_c0d3_128}`; the second
copy is obscured by a stain and cannot be read. The solver locates the
barcode band automatically, extracts run widths, and decodes Code 128 with a
module-width sweep and the modulo-103 checksum.

---

## 📝 Description

```
Help us find the seat number!
```

The archive contains `062.png`, a 2604x1116 boarding pass graphic.

---

## 🔍 Analysis

### Code 128 essentials

Code 128 encodes each symbol as eleven modules split into three bars and
three spaces, plus a stop pattern of thirteen modules. A start code selects
the character set (A, B or C), data follows, and a checksum symbol equal to

```
(start + sum(i * value_i)) mod 103
```

precedes the stop. The reference patterns for values 0–106 are standard
(ISO/IEC 15417).

### Scene layout

| Region (x range) | Content | Result |
| --- | --- | --- |
| 446–805 | solid stain / graphic block | 3 transitions, ignored |
| 1132–1836 | first barcode | 175 runs, checksum valid |
| 1980–2540 | coffee-damaged copy | 85 runs, no valid decode |

The barcode band occupies rows 859–976 of the image. The solver profiles dark
columns across that band and groups ink into clusters, tolerating small gaps
between bars.

---

## 💡 Solution / Approach

### Step 1: find the band and clusters

Rows are taken from 77% to 87.5% of the image height. A column is "dark" when
more than 40% of its pixels are below mid-grey. Contiguous ink separated by
at most 40 blank columns forms a cluster; clusters narrower than 300 px are
discarded.

### Step 2: rebuild run widths

For each cluster the solver measures alternating bar/space runs. A valid
Code 128 cluster must have `6` runs per symbol plus the 7-run stop, i.e.
`(len(runs) - 7) % 6 == 0`.

### Step 3: sweep the module width

The span divided by the module count (`11 per symbol + 13 for the stop`)
gives an initial module estimate; the solver sweeps ±0.05 px in 0.0005 steps,
rounds every run edge to module counts, requires increments in `1..4`, and
checks the stop pattern `2 3 3 1 1 1 2`.

### Step 4: decode and validate

Each data group must sum to 11 and match the published pattern table. The
solver recomputes the checksum and accepts only matching clusters. On the
first clean barcode the start code is 104 (set B), the checksum is 53, and the
decoded text contains the seat assignment.

### Solver

`tools/solve_062.py` needs Pillow only for PNG loading and performs all
barcode logic itself.

```powershell
python -X utf8 -u tools\solve_062.py
```

### Evidence

Solver output:

```
[*] 062.png: 2604x1116
[*] barcode band rows 859..976
[*] ink clusters with span >= 300px: [(446, 805), (1132, 1836), (1980, 2540)]
[*] x=446..805: 3 runs - no valid Code 128 decode (expected for the damaged copy)
[*] x=1132..1836: 175 runs, module=2.193px, start code 104, checksum 53 OK
[*] decoded text: 'SEAT: HMV{1_l0v3_c0d3_128}'
[*] x=1980..2540: 85 runs - no valid Code 128 decode (expected for the damaged copy)
FLAG: HMV{1_l0v3_c0d3_128}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{1_l0v3_c0d3_128}
```

### Reliability Notes

- Two regions fail decoding by design: a solid graphic block and the
  stained copy of the barcode. Their failure is reported, not hidden.
- The accepted decode is backed by three independent checks: start code,
  per-symbol pattern membership, and the modulo-103 checksum.
- No submit-based verification is possible; the extracted value was matched
  against the authoritative flag record.

---

## 📚 Lessons Learned

1. Code 128 is self-checking; the checksum turns a noisy candidate into a
   trustworthy decode.
2. Sweeping the module width around a geometric estimate is robust against
   resampling and print scaling.
3. Clustering dark columns before measuring runs keeps a stain or logo from
   corrupting the barcode profile.
4. When two copies of the same data exist, decode all candidates and keep the
   one that passes integrity checks.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact: `artifacts\062.zip` (`062.png`)
- Solver: `tools\solve_062.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/062`
- Code 128 specification: ISO/IEC 15417
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/062-Boarding-Pass-Barcode)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
