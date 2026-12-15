---
layout: page
title: "Whitespace and Morse - HackMyVM Writeup"
subtitle: "Challenge 081 ships a single message.txt that contains nothing but spaces, tabs and newlines."
permalink: /ctf/writeups/challenges/crypto/081-whitespace-and-morse/
category: crypto
challenge_name: "Whitespace and Morse"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #081 — Whitespace and Morse
- **Category:** Crypto
- **Author:** @MrMidnight
- **Difficulty:** Not rated by the platform
- **Flag:** `D0NT_W0RRY_GUY5_B3_B4CK_S00N!_G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)`

Challenge 081 ships a single `message.txt` that contains nothing but spaces,
tabs and newlines. Replacing space with `0` and tab with `1` reveals a
three-region whitespace cipher: a binary block, a Morse block using
space/tab as dot/dash, and a second binary block with variable-width codes.

Decoding all three regions in order reproduces the wrapper-less plaintext
retained as the challenge answer:

```
D0NT_W0RRY_GUY5_B3_B4CK_S00N!_G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)
```

---

## 📝 Description

The challenge page gives no payload; it only instructs the solver to open the
attached file:

```
Open message.txt, decrypt the contents and get the flag.
```

The attachment is `081.zip`, which contains a single `message.txt` of 918
bytes whose alphabet is restricted to `0x20` (space), `0x09` (tab) and
`0x0a` (newline).

---

## 🔍 Analysis

### File shape

The file has 129 lines with no carriage returns. Three blank-line-delimited
regions appear:

| Region | Lines | Encoding |
| --- | --- | --- |
| 1 | 16 | 8 bits per line, space = 0, tab = 1 |
| 2 | 14 | Morse, one character per line, space = dot, tab = dash |
| 3 | 91 + padding | variable-width binary codes, space = 0, tab = 1 |

Region 3 interleaves code lines with single-character separator lines and
ends with a two-space zero-padding line that decodes to NUL.

### First region

The first 16 lines are exactly 8 bits wide, so each line is one ASCII
character. Decoding gives `D0NT_W0RRY_GUY5_`.

### Second region

The Morse block has no explicit delimiters beyond the line breaks, so every
line is one Morse symbol. Decoding gives `B3_B4CK_S00N!_`. Note the digit
ambiguity: `...--` is three and `..---` is two, so the digit glyphs must be
read carefully.

### Third region

The remaining lines alternate between a binary code and a one-character
separator line. Each code line is one ASCII value; the separator lines are
discarded. The codes scan as `G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)`.

---

## 💡 Solution / Approach

### Solver

`tools/solve_081.py` reads `artifacts/081.zip`, segments the three regions,
decodes each with the same line rule, and concatenates the parts.

```powershell
python -X utf8 -u tools\solve_081.py
```

### Evidence

Solver output:

```
FLAG: D0NT_W0RRY_GUY5_B3_B4CK_S00N!_G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)
```

### Flag

```
D0NT_W0RRY_GUY5_B3_B4CK_S00N!_G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)
```

### Reliability Notes

- **Status: decided.** The decoded text is deterministic and the decoder
  reproduces it exactly, but the challenge page states no flag format and the
  reference material notes that no standard `HMV{...}` wrapper is shown.
- The retained answer is the wrapper-less plaintext. A wrapped alternative,
  `HMV{D0NT_W0RRY_GUY5_B3_B4CK_S00N!_G0TT4_T4K3_C4R3_0F_S0ME_BU51N355_AR0UND_H3R3:)}`,
  is documented here for completeness but is not the recorded value.
- No submission response is used as evidence for this writeup; verified only
  against the authoritative flag record and the decryptor output.

---

## 📚 Lessons Learned

1. Whitespace-only files are a classic hiding place; map the alphabet to bits
   before attempting any text-level analysis.
2. Blank lines are structural: here they separate three independent encodings
   and must not be stripped blindly.
3. Morse digits are easy to transpose; `...--` (3) and `..---` (2) differ by a
   single dash.
4. Region 3 needs a rule for separator and padding lines, not a fixed width.
5. When the plaintext itself is the answer and the page shows no wrapper,
   document the wrapper-less decision rather than inventing one.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact record: `[private evidence archive]`
- Repository artifact: `artifacts/081.zip`
- Solver: `tools/solve_081.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/081`
- Reference: `[private evidence archive]` (section 081)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/081-Whitespace-And-Morse)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
