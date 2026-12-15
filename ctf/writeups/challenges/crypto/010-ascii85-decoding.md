---
layout: page
title: "Ascii85 Decoding - HackMyVM Writeup"
subtitle: "Challenge 010 is a description-only puzzle with a punctuation-heavy payload, 853-3GB.eOG[ko/A7oS$FF=."
permalink: /ctf/writeups/challenges/crypto/010-ascii85-decoding/
category: crypto
challenge_name: "Ascii85 Decoding"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #010 — Ascii85 Decoding
- **Category:** Crypto
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{wrtzxcvfdghyt}`

Challenge 010 is a description-only puzzle with a punctuation-heavy payload,
`853-3GB.eOG[ko/A7oS$FF=`. The mixed printable range is characteristic of the
Base85 family; the correct variant is standard **Ascii85** (btoa/PostScript
alphabet), not RFC 1924 Base85. Decoding produces exactly 18 ASCII bytes,
`HMV{wrtzxcvfdghyt}`. The key subtlety is that the trailing `=` belongs to the
Ascii85 alphabet and is not padding.

---

## 📝 Description

The challenge page lists the name `010` and a single line:

```
853-3GB.eOG[ko/A7oS$FF=
```

No file is attached; the token itself is the material.

---

## 🔍 Analysis

### Narrowing the encoding family

The payload is 23 printable ASCII characters. It mixes digits, letters,
punctuation (`-`, `.`, `[`, `/`, `$`), and a trailing `=`. That distribution
fits Base85, where five printable symbols encode four bytes.

Two common variants matter:

- **Ascii85** (btoa/PostScript): alphabet is characters 33-117 (`!` through
  `u`); `=` is a valid symbol with code 61.
- **RFC 1924 Base85**: a different 85-character alphabet, implemented in
  Python as `base64.b85decode`.

Python's `base64.a85decode` with `adobe=False` accepts the token directly and
yields readable ASCII, which confirms the variant. The `=` at the end is not
padding: Ascii85 has no `=` padding concept, and in this payload its code 61
participates in the final partial group.

### Length arithmetic

23 symbols = four complete 5-symbol groups (20 symbols, 16 bytes) plus a
3-symbol tail, which encodes 2 bytes, for 18 bytes total. That is exactly the
length of the decoded flag, so no bytes are lost or invented.

---

## 💡 Solution / Approach

### Decoding

`tools/solve_010.py` decodes the embedded payload with the standard-library
Ascii85 decoder:

```python
raw = base64.a85decode(args.payload.encode("ascii"), adobe=False)
```

`adobe=False` is important: Adobe mode expects `<~`/`~>` delimiters and treats
`z` specially, none of which apply here.

### Solver

```powershell
python tools\solve_010.py
```

### Evidence

```
payload: 853-3GB.eOG[ko/A7oS$FF=
bytes  : 48 4d 56 7b 77 72 74 7a 78 63 76 66 64 67 68 79 74 7d
decoded: HMV{wrtzxcvfdghyt}

FLAG: HMV{wrtzxcvfdghyt}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver reproduces it locally: the Ascii85 decoding
is deterministic and yields valid printable ASCII with the expected `HMV{`
prefix. No live submission was performed.

### Flag

```
HMV{wrtzxcvfdghyt}
```

---

## 📚 Lessons Learned

- Printable-punctuation payloads point to the Base85 family; distinguish
  Ascii85 (`base64.a85decode`) from RFC 1924 (`base64.b85decode`).
- Treat `=` as a possible alphabet character, not automatic padding, and test
  whether Adobe delimiters are expected.
- Check the decoded length and printability; a wrong Base85 variant usually
  fails with an alphabet error or returns binary garbage.
- The trailing tail group of Ascii85 is handled by the standard library; do not
  re-pad the input.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/010`
- Raw challenge page: `[private evidence archive]`
- Local method reference: `[private evidence archive]`
  (section 010)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/010-Ascii85-Decoding)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
