---
layout: page
title: "Grenade - HackMyVM Writeup"
subtitle: "Unauthenticated GiveWP object injection to RCE, a Base92 credential pivot, and a Copy Fail kernel page-cache root"
permalink: /ctf/writeups/hackmyvm/grenade/
platform: hackmyvm
machine_name: "Grenade"
difficulty: Easy
os: Linux
---

## Machine Information

<div class="hmv-info-card">
  <div class="hmv-card-header">
    <div class="htb-header-left">
      <img src="{{ page.avatar_url | default: ('/assets/images/machines/' | append: page.machine_name | downcase | replace: ' ', '-' | replace: '_', '-' | append: '.png') | relative_url }}" alt="Grenade" class="hmv-avatar-glow" onerror="this.src='{{ '/assets/images/logo.png' | relative_url }}';" />
      <div>
        <h3 class="hmv-machine-title">Grenade</h3>
        <span style="font-size: 0.85rem; color: var(--text-secondary);">Linux</span>
      </div>
    </div>
    <span class="hmv-diff-badge easy">EASY</span>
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
      <span class="hmv-meta-val">Easy</span>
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
    A["Recon: TCP/22 OpenSSH and TCP/8080 Apache; WordPress Grenade Lab"] --> B["WordPress REST and GiveWP readme: plugin 4.16.5.1, form ID 4"]
    B --> C["CVE-2026-82222: give_action=user_register creates an authenticated donor"]
    C --> D["Profile last_name stores a serialized TCPDF gadget"]
    D --> E["give_process_donation copies the gadget into wp_give_sessions; HTTP 500 expected"]
    E --> F["Authenticated front-end request unserializes stored data and runs commands as www-data"]
    F --> G["Read world-readable /var/backups/creds.b92; decode Base92 in memory and su give"]
    G --> H["/home/give/user.txt gives the user flag"]
    H --> I["CVE-2026-31431 Copy Fail: AF_ALG page-cache write to setuid /usr/bin/chage"]
    I --> J["176-byte ELF runs the chage -c script as root and reads /root/root.txt"]
    J --> K["drop_caches restores pristine binaries; remove helpers, test accounts, and sessions"]
```

> [!NOTE]
> Grenade is an Easy HackMyVM Linux machine by `noneofyour` running AlmaLinux
> 10.2. The chain combines a critical unauthenticated GiveWP object-injection
> flaw with a local Linux kernel page-cache attack. The HackMyVM machine page
> displays a release date of 30 September 2026.
>
> No password, Base92 blob, cookie, session value, WordPress salt, raw password
> hash, `/etc/shadow`, or private operator output is reproduced in this article.
> Exact challenge flags and sanitized evidence are preserved in the public
> package.

---

## Phase 1: Reconnaissance & Enumeration

### 1. Target and Services

The machine was imported into an isolated QEMU/KVM lab and booted on a private
bridge at `10.10.56.110/24`, with hostname `grenade.hmv`:

| Field | Value |
|-------|-------|
| IP address | `10.10.56.110/24` (DHCP) |
| Hostname | `grenade.hmv` |
| MAC address | `08:00:27:bd:14:75` |
| OS | AlmaLinux 10.2 (Lavender Lion) |
| Kernel | `6.12.0-124.8.1.el10_1.x86_64` |
| Web server | Apache/2.4.63 (AlmaLinux) |
| Application | WordPress 6.6.2 + GiveWP 4.16.5.1 |
| Runtime | PHP 8.1.34, MariaDB 10.11.18 |
| Open TCP ports | `22/tcp` OpenSSH 9.9, `8080/tcp` Apache httpd |

The first step was a full TCP port scan and a targeted service scan:

```bash
nmap -Pn -n -sS -p- --min-rate 3000 --max-retries 1 -oN nmap/full-tcp.txt 10.10.56.110
nmap -Pn -n -sV -sC -p22,8080 -oN nmap/services.txt 10.10.56.110
```

Only two TCP ports were reachable:

| Port | Service | Version / observation |
|------|---------|-----------------------|
| 22/tcp | SSH | `OpenSSH 9.9 (protocol 2.0)` |
| 8080/tcp | HTTP | `Apache httpd 2.4.63 ((AlmaLinux))`, WordPress 6.6.2, title `Grenade Lab` |

### 2. Web Surface

The application is a WordPress installation on port 8080:

```bash
curl -i http://grenade.hmv:8080/
curl -s http://grenade.hmv:8080/ | grep -E 'wp-content|generator|title'
```

Observed behavior:

- `/` returns HTTP 200 with the **Grenade Lab** WordPress front page.
- `/wp-login.php` returns the normal WordPress login form.
- `/wp-json/` exposes the WordPress REST index.
- `/wp-json/wp/v2/types` identifies the GiveWP `give_forms` custom post type.
- `/wp-json/wp/v2/give_forms` returns form ID **4**, title `Donate Now`, slug
  `donate-now`, status `publish`.
- `/wp-json/wp/v2/users` exposes the existing administrator login `lab-admin`
  (ID 1) but no password hashes or credentials.
- `/wp-content/plugins/give/readme.txt` confirms the active GiveWP plugin and
  version.
- `/wp-content/plugins/give/give.php` is readable, confirming the plugin
  directory and bundled libraries.

### 3. WordPress, Plugin, and Host Enumeration

After initial command execution as `www-data`, WordPress and host facts were
collected in sanitized form:

| Item | Value |
|------|-------|
| WordPress core | `6.6.2` |
| Site URL / Home | `http://grenade.hmv:8080` |
| Table prefix | `wp_` |
| Active theme | `twentytwentyfour` 1.2 |
| Active plugin | `give` 4.16.5.1 |
| Inactive plugins | `akismet` 5.3.3, `hello` 1.7.2 |
| WordPress users before testing | `lab-admin` (ID 1, administrator) |
| GiveWP donation form | ID 4, `Donate Now`, slug `donate-now`, status `publish` |

