---
layout: page
title: Misc Hacking Challenges
subtitle: CTF miscellaneous & scripting challenge writeups by event and year
permalink: /ctf/challenges/misc/
---
<p class="page-lead">Miscellaneous, scripting, pyjails, and esoteric challenge writeups from Google CTF, DEF CON, picoCTF, and other global competitions. Organized by year and event.</p>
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
<h4 class="cc-name">Jailbreak</h4>
</div>
<span class="cc-diff easy">Easy</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Points</strong>: 110 · <strong>Solves</strong>: 590</p>
<p class="cc-desc">A Python PyJail interactive shell that blocks access to `import`, `os`, `sys`, and quotes. Escape the jail using subclasses references to read files.</p>
<div class="cc-tags"><span>Python Jail</span><span>Sandbox Escape</span><span>Subclasses</span><span>Builtins</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/jailbreak/' | relative_url }}">Writeup →</a></div>
</div>
</div>

### HTB Cyber Apocalypse 2025

<div class="challenge-cards-list">
<div class="challenge-card" data-event="htb" data-year="2025">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge htb">HTB Cyber Apocalypse 2025</span>
<h4 class="cc-name">Regex-Game</h4>
</div>
<span class="cc-diff medium">Medium</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Points</strong>: 230 · <strong>Solves</strong>: 290</p>
<p class="cc-desc">Write a single regular expression under 40 characters that matches valid mathematical equations but rejects maliciously injection vectors.</p>
<div class="cc-tags"><span>Regular Expressions</span><span>Input Validation</span><span>Constraints Bypass</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/regex-game/' | relative_url }}">Writeup →</a></div>
</div>
</div>

---

<!-- hmv-section -->
## HackMyVM Challenges

<p class="page-lead">Solved <strong>HackMyVM</strong> misc challenge writeups, including the exact answer format, extraction steps, and the solver tooling retained in the source repository.</p>

<div class="challenge-cards-list">
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #016</span>
<h4 class="cc-name">ANSI Color Flag</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 016 is a description-only puzzle. The challenge page renders the flag wearing ANSI SGR colour codes that are embedded as literal text: the first part of the brace payload is painted red (SGR 31), a filler phrase keeps the default terminal colour (SGR 39), and the last part is painted green (SGR 32).</p>
<div class="cc-tags"><span>ANSI</span><span>Color</span><span>Flag</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/016-ansi-color-flag/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #031</span>
<h4 class="cc-name">Morse Code Audio</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 031 ships a small archive containing 031.wav, a one-second-scale voice-less Morse transmission.</p>
<div class="cc-tags"><span>Morse</span><span>Code</span><span>Audio</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/031-morse-code-audio/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #032</span>
<h4 class="cc-name">Animated GIF Text</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 032 hides the flag in an animation: 032.gif is a GIF89a of six full-canvas frames, and each frame paints one fragment of the flag in the middle of the canvas - HMV, {, gif, are, fun, }.</p>
<div class="cc-tags"><span>Animated</span><span>GIF</span><span>Text</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/032-animated-gif-text/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #033</span>
<h4 class="cc-name">WEP Key Recovery</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 033 ships an 802.11 capture of WEP-protected traffic.</p>
<div class="cc-tags"><span>WEP</span><span>Key</span><span>Recovery</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/033-wep-key-recovery/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #039</span>
<h4 class="cc-name">JWT Leaked Claim</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @eMVee · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 039 ships a ZIP containing a single file, Challenge.txt, whose contents are a compact JWT signed with RS512.</p>
<div class="cc-tags"><span>JWT</span><span>Leaked</span><span>Claim</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/039-jwt-leaked-claim/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #041</span>
<h4 class="cc-name">KeePass Vault</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @eMVee · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 041 ships a KeePass database (Challenge.kdbx, KDBX 3.1) inside a ZIP.</p>
<div class="cc-tags"><span>KeePass</span><span>Vault</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/041-keepass-vault/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #043</span>
<h4 class="cc-name">Excel Macro Flag</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @eMVee · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 043 ships a macro-enabled Excel workbook. An .xlsm file is an Office Open XML package - a ZIP - and its VBA source lives in xl/vbaProject.bin.</p>
<div class="cc-tags"><span>Excel</span><span>Macro</span><span>Flag</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/043-excel-macro-flag/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #053</span>
<h4 class="cc-name">MD5 Hash Pattern</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @0xH3rshel · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 053 is description-only: it publishes three MD5 digests and a fourth digest wrapped as HMV{c761d942cf5fe4ba9ece382739afef4e}.</p>
<div class="cc-tags"><span>MD5</span><span>Hash</span><span>Pattern</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/053-md5-hash-pattern/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #060</span>
<h4 class="cc-name">G-Code Engraving</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @rpj7 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 060 ships a CNC engraving program (060.txt) that contains no flag string at all.</p>
<div class="cc-tags"><span>G</span><span>Code</span><span>Engraving</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/060-gcode-engraving/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #083</span>
<h4 class="cc-name">Hexdump PNG</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @Conper · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 083 ships a file named secret that is not binary data but an xxd-style hexdump of a PNG image.</p>
<div class="cc-tags"><span>Hexdump</span><span>PNG</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/083-hexdump-png/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #088</span>
<h4 class="cc-name">Phonetic Chinese</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Misc · <strong>Author</strong>: @tao · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 088 has no artifact; the entire challenge is a Chinese-character description that phonetically spells an English flag.</p>
<div class="cc-tags"><span>Phonetic</span><span>Chinese</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/misc/088-phonetic-chinese/' | relative_url }}">Writeup →</a></div>
</div>
</div>
