---
layout: page
title: "AIM03 Gateway Header SQLi - Machine Information"
subtitle: "Medium AI/MCP machine - Debian GNU/Linux 12"
permalink: /labs/hmvlabs/aim03-gatewayheadersqli/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/aim03-gatewayheadersqli.png' | relative_url }}" alt="AIM03 Gateway Header SQLi machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; AIM03</span>
    <p>Gateway Header SQLi models Helix MCP Gateway, an internal control plane for issuing developer workspace keys and running administrator diagnostics for local MCP servers. The appliance runs on Debian GNU/Linux 12.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff medium">Medium</span>
      <span class="badge badge-info">AI/MCP</span>
      <span class="badge badge-dark">Debian GNU/Linux 12</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/Xxx31SDb#tl8HeSOck0Bi4pY8HAtxJA7aLr8HzKE_jMUqYibpVxg" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `AIM03` |
| Difficulty | `Medium` |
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

Gateway Header SQLi models Helix MCP Gateway, an internal control plane for issuing developer workspace keys and running administrator diagnostics for local MCP servers. The appliance runs on Debian GNU/Linux 12.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `AIM03.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 927.3 MiB (972,295,985 bytes) |
| Archive SHA-256 | `3a6743e2d8bf798687800aa51b1991dcd450e61dc2bb4e75fdad82071172c2d2` |
| Source OVA SHA-256 | `c918c5b73147d0fcdf1be4291b3c8d612d868e80e2107bab2e6772a8999962b6` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/Xxx31SDb#tl8HeSOck0Bi4pY8HAtxJA7aLr8HzKE_jMUqYibpVxg" target="_blank" rel="noopener noreferrer">Download AIM03.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