The host identification and process context were:

```text
uid=993(www-data) gid=993(www-data) groups=993(www-data)
context=system_u:system_r:httpd_t:s0
AlmaLinux 10.2 (Lavender Lion)
kernel 6.12.0-124.8.1.el10_1.x86_64
Apache/2.4.63 (AlmaLinux), PHP 8.1.34, MariaDB 10.11.18
```

SELinux is present and the service runs in the `httpd_t` domain. Apache and
PHP-FPM execute as `www-data`.

---

## Phase 2: Initial Access - GiveWP Object Injection to RCE

### 1. Vulnerability Summary

**CVE-2026-82222** affects GiveWP through **4.16.7.1**; version **4.16.7.2** is
the first patched release. GiveWP's donation flow copies donor account data
into its session storage, including the account's `last_name` profile field.

The plugin's supposedly safe helper calls `unserialize()` with
`allowed_classes => false`. That option does not discard the object: it turns
the value into a `__PHP_Incomplete_Class` placeholder that preserves the class
name and properties. When the value is serialized again, the original malicious
payload is restored. A later front-end request unserializes the stored value
without the same restriction, allowing the attacker to instantiate classes
already bundled with GiveWP, including TCPDF.

On **4.16.5.1**, the target setup is immediately reachable:

- GiveWP is active with one published donation form, ID 4.
- The `manual` gateway is active and accepts legacy donation submissions.
- GiveWP exposes its own `give_action=user_register` handler. It creates and
  authenticates a donor account without consulting WordPress's
  `users_can_register` setting.

The 4.16.6 through 4.16.7.1 releases narrow reachability through the legacy
donation path, but remain vulnerable where a legacy or option-based donation
form exists. Grenade's 4.16.5.1 installation matches the broadly reachable
default path.

### 2. Exploitation Steps

The complete primitive is implemented in `tools/givewp_chain.py` in the
companion package. The chain uses ordinary HTTP form posts:

1. **Nonce acquisition:** request a donation-form nonce from
   `admin-ajax.php`:

   ```text
   POST /wp-admin/admin-ajax.php
   action=give_donation_form_nonce
   give_form_id=4
   ```

2. **Donor registration:** call GiveWP's `give_action=user_register` handler to
   create a throwaway `lab_xxxxxxxx` donor account. The response sets WordPress
   authentication cookies. Credentials and cookies are written only to a
   private `account.json` file (mode `0600`) outside the public package.

