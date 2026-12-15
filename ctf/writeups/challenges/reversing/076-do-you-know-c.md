---
layout: page
title: "Do You know C? - HackMyVM Writeup"
subtitle: "The archive contains two Linux ELF binaries: a small dynamically linked build and a large statically linked build of the same program."
permalink: /ctf/writeups/challenges/reversing/076-do-you-know-c/
category: reversing
challenge_name: "Do You know C?"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #076 — Do You know C?
- **Category:** Rev
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Pseudo_RanD0m_Numbers_In__C}`

The archive contains two Linux ELF binaries: a small dynamically linked build
and a large statically linked build of the same program. Both binaries are
unstripped, exposing the function and data names immediately:

```text
generate_random_numbers
print_numbers
xor_and_check
main
FLAG
numbers
```

The program seeds glibc's `rand()` with `srand(0)`, generates 32 pseudo-random
bytes, XORs them with 32 bytes stored in the global `FLAG` array, and compares
the result with the input one byte at a time.

The flag is recovered by reading `FLAG` from `.rodata`, reproducing glibc's
`rand()` output for seed zero, and XORing the two streams:

```text
FLAG: HMV{Pseudo_RanD0m_Numbers_In__C}
```

The local binary accepts it:

```text
Enter the flag : 👏 Bravo👏
```

The HackMyVM challenge page reports `CHALLENGE COMPLETED` and states that the
correct flag has already been submitted. A fresh submission is rejected with
`[-] CHALLENGE ALREADY PWNED.`, so no new `[+] CORRECT USER FLAG` response can be
produced. The flag is therefore documented from independent local verification
rather than a fresh server response.

---

## 📝 Description

The challenge page lists the name simply as `076` and contains the description:

```text
Do You know C?
```

This writeup uses "Do You know C?" as the descriptive label. Attachment:
`076.zip`, containing `hmv010` and `hmv010-static`. The challenge note is the
generic "Download the attached file and start investigating."

---

## 🔍 Analysis

### File triage

| Property | Value |
| --- | --- |
| Format | ELF 64-bit LSB PIE executable, x86-64 |
| Linking | Dynamically linked, interpreter `/lib64/ld-linux-x86-64.so.2` |
| Symbols | Present; binary is **not stripped** |
| Packing | None; normal PLT and standard `_start`/glibc startup |
| Build ID | `bd8eb3b6d079cfae3dae9db7a71ad290e0090cdb` |
| Static twin | `hmv010-static`, 1,040,104 bytes, ELF64 static, not stripped |
| Static Build ID | `657694e8751f8c1c4b9c370a43e9ba344ce76926` |
| `.rodata` | `0x2000` (static: `0x4b7000`) |
| `FLAG` | `0x2020`, 128 bytes (static: `0x4b7020`) |
| `numbers` | `0x4040`, 128 bytes in `.bss` |

The compiler identifies as GCC `Ubuntu 11.4.0-1ubuntu1~22.04`. That is relevant
because the target relies on glibc's `rand()` implementation, not the older
ANSI C example generator.

The unstripped symbol table exposes the full structure:

| Symbol | Address (`hmv010`) | Purpose |
| --- | --- | --- |
| `generate_random_numbers` | `0x1209` | seeds `rand()` and fills `numbers` |
| `print_numbers` | `0x125f` | unused decoy printer |
| `xor_and_check` | `0x12c7` | compares input with `numbers[i] ^ FLAG[i]` |
| `main` | `0x1383` | prompt, read input, call checker |
| `FLAG` | `0x2020` | 128-byte array of 32 little-endian ints |
| `numbers` | `0x4040` | 128-byte array of 32 little-endian ints |

### The generator

`generate_random_numbers` is deterministic and hard-coded to seed zero:

```text
1215: mov edi,0x0
121a: call srand
...
1228: call rand
...
1233: movzx eax,al
...
124e: mov DWORD PTR [numbers + i*4],ecx
```

Semantically:

```c
void generate_random_numbers(void)
{
    srand(0);
    for (int i = 0; i < 32; i++)
        numbers[i] = rand() & 0xff;
}
```

Only the low byte of each `rand()` result is retained. There is no
cryptographic randomness and no runtime interaction.

### The checker

`xor_and_check` loops over all 32 positions and computes:

```c
numbers[i] ^ FLAG[i]
```

It compares the low byte with `input[i]`:

```text
1317: xor ecx,eax
...
132e: cmp edx,eax
1330: je  136e
```

A mismatch returns zero. A full pass returns one, and `main` prints the success
message.

`main` reads at most 32 bytes with `%32s` into a 48-byte stack buffer, which
matches the 32-byte flag length exactly. The flag contains no spaces.

### The decoy

`print_numbers` is a complete function that prints:

```text
Important numbers:
```

followed by the 32 generated values in hexadecimal. It is never called by
`main`. The function and its string are deliberate misdirection: the numbers
are not printed at runtime, but they are deterministic and can be reproduced
offline.

The `FLAG` symbol is also deliberately misleading if treated as a string. It is
not a 32-byte C string; it is a 128-byte array of 32 little-endian 32-bit
integers:

```text
2f 8b 3f 08 01 8c 2f 99 4d a2 e5 f9 93 95 a7 76
11 9d 1a 8d 76 8a 82 ff 05 05 67 0d 6c c0 8a e7
```

---

## 💡 Solution / Approach

### Reproducing glibc `rand()`

The generated numbers were first dumped in gdb after `generate_random_numbers`.
They are:

```text
67 c6 69 73 51 ff 4a ec 29 cd ba ab f2 fb e3 46
7c c2 54 f8 1b e8 e7 8d 76 5a 2e 63 33 9f c9 9a
```

The sequence was then reproduced without executing the binary. glibc's
`rand()` uses its additive-feedback `random()` algorithm:

1. `srand(0)` is treated as seed `1`.
2. Set `state[0] = 1`.
3. For `i = 1..30`, set
   `state[i] = (16807 * state[i-1]) % 2147483647`.
4. Set `front = 3` and `rear = 0`.
5. Discard the first 310 outputs.
6. For each subsequent output:
   `value = (state[front] + state[rear]) & 0xffffffff`;
   `state[front] = value`;
   `result = value >> 1`;
   advance `front` and `rear` modulo 31.
7. Keep `result & 0xff`.

This matches the gdb dump exactly.

### Static solver

The final tool is `tools/solve_076.py`. It is dependency-free: it parses the
ELF64 section and symbol tables directly, resolves the `FLAG` symbol through
`.symtab`, reads 128 bytes from `.rodata`, generates the 32 random bytes in pure
Python, XORs the streams, and prints the flag.

Core extraction:

```python
encrypted_data = read_vaddr(blob, sections, flag_address, FLAG_SIZE)
encrypted = struct.unpack("<32I", encrypted_data)
numbers = glibc_random_bytes(32, 0)
flag = bytes((number ^ value) & 0xFF for number, value in zip(numbers, encrypted))
```

Run it against the dynamic build:

```powershell
# private evidence archive (not published)
```

Output:

```text
# private evidence archive (not published)
[*] FLAG symbol: 0x2020 (128 bytes)
[*] numbers: 67 c6 69 73 51 ff 4a ec 29 cd ba ab f2 fb e3 46 7c c2 54 f8 1b e8 e7 8d 76 5a 2e 63 33 9f c9 9a
[*] FLAG: 2f 8b 3f 08 01 8c 2f 99 4d a2 e5 f9 93 95 a7 76 11 9d 1a 8d 76 8a 82 ff 05 05 67 0d 6c c0 8a e7
FLAG: HMV{Pseudo_RanD0m_Numbers_In__C}
```

The static build reports the same numbers and flag, with `FLAG` at `0x4b7020`:

```powershell
# private evidence archive (not published)
```

### Dynamic alternative

The same result can be obtained in gdb by breaking after
`generate_random_numbers`, dumping the `numbers` global, dumping the 128-byte
`FLAG` symbol, and XORing each low byte pair. Running `print_numbers` directly
also reveals the numbers, but the checker still requires the `FLAG` bytes; the
function is a shortcut for half of the input, not the solution by itself.

### Flag

```text
HMV{Pseudo_RanD0m_Numbers_In__C}
```

The double underscore between `In` and `C` is part of the flag and must be kept
exactly.

### Verification and submission status

Local checker:

```text
$ printf 'HMV{Pseudo_RanD0m_Numbers_In__C}\n' | ./hmv010
Enter the flag : 👏 Bravo👏
```

HackMyVM page status:

```text
CHALLENGE COMPLETED
You have already submitted the correct flag for this challenge.
```

Submission attempt:

```text
<div class="text-red-400">
    [-] CHALLENGE ALREADY PWNED.
