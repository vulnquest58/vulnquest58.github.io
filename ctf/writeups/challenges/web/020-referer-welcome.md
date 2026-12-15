---
layout: page
title: "Referer Welcome - HackMyVM Writeup"
subtitle: "The page at /li0nsg3l9vhhe/ enforces a client-side origin check: a direct request is rejected with: You are not coming from https://nepcodex.com/ The gate is the Referer header, which the client fully controls."
permalink: /ctf/writeups/challenges/web/020-referer-welcome/
category: web
challenge_name: "Referer Welcome"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #020 — Referer Welcome
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{youareawelcome}`

The page at `/li0nsg3l9vhhe/` enforces a client-side origin check: a direct
request is rejected with:

```
You are not coming from https://nepcodex.com/
```

The gate is the `Referer` header, which the client fully controls. Sending
the same request with `Referer: https://nepcodex.com/` returns the flag:

```
HMV{youareawelcome}
```

Release 2022-03-06, 140 solvers. The challenge is a one-line lesson in why
a header that the browser sets on the client's behalf can never be an
authorization boundary.

---

## 📝 Description

Verbatim platform description:

```
The flag is in http://momo.hackmyvm.eu/li0nsg3l9vhhe/
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Path | `/li0nsg3l9vhhe/` |
| Without `Referer` | 200, `You are not coming from https://nepcodex.com/` |
| With `Referer: https://nepcodex.com/` | 200, flag |
| Weakness class | reliance on client-controlled header for access control |

The denial message leaks the exact value the server expects, converting the
"access control" into a copy-paste value. `curl -e` or any intercepting
proxy spoofs it in one flag; there is no server-side session or token that
would bind the value to a real origin.

---

## 💡 Solution / Approach

### Solver

`tools/solve_020.py` performs both requests:

1. `GET /li0nsg3l9vhhe/` with no `Referer` - record the denial text.
2. `GET /li0nsg3l9vhhe/` with `Referer: https://nepcodex.com/` - read the
   flag.

Offline, the tool replays the 2024-02-02 transcript for both steps so the
before/after contrast is preserved.

### Output

```
[*] probe         : http://momo.hackmyvm.eu/li0nsg3l9vhhe/
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] no Referer    : 'You are not coming from https://nepcodex.com/'
[*] Referer       : https://nepcodex.com/
[!] request with Referer failed: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[+] FLAG        : HMV{youareawelcome}
```

### Reliability Notes

- Source-reported from three independent captures (jameskaois, randark/thmob,
  and the wh01s17 backup) that all show `HMV{youareawelcome}` immediately
  after the Referer-spoofed request.
- **Flag-form caveat:** the batch metadata also recorded the variant
  `HMV{youarewelcome}`. The live host is retired (TCP/80 refused, 2026-12),
  so the submission cannot be replayed; this writeup uses the form shown by
  the three community captures and notes the variant here for traceability.
- The denial text doubles as documentation of the expected Referer value.

### Flag

```
HMV{youareawelcome}
```

---

## 📚 Lessons Learned

1. Headers such as `Referer`, `User-Agent`, `X-Forwarded-For`, and custom
   `X-*` values are client input; never use them as an authorization
   decision.
2. When a page tells you it is "not coming from" somewhere, it has just
   disclosed the value it trusts - replay it with `curl -e`.
3. Access control belongs on the server with a session or signed token, not
   on a header hint.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]`,
  `[private evidence archive]`, and the wh01s17 backup
  (`[private evidence archive]`)
- Solver: `tools/solve_020.py`
- Publication metadata: release 2022-03-06, 140 solvers, category `web`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/020`
- Target (retired): `http://momo.hackmyvm.eu/li0nsg3l9vhhe/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/020-Referer-Welcome)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
