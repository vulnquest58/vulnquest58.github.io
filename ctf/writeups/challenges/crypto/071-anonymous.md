---
layout: page
title: "Anonymous - HackMyVM Writeup"
subtitle: "Challenge 071 ships a zip containing one text file whose hint is \"Anonymous?"
permalink: /ctf/writeups/challenges/crypto/071-anonymous/
category: crypto
challenge_name: "Anonymous"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-09
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #071 — Anonymous
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{is_the_best_website_for_vulnerable_virtual_machines}`

Challenge 071 ships a zip containing one text file whose hint is
**"Anonymous? English text."** The file is the lead section of the Wikipedia
article **"Anonymous (hacker group)"** re-encoded with a fixed substitution
over letters; punctuation, digits, and whitespace are untouched.

Because the plaintext is public, the substitution is a known-plaintext problem:
aligning the ciphertext with the Wikipedia lead recovers the mapping letter by
letter. The flag token embedded near the end of the document decodes with the
same table:

```
Wcw{Ad_zoV_EVdz_vVEdAzV_glI_imtaVIXEtV_iAIzmXt_CXyoAaVd}
```

The cipher randomizes letter case relative to the plaintext (the same plaintext
letter can appear uppercase or lowercase in different positions), so the case of
the substituted token carries no information. Normalizing the decoded prefix to
the platform convention and keeping the decoded body gives:

```
HMV{is_the_best_website_for_vulnerable_virtual_machines}
```

Submitting the flag returned `[+] CORRECT USER FLAG`.

---

## 📝 Description

The challenge page lists the name simply as `071`:

```
Hint: Anonymous? English text.
```

Download: `https://downloads.hackmyvm.eu/challenges/071.zip`
(single member `hmv-moje02.txt`; zip SHA-256
`844e3e1600c8a17b55066c256b8c6113261064db72b229acecc9b63a74a2dbdc`).

---

## 🔍 Analysis

### File profile

`hmv-moje02.txt` is 7,094 bytes (7,088 characters). It contains ordinary
spaces, digits, and typographic punctuation, plus 75 distinct ASCII letters and
2 non-ASCII punctuation characters. The distribution - many lowercase words
with odd-looking capital letters mid-word - is the signature of a simple
substitution cipher rather than a modern cipher.

Repeated patterns confirm a fixed substitution:

- `zoV` recurs (a three-symbol word repeated throughout), inconsistent with a
  polyalphabetic cipher and consistent with a monoalphabetic mapping;
- the opening token `JalanClmd` appears where the article title's subject,
  `Anonymous`, should be.

### Locating the source text

The hint plus the opening sentence identify the plaintext: the Wikipedia lead
of the "Anonymous (hacker group)" article. With the public plaintext in hand,
the cipher key is recoverable by alignment instead of frequency analysis alone.

---

## 💡 Solution / Approach

### Recovering the substitution

Align the ciphertext words with the Wikipedia lead, starting from:

```
JalanClmd -> Anonymous
```

The mapping extends position by position over the first sentences and then
holds for the whole file. Mapping relevant to the flag token:

| Cipher | Plain | Cipher | Plain |
| --- | --- | --- | --- |
| `W` | `H` | `c` | `m` |
| `w` | `V` | `A` | `i` |
| `d` | `s` | `z` | `t` |
| `o` | `h` | `V` | `e` |
| `E` | `b` | `v` | `w` |
| `g` | `f` | `l` | `o` |
| `I` | `r` | `i` | `v` |
| `m` | `u` | `t` | `l` |
| `X` | `a` | `y` | `c` |
| `C` | `m` | `a` | `n` |

Note that cipher `C` and cipher `c` both map to plaintext `m`: case in the
ciphertext is noise, not part of the key.

### Decoding the flag token

```
cipher: Wcw{Ad_zoV_EVdz_vVEdAzV_glI_imtaVIXEtV_iAIzmXt_CXyoAaVd}
plain : HmV{is_the_best_website_for_vulnerable_virtual_machines}
FLAG  : HMV{is_the_best_website_for_vulnerable_virtual_machines}
```

The decoded body is fully lowercase; only the wrapper's case must be normalized.
The accepted submission used the conventional `HMV{...}` prefix.

### Solver

`tools/solve_071.py` embeds the token and the recovered cipher-to-plaintext
table, decodes the token, normalizes the `hmv` prefix, and self-checks against
the recorded flag.

```powershell
python tools\solve_071.py
```

Output:

```
cipher token : Wcw{Ad_zoV_EVdz_vVEdAzV_glI_imtaVIXEtV_iAIzmXt_CXyoAaVd}
FLAG         : HMV{is_the_best_website_for_vulnerable_virtual_machines}
```

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Read the file as ROT13/ROT47 output | Not a rotation; repeated words keep non-shifted patterns |
| Frequency analysis alone | Workable in principle, but slower and error-prone with a short document |
| Assume case is preserved | Fails: plaintext `m` appears as both `C` and `c` |
| Decode without the space-separated token boundary | The token is embedded mid-sentence; it must be isolated before judging case/format |

Known-plaintext alignment against the public Wikipedia lead is the decisive
shortcut when the hint names the source document.

### Flag

```
HMV{is_the_best_website_for_vulnerable_virtual_machines}
```

Submission response:

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. "Anonymous? English text" is a source pointer: recognize the substituted
   Wikipedia lead and convert the cipher into a known-plaintext exercise.
2. Monoalphabetic substitution over public text is recoverable almost entirely
   by alignment; frequency analysis is a fallback, not the first move.
3. Ciphertext case can be noise. When two case variants of a cipher symbol map
   to the same plaintext letter, case is not part of the key.
4. Flag tokens can hide mid-document inside substituted prose; isolate the
   token (`{...}`) before restoring punctuation and case conventions.
5. Zip artifacts should be preserved and hashed for evidence; the original
   `071.zip` is included in `artifacts/`.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Catalogue entry: `[private evidence archive]`
  (row 071, `finished: true`)
- Accepted submission: `[private evidence archive]`
  (84 bytes, `[+] CORRECT USER FLAG`, written 2026-12-09 16:31)
- Artifact: `artifacts/071.zip` (3,437 bytes, SHA-256
  `844e3e1600c8a17b55066c256b8c6113261064db72b229acecc9b63a74a2dbdc`)
- Extracted file used for analysis:
  `[private evidence archive]`
- Solver: `tools/solve_071.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/071`
- Download: `https://downloads.hackmyvm.eu/challenges/071.zip`
- Plaintext source: `https://en.wikipedia.org/wiki/Anonymous_(hacker_group)`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/071-Anonymous)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
