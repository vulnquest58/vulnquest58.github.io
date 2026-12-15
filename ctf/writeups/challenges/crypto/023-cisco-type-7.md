---
layout: page
title: "Cisco Type 7 - HackMyVM Writeup"
subtitle: "Challenge 023 supplies the string 022E296D100B1622455D0A16031B130C11, which follows Cisco's type 7 password format: a two-digit decimal seed followed by hex-encoded ciphertext bytes."
permalink: /ctf/writeups/challenges/crypto/023-cisco-type-7/
category: crypto
challenge_name: "Cisco Type 7"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #023 — Cisco Type 7
- **Category:** Crypto
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{myciscoflag}`

Challenge 023 supplies the string `022E296D100B1622455D0A16031B130C11`,
which follows Cisco's **type 7** password format: a two-digit decimal seed
followed by hex-encoded ciphertext bytes. Each byte is XORed with successive
characters of Cisco's fixed `XLAT` table starting at the seed offset. Reversing
the obfuscation yields `HMV{myciscoflag}`. The challenge is recognising the
format and reading the prefix as a decimal index, not as a hex byte.

---

## 📝 Description

The challenge page lists the name `023` and provides one line:

```
022E296D100B1622455D0A16031B130C11
```

No downloadable file accompanies the description.

---

## 🔍 Analysis

### Format identification

Cisco type 7 values begin with a two-character **decimal** seed, optionally
written with a leading zero, followed by an even number of hex digits. Here:

- seed: `02` -> decimal 2 (not the hex value 2? it happens to match, but the
  field is decimal by specification);
- ciphertext body: `2E296D100B1622455D0A16031B130C11` -> 16 bytes.

Cisco's `XLAT` table is the 26-character string
`dsfd;kfoA,.iyewrkldJKDHSUB`. Decryption computes, for byte *i*:

```
plain[i] = cipher[i] XOR XLAT[(seed + i) mod 26]
```

### Why the leading zero matters

The seed is parsed as a decimal integer and can legitimately start with `0`.
Treating the whole string as hexadecimal would shift every subsequent byte and
produce unreadable output. The fixed table means the transform is symmetric:
the same routine both obfuscates and deobfuscates.

---

## 💡 Solution / Approach

### Decoding

`tools/solve_023.py` parses the decimal seed, walks the hex body two
characters at a time, and XORs each byte with the next `XLAT` character:

```python
seed = int(cipher[:2])
out.append(int(pair, 16) ^ ord(XLAT[seed % len(XLAT)]))
seed += 1
```

### Solver

```powershell
python tools\solve_023.py
```

### Evidence

```
cipher: 022E296D100B1622455D0A16031B130C11
seed  : 2 (XLAT[2] = 'f')
plain : HMV{myciscoflag}

FLAG: HMV{myciscoflag}
```

### Reliability Notes

The flags master records this answer from the local crypto reference
(`reference` status). The solver reproduces it locally and the output is
printable ASCII beginning with `HMV{`. Cisco type 7 is reversible obfuscation,
so this reconstruction requires no guessing once the format is identified. No
live submission was performed.

### Flag

```
HMV{myciscoflag}
```

---

## 📚 Lessons Learned

- Cisco type 7 is obfuscation, not hashing or encryption; any recovered value
  should be treated as plaintext-equivalent.
- Read the first two characters as a decimal seed; a leading zero is normal.
- The XOR table is fixed (`dsfd;kfoA,.iyewrkldJKDHSUB` in the common variant),
  and the index advances for every ciphertext byte.
- Recognising the wire format is the whole challenge; standard tools such as
  `type7` or a small script both recover the flag.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/023`
- Raw challenge page: `[private evidence archive]`
- Local method reference: `[private evidence archive]`
  (section 023)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/023-Cisco-Type-7)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
