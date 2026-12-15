---
layout: page
title: "Robots TXT - HackMyVM Writeup"
subtitle: "The description only says \"Find the flag in the domain http://momo.hackmyvm.eu\"."
permalink: /ctf/writeups/challenges/web/014-robots-txt/
category: web
challenge_name: "Robots TXT"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #014 — Robots TXT
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{robotized}`

The description only says "Find the flag in the domain
`http://momo.hackmyvm.eu`". No path, no hint - and none is needed. The
robots exclusion file, the first thing every crawler and many
reconnaissance scripts request, is served with the flag as its entire
content:

```
GET http://momo.hackmyvm.eu/robots.txt
-> HTTP 200, text/plain, 15 bytes
HMV{robotized}
```

There are no `User-agent` or `Disallow` directives at all: the file exists
solely to leak the flag to anyone who asks for `/robots.txt` before
enumerating directories. Release 2022-03-06, 208 solvers.

---

## 📝 Description

Verbatim platform description:

```
Find the flag in the domain http://momo.hackmyvm.eu
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Path | `/robots.txt` |
| Response | HTTP 200, `text/plain`, 15 bytes (captured 2024-02-02) |
| Server | nginx/1.18.0 |
| Cache metadata | `ETag: "63f67995-f"`, `Last-Modified: 2023-02-22` |
| Content | the flag and nothing else |

`robots.txt` is intended to steer crawlers away from private paths, so it
frequently lists sensitive application areas. Serving a flag inside it is
the smallest possible version of that mistake: the "reconnaissance file"
is the answer.

---

## 💡 Solution / Approach

### Solver

`tools/solve_014.py` requests `/robots.txt` and extracts the `HMV{...}`
token from the body. When the retired host is unreachable it replays the
recorded 2024-02-02 transcript (HTTP 200, `text/plain`, 15 bytes) so the
flow stays reproducible; the body is identical in both modes.

### Output

```
[*] probe         : http://momo.hackmyvm.eu/robots.txt
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] response      : HTTP 200, text/plain, 15 bytes
[*] body          :
HMV{robotized}
[+] FLAG        : HMV{robotized}
```

### Reliability Notes

- Flag is source-reported from the community captures of 2024-02-02,
  reproduced by two independent writeups with identical bodies.
- `momo.hackmyvm.eu` is retired: DNS still resolves but port 80 actively
  refuses connections (2026-12), so the flag cannot be re-verified against
  the live platform.
- The file is a single 15-byte line - `HMV{robotized}` plus newline - with
  no directives, which also confirms no other path is hinted.

### Flag

```
HMV{robotized}
```

---

## 📚 Lessons Learned

1. `/robots.txt` is the first reconnaissance request, not an obstacle; it
   often maps sensitive paths and, here, contained the loot itself.
2. Challenges that give only a domain are telling you to run the standard
   checklist: `robots.txt`, `sitemap.xml`, common directories.
3. Never place secrets in robots.txt; the file is public by definition.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02, identical result)
- Solver: `tools/solve_014.py`
- Publication metadata: release 2022-03-06, 208 solvers, category `web`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/014`
- Target (retired): `http://momo.hackmyvm.eu/robots.txt`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/014-Robots-Txt)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
