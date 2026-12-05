

`carrier.png` hides a payload in the least-significant bits of its pixels. The parameters are not given: one of the three colour planes, one of two scan orders (row-major or column-major), and one of two bit-packing orders (most- or least-significant bit first) carries the real stream.

The real stream begins with the ASCII calibration marker `NBCAL`. Find the plane and orders for which the extracted stream starts with `NBCAL`; the other planes carry decoy streams.

After the 5-byte marker, the remaining bits are a payload encoded with a rate-3 repetition code: each payload bit is written three times. Recover the payload bits by majority vote, pack them most-significant-bit first into bytes, XOR with the repeating key in `key.txt` (hex), and decompress the result (gzip/zlib) to get the flag.
\


Ran inspect bit errors and decoy headers
Ran check decoys and full plane triplets

# PNG Cascade — Writeup

## Overview

Unzipping the archive gives three files: [README.md](file:///home/centeye/.gemini/antigravity/brain/53da8428-ff6d-45e0-9a42-68b7705aedb3/scratch/png_cascade/README.md), [carrier.png](file:///home/centeye/.gemini/antigravity/brain/53da8428-ff6d-45e0-9a42-68b7705aedb3/scratch/png_cascade/carrier.png) (a `384x384` RGB image), and [key.txt](file:///home/centeye/.gemini/antigravity/brain/53da8428-ff6d-45e0-9a42-68b7705aedb3/scratch/png_cascade/key.txt), which contains a 4-byte XOR key:

```
xor key (hex): 5a3c91e7
```

The prompt tells us the payload is hidden in the LSBs of one of the three colour planes (`R`, `G`, or `B`), read either row-major or column-major, and packed either MSB-first or LSB-first. The real stream starts with the 5-byte ASCII string `NBCAL`, followed by a rate-3 repetition-coded payload, XORed with the repeating key, and compressed with gzip or zlib.

## Finding the right parameters

There are only $3 \times 2 \times 2 = 12$ parameter combinations, so brute-forcing all of them on the first 40 bits (5 bytes) is instant. Checking the first 10 bytes of each combination gives:

```
R row MSB: b'NBXALE\xb7\x99\xe7Z'
R row LSB: b'rB\x1a\x822\xa2\xed\x99\xe7Z'
R col MSB: b'|v\xa3UPQdf\xd0t'
R col LSB: b'>n\xc5\xaa\n\x8a&f\x0b.'
G row MSB: b'@\x9c=\xdcc\x99\xe8\xbb\xb8:'
G row LSB: b'\x029\xbc;\xc6\x99\x17\xdd\x1d\\'
G col MSB: b'NBCAL\x1c\x01\xc7\xe3\xf1'
G col LSB: b'rB\xc2\x8228\x80\xe3\xc7\x8f'
B row MSB: b'NBKEYE\xb7\x99\xe7Z'
B row LSB: b'rB\xd2\xa2\x9a\xa2\xed\x99\xe7Z'
B col MSB: b'(K\x1f\to\xc3\xbeCd\xd9'
B col LSB: b'\x14\xd2\xf8\x90\xf6\xc3}\xc2&\x9b'
```

The red and blue planes actually carry decoy headers (`NBXAL` and `NBKEY` in row-major MSB-first order). Only the green plane (`channel 1`), scanned column-major and packed MSB-first, starts with `NBCAL`.

## Decoding the payload

After skipping the first 40 bits (`NBCAL`), the green plane has $(384 \times 384 - 40) = 147416$ bits left. Grouping those into 3-bit triplets (dropping the last 2 leftover bits) gives `49138` triplets. Taking a majority vote (`sum >= 2`) recovers `49138` payload bits, which pack MSB-first into `6142` bytes.

XORing those bytes against `5a3c91e7` repeating gives a buffer starting with:

```
1f 8b 08 00 00 00 00 00 02 ff 4b cb 49 4c af 4e ...
```

`1f 8b 08` is a standard gzip header. One minor gotcha here is that passing the entire 6142-byte buffer directly to Python's `gzip.decompress()` fails with `Not a gzipped file (b']G')`. That happens because the embedded gzip stream is only 48 bytes long, and the remaining `6094` bytes decoded from the rest of the green plane are just unencoded image LSBs. When `gzip.decompress()` sees trailing non-gzip data after the end of the first member, it tries to parse another gzip member and errors out.

Using a streaming decompressor (`zlib.decompressobj(16 + zlib.MAX_WBITS)`) stops cleanly at the gzip EOF (`unused_data` is `6094` bytes) and outputs the 28-byte flag.

## Solve script

```python
import zlib
from PIL import Image
import numpy as np

def bits_to_bytes(bits, msb_first=True):
    n = (len(bits) // 8) * 8
    b = bits[:n].reshape(-1, 8)
    weights = np.array(
        [128, 64, 32, 16, 8, 4, 2, 1] if msb_first else [1, 2, 4, 8, 16, 32, 64, 128],
        dtype=np.uint8,
    )
    return (b * weights).sum(axis=1).astype(np.uint8).tobytes()

img = Image.open("carrier.png")
arr = np.array(img)
key = bytes.fromhex("5a3c91e7")

for c in range(arr.shape[2]):
    plane = arr[:, :, c] & 1
    for scan in ("row", "col"):
        bits = plane.flatten() if scan == "row" else plane.T.flatten()
        for msb in (True, False):
            if bits_to_bytes(bits[:40], msb_first=msb) == b"NBCAL":
                rem = bits[40:]
                triplets = rem[: (len(rem) // 3) * 3].reshape(-1, 3)
                voted = (triplets.sum(axis=1) >= 2).astype(np.uint8)
                payload = bits_to_bytes(voted, msb_first=True)
                xored = bytes(b ^ key[i % len(key)] for i, b in enumerate(payload))

                decomp = zlib.decompressobj(16 + zlib.MAX_WBITS)
                flag = decomp.decompress(xored) + decomp.flush()
                print(f"channel={c} scan={scan} msb={msb}")
                print(flag.decode())
```

Output:

```
channel=1 scan=col msb=True
flag{cal1br4t3_th3n_c0rr3ct}
```

## Flag

`flag{cal1br4t3_th3n_c0rr3ct}`