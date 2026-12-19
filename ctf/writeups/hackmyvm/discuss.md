---
layout: page
title: "Discuss - HackMyVM Writeup"
subtitle: "Complete walkthrough of an exposed Discuz! authkey, backup export/import race to admin, plugin-import LFI, and a weekly cron rsync root escalation"
permalink: /ctf/writeups/hackmyvm/discuss/
platform: hackmyvm
machine_name: "Discuss"
difficulty: Medium
os: Linux
---

## Machine Information

<div class="hmv-info-card">
  <div class="hmv-card-header">
    <div class="htb-header-left">
      <img src="{{ page.avatar_url | default: ('/assets/images/machines/' | append: page.machine_name | downcase | replace: ' ', '-' | replace: '_', '-' | append: '.png') | relative_url }}" alt="Discuss" class="hmv-avatar-glow" onerror="this.src='{{ '/assets/images/logo.png' | relative_url }}';" />
      <div>
        <h3 class="hmv-machine-title">Discuss</h3>
        <span style="font-size: 0.85rem; color: var(--text-secondary);">Linux</span>
      </div>
    </div>
    <span class="hmv-diff-badge medium">MEDIUM</span>
  </div>

  <div class="hmv-meta-row" style="grid-template-columns: repeat(4, 1fr);">
    <div class="hmv-meta-col">
      <span class="hmv-meta-label">Platform</span>
      <span class="hmv-meta-val orange">HackMyVM</span>
    </div>
    <div class="hmv-meta-col">
      <span class="hmv-meta-label">OS</span>
      <span class="hmv-meta-val">Linux</span>
    </div>
    <div class="hmv-meta-col">
      <span class="hmv-meta-label">Difficulty</span>
      <span class="hmv-meta-val">Medium</span>
    </div>
    <div class="hmv-meta-col">
      <span class="hmv-meta-label">IP Address</span>
      <span class="hmv-meta-val" style="font-family: monospace; font-size: 0.95rem;">DHCP</span>
    </div>
  </div>
</div>

## Attack Path Overview

```mermaid
flowchart TD
    A["Recon: OpenSSH 22, Apache 80, MariaDB 3306; Discuz! X5.0.2 on Alpine"] --> B["GET /backup.txt~ leaks 64-character security.authkey"]
    B --> C["Sign method=export for api/db/dbbak.php; download SQL dump"]
    C --> D["Admin MD5 and username recovered from UID 1 row"]
    D --> E["Crafted username plus backup import races login into admin session"]
    E --> F["Upload PHP-in-PNG via nav icon; duplicate pluginvarid imports traversal and enables it"]
    F --> G["Plugin include writes data/sh.php; read /opt/.pass"]
    G --> H["SSH as kiana reads user flag; sudo date controls weekly root backup timing"]
    H --> I["Symlink /tmp/backup_DATE to /etc; root rsync makes /etc web-writable"]
    I --> J["Stage helper replaces /etc/shadow; SSH as root reads flag; artifacts restored"]
```

> [!NOTE]
> Discuss is a Medium HackMyVM Linux machine by `Sublarge`. The web chain
> combines a target-specific Discuz! configuration leak with the published
> KIS-2026-09/10/11 research: a backup export/import race yields an admin
> session, and a plugin-import path traversal turns an uploaded PNG into PHP.
> The machine-specific root path uses `kiana`, a world-readable credential, and
> a weekly root rsync cron that can be aimed at `/etc`. All credentials and
> session values are redacted; evidence is text-based.

---

## Phase 1: Reconnaissance & Enumeration

### 1. Target and Services

The OVA was imported as `Discuss-HMV` on the `192.168.56.0/24` VirtualBox
host-only network:

| Field | Value |
|-------|-------|
| IP address | `192.168.56.109` (DHCP) |
| Hostname | `Discuss` |
| OS | Alpine Linux edge (`3.24.0_alpha20260127`) |
| Kernel | `7.1.5-0-stable` x86_64 |
| Web stack | Apache/2.4.67 (Unix), PHP/8.4.23, Discuz! `X5.0.2.Open Release 20260701` |
| Database | MariaDB `11.8.8-MariaDB`, TCP/3306 with host ACL |
| Virtual machine | `Discuss-HMV` |

The WSL environment could not route to the Windows host-only adapter, so full
TCP discovery was run from Windows with a pure-Python asyncio connect scanner:

```text
22/tcp open
80/tcp open
3306/tcp open
Scanned 65535 ports in 33.64s
```

