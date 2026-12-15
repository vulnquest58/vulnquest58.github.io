---
layout: page
title: "Base64 Hex Reverse - HackMyVM Writeup"
subtitle: "Challenge 089 is a description-only three-layer encoding: base64 first, a space-separated hexadecimal string second, and a byte-order reversal last."
permalink: /ctf/writeups/challenges/crypto/089-base64-hex-reverse/
category: crypto
challenge_name: "Base64 Hex Reverse"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #089 — Base64 Hex Reverse
- **Category:** Crypto
- **Author:** @ethnetsky
- **Difficulty:** Not rated by the platform
- **Flag:** `FLAG{D3c1ph3r1ng_1s_fun}`

Challenge 089 is a description-only three-layer encoding: base64 first, a
space-separated hexadecimal string second, and a byte-order reversal last.
Running the layers in sequence turns the 95-character payload into the flag,
which uses an uppercase `FLAG{...}` wrapper.

```
FLAG{D3c1ph3r1ng_1s_fun}
```

---

## 📝 Description

The page description is the complete payload:

```
N2QgNmUgNzUgNjYgNWYgNzMgMzEgNWYgNjcgNmUgMzEgNzIgMzMgNjggNzAgMzEgNjMgMzMgNDQgN2IgNDcgNDEgNGMgNDY
```

No downloadable file is provided.

---

## 🔍 Analysis

### Layer 1: base64

The payload uses the base64 alphabet and is 95 characters long, i.e. three
modulo four, so restoring one `=` pad character is required before decoding.
The result is not raw ciphertext but ASCII text:

```
7d 6e 75 66 5f 73 31 5f 67 6e 31 72 33 68 70 31 63 33 44 7b 47 41 4c 46
```

### Layer 2: hexadecimal

The decoded text is 24 space-separated hex pairs, i.e. 24 bytes. Read in
order they spell the flag backwards:

```
}nuf_s1_gn1r3hp1c3D{GALF
```

### Layer 3: reversal

Reversing the byte order gives readable text with the uppercase wrapper:

```
FLAG{D3c1ph3r1ng_1s_fun}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_089.py` embeds the description payload, decodes the base64,
parses the hex string, reverses the bytes and decodes as ASCII.

```powershell
python -X utf8 -u tools\solve_089.py
```

### Evidence

Solver output:

```
hex string   : 7d 6e 75 66 5f 73 31 5f 67 6e 31 72 33 68 70 31 63 33 44 7b 47 41 4c 46
reversed     : b'FLAG{D3c1ph3r1ng_1s_fun}'
FLAG: FLAG{D3c1ph3r1ng_1s_fun}
```

### Flag

```
FLAG{D3c1ph3r1ng_1s_fun}
```

### Reliability Notes

- **Status: source-reported.** The wrapper is uppercase `FLAG{...}`, not the
  more common `HMV{...}`; it is preserved exactly as recorded in the
  authoritative flag record, matching the reference for challenge 089.
- The decoding chain itself is deterministic and reproduces printable text
  with a correct-looking wrapper, so the only ambiguity was the wrapper
  case, which the source resolves.
- No submission response is used as evidence for this writeup.

---

## 📚 Lessons Learned

1. Peel layers by charset: base64 decodes to hex, hex decodes to bytes, and
   the remaining bytes can be reordered or reversed.
2. An unpadded base64 string needs its padding restored first; this payload
   is 95 characters, so one `=` is added before decoding.
3. Reversed plaintext looks like noise until the final step; try reversal
   before assuming a stronger cipher.
4. Do not normalise wrapper case: `FLAG{...}` and `HMV{...}` are different
   answer strings.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools/solve_089.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/089`
- Reference: `[private evidence archive]` (section 089)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/089-Base64-Hex-Reverse)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