3. **Profile object injection:** authenticated as the donor, submit the normal
   profile update at `/wp-admin/profile.php` with a serialized `TCPDF` object
   encoded into `last_name`. The object nests GiveWP's own
   `Session`/`DonorFactory` classes and carries the shell command in a property.
   Commands are base64 encoded to avoid the profile filtering layer.

4. **Session poisoning:** submit a legacy donation (`give_process_donation`)
   to `admin-ajax.php` for form 4 with the donor's email, first name, amount,
   `give-form-hash`, and `give-form-title`. GiveWP copies the account fields
   into a `wp_give_sessions` row. The response is HTTP 500 after the poisoned
   session is stored; that error is expected and does not stop the chain.

5. **Trigger:** request a front-end page while authenticated as the donor.
   GiveWP loads the stored session and unserializes the object. The gadget chain
   invokes the embedded command as `www-data`. Output is bounded by random
   `BEGIN<tag>` / `END<tag>` markers so the client can extract it from the HTML
   response.

The command shape used inside the object is:

```text
echo${IFS}BEGIN<tag>;echo${IFS}<base64-script>|base64${IFS}-d|sh;echo${IFS}END<tag>
```

### 3. Result

A successful trigger returns output from the web application account:

```text
uid=993(www-data) gid=993(www-data) groups=993(www-data) context=system_u:system_r:httpd_t:s0
hostname=grenade
```

No WordPress administrator account, pre-existing donor credential, or password
from the application database is required for this foothold.

---

## Phase 3: Foothold as `give` and User Flag

### 1. World-Readable Base92 Backup

A `www-data` session can read `/var/backups/creds.b92`. The file is a
world-readable Base92-encoded credential backup whose decoded value contains
the local `give` account credential. Neither the blob nor the password is
reproduced here.

A temporary helper (`asgive.py`, removed during cleanup) decoded the backup in
memory and opened a PTY for `su give` without printing the credential:

```text
python3 /tmp/asgive.py <base64-command>
```

The helper returned only command output, not the password, encoded blob, or
raw `su` transcript.

### 2. `give` Context and User Flag

Commands as `give` confirmed:

```text
uid=1001(give) gid=1001(give) groups=1001(give) context=system_u:system_r:httpd_t:s0
```

The user flag is `/home/give/user.txt`, owned by `give:give` with mode `0640`
in the captured listing and 43 bytes including its trailing LF. Its SHA-256 is
`0cab8d0fc335b3f2565b4e90dd101986b1a0c2db68a776bea8ddeca1552e8911`.

The `give` account cannot read `/root/root.txt` or the root-only backup files,
so a privilege escalation is still required.

---

## Phase 4: Privilege Escalation to Root - Copy Fail

### 1. SUID Enumeration

A SUID audit as `give` found these relevant binaries:

| Binary | Permissions | Size | Notes |
|--------|-------------|------|-------|
| `/usr/bin/chage` | `-rwsr-xr-x root root` | 86,880 B | chosen target for the page-cache image |
| `/usr/bin/su` | `-rwsr-xr-x root root` | 57,344 B | left untouched to preserve the `su give` pivot |
| `/usr/bin/passwd` | `-rwsr-xr-x root root` | 91,408 B | not modified |

The kernel is `6.12.0-124.8.1.el10_1.x86_64`, built before the upstream fix for
**CVE-2026-31431 (Copy Fail)**. The `algif_aead` AF_ALG interface can place a
page-cache page into a writable scatterlist during an in-place cryptographic
operation. An unprivileged local user can therefore write four controlled bytes
at a time into the page cache of any readable file.

Because the modified page is not marked dirty, the changes never reach disk and
are discarded when the cached page is evicted. A setuid-root executable is an
effective target: the on-disk file and package verification remain clean while
the in-memory image executes attacker-chosen code.

### 2. Custom Page-Cache Image

`tools/pagecache_lift.py` is an independently written implementation of the
Copy Fail primitive plus a minimal replacement image:

1. It opens an `AF_ALG` socket bound to
   `authencesn(hmac(sha256),cbc(aes))` and creates a request socket.
2. For each 4-byte chunk, it prepares an AEAD message with associated data and
   uses `splice()` to place page-cache pages of the target into the writable
   scatterlist. The operation overwrites the page cache while leaving the file
   clean on disk.
