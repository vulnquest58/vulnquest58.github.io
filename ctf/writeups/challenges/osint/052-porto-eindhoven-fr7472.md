---
layout: page
title: "Porto-Eindhoven FR7472 - HackMyVM Writeup"
subtitle: "Challenge 052 hides a flight itinerary behind two nested encodings."
permalink: /ctf/writeups/challenges/osint/052-porto-eindhoven-fr7472/
category: osint
challenge_name: "Porto-Eindhoven FR7472"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #052 — Porto-Eindhoven FR7472
- **Category:** OSINT
- **Author:** @sh4dowExe
- **Difficulty:** Not rated by the platform
- **Flag:** `HVM{Porto-OPO-Eindhoven-EIN-FR7472}`

Challenge 052 hides a flight itinerary behind two nested encodings. The text
file carries a base64 blob that decodes to a Malbolge program, and an
ASCII85 blob that decodes to the Dante passage where the word *Malebolge*
comes from. Running the Malbolge program prints `10:11:2023:14:00`, a
DD:MM:YYYY:HH:MM timestamp: 10 November 2023, 14:00. Flight databases show
Ryanair FR7472 departing Porto (OPO) for Eindhoven (EIN) at exactly that time,
and the attached aerial photograph shows the destination airport. The flag is
`HVM{Porto-OPO-Eindhoven-EIN-FR7472}` - the author's `HVM` wrapper typo is
kept verbatim because the description advertises it.

---

## 📝 Description

The challenge page states:

> Flag inside the file. Format: HVM{City-XXX-City-XXX-FLIGHT_CODE}

and links `052.zip`. The archive contains `052.txt` and `052.png`.

Triage summary:

- `052.txt`: 709 bytes, 14 lines; a signature line (`Sh4dowExe`), a base64
  line, and an ASCII85 line.
- `052.png`: 1515 x 749, a dark and grainy aerial view - an airport at night.
- `HVM` (not `HMV`) in the advertised format is intentional and preserved.

---

## 🔍 Analysis

### 1. The text file

The relevant lines are:

```
Sh4dowExe
B64: <164-character base64 blob>
A85: <138-character ascii85 blob>
```

### 2. Stage 1 - ASCII85 to Dante

Decoding the A85 blob (standard Ascii85, no Adobe delimiters) yields a tercet
from Dante's *Inferno*, canto XXI, lines 70-72 - the passage that names
*Malebolge*, the eighth circle of hell:

```
Di qua, di là, su per lo sasso tetro
vidi demon cornuti con gran ferze,
che li battien crudelmente di retro.
```

Malebolge is the thematic hint: the next stage is the esoteric language
**Malbolge**, named after that same circle.

### 3. Stage 2 - base64 to Malbolge

The base64 blob decodes to 123 bytes of Malbolge source:

```
RCdgQV4/XVxJO3tGV1Z3UzRRdHIwYG9vSmw3WiInRERCQkFSYWFfdSl5W1p2b3RtM3FTaS9tbGVNaWhhJ2VeY1wiIV9eQFxbVFN3VzlPTk1McEpPSGxGS0RDZypAZD49QjtAPzhcNjU0WDgxNjU0MyxQKilNbm0lSUg1
```

and the A85 blob, for reference:

