
A robot recorded two closed walks through a modular building. Each join has a flip bit. XOR the bits in traversal order. An odd result means the walk reverses orientation.

Use `case.json` to identify the seam responsible for the reversal. Use the walk ID to check your reasoning. Submit the seam label in uppercase as `flag{SEAM_<LABEL>}`. The flag contains only the seam label after the prefix.

Here is a writeup written in a straightforward CTF blog style.


**Writeup**

Here is a writeup written in a straightforward CTF blog style.

---

# The Building with an Inside Edge

We're given an archive `the-building-with-an-inside-edge.zip` containing two files: [README.md](file:///home/centeye/.gemini/antigravity/brain/c4f677bc-3917-4386-b37e-972d35fbff5d/scratch/puzzle/README.md) and [case.json](file:///home/centeye/.gemini/antigravity/brain/c4f677bc-3917-4386-b37e-972d35fbff5d/scratch/puzzle/case.json).

## 1. Inspecting the Files

Unzipping the archive gives:

```text
$ unzip -l the-building-with-an-inside-edge.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      433  2026-12-05 12:11   README.md
      847  2026-12-05 12:11   case.json
```




Opening `case.json` shows a small graph with 4 rooms (`A`, `B`, `C`, `D`), 4 joins connecting them in a cycle, and 2 recorded walks:

```json
{
  "rooms": ["A", "B", "C", "D"],
  "joins": [
    { "id": "e1", "label": "ALPHA", "rooms": ["A", "B"], "flip": 0 },
    { "id": "e2", "label": "BETA",  "rooms": ["B", "C"], "flip": 1 },
    { "id": "e3", "label": "GAMMA", "rooms": ["C", "D"], "flip": 0 },
    { "id": "e4", "label": "DELTA", "rooms": ["D", "A"], "flip": 0 }
  ],
  "walks": [
    { "id": "W1", "start": "A", "joins": ["e1", "e2", "e3", "e4"], "end": "A" },
    { "id": "W2", "start": "A", "joins": ["e1", "e1"], "end": "A" }
  ]
}
```

## 2. Understanding the Model

You can think of the building as a 4-room loop where each doorway ("join" or "seam") either preserves your local orientation (`flip: 0`) or mirrors/flips it (`flip: 1`), like walking around a Möbius strip.

Since flipping twice restores the original orientation (`1 ^ 1 = 0`), tracking orientation along a closed walk reduces to taking the XOR (parity) of the `flip` bits of every join crossed in order:

- Total XOR = `0` (even): orientation is preserved when returning to the start room.
- Total XOR = `1` (odd): orientation is reversed when returning to the start room.

## 3. Tracing the Walks

Checking both walks from `case.json`:

**Walk `W1`**
- Path: `A --(e1)--> B --(e2)--> C --(e3)--> D --(e4)--> A`
- Join labels: `ALPHA`, `BETA`, `GAMMA`, `DELTA`
- Flip bits: `0, 1, 0, 0`
- XOR: `0 ^ 1 ^ 0 ^ 0 = 1`

`W1` evaluates to `1` (odd), so `W1` is the orientation-reversing walk.

**Walk `W2`**
- Path: `A --(e1)--> B --(e1)--> A`
- Join labels: `ALPHA`, `ALPHA`
- Flip bits: `0, 0`
- XOR: `0 ^ 0 = 0`

`W2` evaluates to `0` (even), so it preserves orientation. (Even if `e1` had been a twisted seam, crossing the same edge twice out-and-back always cancels out: `x ^ x = 0`.)

## 4. Identifying the Seam

`W1` reverses orientation because it contains an odd number of `flip: 1` joins. Looking at the four edges in `W1`:

| Join ID | Label   | Rooms  | Flip |
|---------|---------|--------|------|
| `e1`    | `ALPHA` | A - B  | `0`  |
| `e2`    | `BETA`  | B - C  | `1`  |
| `e3`    | `GAMMA` | C - D  | `0`  |
| `e4`    | `DELTA` | D - A  | `0`  |

Only `e2` (`BETA`) has `flip: 1`, so that seam is the one causing the orientation reversal.

## Flag

```text
flag{SEAM_BETA}
```