3. The replacement is a 176-byte ELF64 image placed at the first page of
   `/usr/bin/chage`. Its entry point calls `setuid(0)` and `setgid(0)` through
   syscalls, preserves the arguments, and executes `/bin/sh`.

`/usr/bin/chage` was chosen instead of `/usr/bin/su` so the already working
`su give` path remained available for cleanup and follow-up commands.

### 3. Root Execution and Flags

The primitive was uploaded temporarily to `/tmp/pagecache_lift.py` and run as
`give`:

```bash
python3 /tmp/pagecache_lift.py /usr/bin/chage
/usr/bin/chage -c '<root script>'
```

The root script:

- created `/tmp/.privroot` with mode `0700`;
- recorded `id` output showing `uid=0(root) gid=0(root) groups=0(root),1001(give)`;
- copied `/home/give/user.txt` and `/root/root.txt` into the private directory;
- recorded a filenames-only listing of `/root`;
- recorded hashes of the two flag files and the two SUID binaries;
- changed ownership of the staging directory to `give:give`; and
- wrote `3` to `/proc/sys/vm/drop_caches` to discard the modified cache page.

The root flag is `/root/root.txt`, 43 bytes including its trailing LF. Its
SHA-256 is `5ef42674d32a538bccf17352352bd2f3042d712620b7d4a9c09c0f13e6c47ca3`.

### 4. Verification and Restoration

After caches were dropped, `/usr/bin/chage` was reloaded from disk and matched
its pristine SHA-256:

```text
8d7bb7394aa365f624ed1bda3a1cea1be775e97624a3d1eaedc8bd1d522e5b8d  /usr/bin/chage
```

`/usr/bin/su` remained unchanged at
`5faa4011c2bd8213332fd8cc00e60b348060153aa2608c421f6b3c475764efbf`. The final
target verifier confirmed both binaries were pristine.

---

## Phase 5: Cleanup and Target State

Final cleanup was performed in one pass after the flags and evidence were
stored privately:

| Check | Result |
|-------|--------|
| Target staging directory `/tmp/.privroot` | removed |
| Temporary helpers (`asgive.py`, `pagecache_lift.py`, `linpeas.sh`) | removed |
| Webroot upload copies and LinPEAS artifacts | removed |
| WordPress test accounts (`lab_*`) | 0 remaining; only original `lab-admin` (ID 1) |
| Test account usermeta | 0 rows containing `lab_` or `TCPDF` |
| GiveWP sessions | 0 total; 0 rows containing `lab_` or `TCPDF` |
| GiveWP donor records | 0 |
| `wp_users` auto-increment | reset to `2` |
| `wp_give_sessions` auto-increment | reset to `1` |
| `/usr/bin/chage` SHA-256 | pristine (`8d7bb7...e5b8d`) |
| `/usr/bin/su` SHA-256 | pristine (`5faa40...4efbf`) |
| Verification endpoint | self-deleted; follow-up request returned HTTP 404 |
| Web health | `/` HTTP 200, `/wp-login.php` HTTP 200, donation form HTTP 200 |

The final state matches the original single-administrator database with no
poisoned sessions or lab accounts. The exact sanitized cleanup record is in
the public package at `loot/cleanup-verification.txt`.

---

## Phase 6: Automated Exploitation Primitives

The companion package includes two working primitives used in this lab:

| File | Role |
|------|------|
| `tools/givewp_chain.py` | GiveWP 4.16.5.1 client: donor registration, profile object injection, donation/session poisoning, marker-delimited command output |
| `tools/pagecache_lift.py` | Copy Fail CVE-2026-31431 implementation plus a 176-byte replacement ELF targeting `/usr/bin/chage` |

GiveWP client usage:

```bash
python3 tools/givewp_chain.py rce-b64 "$(printf 'id; hostname' | base64 -w0)"
```

The client stores donor credentials and cookies in
`/tmp/grenade/loot/account.json` (mode `0600`). That private state is never
committed. The client targets form ID 4 and the `manual` gateway.

Page-cache primitive usage:

```bash
python3 /tmp/pagecache_lift.py /usr/bin/chage
/usr/bin/chage -c '<root command>'
echo 3 > /proc/sys/vm/drop_caches   # from root, to discard the overlay
```

