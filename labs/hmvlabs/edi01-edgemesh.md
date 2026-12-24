---
layout: page
title: "EDI01 Edge Mesh - Machine Information"
subtitle: "Insane Edge machine - Ubuntu 22.04.4 LTS"
permalink: /labs/hmvlabs/edi01-edgemesh/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/edi01-edgemesh.png' | relative_url }}" alt="EDI01 Edge Mesh machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; EDI01</span>
    <p>Edge Mesh models a compact three-container service mesh deployed on an edge appliance, with a public gateway, template workload, private mTLS controller, and managed node runtime. The appliance runs on Ubuntu 22.04 LTS.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff insane">Insane</span>
      <span class="badge badge-info">Edge</span>
      <span class="badge badge-dark">Ubuntu 22.04.4 LTS</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/isYnlSQS#EZOsIU_qDaqXi-fiY5esTv8vMGL0bM_l7yEuSSdnxGM" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `EDI01` |
| Difficulty | `Insane` |
| Track / Type | `Edge` |
| Base OS | `Ubuntu 22.04.4 LTS` |
| Init system | `systemd` |
| Virtual hardware | 2 vCPU, 3072 MB RAM, 20 GB disk |
| Network | Single host-only NIC; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

Edge Mesh models a compact three-container service mesh deployed on an edge appliance, with a public gateway, template workload, private mTLS controller, and managed node runtime. The appliance runs on Ubuntu 22.04 LTS.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `EDI01.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 2,014.2 MiB (2,112,064,472 bytes) |
| Archive SHA-256 | `3e9c7200a0aaafbb5a8706331230741822109af7736953e58072e39a64265209` |
| Source OVA SHA-256 | `15e034c2e69f9d4ab1424f23638428bbbc65c41cefedf621eb9993368b16c30e` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/isYnlSQS#EZOsIU_qDaqXi-fiY5esTv8vMGL0bM_l7yEuSSdnxGM" target="_blank" rel="noopener noreferrer">Download EDI01.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
