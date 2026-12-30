---
layout: page
title: "Hades - HMVLabs Chapter 2 Writeup"
subtitle: "A 50-stage Debian 13 privilege-escalation laboratory with an 11-slot hidden-flag layer: 50/50 visible flags and 8/11 hidden slots submitted and accepted."
permalink: /labs/writeups/hmvlabs/hades/
platform: "HackMyVM Labs"
machine_name: "Hades"
difficulty: "N/A"
os: "Debian 13 (trixie)"
---

## 🚩 Engagement Overview

| Field | Value |
| --- | --- |
| Platform | HackMyVM / HMVLabs |
| Lab | Hades - Chapter 2 |
| Host | `hades.hackmyvm.eu` |
| Port | `6666` |
| Initial account | `hacker` / `begood!` |
| Operating system | Debian 13 (trixie), Linux kernel 6.12 |
| Assessment type | Authorized CTF laboratory assessment |
| Visible flags | 50/50 submitted |
| Hidden flags | 8/11 slots submitted and accepted (all discovered) |
| Remaining hidden slots | `[0xD]`, `[0xO]`, `[0xY]` |
| Root shell | Not obtained |
| Primary evidence | `[private evidence archive]` |

> Hidden-flag status was re-verified against the authenticated HMV portal on
> 2026-12-30: all eight discovered slots are complete and no discovered hidden
> flag remains unsubmitted.

## 🧭 Executive Summary

Hades is a 50-stage Linux privilege-escalation laboratory. The assessment began
with the published `hacker` account and progressed through 50 named users, each
stage exposing the next credential or flag through a deliberately vulnerable
helper, weak configuration, credential reuse, or data-analysis challenge.

All 50 visible flags were recovered and submitted. The hidden-flag layer was
also enumerated: the HMV portal exposes 11 hidden slots and 8 are submitted
and marked complete, including both duplicate `[0xI]` slots. Three hidden
slots remain unresolved: `[0xD]`, `[0xO]`, and `[0xY]`. The strongest known
candidate carriers are
`/etc/gss/terminator` (`0640 root:maritrini`), the protected Gemini content
directory, and the unreadable executor/root paths. No root shell was obtained
during this assessment. The remaining work requires a new privilege boundary,
not additional flag-pattern searching.

**Overall result:** 50/50 visible flags, 8/11 hidden slots submitted and accepted, no root access.

## 🧠 Attack Chain

1. **Initial access** with the published `hacker` account.
2. **Stage progression** by abusing custom SUID/SGID helpers, sudo
   misconfigurations, command injection, unsafe environment handling, and
   credential reuse.
3. **Data-analysis stages** covering FTP, PHP magic hashes, steganography,
   audio/SSTV, KeePass recovery, pcap analysis, and SSH key extraction.
4. **Privilege-boundary stages** covering primary-group transitions, filtered
   file readers, terminal messaging, and group-owned credentials.
5. **Hidden-flag enumeration** across readable filesystems, protected group
   files, the HMV portal, and service-specific data sources.
6. **Outstanding boundary**: `maritrini`, `gemini`, `executor`, and `root`
   remain inaccessible from the current footholds.

## 🗺️ Stage Matrix

The complete stage notes and extraction output are retained in
`[private evidence archive]` and `[private evidence archive]`.
The following matrix records the validated path and visible flag for every
numbered stage.

