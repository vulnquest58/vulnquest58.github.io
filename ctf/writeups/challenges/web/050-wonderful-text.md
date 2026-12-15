---
layout: page
title: "Wonderful Text - HackMyVM Writeup"
subtitle: "The landing page at /0r1g04szt0p/ is deliberately minimal - \"THIS LOOKS SO CLEAN!\" - and loads one stylesheet, index.css."
permalink: /ctf/writeups/challenges/web/050-wonderful-text/
category: web
challenge_name: "Wonderful Text"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #050 — Wonderful Text
- **Category:** Web
- **Author:** @tory11
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{wonderfulltext}`

The landing page at `/0r1g04szt0p/` is deliberately minimal - "THIS LOOKS
SO CLEAN!" - and loads one stylesheet, `index.css`. The stylesheet's
`font-family` stack smuggles a base64 blob where a font name belongs:

```css
font-family: "Lucida Sans", "dGhpc2lzbXlrZXkuY3NzLnR4dA==", sans-serif;
```

Decoding it yields the filename `thisismykey.css.txt`; fetching that file
returns the flag:

```
HMV{wonderfulltext}
```

A styled page and its assets are part of the attack surface. Release
2022-03-07, 180 solvers, author `@tory11`.

---

## 📝 Description

Verbatim platform description:

```
http://momo.hackmyvm.eu/0r1g04szt0p/
```

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Path | `/0r1g04szt0p/` |
| Page | `HackMyVM - Sertor`, body `THIS LOOKS SO CLEAN!` |
| Stylesheet | `index.css` (purple gradient + custom font stack) |
| Embedded token | `dGhpc2lzbXlrZXkuY3NzLnR4dA==` in `font-family` |
| Decoded | `thisismykey.css.txt` |
| Secret file | `thisismykey.css.txt` (21 bytes, `text/plain`) -> `HMV{wonderfulltext}` |
| Weakness class | encoding used as obfuscation; secrets placed in static assets |

Two details make the chain convincing: the CSS is a valid, normal-looking
stylesheet (the base64 string simply acts as a second fallback font), and
the decoded name is another `.css.txt` file that a directory brute-force
would likely miss. The token is only base64, not encryption - a solver
who opens the CSS and recognises the `==` padding decodes it in seconds.

---

## 💡 Solution / Approach

### Solver

`tools/solve_050.py` walks the asset chain:

1. `GET /0r1g04szt0p/` and locate the linked CSS (`href="...css"`).
2. `GET index.css` and extract the `font-family` declaration.
3. Regex the longest base64-looking string, `base64.b64decode` it, and
   display the decoded filename.
4. `GET /0r1g04szt0p/thisismykey.css.txt` and extract the flag.

Offline, the recorded 2024-02-02 transcript (CSS excerpt, decoded name,
secret file) is printed and the flag constant is used.

### Output

```
[*] GET           : http://momo.hackmyvm.eu/0r1g04szt0p/
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] font stack    :
font-family: "Lucida Sans", "dGhpc2lzbXlrZXkuY3NzLnR4dA==", sans-serif
[*] decoded       : thisismykey.css.txt
[*] GET           : http://momo.hackmyvm.eu/0r1g04szt0p/thisismykey.css.txt
[!] secret fetch failed: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[+] FLAG        : HMV{wonderfulltext}
```

### Reliability Notes

- Source-reported from the 2024-02-02 capture; the stylesheet text and the
  secret file body are both reproduced verbatim by two independent
  writeups.
- Author confirmed as `@tory11` by the platform catalogue page and the
  randark capture (jameskaois lists `sml` incorrectly).
- Platform re-verification is impossible: `momo.hackmyvm.eu` refuses TCP/80
  as of 2026-12.

### Flag

```
HMV{wonderfulltext}
```

---

## 📚 Lessons Learned

1. Fetch and read every asset a page loads - CSS, JS, fonts, images -
   secrets hide in files the body never mentions explicitly.
2. Recognise base64 by its alphabet and `=` padding; it is encoding, not
   protection.
3. Static asset directories are high-value: they bypass application logic
   and often inherit the site's trust.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02; CSS, decoded
  filename, and 21-byte secret file)
- Solver: `tools/solve_050.py`
- Publication metadata: release 2022-03-07, 180 solvers (randark capture)

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/050`
- Target (retired): `http://momo.hackmyvm.eu/0r1g04szt0p/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/050-Wonderful-Text)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
