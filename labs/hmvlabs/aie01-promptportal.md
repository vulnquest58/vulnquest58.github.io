---
layout: page
title: "AIE01 PromptPortal - Machine Information"
subtitle: "Easy AI/MCP machine - Alpine Linux 3.22"
permalink: /labs/hmvlabs/aie01-promptportal/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/aie01-promptportal.png' | relative_url }}" alt="AIE01 PromptPortal machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; AIE01</span>
    <p>PromptPortal is an internal AI prompt and tool-routing console designed for a small operations team. The appliance pairs a browser-facing workspace with a background prompt worker inside a compact Alpine Linux virtual machine.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff easy">Easy</span>
      <span class="badge badge-info">AI/MCP</span>
      <span class="badge badge-dark">Alpine Linux 3.22</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/29xi2YSS#xhTzyhj97CE1bu4NFu92xoFjqKxqdNaSess8l_R4AZc" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `AIE01` |
| Difficulty | `Easy` |
| Track / Type | `AI/MCP` |
| Base OS | `Alpine Linux 3.22` |
| Init system | `OpenRC` |
| Virtual hardware | 2 vCPU, 512 MB RAM, 2 GB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

PromptPortal is an internal AI prompt and tool-routing console designed for a small operations team. The appliance pairs a browser-facing workspace with a background prompt worker inside a compact Alpine Linux virtual machine.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `AIE01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 165.2 MiB (173,223,760 bytes) |
| Archive SHA-256 | `b884c6973e2988c7b64b394e23213a6a1a8aa10ce27ee7b4f77f6e5aa1447112` |
| Source OVA SHA-256 | `bc064e34bd7f9fda6cc927eaecac4ee084e88e7f76af9c585870300a48de7f97` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/29xi2YSS#xhTzyhj97CE1bu4NFu92xoFjqKxqdNaSess8l_R4AZc" target="_blank" rel="noopener noreferrer">Download AIE01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
