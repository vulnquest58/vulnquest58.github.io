---
layout: page
title: HackMyVM Labs & Original Machines
subtitle: HMVLabs chapter writeups and VulnQuest original challenge machines
permalink: /labs/hmvlabs/
---

<div class="platform-hero">
  <div class="plat-hero-icon">⚗️</div>
  <div class="plat-hero-text">
    <h2>HackMyVM Labs &amp; Original Machines</h2>
    <p>Chapter-based HackMyVM labs alongside VulnQuest's original, self-contained challenge machines. Each original machine is an isolated VirtualBox appliance available here for information and download.</p>
    <div class="plat-hero-badges">
      <span class="badge badge-success">Active</span>
      <span class="badge badge-info">3 Chapters</span>
      <span class="badge badge-info">12 Original Machines</span>
    </div>
  </div>
</div>

---

<!-- ORIGINAL-MACHINES:START -->
## Original Machines

<p class="vq-catalog-intro">Twelve original VulnQuest challenge machines across AI/MCP, Edge, and Web tracks. Select <strong>Details</strong> for machine specifications and integrity information, or <strong>Download</strong> to open the archive on MEGA.</p>

<div class="machine-filter-bar" id="original-machine-filters" aria-label="Filter original machines by difficulty">
    <button class="mf-btn active" type="button" data-filter="all" aria-pressed="true">All</button>
    <button class="mf-btn" type="button" data-filter="easy" aria-pressed="false">Easy</button>
    <button class="mf-btn" type="button" data-filter="medium" aria-pressed="false">Medium</button>
    <button class="mf-btn" type="button" data-filter="hard" aria-pressed="false">Hard</button>
    <button class="mf-btn" type="button" data-filter="insane" aria-pressed="false">Insane</button>
</div>

