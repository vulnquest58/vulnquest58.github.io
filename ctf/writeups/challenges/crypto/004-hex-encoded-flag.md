---
layout: page
title: "Hex Encoded Flag - HackMyVM Writeup"
subtitle: "Challenge 004 is a description-only crypto puzzle. The page supplies a single even-length hexadecimal string, 686d767b6d79666c61676973656173797d, which is simply the ASCII bytes of the flag written as hex pairs."
permalink: /ctf/writeups/challenges/crypto/004-hex-encoded-flag/
category: crypto
challenge_name: "Hex Encoded Flag"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #004 — Hex Encoded Flag
- **Category:** Crypto
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `hmv{myflagiseasy}`

Challenge 004 is a description-only crypto puzzle. The page supplies a single
even-length hexadecimal string, `686d767b6d79666c61676973656173797d`, which is
simply the ASCII bytes of the flag written as hex pairs. Decoding the pairs
yields `hmv{myflagiseasy}`. As with 001, the lowercase `hmv` prefix is part of
the authoritative answer and must be preserved.

---

## 📝 Description

The catalog entry names the challenge `004` and provides one line:

```
686d767b6d79666c61676973656173797d
```

There is no downloadable artifact. The note is the generic
description-only message.

---

## 🔍 Analysis

### Recognising the format

The payload is 34 characters long, even, and draws only from `0-9a-f`, which
is the signature of a hexadecimal byte string. Splitting into pairs gives
17 bytes:

```
68 6d 76 7b 6d 79 66 6c 61 67 69 73 65 61 73 79 7d
```

Each pair maps to one printable ASCII character, and the first three bytes
decode to `h`, `m`, `v` - the lowercase variant of the HackMyVM prefix used by
this challenge.

### Why this is encoding, not encryption

Hex is a textual representation of bytes. There is no key and no ambiguity:
`bytes.fromhex()` produces the answer directly, and independence from any
tool-specific convention makes this one of the simplest challenges in the
crypto set.

---

## 💡 Solution / Approach

### Decoding

`tools/solve_004.py` converts the embedded hex string with
`bytes.fromhex()`, decodes the bytes as ASCII, and asserts the exact flag:

```python
raw = bytes.fromhex(args.payload)
decoded = raw.decode("ascii")
```

### Solver

```powershell
python tools\solve_004.py
```

### Evidence

```
payload: 686d767b6d79666c61676973656173797d
bytes  : 68 6d 76 7b 6d 79 66 6c 61 67 69 73 65 61 73 79 7d
decoded: hmv{myflagiseasy}

FLAG: hmv{myflagiseasy}
```

### Reliability Notes

The flags master marks this flag `verified-derived`: the description is the
hex encoding of the answer and local decoding reproduces it byte-for-byte. No
submission to the platform was performed or simulated.

### Flag

```
hmv{myflagiseasy}
```

---

## 📚 Lessons Learned

- Hex is a representation, not a protection; check even-length `[0-9a-f]`
  payloads for direct byte conversion before treating them as a cipher.
- Lowercase output can be authentic. Do not uppercase `hmv{...}`.
- Decoding to printable ASCII is itself a validation signal; a wrong
  transformation usually yields control bytes or replacement characters.
- The challenge title is honest here: the flag is easy only once the encoding
  is recognised.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/004`
- Raw challenge page: `[private evidence archive]`
- Local flag record: `[private evidence archive]`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/004-Hex-Encoded-Flag)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
