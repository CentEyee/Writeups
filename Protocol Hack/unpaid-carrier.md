### Objective

Match the receiver shares using the relay records and reconstruct the accepted payload in slot order.

### Submit

Submit `flag{<payload>}`, using the recovered lowercase ASCII payload and retaining its underscore.

Ran verify writeup solve script output

**Writeup**

Unpacking `unpaired-carrier.zip` gives five files:

- [README.md](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/README.md) — overview and flag format
- [signal-spec.md](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/signal-spec.md) — how to turn raw ticks/amplitudes into bytes and pair captures
- [receivers.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receivers.csv) — 360 raw sample rows (`capture,receiver,tick,amplitude`)
- [session-joins.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/session-joins.csv) — candidate `(first, second, slot)` pairings across 12 slots (0–11)
- [receipts.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receipts.csv) — relay status (`accepted` or `superseded`) keyed by capture ID

## Understanding the format

Each payload byte was split into two shares (captured independently by receiver `A` and receiver `B`), and the relay later saw retries, leaving two candidate pairings per byte slot in [session-joins.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/session-joins.csv).

The spec in [signal-spec.md](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/signal-spec.md) is straightforward, though there are two things to watch out for when parsing the CSVs:

1. **Rows are shuffled.** Neither [receivers.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receivers.csv) nor [session-joins.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/session-joins.csv) is sorted by tick, capture, or slot. Every capture also starts at a different tick offset, so you have to group samples by `capture`, sort by `tick`, and locate the calibration pulses first.
2. **Retries are keyed by capture ID, not byte value.** Every slot in [session-joins.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/session-joins.csv) appears twice with the same `first` capture (receiver `A`) and two different `second` captures (receiver `B`). Only one of the `second` captures is marked `accepted` in [receipts.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receipts.csv); the other is `superseded`.

For a given capture, sorting its 10 samples by `tick` always gives:
- Two calibration pulses of amplitude `5` at ticks $t_1$ and $t_2$ (spaced 2 ticks apart).
- Eight data samples at ticks $t_2 + 1,\; t_2 + 3,\; \dots,\; t_2 + 15$.
- Bits are read MSB-first, where amplitude `2` is `0` and amplitude `6` is `1`.

## Walking through slot 0 by hand

In [session-joins.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/session-joins.csv), slot `0` has two proposals:
- `(575165, 887377, 0)`
- `(575165, 811579, 0)`

Checking [receipts.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receipts.csv), `811579` is `superseded` and `887377` is `accepted`, so we use `(575165, 887377)`.

Pulling all rows for `575165` from [receivers.csv](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/receivers.csv) and sorting by tick:

- Calibration (`amplitude == 5`): ticks `23`, `25` -> $t_2 = 25$, so data starts at `26`
- Ticks `26, 28, 30, 32, 34, 36, 38, 40` -> amplitudes `2, 6, 2, 2, 2, 6, 2, 6` -> bits `01000101` (`0x45`)

Doing the same for `887377`:

- Calibration (`amplitude == 5`): ticks `9`, `11` -> $t_2 = 11$, so data starts at `12`
- Ticks `12, 14, 16, 18, 20, 22, 24, 26` -> amplitudes `2, 2, 2, 2, 2, 6, 6, 2` -> bits `00000110` (`0x06`)

XORing the two shares:

```text
0x45 ^ 0x06 = 0x43 ('C')
```

Had we used the superseded capture `811579` (`0x13`), we would have gotten `0x45 ^ 0x13 = 0x56` (`'V'`) instead.

## Solve script

```python
import csv
from collections import defaultdict

captures = defaultdict(list)
with open("receivers.csv") as f:
    for row in csv.DictReader(f):
        captures[row["capture"]].append((int(row["tick"]), int(row["amplitude"])))

decoded = {}
for cid, pts in captures.items():
    pts.sort()
    cal_ticks = [t for t, a in pts if a == 5]
    t0 = cal_ticks[1] + 1
    by_tick = dict(pts)
    bits = "".join("1" if by_tick[t0 + 2 * i] == 6 else "0" for i in range(8))
    decoded[cid] = int(bits, 2)

with open("receipts.csv") as f:
    receipts = {r["capture"]: r["status"] for r in csv.DictReader(f)}

slots = {}
with open("session-joins.csv") as f:
    for r in csv.DictReader(f):
        if receipts[r["second"]] == "accepted":
            slots[int(r["slot"])] = decoded[r["first"]] ^ decoded[r["second"]]

payload = "".join(chr(slots[i]) for i in sorted(slots))
print(f"flag{{{payload.lower()}}}")
```

## Recovered slots

| Slot | First (A) | Accepted Second (B) | A Byte | B Byte | `A ^ B` | Char |
|---:|:---|:---|:---|:---|:---|:---|
| 0 | `575165` | `887377` | `0x45` | `0x06` | `0x43` | `C` |
| 1 | `500107` | `966092` | `0x4d` | `0x04` | `0x49` | `I` |
| 2 | `181226` | `334303` | `0x64` | `0x2a` | `0x4e` | `N` |
| 3 | `191223` | `260177` | `0xad` | `0xe9` | `0x44` | `D` |
| 4 | `321370` | `323654` | `0x0d` | `0x48` | `0x45` | `E` |
| 5 | `268072` | `758704` | `0x4f` | `0x1d` | `0x52` | `R` |
| 6 | `909600` | `940279` | `0x4e` | `0x11` | `0x5f` | `_` |
| 7 | `564674` | `506798` | `0xae` | `0xfc` | `0x52` | `R` |
| 8 | `316930` | `578914` | `0x9a` | `0xdf` | `0x45` | `E` |
| 9 | `881734` | `192552` | `0x0c` | `0x40` | `0x4c` | `L` |
| 10 | `860966` | `579870` | `0x00` | `0x41` | `0x41` | `A` |
| 11 | `109539` | `646015` | `0xe5` | `0xbc` | `0x59` | `Y` |

Reading slots 0 through 11 gives `CINDER_RELAY`. Per [README.md](file:///home/centeye/.gemini/antigravity/brain/80e46260-642f-47b9-81a4-1bd3f1be9471/scratch/unpaired/README.md), converting to lowercase ASCII while keeping the underscore gives the flag:

```text
flag{cinder_relay}
```