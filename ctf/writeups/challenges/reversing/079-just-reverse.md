---
layout: page
title: "Just Reverse - HackMyVM Writeup"
subtitle: "Challenge 079 ships a single unstripped ELF named hmv-011. Running it prints: OfEWQOMnyjKpNmULCvTZ That value looks like a random token, not a flag, and it is a decoy."
permalink: /ctf/writeups/challenges/reversing/079-just-reverse/
category: reversing
challenge_name: "Just Reverse"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-09
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #079 — Just Reverse
- **Category:** Rev
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Is11task_hard??}`

Challenge 079 ships a single unstripped ELF named `hmv-011`. Running it prints:

```
OfEWQOMnyjKpNmULCvTZ
```

That value looks like a random token, not a flag, and it is a decoy. `main`
contains only one call, to `funkcja1`, and the binary contains **100 generated
functions** with the same 86-byte template. Each function decrypts a different
20-byte constant with `policz_to`:

```
out[i] = ~(ciphertext[i] ^ key[i]) & 0xff    for i in range(20)
```

Only `funkcja82` decrypts to a flag:

```
HMV{Is11task_hard??}
```

Submitting that value returned `[+] CORRECT USER FLAG`.

The intended difficulty is misdirection: reversing `main` and `funkcja1` answers
"what does the program print?" but not "where is the flag?". The flag is in the
eighty-second copy of the generated function template.

---

## 📝 Description

The challenge page lists the name simply as `079` and contains only:

```
Just reverse.
```

This writeup uses "Just Reverse" as a descriptive label from that line.
Attachment: `079.zip`, containing `hmv-011` and `hmv-011-static`. The challenge
note is the generic "Download the attached file and start investigating."

---

## 🔍 Analysis

### File triage

| Property | Value |
| --- | --- |
| Format | ELF 64-bit LSB executable, x86-64 |
| Linking | Dynamically linked, interpreter `/lib64/ld-linux-x86-64.so.2` |
| Symbols | Present; binary is **not stripped** |
| Packing | None; normal PLT, `puts@plt`, standard `_start`/`libc` startup |
| Build ID | `c264d233f8cbbe311474cf210be6b4d148652473` |
| Static twin | `hmv-011-static`, same output, no extra behavior |

The unstripped symbol table immediately exposes the structure:

| Symbol | Address | Size | Purpose |
| --- | --- | --- | --- |
| `policz_to` | `0x401136` | 104 B | XOR + NOT + NUL terminator |
| `funkcja1` | `0x40119e` | 86 B | first generated decoder |
| ... | ... | 86 B | contiguous, one every `0x56` bytes |
| `funkcja82` | `0x402cd4` | 86 B | decrypts the flag |
| `funkcja100` | `0x4032e0` | 86 B | last generated decoder |
| `main` | `0x403336` | 25 B | calls only `funkcja1` |
| `string1` | `0x407030` | 20 B | first 20-character key |
| `string100` | `0x407c90` | 20 B | last 20-character key |

### The decoy in main

`main` is deliberately tiny:

```asm
40333e: b8 00 00 00 00        mov    eax,0x0
403343: e8 56 de ff ff        call   40119e <funkcja1>
403348: b8 00 00 00 00        mov    eax,0x0
40334d: 5d                    pop    rbp
40334e: c3                    ret
```

Running the binary, or calling `funkcja1` directly in gdb, yields only:

```
OfEWQOMnyjKpNmULCvTZ
```

The static build produces the same value. String extraction finds no flag: the
`.rodata` area holds 100 random-looking 20-character strings, used as keys, and
the 100 ciphertext constants are embedded as immediates in the function bodies.

### The decoder

`policz_to(dest, ciphertext, key)` loops 20 times:

```asm
401173: 31 c2                 xor    edx,eax
401175: ...
401182: f7 d2                 not    edx
401184: 88 10                 mov    BYTE PTR [rax],dl
```

After the loop it writes `dest[20] = 0` and returns. Semantically:

```python
for i in range(20):
    dest[i] = ~(ciphertext[i] ^ key[i]) & 0xff
