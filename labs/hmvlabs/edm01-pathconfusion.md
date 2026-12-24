---
layout: page
title: "EDM01 Path Confusion - Machine Information"
subtitle: "Medium Edge machine - Debian GNU/Linux 12"
permalink: /labs/hmvlabs/edm01-pathconfusion/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/edm01-pathconfusion.png' | relative_url }}" alt="EDM01 Path Confusion machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; EDM01</span>
    <p>Path Confusion models EdgeGate Backup Gateway, a regional appliance that combines a public status portal with an internal administrative backup API. The appliance runs on Debian GNU/Linux 12.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff medium">Medium</span>
      <span class="badge badge-info">Edge</span>
      <span class="badge badge-dark">Debian GNU/Linux 12</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/rgJ2hTzR#o3zewj57SexY5r3L9EFtetkFmFKoTlTIRpcrUOPfguk" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `EDM01` |
| Difficulty | `Medium` |
| Track / Type | `Edge` |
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

Path Confusion models EdgeGate Backup Gateway, a regional appliance that combines a public status portal with an internal administrative backup API. The appliance runs on Debian GNU/Linux 12.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `EDM01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 656.4 MiB (688,284,139 bytes) |
| Archive SHA-256 | `4348a44c9dfca61c90988b7b95cc52a8e4aa8d96f03adf9948398b0a5fa609f0` |
| Source OVA SHA-256 | `eca2ce5f84eb9d8f7dada2902b8b73208b85c44ee52c6080802f1dbf93190c9b` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/rgJ2hTzR#o3zewj57SexY5r3L9EFtetkFmFKoTlTIRpcrUOPfguk" target="_blank" rel="noopener noreferrer">Download EDM01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
