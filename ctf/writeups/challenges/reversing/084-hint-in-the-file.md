---
layout: page
title: "Hint In The File - HackMyVM Writeup"
subtitle: "The archive holds two builds of one flag checker: hmv-012 (a 16,224-byte dynamic PIE) and hmv-012-static (a 1,034,944-byte static build)."
permalink: /ctf/writeups/challenges/reversing/084-hint-in-the-file/
category: reversing
challenge_name: "Hint In The File"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #084 — Hint In The File
- **Category:** Rev
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Z3_Or_Angr}`

The archive holds two builds of one flag checker: `hmv-012` (a 16,224-byte
dynamic PIE) and `hmv-012-static` (a 1,034,944-byte static build). Both prompt
`Enter the flag: `, read at most 20 characters with `scanf("%20s")`, and
sign-extend each byte into an `int` array. The first `strcmp` compares the raw
input against a `.rodata` string, `HMV{StringsAgain?}`, and it is a decoy: on a
match the program calls `print_hint()`, which prints `Hint: This is not the
flag!` followed by a blank line and returns immediately. Every other input
falls into a ladder of 15 per-character checks on the first 15 characters:
five fixed compares (index 0=`H`, 4=`Z`, 7=`O`, 9=`_`, 12=`g`) and ten
obfuscated arithmetic equations. Brute-forcing each free index over the signed
byte range `-128..127` gives exactly one hit per index, assembling
`HMV{Z3_Or_Angr}`. Author `@kerszi`; no release date or solver count was
captured.

---

## 📝 Description

Verbatim platform description:

```
Hint in the file.
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Artifact | `084.zip` (414,206 bytes; SHA-256 verified) -> `hmv-012` and `hmv-012-static` |
| Dynamic build | `hmv-012` (16,224 bytes) — ELF64 PIE, `main` at `0x1289`, `print_hint` at `0x11e9` |
| Static build | `hmv-012-static` (1,034,944 bytes) — statically linked, identical checker logic and strings |
| Input handling | Prompt `Enter the flag: `; `scanf("%20s")` into a stack buffer; each byte loaded with `movsx` into an `int` array |
| Decoy literal | `.rodata` string `HMV{StringsAgain?}`, compared first with `strcmp` against the raw input |
| Decoy branch | On equality `main()` calls `print_hint()` (`0x11e9`) and returns; the real per-index checks are skipped |
| Hint output | `print_hint()` builds 28 bytes at run time from four immediates XORed with `0x11`, emits them with `putchar`, then prints an extra newline: `Hint: This is not the flag!` plus a blank line |
| Per-index checks | 15 checks on positions 0..14; fixed: 0=`H`, 4=`Z`, 7=`O`, 9=`_`, 12=`g`; ten arithmetic equations listed below |
| Outcome messages | `Congratulations! This is the correct flag.` on success; `Incorrect flag.` on a wrong non-decoy input; every path exits 0 |
| Decoded input | `HMV{Z3_Or_Angr}` (15 characters) |
| Weakness class | per-character arithmetic comparisons over a small byte space, trivially brute-forced index by index |

The title is honest about the bait. A plain `strings` run shows only the prompt
`Enter the flag: `, the decoy literal `HMV{StringsAgain?}`, and the two outcome
messages; the "hint" itself never appears as text because `print_hint()` at
`0x11e9` assembles it: four 64-bit/dword immediates supply 28 bytes, each is
XORed with `0x11` and printed with `putchar`, after which the function prints
one more newline (`Hint: This is not the flag!\n\n`). The decoy `strcmp` is the
first branch in `main()`: when the raw input equals `HMV{StringsAgain?}`, the
program calls `print_hint()` and returns before reaching any of the real
checks, so the obvious `.rodata` string is bait rather than the flag.

Every other input continues into fifteen checks on the first fifteen
characters. Five positions are fixed: index 0=`H`, 4=`Z`, 7=`O`, 9=`_`, and
12=`g`. The remaining ten positions each satisfy one arithmetic equation of
the form `((f(c) << k) ^ mask) | ((n * (c ^ key)) >> s) == target` over the
sign-extended byte:

```
index  1: ((c << 3) ^ 0x90) | ((3 * (c ^ 0x13)) >> 3) == 0x2fb   -> M
index  2: ((c << 4) ^ 0x120) | ((2 * (c ^ 0x13)) >> 4) == 0x448  -> V
index  3: ((c << 5) ^ 0x240) | ((6 * (c ^ 0x13)) >> 5) == 0xd33  -> {
index  5: (8 * (c ^ 0x12)) | ((3 * (c ^ 0x13)) >> 5) == 0x10b   -> 3
index  6: (20 * (c ^ 0x34)) | ((2 * (c ^ 0x23)) >> 4) == 0x85f  -> _
index  8: (56 * (c ^ 0x21)) | ((2 * (c ^ 0x33)) >> 2) == 0x1228 -> r
index 10: (24 * (c ^ 0x11)) | ((3 * (c ^ 0x22)) >> 3) == 0x7a5  -> A
index 11: (24 * (c ^ 0x11)) | ((3 * (c ^ 0x23)) >> 3) == 0xbfc  -> n
index 13: (24 * (c ^ 0x11)) | ((3 * (c ^ 0x22)) >> 3) == 0x95e  -> r
index 14: (24 * (c ^ 0x11)) | ((3 * (c ^ 0x22)) >> 3) == 0xa23  -> }
```

