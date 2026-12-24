---
layout: page
title: "WEBM04 Pickle Session - Machine Information"
subtitle: "Medium Web machine - Ubuntu 22.04.4 LTS"
permalink: /labs/hmvlabs/webm04-picklesession/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/webm04-sqllogin.png' | relative_url }}" alt="WEBM04 Pickle Session machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; WEBM04</span>
    <p>Pickle Session models Northstar Release Console, a staff portal for distributing build exports and administering release artifacts. The appliance runs on Ubuntu 22.04 LTS.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff medium">Medium</span>
      <span class="badge badge-info">Web</span>
      <span class="badge badge-dark">Ubuntu 22.04.4 LTS</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/Xl4CGJLT#2og3yZ6rZjvIVeDlVJ-byWs3m3rJMue5tVeANY4uTUM" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `WEBM04` |
| Difficulty | `Medium` |
| Track / Type | `Web` |
| Base OS | `Ubuntu 22.04.4 LTS` |
| Init system | `systemd` |
| Virtual hardware | 2 vCPU, 2048 MB RAM, 20 GiB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

Pickle Session models Northstar Release Console, a staff portal for distributing build exports and administering release artifacts. The appliance runs on Ubuntu 22.04 LTS.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `WEBM04.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 1,177.6 MiB (1,234,763,391 bytes) |
| Archive SHA-256 | `4923a0b5f0484b3efb8abca3dea2653a7adbb2241a2339fbb9b80ac8e1d3383d` |
| Source OVA SHA-256 | `e0584ff922ae8b7ccc9f397d1a9302e169c99d5c28a63f00a8c5fe02932e88d5` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/Xl4CGJLT#2og3yZ6rZjvIVeDlVJ-byWs3m3rJMue5tVeANY4uTUM" target="_blank" rel="noopener noreferrer">Download WEBM04.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
