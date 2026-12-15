---
layout: page
title: "Keyed Vigenere - HackMyVM Writeup"
subtitle: "Challenge 035 presents a Vigenere ciphertext together with one known plaintext message, encrypted over the 36-symbol alphabet 1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ."
permalink: /ctf/writeups/challenges/crypto/035-keyed-vigenere/
category: crypto
challenge_name: "Keyed Vigenere"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #035 — Keyed Vigenere
- **Category:** Crypto
- **Author:** @BlackCage
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{h0w_d0_y0u_g37_th15}`

Challenge 035 presents a Vigenere ciphertext together with one known plaintext
message, encrypted over the 36-symbol alphabet
`1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ`. Aligning the ciphertext with the first
sentence of the known plaintext reveals a repeating 12-symbol key,
`1F9S3SZ63TAS`. Decrypting the full message recovers
`HMV{h0w_d0_y0u_g37_th15}` embedded after the words "new password:". The
ciphertext deliberately contains a flag-shaped decoy, `MOO{...}`, which the
correct key turns into the real answer.

---

## 📝 Description

The challenge page asks the player to decrypt this message:

```
Hx Rgjf. H fo 92gm 9p7 C6lnpb3lrp2ax7 sjcf. R7rt qk 1gtw p87 ha81oqjc:
MOO{r2w_sh_qbm_f89_mrs5} 9p3pc xtw oojy 235j 8nw ehxlar2ap9 tx, K ayhe
dwmt itjumsgn wik d7ds t83glam6!
```

and supplies one known plaintext:

```
Hi John. I am from the Administrative team. We have just received your
request to change your password, it will reach you in a few minutes. Thank
you very much for contacting us, I hope your question has been resolved!
```

No file is attached.

---

## 🔍 Analysis

### The alphabet

The payload's letter set and the known plaintext's structure point to the
alphanumeric alphabet:

```
1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

Indices are 0-35. The key advances only over symbols in this alphabet; spaces
and punctuation are copied verbatim and consume no key position. Case in the
ciphertext tracks the plaintext case (lowercase sand digits stay lowercase,
uppercase letters stay uppercase), which is why the recovered sentence reads
naturally.

### Recovering the key from the crib

For Vigenere over this alphabet, encryption is `C = P + K (mod 36)`, so each
aligned known plaintext/ciphertext pair gives `K = C - P (mod 36)`. The
solver aligns the ciphertext with the first sentence of the crib only
(`Hi John. I am from the Administrative team.`), collects the 34 aligned
alphanumeric symbols, and checks whether the deltas repeat with period 12.

They do, on every aligned position, yielding:

```
period: 12
key   : 1F9S3SZ63TAS
```

Using only the shorter crib is intentional: it demonstrates that the period
check is strong enough without decrypting the rest of the message first.

### Why the decoy is harmless

The ciphertext fragment `MOO{r2w_sh_qbm_f89_mrs5}` looks like a flag, but it
is ciphertext. Under the recovered key it decrypts to the genuine
`HMV{h0w_d0_y0u_g37_th15}`. Reading the decrypted sentence order - "Here is
your new password: ..." - identifies the true answer.

---

## 💡 Solution / Approach

### Decryption

`tools/solve_035.py` derives the key from the crib, verifies period
consistency, then decrypts the whole ciphertext while preserving
case and skipping punctuation:

```python
plain = ALPHABET[(index - key[key_index % len(key)]) % 36]
out.append(plain.lower() if ch.isdigit() or ch.islower() else plain)
```

### Solver

```powershell
python tools\solve_035.py
```

### Evidence

```
cipher : Hx Rgjf. H fo 92gm 9p7 C6lnpb3lrp2ax7 sjcf. R7rt qk 1gtw p87 ha81oqjc: MOO{r2w_sh_qbm_f89_mrs5} 9p3pc xtw oojy 235j 8nw ehxlar2ap9 tx, K ayhe dwmt itjumsgn wik d7ds t83glam6!
crib   : Hi John. I am from the Administrative team.
key    : 1F9S3SZ63TAS (period 12)
plain  : Hi John. I am from the Administrative team. Here is your new password: HMV{h0w_d0_y0u_g37_th15} thank you very much for contacting us, I hope your question has been resolved!
flag   : HMV{h0w_d0_y0u_g37_th15}

FLAG: HMV{h0w_d0_y0u_g37_th15}
```

### Reliability Notes

The flags master records this flag from the local crypto reference
(`reference` status). The solver reconstructs the key independently from the
published crib and the period-12 consistency check passes on every aligned
symbol before decryption. No live submission was performed.

### Flag

```
HMV{h0w_d0_y0u_g37_th15}
```

---

## 📚 Lessons Learned

- Known plaintext is a key-recovery oracle: one aligned sentence is enough to
  recover a repeating key when the plaintext is dense in alphabet symbols.
- Define the alphabet and the key-advance rule explicitly; whether
  punctuation consumes key positions changes the result.
- A long enough crib also validates the period: inconsistent deltas mean the
  alignment or alphabet is wrong.
- Flag-shaped ciphertext (`MOO{...}`) is a decoy; trust the decryption, not
  the visual pattern.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/035`
- Raw challenge page: `[private evidence archive]`
- Local method reference: `[private evidence archive]`
  (section 035)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/035-Keyed-Vigenere)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
