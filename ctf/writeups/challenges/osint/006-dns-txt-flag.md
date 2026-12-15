---
layout: page
title: "DNS TXT Flag - HackMyVM Writeup"
subtitle: "Challenge 006 gives no download at all. The description is a single zone-file line, hackmyvm.eu."
permalink: /ctf/writeups/challenges/osint/006-dns-txt-flag/
category: osint
challenge_name: "DNS TXT Flag"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #006 — DNS TXT Flag
- **Category:** OSINT
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `hmv{sasviyalin}`

Challenge 006 gives no download at all. The description is a single zone-file
line, `hackmyvm.eu. 100 IN TXT`, which tells the solver exactly where to look:
query the TXT recordset of the HackMyVM domain. The recordset carries the flag
in lower case.

The challenge tests whether you can read a DNS record's owner, TTL, class, and
type from zone syntax instead of treating the line as prose.

---

## 📝 Description

The challenge page states:

```
hackmyvm.eu. 100 IN TXT
```

There is no attachment. The puzzle is entirely in that line.

---

## 🔍 Analysis

### 1. Parsing the zone line

The line is standard zone-file syntax:

| Token | Meaning |
| --- | --- |
| `hackmyvm.eu.` | owner name (the domain itself) |
| `100` | TTL in seconds |
| `IN` | class, Internet |
| `TXT` | record type, text strings |

So the task is to fetch the TXT recordset for `hackmyvm.eu` and read the text
value.

### 2. Querying the recordset

A direct query against the domain's authoritative DNS returns a single TXT
value:

```powershell
nslookup -type=TXT hackmyvm.eu
```

```
hackmyvm.eu     text = "hmv{sasviyalin}"
```

The value is lower case, including the `hmv` wrapper. Nothing is encoded or
split across multiple strings.

---

## 💡 Solution / Approach

### Solver

`tools/solve_006.py` is stdlib-only. It runs a live `nslookup -type=TXT` query,
parses the quoted `text =` values, and matches the `hmv{...}` shape with a
case-insensitive regex. If DNS cannot be reached, it falls back to the recorded
value so the script still documents the flag.

```powershell
python tools\solve_006.py
```

### Output

```
[*] challenge   : 006 (OSINT DNS TXT record)
[*] evidence    : the description is a zone-file line for a TXT record
                  (hackmyvm.eu. 100 IN TXT); the recordset carries the flag
[*] source      : live DNS TXT lookup of hackmyvm.eu
[*] record      : hmv{sasviyalin}
[+] FLAG        : hmv{sasviyalin}
```

### Reliability Notes

This flag is recorded as `verified-live` in the local flag master: the live TXT
record returned `hmv{sasviyalin}` during verification. The record is lower case
and is kept verbatim; do not upper-case it to match the usual `HMV{...}`
convention. The solver prefers the live value and only uses the embedded
fallback when the lookup fails.

### Flag

```
hmv{sasviyalin}
```

---

## 📚 Lessons Learned

- A single line of zone-file syntax is a complete instruction: owner, TTL,
  class, and type each carry meaning.
- TXT records are a classic dead-drop for challenge flags because they are
  authoritative, cacheable, and easy to update without touching the web page.
- Preserve the case the record actually returns. Challenge wrappers are not
  always the advertised `HMV{...}` form.

---

## 🧾 Evidence

- Solver: `tools/solve_006.py`
- Raw challenge page: `[private evidence archive]`
- Recorded lookup output: `[private evidence archive]`
- Extracted writeups: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/006`
- DNS-over-HTTPS resolver query: `https://dns.google/query?name=hackmyvm.eu&type=TXT`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/OSINT/006-DNS-TXT-Flag)
- Browse all [HackMyVM OSINT writeups]({{ '/ctf/challenges/osint/' | relative_url }})
