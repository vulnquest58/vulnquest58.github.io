---
layout: page
title: "Venus - HMVLabs Chapter 3 Writeup"
subtitle: "A 50-stage Linux laboratory with an additional hidden-flag layer: all 50 visible flags submitted and 8/17 hidden slots submitted and accepted without root access."
permalink: /labs/writeups/hmvlabs/venus/
platform: "HackMyVM Labs"
machine_name: "Venus"
difficulty: "N/A"
os: "Linux"
---

## 🚩 Engagement Overview

| Field | Value |
| --- | --- |
| Platform | HackMyVM / HMVLabs |
| Lab | Venus - Chapter 3 |
| Host | `venus.hackmyvm.eu` |
| Port | `5000` |
| Initial account | `hacker` / `havefun!` |
| Assessment type | Authorized CTF laboratory assessment |
| Visible flags | 50/50 submitted |
| Hidden flags | 8/17 slots submitted and accepted (all discovered) |
| Remaining hidden slots | `0xD`, `0xF`, `0xL`, `0xN`, `0xO`, `0xP`, `0xU`, `0xV`, `0xY` |
| Root shell | Not obtained |
| Primary evidence | `[private evidence archive]` |

> Hidden-flag status was re-verified against the authenticated HMV portal on
> 2026-12-30: all eight discovered slots are complete and no discovered hidden
> flag remains unsubmitted.

## 🧭 Executive Summary

Venus is a 50-stage Linux laboratory with an additional hidden-flag layer.
The visible stage chain was completed, but the hidden layer remains partial.
Eight hidden flags were recovered from group-readable files, web-service
behavior, MySQL data, home-directory history, and a shared SSH key. All eight
were submitted and are marked complete on the HMV portal (8/17 hidden slots;
re-verified 2026-12-30).

The most important structural finding is that `/pwned` contains 50 stage
users plus `hacker`, `executor`, and `violin`. The intended privilege
boundary for several unresolved paths is `/pwned/executor`, which was
`0750 root:executor`; the executor control script ran from root cron but
dropped to uid `1001 (executor)`. No usable executor password, group
password, or key path was found.

**Overall result:** 50/50 visible flags, 8/17 hidden slots accepted, no root access.

## 🔑 Access

- Host: `venus.hackmyvm.eu`
- Port: `5000`
- Initial user: `hacker`
- Initial password: `havefun!`
- Iris/violin SSH key: `/pwned/iris/.ssh/id_rsa` (also valid for `violin`)

## 🏴 Hidden Flag Inventory

All eight discovered hidden flags below were submitted and are marked complete
on the HMV portal (verified 2026-12-30).

| Slot | Value | Carrier |
| --- | --- | --- |
| `0xA` | `8===lKYuehzygwlHeBbzboMA===D~~` | `/usr/bin/nize`, readable as `angela` via group `www3` |
| `0xC` | `8===CISqRtRjnvQbzcRWfCqe===D~~` | `/pwned/lucia/dict.txt` |
| `0xE` | `8===tPGClekAvQKSYthnLiwz===D~~` | `PATCH /method.php` |
| `0xH` | `8===skQEDuHXLkIUVlPqZqyE===D~~` | `/pwned/hacker/...` |
| `0xI` | `8===lTNBuXYOtmHXChIAsLcz===D~~` | `/pwned/violin/flag.txt` |
| `0xK` | `8===xKmPDsJSKpHLzkqKXyjx===D~~` | MySQL `venus.people`, row `35 \| haha` |
| `0xR` | `8===nyqRAOwkVRTiMYeePdes===D~~` | `/pwned/sky/.bash_history` |
| `0xW` | `8===KsRAuDDjwjbsukXNIAjI===D~~` | `/pwned/victoria/.bashrc` |

## 🗺️ Stage and Access Findings

- `/pwned` contained 50 stage users plus `hacker`, `executor`, and `violin`.
- `/pwned/executor` was `0750 root:executor`; `executor1.sh` was executed by
  root cron as uid `1001 (executor)`.
- `executor` had no usable password, group, or key path. SSH, `su`, `sg`, and
  known-key attempts failed.
- `/free` was owned by `executor`; its contents were not stable or readable.
- The `iris` private key was shared with `violin`; `/pwned/violin/flag.txt`
  held hidden `0xI`.
- Exim 4.98.2 was present setuid root, but `${run}` dropped to uid `1000` and
  `${readfile}` could not read `/etc/shadow`, `/var/mail/mail`, or `/root`.
- Sudo 1.9.16p2 had only `anna -> (natalia) NOPASSWD: /bin/bash`;
  CVE-2025-32463 was patched.
- Doas allowed only `denise` as `zora`.
- PHP sources under `/var/www/html` were `www-data`-only; LFI and backup
  probes failed.
- `/var/mail/mail` was `0600 mail:mail`; `dotlockfile` dropped its effective
  group and could not read it.
- MySQL exposed only hidden `0xK`; `FILE` was unavailable and
  `secure_file_priv` was `NULL`.
- Hidden flags followed a pattern of root-owned, group-readable files for the
  intended user; `0xA` was readable only through supplementary group `www3`.

## ⚠️ Current Limitations

- Nine hidden slots remain unresolved.
- `/pwned/executor` and `/root` remain unreadable.
- No root shell was obtained.
- Exim, sudo, doas, PHP source disclosure, mail spool access, and MySQL
  `FILE` access were all tested and did not produce a privilege boundary.
- No known carrier remains in user homes, web output, DNS, visible MySQL
  data, or the checked public material.

The strongest unresolved path is the executor/root boundary. The hidden-flag
pattern suggests the remaining values are likely root-owned and group-readable
inside `/pwned/executor` or the root filesystem, but the required credential
or group transition was not recovered.

## 🔬 Methodology and Tooling

| Category | Tools / Techniques |
| --- | --- |
| Reconnaissance | Port scanning, service fingerprinting, web enumeration |
| Access | SSH, shared-key reuse, credential validation |
| Linux enumeration | SUID/SGID, sudo, doas, cron, group ownership, file scans |
| Web | PHP source review, method tampering, LFI/backup probes |
| Data | MySQL enumeration, mail spool checks, Exim behavior testing |
| Evidence | Stage notes, hidden-flag table, command transcripts |

## 🛡️ Recommendations

1. Remove shared private keys and cross-account trust.
2. Restrict executor scripts to the minimum required identity and audit
   root-cron wrappers.
3. Remove or patch setuid helpers that retain unnecessary privileges.
4. Restrict sudo/doas to fixed, non-interactive commands.
5. Keep hidden-flag files outside service-account home directories.
6. Audit group-readable secrets and supplementary group memberships.
7. Disable MySQL `FILE` and unnecessary web-server file reads.

## 📎 References

- [HackMyVM Venus lab](https://hackmyvm.eu/hmvlabs/venus)
- [HackMyVM platform](https://hackmyvm.eu)

*Assessment and documentation by vulnquest58. Status: partial; 50/50 visible
flags and 8/17 hidden slots, with every discovered flag submitted and accepted.*

- Source writeup and evidence notes: private repository (available on request)