All intermediates stay inside 32-bit signed integers for byte inputs, so the
equations are exact. The binary mirrors the byte with `movsx`, so solving over
the signed range `-128..127` (equivalently all 256 byte patterns) is the
faithful model; each free index has exactly one hit. Assembling the hits with
the five fixed characters yields the 15-character input `HMV{Z3_Or_Angr}`.
Both builds were also executed under WSL Ubuntu 22.04 with piped stdin: the
decoy prints the prompt and `Hint: This is not the flag!` followed by a blank
line, the assembled input prints `Congratulations! This is the correct flag.`,
a wrong input prints `Incorrect flag.`, and all three paths exit 0.

---

## 💡 Solution / Approach

### Solver

`tools/solve_084.py` reproduces the per-index search offline:

1. Verify `artifacts/084.zip` against its SHA-256 and hash-pin both members,
   `hmv-012` and `hmv-012-static`.
2. Apply the five fixed indices, then brute-force each of the ten free indices
   over all 256 signed-byte values (`-128..127`) with its equation, requiring
   exactly one hit per index and printing the recovered character.
3. Assemble the 15 characters, require equality with `HMV{Z3_Or_Angr}`, and
   print the flag.

### Output

```
[*] artifact      : artifacts/084.zip (414206 bytes, SHA-256 OK)
[*] member        : hmv-012 (16224 bytes, SHA-256 OK)
[*] member        : hmv-012-static (1034944 bytes, SHA-256 OK)
[*] fixed indices : 0, 4, 7, 9, 12 -> H Z O _ g
[*] index 1        : 1 hit -> M
[*] index 2        : 1 hit -> V
[*] index 3        : 1 hit -> {
[*] index 5        : 1 hit -> 3
[*] index 6        : 1 hit -> _
[*] index 8        : 1 hit -> r
[*] index 10       : 1 hit -> A
[*] index 11       : 1 hit -> n
[*] index 13       : 1 hit -> r
[*] index 14       : 1 hit -> }
[*] decoy note    : the strcmp bait routes to print_hint ('Hint: This is not the flag!')
[+] FLAG         : HMV{Z3_Or_Angr}
```

### Reliability Notes

- The flag is verified-derived: the constraints were extracted from
  disassembly, solved locally, and the resulting input was confirmed live
  against both builds. The HackMyVM challenge host has been retired, so there
  is no live submission record.
- The `.rodata` string `HMV{StringsAgain?}` is a decoy, not the flag: matching
  it only routes to `print_hint()` and an immediate return, skipping every real
  check.
- The hint is not stored in plaintext: `print_hint()` at `0x11e9` constructs its
  28 bytes by XORing immediates with `0x11` and emits them byte by byte, so
  `strings` output shows only the decoy and the outcome messages.
- Both builds behave identically on the decoy, a wrong input, and the correct
  input; all paths return exit status 0, so status codes alone do not
  distinguish success.
- Author `@kerszi` comes from the catalogue metadata; no release date, solver
  count, or community writeup was captured, and thmob has no `Rev_084.md`.

### Flag

```
HMV{Z3_Or_Angr}
```

---

## 📚 Lessons Learned

1. A matching `strcmp` against a literal is not proof of success: follow what
   the equal branch actually calls, because here it only prints a hint and
   returns.
2. `strings` misses runtime-built text: the hint is assembled by XORing
   immediates with `0x11` and printed with `putchar`, so only the disassembly
   reveals it.
3. Mirror the compiler's signedness: bytes are loaded with `movsx` into `int`s,
   and brute-forcing the signed range `-128..127` is exact and trivial.
4. Per-character arithmetic checks do not hide a flag: with no cross-character
   dependency, every position falls independently to a 256-value brute force.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
  (author `@kerszi`; no thmob writeup capture exists for this ID)
- Artifact: `artifacts/084.zip` (SHA-256
  `B2A647F4DE0B331EAD6EABF8067797A57E1A0C876D877E5D07F461543FB5B44F`)
- Members: `hmv-012` (16,224 bytes, SHA-256
  `814EDEC935B5AC2C49AEA3E6EA390FF10C04D32E19C33D67E5E5DC17FEB95535`) and
  `hmv-012-static` (1,034,944 bytes, SHA-256
  `ADFA000008B988D300DECC12F5C05A0B257E2C84E2F0C1A672E2F8E9834241A4`);
  analysis working copies and disassembly of `main` (`0x1289`) and `print_hint`
  (`0x11e9`) at `[private evidence archive]` (outside the
  repository)
- Local runtime verification: both builds executed under WSL Ubuntu 22.04 with
  piped stdin; decoy -> prompt + `Hint: This is not the flag!\n\n`, correct
  input -> prompt + `Congratulations! This is the correct flag.\n`, wrong input
  -> prompt + `Incorrect flag.\n`, all exit code 0
- Solver: `tools/solve_084.py` (output above)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/084`
- Challenge archive: `https://downloads.hackmyvm.eu/challenges/084.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/084-Hint-In-The-File)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
