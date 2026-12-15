---
layout: page
title: "MD5 Sandwich - HackMyVM Writeup"
subtitle: "Challenge 092 is a description-only crypto puzzle built around a layered encoding: base64 outside, hexadecimal in the middle, and an MD5 digest at the core - hence \"MD5 sandwich\"."
permalink: /ctf/writeups/challenges/crypto/092-md5-sandwich/
category: crypto
challenge_name: "MD5 Sandwich"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-09
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #092 — MD5 Sandwich
- **Category:** Crypto
- **Author:** @josemlwdf
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{bravo1!}`

Challenge 092 is a description-only crypto puzzle built around a layered
encoding: base64 outside, hexadecimal in the middle, and an MD5 digest at the
core - hence "MD5 sandwich".

The description payload is base64. Decoding it does not produce raw bytes but a
string of 64 lowercase hex characters; decoding that in turn yields the ASCII
text of a 32-character MD5 digest:

```
base64 -> 6363326265636534326464643039396339626166346236636161356463643063
hex    -> cc2bece42ddd099c9baf4b6caa5dcd0c
```

The digest is indexed by public reverse-MD5 services; its preimage is
`bravo1!`, which verifies locally against the decoded digest. Wrapping the
preimage in the platform format gives:

```
HMV{bravo1!}
```

Submitting the flag returned `[+] CORRECT USER FLAG`.

---

## 📝 Description

The challenge page lists the name simply as `092` and the payload verbatim:

```
NjM2MzMyNjI2NTYzNjUzNDMyNjQ2NDY0MzAzOTM5NjMzOTYyNjE2NjM0NjIzNjYzNjE2MTM1NjQ2MzY0MzA2Mw==

(Flag: HMV{solution})
```

No downloadable file; the note is the generic "This challenge has no
downloadable file. Use the description as your starting point."

The `(Flag: HMV{solution})` line is only a format placeholder, but it confirms
the wrapper to use once the preimage is recovered.

---

## 🔍 Analysis

### Recognizing the layers

The payload has the standard base64 shape (88 characters, `==` padding) and
sits under a challenge about MD5. Two nested layers are typical here:

| Layer | Operation | Output | Length |
| --- | --- | --- | --- |
| 1 | base64-decode | lowercase hex text | 64 chars |
| 2 | hex-decode | ASCII MD5 digest | 32 chars |
| 3 | MD5 preimage | plaintext password | 7 chars |

A subtle point: layer 2 produces the **digest as text**, not 16 raw digest
bytes. The target object is therefore `md5(preimage)` rendered as lowercase
hex - the same string the challenge shows after decoding - not the MD5 of the
changed byte sequence. Treating the hex as raw digest bytes and searching for a
preimage of that byte string is the wrong problem.

### Digest identification

32 hex characters is the MD5 width, which matches the challenge title. The
decoded digest `cc2bece42ddd099c9baf4b6caa5dcd0c` is a well-known benchmark
value and is present in public reverse-hash databases.

---

## 💡 Solution / Approach

### Recovering the preimage

Reverse-MD5 lookup for `cc2bece42ddd099c9baf4b6caa5dcd0c` returns `bravo1!`.
The value is then verified locally rather than trusted:

```python
hashlib.md5(b"bravo1!").hexdigest()  # == cc2bece42ddd099c9baf4b6caa5dcd0c
```

### Solver

`tools/solve_092.py` reproduces the full chain from the page payload and
asserts that the local digest matches the decoded one before printing the flag.

```powershell
python tools\solve_092.py
```

Output:

```
base64 -> hex   : 6363326265636534326464643039396339626166346236636161356463643063
hex -> digest   : cc2bece42ddd099c9baf4b6caa5dcd0c
md5(preimage)   : cc2bece42ddd099c9baf4b6caa5dcd0c
preimage match  : True
FLAG            : HMV{bravo1!}
```

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Treat the hex as 16 raw digest bytes and hash candidates against them | Wrong object; digest-as-text vs digest-as-bytes confusion |
| Offline brute force of the digest | No local wordlist/cracking tooling for this run; unnecessary, the digest is publicly indexed |
| Assume SHA-1/SHA-256 from "32 chars" alone | MD5 width and title agree; SHA-1 is 40 chars, SHA-256 is 64 |
| Read the base64 result directly as the flag | It is a hex string, not printable flag text |

The clean discriminator at each layer is charset validity: base64 -> 64 chars
of `[0-9a-f]` -> 32 chars of `[0-9a-f]` -> printable ASCII password.

### Flag

```
HMV{bravo1!}
```

Submission response:

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. Nested encodings are common in this genre; peel them one layer at a time
   and check the charset after every step.
2. Distinguish a digest rendered as hex text from raw digest bytes. Here the
   intermediate is ASCII text, and the MD5 target is the textual digest of the
   preimage.
3. Public reverse-hash databases are legitimate reconnaissance for benchmark
   digests; always verify the recovered preimage locally before submitting.
4. The page's `(Flag: HMV{solution})` placeholder is the authoritative wrapper
   format - use it rather than guessing.
5. Length is a useful hash-family discriminator: 32 hex = MD5, 40 = SHA-1,
   64 = SHA-256.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Catalogue entry: `[private evidence archive]`
  (row 092, `finished: true`)
- Accepted submission: `[private evidence archive]`
  (84 bytes, `[+] CORRECT USER FLAG`, written 2026-12-09 16:50)
- Solver: `tools/solve_092.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/092`
- Reverse-MD5 lookup:
  `https://md5.gromweb.com/?md5=cc2bece42ddd099c9baf4b6caa5dcd0c`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/092-MD5-Sandwich)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
