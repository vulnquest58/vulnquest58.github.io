---
layout: page
title: "ANSI Color Flag - HackMyVM Writeup"
subtitle: "Challenge 016 is a description-only puzzle. The challenge page renders the flag wearing ANSI SGR colour codes that are embedded as literal text: the first part of the brace payload is painted red (SGR 31), a filler phrase keeps the default terminal colour (SGR 39), and the last part is painted green (SGR 32)."
permalink: /ctf/writeups/challenges/misc/016-ansi-color-flag/
category: misc
challenge_name: "ANSI Color Flag"
difficulty: "N/A"
event: "HackMyVM"
points: "N/A"
solves: "N/A"
---

## 🚩 Challenge Overview

- **Platform:** HackMyVM
- **Challenge:** #016 — ANSI Color Flag
- **Category:** Misc
- **Author:** @sml
- **Difficulty:** Not rated by the platform
- **Flag:** `HMV{greentheflag}`

Challenge 016 is a description-only puzzle. The challenge page renders the flag
wearing ANSI SGR colour codes that are embedded as literal text: the first part
of the brace payload is painted red (SGR 31), a filler phrase keeps the default
terminal colour (SGR 39), and the last part is painted green (SGR 32). Only the
green run is a valid, hint-free flag: `greentheflag`.

No archive is attached. The whole challenge lives in the page text, and the
solution is to read it the way the terminal was meant to render it.

---

## 📝 Description

The challenge page prints the following line:

```
HMV{\033[31mw\033[31mh\033[31my\033[31m i\033[31mm \033[31mn\033[31mo\033[31mt \033[39m m\033[39ma\033[39my\033[39mb\033[39me \033[39mu\033[39ms\033[39me \033[32m g\033[32mr\033[32me\033[32me\033[32mn\033[32mt\033[32mh\033[32me\033[32mf\033[32ml\033[32ma\033[32mg\033[39m}
```

`\033[31m` switches to red, `\033[39m` restores the default foreground, and
`\033[32m` switches to green. Every visible letter after a colour code is
painted in that colour.

---

## 🔍 Analysis

### Reading the colour runs

Parsing the literal SGR sequences and grouping the brace payload by the colour
active at each character yields three runs:

| SGR code | Colour | Characters |
| --- | --- | --- |
| 31 | red | `why im not` (trailing space before the next code) |
| 39 | default | ` maybe use ` |
| 32 | green | ` greentheflag` |

The red run forms a taunt ("why im not [the flag]"), the default run a filler
("maybe use"), and the green run the answer. That matches the challenge's
framing: the description is a coloured hint, and the green segment is the flag.

Rendered literally, without stripping the ANSI semantics, the line reads:

```
HMV{why im not  maybe use  greentheflag}
```

which is not the intended flag string - it is the visual narrative, not the
answer. The green run alone - `greentheflag` - is.

### Why the green run wins

Three independent signals agree:

- The challenge is a misc/OSINT-flavoured reading exercise; a flag such as
  `why im not  maybe use  greentheflag` contains no leetspeak and two double
  spaces, which is not a plausible authored flag.
- The green colour is used exclusively for the final segment, and green is the
  conventional "success" colour - a deliberate visual cue.
- The mirrored THMOB writeup for this challenge reports `HMV{greentheflag}`.

---

## 💡 Solution / Approach

### Solver

`tools/solve_016.py` is stdlib-only and has no artifact to read. It embeds the
exact description string, parses the literal `\033[NNm` SGR tokens with a
regular expression, groups characters by the active colour, prints all three
runs for the record, and emits the green segment as the flag.

```powershell
python tools\solve_016.py
```

### Output

```
[*] source       : challenge description (literal ANSI SGR text)
[*] red   (31)   : 'why im not '
[*] default (39) : ' maybe use '
[*] green (32)   : ' greentheflag'
[*] rendered     : HMV{why im not  maybe use  greentheflag}
[+] FLAG         : HMV{greentheflag}
```

### Reliability Notes

This flag is recorded as `decided` in the local flag master: the source page
plus the mirrored THMOB writeup agree on `HMV{greentheflag}`, and the rendered
literal alternative is documented above rather than discarded. No live
submission was performed (the platform's submission endpoint is offline), so
the entry is confirmed by source corroboration, not by an `Accepted` response.

### Flag

```
HMV{greentheflag}
```

---

## 📚 Lessons Learned

- ANSI escape sequences pasted into challenge descriptions are content, not
  decoration: parse the SGR codes and read the text the way a terminal would.
- Colour is a semantic channel - authors use red for taunts and green for
  success, and that convention is often the entire hint.
- When a literal rendering of an ANSI-coloured string looks implausible (double
  spaces, no leetspeak, a taunt inside the braces), try the subset the colour
  semantics single out before treating the raw text as the answer.
- Description-only challenges still deserve a solver: encoding the description
  verbatim and parsing it makes the reasoning reproducible and auditable.

---

## 🧾 Evidence

- Solver: `tools/solve_016.py`
- Raw challenge page: `[private evidence archive]`
- Mirrored writeup: `[private evidence archive]`

---

## 📎 References

- HackMyVM challenge page: `https://hackmyvm.eu/challenge/016`
- Category index: `[private evidence archive]`
- [Source writeup and solver tooling](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Challenges/Misc/016-ANSI-Color-Flag)
- Browse all [HackMyVM Misc / Programming writeups]({{ '/ctf/challenges/misc/' | relative_url }})
