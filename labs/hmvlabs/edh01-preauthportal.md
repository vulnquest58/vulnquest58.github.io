---
layout: page
title: "EDH01 Pre-Auth Portal - Machine Information"
subtitle: "Hard Edge machine - Ubuntu 22.04.4 LTS"
permalink: /labs/hmvlabs/edh01-preauthportal/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/edh01-preauthportal.png' | relative_url }}" alt="EDH01 Pre-Auth Portal machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; EDH01</span>
    <p>Pre-Auth Portal models Edge Portal, a regional edge appliance that publishes health checks, support logs, and an administrator diagnostics console from a single Python service. The appliance runs on Ubuntu 22.04 LTS.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff hard">Hard</span>
      <span class="badge badge-info">Edge</span>
      <span class="badge badge-dark">Ubuntu 22.04.4 LTS</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/n9IFAAQa#DpggXQOwA5S9xiytVGyD_lcmjM3ZFLnMbU6aQfmf_CM" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `EDH01` |
| Difficulty | `Hard` |
| Track / Type | `Edge` |
| Base OS | `Ubuntu 22.04.4 LTS` |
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

Pre-Auth Portal models Edge Portal, a regional edge appliance that publishes health checks, support logs, and an administrator diagnostics console from a single Python service. The appliance runs on Ubuntu 22.04 LTS.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `EDH01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 1,655.4 MiB (1,735,788,740 bytes) |
| Archive SHA-256 | `68aa7eb96a9467e98c9ae1aeff2ea7bfe1333443368b5f03faa739cdcbb47d0e` |
| Source OVA SHA-256 | `4cefff16701c762a035816bd87c41e2e1da3689d362c8d288bdbfbbc82345685` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/n9IFAAQa#DpggXQOwA5S9xiytVGyD_lcmjM3ZFLnMbU6aQfmf_CM" target="_blank" rel="noopener noreferrer">Download EDH01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
