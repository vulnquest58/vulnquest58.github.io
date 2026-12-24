---
layout: page
title: "EDE01 Loopback Trust - Machine Information"
subtitle: "Easy Edge machine - Alpine Linux 3.22"
permalink: /labs/hmvlabs/ede01-loopbacktrust/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/ede01-loopbacktrust.png' | relative_url }}" alt="EDE01 Loopback Trust machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; EDE01</span>
    <p>Loopback Trust models a regional edge diagnostics portal. A reverse-proxied web front end exposes operator tooling through a single web port on a compact Alpine Linux appliance.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff easy">Easy</span>
      <span class="badge badge-info">Edge</span>
      <span class="badge badge-dark">Alpine Linux 3.22</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/zwJiiBSI#FbM2eUt6wJsZLj-GsO2TIB85a5LN8wZZMkRE5l95VNs" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `EDE01` |
| Difficulty | `Easy` |
| Track / Type | `Edge` |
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

Loopback Trust models a regional edge diagnostics portal. A reverse-proxied web front end exposes operator tooling through a single web port on a compact Alpine Linux appliance.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `EDE01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 167.0 MiB (175,086,870 bytes) |
| Archive SHA-256 | `30f7f4a32bcf2fb6ad0fba5e03a156c5d4c199548f3291dbeebfbdb5c5e7b004` |
| Source OVA SHA-256 | `23539e06b10ce381f0867e10cea45e185bd527a3d2a420cda2161f6168241611` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/zwJiiBSI#FbM2eUt6wJsZLj-GsO2TIB85a5LN8wZZMkRE5l95VNs" target="_blank" rel="noopener noreferrer">Download EDE01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
