---
layout: page
title: "Temperance - HMVLabs Chapter 1 Writeup"
subtitle: "A 33-level raw-TCP protocol and data-transformation laboratory on HackMyVM, completed end to end with a modular byte-exact solver."
permalink: /labs/writeups/hmvlabs/temperance/
platform: "HackMyVM Labs"
machine_name: "Temperance"
difficulty: "N/A"
os: "N/A"
---

## 🚩 Engagement Overview

| Field | Value |
| --- | --- |
| Platform | HackMyVM / HMVLabs |
| Lab | Temperance - Chapter 1 |
| Service | `temperance.hackmyvm.eu:9988` |
| Protocol | Raw TCP challenge/response |
| Assessment type | Authorized CTF laboratory assessment |
| Result | 33/33 levels submitted |
| Primary evidence | `[private evidence archive]` |

## 🧭 Executive Summary

Temperance is a 33-level protocol and data-transformation laboratory. Each
level presents a challenge over a raw TCP socket and expects a precise answer
in return. The challenges progress from simple echo and text transformations
to image analysis, OCR, JWT handling, geospatial calculations, XOR, QR
decoding, and permutation search.

All 33 levels were completed and submitted. The key protocol finding is that
answers must be sent as raw bytes, not with a line-oriented `sendline`, unless
the challenge itself requires a newline. Level 01 contains two echo rounds,
which is an exception to the otherwise one-request/one-answer flow.

The final submission pass reported levels 00-05 as already accepted and
accepted levels 06-32. Levels 00-01 were submitted during initial protocol
testing; levels 03-05 were accepted in a separate test before the final pass.

## 🏁 Flag Summary

| Level | Technique | Flag |
| --- | --- | --- |
| 00 | Echo | `HMV{hell0friendz}` |
| 01 | Echo twice | `HMV{3ch03zlol}` |
| 02 | Uppercase | `HMV{uPP3rc4z3z}` |
| 03 | Base64 decode | `HMV{baz364WTF}` |
| 04 | Reverse | `HMV{r3vr3vr3v}` |
| 05 | Last five bytes | `HMV{l4ztf1v3wh0t}` |
| 06 | Byte length | `HMV{idkl3ng7hzZz}` |
| 07 | Hex decode | `HMV{zup3rh3x4haha}` |
| 08 | Integer sum | `HMV{1l34rnzum}` |
| 09 | ROT13 | `HMV{r0t13izmyfr1end}` |
| 10 | Numeric sort and concatenate | `HMV{1mthez0rt3r}` |
| 11 | Morse decode | `HMV{d0tz4ndashez}` |
| 12 | String repetition | `HMV{ztr1ngc0nc4444t3nat3}` |
| 13 | Alphabetically last word | `HMV{WTF1zthatl3vel}` |
| 14 | Character count | `HMV{f1ndthec0rrectch4r}` |
| 15 | Arithmetic sequence | `HMV{s3qu3nz3123}` |
| 16 | PNG dimensions | `HMV{p4int3rPNGfile}` |
| 17 | PNG alpha pixel | `HMV{RGBAsteg0u}` |
| 18 | Bytes to binary | `HMV{0n3sandz3r0esuhm}` |
| 19 | Base64 ZIP text | `HMV{z1pandtxtar3h3r3}` |
| 20 | MD5 dictionary lookup | `HMV{r0ckur0ckme}` |
| 21 | Bytes to KiB string | `HMV{k1l0b33tz}` |
| 22 | Decimal to ASCII | `HMV{4sc111sg00d}` |
| 23 | PNG alpha steganography | `HMV{n00bzt3g0}` |
| 24 | HTTP body | `HMV{1nt3rn3tw0w}` |
| 25 | HTTP response header | `HMV{h3ad3rc0ntr0l}` |
| 26 | OCR digits | `HMV{c4ptchm3numb3rz}` |
| 27 | Parse passwd-style UID | `HMV{pr0xykn0wur1d}` |
| 28 | JWT payload | `HMV{jWth4f4ck}` |
| 29 | Geodesic distance | `HMV{wh3r314ml0st}` |
| 30 | Repeating-key XOR | `HMV{x0rmex0ru}` |
| 31 | QR decode | `HMV{4rtQRc0d3z}` |
| 32 | Permutation to MD5 | `HMV{p3rmut4t10n0np3r}` |

## 💡 Solutions

### 00-08: Basic transformations

