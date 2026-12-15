---
layout: page
title: "Password Check - HackMyVM Writeup"
subtitle: "The challenge archive contains a single file, 21.txt, and it is not source code: it is 21,982 bytes of CRLF-wrapped base64 that decodes to an ELF64 PIE named hmv021."
permalink: /ctf/writeups/challenges/reversing/021-password-check/
category: reversing
challenge_name: "Password Check"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #021 — Password Check
- **Category:** Rev
- **Author:** @0xH3rshel
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{P84444}`

The challenge archive contains a single file, `21.txt`, and it is not source
code: it is 21,982 bytes of CRLF-wrapped base64 that decodes to an ELF64 PIE
named `hmv021`. The binary prints `Enter passwd: `, reads a string with
`scanf("%s")`, and accepts it only when:

- the length is 6;
- `s[0] == 'P'` (otherwise `Almost`);
- the deltas `s[i] - 0x30` over `i = 1..5` sum to 24 and multiply to 2048
  (otherwise `Close`);
- `s[1] == '8'` (otherwise `really close`).

Only then does it print `Correct`. With `P` and `8` fixed, the remaining four
positions have a single digit solution, `4444`, giving `P84444`. That password
is the inner text of the flag. Release 2022-09-06, 16 solvers, author
`@0xH3rshel`.

---

## 📝 Description

Verbatim platform description:

```
Ex: HMV{Password}
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Artifact | `021.zip` (3,576 bytes; SHA-256 verified) -> single member `21.txt` |
| Encoded member | `21.txt` (21,982 bytes): CRLF-wrapped base64 text, not source code |
| Decoded payload | ELF64 PIE `hmv021` (16,064 bytes), SHA-256 verified at decode time |
| Prompt | `Enter passwd: `; input read with `scanf("%s")` into a 264-byte stack buffer |
| Gate: length | `strlen(s) == 6` |
| Gate: prefix | `s[0] == 'P'`, otherwise `Almost` |
| Gate: arithmetic | For `i = 1..5`, sum of `s[i] - 0x30` equals 24 and product equals 2048, otherwise `Close` |
| Gate: second byte | `s[1] == '8'`, otherwise `really close`; passing every gate prints `Correct` |
| Decoy | `.rodata` string `$uperZecretP4zz` is copied into a stack buffer and never compared |
| Canonical answer | `P84444`, matching the `Ex: HMV{Password}` format of the description |
| Weakness class | tiny per-byte arithmetic check; the answer is unique over digits and over alphanumerics, and trivially brute-forceable |

Stripping the line breaks from `21.txt` and base64-decoding leaves an ordinary
x86-64 executable, so the "password check" never treats the file as text. In
`main()` the compiler loads each byte with `movzx` and immediately
sign-extends it with `movsx` before the arithmetic, so the deltas are
signed-char values. Fixing position 0 to `P` and position 1 to `8` leaves four
free positions that must sum to 16 and multiply to 256; a search over `0`-`9`
returns exactly one result, `4444`, and a search over all letters and digits
returns the same input, `P84444`.

Widening the alphabet to every printable byte (`0x20..0x7e`) produces thirteen
accepted strings: `P84444` plus the twelve permutations of
`{'.', '.', '4', '@'}`, whose deltas `-2, -2, 4, 16` satisfy the same sum and
product because of the signed-char arithmetic. The binary does not restrict
input to digits, so this non-uniqueness is real; the published answer remains
`P84444`, the only digit and alphanumeric solution, which also matches the
description's `Ex: HMV{Password}` hint. The prominent `.rodata` string
`$uperZecretP4zz` is never compared and is a pure decoy.

---

## 💡 Solution / Approach

### Solver

`tools/solve_021.py` reproduces the decode and the search offline:

1. Verify `artifacts/021.zip` against its SHA-256 and read the single member
   `21.txt` (hash-pinned).
2. Remove whitespace, base64-decode with validation, require the ELF magic
   bytes and the pinned SHA-256 of `hmv021`, and confirm the decoy bytes exist
   in the decoded image.
3. Brute-force five digits with position 1 fixed to `8` for sum 24 and product
   2048; assert the result is exactly `P84444`.
4. Re-run the search over alphanumerics (also unique) and over all printable
   bytes (13 accepted strings, reporting one signed-char alternative such as
   `P8..4@`).
5. Print `HMV{P84444}`.

### Output

```
[*] artifact      : artifacts/021.zip (3576 bytes, SHA-256 OK)
[*] member        : 21.txt (21982 bytes, SHA-256 OK)
[*] decoded       : ELF64 binary hmv021 (16064 bytes, SHA-256 OK)
[*] decoy note    : $uperZecretP4zz is loaded but never compared
[*] digit search  : 1 match -> P84444
[*] alnum search  : 1 match -> P84444
[*] printable     : 13 accepted strings over 0x20..0x7e
[*] movsx note    : e.g. P8..4@ also passes (signed-char deltas)
[+] FLAG         : HMV{P84444}
```

### Reliability Notes

- The platform flag recorded locally is source-reported as `HMV{P84444}` from
  the author's writeup capture, not from a live submission: the HackMyVM
  challenge host has been retired, so the server cannot be re-checked.
- The check is not unique over arbitrary bytes; the binary's arithmetic also
  accepts twelve strings built from `.`, `4`, and `@`. The digit and
  alphanumeric searches are unique, matching the description's
  `Ex: HMV{Password}` format, which is why `P84444` is treated as the
  canonical accepted answer.
- The artifact is a base64 text file wrapping an ELF; the solver decodes it and
  verifies all three SHA-256 pins without executing the binary, so its run
  never depends on an ELF64 runtime.
- Release metadata: 2022-09-06, 16 solvers, author `@0xH3rshel`, from the
  thmob writeup capture (`Rev_021.md`).

### Flag

```
HMV{P84444}
```

---

## 📚 Lessons Learned

1. Extensions and labels lie: a `.txt` member was a base64-encoded ELF, and the
   embedded program is what actually performs the check.
2. Do not trust tempting `.rodata` strings until you see them used:
   `$uperZecretP4zz` is loaded and discarded, while a six-character input is
   checked arithmetically.
3. Mirror the compiler's data types when solving constraints: `movsx` turns
   byte arithmetic into signed-char arithmetic, widening the accepted set to
   thirteen printable strings.
4. When a check has multiple accepted inputs, pick the canonical answer from
   the challenge's own format hint (`Ex: HMV{Password}`) and document the
   alternatives.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Writeup capture: `[private evidence archive]` (author
  `@0xH3rshel`, release 2022-09-06, 16 solvers; digit search yields `P84444`)
- Artifact: `artifacts/021.zip` (SHA-256
  `E0441039B7B80694F015BCD64A40F1E8E1A4AF3F776A1F779E148D70A60156C5`)
- Encoded member: `21.txt` (SHA-256
  `EC91B7FAA92046357262472952C4A30EA2E3B700674AFEADC8355605D55A12D5`);
  decoded `hmv021` (16,064 bytes, SHA-256
  `DB6EC1DC02571807A0D58AED5D81083E37AAB4FEB47A461C781B96EEB25AE853`);
  analysis working copy at
  `[private evidence archive]` (outside the
  repository)
- Solver: `tools/solve_021.py` (output above)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/021`
- Challenge archive: `https://downloads.hackmyvm.eu/challenges/021.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/021-Password-Check)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
