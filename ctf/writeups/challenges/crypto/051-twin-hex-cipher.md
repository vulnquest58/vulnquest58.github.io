---
layout: page
title: "Twin Hex Cipher - HackMyVM Writeup"
subtitle: "Challenge 051 provides a 30-character base-36 string, 2zx42j1ji5x05cj64f2lt5zc56a6w0."
permalink: /ctf/writeups/challenges/crypto/051-twin-hex-cipher/
category: crypto
challenge_name: "Twin Hex Cipher"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #051 — Twin Hex Cipher
- **Category:** Crypto
- **Author:** @bloman
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{4noth3r_C1pher}`

Challenge 051 provides a 30-character base-36 string,
`2zx42j1ji5x05cj64f2lt5zc56a6w0`. Splitting it into ten three-character
groups and parsing each as a base-36 number gives a 14-bit value. The challenge
name and output pattern reveal the inverse of the "Twin Hex" scheme: the value
is `(first_byte - 32) * 96 + (second_byte - 32)`, packing two printable ASCII
characters into one number below 9216. Unpacking all ten trigrams yields a
20-character message with one trailing space of padding; the flag is
`HMV{4noth3r_C1pher}`.

---

## 📝 Description

The challenge page lists the name `051` and provides one line:

```
2zx42j1ji5x05cj64f2lt5zc56a6w0
```

No file is attached; the token is the complete ciphertext.

---

## 🔍 Analysis

### Length and base

The payload is exactly 30 characters drawn from `0-9a-z`, which is the base-36
alphabet. Ten groups of three characters align with a per-group decoding, and
30 = 10 x 3. If each trigram encodes one value in the canonical way, the
maximum base-36 trigram value is `36^3 - 1 = 46655`.

### Deriving the packing

The challenge name "Twin Hex" points at pairs of bytes. Packing two printable
characters `a` and `b` (each 32-126) as `(a-32) * 96 + (b-32)` produces values
from 0 to 9215, all of which fit in a base-36 trigram. Unpacking:

```
a = value // 96 + 32
b = value %  96 + 32
```

The solver tests each trigram and checks that both recovered bytes are
printable ASCII. All ten pass, and the decoded string starts with `HMV{` and
ends with `}` plus one space, the pad used to fill the final pair (the flag is
19 characters, so the plaintext is space-padded to an even 20).

### Ordering

No bit-swapping is needed: the trigrams decode in their natural left-to-right
order to a readable sentence-like flag. That consistency confirms the
direction of the packing and the 96-wide printable range.

---

## 💡 Solution / Approach

### Decoding pipeline

`tools/solve_051.py` splits the ciphertext into trigrams, converts each with
`int(group, 36)`, unpacks the two printable bytes, then strips the trailing
space used as padding:

```python
value = int(trigram, 36)
a = value // 96 + 32
b = value %  96 + 32
decoded += chr(a) + chr(b)
```

The solver asserts that every recovered byte is printable and that the result,
after stripping the pad, equals the expected flag.

### Solver

```powershell
python tools\solve_051.py
```

### Evidence

```
ciphertext: 2zx42j1ji5x05cj64f2lt5zc56a6w0
trigrams  : 10
decoded   : 'HMV{4noth3r_C1pher} '
flag      : HMV{4noth3r_C1pher}

FLAG: HMV{4noth3r_C1pher}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver reproduces the plaintext deterministically,
and all unpacked bytes are printable with the expected `HMV{` prefix. The
single padding space is an artifact of pairing and is stripped. No live
submission was performed.

### Flag

```
HMV{4noth3r_C1pher}
```

---

## 📚 Lessons Learned

- Fixed-length groups (three base-36 symbols) plus a descriptive name are
  strong hints toward an integer packing scheme.
- Restrict the byte range (32-126) before trusting an unpacking rule; both
  recovered bytes are printable across all ten groups.
- Padding exists because pairs are even; strip only the pad, not punctuation
  inside the flag.
- "Twin" in a challenge name can mean two characters per encoded value rather
  than two layers of encoding.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/051`
- Raw challenge page: `[private evidence archive]`
- Local method reference: `[private evidence archive]`
  (section 051)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/051-Twin-Hex-Cipher)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