```python
import base64

def solve00(data: bytes) -> bytes:
    return data

def solve02(data: bytes) -> bytes:
    return data.upper()

def solve03(data: bytes) -> bytes:
    return base64.b64decode(data)

def solve04(data: bytes) -> bytes:
    return data[::-1]

def solve05(data: bytes) -> bytes:
    return data[-5:]

def solve06(data: bytes) -> str:
    return str(len(data))

def solve07(data: bytes) -> bytes:
    return bytes.fromhex(data.decode())

def solve08(data: bytes) -> str:
    return str(sum(map(int, data.split())))
```

Level 01 performs two receive/echo rounds before returning the flag.

### 09-15: Text decoding and parsing

```python
import codecs

def solve09(data: bytes) -> str:
    return codecs.decode(data.decode(), "rot_13")

def solve10(data: bytes) -> str:
    return "".join(map(str, sorted(map(int, data.split()))))

MORSE_SYMBOLS = (
    ".- -... -.-. -.. . ..-. --. .... .. .--- -.- .-.. -- -. --- .--. "
    "--.- .-. ... - ..- ...- .-- -..- -.-- --.. ----- .---- ..--- ...-- "
    "....- ..... -.... --... ---.. ----."
).split()
MORSE_TO_TEXT = dict(zip(MORSE_SYMBOLS, "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"))

def solve11(data: bytes) -> str:
    return "".join(MORSE_TO_TEXT[token] for token in data.decode().split())

def solve12(data: bytes) -> str:
    text, count = data.decode().split()
    return text * int(count)

def solve13(data: bytes) -> str:
    words = data.decode().strip().removeprefix("[").removesuffix("]").split()
    return max(words)

def solve14(data: bytes) -> str:
    text, character = data.decode().rsplit(" ", 1)
    return str(text.count(character))

def solve15(data: bytes) -> str:
    numbers = list(map(int, data.split()))
    return str(numbers[-1] + (numbers[1] - numbers[0]))
```

Level 10 must sort integers, not numeric strings, because different digit lengths sort incorrectly as text.

### 16-23: Images, archives, and hashes

```python
import base64
import io
import zipfile

from PIL import Image

def image_from_base64(data: bytes) -> Image.Image:
    return Image.open(io.BytesIO(base64.b64decode(data)))

def solve16(data: bytes) -> str:
    width, height = image_from_base64(data).size
    return f"{width}x{height}"

def solve17(data: bytes) -> str:
    image = image_from_base64(data).convert("RGBA")
    return str(image.getpixel((0, 0))[3])

def solve18(data: bytes) -> str:
    return "".join(f"{byte:08b}" for byte in data)

def solve19(data: bytes) -> bytes:
    with zipfile.ZipFile(io.BytesIO(base64.b64decode(data))) as archive:
        return archive.read(archive.namelist()[0]).strip()

def solve21(data: bytes) -> str:
    return f"{int(data) / 1024:.2f}KB"

def solve22(data: bytes) -> str:
    return "".join(chr(int(value)) for value in data.split())

def solve23(data: bytes) -> str:
    image = image_from_base64(data).convert("RGBA")
    return "".join(
        chr(image.getpixel((x, y))[3])
        for x in range(image.width)
        for y in range(image.height)
    )
```

Level 20 requires hashing the first 50 RockYou words and matching the supplied MD5. A small candidate list is sufficient.

### 24-29: HTTP, OCR, JWT, and distance

```python
import re
from urllib.parse import urlparse

import jwt
import requests
from geopy.distance import geodesic

ALLOWED_HOST = "temperance.hackmyvm.eu"

def get_challenge_url(data: bytes) -> requests.Response:
    url = data.decode().strip()
    parsed = urlparse(url)
    if parsed.scheme not in {"http", "https"} or parsed.hostname != ALLOWED_HOST:
        raise ValueError("unexpected challenge URL")
    response = requests.get(url, timeout=10)
    response.raise_for_status()
    return response

def solve24(data: bytes) -> str:
    return get_challenge_url(data).text

def solve25(data: bytes) -> str:
    return get_challenge_url(data).headers["Hmv-Code"]

def solve27(data: bytes) -> str:
    for line in get_challenge_url(data).text.splitlines():
        fields = line.split(":")
        if len(fields) >= 3 and fields[0] == "proxy":
            return fields[2]
    raise ValueError("proxy user not found")

def solve28(data: bytes) -> str:
    claims = jwt.decode(data.decode(), "secret", algorithms=["HS256"])
    return claims["HMVKey"]

COORDINATES = re.compile(
    r"Lat:\s*(-?\d+(?:\.\d+)?)\s+Lon:\s*(-?\d+(?:\.\d+)?)\s*-\s*"
    r"Lat:\s*(-?\d+(?:\.\d+)?)\s+Lon:\s*(-?\d+(?:\.\d+)?)"
)

def solve29(data: bytes) -> str:
    match = COORDINATES.fullmatch(data.decode().strip())
    if not match:
        raise ValueError("unexpected coordinate format")
    lat_a, lon_a, lat_b, lon_b = map(float, match.groups())
    return f"{geodesic((lat_a, lon_a), (lat_b, lon_b)).kilometers:.3f}"
```

