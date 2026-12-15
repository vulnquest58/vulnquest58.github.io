---
layout: page
title: "No Key Needed - HackMyVM Writeup"
subtitle: "The archive holds hmv005 and hmv005-static, two UPX-packed ELF64 builds of the same program."
permalink: /ctf/writeups/challenges/reversing/070-no-key-needed/
category: reversing
challenge_name: "No Key Needed"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #070 — No Key Needed
- **Category:** Rev
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Shad4wExe_We_love_OSINT_but}`

The archive holds `hmv005` and `hmv005-static`, two UPX-packed ELF64 builds of
the same program. Shipped as-is, both only print a decorative `Lost in OSINT`
banner, read no input, and exit. Unpacking the UPX stub for analysis exposes
the real logic in `main()` at `0x1177`: it fills a 32-entry array with dword
immediates, stores length `0x20` plus two string pointers, calls an empty stub
`dontSearchForKeySaveTime()`, and runs the loop

```
out[i] = A[i] ^ key1[i % 21] ^ key2[i % 11]      (i = 0..31)
```

The two keys sit in `.rodata` at `0x2004` and `0x201a` and are ordinary ELF
symbol names, `_GLOBAL_OFFSET_TABLE_` (21 bytes) and `frame_dummy` (11 bytes),
so "No Key Needed" is meant literally. The decoded buffer is the complete
32-character flag `HMV{Shad4wExe_We_love_OSINT_but}`, but it is freed before
the banner is printed and never shown. Release 2024-03-15, 11 solvers, author
`@kerszi`.

---

## 📝 Description

Verbatim platform description:

```
Don't need a key.
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Artifact | `070.zip` (308,448 bytes; SHA-256 verified) -> `hmv005` and `hmv005-static` |
| Dynamic build | `hmv005` (6,600 bytes) — ELF64 executable carrying the `UPX!` marker (UPX-packed) |
| Static build | `hmv005-static` (309,508 bytes) — statically linked, also UPX-packed, same logic |
| Shipped behaviour | Prints only the decorative `Lost in OSINT` banner and exits 0; reads no input and never prints the decoded buffer |
| Unpacked analysis copies | `hmv005.unp` (16,192 bytes) and `hmv005-static.unp` (733,648 bytes), kept outside the repository |
| Decoder input | `main()` at `0x1177` fills 32 dwords at `[rbp-0xc0]` and sets length `0x20` |
| Keys | `key1 = "_GLOBAL_OFFSET_TABLE_"` (21 bytes, `.rodata` `0x2004`) and `key2 = "frame_dummy"` (11 bytes, `.rodata` `0x201a`) — ELF symbol names, not secrets |
| Loop | For `i = 0..31`: `out[i] = A[i] ^ key1[i % 21] ^ key2[i % 11]` |
| Dead code | Calls `dontSearchForKeySaveTime()` (`0x1169`) and `searchHere()` (`0x1170`), both empty stubs; source name `hmv005.c` |
| Decoded result | 32 printable characters equal to the published flag `HMV{Shad4wExe_We_love_OSINT_but}` |
| Weakness class | static XOR with two constants that are readable ELF symbol-name strings already present in `.rodata` |

The title is the hint. Both XOR keys are standard linker-generated ELF symbol
names, `_GLOBAL_OFFSET_TABLE_` and `frame_dummy`, so nothing has to be searched
for: the two strings are plain `.rodata` content referenced directly by
`main()`. The function names `dontSearchForKeySaveTime()` and `searchHere()`
are a joke at the solver's expense; disassembly shows both are empty stubs that
return immediately.

Both members carry the `UPX!` marker, so the shipped programs are only a packed
stub that prints the `Lost in OSINT` banner. Unpacking the UPX stub during
analysis exposes `main()` at `0x1177` in the unpacked image: it loads the 32
dword constants into a stack buffer, points at the two key strings, computes
the XOR for each of the 32 positions, calls the stubs, frees the heap buffer,
and finally prints the banner. Because the decoded buffer is never passed to
any output routine, the flag exists only transiently in memory; the solver
reproduces the decoder offline from the constants read out of the unpacked
image (`hmv005.unp`). The 32 decoded bytes are all printable and spell the
complete published flag, engineering the inner text `Shad4wExe_We_love_OSINT_but`
inside the `HMV{...}` wrapper.

---

## 💡 Solution / Approach

### Solver

`tools/solve_070.py` reproduces the decode offline:

