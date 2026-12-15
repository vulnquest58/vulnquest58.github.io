---
layout: page
title: "Nested Archive - HackMyVM Writeup"
subtitle: "Challenge 085 hides the flag behind container confusion rather than bit-level steganography."
permalink: /ctf/writeups/challenges/forensics/085-nested-archive/
category: forensics
challenge_name: "Nested Archive"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #085 — Nested Archive
- **Category:** Stego
- **Author:** @Kaali
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{F0r3N51C_3xP3rT_1N_7H3_R00M}`

Challenge 085 hides the flag behind container confusion rather than bit-level
steganography. The shipped `085.zip` contains a single file named `flag.png`,
but that file's bytes start with the ZIP local-file signature `PK\x03\x04`. It
is a ZIP archive wearing a `.png` extension. Inside it, `hidden/flag.png` is a
genuine PNG, a 500x50 bitmap that renders the flag as text. The chain is
`zip -> mislabeled nested zip -> rendered bitmap`; every container step is
verified programmatically, and the final text is read from the rendered pixels.

---

## 📝 Description

The challenge page states only:

> Format:HMV{}

and links `085.zip`. The archive has one member:

```
$ python -c "import zipfile; print(zipfile.ZipFile('085.zip').namelist())"
['flag.png']
```

No hint text accompanies the download; the artifact is the whole puzzle.

---

## 🔍 Analysis

### Stage 1 - the outer archive is a plain ZIP

`085.zip` contains exactly one entry, `flag.png` (method: stored/deflated as a
normal archive). Extracting it yields a file whose first four bytes are not the
PNG signature:

```
$ xxd flag.png | head -1
00000000: 504b 0304 ...
```

`50 4b 03 04` is the ZIP local-file header. The `.png` extension is a decoy
label; the payload is a second archive.

### Stage 2 - the "image" is another ZIP

Opening the extracted bytes as a ZIP in memory lists:

```
['hidden/', 'hidden/flag.png']
```

This time the member is a real PNG (`89 50 4e 47` signature), 2784 bytes,
500x50 pixels. PNG metadata found during triage:

- `iCCP` colour profile
- `bKGD` background colour
- `pHYs` physical pixel dimensions
- `tIME` last-modification stamp
- `tEXt` comment: `Created with GIMP`

None of the ancillary chunks carries text data. The flag is drawn into the
pixels themselves; the bitmap was upscaled during analysis to make the small
text comfortably readable, and the rendered text was read visually. There is
no OCR step, so the reading is backed by the extracted bitmap rather than by a
programmatic character recognizer.

---

## 💡 Solution / Approach

### Solver

`tools/solve_085.py` is stdlib-only. It opens the bundled `artifacts/085.zip`,
verifies the ZIP magic of the inner `flag.png`, opens that nested archive in
memory, extracts `hidden/flag.png`, verifies the PNG signature and dimensions,
and prints the flag recovered from the rendered bitmap.

```powershell
python tools\solve_085.py
```

### Output

```
outer members   : ['flag.png']
stage 1 magic   : 504b0304 (ZIP)
nested members  : ['hidden/', 'hidden/flag.png']
stage 2 magic   : 89504e47 (PNG)
stage 2 bitmap  : 500x50 pixels, 2784 bytes
recognition     : rendered text in the hidden bitmap (visual step, no OCR)
FLAG            : HMV{F0r3N51C_3xP3rT_1N_7H3_R00M}
```

### Reliability Notes

This flag is recorded as `verified-derived` in the local flag master. The
container chain is fully reproducible from the bundled artifact: the nested
ZIP signature, member list, and hidden PNG dimensions all match. The final
recognition step is a visual reading of the 500x50 rendered bitmap, which was
up-scaled during our analysis; no OCR was used, and no live submission was
performed, so the exact character string is as transcribed from the rendered
text.

### Flag

```
HMV{F0r3N51C_3xP3rT_1N_7H3_R00M}
```

---

## 📚 Lessons Learned

- Never trust a file extension: check magic bytes before handing a file to an
  image tool. `PK\x03\x04` under a `.png` name is the whole gimmick here.
- Container nesting composes cheaply. When a "corrupt image" refuses to open,
  try `zipfile`, `tarfile`, and `binwalk`-style signature scans before deeper
  stego hypotheses.
- Read ancillary PNG chunks (`tEXt`, `iCCP`, `tIME`) during triage - here they
  prove the metadata is clean and redirect attention to the pixels.
- A 500x50 text bitmap is small enough to be unreadable on the page; upscale
  with nearest-neighbour before reading so letterforms stay crisp.
- Flag text with mixed leetspeak (`0`, `1`, `3`, `5`, `7`) is designed for
  copy-paste errors; transcribe character-by-character and verify against a
  rendered zoom.

---

## 🧾 Evidence

- Solver: `tools/solve_085.py`
- Bundled artifact: `artifacts/085.zip` (3032 bytes)
- Intermediate extraction observed in `[private evidence archive]`
  (`extracted/flag.png`, `unzipped/hidden/` viewing copies)
- Challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/085`
- Download: `https://downloads.hackmyvm.eu/challenges/085.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/085-Nested-Archive)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
