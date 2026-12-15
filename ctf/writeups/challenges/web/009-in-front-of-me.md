---
layout: page
title: "In Front Of Me - HackMyVM Writeup"
subtitle: "Challenge 009 is the purest form of a web leak: there is no separate target service, because the author left the flag inside the raw HTML of the challenge description itself: The flag is here."
permalink: /ctf/writeups/challenges/web/009-in-front-of-me/
category: web
challenge_name: "In Front Of Me"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #009 — In Front Of Me
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{infrontofme}`

Challenge 009 is the purest form of a web leak: there is no separate
target service, because the author left the flag inside the raw HTML of the
challenge description itself:

```
The flag is here. <!-- HMV{infrontofme} -->
```

Anyone who requests the description page and reads it as source instead of
rendered text gets the answer immediately, which is exactly why the
writeup label is "In Front Of Me" - the flag is literally in front of the
reader, hidden only by the browser's rendering of an HTML comment.

Release 2022-03-04, 508 solvers, one of the most-solved web challenges on the
platform.

---

## 📝 Description

Verbatim platform description:

```
The flag is here. <!-- HMV{infrontofme} -->
```

The rendered page shows only the sentence "The flag is here."; the comment
is never painted by the browser.

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Target | none (flag lives on the challenge page itself) |
| Leak vector | HTML comment inside the description text |
| Trigger | view-source / raw HTTP response |
| Weakness class | CWE-615: Inclusion of Sensitive Information in Source Code Comments |
| Exposure window | since publication; still present in the 2026-12 catalogue capture |

HTML comments are delivered to every client in the response body. The
server-side authoring tools present them as internal notes, but the browser
treats them as invisible text rather than secret text. A single `Ctrl+U`
(or `curl`) turns the challenge into a copy-paste exercise.

---

## 💡 Solution / Approach

### Solver

`tools/solve_009.py` reproduces the extraction against the archived
description. No network access is required because there is no target host:

1. Take the description string exactly as published.
2. Locate the first `<!-- ... -->` comment block.
3. Extract the `HMV{...}` token from inside the comment.

### Output

```
[*] source        : archived challenge description (HTML)
[*] raw text      : The flag is here. <!-- HMV{infrontofme} -->
[*] finding       : flag embedded in an HTML comment (CWE-615)
[+] FLAG        : HMV{infrontofme}
```

### Reliability Notes

- The flag is embedded directly in the official description; reliability is
  `verified-derived` - the string cannot drift independently of the page.
- No brute force, no host interaction, no timing dependency.
- The 2026-12 catalogue capture still contains the comment, so the writeup
  is reproducible from the archived page.

### Flag

```
HMV{infrontofme}
```

---

## 📚 Lessons Learned

1. View source on every page you are given, including challenge
   descriptions - comments are not secret.
2. HTML comments travel to every client (CWE-615); treat them as public
   text and never place credentials or flags in them.
3. A challenge that feels "too easy" is usually testing whether you checked
   the obvious place before reaching for tooling.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Solver: `tools/solve_009.py`
- Publication metadata: release 2022-03-04, 508 solvers, category `web`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/009`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/009-In-Front-Of-Me)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
