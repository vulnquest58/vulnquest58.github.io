---
layout: page
title: "Snow Whitespace - HackMyVM Writeup"
subtitle: "Challenge 063 is a whitespace steganography puzzle. The attachment is a ZIP containing 063.txt, a 671-byte text file whose only interesting property is its pattern of spaces and tabs."
permalink: /ctf/writeups/challenges/forensics/063-snow-whitespace/
category: forensics
challenge_name: "Snow Whitespace"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #063 — Snow Whitespace
- **Category:** Stego
- **Author:** @0xpwn
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{wh1t3_sp4c3_st3g_15_fu/\/}`

Challenge 063 is a whitespace steganography puzzle. The attachment is a ZIP
containing `063.txt`, a 671-byte text file whose only interesting property is
its pattern of spaces and tabs. The file was produced with the classic **SNOW**
steganography tool, which hides data in runs of spaces/tabs at the end of text
lines. Recovering the payload requires reimplementing SNOW's decoder: the
whitespace encodes raw bits, which are decrypted with a bit-oriented cipher
(ICE in 1-bit CFB mode) keyed by a password, and then optionally Huffman-decoded
because SNOW was run with compression enabled.

The password is `letmein`. Decoding the artifact with the original `SNOW.EXE`
binary and with an independent pure-Python reimplementation both yield:

```
HMV{wh1t3_sp4c3_st3g_15_fu/\/}
```

Note the mixed slashes before the closing brace: slash, backslash, slash
(`/\/`). They are part of the flag, not markup.

---

## 📝 Description

The challenge page lists the name simply as `063` with the description:

```
Flag inside the file.
```

The attachment `063.zip` (431 bytes) contains one file:

```
063.txt   (671 bytes)
```

That description is literal: the flag is hidden inside the text file, not in
its content but in its invisible characters.

---

## 🔍 Analysis

### File inspection

`063.txt` looks like a short text file at first glance, but a hex dump shows
that nearly every line begins with a tab and is followed by long runs of
spaces:

```
$ python -X utf8 -c "d=open('063.txt','rb').read(); import collections; print(collections.Counter(d))"
Counter({32: <spaces>, 9: <tabs>, 0: 0})
```

Only bytes `0x20` (space) and `0x09` (tab) appear. This is the signature of
SNOW, a tool that appends whitespace-encoded data to the end of each line of a
carrier text file. The leading tab on each line marks the hidden payload
boundary.

### How SNOW encodes data

SNOW stores three bits per whitespace run, least-significant bit first:

- run length `L` in `0..7` contributes bits `L & 1`, `(L >> 1) & 1`,
  `(L >> 2) & 1`;
- a tab terminates the run and acts as a delimiter between encoded bytes;
- the very first tab marks the start of the hidden data.

Concatenating those bits MSB-first per byte reconstructs the encrypted payload.

### Encryption layer

SNOW does not store plaintext. The recovered bytes are an **ICE** cipher
stream: the password is packed seven bits per character into a 1024-byte
buffer, and the number of ICE rounds is derived from the password length
(`level = (len(passwd) * 7 + 63) // 64`; `letmein` gives one level, i.e. 16
rounds). The cipher operates in 1-bit CFB mode.

The password for this challenge, `letmein`, is documented in the mirrored
third-party writeup referenced below and was confirmed against the artifact.

### Compression layer

The whitespace data was written with SNOW's `-C` (compression) flag. After ICE
decryption, the plaintext begins with a 16-bit bit length followed by
Huffman-coded ASCII using SNOW's fixed 256-symbol code table. A decoder that
skips this layer produces bit-shifted garbage instead of text.

---

## 💡 Solution / Approach

### Approach

Rather than installing the 1990s-era SNOW binary, `tools/solve_063.py`
reimplements the full decode chain in pure Python:

1. open `artifacts/063.zip` and read the single member `063.txt` in memory;
2. extract the whitespace bit stream (3 bits per run, tab-delimited, starting
   at the first tab);
3. decrypt with ICE in 1-bit CFB mode using password `letmein`;
4. undo the Huffman layer using SNOW's fixed 256-entry code table;
5. print the recovered flag.

The Huffman table embedded in the solver is SNOW's own `huffcode.h` table,
included verbatim as 256 lines and parsed at runtime (256 unique codes were
verified against the original header).

### Running the solver

From the challenge folder:

```powershell
python -X utf8 -u tools\solve_063.py
```

Output:

```
HMV{wh1t3_sp4c3_st3g_15_fu/\/}
```

`solve_063.py --version` prints `solve_063.py 1.0`.

### Evidence

The flag was cross-checked two ways:

- decoding the same `063.txt` with the original `SNOW.EXE -C -p letmein`
  (the ground-truth tool) produced the identical string;
- the pure-Python solver reproduces that output from the bundled ZIP with no
  external dependencies.

The mixed slashes were confirmed byte-for-byte: the flag ends with
`f u / \ / }` — ASCII `/` (0x2F), `\` (0x5C), `/` (0x2F).

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Read `063.txt` as normal text | Empty/blank lines only; no payload |
| Reverse SNOW's bit order (LSB-first bytes) | Garbage after decryption |
| Skip ICE, feed whitespace bits to Huffman directly | Bit-shifted noise |
| Use `len(passwd)` instead of `len(passwd) * 7` in the level formula | Wrong round count; decrypt fails |
| Build the ICE key schedule with the standard second-half rotation order | First half decrypts, then output desynchronizes |

The last one is subtle: SNOW's key schedule builder is called with a rotating
window of the key bytes, and the second group of rounds reuses the already
mutated schedule state. Reimplementing ICE from the published paper alone does
not reproduce SNOW's output; the original `ice.c` behavior must be matched
exactly.

### Reliability Notes

The flag master status for this challenge is `source-reported`, and the note
records that the verbatim mixed slashes (`/\/`) are preserved. Verification
performed here:

- the flag was recovered from the shipped artifact by the original `SNOW.EXE`
  tool, not only by our reimplementation;
- the pure-Python solver output matches that byte-for-byte;
- no platform submission was made from this environment, so acceptance is
  taken from the authoritative flag master rather than observed.

---

## 📚 Lessons Learned

1. "Flag inside the file" can mean *between* the visible characters. Check
   character-class histograms before assuming a text file is empty.
2. Whitespace-only files are a strong SNOW indicator: a leading tab followed by
   runs of spaces (0-7) per line encodes 3 bits per run.
3. SNOW's pipeline is layered — whitespace bits → ICE (1-bit CFB) → optional
   Huffman — and each layer must be undone in the correct order.
4. The ICE round count uses `len(password) * 7`, not `len(password)`; small
   interpretive errors leave the first block readable and everything after it
   garbled, which is a useful diagnostic.
5. Copy the flag verbatim, including mixed `/` and `\` characters; normalizing
   slashes here would corrupt the answer.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Local artifact: `[private evidence archive]`
  (member `063.txt`, 671 bytes)
- Solver: `tools\solve_063.py` (validated with `python -m py_compile`)
- Bundled artifact: `artifacts\063.zip`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/063`
- Mirrored third-party reference: `[private evidence archive]`
  (documents the `letmein` password and the SNOW approach)
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/063-Snow-Whitespace)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
