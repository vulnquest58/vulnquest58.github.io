---
layout: page
title: "Rotating and Watching - HackMyVM Writeup"
subtitle: "Challenge 093 is a description-only crypto puzzle. The page contains a single quoted string that is not ASCII plaintext: f5abbe5b_fbbbdfed7acehd7b_fcd_fhdaebf3dec5cg The hints are in the description text itself: \"Rotating and watching\" and \"reversed\"."
permalink: /ctf/writeups/challenges/crypto/093-rotating-and-watching/
category: crypto
challenge_name: "Rotating and Watching"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-09
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #093 — Rotating and Watching
- **Category:** Crypto
- **Author:** @KOREONE
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{cRyPt0_i$_aW3s0m3!}`

Challenge 093 is a description-only crypto puzzle. The page contains a single
quoted string that is not ASCII plaintext:

```
f5a`bbe5b_fbbbdfe`d7acehd7b_fcd_fhdaebf3dec5cg
```

The hints are in the description text itself: **"Rotating and watching"** and
**"reversed"**.

Applying **ROT47** to the string turns it into a lowercase hex string; decoding
that hex and **reversing the bytes** yields:

```
HMV{cRyPt0_i$_aW3s0m3!}
```

Two details make or break this challenge:

1. The **backtick characters are part of the payload**. They are not Markdown
   formatting; stripping them corrupts the hex and the flag.
2. The ROT47 output is the **reversed** flag hex. Decode hex first, then reverse
   the resulting bytes (or reverse the hex string in pairs). Reversing the
   string before ROT47 produces garbage.

Submitting the flag returned `[+] CORRECT USER FLAG`.

The flag reads as "crypto is awesome!". Note the platform now marks this
challenge as `finished: true`; it was revised after release, unlike 095 which
still shows `finished: false`.

---

## 📝 Description

The challenge page lists the name simply as `093`:

```
Rotating and watching 'f5a`bbe5b_fbbbdfe`d7acehd7b_fcd_fhdaebf3dec5cg' reversed x_x
```

No downloadable file. The note is the generic "This challenge has no
downloadable file. Use the description as your starting point."

The description maps directly to the transform:

- "Rotating" -> ROT47 (the printable-ASCII rotation cipher by 47, the same
  cipher used elsewhere in KOREONE's challenge set);
- "reversed" -> the hex payload is the flag hex in reverse byte order;
- "x_x" -> flavor.

---

## 🔍 Analysis

### Payload extraction

The quoted string, copied verbatim from the challenge description including
both backticks:

```
f5a`bbe5b_fbbbdfe`d7acehd7b_fcd_fhdaebf3dec5cg
```

Length is 46 characters. Ordinary letters in the string are shifted into
printable-ASCII control/lower ranges, which is the signature of ROT47 over a
string that still contains non-letters (`_`, `` ` ``).

### Why stripping the backticks fails

With the backticks removed, ROT47 still produces hex-looking text, but the
leading bytes decode to non-ASCII noise and the recovered "flag" ends with
`v53\x07\xd36#}`. The backticks are load-bearing bytes.

---

## 💡 Solution / Approach

### Deriving the transform

ROT47 over printable ASCII (33..126) is:

```python
rot47 = chr((ord(c) - 33 + 47) % 94 + 33)
```

Applying it to the raw payload gives exactly:

```
7d21336d30733357615f24695f3074507952637b564d48
```

which is valid lowercase hex (46 chars = 23 bytes). Decoding and reversing the
bytes:

```
}!3m0s3Wa_$i_0tPyRc{VMH
HMV{cRyPt0_i$_aW3s0m3!}
```

### Solver

`tools/solve_093.py` is dependency-free: it embeds the payload verbatim,
applies ROT47, hex-decodes, reverses the bytes, and prints the flag.

```powershell
python tools\solve_093.py
```

Output:

```
payload (46 chars): f5a`bbe5b_fbbbdfe`d7acehd7b_fcd_fhdaebf3dec5cg
ROT47             : 7d21336d30733357615f24695f3074507952637b564d48
reversed bytes    : b'}!3m0s3Wa_$i_0tPyRc{VMH'
FLAG              : HMV{cRyPt0_i$_aW3s0m3!}
```

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Read the string as ASCII | Mixed-case garbage; not a flag |
| Strip backticks, then ROT47 | Hex decodes to non-ASCII; corrupt tail |
| ROT47, then reverse the hex string character-wise | Invalid byte pairing / garbage |
| Reverse the payload before ROT47 | Garbage |
| ROT13 instead of ROT47 | Letters-only shift; leaves digits/backticks wrong |

The clean discriminator is the hex validity plus the `HMV{` prefix after
reversal.

### Flag

```
HMV{cRyPt0_i$_aW3s0m3!}
```

Submission response:

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. "Rotating and watching" describes ROT47 precisely; challenge descriptions
   are often the key schedule, not just flavor.
2. Copy payloads **verbatim**, including punctuation the page markup might make
   look like formatting. Backticks changed the answer here.
3. "Reversed" can apply at the hex level: hex-decode first, then reverse bytes.
   Enumerate the small order space (reverse-before-decode vs decode-then-reverse)
   when the first attempt fails.
4. Hex-validity of an intermediate form is a strong self-check for this genre.
5. This is the same author (`@KOREONE`) and the same "HMV identity" theme that
   culminates in 094; 093 is the simpler transform layer before 094's rotation
   + XOR scheme.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Catalogue entry: `[private evidence archive]` (row 093,
  `finished: true`)
- Accepted submission: `[private evidence archive]` (84 bytes,
  `[+] CORRECT USER FLAG`, written 2026-12-09)
- Solver: `tools/solve_093.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/093`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/093-Rotating-and-Watching)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
