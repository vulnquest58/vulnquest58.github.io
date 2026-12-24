---
layout: page
title: "AII04 Supply Chain Worm - Machine Information"
subtitle: "Insane AI/MCP machine - Alpine Linux 3.22"
permalink: /labs/hmvlabs/aii04-supplychainworm/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/aii04-supplychainworm.png' | relative_url }}" alt="AII04 Supply Chain Worm machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; AII04</span>
    <p>Supply Chain Worm models Spindle, an internal package registry with validation, build caching, release signing, and automated deployment. The appliance runs on Alpine Linux 3.22.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff insane">Insane</span>
      <span class="badge badge-info">AI/MCP</span>
      <span class="badge badge-dark">Alpine Linux 3.22</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/69wBDaLI#nceI15TnIO8Em56-y4Rt5e-sdHCKUc4umxUe00W1kZM" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `AII04` |
| Difficulty | `Insane` |
| Track / Type | `AI/MCP` |
| Base OS | `Alpine Linux 3.22` |
| Init system | `OpenRC` |
| Virtual hardware | 2 vCPU, 1024 MB RAM, 4 GB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp externally; internal services are loopback-only |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

Supply Chain Worm models Spindle, an internal package registry with validation, build caching, release signing, and automated deployment. The appliance runs on Alpine Linux 3.22.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `AII04.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 168.0 MiB (176,150,755 bytes) |
| Archive SHA-256 | `a1ec03d11c787fd27e23f740d75eff853356c9f2292ceb5ba6fb4555f8296860` |
| Source OVA SHA-256 | `50bd3bf5c0068ab7e9cc61756019e0f3c79b7d7630571de16cf59a0997f4fbf2` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/69wBDaLI#nceI15TnIO8Em56-y4Rt5e-sdHCKUc4umxUe00W1kZM" target="_blank" rel="noopener noreferrer">Download AII04.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
