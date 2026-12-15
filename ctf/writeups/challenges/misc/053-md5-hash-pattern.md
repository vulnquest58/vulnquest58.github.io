---
layout: page
title: "MD5 Hash Pattern - HackMyVM Writeup"
subtitle: "Challenge 053 is description-only: it publishes three MD5 digests and a fourth digest wrapped as HMV{c761d942cf5fe4ba9ece382739afef4e}."
permalink: /ctf/writeups/challenges/misc/053-md5-hash-pattern/
category: misc
challenge_name: "MD5 Hash Pattern"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #053 — MD5 Hash Pattern
- **Category:** Misc
- **Author:** @0xH3rshel
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{1lordp4}`

Challenge 053 is description-only: it publishes three MD5 digests and a fourth
digest wrapped as `HMV{c761d942cf5fe4ba9ece382739afef4e}`. Cracking the first
three reveals a shared construction - digit, five lowercase letters, digit -
and the fourth digest follows the same recipe with a `1...4` frame. Brute
forcing `1{5 lowercase letters}4` recovers `1lordp4`, and the wrapped digest is
its MD5.

---

## 📝 Description

The challenge description is:

```
9950b5c66f8518f8b012359dc7390589
c03ec75734f58d87cddff35c57786429
e757e84e31ef68a74d86d6b52478654c
HMV{c761d942cf5fe4ba9ece382739afef4e}
```

No file is attached; the answer must be derived from the digest list itself.

---

## 🔍 Analysis

### What the digests represent

The three bare digests are 32-character lowercase hex strings, i.e. MD5
outputs. Cracked, they map to:

| MD5 | Plaintext |
| --- | --- |
| `9950b5c66f8518f8b012359dc7390589` | `4doggy1` |
| `c03ec75734f58d87cddff35c57786429` | `3mimis2` |
| `e757e84e31ef68a74d86d6b52478654c` | `2wagon3` |

The pattern is visible immediately: each word is `digit + five letters +
digit`, with the two digits decreasing from 4/1 to 2/3. The wrapped digest is
therefore expected to be `1` + five lowercase letters + `4`.

### Search space

If the middle token is exactly five lowercase letters, the space is
`26^5 = 11,881,376` candidates - trivial for a single modern CPU core. MD5's
speed makes this a search problem rather than a cracking problem, and no word
list is needed: the pattern constraint is supplied by the challenge itself.

Brute forcing the digest `c761d942cf5fe4ba9ece382739afef4e` over that space
recovers the preimage `1lordp4` in a few seconds.

---

## 💡 Solution / Approach

### Solver

`tools/solve_053.py` is stdlib-only. It first verifies the three published
hash/word pairs (proving the pattern), then iterates
`itertools.product(string.ascii_lowercase, repeat=5)`, hashes
`1<letters>4` with MD5, and stops when the digest matches the target. It
prints the preimage, elapsed time, and the wrapped flag.

```powershell
python tools\solve_053.py
```

### Output

```
[*] published hash -> word (MD5 confirmed):
    9950b5c66f8518f8b012359dc7390589  4doggy1   ok
    c03ec75734f58d87cddff35c57786429  3mimis2   ok
    e757e84e31ef68a74d86d6b52478654c  2wagon3   ok
[*] pattern          : 1{5 lowercase letters}4
[*] target digest    : c761d942cf5fe4ba9ece382739afef4e
[*] search space     : 26^5 = 11881376
[+] preimage         : 1lordp4
[+] elapsed          : 6.7 s
[+] FLAG             : HMV{1lordp4}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
solver derives the preimage from the published digest itself - `md5("1lordp4")`
equals `c761d942cf5fe4ba9ece382739afef4e` exactly - so the result is
mathematically checked rather than guessed, and it matches the published entry.
No live submission was performed.

### Flag

```
HMV{1lordp4}
```

---

## 📚 Lessons Learned

- Published digests are an oracle: any candidate you can test locally can be
  verified without contacting the issuer.
- Hash-cracking difficulty is a function of the candidate space, not of the
  file size; 26^5 is effectively instant.
- Structural patterns in cracked examples (here `digit + word + digit`)
  collapse the search space dramatically.
- A flag that is itself an MD5 digest still reveals its preimage if the
  preimage is short and patterned - hashing is not encryption.

---

## 🧾 Evidence

- Solver: `tools/solve_053.py`
- Third-party corroboration: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/053`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/053-MD5-Hash-Pattern)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
