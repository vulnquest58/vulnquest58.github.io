---
layout: page
title: "Excel Macro Flag - HackMyVM Writeup"
subtitle: "Challenge 043 ships a macro-enabled Excel workbook. An .xlsm file is an Office Open XML package - a ZIP - and its VBA source lives in xl/vbaProject.bin."
permalink: /ctf/writeups/challenges/misc/043-excel-macro-flag/
category: misc
challenge_name: "Excel Macro Flag"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #043 — Excel Macro Flag
- **Category:** Misc
- **Author:** @eMVee
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{b63ce4efbf0b4214a470a707d34bc3ba}`

Challenge 043 ships a macro-enabled Excel workbook. An `.xlsm` file is an
Office Open XML package - a ZIP - and its VBA source lives in
`xl/vbaProject.bin`. Extracting the macro blob and scanning its strings
recovers the flag from a source comment, next to a deliberate decoy message
telling the reader that "this is not the flag".

---

## 📝 Description

The challenge page states:

> Capture the flag from this MS Excel File.

and links `043.zip`, which contains `Challenge.xlsm`.

---

## 🔍 Analysis

### Workbook as an archive

Renaming or unpacking the workbook reveals the standard OOXML layout. The
macro project is stored as `xl/vbaProject.bin`, a compound binary that keeps
the compiled and compressed VBA source.

### Macro inspection

Reading the printable strings of `vbaProject.bin` exposes the macro's source
literals, including the procedure name `Flag` and two contradictory messages:

- `Here is the flag: HMV{b63ce4efbf0b4214a470a707d34bc3ba}`
- `This is not the flag`

The decoy `MsgBox` demonstrates the classic misdirection pattern: the real
value sits in a comment/string, while the visible dialog claims otherwise. The
flag is the only UUID-shaped `HMV{...}` literal in the blob.

### Why not open the workbook?

Enabling macros in a hostile workbook executes untrusted code. Static
inspection of the package is both safer and sufficient here; no macro needs to
run to recover a string constant.

---

## 💡 Solution / Approach

### Solver

`tools/solve_043.py` is stdlib-only. It reads `artifacts/043.zip`, extracts
the nested `Challenge.xlsm` in memory, opens it as a second ZIP, reads
`xl/vbaProject.bin`, scans for printable ASCII strings, prints the ones that
mention "flag", and selects the single `HMV{32-hex}` literal.

```powershell
python tools\solve_043.py
```

### Output

```
[*] artifact      : artifacts/043.zip
[*] vbaProject.bin: 13824 bytes
[*] macro string  : This is not the flagA@*
[*] macro string  : Here is the flag: HMV{b63ce4efbf0b4214a470a707d34bc3ba}
[*] macro string  : ub Flag(X)
[*] macro string  : Flag
[*] macro string  : Flag
[+] FLAG          : HMV{b63ce4efbf0b4214a470a707d34bc3ba}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The solver
recovers it directly from the shipped workbook's macro blob, matching the
published entry; no live submission was performed. The decoy string is
documented above so the selection is not arbitrary: only one UUID-shaped
candidate exists.

### Flag

```
HMV{b63ce4efbf0b4214a470a707d34bc3ba}
```

---

## 📚 Lessons Learned

- Office documents are ZIP containers; unzipping is the safest first step when
  a file is untrusted.
- VBA source constants survive in `vbaProject.bin` even without running the
  macro.
- Treat in-document messages as untrusted: a `MsgBox` that says "this is not
  the flag" is itself content under the attacker's control.
- Prefer static extraction over enabling macros in an unknown workbook.

---

## 🧾 Evidence

- Solver: `tools/solve_043.py`
- Bundled artifact: `artifacts/043.zip`
- Working copy of the workbook: `[private evidence archive]`
- Third-party corroboration: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/043`
- Download: `https://downloads.hackmyvm.eu/challenges/043.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/043-Excel-Macro-Flag)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