```

Each `funkcjaN` loads its 20-byte ciphertext as two `movabs` immediates plus one
`mov dword` immediate, loads a key pointer with `mov edx, <address>`, and calls
`policz_to` before printing the result with `puts`.

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Run the binary / trust `main` | `OfEWQOMnyjKpNmULCvTZ` (decoy) |
| Reverse only `funkcja1` | Same decoy |
| Call `funkcja2` in gdb | Another random 20-character string |
| `strings` search for `HMV{` | No flag; keys are random tokens |
| Analyze static build | Same code and same decoy |
| Patch `main`'s call to `funkcja100` | `WGu0gRiNsscsmPfSPb2q` (another decoy) |
| Assume the flag is the printed token wrapped in `HMV{}` | Rejected by the checker |

The patch experiment is informative. The `call` rel32 starts at file offset
`0x3344`. Only two bytes were changed:

| Bytes | rel32 | Target |
| --- | --- | --- |
| `56 de ff ff` (original) | `0xffffde56` | `funkcja1` at `0x40119e` |
| `98 ff ff ff` (patched) | `0xffffff98` | `funkcja100` at `0x4032e0` |

Because the target is `next_instruction + rel32`, the generic target for a
function index `n` (1-based) is:

```
target = 0x403348 + rel32
funkcja_n = 0x40119e + 0x56 * (n - 1)
```

Iterating the call target through all 100 functions eventually prints the flag
from `funkcja82`, which starts at `0x402cd4`.

---

## 💡 Solution / Approach

### Static solver

The final tool is `tools/solve_079.py`. It is dependency-free: it parses the
ELF64 section and symbol tables directly, extracts every `funkcjaN` body, reads
its 20-byte ciphertext and key, and applies the `policz_to` formula.

Core extraction:

```python
encrypted = code[14:22] + code[24:32] + code[43:47]
key_addr = struct.unpack_from("<I", code, 56)[0]
key = elf.read_vaddr(key_addr, 20)
plain = bytes((~(c ^ k)) & 0xFF for c, k in zip(encrypted, key))
```

Run it against the extracted binary:

```powershell
# private evidence archive (not published)
```

Selected output:

```
  funkcja1  key@0x407910  dIZQmPVTUttkFJ0SlZ81  OfEWQOMnyjKpNmULCvTZ
  funkcja2  key@0x407130  IBmqiITh27CxV1ZeIT0n  Z0vxY1fN3KRxzqfuvHwP
       ...
 funkcja82  key@0x4072b0  Elgx3f0yTVZQdZ8pn42I  HMV{Is11task_hard??}  <-- FLAG
       ...
funkcja100  key@0x4071b0  fwLG9iWqKCwgFCuBLuMI  WGu0gRiNsscsmPfSPb2q

FLAG: HMV{Is11task_hard??}
```

Every function output is a printable 20-character string. Only one matches the
flag format. The flag reads as the taunt "Is 11 task hard??"; the double question
mark is part of the flag and must be submitted exactly.

### Dynamic alternative

With a writable copy of the ELF, patch the `call` rel32 at file offset `0x3344`
so it targets each `funkcjaN` in turn, or use gdb to call each function directly.
The eighty-second invocation prints the accepted flag. This confirms the static
result without relying on the section parser.

### Flag

```
HMV{Is11task_hard??}
```

Submission response:

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. `main` is not always the solution. A 25-byte `main` that calls one decoder is
   a strong signal that the visible behavior is a decoy.
2. Unstripped generated functions are a gift. Once the repeating 86-byte
   template is recognized, all 100 constants can be decoded automatically.
3. Repeating code with different immediates should be parsed, not reversed by
   hand. Extracting the ciphertext and key from each template is faster and less
   error-prone than patching the call target 100 times.
4. A plausible-looking token is not a flag until the checker accepts it. The
   printed value passes "looks like base64-ish text" but fails the actual flag
   format.
5. The static build can be used to confirm behavior, but it does not reveal the
   hidden function; the symbol table and code structure are the real evidence.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Accepted submission: `[private evidence archive]`
- Accepted flag file: `[private evidence archive]`
- Original archive: `[private evidence archive]`
- Target binary: `[private evidence archive]`
- Static binary: `[private evidence archive]`
- Full disassembly: `[private evidence archive]`
- gdb helper: `[private evidence archive]`
- Patch experiment: `[private evidence archive]`
- Full solver output: `[private evidence archive]`
- Solver: `tools/solve_079.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/079`
- Download: `https://downloads.hackmyvm.eu/challenges/079.zip`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/079-Just-Reverse)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
