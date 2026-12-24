---
layout: page
title: "WBI02 Federation Pivot - Machine Information"
subtitle: "Insane Web machine - Debian GNU/Linux 12"
permalink: /labs/hmvlabs/wbi02-federationpivot/
---

<div class="vq-machine-page">

<div class="vq-machine-hero">
  <img class="vq-machine-logo" src="{{ '/assets/images/machines/wbi02-federationpivot.png' | relative_url }}" alt="WBI02 Federation Pivot machine logo" width="144" height="144" loading="lazy">
  <div class="vq-machine-hero-text">
    <span class="vq-machine-kicker">VulnQuest Original Machine &middot; WBI02</span>
    <p>Federation Pivot models Federation Workspace, a GraphQL gateway that combines several internal services with an asynchronous policy-sync plane. The appliance runs on Debian GNU/Linux 12.</p>
    <div class="vq-machine-meta">
      <span class="mc-diff insane">Insane</span>
      <span class="badge badge-info">Web</span>
      <span class="badge badge-dark">Debian GNU/Linux 12</span>
    </div>
    <div class="vq-machine-actions">
      <a class="mc-btn mc-btn-download" href="https://mega.nz/file/fhYDkQ7I#a49uCm9KZb1C_nKbIJ8-LAqFrkX4tdwkGLbqm1VfIT4" target="_blank" rel="noopener noreferrer">Download Machine</a>
      <a class="mc-btn" href="{{ '/labs/hmvlabs/' | relative_url }}">Machine Catalog</a>
    </div>
  </div>
</div>

</div>

## Machine Profile

| Field | Details |
| --- | --- |
| Machine ID | `WBI02` |
| Difficulty | `Insane` |
| Track / Type | `Web` |
| Base OS | `Debian GNU/Linux 12` |
| Init system | `systemd` |
| Virtual hardware | 2 vCPU, 2048 MB RAM, 20 GB virtual disk |
| Network | Single host-only NIC; validation address 192.168.56.128/24; no NAT or internet egress |
| Exposed TCP ports | 8080/tcp |
| Hypervisor format | VirtualBox OVA |
| Designer | `vulnquest` |
| Design type | `synthetic-pattern-simulation` |
| CVE reproduction | `false` |
| Validation | G2 validated: clean boot, service checks, network isolation, rollback, and OVA import |

## Overview

Federation Pivot models Federation Workspace, a GraphQL gateway that combines several internal services with an asynchronous policy-sync plane. The appliance runs on Debian GNU/Linux 12.

This is an original synthetic environment built by `vulnquest` for isolated, offline practice. It does not reproduce a specific CVE.

## Download and Integrity

| Field | Details |
| --- | --- |
| Archive | `WBI02.7z` |
| Format | 7z archive with LZMA2 maximum compression |
| Archive size | 636.0 MiB (666,865,769 bytes) |
| Archive SHA-256 | `965ba403f81547e6f18e5abbf21265294784e6512daad4243a0b548618eb653e` |
| Source OVA SHA-256 | `727b4cdb37d075f23d6bdf1cc0d90483098037d72f3abea39dceb4b856ba6cf3` |
| Hosting | MEGA permanent public file link |

<a class="mc-btn mc-btn-download" href="https://mega.nz/file/fhYDkQ7I#a49uCm9KZb1C_nKbIJ8-LAqFrkX4tdwkGLbqm1VfIT4" target="_blank" rel="noopener noreferrer">Download WBI02.7z from MEGA</a>

Verify the archive SHA-256 before extraction. The 7z archive contains the original G2-validated OVA.
