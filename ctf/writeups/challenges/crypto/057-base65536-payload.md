---
layout: page
title: "Base65536 Payload - HackMyVM Writeup"
subtitle: "The description contains a short string of CJK and supplementary-plane code points instead of ciphertext."
permalink: /ctf/writeups/challenges/crypto/057-base65536-payload/
category: crypto
challenge_name: "Base65536 Payload"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #057 — Base65536 Payload
- **Category:** Crypto
- **Author:** @mao7un
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{where_have_you_been_rpj7_:)}`

The description contains a short string of CJK and supplementary-plane code
points instead of ciphertext. The string is a Base-65536 encoding: every
code point packs two bytes, and a special trailing block encodes an odd final
byte. Decoding the fourteen code points yields the ASCII sentence
`where_have_you_been_rpj7_:)`, which the description's `Ex: HMV{Flag}` line
tells us to wrap as the flag.

---

## 📝 Description

The page shows one line of opaque Unicode data plus an example of the flag
format:

```
鵷𓁥鑥陨驶𖥟𓍯靟驥鑮𒅲汪潟ᔩ

Ex: HMV{Flag}
```

There is no downloadable attachment; all inputs are in the description.

---

## 🔍 Analysis

### Spotting the encoding

The payload mixes Basic Multilingual Plane CJK ideographs with emoji-era
supplementary-plane characters. That is the signature of Base-65536, a
binary-to-text encoding where each code point represents 16 bits:

- The high byte chooses a contiguous "block" of 256 code points.
- The low byte is the offset inside that block.
- Block starts are deliberately scattered across Unicode so that encoded
  text is compact and does not collide with printable ASCII.

A dedicated block whose start is 5376 (`0x1500`) is reserved for a stream
that ends with a single unpaired byte. With 14 code points, the expected
plaintext length is therefore `2 * 13 + 1 = 27` bytes, which matches a short
English sentence.

### Payload size check

| Quantity | Value |
| --- | --- |
| Code points | 14 |
| Decoded bytes | 27 |
| Encoding | Base-65536 (qntm format) |

---

## 💡 Solution / Approach

### Step 1: decode the code points

For every character, extract the low byte and look up the block start that
was subtracted from the code point. Emit the low byte first, then the high
byte from that block. The final block (`-1`) contributes the low byte only.

```python
low = ord(ch) & 0xFF
high = BLOCK_TO_B2[ord(ch) - low]
if high == -1:
    out.append(low)
else:
    out.extend((low, high))
```

### Step 2: wrap the message

The decoded bytes are plain ASCII:

```
where_have_you_been_rpj7_:)
```

The description's `Ex: HMV{Flag}` line states the wrapper, so the flag is
`HMV{where_have_you_been_rpj7_:)}`.

### Solver

`tools/solve_057.py` vendors the Base-65536 block table from the reference
implementation (MIT licence, https://github.com/qntm/base65536) so it runs
with no third-party packages. It decodes the payload, prints the message and
compares the wrapped flag with the recorded value.

```powershell
python -X utf8 -u tools\solve_057.py
```

### Evidence

Solver output:

```
[*] payload code points : 14
[*] decoded bytes       : 27
[*] decoded message     : where_have_you_been_rpj7_:)
FLAG: HMV{where_have_you_been_rpj7_:)}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{where_have_you_been_rpj7_:)}
```

### Reliability Notes

- The decode is deterministic and the byte count (27) matches the expected
  `2n - 1` shape for an odd-length Base-65536 stream.
- No submit-based verification is possible; the value was matched against the
  authoritative flag record for the challenge.
- The wrapper is taken from the description example, not guessed.

---

## 📚 Lessons Learned

1. A string that is neither ciphertext nor readable text can still be an
   encoding; supplementary-plane code points strongly suggest Base-65536.
2. Base-65536 stores the low byte in the character and the high byte in the
   chosen Unicode block, so decoding is table lookup plus byte assembly.
3. The reserved `-1` block is the tell for an odd-length byte stream; the byte
   count `2n - 1` confirms it before decoding.
4. When the description gives a flag example, use it to settle the wrapper
   instead of inventing one.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools/solve_057.py`
- Authoritative flag record: `[private evidence archive]`
- Reference encoding: qntm Base65536 (MIT), vendored block table

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/057`
- Base65536 reference implementation: `https://github.com/qntm/base65536`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/057-Base65536-Payload)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
