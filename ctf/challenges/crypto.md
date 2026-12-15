---
layout: page
title: Cryptography
subtitle: CTF cryptography challenge writeups by event and year
permalink: /ctf/challenges/crypto/
---
<p class="page-lead">Cryptography writeups from Google CTF, DEF CON, picoCTF, and other global competitions. Organized by year and event.</p>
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
<h4 class="cc-name">WeakRSA</h4>
</div>
<span class="cc-diff easy">Easy</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Crypto · <strong>Points</strong>: 100 · <strong>Solves</strong>: 610</p>
<p class="cc-desc">RSA cryptosystem configured with a small public exponent (e=3). Perform a cube root attack on the ciphertext to decrypt the message without factoring N.</p>
<div class="cc-tags"><span>RSA</span><span>Symmetric Crypto</span><span>Small Exponent</span><span>Cube Root</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/weakrsa/' | relative_url }}">Writeup →</a></div>
</div>
</div>

### HTB Cyber Apocalypse 2025

<div class="challenge-cards-list">
<div class="challenge-card" data-event="htb" data-year="2025">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge htb">HTB Cyber Apocalypse 2025</span>
<h4 class="cc-name">AES-Leak</h4>
</div>
<span class="cc-diff medium">Medium</span>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Crypto · <strong>Points</strong>: 250 · <strong>Solves</strong>: 198</p>
<p class="cc-desc">AES-CTR mode encryption reusing the same nonce/IV across different messages. Recover the keystream and decrypt the flag.</p>
<div class="cc-tags"><span>AES-CTR</span><span>Nonce Reuse</span><span>Keystream Recovery</span><span>Known Plaintext</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/aes-leak/' | relative_url }}">Writeup →</a></div>
</div>
</div>

---

<!-- hmv-section -->
## HackMyVM Challenges

<p class="page-lead">Solved <strong>HackMyVM</strong> cryptography challenge writeups, including the exact answer format, extraction steps, and the solver tooling retained in the source repository.</p>

