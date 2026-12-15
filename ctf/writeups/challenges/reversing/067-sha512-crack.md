---
layout: page
title: "SHA512 Crack - HackMyVM Writeup"
subtitle: "The archive contains two builds of one flag checker: 067/hmv067 (dynamic, linked against OpenSSL 3's libcrypto.so.3) and 067/hmv067-static (OpenSSL statically linked)."
permalink: /ctf/writeups/challenges/reversing/067-sha512-crack/
category: reversing
challenge_name: "SHA512 Crack"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #067 — SHA512 Crack
- **Category:** Rev
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{ilikeyoursmile}`

The archive contains two builds of one flag checker: `067/hmv067` (dynamic,
linked against OpenSSL 3's `libcrypto.so.3`) and `067/hmv067-static` (OpenSSL
statically linked). Both prompt `Enter the flag: HMV{...}: `, require the
`HMV{...}` wrapper, strip the braces, and compare the SHA-512 of the remaining
text with a 128-character hex digest. The digest is not stored as a readable
string: the compiler baked it into `.text` as sixteen `movabs` immediates,
moved into a stack buffer by eight repeated rax/rdx pairs. Scanning instruction
bytes for the `48 b8 <8> 48 ba <8>` pattern recovers the digest, which is
`sha512("i like your smile")`. The published answer drops the spaces:
`HMV{ilikeyoursmile}`. Release 2024-04-07, 11 solvers, author `@kerszi`.

---

## 📝 Description

Verbatim platform description:

```
In file is hash sha-512, find it, and crack with hashcat or john with rockyou.txt. 
Flag HMV{...} (without spaces)
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Artifact | `067.zip` (2,198,413 bytes; SHA-256 verified) -> `067/hmv067` and `067/hmv067-static` |
| Dynamic build | `067/hmv067` (16,776 bytes) — ELF64 PIE, links `libcrypto.so.3` (`OPENSSL_3.0.0`), source name `flag007.c`, functions `calculateHash` and `toHex` |
| Static build | `067/hmv067-static` (5,790,120 bytes) — OpenSSL embedded, same checker |
| Input handling | Prompt `Enter the flag: HMV{...}: `, `fgets` into a 262-byte buffer, newline stripped, wrapper must be `HMV{` ... `}` and is removed before hashing |
| Checker | SHA-512 (`calculateHash`) rendered as lowercase hex (`toHex`), compared with `strcmp` against a 128-hex-character digest |
| Hidden digest | Stored only as sixteen `movabs` immediates in `.text` (offsets `0x1411..0x14ff`): eight contiguous rax/rdx pairs of 7-byte stores at a 34-byte stride, recovered with the pattern `48 b8 <8> 48 ba <8> <14 bytes>` |
| Target digest | 128 hex characters = `sha512("i like your smile")` (shown below) |
| Accepted input | `HMV{i like your smile}` — the inner phrase with spaces matches the digest |
| Published flag | `HMV{ilikeyoursmile}` — the description's "without spaces" answer |
| Outcome banners | Success "Correct flag" flanked by flag emoji; hash mismatch a sad face flanked by three rabbits; wrapper failure "Bad format" between cross marks (decorative characters omitted here) |
| Weakness class | unsalted SHA-512 comparison against a weak passphrase, with the digest embedded in executable code |

Because both the static and dynamic builds use the same wrapper check and the
same digest, static analysis of either one is enough. The immediates are ASCII
hex, not machine data: each pair of `movabs` instructions contributes sixteen
hex characters, and the eight pairs are laid out back to back. The recovered
target is:

```
3fe8b365cb64286384d9743612d857d938fadb42c359acb69fb9f2f88b96cdbf
db1cacf8a5292aa004a5efcc01fbdb27d4a72a8dd9a8b34dfff41f9e72bfb734
```

The digest is the SHA-512 of `i like your smile`. The community capture cracks
it with hashcat mode 1700 over rockyou.txt, and the solver here demonstrates
the match directly. Notice that the checker never strips or normalises spaces
inside the braces: the executable accepts `HMV{i like your smile}`, whereas the
challenge page publishes the flag without spaces as `HMV{ilikeyoursmile}`.

---

## 💡 Solution / Approach

### Solver

`tools/solve_067.py` reproduces the extraction and the hash comparison offline:

