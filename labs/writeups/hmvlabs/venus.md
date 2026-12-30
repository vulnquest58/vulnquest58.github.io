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
| Visible flags | 50/50 submitted and accepted (full inventory below) |
| Hidden flags | 8/17 slots submitted and accepted (all discovered) |
| Remaining hidden slots | `0xD`, `0xF`, `0xL`, `0xN`, `0xO`, `0xP`, `0xU`, `0xV`, `0xY` |
| Root shell | Not obtained |
| Primary evidence | `[private evidence archive]` |

> Hidden-flag status was re-verified against the authenticated HMV portal on
> 2026-12-30: all eight discovered slots are complete and no discovered hidden
> flag remains unsubmitted.

## 🧭 Executive Summary

Venus is a 50-stage Linux laboratory with an additional hidden-flag layer.
The visible stage chain was completed and all 50 visible flags were accepted;
their full inventory is recorded below. The hidden layer remains partial.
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

## ✅ Visible Flag Inventory

All 50 visible stage flags were submitted and accepted (`50/50`). Each flag
was read from the `flagz.txt` file of the corresponding account after pivoting
from the initial `hacker` account through the stage chain.

| # | Account | Visible flag |
|---:|---|---|
| 1 | `sophia` | `8===LUzzNuv8NB59iztWUIQS===D~~` |
| 2 | `angela` | `8===SjMYBmMh4bk49TKq7PM8===D~~` |
| 3 | `emma` | `8===0daqdDlmd9XogkiHu4yq===D~~` |
| 4 | `mia` | `8===FBMdY8hel2VMA3BaYJin===D~~` |
| 5 | `camila` | `8===iDIi5sm1mDuqGmU5Psx6===D~~` |
| 6 | `luna` | `8===KCO34FpIq3nBmHbyZvFh===D~~` |
| 7 | `eleanor` | `8===Iq5vbyiQl4ipNrLDArjD===D~~` |
| 8 | `victoria` | `8===NWyTFi9LLqVsZ4OnuZYN===D~~` |
| 9 | `isla` | `8===ZyZqc1suvGe4QlkZHFlq===D~~` |
| 10 | `violet` | `8===LzErk0qFPYJj16mNnnYZ===D~~` |
| 11 | `lucy` | `8===AdCJ4wl8pmbhi770Xbd3===D~~` |
| 12 | `elena` | `8===st1pTdqEQ0bvrJfWGwLA===D~~` |
| 13 | `alice` | `8===Qj4NNWp8LOC96S9Rtgrk===D~~` |
| 14 | `anna` | `8===5Y3DhT66fa6Da8RpLKG0===D~~` |
| 15 | `natalia` | `8===JWHa1GQq1AYrBWNXEJrH===D~~` |
| 16 | `eva` | `8===22cqk3iGkGYVqnYrHiof===D~~` |
| 17 | `clara` | `8===EJWmHDEQeEN1vIR7NYiH===D~~` |
| 18 | `frida` | `8===Ikg2qj8KT2bGJtWvR6hC===D~~` |
| 19 | `eliza` | `8===zwWIPyDf2ozwVhCTxm1I===D~~` |
| 20 | `iris` | `8===ClrdWOqlZ1vL61zSk9Va===D~~` |
| 21 | `eloise` | `8===57CzBLKaEq2N8YBFRu31===D~~` |
| 22 | `lucia` | `8===5Sr2pqeVTmn8RaaPmTPE===D~~` |
| 23 | `isabel` | `8===Md2CU83GtVfouhm9U0AS===D~~` |
| 24 | `freya` | `8===m1rRSv2pdm3sBGmgidul===D~~` |
| 25 | `alexa` | `8===12ALP3eLlJ1GrTBxwJQM===D~~` |
| 26 | `ariel` | `8===lqTeJ1msxhNjNJCptxmZ===D~~` |
| 27 | `lola` | `8===TMYRw853hx8yKRocFMgM===D~~` |
| 28 | `celeste` | `8===TrdsvMy99slFZtd4Cy4Q===D~~` |
| 29 | `nina` | `8===VwICIymoA1DczWJau1sG===D~~` |
| 30 | `kira` | `8===rJun2WyeuGIvabWQvJko===D~~` |
| 31 | `veronica` | `8===iSSeKzoDXsKy8WPuqNPg===D~~` |
| 32 | `lana` | `8===um3Hno2AsjFjuLWsfmDj===D~~` |
| 33 | `noa` | `8===HUNGevKdeKwcCvJru1CC===D~~` |
| 34 | `maia` | `8===nu8IDScKFAXVcnFutKtG===D~~` |
| 35 | `gloria` | `8===RZIkEtaEp18tLslTopJj===D~~` |
| 36 | `alora` | `8===NSe78N2lM7IbvHzvrC0G===D~~` |
| 37 | `julie` | `8===Iwe1QpxTcx0A8Uusqjfe===D~~` |
| 38 | `irene` | `8===c9hgLkLGzsNw7mB3VEr4===D~~` |
| 39 | `adela` | `8===86XGXQefUeV2eEdrUzxx===D~~` |
| 40 | `sky` | `8===8T2IE4fNIvbs8sh1lnew===D~~` |
| 41 | `sarah` | `8===nLCR949OMr4pLhMepKCM===D~~` |
| 42 | `mercy` | `8===pBpnZCBSELaY0xQJ8YAY===D~~` |
| 43 | `paula` | `8===2pwlvMk65rw81lymKLJE===D~~` |
| 44 | `karla` | `8===SARQC95X3AWK9K4BBTMJ===D~~` |
| 45 | `denise` | `8===uMXbjLdQde2iQFoWc8zf===D~~` |
| 46 | `zora` | `8===hhp0gFTIaedSX3faXDqP===D~~` |
| 47 | `belen` | `8===FzDIkqJtVgyQYfRVGH1r===D~~` |
| 48 | `leona` | `8===jObs3nfIJG4dDtxhWuKg===D~~` |
| 49 | `ava` | `8===7XsGiUHUZNouh6K6CyY2===D~~` |
| 50 | `maria` | `8===ZLNu1CHYSYf0PvkK2iqS===D~~` |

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
