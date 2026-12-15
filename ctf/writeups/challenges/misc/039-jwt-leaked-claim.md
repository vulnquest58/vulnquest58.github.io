---
layout: page
title: "JWT Leaked Claim - HackMyVM Writeup"
subtitle: "Challenge 039 ships a ZIP containing a single file, Challenge.txt, whose contents are a compact JWT signed with RS512."
permalink: /ctf/writeups/challenges/misc/039-jwt-leaked-claim/
category: misc
challenge_name: "JWT Leaked Claim"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #039 — JWT Leaked Claim
- **Category:** Misc
- **Author:** @eMVee
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{DoNotStoreSensitiveDataHere}`

Challenge 039 ships a ZIP containing a single file, `Challenge.txt`, whose
contents are a compact JWT signed with RS512. The token leaks data it should
not: the payload carries an `admin: true` claim and the flag itself. Because a
JWT payload is only base64url-encoded, not encrypted, splitting the token and
decoding the middle segment recovers the flag without touching the signature.

---

## 📝 Description

The challenge page states:

> Download the file and find the flag.

and links `039.zip`, which contains `Challenge.txt`. The file holds one
RS512-signed JWT.

---

## 🔍 Analysis

### Token structure

The file is a single line of the form `header.payload.signature`. The first
two segments are base64url-encoded JSON; the third is the RSA signature.

Decoding the header gives:

```json
{"typ": "JWT", "alg": "RS512"}
```

Decoding the payload gives:

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "flag": "DoNotStoreSensitiveDataHere",
  "iat": 1694419883,
  "exp": 1694423483
}
```

### Why the signature is irrelevant

JWT signing protects integrity, not confidentiality. Anyone holding the token
can read every claim; verification only matters to a party that must trust the
token. No RSA public key ships with the challenge, and none is needed: the
secret is already in the payload.

The payload also shows the intended lesson - a client-trusted `admin` claim
and a secret embedded in a token that travels through untrusted clients.

---

## 💡 Solution / Approach

### Solver

`tools/solve_039.py` is stdlib-only. It extracts `Challenge.txt` from the
bundled `artifacts/039.zip`, splits the compact serialization into three
segments, applies base64url padding, decodes the header and payload as JSON,
prints every claim, and emits the wrapped flag.

```powershell
python tools\solve_039.py
```

### Output

```
[*] artifact : artifacts/039.zip
[*] header   : JWT / RS512
[*] claim    : sub = 1234567890
[*] claim    : name = John Doe
[*] claim    : admin = True
[*] claim    : flag = DoNotStoreSensitiveDataHere
[*] claim    : iat = 1694419883
[*] claim    : exp = 1694423483
[+] FLAG     : HMV{DoNotStoreSensitiveDataHere}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The solver
recovers the value directly from the token payload shipped in the artifact, so
the answer is derived rather than guessed; it matches the published entry. No
live submission was performed, so confirmation rests on the recovered claim
rather than an `Accepted` response.

### Flag

```
HMV{DoNotStoreSensitiveDataHere}
```

---

## 📚 Lessons Learned

- A JWT is signed, not encrypted: base64url decoding exposes every claim to
  anyone who holds the token.
- Never place secrets, internal flags, or trust decisions such as `admin` in a
  token that a client can read or replay.
- Signature verification matters only for the relying party; for a token
  holder, the payload is plaintext.
- Short challenges often hide the answer in the first format you inspect -
  read the file before reaching for tooling.

---

## 🧾 Evidence

- Solver: `tools/solve_039.py`
- Bundled artifact: `artifacts/039.zip`
- Working copy of the token: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/039`
- Download: `https://downloads.hackmyvm.eu/challenges/039.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/039-JWT-Leaked-Claim)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