Both tools passed `py_compile` (Python 3.10.12 in WSL and Python 3.14.4 on
Windows) and were executed live against the authorized lab target. The GiveWP
client was used for each command stage, and the Copy Fail primitive was used as
`give` to obtain root. The tools are primitives, not an unattended full-chain
solver.

---

## Flags

| Tier | Raw file | Size | SHA-256 |
|------|----------|------|---------|
| User | `/home/give/user.txt` | 43 B | `0cab8d0fc335b3f2565b4e90dd101986b1a0c2db68a776bea8ddeca1552e8911` |
| Root | `/root/root.txt` | 43 B | `5ef42674d32a538bccf17352352bd2f3042d712620b7d4a9c09c0f13e6c47ca3` |

Both files are 43 bytes including a trailing LF. Exact artifacts are preserved
in the public package under `loot/`; their values are intentionally omitted
from this web version.

---

## Key Takeaways & Mitigation

- **Update GiveWP immediately.** Versions through 4.16.7.1 are affected by
  CVE-2026-82222; 4.16.7.2 is the first patched release. Removing stale
  donation forms and unused gateways reduces exposure but is not a substitute
  for upgrading. Also audit legacy, imported, draft, trashed, and option-based
  forms on the 4.16.6-4.16.7.1 branch.
- **Do not rely on WordPress's registration setting alone.** GiveWP's own
  `user_register` action created an authenticated account even though the
  platform's registration policy would not have allowed it. Review plugins for
  parallel identity-creation paths.
- **Never deserialize donor-controlled profile data.** Serialized `last_name`
  values must not survive from a profile update into a GiveWP session. Prefer
  typed data, JSON, or explicit schema validation, and restrict object
  instantiation on every `unserialize()` call.
- **Treat plugin libraries as attack surface.** TCPDF and other bundled
  libraries supplied gadget-chain primitives. Keep dependencies patched, limit
  installed plugins, and monitor critical WordPress plugin advisories.
- **Patch kernels for Copy Fail.** CVE-2026-31431 affects `algif_aead` on
  kernels built since 2017. Apply the kernel fix and reboot; where an update is
  not yet available, disable `algif_aead` as an emergency mitigation. Block
  AF_ALG socket creation in container and CI/CD seccomp policies where possible.
- **Beware integrity checks that inspect only disk.** Copy Fail changes clean
  page-cache pages without dirtying them, so on-disk hashes still match. A
  reboot into a fixed kernel is required for assurance.
- **Store backups with least privilege.** `/var/backups/creds.b92` was
  world-readable from the web account and disclosed a usable `give`
  credential. Restrict backup permissions and remove reusable plaintext
  credentials from disk.
- **Keep SUID surfaces minimal.** `/usr/bin/chage` was not needed as a setuid
  helper for the application. Reducing SUID binaries and maintaining privilege
  separation limits post-exploitation options.
- **Verify cleanup explicitly.** Confirm that test accounts, usermeta, plugin
  sessions, temporary files, and cache modifications are gone before closing
  an engagement.

---

## Sources

- [HackMyVM - Grenade](https://hackmyvm.eu/machine/Grenade/)
- [Wordfence: GiveWP CVE-2026-82222 advisory](https://www.wordfence.com/threat-intel/vulnerabilities/id/49c3be3f-60b3-4b83-9683-a08e8e1cf9e9)
- [Patchstack: GiveWP object injection advisory](https://patchstack.com/articles/unauthenticated-php-object-injection-to-remote-code-execution-on-givewp/)
- [CVE.org: CVE-2026-82222](https://www.cve.org/CVERecord?id=CVE-2026-82222)
- [CVE.org: CVE-2026-31431](https://www.cve.org/CVERecord?id=CVE-2026-31431)
- [CERT-EU: Copy Fail advisory 2026-005](https://www.cert.europa.eu/publications/security-advisories/2026-005)
- [VulnQuest package evidence](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Linux/Grenade)

This writeup and the packaged exploit primitives were produced independently
from direct interaction with the authorized lab. Public advisories were used
only for accurate vulnerability, affected-range, and remediation context.

---

*Writeup by: vulnquest58 | Date: 19 December 2026*
