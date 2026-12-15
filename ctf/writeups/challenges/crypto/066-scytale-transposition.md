---
layout: page
title: "Scytale Transposition - HackMyVM Writeup"
subtitle: "The description is one base64 blob. Once decoded, the Chinese paragraph is actually a hexadecimal payload written with Chinese numeral characters and accented Latin letters: each whitespace-delimited group encodes one byte."
permalink: /ctf/writeups/challenges/crypto/066-scytale-transposition/
category: crypto
challenge_name: "Scytale Transposition"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #066 — Scytale Transposition
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Special_greetings_to_my_dear_Chinese_friends}`

The description is one base64 blob. Once decoded, the Chinese paragraph is
actually a hexadecimal payload written with Chinese numeral characters and
accented Latin letters: each whitespace-delimited group encodes one byte.
The recovered bytes spell a 49-character ciphertext, which is a scytale
columnar transposition with seven columns. Re-encrypting the plaintext with
the same width reproduces the ciphertext exactly, proving the recovery.

---

## 📝 Description

The page body is a single base64 string. Decoding it yields a short Chinese
paragraph that appears to be a friendly message but is structured as
whitespace-separated tokens.

There is no attachment and no stated flag format; the plaintext itself is the
flag.

---

## 🔍 Analysis

### The wordplay

Two character classes carry the data:

| Glyph class | Meaning |
| --- | --- |
| Chinese numerals 零–九 | decimal digit 0–9 |
| Latin letters with diacritics (`á`, `ë`, ...) | hexadecimal nibble a–f |

Stripping the diacritic with Unicode NFD normalisation reveals the base
letter, which is the hex digit. Groups of two glyphs form one byte (high
nibble, low nibble); isolated tokens contribute a single nibble.

### Payload size

| Quantity | Value |
| --- | --- |
| Recovered hex groups | 49 |
| Ciphertext length | 49 characters |

---

## 💡 Solution / Approach

### Step 1: base64-decode the description

Standard base64 decoding yields the Chinese text. No key or password is
involved.

### Step 2: reduce glyphs to nibbles

For every token, map each glyph to its value and concatenate the nibbles,
padding an odd token with a leading zero nibble. Packing every two nibbles
gives 49 bytes.

### Step 3: read the ciphertext

```
Hce_dirMieteniVatoaee{li_rsnS_nm_edpggyC_sers_hf}
```

The shape is clearly a transposition of a flag: the braces, underscores and
`HMV` letters are all present but scattered.

### Step 4: undo the scytale

A scytale writes the plaintext into a grid of width `w` and reads the columns
in order. For `w = 7` and a 49-character text the grid is exactly 7x7, so the
ciphertext splits into seven equal column slices. Reading the grid across rows
recovers:

```
HMV{Special_greetings_to_my_dear_Chinese_friends}
```

Applying the encryption again to the plaintext (`''.join(plain[i::7])`)
returns the original ciphertext byte for byte, which confirms both the
algorithm and the width. A rail fence was also tried and produced garbage.

### Solver

`tools/solve_066.py` embeds the base64 description, performs the glyph
mapping, the scytale decryption, and the re-encryption check.

```powershell
python -X utf8 -u tools\solve_066.py
```

### Evidence

Solver output:

```
[*] hex groups parsed: 49
[*] ciphertext (49 chars): 'Hce_dirMieteniVatoaee{li_rsnS_nm_edpggyC_sers_hf}'
[*] scytale decrypt (width=7): 'HMV{Special_greetings_to_my_dear_Chinese_friends}'
[*] re-encrypting the plaintext reproduces the ciphertext
FLAG: HMV{Special_greetings_to_my_dear_Chinese_friends}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{Special_greetings_to_my_dear_Chinese_friends}
```

### Reliability Notes

- The plaintext is not accepted on shape alone: re-encrypting it with the same
  scytale width reproduces the recovered ciphertext exactly.
- The width was confirmed against the block structure (49 = 7x7); nearby
  widths produce non-printable or nonsensical intermediate text.
- No submit-based verification is possible; the value was matched against the
  authoritative flag record.

---

## 📚 Lessons Learned

1. Unicode presentation is data: diacritics and numeral characters can both
   hide nibbles.
2. Normalising with NFD before comparing glyphs recovers the underlying Latin
   base letters reliably.
3. A 49-character ciphertext that is a permutation of flag alphabet
   characters points at a columnar transposition, not a substitution.
4. Always validate a transposition by re-encrypting; a matching round-trip
   removes the guesswork.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools\solve_066.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/066`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/066-Scytale-Transposition)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