1. Verify `artifacts/067.zip` against its SHA-256 and hash-pin both members.
2. Scan the dynamic build `067/hmv067` with the `movabs` pair pattern, keep the
   all-hex chunks, require eight chunks (128 hex characters), and print the
   recovered digest.
3. Compute SHA-512 for the spaced phrase and the unspaced variant; require the
   spaced phrase to match the digest and the unspaced variant to fail.
4. Print the platform's published flag `HMV{ilikeyoursmile}`, noting that the
   checker itself requires the spaced phrase.

### Output

```
[*] artifact      : artifacts/067.zip (2198413 bytes, SHA-256 OK)
[*] member        : 067/hmv067 (16776 bytes, SHA-256 OK)
[*] member        : 067/hmv067-static (5790120 bytes, SHA-256 OK)
[*] movabs pairs  : 8 chunks -> 128 hex chars
[*] target digest : 3fe8b365cb64286384d9743612d857d938fadb42c359acb69fb9f2f88b96cdbfdb1cacf8a5292aa004a5efcc01fbdb27d4a72a8dd9a8b34dfff41f9e72bfb734
[*] candidate     : 'i like your smile' -> sha512 match
[*] candidate     : 'ilikeyoursmile' -> sha512 mismatch
[*] checker note  : the binary compares the spaced phrase; the published flag drops the spaces
[+] FLAG         : HMV{ilikeyoursmile}
```

### Reliability Notes

- The flag published by the challenge page is `HMV{ilikeyoursmile}`; it is
  recorded as source-reported because the platform has been retired (the
  HackMyVM challenge host refuses connections), so there is no live submission
  record.
- Checker-versus-published discrepancy: the binary compares SHA-512 of
  `i like your smile` (spaces included, wrapper `HMV{...}` required), so the
  input the executable accepts is `HMV{i like your smile}`, while the page asks
  for the answer "without spaces" as `HMV{ilikeyoursmile}`. Both forms are
  documented; the solver hashes both candidates and prints the published answer
  while showing which one the binary accepts.
- Builds: `067/hmv067` (dynamic) and `067/hmv067-static` (static) contain the
  same checker. The solver's byte-pattern scan reads the dynamic build, and the
  decompiled static build shows the same 128-character digest literal directly,
  corroborating the `.text` scan.
- Every outcome returns exit status 0; success, wrong hash, and malformed
  wrapper are distinguished only by decorative banner strings (described in the
  Analysis table).
- Release metadata: 2024-04-07, 11 solvers, author `@kerszi`, from the thmob
  writeup capture (`Rev_067.md`).

### Flag

```
HMV{ilikeyoursmile}
```

---

## 📚 Lessons Learned

1. Compiler-generated code is a string store too: a 128-character hex literal
   compiled to `movabs` immediates in `.text`, so extract data from instruction
   bytes when `.rodata` and `strings` come up empty.
2. An unsalted SHA-512 check only protects the secrecy of a strong passphrase;
   this one fell to a wordlist run (hashcat mode 1700 over rockyou.txt),
   showing why password checks should use salted KDFs.
3. Read a platform's answer-formatting rules alongside the code: the valid
   checker input (`HMV{i like your smile}`) and the published flag
   (`HMV{ilikeyoursmile}`) can differ, so document both rather than silently
   normalising.
4. Multiple builds (dynamic and static) of one checker are a cross-check:
   confirm both carry the same logic and the same embedded digest.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Writeup capture: `[private evidence archive]` (author `@kerszi`,
  release 2024-04-07, 11 solvers; hashcat `-m 1700` over rockyou.txt yields
  `i like your smile`)
- Artifact: `artifacts/067.zip` (SHA-256
  `C3F2ABEB810EB3C2F46755F3B583C3BD487B70CA363CBBBBBF2CF3C755AAB3B0`)
- Members: `067/hmv067` (16,776 bytes, SHA-256
  `13438FE10AE87510D8BF6BB1BB89975ECD0A206BB323CA0DF6BB30287CE15BCF`) and
  `067/hmv067-static` (5,790,120 bytes, SHA-256
  `B984DCE1449B01D31F64029E83D26CA582603CF891B5CEE64CBDFF5FFD1EA4C7`);
  analysis working copies at
  `[private evidence archive]` (outside the repository)
- Solver: `tools/solve_067.py` (output above)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/067`
- Challenge archive: `https://downloads.hackmyvm.eu/challenges/067.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/067-SHA512-Crack)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
