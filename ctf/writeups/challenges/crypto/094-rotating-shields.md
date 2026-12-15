---
layout: page
title: "Rotating Shields - HackMyVM Writeup"
subtitle: "Challenge 094 ships a single NASM source file. Assembled and executed, it prints a list of 18 decimal values: 0 0 0 153 82 76 202 3 123 126 241 17 0 12 206 189 108 86 The program contains no decryption logic."
permalink: /ctf/writeups/challenges/crypto/094-rotating-shields/
category: crypto
challenge_name: "Rotating Shields"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-10
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #094 — Rotating Shields
- **Category:** Crypto
- **Author:** @KOREONE
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{h4cK-w1tH-m3!}`

Challenge 094 ships a single NASM source file. Assembled and executed, it
prints a list of 18 decimal values:

```
0 0 0 153 82 76 202 3 123 126 241 17 0 12 206 189 108 86
```

The program contains no decryption logic. It is a carrier: `_start` performs one
`write(2)` of the embedded message and exits. The numbers are the ciphertext.

The description provides both halves of the key:

- *"rotating shields"* -> every byte is **rotated**;
- *"the key to everything lies in who I am"* -> **HMV**, the platform, repeated.

Decrypting byte `i` with a left rotation by `(7 * i) mod 8` and XOR against the
repeating 3-byte key `HMV` yields:

```
HMV{h4cK-w1tH-m3!}
```

Submitting that value returned `[+] CORRECT USER FLAG`.

The flag reads as "hack with me!", which also confirms the platform-identity
reading of the hint.

---

## 📝 Description

The challenge page lists the name simply as `094` and contains:

```
Dr. Helena Morrison Vance, a renowned cryptographer, has left behind an
encrypted message before her mysterious disappearance. She was last seen
working late in her laboratory, muttering something about "rotating shields"
and "the key to everything lies in who I am."
```

This writeup uses "Rotating Shields" as a descriptive label from that text, the
same convention used for 076 and 079. Attachment: `094.zip`, containing
`challenge.asm`. The challenge note is the generic "Download the attached file
and start investigating."

---

## 🔍 Analysis

### File triage

| Property | Value |
| --- | --- |
| Format | Plain-text NASM x86-64 source (ASCII, 18 lines) |
| Size | 335 bytes |
| Built behavior | `sys_write(1, msg, msg_len)` then `sys_exit(0)` |
| Packing / anti-analysis | None |
| Embedded data | `msg db '0 0 0 153 82 76 202 3 123 126 241 17 0 12 206 189 108 86'` |

The full program:

```asm
global _start

section .data
    ; Cipher
    msg db '0 0 0 153 82 76 202 3 123 126 241 17 0 12 206 189 108 86', 10
    msg_len equ $ - msg

section .text
_start:
    mov rax, 1      ; sys_write
    mov rdi, 1      ; stdout
    mov rsi, msg
    mov rdx, msg_len
    syscall

    mov rax, 60     ; sys_exit
    xor rdi, rdi
    syscall
```

There is no input, no loop, and no cryptographic code. Building it with
`nasm -f elf64` and linking reproduces nothing but the number list, so the
assembly is packaging for the data, not the puzzle itself.

### The cipher

The list holds 18 bytes. `HMV{...}` flags for this challenge are 18 characters,
so the ciphertext maps one byte to one plaintext byte with no padding and no
block structure. Several values are control characters (`0x00`, `0x03`, `0x0c`),
which rules out the list being ASCII text to read directly.

The rotation step `(7 * i) mod 8` produces the 8-byte cycle
`0, 7, 6, 5, 4, 3, 2, 1` that repeats across the message.

---

## 💡 Solution / Approach

### Deriving the transform

Two hints fully determine the scheme:

1. **"rotating shields"** selects an 8-bit rotation (`ROL8`/`ROR8`).
2. **"who I am"** selects `HMV` (the platform name) as the XOR key, cycled over
   the 3-byte string.

Rotation direction and step are the only free parameters, and the combination
`ROL8(cipher[i], (7 * i) mod 8) ^ "HMV"[i mod 3]` is the one that produces the
flag.

### Solver core

```python
def rol8(value, count):
    count &= 7
    if count == 0:
        return value
    return ((value << count) | (value >> (8 - count))) & 0xFF

plain = bytes(
    rol8(value, (7 * index) % 8) ^ b"HMV"[index % 3]
    for index, value in enumerate(cipher)
)
```

### Static solver

The final tool is `tools/solve_094.py`. It is dependency-free: it reads the
`msg db '...'` line straight from `challenge.asm`, applies the rotation/XOR
transform, asserts the result, and prints the flag.

```powershell
# private evidence archive (not published)
```

Output:

```
cipher (18 bytes): [0, 0, 0, 153, 82, 76, 202, 3, 123, 126, 241, 17, 0, 12, 206, 189, 108, 86]
plain  (18 bytes): HMV{h4cK-w1tH-m3!}

FLAG: HMV{h4cK-w1tH-m3!}
```

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Run the assembled source | Prints the cipher; the code has no decryption path |
| Read the numbers as ASCII codes | Control characters (`0x00`, `0x03`, `0x0c`) in the output |
| XOR with `HMV`, no rotation | `HMV` prefix then control bytes (`d1 1f 1a ...`), not a flag |
| Rotate the wrong way (`ROR8`) with the same step | `HMV` prefix then garbage (`84 68 df ...`) |
| Rotate correctly but key with the story names (`HELENA`, `VANCE`, `KOREONE`) | Printable-looking text, never `HMV{...}` |

Each failed row is reproducible in one line: only the rotation direction and
the key choice differ.

### Flag

```
HMV{h4cK-w1tH-m3!}
```

Submission response:

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. The hints name both parts of the scheme. "Rotating" is the transform; "who I
   am" is the platform identity `HMV`, not the character or the author.
2. An assembly listing can be a data carrier. The absence of crypto code in the
   source does not mean the puzzle is absent; the `db` line is the payload.
3. Ciphertext length equal to flag length is a strong signal for a byte-wise
   transform.
4. Rotation direction and step belong to the key. A tiny variant space
   (direction x step x key candidate) resolves the ambiguity quickly and should
   be enumerated rather than guessed.
5. Story names (Helena Morrison Vance, KOREONE) are the theme. Using them as
   key material produces plausible-looking text that never validates.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Accepted submission: `[private evidence archive]` (84 bytes, `[+] CORRECT USER FLAG`)
- Archived accepted copy: `[private evidence archive]`
- Original archive: `[private evidence archive]`
- Extracted carrier: `[private evidence archive]`
- Solver: `tools/solve_094.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/094`
- Download: `https://downloads.hackmyvm.eu/challenges/094.zip`
- Reference writeup: `https://github.com/7r1UMPHK/7r1UMPHK.github.io/issues/280`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/094-Rotating-Shields)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
