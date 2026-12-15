---
layout: page
title: "RSA Fifth Root - HackMyVM Writeup"
subtitle: "Challenge 091 gives n, c and e = 15 with the hint that \"you just need to know yourself\"."
permalink: /ctf/writeups/challenges/crypto/091-rsa-fifth-root/
category: crypto
challenge_name: "RSA Fifth Root"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #091 — RSA Fifth Root
- **Category:** Crypto
- **Author:** @g2f1
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{wake_up_its_not_about_e_this_time_the_matrix_has_you_ESAWI26}`

Challenge 091 gives `n`, `c` and `e = 15` with the hint that "you just need
to know yourself". The twist is that `n` is not a product of two secret
primes: it is prime itself. That means `phi(n) = n - 1` is fully known, the
cube part of the exponent can be inverted directly, and the remaining fifth
root is a small-root problem over the known prime.

Enumerating the five roots yields one printable candidate and the flag:

```
HMV{wake_up_its_not_about_e_this_time_the_matrix_has_you_ESAWI26}
```

---

## 📝 Description

The page description provides the parameters:

```
Dr shumow said it's RSA, You just need to know yourself.
e = 15
n=2659513271011462252337102467173002595618349942199467659643270405007653539491851814957666091701960734446206923937698599542379366525097925595021168402481908298116121199074084738219631
c=2491749585701104392054817323563484047559785829958630121639787536755941675351730913546113313138713853953360794930529421811566155516990159866617695534195456005362544594825115397684255
```

No downloadable attachment is provided.

---

## 🔍 Analysis

### The hint and the modulus

The phrase "you just need to know yourself" points at the modulus rather
than at a factorisation. A primality test on `n` succeeds, so no RSA
factorisation is needed: the "two primes" assumption is the trap.

For prime `n`, `phi(n) = n - 1`, which is public.

### Exponent structure

The public exponent is `15 = 3 * 5`. With `phi = n - 1`:

| Factor | Relation | Consequence |
| --- | --- | --- |
| 3 | `gcd(3, n - 1) = 1` | invertible; take a cube root |
| 5 | `v5(n - 1) = 1` | not invertible; five roots modulo `n` |

So decryption again splits into a normal exponentiation followed by a
fifth-root enumeration.

---

## 💡 Solution / Approach

### Stage 1: invert the cube part

Compute `d3 = 3^-1 mod (n - 1)` and then

```
u = c^d3 mod n = m^5 mod n
```

### Stage 2: fifth root

Because `n - 1` is divisible by 5 exactly once, the special-case formula
applies: choose a correction exponent `k` with `1 + k * ((n - 1) / 5)`
divisible by 5, and the root is `u^((1 + k * ((n - 1) / 5)) / 5) mod n`.
Multiplying by an element of order 5 produces the other four roots.

### Stage 3: candidate selection

The five candidates are filtered by printability. Only candidate 2 is valid
ASCII:

```
candidate 0: not printable
candidate 1: not printable
candidate 2: printable
candidate 3: not printable
candidate 4: not printable
```

### Solver

`tools/solve_091.py` embeds the parameters, verifies primality and the
5-adic valuation, performs both stages and selects the printable root.

```powershell
python -X utf8 -u tools\solve_091.py
```

### Evidence

Solver output:

```
n probable prime: True
v5(n-1) = 1
candidate 0: not printable
candidate 1: not printable
candidate 2: printable
candidate 3: not printable
candidate 4: not printable
FLAG: HMV{wake_up_its_not_about_e_this_time_the_matrix_has_you_ESAWI26}
```

### Flag

```
HMV{wake_up_its_not_about_e_this_time_the_matrix_has_you_ESAWI26}
```

---

## 📚 Lessons Learned

1. Verify whether the RSA modulus is actually composite; a prime `n` makes
   `phi` public and defeats the usual factorisation assumption.
2. The hint "know yourself" referred to the modulus, not to the plaintext.
3. Composite exponents need per-factor treatment: invert what is invertible
   and enumerate small roots for what is not.
4. A known group order plus a single factor of 5 gives a small, enumerable
   root set.
5. Printability remains the simplest discriminator among five candidates.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools/solve_091.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/091`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/091-RSA-Fifth-Root)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