This was a full TCP reachability scan, not an Nmap service scan. Live banners
and response headers identified:

| Port | Service | Observation |
|------|---------|-------------|
| 22/tcp | OpenSSH `10.3` | Password authentication available |
| 80/tcp | Apache/2.4.67 / PHP/8.4.23 | Discuz! forum with Chinese-language titles |
| 3306/tcp | MariaDB handshake | Rejected the host-only client as not allowed by its host ACL |

### 2. Webroot Discovery and the Leaked Backup

Directory indexes were exposed under `/data/`, `/api/`, `/source/`, and
`/install/`, while direct requests to PHP source and configuration files did
not disclose code. The decisive find was an editor backup left beside a config
file:

```http
GET /backup.txt~ HTTP/1.1
Host: 192.168.56.109

HTTP/1.1 200 OK
Server: Apache/2.4.67 (Unix)
Last-Modified: Tue, 07 Jul 2026 13:27:57 GMT
Content-Length: 103
```

The 103-byte response is a PHP configuration fragment:

```php
$_config['security']['authkey'] = '<64-character value redacted>';
```

This `security.authkey` is a 64-character alphanumeric key, not a 32-byte hex
digest. It was kept only transiently in private operator storage, never
included in logs or output, and was removed after validation.

### 3. Application Fingerprinting and Source Analysis

An error response identifies the build as Discuz!
`X5.0.2.Open Release 20260701`, newer than the May 2026 builds named in the KIS
advisories but still vulnerable to the tested chain. The relevant mechanics
were checked against official Discuz! X5 source:

- `source/function/function_core.php`: `authcode()` and `authcode_field()`.
- `source/app/admin/child/plugins/import.php`: plugin XML import and
  `pluginvarid` handling.
- `source/app/admin/child/plugins/enable_disable.php`: enabled-plugin include.
- `source/app/admin/child/nav/headernav.php`: navigation icon upload.
- `api/db/dbbak.php`: the upstream download contains only a six-byte `<?php`
  stub, so the live export/import behavior was observed over HTTP.

### 4. Database Export

The leaked authkey is sufficient to generate valid Discuz! authcodes offline.
Discuz! derives its encoding key from `md5(authkey)` split into two halves;
`authcode_field()` falls back to the global security authkey when no separate
key is supplied.

```text
plaintext: method=export&time=9999999999&
key:       leaked 64-character security.authkey (not printed)
query:     /api/db/dbbak.php?apptype=discuzx&code=<redacted authcode>
response:  backup SQL path under data/backup_*.sql
```

The export succeeded without an authenticated session and produced a
downloadable SQL dump of approximately 1.04 MB. Parsing the
`pre_common_member` / `common_member` insert for UID 1 revealed the
administrator identity and password representation:

```text
username: admin
password: 32-hex MD5 value stored in the dump as a 0x... hex literal (redacted)
```

The raw SQL dump was kept outside the published repository and removed after
archival.

---

## Phase 2: Initial Access - Race to Admin and Plugin LFI

The web-to-admin chain builds on Egidio Romano's (EgiX) KIS-2026-09/10/11
Discuz! X5.0 research. On this target the leaked authkey replaces the login
oracle used to obtain a backup token.

### 1. Export and Import Tokens

The same signed endpoint supports both export and import:

```text
method=export&time=9999999999&
method=import&time=9999999999&sqlpath=<dump-relative path>&
```

A freshly signed `method=import` request loads the attacker-downloaded dump back
into the database. The import drops and recreates tables, including
`common_member`. That drop creates the race window used next.

### 2. Crafted Registration and Race Window

A new account is registered with a username shaped from the recovered admin
MD5:

```text
<admin_md5>\t1\t<random token>
```

The registration flow accepts the value while validating it as an ordinary
username. Immediately after starting the database import, a login is attempted
with that username and the registration password.

If the login lands after `common_member` has been dropped but before it has been
recreated, Discuz! cannot find the user in `common_member` yet still finds the
registration row in `ucenter_members`. That special-status path constructs an
authentication token from stored username fields without a normal verified
password match. The decoded token supplies the admin MD5 as the password field
and UID `1` as the user ID, satisfying the session comparison for the real
administrator.

The result is an authenticated administrator session without recovering the
original plaintext password. The import must complete before the admin password
is changed.

### 3. Admin Password Rotation

Once the race succeeds, the admin account password is changed at:

```text
home.php?mod=spacecp&ac=account
```

