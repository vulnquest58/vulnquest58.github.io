---
layout: page
title: "Fast Redirect - HackMyVM Writeup"
subtitle: "Requesting /XXXll3ng324 answers with a 301 that only appends the trailing slash."
permalink: /ctf/writeups/challenges/web/024-fast-redirect/
category: web
challenge_name: "Fast Redirect"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #024 — Fast Redirect
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{fastredirect}`

Requesting `/XXXll3ng324` answers with a 301 that only appends the trailing
slash. The redirected page then tries to push the browser one hop further
with a `refresh: 0.0;url=error.php` header - but before that decoy is ever
followed, the response body already contains the flag:

```
HTTP/1.1 200 OK
refresh: 0.0;url=error.php

HMV{fastredirect}
```

The challenge is named for exactly this: read the fast redirect response
instead of blindly chasing where it points. Release 2022-03-06, 215
solvers.

---

## 📝 Description

Verbatim platform description:

```
http://momo.hackmyvm.eu/XXXll3ng324
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Hop 1 | `GET /XXXll3ng324` -> 301, `Location: http://momo.hackmyvm.eu/XXXll3ng324/`, nginx default body (169 bytes) |
| Hop 2 | `GET /XXXll3ng324/` -> 200, `refresh: 0.0;url=error.php`, body `HMV{fastredirect}` |
| Decoy | `error.php` behind the Refresh header, never needed |
| Weakness class | sensitive data exposed in a response that auto-redirects the client away from it |

The two redirect styles are deceptive in different ways: hop 1 looks like a
trivial slash-normalisation artifact, and hop 2 uses a header-based
(client-side) redirect that a browser obeys almost instantly. A tool that
follows redirects blindly lands on `error.php` and sees nothing; a tool
that stops at each hop - or in this case simply reads hop 2 - gets the
flag. `curl -L` with header output, or a manual two-step request, both
work.

---

## 💡 Solution / Approach

### Solver

`tools/solve_024.py` installs an opener whose redirect handler returns
`None` (`_NoRedirect`), so the 301 itself is observable:

1. `GET /XXXll3ng324` - record status and `Location` header.
2. `GET /XXXll3ng324/` - record status, `Refresh` header, and body.
3. Extract the `HMV{...}` token from the body; never request `error.php`.

Offline, the recorded 2024-02-02 hop transcript is replayed (the actual
requests are attempted first and fail with connection-refused).

### Output

```
[*] GET           : http://momo.hackmyvm.eu/XXXll3ng324
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] hop 1         : HTTP 301 Location: http://momo.hackmyvm.eu/XXXll3ng324/
[*] hop 2         : HTTP 200 Refresh: 0.0;url=error.php
[+] FLAG        : HMV{fastredirect}
```

### Reliability Notes

- Source-reported from the 2024-02-02 capture; two independent writeups
  show identical 301/200 headers and body.
- The flag sits in hop 2's body and does not depend on timing, cookies, or
  the `error.php` decoy.
- Platform re-verification is impossible: `momo.hackmyvm.eu` refuses TCP/80
  as of 2026-12.

### Flag

```
HMV{fastredirect}
```

---

## 📚 Lessons Learned

1. Follow redirect chains one hop at a time and inspect each response;
   automated `-L` clients skip exactly the data that matters here.
2. A `Refresh:` header is a client-side redirect - it never decides what
   the body contains, only what the browser does next.
3. Decoy destinations (`error.php`) are a signal to re-read the response
   that pointed there.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02, identical hops)
- Solver: `tools/solve_024.py`
- Publication metadata: release 2022-03-06, 215 solvers (randark capture)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/024`
- Target (retired): `http://momo.hackmyvm.eu/XXXll3ng324`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/024-Fast-Redirect)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
