---
layout: page
title: "Mixed UTF Encodings - HackMyVM Writeup"
subtitle: "Challenge 082 distributes a 61-byte binary file whose hint — \"8Universal 16Threads of 32Friendship\" — encodes the byte widths 8, 16 and 32."
permalink: /ctf/writeups/challenges/crypto/082-mixed-utf-encodings/
category: crypto
challenge_name: "Mixed UTF Encodings"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #082 — Mixed UTF Encodings
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Power_of_UTF}`

Challenge 082 distributes a 61-byte binary file whose hint — "8Universal
16Threads of 32Friendship" — encodes the byte widths 8, 16 and 32. The
payload is a sequence of styled Unicode glyphs, each serialised with a
different UTF codec in a fixed five-step cycle.

Decoding the cycle, normalising the glyphs and stripping the styling
recovers the standard-wrapper flag:

```
HMV{Power_of_UTF}
```

---

## 📝 Description

The page description reads:

```
8Universal 16Threads of 32Friendship.
Flag format: HMV{...}
```

The attachment is `082.zip`, containing `082.bin` (61 bytes).

---

## 🔍 Analysis

### Codec cycle

The hint maps to UTF-8, UTF-16 and UTF-32, where UTF-16 and UTF-32 have both
little- and big-endian forms. That gives five codecs, and the payload uses
them in a repeating cycle:

```
utf-8, utf-16-le, utf-16-be, utf-32-le, utf-32-be
```

Byte widths are 1-4 depending on the codec and code point, so the file must
be parsed as a stream rather than in fixed-size chunks.

### Glyph styles

The characters are not plain ASCII. They are fullwidth, mathematical,
circled and negative-circled variants of the flag letters. Most have Unicode
compatibility mappings and collapse under NFKC; the negative-circled letters
do not, so their base letter is read from the Unicode character name.

---

## 💡 Solution / Approach

### Decoding the payload

Each step tries codecs in the cycle order, accepts the shortest chunk that
decodes to exactly one code point and round-trips under the same codec, then
maps the glyph to its base ASCII character.

| # | Codec | Code point | Base |
| --- | --- | --- | --- |
| 1 | utf-8 | U+24BD | H |
| 2 | utf-16-le | U+1F15C | M |
| 3 | utf-16-be | U+FF36 | V |
| 4 | utf-32-le | U+007B | { |
| 5 | utf-32-be | U+1D477 | P |
| 6 | utf-8 | U+1D560 | o |
| 7 | utf-16-le | U+1D6A0 | w |
| 8 | utf-16-be | U+1D5BE | e |
| 9 | utf-32-le | U+1D5FF | r |
| 10 | utf-32-be | U+005F | _ |
| 11 | utf-8 | U+1D664 | o |
| 12 | utf-16-le | U+1D627 | f |
| 13 | utf-16-be | U+005F | _ |
| 14 | utf-32-le | U+FF35 | U |
| 15 | utf-32-be | U+1D413 | T |
| 16 | utf-8 | U+1D4D5 | F |
| 17 | utf-16-le | U+007D | } |

The fifth glyph is U+1D477 MATHEMATICAL BOLD CAPITAL P, i.e. a capital
`P`; the reference prose writes `power_of_UTF` in lowercase but the
authoritative flag keeps the capital.

### Solver

`tools/solve_082.py` reads `artifacts/082.zip`, applies the codec cycle and
prints the per-glyph table plus the reconstructed flag.

```powershell
python -X utf8 -u tools\solve_082.py
```

### Evidence

Solver output (trimmed to the header and the final line):

```
 1  utf-8      U+24BD  H
 2  utf-16-le  U+1F15C  M
 ...
17  utf-16-le  U+007D  }
FLAG: HMV{Power_of_UTF}
```

### Flag

```
HMV{Power_of_UTF}
```

---

## 📚 Lessons Learned

1. A hint phrased as "8/16/32" can enumerate codecs, not just character
   widths; little- and big-endian variants make five cases.
2. Mixed encodings require stream parsing with round-trip checks to avoid
   splitting a multi-byte character.
3. NFKC handles most "styled" Unicode; characters without compatibility
   mappings can be recovered from their Unicode names.
4. Visual case can be misleading in styled scripts: check the actual code
   point before deciding between `Power` and `power`.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact record: `[private evidence archive]`
- Repository artifact: `artifacts/082.zip`
- Solver: `tools/solve_082.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/082`
- Reference: `[private evidence archive]` (section 082)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/082-Mixed-UTF-Encodings)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
