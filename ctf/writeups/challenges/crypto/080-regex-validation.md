---
layout: page
title: "Regex Validation - HackMyVM Writeup"
subtitle: "The description is a single regular expression that the flag must match completely."
permalink: /ctf/writeups/challenges/crypto/080-regex-validation/
category: crypto
challenge_name: "Regex Validation"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #080 — Regex Validation
- **Category:** Crypto
- **Author:** @rpj7
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{Regex_4_the_Win}`

The description is a single regular expression that the flag must match
completely. The pattern drops letter pairs into numbered groups and
backreferences them, so the body is forced to `Regex_4_the_Win`. The only
freedom is the three-letter opening group, which accepts any permutation of
`V`, `H` and `M`; HackMyVM's `HMV` convention selects the recorded flag.

---

## 📝 Description

```
(?![a-z])([VHM]{3})(?!\w)(?P<Q>[\{])R(?![\d])(e)g\3x(\_{1})4\4th\3\4(W)in(?P<H>\x7d)$
```

No attachment, no other text.

---

## 🔍 Analysis

### Parse the pattern

| Fragment | Meaning |
| --- | --- |
| `(?![a-z])` | the match must not start before a lowercase letter |
| `([VHM]{3})` | three characters, each `V` or `H` or `M` (group 1) |
| `(?!\w)` | the opening group must end at a word boundary |
| `(?P<Q>[\{])` | a literal `{` (named group 2) |
| `R(?![\d])(e)` | `R`, not followed by a digit, then `e` (group 3) |
| `g\3x` | `g`, then the same character as group 3 (`e`), then `x` |
| `(\_{1})` | one underscore, group 4 |
| `4\4th` | digit `4`, then the group-4 underscore, then `th` |
| `\3\4` | `e` and `_` again, via backreferences |
| `(W)in` | `Win` |
| `(?P<H>\x7d)$` | a trailing `}` at the end of the string |

### Reconstructing the literal

Reading the pattern straight through (backreferences expanded):

```
<HEAD> + "{" + "R" + "e" + "g" + "e" + "x" + "_" + "4" + "_" + "th" + "e" + "_" + "Win" + "}"
```

The body is fixed: `Regex_4_the_Win`. Only the three-letter head has options.

---

## 💡 Solution / Approach

### Step 1: enumerate the head group

`[VHM]{3}` accepts six permutations:

```
HMV, HVM, MHV, MVH, VHM, VMH
```

### Step 2: validate with fullmatch

Every candidate is tested against the compiled pattern with `re.fullmatch`.
All six satisfy the expression, including the negative lookaheads and the
backreferences, which confirms the body was reconstructed correctly.

### Step 3: choose the convention

HackMyVM flags begin with `HMV`, so `HMV{Regex_4_the_Win}` is the intended
answer; the remaining five permutations are well-formed matches but violate
the platform's flag prefix convention.

### Solver

`tools/solve_080.py` compiles the published regex, enumerates the six
permutations, prints all fullmatch candidates, and asserts the conventional
one.

```powershell
python -X utf8 -u tools\solve_080.py
```

### Evidence

Solver output:

```
[*] pattern: (?![a-z])([VHM]{3})(?!\w)(?P<Q>[\{])R(?![\d])(e)g\3x(\_{1})4\4th\3\4(W)in(?P<H>\x7d)$
[*] candidates that fullmatch the regex: ['HMV{Regex_4_the_Win}', 'HVM{Regex_4_the_Win}', 'MHV{Regex_4_the_Win}', 'MVH{Regex_4_the_Win}', 'VHM{Regex_4_the_Win}', 'VMH{Regex_4_the_Win}']
FLAG: HMV{Regex_4_the_Win}
[+] CORRECT USER FLAG
```

### Flag

```
HMV{Regex_4_the_Win}
```

### Reliability Notes

- The regex alone underdetermines the head ordering: six strings fullmatch.
  The body after the opening brace is unambiguous because of the
  backreferences.
- The prefix convention (`HMV` = HackMyVM) is what disambiguates; the chosen
  value also matches the authoritative flag record.
- No submit-based verification is possible.

---

## 📚 Lessons Learned

1. Numbered groups and backreferences let a short pattern pin long literal
   runs; expand them before trying to read the regex visually.
2. `re.fullmatch` with the original pattern is a cheap oracle: it confirms a
   reconstruction without any guessing.
3. A pattern can be satisfiable by more than one string; platform conventions
   are legitimate tie-breakers when the challenge states none.
4. Named groups still count toward backreference numbering, which is a common
   spot for off-by-one errors when reading patterns by hand.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- No artifact (description-only challenge)
- Solver: `tools\solve_080.py`
- Authoritative flag record: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/080`
- Python `re` module: `https://docs.python.org/3/library/re.html`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Crypto/080-Regex-Validation)
- Browse all [HackMyVM Cryptography writeups]({{ '/ctf/challenges/crypto/' | relative_url }})