| Stage | User | Technique | Visible flag |
| ---: | --- | --- | --- |
| 01 | `acantha` | SUID/SGID `/opt/gift_hacker` shell; `guess` PIN `5880` | `^CaEuVJtJjaCwZtuuAFD^` |
| 02 | `alala` | SUID pager `!` shell escape in `read` | `^gTdGmkwhDrCqKrDQpxH^` |
| 03 | `althea` | Command injection in `lsme` file checker | `^btDtPAPzSiXmoHItpqX^` |
| 04 | `andromeda` | `PATH` hijack in SUID `uid` | `^xzsHGrOeNctIZLGKzWq^` |
| 05 | `anthea` | `MYID` environment/ASCII conversion in `obsessed` | `^AcFLuAjhydNKIkPoFLL^` |
| 06 | `aphrodite` | `HOME` command injection in `homecontent` | `^fmPlsDByrwmEpRAKgeP^` |
| 07 | `ariadne` | `sudo -u arete /bin/cp` file-read primitive | `^FuGFaFNhtKNxUInxAtd^` |
| 08 | `arete` | `sudo -u artemis /sbin/capsh --` GTFOBins escape | `^qmrrbGUXLTqLFDyCDlx^` |
| 09 | `artemis` | Restricted-shell helper discloses next password | `^SegGdzPgnNdGAmKjnsa^` |
| 10 | `asia` | `sudo -u asteria /usr/bin/python3` GTFOBins escape | `^ngXdULWFWKCGtgxAQNv^` |
| 11 | `asteria` | PHP loose-comparison magic hash in `sihiri.php` | `^xSRhIftMsAwWvBAnqNZ^` |
| 12 | `astraea` | SSH banner hidden flag; FTP visible flag | `^nqTHTzMzDPDJrKPCfVR^` |
| 13 | `atalanta` | SUID `weird` writes to attacker-controlled `$HOME` path | `^XXZbDJTQQWCHJWTGeOw^` |
| 14 | `athena` | `sudo -u aura /bin/bash -c /pwned/aura/auri.sh` prompt abuse | `^oGwmbNYdtHwJgznZdur^` |
| 15 | `aura` | Execute-only `numbers` sequence oracle | `^YFMNmPnlKNpnWiYOhYy^` |
| 16 | `aegle` | `sudo -u calliope /bin/cat` file-read primitive | `^XCwOqgVvWpDVwPVVUJa^` |
| 17 | `calliope` | `mesg y` enables `writeme` message disclosure | `^rFWOMwBJDidqSNtEJGJ^` |
| 18 | `calypso` | SSTV audio decoding of `cassy.wav` | `^pssqdorRTYuTKuQBOYd^` |
| 19 | `cassandra` | Base64-encoded credential note | `^lntvcYNlazEljOyZYKz^` |
| 20 | `cassiopeia` | `sudo -u clio` restricted `differences.sh` | `^GyWbcpEpqMsqMsjilzX^` |
| 21 | `clio` | GECOS "lastname" credential in `/etc/passwd` | `^XUJbvPwAZYgoUgkpeSv^` |
| 22 | `cybele` | PNG bit-plane steganography | `^bTsTIOmJELcaxEiIaCA^` |
| 23 | `cynthia` | SSH tunnel to local Gemini service on port 1965 | `^ZRSCKeYYlHkCEiHsEOI^` |
| 24 | `daphne` | `mktemp` race with pre-created `/tmp` names | `^ieOhnUKZlYZSSrIPgaJ^` |
| 25 | `delia` | Terminal encoding failure; decimal ASCII flag | `^QfaHPyEqMepsOdMxQCQ^` |
| 26 | `demeter` | `sudo -u echo /usr/bin/ptx` file-read primitive | `^JiviWHRVRZLSfjBuwAi^` |
| 27 | `echo` | WAV spectrogram credential disclosure | `^abeDeOxlPMAABepeBHy^` |
| 28 | `eos` | KeePass database extraction and master-password cracking | `^OsoLytPlXEjvinhCNyy^` |
| 29 | `gaia` | Group password `powah` and `newgrp` | `^NWelryzwJowjEaDWEiY^` |
| 30 | `halcyon` | HTTP parameter brute force against `req.php` | `^YBkkiwOiBVdzLnxXPdU^` |
| 31 | `hebe` | Local listener discovery; IRC on `127.0.0.1:6667` | `^BAWnwGCghvcBbbRcZVd^` |
| 32 | `hera` | `.bash_history` hidden flag; `/usr/hera` credential; SSH key | `^GaIAyNGsSRYClSuzVLX^` |
| 33 | `hermione` | `newgrp beast` primary-group transition | `^dLcEkLNgdDvOlxtPhjh^` |
| 34 | `hero` | SUID/SGID `cleaner` changes primary group to `her0` | `^KUEUoYgCWKlUTpywGeK^` |
| 35 | `hestia` | SUID `less` as `ianthe`; group-owned files | `^mIZKIDJYZQDogbkwRGy^` |
| 36 | `ianthe` | `Origin`/host authorization bypass on `irene_auth.php` | `^SdoibXIPAdqIdzDrYId^` |
| 37 | `irene` | SUID `hatechars` filtered reader bypass | `^ZACnrFArVosWGJNfPkN^` |
| 38 | `iris` | `w3m`/kore-owned file discovery | `^xXcULtRBXxcHIUVxtXT^` |
| 39 | `kore` | `ffmpeg`/leda-owned file discovery | `^FEYohPSMjrxKzdLNxkQ^` |
| 40 | `leda` | `sudo -u maia /usr/bin/espeak` reads `/etc/maia.txt` | `^wHseqgzsZUNyruSnxnl^` |
| 41 | `maia` | Broken PNG signature repair | `^GWsDBTCiXdZDNtRzVGt^` |
| 42 | `nephele` | `/etc/hosts` local-domain pivot | `^oSiWofNrDjNWbcAqMAx^` |
| 43 | `nyx` | `sudo -u pallas /usr/bin/conky` file-read configuration | `^BdYvJtfaTyfaliZPBkG^` |
| 44 | `pallas` | `sudo -u pandora /usr/bin/qrencode` file-read primitive | `^irzKewMCfnhnIMTCJlW^` |
| 45 | `pandora` | SUID `getty --issue-file` reads `/etc/pene.conf` | `^pjDuPNQVgyhgigOIiwm^` |
| 46 | `penelope` | `request.php` GET credential validation | `^OGaiNcpusBXCHrDZjwN^` |
| 47 | `phoebe` | `sudo -u rhea /usr/bin/convert` file-read primitive | `^CrsphcuWGgjhlBYXhzQ^` |
| 48 | `rhea` | pcap HTTP stream export; `id.zip` and `id_rsa` | `^WjwTEPwuQiQihkrexbg^` |
| 49 | `selene` | SSH key recovered from pcap | `^VgZLrvZyzGYvqegkslh^` |
| 50 | `maria` | Hera SSH key reuse via `authorized_keys` | `^zBKjbLoxNAQFKeouNnm^` |

