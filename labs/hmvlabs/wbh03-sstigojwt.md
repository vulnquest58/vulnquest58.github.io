---
layout: page
title: "WBH03 SSTI + Go JWT - Machine Information"
subtitle: "Hard Web machine - Alpine Linux 3.22"
permalink: /labs/hmvlabs/wbh03-sstigojwt/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/wbh03-sstigojwt.png' | relative_url }}" alt="WBH03 SSTI + Go JWT machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; WBH03</span>
    <p>SSTI + Go JWT models Release Canvas, a release-communications template preview application paired with Gatekeeper, a loopback job scheduler. The appliance runs on Alpine Linux 3.22.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff hard">Hard</span>
      <span class="badge badge-info">Web</span>
      <span class="badge badge-dark">Alpine Linux 3.22</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/C0IC3aTD#4paUOAoMZBKDdVGAyfWxMGtd2RsxJj7zvHWryhWm8Ys" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `WBH03` |
| Difficulty | `Hard` |
| Track / Type | `Web` |
| Base OS | `Alpine Linux 3.22` |
| Init system | `OpenRC` |
| Virtual hardware | 2 vCPU, 512 MB RAM, 3 GB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

SSTI + Go JWT models Release Canvas, a release-communications template preview application paired with Gatekeeper, a loopback job scheduler. The appliance runs on Alpine Linux 3.22.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `WBH03.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 173.5 MiB (181,932,886 bytes) |
| Archive SHA-256 | `ff41106b5c5012dc0e396a574e5b768574f8a93520b3cddba84c8c4eac8ad613` |
| Source OVA SHA-256 | `b3727e0f41f47a91961fb55a7b0e7ab5ecc974b92119153de570717a90434353` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/C0IC3aTD#4paUOAoMZBKDdVGAyfWxMGtd2RsxJj7zvHWryhWm8Ys" target="_blank" rel="noopener noreferrer">Download WBH03.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
