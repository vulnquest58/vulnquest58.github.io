---
layout: page
title: "Base64 Ternary Zip - HackMyVM Writeup"
subtitle: "The hint \"Too many bases.\" is literal. The attachment is a base64 text file whose decoded bytes are a nested ZIP; the inner member holds a binary string of ASCII 0/1 characters."
permalink: /ctf/writeups/challenges/crypto/061-base64-ternary-zip/
category: crypto
challenge_name: "Base64 Ternary Zip"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #061 — Base64 Ternary Zip
- **Category:** Crypto
- **Author:** @kerszi
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{RPJ7_1_H0P3_Y0U_Cr4CK3D_17}`

The hint "Too many bases." is literal. The attachment is a base64 text file
whose decoded bytes are a nested ZIP; the inner member holds a binary string
of ASCII `0`/`1` characters. Joining those bits into bytes spells a sequence
of base-3 numbers separated by the letter `t`, and converting every group with
`int(group, 3)` recovers the flag one character at a time.

---

## 📝 Description

```
hint: Too many bases.
```

The archive contains `061.txt`. Its content is a single line of base64
without any other context.

---

## 🔍 Analysis

### Layer inventory

| Layer | Operation | Evidence |
| --- | --- | --- |
| 1 | base64 text | 430 characters, standard alphabet and padding |
| 2 | ZIP archive | decoded bytes start with `PK\x03\x04` |
| 3 | binary text | member `-` contains 1336 ASCII `0`/`1` characters |
| 4 | base-3 numerals | joined bits form digits `0`–`2` separated by `t` |

The decoded ZIP is only 316 bytes, so it is clearly a carrier for a small
payload rather than an actual file archive. The single member is named `-`,
which is unusual for a filesystem but perfectly valid inside a ZIP.

---

## 💡 Solution / Approach

### Step 1: peel the base64

Reading `061.txt` and applying standard base64 decoding produces a byte string
whose first two bytes are `PK`, a nested ZIP in memory.

```python
blob = base64.b64decode(hint)          # 316 bytes, starts with b"PK"
```

### Step 2: open the nested ZIP

The zip contains a member named `-`:

```
[*] nested zip members: ['-']
```

### Step 3: bits to bytes

The member is 1336 characters of `0`/`1`; 1336 is divisible by 8, so every
eight bits form one byte:

```
2200t2212t10012t11120t10001t2222t...
```

The resulting text contains only `0`, `1`, `2` and the separator `t`.

### Step 4: base-3 characters

Splitting on `t` gives 31 groups. Each group is a base-3 number; converting
with `int(group, 3)` and mapping to `chr()` yields the flag:

```python
flag = "".join(chr(int(part, 3)) for part in text.split("t") if part)
```

The flag is 31 characters, matching the 31 groups.

### Solver

`tools/solve_061.py` performs the four layers in memory and asserts the exact
flag.

```powershell
python -X utf8 -u tools\solve_061.py
```

### Evidence

Solver output:

```
[*] 061.txt: 430 base64 characters
[*] base64 decode -> 316 bytes, magic b'PK'
[*] nested zip members: ['-']
[*] bit stream: 1336 bits (167 bytes)
[*] 8-bit groups -> 2200t2212t10012t11120t10001t2222t2202t2001t10112t...
[*] base-3 groups: 31
FLAG: HMV{RPJ7_1_H0P3_Y0U_Cr4CK3D_17}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{RPJ7_1_H0P3_Y0U_Cr4CK3D_17}
```

### Reliability Notes

- The chain is fully deterministic: base64 → ZIP → bits → ternary string.
- The bit stream length (1336) is an exact multiple of 8, so no padding
  decision is needed.
- The member name `-` is treated as data, not as a path.
- No submit-based verification is possible; the value was matched against the
  authoritative flag record.

---

## 📚 Lessons Learned

1. Challenge hints often describe the exact stack of encodings; "too many
   bases" points at base64, base 2, and base 3 in one chain.
2. Always verify decoded data with magic bytes instead of trusting the file
   extension.
3. ZIP members can have arbitrary names, including a single dash; enumerate
   before reading.
4. A byte count that divides evenly by 8 is itself evidence that the intended
   layer is 8-bit grouping.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Artifact: `artifacts\061.zip` (`061.txt`)
- Solver: `tools\solve_061.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/061`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/061-Base64-Ternary-Zip)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