The new value was generated locally with `secrets.token_hex(12)` and written
only to a temporary private output file with restrictive permissions during
validation; that file was removed afterward. The value is not included in this
article or the repository. Because the original plaintext was never known, the
rotated value is the final state of the account; this residual change is
disclosed rather than claiming full restoration.

### 4. PHP-in-PNG Upload and Plugin Import

The administrator control panel allows plugin XML import and navigation icon
uploads. Two handlers combine into local file inclusion:

1. Upload a PNG containing embedded PHP as the icon for navigation item `id=2`.
   `headernav.php` accepts it as an image without verifying that it is not also
   PHP. The file is stored under
   `data/attachment/common/cf/<random>.png`.
2. Import a small seed plugin with `pluginvarid=1337`.
3. Import a second plugin definition reusing `pluginvarid=1337`, with
   `directory` set to `../../data/attachment/common/cf/` and `enablefile` set to
   the uploaded PNG filename.

The duplicate `pluginvarid` raises a database exception during the second
import. Processing aborts before the traversal path is sanitized or the plugin
cache is finalized. Enabling the resulting plugin reaches the include in
`enable_disable.php`, which resolves the traversal path and includes the PNG as
PHP. The payload writes `data/sh.php`, a small command webshell that executes a
base64-encoded PHP operation from the `C` header after `chdir('..')`.

The anti-traversal check is not absent; it is bypassed by interrupting the
import at the duplicate-key exception before validation runs.

### 5. Foothold Enumeration

The webshell was used read-only to inventory the target as `apache`:

```text
uid=101(apache) gid=102(apache) groups=82(www-data),102(apache)
/etc/crontabs/root (permission denied to apache)
/usr/local/bin/backup_web.sh (root:root 755)
/opt/.pass (root:root 644, 17 bytes)
```

The raw webshell session was private operator evidence during the run, is not
reproduced here, and was removed after archival.

---

## Phase 3: Foothold and User Flag

`/opt/.pass` is world-readable and contains a 17-byte local password. Its value
is redacted. Using it for SSH as `kiana` succeeds:

```bash
ssh kiana@192.168.56.109
```

```text
uid=1000(kiana) gid=1000(kiana) groups=1000(kiana)
```

The account's home directory contains the user flag:

```bash
cat /home/kiana/user.txt
```

```text
flag{user-de67bd96047723460c88e845de4f9feb}
```

The raw file is 44 bytes including its trailing LF, SHA-256
`6d70d497a89b6d6dc1e3d8e146cd6c6edc8b56be0d480d422e1f24e747ffba2d`.

The user does not know a useful password for interactive `sudo`, but the
sudoers policy contains a narrow rule allowing `/bin/date -s`. That permission
is the key to the root path.

---

## Phase 4: Privilege Escalation - Root

### 1. Root Cron and Backup Script

The root crontab entry was visible during web-account enumeration:

```text
0 15 * * 3 root /usr/local/bin/backup_web.sh
```

`/usr/local/bin/backup_web.sh` is root-owned and executable:

```sh
#!/bin/sh
cd /var/www/localhost/htdocs
/usr/bin/rsync -avz ./ /tmp/backup_$(date +%Y%m%d)/
```

Every Wednesday at 15:00, root copies the current htdocs directory into a
date-named directory under `/tmp`. The script's destination is predictable and
under a directory writable by the web account.

### 2. Controlling the Timing Window

Kiana's sudo policy permits setting the system clock without a password:

```bash
sudo -S /bin/date -s <target-time>
```

The schedule helper computes the next Wednesday 14:58:05 from the target's
local clock, leaving a two-minute buffer before the 15:00 cron, and derives the
`%Y%m%d` backup tag. For example, on Saturday
`2026-12-19 22:30:15 +0800`, the next trigger is Wednesday
`2026-12-23 14:58:05 +0800`, producing tag `20261223`.

### 3. Symlink, Rsync, and Shadow Replacement

The webshell performs these steps as `apache`:

1. Creates `/tmp/backup_<date>` as a symlink to `/etc`.
2. Creates a hold directory under `/tmp`.
3. Moves all entries in `/var/www/localhost/htdocs` into the hold directory,
   leaving one stage PHP helper at the top of htdocs.
4. Uses `sudo -S /bin/date -s` as `kiana` to set the clock to 14:58:05 on the
   chosen Wednesday.