<div class="challenge-cards-list">
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #001</span>
<h4 class="cc-name">Base64 Decoder</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 001 is a description-only crypto puzzle. Its entire payload is one Base64 string, aG12e2Jhc2U2NGRlY29kZXJ9, which decodes directly to hmv{base64decoder}.</p>
<div class="cc-tags"><span>Base64</span><span>Decoder</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/001-base64-decoder/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #004</span>
<h4 class="cc-name">Hex Encoded Flag</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 004 is a description-only crypto puzzle. The page supplies a single even-length hexadecimal string, 686d767b6d79666c61676973656173797d, which is simply the ASCII bytes of the flag written as hex pairs.</p>
<div class="cc-tags"><span>Hex</span><span>Encoded</span><span>Flag</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/004-hex-encoded-flag/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #010</span>
<h4 class="cc-name">Ascii85 Decoding</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 010 is a description-only puzzle with a punctuation-heavy payload, 853-3GB.eOG[ko/A7oS$FF=.</p>
<div class="cc-tags"><span>Ascii85</span><span>Decoding</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/010-ascii85-decoding/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #023</span>
<h4 class="cc-name">Cisco Type 7</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @sml · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 023 supplies the string 022E296D100B1622455D0A16031B130C11, which follows Cisco's type 7 password format: a two-digit decimal seed followed by hex-encoded ciphertext bytes.</p>
<div class="cc-tags"><span>Cisco</span><span>Type</span><span>7</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/023-cisco-type-7/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #035</span>
<h4 class="cc-name">Keyed Vigenere</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @BlackCage · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 035 presents a Vigenere ciphertext together with one known plaintext message, encrypted over the 36-symbol alphabet 1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZ.</p>
<div class="cc-tags"><span>Keyed</span><span>Vigenere</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/035-keyed-vigenere/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #044</span>
<h4 class="cc-name">Bech32 Format</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @ct0l4 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 044 is a format-identification question: the description shows a Bitcoin address beginning bc1qspg3vsx3pphrf[...] and asks what format it uses.</p>
<div class="cc-tags"><span>Bech32</span><span>Format</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/044-bech32-format/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #046</span>
<h4 class="cc-name">Recursive Encodings</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @tory11 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 046 ships a small zip whose only member, 046.txt, contains an assignment of two Base64-looking fragments followed by the expression x+y.</p>
<div class="cc-tags"><span>Recursive</span><span>Encodings</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/046-recursive-encodings/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #049</span>
<h4 class="cc-name">Pigpen Cipher</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @ct0l4 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 049 ships a zip whose only member, ourobouros, is a Base64-encoded PNG image of a glyph ciphertext.</p>
<div class="cc-tags"><span>Pigpen</span><span>Cipher</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/049-pigpen-cipher/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #051</span>
<h4 class="cc-name">Twin Hex Cipher</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @bloman · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 051 provides a 30-character base-36 string, 2zx42j1ji5x05cj64f2lt5zc56a6w0.</p>
<div class="cc-tags"><span>Twin</span><span>Hex</span><span>Cipher</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/051-twin-hex-cipher/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #056</span>
<h4 class="cc-name">Base2048</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @rpj7 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 056 is a description-only crypto puzzle. The page contains 38 non-Latin code points followed by the hint "Base what?": նҿԈೡ౾ଳߦϻݧWطಧÆѕఊ۷ܔѤɦධʪкೞƝݩবđӌࠒબຢԩݙυࢲڵࡔत Hint: Base what?</p>
<div class="cc-tags"><span>Base2048</span><span>Cryptography</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/056-base2048/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #057</span>
<h4 class="cc-name">Base65536 Payload</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @mao7un · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The description contains a short string of CJK and supplementary-plane code points instead of ciphertext.</p>
<div class="cc-tags"><span>Base65536</span><span>Payload</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/057-base65536-payload/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #058</span>
<h4 class="cc-name">D'ni Numerals</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @mao7un · <strong>Status</strong>: Solved</p>
<p class="cc-desc">058.zip contains challenge.png, a strip of six framed numerals in the D'ni (Myst universe) numeral system, which is base 25.</p>
<div class="cc-tags"><span>D'ni</span><span>Numerals</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/058-dni-numerals/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #061</span>
<h4 class="cc-name">Base64 Ternary Zip</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The hint "Too many bases." is literal. The attachment is a base64 text file whose decoded bytes are a nested ZIP; the inner member holds a binary string of ASCII 0/1 characters.</p>
<div class="cc-tags"><span>Base64</span><span>Ternary</span><span>Zip</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/061-base64-ternary-zip/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #062</span>
<h4 class="cc-name">Boarding Pass Barcode</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @BlackCage · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The attachment is a boarding pass image containing two Code 128 barcodes.</p>
<div class="cc-tags"><span>Boarding</span><span>Pass</span><span>Barcode</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/062-boarding-pass-barcode/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #066</span>
<h4 class="cc-name">Scytale Transposition</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The description is one base64 blob. Once decoded, the Chinese paragraph is actually a hexadecimal payload written with Chinese numeral characters and accented Latin letters: each whitespace-delimited group encodes one byte.</p>
<div class="cc-tags"><span>Scytale</span><span>Transposition</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/066-scytale-transposition/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #068</span>
<h4 class="cc-name">Unicode Homoglyphs</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">068.txt looks like ordinary English, but many characters are Unicode homoglyphs (fullwidth, Greek, Cyrillic, mathematical variants of Latin letters and spaces).</p>
<div class="cc-tags"><span>Unicode</span><span>Homoglyphs</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/068-unicode-homoglyphs/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #069</span>
<h4 class="cc-name">Nibble Offset</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The attachment is four bytes: 8d 08 13 b0. Splitting each byte into two nibbles and adding 0x40 maps the eight nibbles onto the glyph range @ABCDEFGHIJKLMNO, producing HM@HACK@.</p>
<div class="cc-tags"><span>Nibble</span><span>Offset</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/069-nibble-offset/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #071</span>
<h4 class="cc-name">Anonymous</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 071 ships a zip containing one text file whose hint is "Anonymous?</p>
<div class="cc-tags"><span>Anonymous</span><span>Cryptography</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/071-anonymous/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #080</span>
<h4 class="cc-name">Regex Validation</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @rpj7 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">The description is a single regular expression that the flag must match completely.</p>
<div class="cc-tags"><span>Regex</span><span>Validation</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/080-regex-validation/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #081</span>
<h4 class="cc-name">Whitespace and Morse</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @MrMidnight · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 081 ships a single message.txt that contains nothing but spaces, tabs and newlines.</p>
<div class="cc-tags"><span>Whitespace</span><span>Morse</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/081-whitespace-and-morse/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #082</span>
<h4 class="cc-name">Mixed UTF Encodings</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @kerszi · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 082 distributes a 61-byte binary file whose hint — "8Universal 16Threads of 32Friendship" — encodes the byte widths 8, 16 and 32.</p>
<div class="cc-tags"><span>Mixed</span><span>UTF</span><span>Encodings</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/082-mixed-utf-encodings/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #087</span>
<h4 class="cc-name">Rubik's Cube XOR</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @ll104567 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 087 presents a base64 blob, a key and a cube-themed prompt.</p>
<div class="cc-tags"><span>Rubik's</span><span>Cube</span><span>XOR</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/087-rubiks-cube-xor/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #089</span>
<h4 class="cc-name">Base64 Hex Reverse</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @ethnetsky · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 089 is a description-only three-layer encoding: base64 first, a space-separated hexadecimal string second, and a byte-order reversal last.</p>
<div class="cc-tags"><span>Base64</span><span>Hex</span><span>Reverse</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/089-base64-hex-reverse/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #090</span>
<h4 class="cc-name">RSA Wrong Exponent</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @g2f1 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 090 hands over p, q, the ciphertext and e = 15, with the taunt "it should be easy now or not?".</p>
<div class="cc-tags"><span>RSA</span><span>Wrong</span><span>Exponent</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/090-rsa-wrong-exponent/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #091</span>
<h4 class="cc-name">RSA Fifth Root</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @g2f1 · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 091 gives n, c and e = 15 with the hint that "you just need to know yourself".</p>
<div class="cc-tags"><span>RSA</span><span>Fifth</span><span>Root</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/091-rsa-fifth-root/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #092</span>
<h4 class="cc-name">MD5 Sandwich</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @josemlwdf · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 092 is a description-only crypto puzzle built around a layered encoding: base64 outside, hexadecimal in the middle, and an MD5 digest at the core - hence "MD5 sandwich".</p>
<div class="cc-tags"><span>MD5</span><span>Sandwich</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/092-md5-sandwich/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #093</span>
<h4 class="cc-name">Rotating and Watching</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @KOREONE · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 093 is a description-only crypto puzzle. The page contains a single quoted string that is not ASCII plaintext: f5abbe5b_fbbbdfed7acehd7b_fcd_fhdaebf3dec5cg The hints are in the description text itself: "Rotating and watching" and "reversed".</p>
<div class="cc-tags"><span>Rotating</span><span>Watching</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/093-rotating-and-watching/' | relative_url }}">Writeup →</a></div>
</div>
<div class="challenge-card" data-event="hmv" data-year="hmv">
<div class="cc-header">
<div class="cc-title-area">
<span class="cc-event-badge hmv">HackMyVM #094</span>
<h4 class="cc-name">Rotating Shields</h4>
</div>
</div>
<div class="cc-body">
<p><strong>Category</strong>: Cryptography · <strong>Author</strong>: @KOREONE · <strong>Status</strong>: Solved</p>
<p class="cc-desc">Challenge 094 ships a single NASM source file. Assembled and executed, it prints a list of 18 decimal values: 0 0 0 153 82 76 202 3 123 126 241 17 0 12 206 189 108 86 The program contains no decryption logic.</p>
<div class="cc-tags"><span>Rotating</span><span>Shields</span></div>
</div>
<div class="cc-solution"><a class="cc-btn" href="{{ '/ctf/writeups/challenges/crypto/094-rotating-shields/' | relative_url }}">Writeup →</a></div>
</div>
</div>
