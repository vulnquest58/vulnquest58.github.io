---
layout: page
title: "Recursive Encodings - HackMyVM Writeup"
subtitle: "Challenge 046 ships a small zip whose only member, 046.txt, contains an assignment of two Base64-looking fragments followed by the expression x+y."
permalink: /ctf/writeups/challenges/crypto/046-recursive-encodings/
category: crypto
challenge_name: "Recursive Encodings"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #046 — Recursive Encodings
- **Category:** Crypto
- **Author:** @tory11
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{recursion}`

Challenge 046 ships a small zip whose only member, `046.txt`, contains an
assignment of two Base64-looking fragments followed by the expression `x+y`.
The fragments are halves of one Base64 string: concatenating them and decoding
produces a two-element list - a Base64 blob holding two 52-character
alphabets, and a token. Decoding the blob shows a normal alphabet and its
reversal; translating the token through that 52-letter Atbash mapping yields
another Base64 string, whose decoding is `HMV{recursion}`. The challenge is
about re-reading the data after every layer rather than looping one decoder
blindly.

---

## 📝 Description

The page states only "Flag inside the file." and links `046.zip`. The archive
contains:

```
x=W0oyRmlZMlJsWm1kb2FXcHJiRzF1YjNCeGNuTjBkWFozZUhsNlFVSkRSRVZHUjBoSlNrdE1UVTVQVUZGU1UxUlZWbGRZV1ZvbklDZDZlWGgzZG5WMGMzSnhjRzl1Yld4cm;
y=FtbG9aMlpsWkdOaVlWcFpXRmRXVlZSVFVsRlFUMDVOVEV0S1NVaEhSa1ZFUTBKQkp3bz0sIEhWMUR2M1FvQjNFYngyb2V5bTBQXQo=;
x+y
```

(The line is wrapped here for readability; the file holds it on one line
followed by blank lines.)

---

## 🔍 Analysis

### Stage 1 - treat `x+y` as one string

Neither `x` nor `y` is independently valid Base64 of useful data. The file's
last line says exactly what to do: concatenate. The concatenation ends with
`PQo=`, which decodes to `=\n`, a natural Base64 tail - a strong sign the
split is arbitrary formatting, not semantics.

Decoding `x + y` yields a Python-style two-element list:

```
['J2FiY2RlZmdoaWprbG1ub3BxcnN0dXZ3eHl6QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVonICd6eXh3dnV0c3JxcG9ubWxramloZ2ZlZGNiYVpZWFdWVVRTUlFQT05NTEtKSUhHRkVEQ0JBJwo=' , 'HV1Dv3QoB3Ebx2oeym0P']
```

The first element is itself Base64; the second is the payload token.

### Stage 2 - recover the alphabets

Decoding the first element gives two quoted 52-character strings:

```
'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
'zyxwvutsrqponmlkjihgfedcbaZYXWVUTSRQPONMLKJIHGFEDCBA'
```

This is Atbash extended to the full mixed-case alphabet: each lowercase letter
maps to its mirrored lowercase letter, and each uppercase letter to its
mirrored uppercase letter, without collapsing case. The alphabet length is 52,
so a naive 26-letter Atbash would corrupt half the symbols.

### Stage 3 - translate and decode

Translating the token `HV1Dv3QoB3Ebx2oeym0P` through the mapping gives:

```
SE1We3JlY3Vyc2lvbn0K
```

That string is Base64 (it ends in `K` after a valid tail) and decodes to
`HMV{recursion}` followed by a newline, which the solver strips.

---

## 💡 Solution / Approach

### Decoding pipeline

`tools/solve_046.py` reads `046.txt` from the bundled archive, extracts
`x`/`y`, concatenates them, Base64-decodes, parses the two-element list,
Base64-decodes the alphabets blob, builds the 52-character translation table,
translates the token, and Base64-decodes once more:

```python
stage1 = base64.b64decode(match.group(1) + match.group(2)).decode("ascii")
...
table = str.maketrans(dict(zip(plain_alphabet, cipher_alphabet)))
translated = token.translate(table)
flag = base64.b64decode(translated).decode("ascii").strip()
```

Each stage is asserted; unrecognised structure aborts instead of producing
noise.

### Solver

```powershell
python tools\solve_046.py
```

### Evidence

```
input   : x=W0oyRmlZMlJsWm1kb2FXcHJiRzF1YjNCeGNuTjBkWFozZUhsNlFVSkRSRVZHUjBoSlNrdE1UVTVQVUZGU1UxUlZWbGRZV1ZvbklDZDZlWGgzZG5WMGMzSnhjRzl1Yld4cm;y=FtbG9aMlpsWkdOaVlWcFpXRmRXVlZSVFVsRlFUMDVOVEV0S1NVaEhSa1ZFUTBKQkp3bz0sIEhWMUR2M1FvQjNFYngyb2V5bTBQXQo=;x+y
stage 1 : [J2FiY2RlZmdoaWprbG1ub3BxcnN0dXZ3eHl6QUJDREVGR0hJSktMTU5PUFFSU1RVVldYWVonICd6eXh3dnV0c3JxcG9ubWxramloZ2ZlZGNiYVpZWFdWVVRTUlFQT05NTEtKSUhHRkVEQ0JBJwo=, HV1Dv3QoB3Ebx2oeym0P]
alphabet: abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ
mapping : zyxwvutsrqponmlkjihgfedcbaZYXWVUTSRQPONMLKJIHGFEDCBA
token   : HV1Dv3QoB3Ebx2oeym0P
atbash  : SE1We3JlY3Vyc2lvbn0K
decoded : HMV{recursion}

FLAG: HMV{recursion}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver reproduces every intermediate stage from the
bundled archive and the final Base64 output is readable ASCII with the
expected `HMV{` prefix. No live submission was performed.

### Flag

```
HMV{recursion}
```

---

## 📚 Lessons Learned

- A file that looks like two independent variables may describe one payload;
  read the expression line before decoding each fragment separately.
- Re-inspect the data after every layer: a decoded Python list, a quoted
  alphabet, and a token each require a different next step.
- Extended Atbash over mixed case needs a 52-character mapping; a 26-letter
  table destroys case and fails.
- Base64 validity plus a readable prefix is a cheap way to confirm the layer
  order.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/046`
- Raw challenge page: `[private evidence archive]`
- Bundled artifact: `artifacts/046.zip` (member `046.txt`)
- Local method reference: `[private evidence archive]`
  (section 046)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/046-Recursive-Encodings)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