5. Waits for root cron at 15:00. `backup_web.sh` enters the nearly empty htdocs
   and runs `rsync -avz ./ /tmp/backup_<date>/`. The destination symlink
   resolves to `/etc`, and the recursive copy applies the source directory's
   ownership and permissions to it, leaving `/etc` writable by the web account
   (`apache:www-data`).
6. The stage helper is also copied into `/etc` and runs as `apache`. It moves
   `/etc/shadow` to a private backup name and writes a replacement containing a
   freshly generated SHA-512 crypt hash for `root`, mode `0600`.
7. SSH as `root` with the temporary password reads `/root/root.txt`. The
   credential exists only for the short interval before restoration.

### 4. Root Flag

```bash
cat /root/root.txt
```

```text
flag{root-7792ccbdde76aa615763d40dde1f0a7e}
```

The raw file is 44 bytes including its trailing LF, SHA-256
`b009bb431cbff5cc5fae58489971f0a247a4bc9d4f827a0db0af8d5ac9b9efcb`.

### 5. Why the Path Works

The escalation combines three primitives:

- The web account can create a symlink at the exact path used by a root cron.
- `kiana` can move the system clock far enough forward to trigger the weekly job
  without editing root cron.
- Root's `rsync -a` applies the source directory's ownership and mode to the
  symlink's destination, making `/etc` writable by the PHP account, which can
  then replace `/etc/shadow`.

No password hash is cracked and no original root password is recovered. The
temporary root credential is generated during the run and removed by restoring
the shadow backup.

---

## Phase 5: Cleanup and Target State

After both flags were captured and byte-verified, the chain was removed and the
modified files were restored.

| Item | Restoration / verification |
|------|----------------------------|
| `/etc` | Ownership and mode restored to `root:root 755`; mtime restored to `Oct 1 14:27` |
| `/etc/shadow` | Original file moved back; `root:shadow 640`, `Jul 7 22:07` |
| htdocs | Ownership, mode, and contents restored to `apache:www-data 775`; mtime is `2026-12-23 15:01:58 +0800` (see caveat below) |
| `backup.txt~` | Original 103-byte file restored; `root:root 644`, `Jul 7 21:27`; LF-normalized SHA-256 `b6aca5cbe1a0c0eee104370a990d38569a40cb8ee688d43f412751fec21163f6` |
| Navigation item 2 | Original values verified (`论坛`, `BBS`, `forum.php`, parent `0`, subtype `0`, etc.) and empty icon restored |
| Uploaded stager and webshell | `data/sh.php`, stage PHP, and uploaded icon removed; icon-related URLs return 404 |
| Test plugins | All plugin rows created by the chain deleted; plugin list returned to zero test rows |
| Backup artifacts | Exported `data/backup_*`, hold directories, `/tmp/backup_*`, and temporary shadow backup removed |
| Clock | Restored to current time after the cron trigger |
| Site | Home page returns HTTP 200 after htdocs restoration |
| Temporary root credential | SSH with the generated root password rejected after shadow restoration |
| Admin password | Rotated to a locally generated value; original plaintext was unknown and the replacement was not retained after validation |

Residual changes and caveats are recorded rather than hidden:

- `/etc` was restored with its original metadata. htdocs content, ownership,
  and mode were restored, but its final mtime is
  `2026-12-23 15:01:58 +0800`, not `Oct 1 13:52`: the final solver snapshot was
  taken after earlier interrupted validation and recovery attempts had moved
  the target clock into the simulated cron window. The `data` and `/tmp`
  directory mtimes also changed during activity. They do not contain secrets.
- `data/attachment/common/cf/` retains a 0-byte `index.html` placeholder from
  upload activity; the uploaded PNG was removed. This is disclosed as a
  residual artifact rather than verified original baseline content.
- The admin password is not restored to its original unknown plaintext. The
  rotated value was kept only transiently in private validation output, is not
  published, and must not be reused.
- The raw SQL export, session tokens, cookies, authkey, passwords, and temporary
  root material remained in private operator storage outside the repository and
  were removed after archival and validation.

No persistent shell, test plugin, webshell, backup export, cron edit, SSH key,
or SUID file remains on the target.

---

## Phase 6: Automated Exploitation

The companion package includes helpers and a full-chain solver:

| Tool | Purpose |
|------|---------|
| `discuss_authcode.py` | Authkey extraction, Discuz! authcode encode/decode, `_auth` cookie forgery helper, SQL UID 1 parsing, self-test |
| `discuss_captcha.py` | Optional PyTorch/Pillow CAPTCHA OCR or manual entry |
| `discuss_solver.py` | Full chain: leak, export, race or forged-authkey cookie, admin, plugin LFI, webshell, kiana, cron root, flags, cleanup |
| `scan_tcp.py` | Windows-side pure-Python full-TCP scanner |

