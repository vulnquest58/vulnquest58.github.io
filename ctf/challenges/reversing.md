---
layout: page
title: Reverse Engineering
subtitle: CTF reverse engineering challenge writeups by event and year
permalink: /ctf/challenges/reversing/
---
<p class="page-lead">Reverse engineering writeups from Google CTF, DEF CON, picoCTF, and other global competitions. Organized by year and event.</p>
<div class="challenge-year-nav">
<button class="mf-btn active" data-filter="all">All Years</button>
<button class="mf-btn" data-filter="hmv">HackMyVM</button>
<button class="mf-btn" data-filter="2025">2025</button>
<button class="mf-btn" data-filter="2024">2024</button>
</div>

---

## 2025 Challenges

### Google CTF 2025

<div class="challenge-cards-list">
<div class="challenge-card" data-event="google" data-year="2025">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge google">Google CTF 2025</span>
<h4 class="cc-name">FlagChecker</h4>
</div>
<span class="cc-diff easy">Easy</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reversing · <strong>Points</strong>: 110 · <strong>Solves</strong>: 541</p>
<p class="cc-desc">A simple C++ binary that validates user input character-by-character using nested math equations. Extract the equations to calculate the flag.</p>
<div class="cc-tags"><span>ELF x64</span><span>Static Analysis</span><span>Equation Solving</span><span>Z3 Solver</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/flagchecker/' | relative_url }}">Writeup →</a></div>
</div>
</div>

### picoCTF 2025

<div class="challenge-cards-list">
<div class="challenge-card" data-event="pico" data-year="2025">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge pico">picoCTF 2025</span>
<h4 class="cc-name">Transformer</h4>
</div>
<span class="cc-diff medium">Medium</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reversing · <strong>Points</strong>: 200 · <strong>Solves</strong>: 310</p>
<p class="cc-desc">Obfuscated Python bytecode (.pyc). Decompile, analyze custom execution VM structure, and reverse the state mutations to retrieve the original input.</p>
<div class="cc-tags"><span>Python VM</span><span>Bytecode Decompilation</span><span>uncompyle6</span><span>VM Analysis</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/transformer/' | relative_url }}">Writeup →</a></div>
</div>
</div>

---

<!-- hmv-section -->
## HackMyVM Challenges

<p class="page-lead">Solved <strong>HackMyVM</strong> reverse engineering challenge writeups, including the exact answer format, extraction steps, and the solver tooling retained in the source repository.</p>

<div class="challenge-cards-list">
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #021</span>
<h4 class="cc-name">Password Check</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @0xH3rshel · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The challenge archive contains a single file, 21.txt, and it is not source code: it is 21,982 bytes of CRLF-wrapped base64 that decodes to an ELF64 PIE named hmv021.</p>
<div class="cc-tags"><span>Password</span><span>Check</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/021-password-check/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #067</span>
<h4 class="cc-name">SHA512 Crack</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The archive contains two builds of one flag checker: 067/hmv067 (dynamic, linked against OpenSSL 3's libcrypto.so.3) and 067/hmv067-static (OpenSSL statically linked).</p>
<div class="cc-tags"><span>SHA512</span><span>Crack</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/067-sha512-crack/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #070</span>
<h4 class="cc-name">No Key Needed</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The archive holds hmv005 and hmv005-static, two UPX-packed ELF64 builds of the same program.</p>
<div class="cc-tags"><span>Key</span><span>Needed</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/070-no-key-needed/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #076</span>
<h4 class="cc-name">Do You know C?</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The archive contains two Linux ELF binaries: a small dynamically linked build and a large statically linked build of the same program.</p>
<div class="cc-tags"><span>C</span><span>Reverse Engineering</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/076-do-you-know-c/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #079</span>
<h4 class="cc-name">Just Reverse</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 079 ships a single unstripped ELF named hmv-011. Running it prints: OfEWQOMnyjKpNmULCvTZ That value looks like a random token, not a flag, and it is a decoy.</p>
<div class="cc-tags"><span>Just</span><span>Reverse</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/079-just-reverse/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #084</span>
<h4 class="cc-name">Hint In The File</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Reverse Engineering · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The archive holds two builds of one flag checker: hmv-012 (a 16,224-byte dynamic PIE) and hmv-012-static (a 1,034,944-byte static build).</p>
<div class="cc-tags"><span>Hint</span><span>File</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/reversing/084-hint-in-the-file/' | relative_url }}">Writeup →</a></div>
</div>
</div>
