---
layout: page
title: "Bech32 Format - HackMyVM Writeup"
subtitle: "Challenge 044 is a format-identification question: the description shows a Bitcoin address beginning bc1qspg3vsx3pphrf[...] and asks what format it uses."
permalink: /ctf/writeups/challenges/crypto/044-bech32-format/
category: crypto
challenge_name: "Bech32 Format"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #044 — Bech32 Format
- **Category:** Crypto
- **Author:** @ct0l4
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Bech32}`

Challenge 044 is a format-identification question: the description shows a
Bitcoin address beginning `bc1qspg3vsx3pphrf[...]` and asks what format it
uses. The `bc` human-readable part, the `1` separator, and the witness-version
symbol `q` (version 0) identify a **Bech32** native SegWit address per BIP-173
(Bech32m would be used for witness version 1 and later, e.g. Taproot). The
address is abbreviated, so its checksum cannot be verified; the answer is
therefore a structural classification, `HMV{Bech32}`.

---

## 📝 Description

The challenge page asks:

```
What type of format corresponds to the following address: bc1qspg3vsx3pphrf[...] Flag: HMV{format}
```

No file is attached. The address is deliberately truncated with `[...]`.

---

## 🔍 Analysis

### Bech32 anatomy

A Bech32 string has three parts:

1. **HRP** (human-readable part): `bc` for Bitcoin mainnet (`tb` for testnet).
2. **Separator**: the last `1` in the string.
3. **Data part**: symbols from the Bech32 alphabet
   `qpzry9x8gf2tvdw0s3jn54khce6mua7l`, where the first symbol encodes the
   witness version.

For `bc1qspg3vsx3pphrf`:

| Component | Value | Meaning |
| --- | --- | --- |
| HRP | `bc` | Bitcoin mainnet |
| Separator | `1` | Bech32 separator |
| Witness version symbol | `q` (value 0) | version 0 -> Bech32 (BIP-173) |
| Data symbols after version | 13 | payload fragment; checksum absent |

### Bech32 versus Bech32m

BIP-173 defines Bech32 with checksum constant 1; BIP-350 defines Bech32m with
constant `0x2bc830a3` for witness versions 1 and later. The version symbol is
the discriminator: `q` means version 0 and Bech32, while `p` means version 1
and Bech32m. The challenge sample starts with `bc1q`, so the answer is Bech32.

### Truncation and checksum

The description ends the address with `[...]`, removing the six checksum
symbols. The solver computes the standard polymod but reports the checksum as
absent/invalid rather than pretending to validate a partial address. The
format classification remains unambiguous from the visible prefix.

---

## 💡 Solution / Approach

### Classification

`tools/solve_044.py` lowercases the address, splits on the last `1`, validates
every data symbol against the Bech32 alphabet, and maps the witness version to
the encoding name:

```python
separator = normalized.rfind("1")
hrp, data = normalized[:separator], normalized[separator + 1:]
values = [BECH32_CHARSET.index(ch) for ch in data]
encoding = "Bech32" if values[0] == 0 else "Bech32m"
```

It also implements `polymod` and `hrp_expand` so a complete address would be
checksum-checked; on the truncated sample the check is reported as not
available.

### Solver

```powershell
python tools\solve_044.py
```

### Evidence

```
address : bc1qspg3vsx3pphrf
hrp     : bc (Bitcoin mainnet)
witness : v0
data    : 13 payload symbols after the version
checksum: absent or invalid (address is abbreviated in the description)
format  : Bech32

FLAG: HMV{Bech32}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver reproduces the classification from the
visible address prefix. Because the address is abbreviated, the checksum is
not verifiable and no live submission was performed.

### Flag

```
HMV{Bech32}
```

---

## 📚 Lessons Learned

- Bech32 is a structured encoding, not merely "Base32": HRP, separator,
  5-bit data symbols, witness version, and checksum all matter.
- The witness-version symbol selects the checksum variant: version 0 uses
  Bech32 (BIP-173), version 1+ uses Bech32m (BIP-350).
- Do not fabricate validation on truncated input; state that the checksum is
  unavailable instead.
- Format-identification questions are answered from the prefix and structure,
  not by brute-forcing the payload.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/044`
- Raw challenge page: `[private evidence archive]`
- Local method reference: `[private evidence archive]`
  (section 044)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/044-Bech32-Format)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
