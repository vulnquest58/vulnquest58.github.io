---
layout: page
title: "Flag In My Header - HackMyVM Writeup"
subtitle: "The page at /t0r1k34s3/ renders a single teasing question - \"Where is my flag?\" - while the answer rides in a non-standard response header: HTTP/1.1 200 OK Flag: HMV{flaginmyheader} ..."
permalink: /ctf/writeups/challenges/web/027-flag-in-my-header/
category: web
challenge_name: "Flag In My Header"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #027 — Flag In My Header
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{flaginmyheader}`

The page at `/t0r1k34s3/` renders a single teasing question - "Where is my
flag?" - while the answer rides in a non-standard response header:

```
HTTP/1.1 200 OK
Flag: HMV{flaginmyheader}
...
Where is my flag?
```

Browsers paint only the body, so the flag is invisible in a normal tab. Any
header-aware client (`curl -i`, `wget -S`, Burp, devtools) sees it
immediately. Release 2022-03-06, 158 solvers - a reminder that the HTTP
response is more than its body.

---

## 📝 Description

Verbatim platform description:

```
The flag is in http://momo.hackmyvm.eu/t0r1k34s3/
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Path | `/t0r1k34s3/` |
| Status | 200, `text/html; charset=UTF-8`, gzip, chunked |
| Server | nginx/1.18.0 |
| Response header | `Flag: HMV{flaginmyheader}` |
| Body | `Where is my flag?` (decoy) |
| Weakness class | sensitive information in a custom HTTP response header |

Custom response headers are metadata that clients frequently ignore, which
makes them a classic place to hide data in CTFs and, less often, to leak
secrets in production (debug headers, internal hostnames, tokens). The
header name `Flag` is deliberately self-documenting so the solver
experience is about inspecting the whole response, not guessing the name.

---

## 💡 Solution / Approach

### Solver

`tools/solve_027.py` performs a single request and reads the headers:

1. `GET /t0r1k34s3/`.
2. `headers.get("Flag")` - case-insensitive lookup via `HTTPMessage`.
3. Fall back to a body regex only if the header is absent.
4. Print the body to document why it alone is a dead end.

Offline, the recorded 2024-02-02 transcript is replayed with the same
constants.

### Output

```
[*] GET           : http://momo.hackmyvm.eu/t0r1k34s3/
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] body          : 'Where is my flag?'
[*] Flag header   : HMV{flaginmyheader}
[+] FLAG        : HMV{flaginmyheader}
```

### Reliability Notes

- Source-reported from the 2024-02-02 capture; two independent writeups
  agree on the header name and value.
- Header names are case-insensitive per RFC 9110; the code uses
  `HTTPMessage.get`, so `Flag`/`flag` variants do not matter.
- Platform re-verification is impossible: `momo.hackmyvm.eu` refuses TCP/80
  as of 2026-12.

### Flag

```
HMV{flaginmyheader}
```

---

## 📚 Lessons Learned

1. Always inspect full HTTP responses - `curl -i` - not just the rendered
   body; flags and tokens hide in headers.
2. Custom headers such as `Flag`, `X-Debug`, `X-User`, or
   `X-Internal-Host` are high-value reconnaissance targets.
3. A page that asks "Where is my flag?" is telling you the body is not the
   whole response.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02, identical header)
- Solver: `tools/solve_027.py`
- Publication metadata: release 2022-03-06, 158 solvers (both captures)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/027`
- Target (retired): `http://momo.hackmyvm.eu/t0r1k34s3/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/027-Flag-In-My-Header)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
