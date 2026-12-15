---
layout: page
title: "Alter Ego - HackMyVM Writeup"
subtitle: "Challenge 078 is a text-only OSINT challenge. The description says: > Just a phrase: Everything is about Alter."
permalink: /ctf/writeups/challenges/osint/078-alter-ego/
category: osint
challenge_name: "Alter Ego"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
date: 2026-12-10
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #078 — Alter Ego
- **Category:** OSINT
- **Author:** @josemlwdf
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{4lt3r_3g0s_d0nt_h1d3}`

Challenge 078 is a text-only OSINT challenge. The description says:

> Just a phrase: Everything is about Alter.

The capitalised word **Alter** and the phrase **Alter Ego** lead to a public
LinkedIn profile named **Alter Ego - HackMyVm**. The indexed profile result
exposed the About section, which contains the flag:

```
HMV{4lt3r_3g0s_d0nt_h1d3}
```

Submitting that value returned:

```
[+] CORRECT USER FLAG
```

The flag is a leetspeak sentence: `4lt3r_3g0s_d0nt_h1d3` reads
"alter egos don't hide".

---

## 📝 Description

The challenge page contains no attachment and no target link. Its complete
description is:

```
Just a phrase: Everything is about Alter.
```

The page explicitly states:

> This challenge has no downloadable file. Use the description as your starting
> point.

---

## 🔍 Analysis

### 1. Read the clue literally

The only capitalised word is **Alter**. The phrase is not a normal sentence
about the dictionary word "alter"; it reads as a reference to an **alter ego**.
The natural pivot is therefore a person or profile using that name, not a
website, game character, or geolocation.

An initial exact-phrase search for `"Everything is about Alter"` produced only
generic results:

- an app named `getalter.app`;
- a Bullet Echo character named Alter;
- dictionary definitions of "alter".

None of those results contained a flag or a plausible target.

### 2. Pivot to the implied profile name

The next search combined the implied name with the platform:

```
"Alter Ego" "HackMyVm" LinkedIn HMV
```

The results included a public LinkedIn profile:

| Field | Value |
| --- | --- |
| Title | `Alter Ego - HackMyVm | LinkedIn` |
| URL | `https://www.linkedin.com/in/alter-ego-003280321` |
| Profile name | Alter Ego |
| Employer | HackMyVm |
| Indexed About text | `HMV{4lt3r_3g0s_d0nt_h1d3}` |

The profile's indexed About excerpt contained the complete flag. The profile
summary also showed the small follower/connection count typical of a
challenge-created account.

### 3. Validate the find

Direct access to the profile now returns LinkedIn's authentication wall, so the
flag cannot be read by an unauthenticated request. The search-result excerpt is
the accessible evidence, and the flag was confirmed by the HackMyVM checker.
No login bypass or account access was used.

---

## 💡 Solution / Approach

### Flag

```
HMV{4lt3r_3g0s_d0nt_h1d3}
```

Submission response:

```
[+] CORRECT USER FLAG
```

### Key evidence

- The challenge description points to **Alter**, implying **Alter Ego**.
- The public LinkedIn result is titled `Alter Ego - HackMyVm`.
- The indexed About section contains `HMV{4lt3r_3g0s_d0nt_h1d3}`.
- The HackMyVM checker accepted that exact value.
- The flag decodes semantically as "alter egos don't hide".

---

## 📚 Lessons Learned

1. In OSINT challenges, capitalisation and unusual phrasing are clues. Treat
   **Alter** as a name or identity, not only as a dictionary verb.
2. When an exact phrase fails, search the implied identity together with the
   platform or employer name.
3. Public search-engine snippets can expose profile text even when the profile
   itself is behind an authentication wall.
4. A challenge can be solved entirely from a description; the absence of an
   attachment is itself a signal to pivot to public-source research.

---

## 🧾 Evidence

- Challenge page: `[private evidence archive]`
- Accepted submission: `[private evidence archive]`
- Accepted flag file: `[private evidence archive]`
- Captured search evidence: `[private evidence archive]`
- Verification tool: `tools/verify_078.py`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/078`
- LinkedIn profile: `https://www.linkedin.com/in/alter-ego-003280321`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/078-Alter-Ego)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
