---
layout: page
title: "KeePass Vault - HackMyVM Writeup"
subtitle: "Challenge 041 ships a KeePass database (Challenge.kdbx, KDBX 3.1) inside a ZIP."
permalink: /ctf/writeups/challenges/misc/041-keepass-vault/
category: misc
challenge_name: "KeePass Vault"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #041 — KeePass Vault
- **Category:** Misc
- **Author:** @eMVee
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{EasyPeasyMoney}`

Challenge 041 ships a KeePass database (`Challenge.kdbx`, KDBX 3.1) inside a
ZIP. The master password is weak and cracks quickly; opening the vault exposes
a single entry whose password field is the flag. The entry notes claim "the
password is the flag", which is true only of the entry's stored password, not
of the vault's master password.

---

## 📝 Description

The challenge page states:

> Download the file and find the flag.

and links `041.zip`, which contains `Challenge.kdbx`.

---

## 🔍 Analysis

### Container triage

The database starts with the KeePass signature `03 d9 a2 9a 67 fb 4b b5` and
declares KDBX version 3.1. The file is only 1,662 bytes, so the vault content
is tiny - typically a single group and one or two entries.

### Master password recovery

KeePass derives its encryption key from the master password with a configurable
transformation (AES rounds plus SHA-256). A password such as `amigos` falls to
an offline dictionary/rule attack immediately; a public writeup mirrors the
same result using a keepass2john-style extraction (hash mode 13400) and a
cracking tool. With the master password recovered, the vault decrypts to XML.

### Vault contents

The database contains one entry:

- Title: `Loot`
- Username: `Flag`
- Password: `HMV{EasyPeasyMoney}`
- URL: `https://www.hackmyvm.eu`
- Notes: `The password is the flag!`

The note is a hint about which field matters: the entry password, not the
vault password.

---

## 💡 Solution / Approach

### Solver

`tools/solve_041.py` extracts `Challenge.kdbx` from the bundled
`artifacts/041.zip` into a temporary directory and opens it with the recovered
master password `amigos` using `pykeepass`. It prints every entry field and
selects the `HMV{...}` value. An explicit `--password` option allows testing
other candidates.

Requires `pykeepass`:

```powershell
pip install pykeepass
python tools\solve_041.py
```

### Output

```
[*] master password : amigos
[*] entry : Loot
    user  : Flag
    pass  : HMV{EasyPeasyMoney}
    url   : https://www.hackmyvm.eu
    notes : The password is the flag!
[+] FLAG  : HMV{EasyPeasyMoney}
```

### Reliability Notes

This flag is recorded as `source-reported` in the local flag master. The
master password `amigos` was recovered by offline cracking, and the solver
replays the vault decryption with it; the flag is read directly from the entry
password field. The value matches the published entry. No live submission was
performed. The one external dependency is `pykeepass`; the challenge itself
remains solvable with any KeePass-compatible client plus a cracked password.

### Flag

```
HMV{EasyPeasyMoney}
```

---

## 📚 Lessons Learned

- Password managers concentrate risk: one weak master password exposes every
  stored secret at once.
- KeePass databases are fully offline targets - verifier-based cracking has no
  rate limit or lockout.
- Read entry notes as hints, but trust the fields: the flag lives in the
  stored password, not in the vault password.
- Prefer long, high-entropy master passwords protected by a strong KDF
  configuration; `amigos` fails both tests.

---

## 🧾 Evidence

- Solver: `tools/solve_041.py`
- Bundled artifact: `artifacts/041.zip`
- Working copy of the database: `[private evidence archive]`
- Third-party corroboration: `[private evidence archive]`
- Raw challenge page: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/041`
- Download: `https://downloads.hackmyvm.eu/challenges/041.zip`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/041-KeePass-Vault)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
