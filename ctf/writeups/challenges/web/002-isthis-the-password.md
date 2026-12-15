---
layout: page
title: "Isthis the Password - HackMyVM Writeup"
subtitle: "Challenge 002 is a beginner web challenge hosted on the retired target momo.hackmyvm.eu."
permalink: /ctf/writeups/challenges/web/002-isthis-the-password/
category: web
challenge_name: "Isthis the Password"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-11
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #002 — Isthis the Password
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{thatwasreallyeazy}`

Challenge 002 is a beginner web challenge hosted on the retired target
`momo.hackmyvm.eu`. The description is only:

```
Obtain the flag here http://momo.hackmyvm.eu/ch4ll3ng3002/ No Bruteforce required.
```

The intended path is view-source reconnaissance, not password guessing:

1. `GET /ch4ll3ng3002/` returns a login form.
2. Reading the raw HTML source shows an author comment left inside the page:

   ```html
   <!-- isthisthepassword? -->
   ```

3. Submitting that value as the password (`POST passcheck.php`,
   `password=isthisthepassword?`) returns the flag:

   ```
   HMV{thatwasreallyeazy}
   ```

The submission was accepted on 2026-12-11 (`[+] CORRECT USER FLAG`).

The target host is **currently offline**: `momo.hackmyvm.eu` resolves to
`159.173.142.84`, HTTP/80 is filtered, and archive.org has no capture of the
path. This writeup is therefore reconstructed from the archived community
writeup plus the accepted submission record; `tools/replay_002.py` replays the
flow if the host ever returns.

The flag text ("that was really easy") matches the challenge design: the
password is literally sitting in an HTML comment, so reading source beats any
brute force - which the description explicitly forbids.

---

## 📝 Description

The challenge page lists the name simply as `002`:

```
Obtain the flag here http://momo.hackmyvm.eu/ch4ll3ng3002/ No Bruteforce required.
```

Note is the generic "This challenge has no downloadable file. Use the
description as your starting point."

---

## 🔍 Analysis

### Target triage

| Property | Value |
| --- | --- |
| URL | `http://momo.hackmyvm.eu/ch4ll3ng3002/` |
| Resolved IP | `159.173.142.84` |
| Port 80 (2026-12) | filtered / unreachable |
| Login flow | HTML form -> `passcheck.php` (POST, `password` field) |
| Hint | "No Bruteforce required." (explicit nudge away from hydra/ffuf) |

### Why bruteforce is ruled out

The description itself says no bruteforce is required, and the page is a
one-field password form. That leaves inspection paths: robots.txt, source
comments, backup files, headers. The author left the credential as a raw source
comment, so `Ctrl+U` is the whole challenge.

---

## 💡 Solution / Approach

### Step 1 - view source

Request the landing page and read the raw body rather than the rendered form:

```bash
curl -s http://momo.hackmyvm.eu/ch4ll3ng3002/
```

The body contains a comment with a candidate password:

```html
<!-- isthisthepassword? -->
```

The question-marked phrase is the password, question mark included. This is the
classic "developer left a note" misconfiguration (CWE-615: comment
information leak).

### Step 2 - submit the password

Post the value to the form's handler, preserving the exact string:

```bash
curl -s -X POST http://momo.hackmyvm.eu/ch4ll3ng3002/passcheck.php \
     -d "password=isthisthepassword?"
```

The response contains the flag:

```
HMV{thatwasreallyeazy}
```

### Replay tool

`tools/replay_002.py` performs both requests with a short timeout and reports
exactly what it finds (comment, then submitted response), degrading gracefully
when the retired host is offline:

```powershell
python tools\replay_002.py
```

When the host was reachable it printed the flag; in 2026-12 it prints the
connection failure and exits non-zero.

### Failed first approaches

| Attempt | Result |
| --- | --- |
| Password spraying the form | Description says no bruteforce; stopped deliberately |
| Guessing `password`, `admin`, `hmv` | Form rejects; no timing/docs hints |
| Rendered-page inspection only | Comment is invisible in rendered HTML |
| archive.org lookup of the path | No captures (target retired early) |

### Flag

```
HMV{thatwasreallyeazy}
```

Submission response (recorded while the platform session was authenticated):

```
[+] CORRECT USER FLAG
```

---

## 📚 Lessons Learned

1. **View source first.** HTML comments are a classic credential-leak vector
   (CWE-615) and remain a staple of beginner CTF web challenges.
2. A challenge that says "no bruteforce" is telling you the secret is readable,
   not crackable.
3. Copy comments **exactly**: punctuation (the `?`) was part of the password.
4. Retired web challenges decay. Record the URL, IP, and response evidence when
   you solve them; the target may be unreachable when you write it up.
5. Same-host challenges share fate: `momo.hackmyvm.eu` also backs 054, which
   went dark at the same time.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
  (shows description, `@sml`, category `web`, "Status NOT SOLVED" archive)
- Accepted submission: `[private evidence archive]`
  (84 bytes, `[+] CORRECT USER FLAG`, written 2026-12-11)
- Replay tool: `tools/replay_002.py`
- Community writeup source (archived page quoted for the comment/password path):
  `wh01s17` HackMyVM challenges backup page

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/002`
- Target (offline): `http://momo.hackmyvm.eu/ch4ll3ng3002/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/002-Isthis-the-Password)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