<div class="machines-list" id="original-machines-list">

  <div class="machine-card" data-diff="easy" data-track="ai/mcp">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/aie01-promptportal.png' | relative_url }}" alt="AIE01 PromptPortal machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">AIE01 PromptPortal</h4>
        <span class="mc-ip">AI/MCP &middot; Alpine Linux 3.22</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Internal AI prompt and tool-routing console pairing a web workspace with a background prompt worker.</span></div>
    <div class="mc-right">
      <span class="mc-diff easy">Easy</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/aie01-promptportal/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/29xi2YSS#xhTzyhj97CE1bu4NFu92xoFjqKxqdNaSess8l_R4AZc" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="easy" data-track="edge">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/ede01-loopbacktrust.png' | relative_url }}" alt="EDE01 Loopback Trust machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">EDE01 Loopback Trust</h4>
        <span class="mc-ip">Edge &middot; Alpine Linux 3.22</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Compact reverse-proxied edge diagnostics portal with operator tooling on a single web port.</span></div>
    <div class="mc-right">
      <span class="mc-diff easy">Easy</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/ede01-loopbacktrust/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/zwJiiBSI#FbM2eUt6wJsZLj-GsO2TIB85a5LN8wZZMkRE5l95VNs" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="easy" data-track="web">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/webe01-sqllogin.png' | relative_url }}" alt="WEBE01 SQLi Login machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">WEBE01 SQLi Login</h4>
        <span class="mc-ip">Web &middot; Ubuntu 22.04.4 LTS</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Staff backup and restore console with an authenticated admin workflow and automated recovery exports.</span></div>
    <div class="mc-right">
      <span class="mc-diff easy">Easy</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/webe01-sqllogin/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/P45wnSxR#RBPvCQGWiVFX5p8VsLLymcYNDPOqucVmLZOPgNu-H1A" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="medium" data-track="ai/mcp">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/aim03-gatewayheadersqli.png' | relative_url }}" alt="AIM03 Gateway Header SQLi machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">AIM03 Gateway Header SQLi</h4>
        <span class="mc-ip">AI/MCP &middot; Debian GNU/Linux 12</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">AI/MCP control plane for workspace keys and administrator diagnostics of local MCP servers.</span></div>
    <div class="mc-right">
      <span class="mc-diff medium">Medium</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/aim03-gatewayheadersqli/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/Xxx31SDb#tl8HeSOck0Bi4pY8HAtxJA7aLr8HzKE_jMUqYibpVxg" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="medium" data-track="edge">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/edm01-pathconfusion.png' | relative_url }}" alt="EDM01 Path Confusion machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">EDM01 Path Confusion</h4>
        <span class="mc-ip">Edge &middot; Debian GNU/Linux 12</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Regional edge appliance combining a public status portal with an internal administrative backup API.</span></div>
    <div class="mc-right">
      <span class="mc-diff medium">Medium</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/edm01-pathconfusion/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/rgJ2hTzR#o3zewj57SexY5r3L9EFtetkFmFKoTlTIRpcrUOPfguk" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="medium" data-track="web">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/webm04-sqllogin.png' | relative_url }}" alt="WEBM04 Pickle Session machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">WEBM04 Pickle Session</h4>
        <span class="mc-ip">Web &middot; Ubuntu 22.04.4 LTS</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Staff release portal for distributing build exports and administering release artifacts.</span></div>
    <div class="mc-right">
      <span class="mc-diff medium">Medium</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/webm04-picklesession/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/Xl4CGJLT#2og3yZ6rZjvIVeDlVJ-byWs3m3rJMue5tVeANY4uTUM" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="hard" data-track="ai/mcp">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/aih01-mcplockfile.png' | relative_url }}" alt="AIH01 MCP Lockfile machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">AIH01 MCP Lockfile</h4>
        <span class="mc-ip">AI/MCP &middot; Debian GNU/Linux 12</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Internal package forge for MCP tooling with repositories, CI validation, and protected-branch builds.</span></div>
    <div class="mc-right">
      <span class="mc-diff hard">Hard</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/aih01-mcplockfile/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/X0YkwLrB#KcRm2blv6RslCeey0pBYjP0jISiAPkMqEfob5Ju5QGU" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="hard" data-track="edge">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/edh01-preauthportal.png' | relative_url }}" alt="EDH01 Pre-Auth Portal machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">EDH01 Pre-Auth Portal</h4>
        <span class="mc-ip">Edge &middot; Ubuntu 22.04.4 LTS</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Regional edge appliance publishing health checks, support logs, and an administrator diagnostics console.</span></div>
    <div class="mc-right">
      <span class="mc-diff hard">Hard</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/edh01-preauthportal/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/n9IFAAQa#DpggXQOwA5S9xiytVGyD_lcmjM3ZFLnMbU6aQfmf_CM" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="hard" data-track="web">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/wbh03-sstigojwt.png' | relative_url }}" alt="WBH03 SSTI + Go JWT machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">WBH03 SSTI + Go JWT</h4>
        <span class="mc-ip">Web &middot; Alpine Linux 3.22</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Release-communications template preview application paired with a loopback job scheduler.</span></div>
    <div class="mc-right">
      <span class="mc-diff hard">Hard</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/wbh03-sstigojwt/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/C0IC3aTD#4paUOAoMZBKDdVGAyfWxMGtd2RsxJj7zvHWryhWm8Ys" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="insane" data-track="ai/mcp">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/aii04-supplychainworm.png' | relative_url }}" alt="AII04 Supply Chain Worm machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">AII04 Supply Chain Worm</h4>
        <span class="mc-ip">AI/MCP &middot; Alpine Linux 3.22</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Internal package registry and release pipeline with validation, build caching, signing, and deployment.</span></div>
    <div class="mc-right">
      <span class="mc-diff insane">Insane</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/aii04-supplychainworm/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/69wBDaLI#nceI15TnIO8Em56-y4Rt5e-sdHCKUc4umxUe00W1kZM" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="insane" data-track="edge">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/edi01-edgemesh.png' | relative_url }}" alt="EDI01 Edge Mesh machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">EDI01 Edge Mesh</h4>
        <span class="mc-ip">Edge &middot; Ubuntu 22.04.4 LTS</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">Three-container service mesh appliance with a public gateway, template workload, controller, and node runtime.</span></div>
    <div class="mc-right">
      <span class="mc-diff insane">Insane</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/edi01-edgemesh/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/isYnlSQS#EZOsIU_qDaqXi-fiY5esTv8vMGL0bM_l7yEuSSdnxGM" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

  <div class="machine-card" data-diff="insane" data-track="web">
    <div class="mc-left">
      <img class="mc-logo" src="{{ '/assets/images/machines/wbi02-federationpivot.png' | relative_url }}" alt="WBI02 Federation Pivot machine logo" width="48" height="48" loading="lazy">
      <div>
        <h4 class="mc-name">WBI02 Federation Pivot</h4>
        <span class="mc-ip">Web &middot; Debian GNU/Linux 12</span>
      </div>
    </div>
    <div class="mc-mid"><span class="mc-tech">GraphQL gateway combining several internal services with an asynchronous policy-sync plane.</span></div>
    <div class="mc-right">
      <span class="mc-diff insane">Insane</span>
      <span class="mc-actions">
        <a href="{{ '/labs/hmvlabs/wbi02-federationpivot/' | relative_url }}" class="mc-btn">Details</a>
        <a href="https://mega.nz/file/fhYDkQ7I#a49uCm9KZb1C_nKbIJ8-LAqFrkX4tdwkGLbqm1VfIT4" class="mc-btn mc-btn-download" target="_blank" rel="noopener noreferrer">Download</a>
      </span>
    </div>
  </div>