From the package root, the default race mode with manual CAPTCHA needs no
model file:

```bash
python tools/discuss_authcode.py selftest
python tools/discuss_solver.py --host 192.168.56.109 --no-ocr \
  --output-dir /path/to/private/solver-run \
  --admin-password-out /path/to/private/admin_password.txt
```

The forged-`_auth` mode skips registration, the import race, and CAPTCHA while
still rotating the admin password and running the upload/plugin/root chain:

```bash
python tools/discuss_solver.py --host 192.168.56.109 --authkey-cookie --no-ocr \
  --root-timeout 180 \
  --output-dir /path/to/private/solver-run \
  --admin-password-out /path/to/private/admin_password.txt
```

Optional OCR uses a separately supplied checkpoint:

```bash
python tools/discuss_solver.py --host 192.168.56.109 \
  --ocr-model /path/to/ocr_model.pth \
  --output-dir /path/to/private/solver-run \
  --admin-password-out /path/to/private/admin_password.txt
```

The solver snapshots target metadata, refuses to overwrite a pre-existing
navigation icon, tracks only the plugins it creates, runs cleanup even on early
errors unless `--keep-artifacts` is set, and writes flags plus non-secret
summaries to the output directory.

Validation scope:

- `discuss_authcode.py selftest` passed, covering the fixed `_keys()` derivation
  vector, a fixed `ckey_length=4` authcode vector, round-trip encoding at
  `ckey_length` 0/4/16, tamper rejection, expiry, leak extraction, UID 1
  hex-row parsing, and forged-`_auth` helper checks (including rejection of the
  reversed `saltkey + authkey` derivation).
- The CAPTCHA helper completed an earlier live, non-mutating `action=check`
  against the target and returned `succeed`. The final solver run used
  `--authkey-cookie --no-ocr`, so it did not need the CAPTCHA path.
- Solver helpers were checked against captured pages: parsed navigation fields,
  UID 1 parsing, and weekly schedule calculation, including
  `2026-12-19 22:30:15 +0800` to `2026-12-23 14:58:05 +0800`, tag `20261223`.
- The original chain was executed and verified live through manual helpers and
  exact captured evidence. The packaged solver was later executed end-to-end
  against the live target in `--authkey-cookie --no-ocr --root-timeout 180`
  mode. It started `2026-12-19T16:27:54Z`, completed
  `2026-12-19T16:29:59Z`, reproduced both 44-byte flags, rotated the admin
  password, created and deleted plugin IDs `[13, 14]`, restored navigation ID 2,
  and verified `home_http=200`, `webshell_http=404`, `stage_http=404`,
  `uploaded_icon_http=404`, and `root_remaining_artifacts=[]`.
- Two earlier interrupted attempts exposed defects that were fixed and
  recovered before the final success: the post-htdocs-move check used the
  inaccessible webshell helper instead of the stage helper, and the old
  `14:59:05` window timed out waiting for cron. The solver now checks with the
  stage helper and schedules for `14:58:05` with a 180-second default root
  timeout. The recoveries left htdocs with the December 23 mtime disclosed in
  Phase 5. Exact validation chronology and caveats are in the companion
  package's `loot/solver_validation.txt`.

---

## Community-Reported Alternative Techniques

