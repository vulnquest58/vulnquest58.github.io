---
layout: page
title: "XOR Cat - HackMyVM Writeup"
subtitle: "Challenge 074 combines a binary hint with RGB LSB steganography."
permalink: /ctf/writeups/challenges/forensics/074-cat-xor/
category: forensics
challenge_name: "XOR Cat"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #074 — XOR Cat
- **Category:** Stego
- **Author:** @tao
- **Difficulty:** Not rated by the platform
- **Flag:** `hmv{you_make_it!}`

Challenge 074 combines a binary hint with RGB LSB steganography. The hint file
contains 136 ASCII `0` and `1` characters; interpreting them as an MSB-first bit
stream produces the 17-byte key:

```
\x00do_you_like_xor?
```

The image stores a payload in bit plane 0 of the interleaved RGB stream
(row-major, MSB-first). XORing that stream with the repeated hint bits yields the
flag at bit offset 0:

```
hmv{you_make_it!}
```

---

## 📝 Description

> Find the flag. Format: hmv{}

Attachment: `074.zip` containing:

- `074.png` - 2882 x 3840 RGB image of a cat.
- `074.txt` - 137-byte text file containing 136 binary digits plus a newline.

Triage:

- No PNG metadata or appended data.
- No visible text in the image.
- The hint is not a word list or a password: it is a bit string whose decoded
  bytes form the XOR key.

---

## 🔍 Analysis

### Decoding the hint

`074.txt` contains:

```
0000000001100100011011110101111101111001011011110111010101011111011011000110100101101011011001010101111101111000011011110111001000111111
```

Reading each character as a bit and packing MSB-first gives:

```python
raw = open("074.txt", "rb").read().strip()
bits = np.frombuffer(raw, dtype=np.uint8) - ord("0")
key = np.packbits(bits, bitorder="big").tobytes()
# b"\x00do_you_like_xor?"
```

The leading NUL byte is intentional and part of the 136-bit key.

### Locating the payload

The payload is in the least-significant bit of the interleaved RGB stream:

```
bitstream = (pixels & 1).ravel(order="C")
plaintext_bits = bitstream XOR tile(key_bits)
```

Packing the plaintext bits MSB-first places the flag at byte 0. No offset or
bit-plane permutation is required.

---

## 💡 Solution / Approach

### Solver

```python
import numpy as np
from PIL import Image

image = np.asarray(Image.open("074.png").convert("RGB"))
stream = (image & 1).astype(np.uint8).ravel(order="C")

raw = open("074.txt", "rb").read().strip()
hint_bits = np.frombuffer(raw, dtype=np.uint8) - ord("0")
key = np.packbits(hint_bits, bitorder="big").tobytes()

key_bits = np.unpackbits(np.frombuffer(key, dtype=np.uint8), bitorder="big")
keystream = np.tile(key_bits, (stream.size // key_bits.size) + 2)[: stream.size]

plain = np.packbits(stream ^ keystream, bitorder="big").tobytes()
print(plain[: plain.index(b"}") + 1].decode())
```

### Output

```
key : b'\x00do_you_like_xor?'
flag: hmv{you_make_it!}
```

### Flag

```
hmv{you_make_it!}
```

Submission response: `[+] CORRECT USER FLAG`.

---

## 📚 Lessons Learned

1. A "binary text" hint can be the literal bit stream of a XOR key. Decode the
   hint before treating it as a password.
2. A leading NUL byte matters; stripping it shifts every subsequent key bit and
   destroys the plaintext.
3. Interleaved-channel LSB is the default for this author. When a key is known,
   test RGB interleaving before per-channel planar layouts.
4. Flags containing `!` should be submitted from a file to avoid shell history
   expansion and quoting issues.

---

## 🧾 Evidence

- Solver: `[private evidence archive]`
- Winning extraction: `[private evidence archive]`
- Accepted submission: `[private evidence archive]`
- Accepted flag file: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/074`
- Download: `https://downloads.hackmyvm.eu/challenges/074.zip`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/074-Cat-XOR)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