Level 25 uses the actual response header `Hmv-Code`; the mission text's `HMV-Header` label is not the header name. Level 29 needs geodesic distance, not a simple haversine approximation, to reproduce the expected three-decimal result.

Level 26 is OCR:

```python
import pytesseract

def solve26(data: bytes) -> str:
    image = image_from_base64(data)
    text = pytesseract.image_to_string(
        image,
        config="--psm 7 -c tessedit_char_whitelist=0123456789",
    )
    return "".join(character for character in text if character.isdigit())
```

### 30-32: XOR, QR, and permutations

```python
import hashlib
import itertools

from pyzbar.pyzbar import decode as decode_barcodes

def solve30(data: bytes) -> bytes:
    key = b"HMV"
    return bytes(value ^ key[index % len(key)] for index, value in enumerate(data))

def solve31(data: bytes) -> str:
    image = image_from_base64(data)
    decoded = decode_barcodes(image)
    if not decoded:
        raise ValueError("no QR payload detected")
    return "".join(item.data.decode("utf-8") for item in decoded)

def solve32(data: bytes) -> str:
    target, characters = data.decode().split()
    for candidate in itertools.permutations(characters):
        candidate = "".join(candidate)
        if hashlib.md5(candidate.encode()).hexdigest() == target:
            return candidate
    raise ValueError("no permutation matched")
```

Level 30 operates on raw bytes, not decoded text, because XOR can produce non-printable values. Level 32 is feasible only for short strings; duplicate characters can be deduplicated to reduce work.

## 🔬 Methodology

1. Connect to the service and read the level banner.
2. Send the level identifier exactly as requested.
3. Read the challenge payload as raw bytes.
4. Decode or analyze the payload locally.
5. Return the raw answer without an added newline unless required by the
   challenge.
6. Record the returned flag and submit it through the HMV portal.

The solver was intentionally kept modular: each level has a dedicated pure
function, while the socket loop handles framing, retries, and logging. This
made it possible to re-run individual levels without repeating the network
interaction.

## 🧰 Tooling

| Category | Tools / Libraries |
| --- | --- |
| Network | Python sockets, raw TCP framing |
| Encoding | `base64`, `codecs`, `binascii` |
| Images | Pillow, pytesseract, pyzbar |
| Archives | `zipfile`, `io` |
| HTTP | `requests`, `urllib.parse` |
| Tokens | `PyJWT` |
| Geospatial | `geopy.distance.geodesic` |
| Hashing | `hashlib`, RockYou candidate list |
| Audio / data | raw byte processing, XOR |

## 🧾 Evidence and Reproducibility

- Original lab notes: `[private evidence archive]`
- Professional report: `[private evidence archive]`
- Full flag table and per-level solver functions are retained below.
- The assessment used only the published lab service and the local toolchain;
  no third-party writeups were used as a solution source.

## 📚 Lessons Learned

- Raw-byte framing matters. Line-oriented helpers can silently append bytes
  and break exact-match challenges.
- Protocol exceptions must be modeled explicitly; level 01 requires two
  receive/echo rounds.
- Sorting integers and sorting numeric strings are not equivalent.
- OCR and barcode libraries need deterministic preprocessing and whitelists
  to avoid false readings.
- Geodesic distance must use the correct model to reproduce three-decimal
  expected values.
- Hash and permutation challenges should be bounded before brute force.

## 📎 References

- [HackMyVM Temperance lab](https://hackmyvm.eu/hmvlabs/temperance)
- [HackMyVM platform](https://hackmyvm.eu)

*Assessment and documentation by vulnquest58. Result: 33/33 levels complete.*

- [Source writeup and evidence notes](https://github.com/vulnquest58/Writeups_Vulnquest/tree/main/HMV/Labs/Temperance)
