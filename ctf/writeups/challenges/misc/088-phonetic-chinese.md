---
layout: page
title: "Phonetic Chinese - HackMyVM Writeup"
subtitle: "Challenge 088 has no artifact; the entire challenge is a Chinese-character description that phonetically spells an English flag."
permalink: /ctf/writeups/challenges/misc/088-phonetic-chinese/
category: misc
challenge_name: "Phonetic Chinese"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #088 — Phonetic Chinese
- **Category:** Misc
- **Author:** @tao
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{I_like_Chinese}`

Challenge 088 has no artifact; the entire challenge is a Chinese-character
description that phonetically spells an English flag. Reading the characters
aloud in pinyin reproduces "HMV{I like Chinese}". The candidate flag below is
reasoned from sound alone, so casing and separator conventions are covered
with explicit alternatives.

---

## 📝 Description

The description is:

```
矮吃矮慕微{啊爱拉艾壳插艾尼斯}
```

---

## 🔍 Analysis

### Sounding it out

The string is not a meaningful Chinese sentence; the characters are chosen for
their pronunciation (pinyin), approximating English syllables:

| Characters | Pinyin | English |
| --- | --- | --- |
| 矮吃 | ai chi | H |
| 矮慕 | ai mu | M |
| 微 | wei | V |
| 啊爱 | a ai | I |
| 拉艾壳 | la ai ke | like |
| 插艾尼斯 | cha ai ni si | Chinese |

The three opening groups spell out the wrapper prefix `HMV`, and the braced
phrase reads "I like Chinese". Substituting the conventional wrapper gives:

```
HMV{I_like_Chinese}
```

### Uncertainty and alternatives

Because this is a phonetic puzzle with no artifact, the exact casing and word
separators cannot be verified from the description alone. The likely variants
are:

- `HMV{I_like_Chinese}` (snake_case, title-cased words)
- `HMV{I_Like_Chinese}`
- `HMV{ILikeChinese}`
- `HMV{IlikeChinese}`

The published flag master records the first as the candidate, and it is the
reading used in this writeup. HackMyVM wrappers are conventionally
case-insensitive, but no live submission was performed to confirm which
variant the platform accepts.

---

## 💡 Solution / Approach

### Solver

`tools/solve_088.py` is stdlib-only. It stores the description, the
character-to-pinyin-to-English mapping, and the ranked alternatives, then
prints the transliteration table and the reasoned candidate flag.

```powershell
python tools\solve_088.py
```

### Output

```
[*] description : 矮吃矮慕微{啊爱拉艾壳插艾尼斯}
[*] transliteration:
    矮吃     ai chi       -> H
    矮慕     ai mu        -> M
    微      wei          -> V
    {
    啊爱       a ai           -> I
    拉艾壳      la ai ke       -> like
    插艾尼斯     cha ai ni si   -> Chinese
    }
[*] note        : reasoned candidate; casing and wrapper were not
                  confirmed against the platform.
[*] alternatives: HMV{I_Like_Chinese}, HMV{ILikeChinese}, HMV{IlikeChinese}
[+] FLAG        : HMV{I_like_Chinese}
```

### Reliability Notes

This flag is recorded as `candidate` in the local flag master. It is a
reasoned phonetic reading, not an artifact-derived value: the challenge ships
no file and the description provides no casing or separator hint. The
transliteration is unambiguous at the word level ("I like Chinese"), but the
final formatting could differ. Alternatives are listed above; no live
submission was performed, so this entry should be treated as the best
supported reading rather than a confirmed string.

### Flag

```
HMV{I_like_Chinese}
```

---

## 📚 Lessons Learned

- Phonetic puzzles use characters as syllables, not as words - translate by
  sound, not by dictionary meaning.
- Description-only challenges require stating inference confidence and
  alternative readings instead of presenting a guess as fact.
- Pinyin transliteration is lossy for English: syllables like "la ai ke" only
  approximate "like", so word boundaries must be inferred.
- When the wrapper is spelled phonetically too (`矮吃矮慕微` -> HMV), recognize
  the pattern before attempting a sentence translation.

---

## 🧾 Evidence

- Solver: `tools/solve_088.py`
- Raw challenge page: `[private evidence archive]`
- Flag master entry: `[private evidence archive]` (status
  `candidate`, description preserved with the CJK characters)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/088`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/088-Phonetic-Chinese)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
