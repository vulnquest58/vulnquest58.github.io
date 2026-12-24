---
layout: page
title: "AIH01 MCP Lockfile - Machine Information"
subtitle: "Hard AI/MCP machine - Debian GNU/Linux 12"
permalink: /labs/hmvlabs/aih01-mcplockfile/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/aih01-mcplockfile.png' | relative_url }}" alt="AIH01 MCP Lockfile machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; AIH01</span>
    <p>MCP Lockfile models ForgeLock, an internal package forge for MCP tooling. Contributors work with repositories and pull requests, while background CI validation and a protected-branch build worker process changes. The appliance runs on Debian GNU/Linux 12.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff hard">Hard</span>
      <span class="badge badge-info">AI/MCP</span>
      <span class="badge badge-dark">Debian GNU/Linux 12</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/X0YkwLrB#KcRm2blv6RslCeey0pBYjP0jISiAPkMqEfob5Ju5QGU" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `AIH01` |
| Difficulty | `Hard` |
| Track / Type | `AI/MCP` |
| Base OS | `Debian GNU/Linux 12` |
| Init system | `systemd` |
| Virtual hardware | 2 vCPU, 2048 MB RAM, 20 GB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

MCP Lockfile models ForgeLock, an internal package forge for MCP tooling. Contributors work with repositories and pull requests, while background CI validation and a protected-branch build worker process changes. The appliance runs on Debian GNU/Linux 12.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `AIH01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 620.1 MiB (650,243,296 bytes) |
| Archive SHA-256 | `8433a8f23cc6c3c36c2f51ed7f200db416d7e39b07de992997b2aa38277d9979` |
| Source OVA SHA-256 | `8e273db57096d4d200e4c0bb87a9b9c4b53a39cf2064bb97bad19c9f1253a630` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/X0YkwLrB#KcRm2blv6RslCeey0pBYjP0jISiAPkMqEfob5Ju5QGU" target="_blank" rel="noopener noreferrer">Download AIH01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