```
6tmc`F^ZgDA8*0&i%-!lFWbX7EZf1:+ELt4F)N1CATVs2%178mA8*/sASl@'+Cf>1DKU&8+Cf>-+D5_'DBNP&EdD:J%16TYAKYf'+C\c$FD5<(+CfG7A7]RoASuU$+Co1/Eb0?5D_;
```

### 4. Running Malbolge

Malbolge has no assembler; the program is executed directly. After the
counter-intuitive initial state workaround (the `crazy` operation on a
59049-cell memory with the classic encryption table), the interpreter halts
after exactly 84 steps and prints:

```
10:11:2023:14:00
```

The most plausible reading is DD:MM:YYYY:HH:MM - 10 November 2023 at 14:00.

### 5. Resolving the flight

Flight recorders and schedule archives list Ryanair **FR7472** on
10 November 2023 with a 14:00 departure from **Porto (OPO)** to
**Eindhoven (EIN)**. The attached night-time aerial photograph is consistent
with Eindhoven Airport: a single terminal apron and the characteristic
runway lighting layout.

### 6. Building the flag

The advertised format is `HVM{City-XXX-City-XXX-FLIGHT_CODE}` with airport
codes in the third position of each group, so:

```
HVM{Porto-OPO-Eindhoven-EIN-FR7472}
```

The author's `HVM` prefix is not corrected: the description defines it, and
the accepted value was presumably submitted that way.

---

## 💡 Solution / Approach

### Solver

`tools/solve_052.py` is stdlib-only. It verifies the pinned ZIP and image
hashes from `artifacts/052.zip` in memory, confirms both embedded blobs are
present in `052.txt`, decodes the A85 blob to the Dante quote, runs the
base64-decoded Malbolge program through an embedded interpreter, and prints
the itinerary evidence and flag.

```powershell
python tools\solve_052.py
```

### Output

```
[*] challenge   : 052 (OSINT layered encoding + flight lookup)
[*] stage 1     : ASCII85 -> Dante, Inferno XXI 70-72 (Malebolge)
[*] stage 2     : base64 -> Malbolge program
[*] dante       : Di qua, di là, su per lo sasso tetro / vidi demon cornuti con gran ferze, / che li battien crudelmente di retro.
[*] malbolge    : 123 bytes of source
[*] interpreter : halt after 84 steps
[*] output      : 10:11:2023:14:00  (DD:MM:YYYY:HH:MM)
[*] flight      : Ryanair FR7472, Porto (OPO) -> Eindhoven (EIN),
                  10 November 2023 14:00; the attached aerial view
                  shows the destination airport
[*] artifact    : artifacts/052.zip sha256 9df8cc5f4a2b4264d6b117fde3cf02e28b42d90cb4e0fa88c990bc9c015a7547
[+] zip hash    : matches the pinned value
[+] member      : 052.txt contains both embedded blobs
[+] image       : 052.png sha256 202d001445e8bb4e92aa1f0dc0ff789708434fd331558af222f741627a566c3d
[+] FLAG        : HVM{Porto-OPO-Eindhoven-EIN-FR7472}
```

During preparation one intermediate constant was mis-typed (a single base64
character at offset 100), producing `10:11:O3:14:00`; the blob was re-extracted
from the artifact and verified character by character before this documented
run.

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. Each stage
is deterministic from the artifact: the A85 decode gives Dante, the base64
decode gives a Malbolge program that halts with the timestamp, and the flight
number/time pair resolves to one route. The image corroborates the destination
but is not relied on alone. No live submission was performed.

### Flag

```
HVM{Porto-OPO-Eindhoven-EIN-FR7472}
```

---

## 📚 Lessons Learned

- Esolangs are a valid intermediate layer: a decoded blob that looks like line
  noise may be Malbolge, and thematic hints (Dante's *Malebolge*) point at it.
- ASCII85 has no magic header; try `a85decode(adobe=False)` on any 85-alphabet
  blob before assuming it is base64.
- Timestamp encodings need a leap of interpretation (here DD:MM:YYYY vs the
  US ordering); cross-check with a data source that can only fit one ordering.
- Keep the author's typo in the wrapper when the description defines it; the
  accepted checker was built against `HVM{...}`, not `HMV{...}`.

---

## 🧾 Evidence

- Solver: `tools/solve_052.py`
- Bundled artifact: `artifacts/052.zip`
- Working copy: `[private evidence archive]` and
  `052.png`
- Exact blob extraction: `[private evidence archive]`
- Constant diff tool: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/052`
- Download: `https://downloads.hackmyvm.eu/challenges/052.zip`
- Dante, Inferno XXI (Wikisource): `https://it.wikisource.org/wiki/Inferno_-_Canto_XXI`
- Malbolge (Try It Online): `https://tio.run/#malbolge`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/052-Porto-Eindhoven-FR7472)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
