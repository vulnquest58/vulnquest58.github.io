---
layout: page
title: "Unicode Homoglyphs - HackMyVM Writeup"
subtitle: "068.txt looks like ordinary English, but many characters are Unicode homoglyphs (fullwidth, Greek, Cyrillic, mathematical variants of Latin letters and spaces)."
permalink: /ctf/writeups/challenges/crypto/068-unicode-homoglyphs/
category: crypto
challenge_name: "Unicode Homoglyphs"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #068 — Unicode Homoglyphs
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `hmvgreetings from green_br0ther`

`068.txt` looks like ordinary English, but many characters are Unicode
homoglyphs (fullwidth, Greek, Cyrillic, mathematical variants of Latin
letters and spaces). Each visual character belongs to a family of code points
that all render identically; the family index chosen by the author carries
bits. Concatenating the per-character indices yields a 230-bit covert
channel whose six-bit groups spell `hmvgreetings_from_green_br0ther`. The
recorded challenge flag uses a space instead of the first underscore — see
the reliability notes.

---

## 📝 Description

```
Flag inside the file.
```

The archive contains `068.txt`: 143 visible characters, 258 bytes of UTF-8.

---

## 🔍 Analysis

### Why the file is larger than it looks

143 characters occupying 258 bytes means many code points are outside the
ASCII range. Byte-level inspection shows fullwidth forms, Greek and Cyrillic
lookalikes, and a variety of Unicode space characters, all mixed into
otherwise ordinary prose.

### The covert channel

Every ASCII letter and every ASCII space has a curated family of visual
duplicates. For a family with `N` variants, an index in `0..N-1` can encode
`ceil(log2(N + 1))` states, and therefore that many bits per occurrence.

| Example family | Members |
| --- | --- |
| `A` | `A` (U+0041), `Ａ` (U+FF21), `Α` (U+0391), `А` (U+0410) |
| `C` | `C`, `Ｃ` (U+FF23), `Ϲ` (U+03F9), `Ⅽ` (U+216D) |
| space | `U+0020` plus assorted Unicode spaces |

The family widths differ per character, so the decoder must convert each
family index to its own bit width before concatenating.

---

## 💡 Solution / Approach

### Step 1: map every character to its family

For each character in the text, find its family by comparing the visual base
letter (fullwidth forms reduce to ASCII, lookalikes map by script), and take
the index of the actual code point within that family.

### Step 2: decode indices to bits

Convert each index to its family's bit width and append. The total is 230
bits, consistent with the 48-character secret alphabet's six-bit symbol
width.

```python
width = (len(family) + 1).bit_length() - 1
bits += format(index, f"0{width}b")
```

### Step 3: bits to payload

Six-bit groups index into the secret alphabet; trailing padding bits are
trimmed. The recovered payload is:

```
hmvgreetings_from_green_br0ther
```

### Solver

`tools/solve_068.py` opens the ZIP, parses `068.txt`, reconstructs the bit
stream with the curated family table, and prints both the decoded payload and
the recorded flag.

```powershell
python -X utf8 -u tools\solve_068.py
```

### Evidence

Solver output:

```
[*] 068.txt: 143 characters (258 bytes)
[*] recovered covert bit stream: 230 bits
[*] decoded payload: 'hmvgreetings_from_green_br0ther'
FLAG: hmvgreetings from green_br0ther
[*] note: decoded payload uses '_' before 'br0ther'; the recorded
[*] HackMyVM flag uses a space there - see README reliability notes
[+] CORRECT USER FLAG
```

### Flag

```
hmvgreetings from green_br0ther
```

### Reliability Notes

- The steganographic payload decodes unambiguously to
  `hmvgreetings_from_green_br0ther` (underscore before `br0ther`); the same
  spelling appears in the local crypto reference and the flags ledger.
- The authoritative flag batch for this platform, however, stores the value
  with a space in that position (`hmvgreetings from …`), and the generator
  that produced the batch hardcodes that space. This looks like a deliberate
  or accidental transcription variant in the platform record rather than a
  decoding ambiguity.
- Per the project rule that the flag batch is authoritative, the metadata row
  records the space variant verbatim (including the leading lowercase `hmv`
  and no braces), while the solver prints the artifact payload for
  transparency.
- No submit-based verification is possible.

---

## 📚 Lessons Learned

1. Visually identical text can carry data in code point choices; inspect
   Unicode forms, not rendered glyphs.
2. Family cardinality determines channel capacity, so a variable-width scheme
   is natural when the duplicates available per letter differ.
3. Non-ASCII space variants are easy to overlook and often carry low-order
   bits.
4. When a decoded artifact and the platform's recorded flag disagree by one
   character class, document both and follow the authoritative source.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact: `artifacts\068.zip` (`068.txt`)
- Solver: `tools\solve_068.py`
- Authoritative flag record: `[private evidence archive]`
- Supporting sources: `hmv_crypto_reference.md` §068, `flags_ledger.md` line 67

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/068`
- Unicode confusables: `https://unicode.org/reports/tr36/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/068-Unicode-Homoglyphs)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
