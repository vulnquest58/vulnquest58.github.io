---
layout: page
title: "Blue Letters CAP - HackMyVM Writeup"
subtitle: "Challenge 055 embeds its whole puzzle in the description: a ciphertext line and a key line K: wtf."
permalink: /ctf/writeups/challenges/osint/055-blue-letters-cap/
category: osint
challenge_name: "Blue Letters CAP"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #055 — Blue Letters CAP
- **Category:** OSINT
- **Author:** @0xH3rshel
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{CAP}`

Challenge 055 embeds its whole puzzle in the description: a ciphertext line and
a key line `K: wtf`. The classic CyberChef XOR recipe parses the key as hex,
where only `f` is a valid digit, so the effective key is a single byte `0x0f`.
XOR-decrypting the ciphertext yields
`BLUE LETTERS!8°04'06.0"S 34°52'29.0"W` - a message plus a pair of coordinates
on the coast of Recife, Brazil. Street imagery at that point shows large blue
lettering that spells **CAP**, which is the flag.

---

## 📝 Description

The challenge page states:

```
MCZJ/CJ[[J].7¿?;(?9!?-/<;¿:=(=6!?-X
K: wtf
```

There is no attachment.

The page's current rendering has lost the backslash escapes that appeared in
the original solve-era text (the ciphertext was published with `\.` and `\/`
sequences that markdown consumed). The solver embeds the solve-era byte string
so the decryption remains reproducible; see Reliability Notes.

---

## 🔍 Analysis

### 1. Recognising the cipher

The operation is XOR and the key is literally labelled `K: wtf`. In CyberChef,
the "XOR" operation takes the key as hex by default; parsing `wtf` as hex
consumes only the leading `f`, because `w` and `t` are not hex digits. That
leaves a single byte:

```
0x0f
```

### 2. Decrypting

Applying a repeating single-byte XOR with `0x0f` to the ciphertext produces a
readable Latin-1 string:

```
BLUE LETTERS!8°04'06.0"S 34°52'29.0"W
```

The text has two parts: a hint ("BLUE LETTERS") and a DMS coordinate pair.

### 3. Converting the coordinates

The DMS values convert to decimal degrees:

```
lat = -(8 + 4/60 + 6.0/3600)   = -8.068333   (S)
lon = -(34 + 52/60 + 29.0/3600) = -34.874722 (W)
```

The point sits on the waterfront of **São José, Recife - Pernambuco, Brazil**
(Plus Code `W4JG+M46`).

### 4. Finding the letters

Panoramic street imagery at that location shows a large blue graffiti piece on
the seawall. The letters are **CAP**. This is the answer the challenge expects,
and it matches the "BLUE LETTERS" hint in the plaintext.

### 5. Building the flag

```
HMV{CAP}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_055.py` is stdlib-only. It XORs the embedded solve-era ciphertext
with `0x0f`, prints the plaintext, converts the DMS coordinates to decimal,
names the location, and prints the flag. No artifact is needed - the challenge
is description-only.

```powershell
python tools\solve_055.py
```

### Output

```
[*] challenge   : 055 (OSINT description cipher + geolocation)
[*] cipher      : CyberChef XOR, key 'wtf' parsed as hex
[*] key bytes   : 0f (only 'f' is a valid hex digit, padded to one byte)
[*] plaintext   : BLUE LETTERS!8°04'06.0"S 34°52'29.0"W
[*] coordinates : -8.068333, -34.874722
[*] location    : Sao Jose, Recife - Pernambuco, Brazil
                  Plus Code W4JG+M46; street view shows large blue
                  graffiti spelling CAP
[*] source note : the live description was edited after the solve and
                  no longer carries the backslashes used by the
                  published cipher; the solve-era value is embedded
[+] FLAG        : HMV{CAP}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
decryption is deterministic once the key-handling quirk is understood, and the
resulting coordinates resolve to a single waterfront location whose imagery
shows the letters. The live challenge description drifted after the solve: the
current text is 35 characters with no backslashes, while the published
ciphertext had 37 characters including `\.` and `\/` escapes. The solver embeds
the solve-era value and documents the drift rather than silently normalising.

### Flag

```
HMV{CAP}
```

---

## 📚 Lessons Learned

- "Key: <word>" plus a binary-looking blob almost always means XOR; check
  whether the tool is parsing the key as hex, UTF-8, or base64.
- A one-character accidental hex prefix (`f` in `wtf`) is not a dead end - it
  is the key. Verify by decrypting and looking for readable structure.
- Coordinates with degree symbols survive Latin-1 fine; decode bytes as
  latin-1 rather than UTF-8 to avoid mojibake that hides the numbers.
- Descriptions are mutable. Snapshot the text at solve time and record drift
  when a solver depends on it.

---

## 🧾 Evidence

- Solver: `tools/solve_055.py`
- Raw challenge page: `[private evidence archive]`
- Solve-era ciphertext and analysis scripts:
  `[private evidence archive]`, `osint_055_try.py` ..
  `osint_055_try4.py`
- CyberChef recipe screenshot: `[private evidence archive]`
- Blue graffiti screenshot: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/055`
- Map at the coordinates: `https://maps.google.com/?q=-8.068333,-34.874722`
- CyberChef: `https://gchq.github.io/CyberChef/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/055-Blue-Letters-CAP)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