1. Verify `artifacts/070.zip` against its SHA-256 and hash-pin both members
   `hmv005` and `hmv005-static`, reporting their `UPX!` markers.
2. Use the 32 dword immediates, the two key strings, and the decoded length
   recovered from the unpacked image `hmv005.unp`, embedded as constants; no
   unpacker and no network access are needed at run time.
3. XOR-decode all 32 bytes with
   `A[i] ^ key1[i % 21] ^ key2[i % 11]`, and require 32 printable characters
   equal to the published flag.
4. Print `HMV{Shad4wExe_We_love_OSINT_but}`.

### Output

```
[*] artifact      : artifacts/070.zip (308448 bytes, SHA-256 OK)
[*] member        : hmv005 (6600 bytes, UPX! marker, SHA-256 OK)
[*] member        : hmv005-static (309508 bytes, UPX! marker, SHA-256 OK)
[*] keys          : key1='_GLOBAL_OFFSET_TABLE_' (21) key2='frame_dummy' (11)
[*] decoded       : 32 printable chars, equals the published flag
[*] runtime note  : shipped binaries only print 'Lost in OSINT'; main() builds then frees the buffer
[+] FLAG         : HMV{Shad4wExe_We_love_OSINT_but}
```

### Reliability Notes

- The flag is verified-derived: it was reconstructed locally from the decoder
  recovered from the unpacked image, and the decoded bytes match the flag
  recorded for this challenge. The HackMyVM challenge host has been retired, so
  there is no live submission record.
- The shipped binaries are troll builds: they print only the `Lost in OSINT`
  banner and exit 0 without reading input. The decrypted buffer is built and
  freed inside `main()`, so the answer cannot be observed by running the
  binary and must be reconstructed statically.
- The solver embeds constants recovered from `hmv005.unp` instead of running an
  unpacker; the archive and both packed members are hash-pinned, keeping the
  run deterministic and offline.
- Both `hmv005` and `hmv005-static` carry the `UPX!` marker and follow the same
  decoder; the static build's larger size comes only from linked libc code.
- Release metadata: 2024-03-15, 11 solvers, author `@kerszi`, from the thmob
  capture (`Rev_070.md`), which holds only the metadata block. The unpacked
  disassembly, decoder and flag reconstruction were produced locally.

### Flag

```
HMV{Shad4wExe_We_love_OSINT_but}
```

---

## 📚 Lessons Learned

1. Take the title literally: the "keys" turned out to be ELF symbol names
   (`_GLOBAL_OFFSET_TABLE_`, `frame_dummy`) sitting in `.rodata`, so reading
   strings and symbol tables was already half the solution.
2. A binary whose visible output is a joke banner can still contain the answer;
   inspect what `main()` builds before dismissing it, even if the buffer is
   freed without being printed.
3. UPX is an obfuscation layer, not encryption: once unpacked, the check is a
   short immediate XOR loop over 32 constants.
4. Ignore taunting stubs and decoy text (`dontSearchForKeySaveTime()`,
   `searchHere()`, the `Lost in OSINT` banner) until the cross-references show
   they do real work.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Writeup capture: `[private evidence archive]` (metadata only:
  author `@kerszi`, release 2024-03-15, 11 solvers; no walkthrough body)
- Artifact: `artifacts/070.zip` (SHA-256
  `2A2CAE102883B3381D01589DE72E7AC53ED84531B1CE62663CC534F44F232286`)
- Members: `hmv005` (6,600 bytes, SHA-256
  `4C84D8A5DA43B5419D504E38C93D347E557AD5463437856A2376B1E500E5B6AE`) and
  `hmv005-static` (309,508 bytes, SHA-256
  `448929C6687D52D926727F66DB12EF9A6D7D6CCE1C03E88D9D7FECA9638C7D36`);
  unpacked analysis copies `hmv005.unp` (16,192 bytes, SHA-256
  `1EB750B70B6FA7C9A28B4485E905520070258A426BEDBFDD5FE244559284B2EF`) and
  `hmv005-static.unp` (733,648 bytes, SHA-256
  `39F359A7675AC8F4D3F39E7B971E1B01251201C9AC7A0BDABFF1FE0022520B43`) at
  `[private evidence archive]` (outside the repository)
- Solver: `tools/solve_070.py` (output above)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/070`
- Challenge archive: `https://downloads.hackmyvm.eu/challenges/070.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/070-No-Key-Needed)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
