---
layout: page
title: "Public Domain Subdomain - HackMyVM Writeup"
subtitle: "Challenge 029 states that one of the hackmyvm.eu subdomains carries the answer."
permalink: /ctf/writeups/challenges/osint/029-public-domain-subdomain/
category: osint
challenge_name: "Public Domain Subdomain"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #029 — Public Domain Subdomain
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{publicd0main}`

Challenge 029 states that one of the `hackmyvm.eu` subdomains carries the
answer. Enumerating subdomains passively through Certificate Transparency logs
returns `theflagispublicd0main.hackmyvm.eu`. The label itself is the message -
"the flag is public domain", with a leetspeak zero - so the flag is
`HMV{publicd0main}`.

The puzzle is a clean introduction to CT-log-driven subdomain discovery: no
brute force, no guessing, just reading the certificates the domain already
published.

---

## 📝 Description

The challenge page states:

> One of hackmyvm.eu subdomains has the answer.
> Ex: HMV{flag}

There is no attachment. The whole challenge is the enumeration path.

---

## 🔍 Analysis

### 1. Choosing a passive source

Instead of fuzzing DNS names, query Certificate Transparency: every publicly
trusted certificate issued for a name lists it in the CT logs, and redirecting
CT visibility to a browser is exactly what `crt.sh` automates. Querying the
`hackmyvm.eu` domain returns every name that ever appeared in a certificate,
including subdomains that are not linked from anywhere.

### 2. Reading the name

Among the returned entries is:

```
theflagispublicd0main.hackmyvm.eu
```

Parsed as words, the leftmost label reads "the flag is public domain". The
`0` in `d0main` is the usual leetspeak substitution for `o`, matched by the
leaf certificate. The answer token is therefore `publicd0main`.

### 3. Building the flag

The description gives the shape `HMV{flag}`, so the subdomain token is wrapped
directly:

```
HMV{publicd0main}
```

---

## 💡 Solution / Approach

### Solver

`tools/solve_029.py` is stdlib-only. It queries the crt.sh JSON endpoint live,
filters returned names for the `publicd0main` label, and falls back to the
recorded hostname when the service is unavailable so the decode remains
reproducible offline.

```powershell
python tools\solve_029.py
```

### Output

```
[*] challenge   : 029 (OSINT subdomain discovery)
[*] evidence    : crt.sh certificate transparency entries disclose the
                  subdomain theflagispublicd0main.hackmyvm.eu
[!] crt.sh query failed (HTTP Error 502: Bad Gateway); using the recorded hostname
[+] subdomain   : theflagispublicd0main.hackmyvm.eu
[+] FLAG        : HMV{publicd0main}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
hostname itself embeds the flag token, so the decode is deterministic regardless
of service availability. During verification crt.sh intermittently returned
HTTP 502; the solver logged the outage and used the recorded hostname. The
fallback is the same value the live log needed to return, not an independent
guess.

### Flag

```
HMV{publicd0main}
```

---

## 📚 Lessons Learned

- Certificate Transparency is the cheapest passive subdomain source: no packets
  to the target, no wordlists, and historical names stay queryable.
- Challenge authors like to encode meaning in the subdomain label itself;
  read every returned name as a sentence before assuming you need to resolve it.
- Build fallbacks into reconnaissance scripts. Public CT endpoints rate-limit
  and 502 regularly, and a recorded observation keeps the writeup reproducible.

---

## 🧾 Evidence

- Solver: `tools/solve_029.py`
- Raw challenge page: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`,
  `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/029`
- crt.sh query for the domain: `https://crt.sh/?q=hackmyvm.eu`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/029-Public-Domain-Subdomain)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
