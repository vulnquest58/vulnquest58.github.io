---
layout: page
title: "Fck Numbers - HackMyVM Writeup"
subtitle: "/n1lsfr4hm/ is an index of \"users\" linked as index.php?user=N."
permalink: /ctf/writeups/challenges/web/042-fck-numbers/
category: web
challenge_name: "Fck Numbers"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #042 — Fck Numbers
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{fcknumbers}`

`/n1lsfr4hm/` is an index of "users" linked as `index.php?user=N`. The page
lists ids 1, 2, 3, 4, 6, 7, 8, and 9 - id 5 is missing - and the link text
for ids 4 and 9 is `{` and `}` respectively, a wink at the answer being at
the edges rather than the middle. Requesting every listed id (and the
missing 5) returns only the taunt:

```
Hello Where Are Your o_O Super Easy Flag ?
```

Requesting `index.php?user=-1` returns the same listing followed by the
flag `HMV{fcknumbers}`: the id is never validated for range, so a negative
index reaches a branch the positive enumeration cannot.

---

## 📝 Description

Verbatim platform description:

```
http://momo.hackmyvm.eu/n1lsfr4hm/
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Path | `/n1lsfr4hm/` |
| Listing | ids 1, 2, 3, 4, 6, 7, 8, 9 (`user=5` absent) |
| Braces | link text for `user=4` is `{`, for `user=9` is `}` |
| Positive ids | decoy message |
| `user=-1` | full listing + `<br><br><br>HMV{fcknumbers}` |
| Weakness class | unvalidated numeric identifier / improper control of object reference |

The listing is scaffolding: the intended observation is that the index is
an ordered sequence with a hole, so a naive scanner enumerating what the
page shows never probes outside the range. The negative value falls
through the same `user` parameter into a debugging branch that leaks the
flag. The braces in the id-4 and id-9 labels point at "not the middle" -
the flag is at the boundary the author did not filter.

---

## 💡 Solution / Approach

### Solver

`tools/solve_042.py` mirrors the manual process:

1. `GET /n1lsfr4hm/` - parse all `user=(\d+)` ids and display them.
2. `GET index.php?user=5` - show that the "missing" id is also a decoy.
3. `GET index.php?user=-1` - read the flag from the response.
4. Extract the `HMV{...}` token.

Offline, the recorded 2024-02-02 transcript is replayed for each step.

### Output

```
[*] GET           : http://momo.hackmyvm.eu/n1lsfr4hm/
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] user ids      : [1, 2, 3, 4, 6, 7, 8, 9] (5 is absent from the page)
[*] GET user=5    : HTTP 200: 'Hello Where Are Your o_O Super Easy Flag ?'
[*] GET user=-1   : http://momo.hackmyvm.eu/n1lsfr4hm/index.php?user=-1
[!] request failed: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[+] FLAG        : HMV{fcknumbers}
```

### Reliability Notes

- Source-reported from the 2024-02-02 capture; the `user=-1` response body
  contains the complete listing plus the flag, so the mechanism is
  visible, not just the answer.
- The `user=5` probe is kept in the script because it demonstrates that
  the missing id is not the bypass - the negative value is.
- Platform re-verification is impossible: `momo.hackmyvm.eu` refuses TCP/80
  as of 2026-12.

### Flag

```
HMV{fcknumbers}
```

---

## 📚 Lessons Learned

1. Enumerate identifier-driven endpoints with boundary values: `0`, `-1`,
   very large numbers, and the obvious gaps - not just the ids the page
   prints.
2. A hole in a numbered listing is a hint to check what the application
   does with ids it does not render.
3. Validate numeric identifiers server-side; a negative index must not
   fall through to a privileged branch.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02, full listing and
  `user=-1` body with flag)
- Solver: `tools/solve_042.py`
- Publication metadata: release 2022-03-07, 68 solvers (randark capture;
  jameskaois lists release 2022-03-06)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/042`
- Target (retired): `http://momo.hackmyvm.eu/n1lsfr4hm/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/042-Fck-Numbers)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