The original live walkthrough above did not rely on another community
writeup. A later documentation review examined the pre-existing HackMyVM
Discuss writeup by **m4ple / 3bcc17**,
[HMV Discuss Writeup](https://blog.csdn.net/Thyrlcizis/article/details/172320695)
(CSDN, published 2026-12-12). Two alternative techniques reported there are
credited here.

### 1. Forged `_auth` Cookie Without the Registration Race

The article describes obtaining an administrator session directly from the
leaked authkey without a crafted registration, database import race, or CAPTCHA:

1. Request the login page and keep the fresh `saltkey` cookie it sets.
2. Derive the key from `md5(authkey + saltkey)`, using the leaked authkey and
   that per-session saltkey.
3. Encode `f"{admin_md5}\t1"` as a Discuz! authcode with that derived key,
   URL-quote the result, and set it as the `{prefix}auth` cookie.
4. Confirm the session on the account page (HTTP 200 with a valid formhash).

This still requires the leaked authkey and the admin MD5 recovered from the
exported database. It only bypasses the race/CAPTCHA portion; the admin
password rotation and navigation-upload/plugin-import LFI are unchanged. The
companion solver implements this as `--authkey-cookie`, and the final automated
end-to-end validation used this mode.

### 2. Root Through `/etc/passwd`

Using the same Wednesday root cron `rsync` symlink primitive, the article
describes a variant that targets `/etc/passwd` instead of `/etc/shadow`:

1. Copy `/etc/passwd` into htdocs as `apache`.
2. Append a passwordless UID-0 entry such as
   `pwn::0:0:root:/root:/bin/ash`.
3. Prepare `/tmp/backup_<date>` as a symlink to `/etc`, trigger the root weekly
   `rsync`, and let it copy the modified `passwd` file into `/etc`.
4. Switch to `pwn` with `su` and read the root flag.

This is recorded as a reported alternative from the credited article; it was
not executed in this lab, which used the `/etc/shadow` replacement path above.
Both variants share the same root cause: a web-writable `/tmp` destination
symlink consumed by the root `rsync -a` backup.

---

## Flags

| Tier | Flag | Raw file |
|------|------|----------|
| User | `flag{user-de67bd96047723460c88e845de4f9feb}` | `/home/kiana/user.txt` |
| Root | `flag{root-7792ccbdde76aa615763d40dde1f0a7e}` | `/root/root.txt` |

Both captured flags are 44 bytes including the trailing LF.

---

## Key Takeaways & Mitigation

1. **Remove editor backups from webroots.** `backup.txt~` exposed the global
   Discuz! authkey in a 103-byte file. Deny dot and tilde backup files in the
   web server and keep secrets out of source files where possible.
2. **Do not reuse one key across trust boundaries.** Discuz! authcodes,
   database backup tokens, and UCenter communication should use distinct keys.
   Rotate every exposed key after disclosure.
3. **Treat import/export as high-risk functionality.** The database endpoint
   trusted a signed token alone and allowed table-dropping SQL to be loaded.
   Require administrator authorization, integrity checks, and transactional
   imports; never let a race in table recreation become an authentication
   condition.
4. **Make account creation atomic and strictly typed.** Tabs and control
   characters in usernames should never flow into session token fields. Validate
   and normalize identity data at every layer, and compare session state against
   a consistent user row.
5. **Validate uploads by content, not extension.** A PNG was accepted as an
   icon without checking for embedded PHP. Re-encode images on upload and store
   them outside any executable path.
6. **Plugin installation must validate before persisting.** Duplicate-key
   exceptions interrupted the import before path sanitization. Use transactions
   and canonicalize/validate every plugin path before any database write.
7. **Do not let unprivileged users drive root backup targets.** A symlink under
   `/tmp` redirected a root `rsync -a` onto `/etc`, and letting `kiana` set the
   clock allowed deterministic scheduling. The same primitive can overwrite
   `/etc/passwd` as well as `/etc/shadow`. Root backups should reject symlinks,
   use safe destinations, and not be triggerable by an untrusted clock.
8. **Protect local credentials.** `/opt/.pass` was world-readable. Restrict
   privileged helper credentials to the owning service and remove them from
   deployed images.
9. **Build cleanup and evidence checks into the exploit.** Snapshot metadata
   before modifying the target, restore content, owner, group, and mode, and
   disclose unavoidable changes such as directory mtimes or rotated unknown
   credentials.

---

## Sources

- [HackMyVM - Discuss](https://hackmyvm.eu/machine/Discuss/)
- [Karma(In)Security - Chaining Security Bugs in Discuz! X5.0](https://karmainsecurity.com/chaining-bugs-in-discuz-from-race-condition-to-rce)
- [KIS-2026-09](https://karmainsecurity.com/KIS-2026-09) - UC_KEY/authkey cross-context token reuse (CVE-2026-49952)
- [KIS-2026-10](https://karmainsecurity.com/KIS-2026-10) - CAPTCHA OCR weakness (CVE-2026-49953)
- [KIS-2026-11](https://karmainsecurity.com/KIS-2026-11) - plugin import path traversal (CVE-2026-49954)
- [m4ple / 3bcc17 - HMV Discuss Writeup (CSDN, 2026-12-12)](https://blog.csdn.net/Thyrlcizis/article/details/172320695) - credited in the community-reported alternative techniques section
- [Discuz! official site](https://www.discuz.vip)

---

*Writeup by: vulnquest58 | Date: 19 December 2026*