</div>
```

There is no new `[+] CORRECT USER FLAG` line because the challenge was already
solved by this account. The completed status, the local checker, and the
independent XOR recovery all agree.

### Failed Approaches

| Attempt | Result |
| --- | --- |
| Run the binary without input | Only prints the prompt; nothing is revealed |
| `strings` search for `HMV{` | No flag; `FLAG` contains non-printable bytes |
| Treat `FLAG` as a 32-byte C string | Fails; it is 128 bytes of 32-bit integers |
| Patch a call to `print_numbers` | Reveals the random numbers but not the flag bytes |
| Use Python's `random` module | Does not match glibc's `rand()` sequence |
| Use a generic online `srand`/`rand` model | Mismatch unless glibc's algorithm is exact |
| Re-submit the recovered flag | `CHALLENGE ALREADY PWNED`; no new acceptance line |

The most important failure is the last one. HackMyVM will not re-score a
completed challenge. The writeup therefore records the platform status and the
local binary verification instead of pretending a fresh submission succeeded.

---

## 📚 Lessons Learned

1. Unstripped symbols can collapse a reversing challenge to reading the data
   layout and two small functions. Check the symbol table before deep analysis.
2. `srand(0)` is not "no seed". In glibc, zero is mapped to seed one, and the
   resulting sequence is fully reproducible offline.
3. An integer array and a character array can hold the same 32-byte plaintext
   while having completely different in-memory sizes. The 128-byte `FLAG`
   symbol was the key clue.
4. A function that is never called is still evidence. `print_numbers` explained
   the intended shortcut, while the actual checker showed the real relationship.
5. When a platform will not re-evaluate an already solved challenge, document
   the strongest available evidence honestly. A local checker plus page status
   is stronger than an invented submission response.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Submission response: `[private evidence archive]`
- Original archive: `[private evidence archive]`
- Target binary: `[private evidence archive]`
- Static binary: `[private evidence archive]`
- Full disassembly: `[private evidence archive]`
- Solver output: `[private evidence archive]`
- Local checker output: `[private evidence archive]`
- Solver: `tools/solve_076.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/076`
- Download: `https://downloads.hackmyvm.eu/challenges/076.zip`
- glibc `random()` implementation:
  `https://sourceware.org/git/?p=glibc.git;a=blob;f=stdlib/random_r.c`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Rev/076-Do-You-Know-C)
- Browse all [HackMyVM Reverse Engineering writeups]({{ '/ctf/challenges/reversing/' | relative_url }})
