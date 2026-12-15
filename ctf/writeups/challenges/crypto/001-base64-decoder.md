---
layout: page
title: "Base64 Decoder - HackMyVM Writeup"
subtitle: "Challenge 001 is a description-only crypto puzzle. Its entire payload is one Base64 string, aG12e2Jhc2U2NGRlY29kZXJ9, which decodes directly to hmv{base64decoder}."
permalink: /ctf/writeups/challenges/crypto/001-base64-decoder/
category: crypto
challenge_name: "Base64 Decoder"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #001 — Base64 Decoder
- **Category:** Crypto
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `hmv{base64decoder}`

Challenge 001 is a description-only crypto puzzle. Its entire payload is one
Base64 string, `aG12e2Jhc2U2NGRlY29kZXJ9`, which decodes directly to
`hmv{base64decoder}`. The only trap is exactness: the decoded flag uses a
lowercase `hmv` prefix, and that case is intentional in the authoritative
answer. The solver decodes the description with strict Base64 validation and
asserts the exact value.

---

## 📝 Description

The catalog entry lists the challenge name simply as `001` and provides one
line of payload:

```
aG12e2Jhc2U2NGRlY29kZXJ9
```

No downloadable file is offered; the encoded line is the whole challenge.

---

## 🔍 Analysis

### Identifying the encoding

The payload contains only standard Base64 alphabet characters (`A-Z`, `a-z`,
`0-9`) and is 24 characters long, an exact multiple of four. Decoding yields
18 bytes, the precise length of a short flag with braces. Base64 is therefore
the first and correct hypothesis; no key, crib, or transformation stack is
involved.

### Case preservation

The decoded bytes are `hmv{base64decoder}` in lowercase. The authoritative
flag preserves that case. Normalizing it to `HMV{...}` would produce a
different string, so the solver compares against the lowercase value
character-for-character and fails loudly on any mismatch.

---

## 💡 Solution / Approach

### Decoding

`tools/solve_001.py` embeds the description payload, calls
`base64.b64decode(payload, validate=True)`, decodes the result as ASCII, and
checks it against the expected flag:

```python
decoded = base64.b64decode(args.payload, validate=True).decode("ascii")
```

Strict validation is deliberate: it rejects stray non-alphabet characters
instead of silently discarding them.

### Solver

```powershell
python tools\solve_001.py
```

### Evidence

```
payload: aG12e2Jhc2U2NGRlY29kZXJ9
decoded: hmv{base64decoder}

FLAG: hmv{base64decoder}
```

### Reliability Notes

The flags master records this answer as `verified-derived`: the challenge
description is the Base64 encoding of the flag, and local decoding reproduces
it byte-for-byte. No submission to the platform was performed or simulated.

### Flag

```
hmv{base64decoder}
```

---

## 📚 Lessons Learned

- A page whose whole body is a padded printable string is usually an encoding,
  not a cipher; try Base64 before anything heavier.
- Use strict decoding (`validate=True`) so malformed input fails loudly rather
  than being silently skipped.
- Compare flags character-for-character: the lowercase `hmv` prefix is
  intentional and must survive.
- Trivial challenges still reward exactness; a self-checking decode removes
  the need for guessing.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/001`
- Raw challenge page: `[private evidence archive]`
- Local flag record: `[private evidence archive]`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/001-Base64-Decoder)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