## 🏴 Hidden Flag Inventory

The official HMV portal displays 11 hidden slots, including two `[0xI]`
slots. Eight slots are submitted and marked complete on the portal; three
remain unresolved. Every discovered hidden flag is recorded below and is
accepted on the platform.

| Slot | Status | Value / carrier |
| --- | --- | --- |
| `[0x!]` | Complete | `^AvzutwxEYLasCAiUMBLA^` - `/pwned/maria/.loca1` |
| `[0xD]` | **Pending** | Candidate: `/etc/gss/terminator` (`0640 root:maritrini`) |
| `[0xI]` | Complete | `^LVFcQoSJeZgUltXJKnpZ^` - hera `.bash_history` |
| `[0xI]` | Complete | Duplicate slot accepted during hidden-flag submission |
| `[0xM]` | Complete | `^OCbFzMIKPQOZQMEUKwEi^` - calliope `writeme` |
| `[0xN]` | Complete | `^hXwcPHoLKyHdreglfUwz^` - `/usr/sbin/iv` |
| `[0xO]` | **Pending** | Candidate: protected Gemini content / `.loca1` |
| `[0xR]` | Complete | `^qyloTgFufWJZOENtblds^` - `/etc/w3m/ga` |
| `[0xS]` | Complete | `^KssHQIAFsxUamecyXIUk^` - astraea SSH login banner |
| `[0xU]` | Complete | `^OoiCoZakgkjQnaUoqHli^` - `/usr/sbin/rmm` |
| `[0xY]` | **Pending** | Candidate: `/pwned/executor` or `/root` |

### Outstanding Hidden-Flag Surface

- `/etc/gss/terminator` - `0640 root:maritrini`, 23 bytes. The file is in the
  unprotected `/etc/gss` directory but is readable only by group
  `maritrini`. No maritrini group password or membership path was found.
- `/pwned/gemini` - `0770 root:gemini`; the Agate server hides dotfiles and
  returns `52 If I told you, it would not be a secret.` for `/.loca1` and
  traversal variants.
- `/pwned/executor` - `0700 executor:executor`; no executor credential, key,
  or group password was recovered.
- `/root` - `0700 root:root`; no root shell was obtained.
- `/etc/init.d/gemini` - `0750 root:root`; unreadable service script.

The remaining flags are not ordinary 23-byte group-readable files elsewhere
on the filesystem. A complete filesystem scan for 23-byte files outside the
protected paths returned only the known hidden-flag carriers.

## 🔬 Methodology and Tooling

### Reconnaissance

- Service banner and SSH authentication testing.
- Account, group, home-directory, and process enumeration.
- SUID/SGID and file-capability inventory.
- Sudo rule enumeration with `sudo -l`.
- World-readable and group-readable file scans.
- 23-byte file scan for hidden-flag patterns.
- Flag-regex scans for the Hades format `^[A-Za-z0-9]{20}^`.
- Inspection of `/etc/passwd`, `/etc/group`, `/etc/gshadow` metadata,
  `/proc`, cron, service configuration, and web roots.

### Exploitation

- Custom SUID/SGID helper analysis with `strings`, `file`, `strace`, and
  controlled environment manipulation.
