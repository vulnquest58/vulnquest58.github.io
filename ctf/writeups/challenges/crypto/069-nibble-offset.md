---
layout: page
title: "Nibble Offset - HackMyVM Writeup"
subtitle: "The attachment is four bytes: 8d 08 13 b0. Splitting each byte into two nibbles and adding 0x40 maps the eight nibbles onto the glyph range @ABCDEFGHIJKLMNO, producing HM@HACK@."
permalink: /ctf/writeups/challenges/crypto/069-nibble-offset/
category: crypto
challenge_name: "Nibble Offset"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #069 — Nibble Offset
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HM@HACK@`

The attachment is four bytes: `8d 08 13 b0`. Splitting each byte into two
nibbles and adding `0x40` maps the eight nibbles onto the glyph range
`@ABCDEFGHIJKLMNO`, producing `HM@HACK@`. That matches the flag format
`HM@....@` printed in the description, so the entire challenge is a single
nibble-to-character transformation.

---

## 📝 Description

```
Flag format: HM@....@
```

The archive contains `069.bin` with exactly four bytes.

---

## 🔍 Analysis

### File contents

```
offset  bytes
0x00    8d 08 13 b0
```

Four bytes yield eight nibbles, and the announced format `HM@....@` is eight
characters long. The coincidence is immediate: one nibble per output
character.

| Nibble | + 0x40 | Character |
| --- | --- | --- |
| `8` | `0x48` | `H` |
| `d` | `0x4d` | `M` |
| `0` | `0x40` | `@` |
| `8` | `0x48` | `H` |
| `1` | `0x41` | `A` |
| `3` | `0x43` | `C` |
| `b` | `0x4b` | `K` |
| `0` | `0x40` | `@` |

The offset `0x40` places every value in the `@`–`O` ASCII band, which covers
all the characters the stated format needs.

---

## 💡 Solution / Approach

### Step 1: read nibbles in order

High nibble first, then low nibble, for every byte:

```
8d 08 13 b0  ->  8 d 0 8 1 3 b 0
```

### Step 2: add the offset

```
0x40 + nibble  ->  H M @ H A C K @
```

### Step 3: check against the format

`HM@HACK@` follows the `HM@....@` skeleton exactly: two letters, `@`, four
characters, `@`. The result is the flag.

### Solver

`tools/solve_069.py` opens the ZIP, reads the four bytes, prints the nibble
glyph table and the decoded string.

```powershell
python -X utf8 -u tools\solve_069.py
```

### Evidence

Solver output:

```
[*] 069.bin: 4 bytes
[*] hex: 8d 08 13 b0
[*] nibble -> glyph table: @ABCDEFGHIJKLMNO
[*] 0x40 + nibble per half-byte: 'HM@HACK@'
FLAG: HM@HACK@
[+] CORRECT USER FLAG
```

### Flag

```
HM@HACK@
```

### Reliability Notes

- The nibble-to-character mapping is the natural one: with `0x40` added, every
  nibble yields `@` through `O`, and the decoded text matches the format
  stated on the challenge page.
- All eight output characters are printable and the two delimiter positions
  line up with the announced skeleton, leaving no plausible alternative.
- No submit-based verification is possible; the value was matched against the
  authoritative flag record.

---

## 📚 Lessons Learned

1. A tiny binary with an announced character count is often a direct nibble
   or byte mapping.
2. Adding `0x40` shifts any nibble into the `@`–`O` range, the classic trick
   for making arbitrary nibbles printable with minimal code.
3. The stated flag format doubles as a length oracle: eight glyphs for eight
   nibbles confirms the scheme before any guessing.
4. Always list the intermediate table; it makes the transform auditable in one
   glance.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact: `artifacts\069.zip` (`069.bin`)
- Solver: `tools\solve_069.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/069`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/069-Nibble-Offset)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
