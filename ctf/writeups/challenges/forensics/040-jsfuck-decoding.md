---
layout: page
title: "JSFuck Decoding - HackMyVM Writeup"
subtitle: "Challenge 040 contains an 8,361-byte text file written with nothing but the six characters !, (, ), +, [ and ] — classic JSFuck."
permalink: /ctf/writeups/challenges/forensics/040-jsfuck-decoding/
category: forensics
challenge_name: "JSFuck Decoding"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #040 — JSFuck Decoding
- **Category:** Stego
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{jslovesxss}`

Challenge 040 contains an 8,361-byte text file written with nothing but the six
characters `!`, `(`, `)`, `+`, `[` and `]` — classic JSFuck. The payload is a
complete JavaScript program that rebuilds the string

```
alert("HMV{jslovesxss}")
```

at runtime through `Function`, `eval`, `split`, `join` and octal escapes, then
calls `alert`. The flag is the alert argument. Rather than trusting a browser,
the repository bundles a small Python interpreter for exactly this JSFuck
dialect that evaluates the payload, captures the reconstructed program and
prints the flag deterministically.

---

## 📝 Description

> Obtain the flag.

Attachment: `040.zip` containing:

- `040.txt` — 8,361 bytes of JSFuck (UTF-8, no line breaks).

Triage:

- Alphabet check: the file uses only `! ( ) + [ ]` and nothing else — 100%
  JSFuck, no embedded data, no ZIP/PNG magic, no comments.
- No metadata or appended bytes; the whole file is the program.
- Length is large because every JavaScript primitive must be spelled out from
  six symbols (`![]` = false, `!![]` = true, `+[]` = 0, `[]+{}`-style tricks,
  etc.).

---

## 🔍 Analysis

### What the program builds

JSFuck can express any JavaScript with six characters. This payload composes
its output in several stages, all observable by instrumenting the chain:

1. A string containing the target program with letter runs and octal codes
   separated by the literal `t` is produced, then split on `t`:

   ```
   aler | 164 | 50 | 42 | 110 | 115 | 126 | 173 | 152sl | 157 | 166es |
   170ss | 175 | 42 | 51
   ```

   (15 parts.)
2. The split array is joined with a single backslash. The separator itself is
   derived inside the payload as `String(RegExp("/"))[1]` — a neat trick: V8
   stores the source of `RegExp("/")` as `\/`, so the string form is `/\//`
   and index 1 is the backslash. Joining yields:

   ```
   aler\164\50\42\110\115\126\173\152sl\157\166es\170ss\175\42\51
   ```

   The join method name is itself assembled from single characters, including
   `j` taken from `[object Array Iterator]` (the stringified `entries()`
   iterator).
3. `Function('return"' + joined + '"')()` parses that text as a string literal,
   decoding the **octal escapes** (`\164` = `t`, `\50` = `(`, `\42` = `"`, and
   so on) into:

   ```
   alert("HMV{jslovesxss}")
   ```

4. `eval` executes the reconstructed program; `alert` receives
   `HMV{jslovesxss}`.

### Reproducing it without a browser

A JS engine is the obvious tool (`node` with `alert` instrumented prints the
argument), but this repository prefers a self-contained, auditable solve. The
bundled Python script is a mini-interpreter for the JSFuck dialect used here:

- literals (`[]`, `[x]`, `+`, `!`) with JavaScript coercion and `toString`;
- property access for Array, String, Number, Function, RegExp and the
  array/string iterator objects;
- the Annex-B HTML string methods that JSFuck relies on to build letters
  (`bold`, `italics`, `fixed`, `small`, `fontcolor`, ...);
- `Function`, `eval`, `split`, `join`, `escape`/`unescape`, and `RegExp`;
- correct V8 nuance: a RegExp built from the string `"/"` has source `\/`
  (V8's `EscapeRegExpPattern` escapes forward slashes), so
  `String(RegExp("/"))` is `/\//`, not `///`.

Parsing the payload as an expression AST and evaluating it with those
semantics surfaces the same reconstructed program as Node, including the
backslash separator and the octal-escape string, and finally the flag.

---

## 💡 Solution / Approach

### Decode the JSFuck

1. Extract `040.txt` from `040.zip`.
2. Confirm the alphabet (only `! ( ) + [ ]`); the file is pure JSFuck.
3. Either paste the payload into a JSFuck decoder, or run it in a JavaScript
   engine with `alert` hooked to print its argument instead of opening a
   dialog. The reconstructed code is `alert("HMV{jslovesxss}")`.
4. The alert argument is the flag: `HMV{jslovesxss}`.
5. For a dependency-free run, use the bundled solver, which evaluates the full
   chain in Python and shows the intermediate values.

### Evidence

```
$ python -X utf8 -u tools\solve_040.py
artifact     : 040.zip -> 040.txt (8361 bytes)
alphabet     : only ! ( ) + [ ]  (JSFuck)
split('t')   : 15 parts
join sep     : '\\'  (String(RegExp('/'))[1])
joined       : aler\164\50\42\110\115\126\173\152sl\157\166es\170ss...
program      : alert("HMV{jslovesxss}")

FLAG: HMV{jslovesxss}
```

The payload was also executed under Node with `global.alert` instrumented; it
printed `HMV{jslovesxss}` as well, independently of the Python interpreter.

### Reliability Notes

The flag is recorded as `source-reported` and cannot be verified by submitting
to the platform from this environment. It was validated locally twice: by
running the original payload in Node with `alert` hooked, and by evaluating it
with the bundled stdlib-only interpreter, which reconstructs the exact program
`alert("HMV{jslovesxss}")` from the artifact. The public reference writeup for
challenge 040 reports the same alert line. The interpreter implements only the
subset of JavaScript exercised by this payload, which is sufficient here but
not a general JSFuck decoder.

---

## 📚 Lessons Learned

1. JSFuck is JavaScript, not encryption: the fastest route is to execute it with
   `alert`/`eval` instrumented, then read the reconstructed source.
2. Runtime string-building hides the payload well; following the chain stage by
   stage (`split` → `join` → `Function` → `eval`) makes it transparent.
3. Engine quirks matter when emulating: V8 escapes `/` inside `RegExp.source`,
   which changes the join separator and can silently corrupt a naive
   reimplementation.
4. Two independent evaluators (Node and a custom interpreter) turn a "trust the
   decoder website" solve into a verifiable one.
5. Six-character obfuscation inflates size dramatically; 8 KB of symbols can
   decode to a one-line program.

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/040`
- Download: `https://downloads.hackmyvm.eu/challenges/040.zip`
- Public writeup approach (JSFuck online decoder yielding
  `alert("HMV{jslovesxss}")`) confirmed against the mirrored third-party
  reference for challenge 040.
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Stego/040-JSFuck-Decoding)
- Browse all [HackMyVM Steganography / Forensics writeups]({{ '/ctf/challenges/forensics/' | relative_url }})