</div>

<script>
document.addEventListener('DOMContentLoaded', function () {
  var bar = document.getElementById('original-machine-filters');
  if (!bar) return;
  var cards = document.querySelectorAll('#original-machines-list .machine-card');
  bar.querySelectorAll('.mf-btn').forEach(function (btn) {
    btn.addEventListener('click', function () {
      bar.querySelectorAll('.mf-btn').forEach(function (b) {
        b.classList.remove('active');
        b.setAttribute('aria-pressed', 'false');
      });
      btn.classList.add('active');
      btn.setAttribute('aria-pressed', 'true');
      var filter = btn.dataset.filter;
      cards.forEach(function (card) {
        card.style.display = (filter === 'all' || card.dataset.diff === filter) ? 'flex' : 'none';
      });
    });
  });
});
</script>
<!-- ORIGINAL-MACHINES:END -->

---

## Chapter List

<div class="machines-list">

  <div class="machine-card" data-os="linux" data-diff="easy">
    <div class="mc-left"><span class="mc-os linux">⚡</span><div><h4 class="mc-name">Temperance</h4><span class="mc-ip">temperance.hackmyvm.eu:9988</span></div></div>
    <div class="mc-mid"><span class="mc-tech">Chapter 1 - 33-level raw TCP protocol and data-transformation lab - 33/33 levels complete</span></div>
    <div class="mc-right"><span class="mc-diff easy">Complete</span><a href="{{ '/labs/writeups/hmvlabs/temperance/' | relative_url }}" class="mc-btn">Writeup →</a></div>
  </div>

  <div class="machine-card" data-os="linux" data-diff="medium">
    <div class="mc-left"><span class="mc-os linux">⚡</span><div><h4 class="mc-name">Hades</h4><span class="mc-ip">hades.hackmyvm.eu:6666</span></div></div>
    <div class="mc-mid"><span class="mc-tech">Chapter 2 - Debian 13 escalation arena - 50/50 visible flags, 8/11 hidden slots submitted</span></div>
    <div class="mc-right"><span class="mc-diff medium">Partial</span><a href="{{ '/labs/writeups/hmvlabs/hades/' | relative_url }}" class="mc-btn">Writeup →</a></div>
  </div>

  <div class="machine-card" data-os="linux" data-diff="medium">
    <div class="mc-left"><span class="mc-os linux">⚡</span><div><h4 class="mc-name">Venus</h4><span class="mc-ip">venus.hackmyvm.eu:5000</span></div></div>
    <div class="mc-mid"><span class="mc-tech">Chapter 3 - Linux escalation arena - 50/50 visible flags, 8/17 hidden slots submitted</span></div>
    <div class="mc-right"><span class="mc-diff medium">Partial</span><a href="{{ '/labs/writeups/hmvlabs/venus/' | relative_url }}" class="mc-btn">Writeup →</a></div>
  </div>

</div>

---

## 📌 Notes

- All chapters were played against the official HackMyVM Labs service under the platform's authorized lab terms.
- Hidden-flag layers are reported exactly as observed. All discovered hidden flags have been submitted and accepted; unresolved slots are documented rather than guessed.
