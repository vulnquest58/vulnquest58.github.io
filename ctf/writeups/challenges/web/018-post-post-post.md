---
layout: page
title: "Post Post Post - HackMyVM Writeup"
subtitle: "The challenge page is one directory with one sentence: Maybe the flag is in aaAxghuyrtlksd.php The named PHP endpoint behaves differently per HTTP method."
permalink: /ctf/writeups/challenges/web/018-post-post-post/
category: web
challenge_name: "Post Post Post"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #018 — Post Post Post
- **Category:** Web
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{postpostpost}`

The challenge page is one directory with one sentence:

```
Maybe the flag is in aaAxghuyrtlksd.php
```

The named PHP endpoint behaves differently per HTTP method. A `GET`
confirms the flag exists - "Yes, I have the flag! :)" - but never returns
it. The same path with an empty `POST` returns the flag
`HMV{postpostpost}`. The hint is honest about the endpoint and dishonest
about the method, which is the entire trick: the challenge (and flag) are
named for the `POST` that unlocks it.

Release 2022-03-06, 112 solvers.

---

## 📝 Description

Verbatim platform description:

```
http://momo.hackmyvm.eu/ZiP004JfyGh/
```

The directory index adds the hint shown above.

---

## 🔍 Analysis

| Property | Value |
| --- | --- |
| Host | `momo.hackmyvm.eu` (retired; TCP/80 refused as of 2026-12) |
| Directory | `/ZiP004JfyGh/` |
| Hint page | `<title>018</title>`, body "Maybe the flag is in aaAxghuyrtlksd.php" |
| Endpoint | `/ZiP004JfyGh/aaAxghuyrtlksd.php` |
| `GET` behavior | 200, `Yes, I have the flag! :)` (decoy) |
| `POST` behavior | 200, flag `HMV{postpostpost}` |
| Weakness class | method-based access control / information exposure |

The endpoint intentionally branches on `REQUEST_METHOD`: the presence check
is enough to taunt the client, but only the state-changing method releases
the secret. Empty-body `POST` is sufficient - no parameters, no CSRF token.

---

## 💡 Solution / Approach

### Solver

`tools/solve_018.py` replays the exchange:

1. `GET /ZiP004JfyGh/` - read the hint and extract the PHP filename.
2. `GET .../aaAxghuyrtlksd.php` - observe the decoy message.
3. `POST .../aaAxghuyrtlksd.php` - read the flag from the response.

When the retired host is unreachable the tool prints the 2024-02-02
transcript and the documented flag, so the GET-vs-POST contrast stays
visible in the output.

### Output

```
[!] target unreachable: <urlopen error [WinError 10061] No connection could be made because the target machine actively refused it>
[*] replaying recorded transcript (2024-02-02)
[*] hint          : aaAxghuyrtlksd.php
[*] GET  aaAxghuyrtlksd.php -> HTTP 200: 'Yes, I have the flag! :)'
[*] POST aaAxghuyrtlksd.php -> HTTP 200
[+] FLAG        : HMV{postpostpost}
```

### Reliability Notes

- Source-reported from two independent 2024-02-02 captures that agree on
  both the decoy text and the POST flag.
- The endpoint name is intentionally unguessable-looking, but it was
  published in plain text on the index page - the hint was never hidden.
- Platform re-verification is impossible: `momo.hackmyvm.eu` refuses TCP/80
  as of 2026-12.

### Flag

```
HMV{postpostpost}
```

---

## 📚 Lessons Learned

1. When an endpoint answers, request it with every method - `GET`, `POST`,
   `PUT`, `OPTIONS` - before assuming the content is the whole story.
2. An endpoint that says "I have the flag" but refuses to show it is a
   method-branching hint, not a dead end.
3. Hints inside index pages are part of the challenge surface; enumerate
   what the page names.

---

## 🧾 Evidence

- Challenge catalogue page: `[private evidence archive]`
- Community captures: `[private evidence archive]` and
  `[private evidence archive]` (2024-02-02)
- Solver: `tools/solve_018.py`
- Publication metadata: release 2022-03-06, 112 solvers, category `web`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/018`
- Target (retired): `http://momo.hackmyvm.eu/ZiP004JfyGh/`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Web/018-Post-Post-Post)
- Browse all [HackMyVM Web Exploitation writeups]({{ '/ctf/challenges/web/' | relative_url }})
