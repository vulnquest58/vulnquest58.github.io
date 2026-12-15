---
layout: page
title: "Rubik's Cube XOR - HackMyVM Writeup"
subtitle: "Challenge 087 presents a base64 blob, a key and a cube-themed prompt."
permalink: /ctf/writeups/challenges/crypto/087-rubiks-cube-xor/
category: crypto
challenge_name: "Rubik's Cube XOR"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #087 — Rubik's Cube XOR
- **Category:** Crypto
- **Author:** @ll104567
- **Difficulty:** Not rated by the platform
- **Flag:** `flag{T}`

Challenge 087 presents a base64 blob, a key and a cube-themed prompt. The
intended chain is base64 decode, repeating-key XOR with `kerszi`, then read
the plaintext as Rubik's cube move notation.

The published payload does not decrypt to the advertised move sequence: its
base64 length and decoded byte count differ from the reference T-perm
encoding, so the corruption is structural rather than a wrong key. The move
sequence documented by the reference (`F R U' R' U' R U R' F'`) is a T-perm
that swaps two corners and two edges, and the reference records the flag:

```
flag{T}
```

That flag is source-reported here and cannot be reproduced from the shipped
payload.

---

## 📝 Description

The page description is:

```
Problem:
SC5cLlspLlwpLlspLlwuWy5c7I6XLkgpLi4uLg==

Hint:
key is kerszi and what can you see ?

Flag format:
flag{xxx}
```

There is no downloadable attachment; the description is the entire input.

---

## 🔍 Analysis

### Decoding the blob

The payload is standard base64 with `==` padding, 40 characters long, which
decodes to 28 bytes:

```
482e5c2e5b292e5c292e5b292e5c2e5b2e5cec8e972e48292e2e2e2e
```

Repeating-key XOR with `kerszi` gives:

```
b'#K.]!@E9[]!@E9\\(T5\x87\xeb\xe5]2@EK\\]'
```

The result is mostly printable but not valid cube notation, and it ends in
non-ASCII bytes.

### Comparing with the reference sequence

The reference solution states that the plaintext should be the T-perm

```
F R U' R' U' R U R' F'
```

Encoding that sequence under the same XOR and base64 produces a 32-character
string:

```
LUUgUy9OSzdVUy9OSzdSJlo7TEU0VA==
```

The published value is 40 characters. A different key or a transcription of
one symbol cannot change the length, so the shipped payload is not a faithful
encoding of the intended plaintext.

### Visual interpretation

A T-perm swaps two corners and two edges while leaving the rest of the last
layer in place; drawn on a cube face, the affected stickers trace the letter
`T`. That visual is the reason for the recorded `flag{T}`.

---

## 💡 Solution / Approach

### Solver

`tools/solve_087.py` performs the honest part of the pipeline: base64 decode,
repeating-key XOR, and a comparison against the reference T-perm encoding.
It prints the intermediate bytes and the expected base64, then reports that
the payload does not match and that the flag is recorded rather than derived.

```powershell
python -X utf8 -u tools\solve_087.py
```

### Evidence

Solver output:

```
payload (base64) : SC5cLlspLlwpLlspLlwuWy5c7I6XLkgpLi4uLg==
decoded bytes    : b'H.\\.[).\\).[).\\.[.\\\xec\x8e\x97.H)....'
XOR with kerszi  : b'#K.]!@E9[]!@E9\\(T5\x87\xeb\xe5]2@EK\\]'
expected moves   : F R U' R' U' R U R' F'
expected base64  : LUUgUy9OSzdVUy9OSzdSJlo7TEU0VA==
payload matches  : False
T-perm visual    : swaps two corners and two edges; face reads T
note             : payload corrupted as shipped; flag not reproducible
FLAG: flag{T}
```

### Flag

```
flag{T}
```

### Reliability Notes

- **Status: source-reported.** The payload embedded in the description is
  corrupted as shipped; there is no downloadable artifact and no way to
  recover the intended move sequence from it. The solver demonstrates the
  decryption steps and the length mismatch, then prints the recorded flag.
- The length argument is decisive: 40 base64 characters (28 bytes) cannot
  represent the 22-byte reference move sequence, so this is not a simple
  wrong-key or one-character transcription error.
- No submission response is used as evidence for this writeup; the value is
  carried from the authoritative flag record as a source-reported flag.

---

## 📚 Lessons Learned

1. Verify a claimed decryption against the expected plaintext shape; a
   partially printable result is not a successful decrypt.
2. Compare lengths before blaming the key: a length mismatch means the
   ciphertext itself is wrong.
3. Cube notation maps cleanly onto perm/cycle language; a T-perm's sticker
   pattern explains a one-letter visual flag.
4. When source data is broken, document the breakage and label the flag
   source-reported instead of fabricating a derivation.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools/solve_087.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/087`
- Reference: `[private evidence archive]` (section 087)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/087-Rubiks-Cube-XOR)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
