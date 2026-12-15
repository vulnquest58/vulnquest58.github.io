---
layout: page
title: Digital Forensics
subtitle: CTF forensics challenge writeups by event and year
permalink: /ctf/challenges/forensics/
---
<p class="page-lead">Digital forensics and incident response (DFIR) writeups from Google CTF, DEF CON, picoCTF, and other global competitions. Organized by year and event.</p>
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
<h4 class="cc-name">PacketMonster</h4>
</div>
<span class="cc-diff easy">Easy</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Forensics · <strong>Points</strong>: 100 · <strong>Solves</strong>: 580</p>
<p class="cc-desc">A network PCAP file containing suspicious port scanning and TCP streams. Locate the payload transmission stream and carve out the hidden files.</p>
<div class="cc-tags"><span>PCAP</span><span>Wireshark</span><span>TCP Stream</span><span>File Carving</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/packetmonster/' | relative_url }}">Writeup →</a></div>
</div>
</div>

### HTB Cyber Apocalypse 2025

<div class="challenge-cards-list">
<div class="challenge-card" data-event="htb" data-year="2025">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge htb">HTB Cyber Apocalypse 2025</span>
<h4 class="cc-name">MemDissect</h4>
</div>
<span class="cc-diff medium">Medium</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Forensics · <strong>Points</strong>: 260 · <strong>Solves</strong>: 140</p>
<p class="cc-desc">Memory dump of a Windows Server compromised via LSASS dumping. Use Volatility 3 to locate the LSASS process and recover NT hashes.</p>
<div class="cc-tags"><span>Volatility 3</span><span>Memory Forensics</span><span>LSASS</span><span>Credential Dumping</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/memdissect/' | relative_url }}">Writeup →</a></div>
</div>
</div>
---

<!-- hmv-section -->
## HackMyVM Challenges

<p class="page-lead">Solved <strong>HackMyVM</strong> steganography challenge writeups, including the exact answer format, extraction steps, and the solver tooling retained in the source repository.</p>

<div class="challenge-cards-list">
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #019</span>
<h4 class="cc-name">Ascii Art QR</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 019 ships a single 588-byte text file, 019.txt. It contains 11 lines of Unicode half-block glyphs (▀, ▄, █) separated by dots.</p>
<div class="cc-tags"><span>Ascii</span><span>Art</span><span>QR</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/019-ascii-art-qr/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #022</span>
<h4 class="cc-name">Bluebird Overlay</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 022 ships a 535x379 RGB photograph. On a first look it is an ordinary photo, but a small rectangular patch pasted into the top-right sky area contains eight blue-grey bird silhouettes perched on a double wire.</p>
<div class="cc-tags"><span>Bluebird</span><span>Overlay</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/022-bluebird-overlay/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #025</span>
<h4 class="cc-name">Alpha Calendar</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 025 ships a 2000x1995 RGBA PNG whose RGB channels are entirely zero.</p>
<div class="cc-tags"><span>Alpha</span><span>Calendar</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/025-alpha-calendar/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #028</span>
<h4 class="cc-name">Double Encoded Audio</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 028 ships a 43.19-second WAV: mono, 8-bit PCM, 8 kHz.</p>
<div class="cc-tags"><span>Double</span><span>Encoded</span><span>Audio</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/028-double-encoded-audio/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #030</span>
<h4 class="cc-name">QR So Special</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 030 hides a flag in a PNG that looks like an ordinary pixel-art plant.</p>
<div class="cc-tags"><span>QR</span><span>Special</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/030-qr-so-special/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #038</span>
<h4 class="cc-name">Slowed Speech</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 038 ships a single MP3 that is only 0.418 seconds long but already contains an entire sentence: a voice spells out the flag letters at a speed no human can parse.</p>
<div class="cc-tags"><span>Slowed</span><span>Speech</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/038-slowed-speech/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #040</span>
<h4 class="cc-name">JSFuck Decoding</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 040 contains an 8,361-byte text file written with nothing but the six characters !, (, ), +, [ and ] — classic JSFuck.</p>
<div class="cc-tags"><span>JSFuck</span><span>Decoding</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/040-jsfuck-decoding/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #045</span>
<h4 class="cc-name">Undercover</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @rpj7 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 045 ships a zip that looks ordinary: one entry, image.png, a masked "Anonymous" figure on a transparent background with a pink diamond.</p>
<div class="cc-tags"><span>Undercover</span><span>Steganography</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/045-undercover/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #063</span>
<h4 class="cc-name">Snow Whitespace</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @0xpwn · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 063 is a whitespace steganography puzzle. The attachment is a ZIP containing 063.txt, a 671-byte text file whose only interesting property is its pattern of spaces and tabs.</p>
<div class="cc-tags"><span>Snow</span><span>Whitespace</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/063-snow-whitespace/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #064</span>
<h4 class="cc-name">Play with Pixels</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @rpj7 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 064 is a parity-based image steganography puzzle. The attachment contains a photo, challenge.png, and a skeleton PIL script, decodesteg.py, whose pixel loop does nothing and whose comment asks "Can you find the flag hidden in the image?".</p>
<div class="cc-tags"><span>Play</span><span>Pixels</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/064-play-with-pixels/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #073</span>
<h4 class="cc-name">Corgi</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @tao · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 073 is a hint-less LSB steganography task. The attached PNG contains no metadata, appended data, or visible text, and conventional LSB extraction (one bit plane applied equally to every channel) returns noise.</p>
<div class="cc-tags"><span>Corgi</span><span>Steganography</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/073-corgi/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #074</span>
<h4 class="cc-name">XOR Cat</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @tao · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 074 combines a binary hint with RGB LSB steganography.</p>
<div class="cc-tags"><span>XOR</span><span>Cat</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/074-cat-xor/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #085</span>
<h4 class="cc-name">Nested Archive</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @Kaali · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 085 hides the flag behind container confusion rather than bit-level steganography.</p>
<div class="cc-tags"><span>Nested</span><span>Archive</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/085-nested-archive/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #086</span>
<h4 class="cc-name">LSB Red Plane</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Steganography · <strong>Author</strong>: @Kaali · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 086 is a classic LSB challenge with a planted decoy.</p>
<div class="cc-tags"><span>LSB</span><span>Red</span><span>Plane</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/forensics/086-lsb-red-plane/' | relative_url }}">Writeup →</a></div>
</div>
</div>