- GTFOBins-style sudo escapes (`cp`, `capsh`, `python3`, `cat`, `ptx`,
  `espeak`, `conky`, `qrencode`, `convert`, `bash -c`).
- Command injection in file-check, home-listing, and prompt-driven helpers.
- Primary-group transitions with `newgrp` and custom SUID group changers.
- Credential reuse and SSH `authorized_keys` relationships.
- Steganography, SSTV, spectrogram, KeePass, pcap, and QR analysis.

### Evidence Handling

All stage notes, command transcripts, downloaded artifacts, public-research
material, and extraction outputs were moved without filtering to:

```text
# private evidence archive (not published)
```

The stage matrix was generated with:

```bash
# private evidence archive (not published)
```

This utility parses the local stage Markdown, emits
`reports/hades_stages.json`, and creates `reports/hades_stage_matrix.md`.
It performs no network activity and does not modify source evidence.

## 🧪 Notable Technical Findings

### 1. Custom SUID/SGID Helpers

The lab repeatedly exposes a stage user through a small helper that changes
its effective identity and then performs an unsafe action. Examples include
`gift_hacker`, `read`, `lsme`, `uid`, `obsessed`, `homecontent`, `weird`,
`cleaner`, `hatechars`, `less`, `getty`, `w3m`, and `ffmpeg`.

The recurring control failure is that the helper either:

- invokes a command through `PATH`, `HOME`, `SHELL`, or another environment
  variable the caller controls;
- passes user input to a shell without sanitization;
- reads an arbitrary file under its elevated identity; or
- changes the caller's primary group and then exposes group-readable data.

### 2. Sudo GTFOBins Exposure

The `sudo -l` rules are narrow but individually sufficient for lateral
movement:

```bash
sudo -u arete /bin/cp /pwned/arete/flagz.txt /dev/stdout
sudo -u artemis /sbin/capsh --
sudo -u asteria /usr/bin/python3 -c 'import os; os.system("/bin/bash")'
sudo -u echo /usr/bin/ptx -w 5000 /pwned/echo/flagz.txt
sudo -u maia /usr/bin/espeak -qXf /etc/maia.txt
sudo -u pallas /usr/bin/conky -c /var/tmp/temp.conf
sudo -u pandora /usr/bin/qrencode -r /pwned/pandora/flagz.txt -o /var/tmp/temp_png
sudo -u rhea /usr/bin/convert /pwned/rhea/flagz.txt /var/tmp/out.png
```

### 3. Credential and Key Reuse

Hera's readable private key is trusted by Maria's `authorized_keys`. This
bypasses Maria's password entirely and is the final numbered-stage path. The
same pattern appears in the rhea pcap, where an HTTP transfer contains the
Selene key.

### 4. Data-Analysis Stages

Later stages move beyond Linux privilege escalation into evidence analysis:

- SSTV audio decoding;
- WAV spectrogram reading;
- PNG bit-plane inspection;
- broken PNG signature repair;
- KeePass hash extraction and wordlist recovery;
- HTTP object export from a pcap;
- QR rendering as a file-read primitive.

## ⚠️ Current Limitations

- Three hidden slots remain unresolved.
- The `maritrini`, `gemini`, and `executor` accounts were not compromised.
- No root shell was obtained.
- The official HMV portal exposes only hidden-slot labels and completion
  state, not values or hints.
- Public writeups were not used as a solution source; local copies of
  third-party research were moved with the evidence archive but were not
  treated as authoritative.

## 🛡️ Recommendations

For lab authors and defenders, the recurring weaknesses suggest the
following hardening priorities:

1. Remove unnecessary SUID/SGID bits and replace with narrowly scoped
   services.
2. Sanitize `PATH`, `HOME`, `SHELL`, `IFS`, and other environment variables
   before privileged execution.
3. Replace `system()`/shell command construction with direct `execve` calls
   and fixed argument vectors.
4. Restrict sudo rules to non-interactive, non-file-reading commands; avoid
   pagers, interpreters, converters, and archive tools.
5. Audit primary-group transitions and group-readable secret files.
6. Separate hidden-flag data from service-account home directories.
7. Remove reusable private keys and prohibit cross-account
   `authorized_keys` trust.

## 📎 References

- [HackMyVM Hades lab](https://hackmyvm.eu/hmvlabs/hades)
- [HackMyVM platform](https://hackmyvm.eu)

*Assessment and documentation by vulnquest58. Status: partial; 50/50 visible
flags and 8/11 hidden slots submitted and accepted.*

- Source writeup and evidence notes: private repository (available on request)
