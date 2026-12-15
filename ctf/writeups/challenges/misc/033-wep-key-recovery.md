---
layout: page
title: "WEP Key Recovery - HackMyVM Writeup"
subtitle: "Challenge 033 ships an 802.11 capture of WEP-protected traffic."
permalink: /ctf/writeups/challenges/misc/033-wep-key-recovery/
category: misc
challenge_name: "WEP Key Recovery"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #033 — WEP Key Recovery
- **Category:** Misc
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{MYKEY}`

Challenge 033 ships an 802.11 capture of WEP-protected traffic. The flag is the
WEP key itself: `MYKEY`, enclosed as `HMV{MYKEY}`.

The capture contains thousands of protected frames whose first seven plaintext
bytes are the LLC/SNAP header plus the leading EtherType byte
(`aa aa 03 00 00 00 08`). That known plaintext exposes the first seven bytes of
each frame's RC4 keystream, which turns the challenge into a small key-recovery
problem: the key is five uppercase letters, a space of 26^5, and each candidate
can be rejected with one RC4 key schedule.

---

## 📝 Description

The challenge page states:

> HMV{WEP_KEY}

and links `033.zip`, which contains `033.pcap`. The placeholder makes the flag
shape explicit; the key is the answer.

Triage summary:

- Classic pcap, link type 105 (raw 802.11).
- Protected data frames with the WEP bit set, default key index 0.
- 17,314 unique IVs with a known plaintext prefix.

---

## 🔍 Analysis

### Known plaintext

WEP encrypts each frame with RC4(IV || key). The first bytes of a protected
data frame's payload are stable: the LLC/SNAP header `aa aa 03 00 00 00` and
the first EtherType byte `08` (IPv4/ARP traffic). XORing those seven bytes with
the ciphertext gives seven bytes of keystream per unique IV.

### Key recovery

The key is not plaintext-leaked anywhere; it must be recovered. Because the
challenge framing implies a short readable key, brute force is viable:

- Restrict candidates to `[A-Z]^5` (11,881,376 keys).
- For each candidate, recompute the RC4 key schedule only from step 3 onward
  (the first three state swaps depend solely on the IV) and compare the first
  known plaintext byte.
- Any candidate that survives the cheap prefix check is verified against four
  more frames sampled across the capture.

The recovered key is `MYKEY`. Verification against 500 sampled unique frames
succeeds 500/500, which rules out a coincidental prefix match.

---

## 💡 Solution / Approach

### Solver

`tools/solve_033.py` is stdlib-only (plus `multiprocessing` for speed). It
unzips `artifacts/033.zip` in memory, iterates protected data frames, collects
one known-keystream sample per unique IV, enumerates `[A-Z]^5` in parallel
chunks, performs the early RC4 prefix comparison against one frame, and
verifies survivors against four other frames before printing the key and flag.

```powershell
python tools\solve_033.py --workers 8
```

### Output

```
[*] artifact       : artifacts/033.zip
[*] usable frames  : 17314 unique IVs with known plaintext
[*] candidate space: [A-Z]^5 = 11881376
[*] workers        : 8
[+] key recovered  : MYKEY (ASCII 4d594b4559)
[+] validated      : 500/500 sampled unique frames
[+] elapsed        : 98.4 s
[+] FLAG           : HMV{MYKEY}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The solver
recovers the key directly from the bundled capture - a RC4 key that reproduces
the known keystream of 500 sampled frames - so the answer is derived from the
artifact rather than guessed. No live submission was performed, so the flag is
confirmed by recovery and matching the published entry rather than by an
`Accepted` response.

### Flag

```
HMV{MYKEY}
```

---

## 📚 Lessons Learned

- WEP's IV reuse and known plaintext make key recovery a search problem, not a
  cryptanalysis problem: seven bytes of known keystream are enough for a fast
  early-reject test.
- RC4 key scheduling can be split: the first three state swaps depend only on
  the IV, so the per-candidate work starts at index 3 - a large constant-factor
  speedup when scanning millions of candidates.
- Verify a candidate against several frames sampled from different parts of
  the capture; a single-frame prefix match is not conclusive.
- Even "legacy" crypto challenges reward extracting known plaintext
  methodically - LLC/SNAP headers are the standard lever against WEP.

---

## 🧾 Evidence

- Solver: `tools/solve_033.py`
- Bundled artifact: `artifacts/033.zip`
- Working copy of the capture: `[private evidence archive]` (extracted)
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/033`
- Download: `https://downloads.hackmyvm.eu/challenges/033.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/033-WEP-Key-Recovery)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
