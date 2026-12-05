
`revisions.json` lists policy revisions. Each revision has `id`, `requires` (prerequisite revision ids), `withdraws` (revision ids it disables), `rules` (a map from group to `allow`, `deny`, or `revoke`), and `effective`.

A revision is **applicable** when it is not withdrawn by any revision and every revision in its `requires` is applicable (a prerequisite chain). The policy for a decision at time `t` and group `g` is the rule from the applicable revision with the largest `(effective, id)` whose `effective <= t` and which sets `g`; a `revoke` (or no rule) means `allow`.

`decisions.csv` lists decisions as `id,time,group`. Report the id of the first decision that is denied as `flag{<id>}`.




# Precedence of Silence — Writeup

## Overview

The archive gives us two data files ([revisions.json](file:///home/centeye/.gemini/antigravity/brain/aaa5ebf7-7a75-431c-91df-b9d8460f8717/scratch/unpacked/revisions.json) and [decisions.csv](file:///home/centeye/.gemini/antigravity/brain/aaa5ebf7-7a75-431c-91df-b9d8460f8717/scratch/unpacked/decisions.csv)) alongside [README.md](file:///home/centeye/.gemini/antigravity/brain/aaa5ebf7-7a75-431c-91df-b9d8460f8717/scratch/unpacked/README.md). There are 30 policy revisions (`R00`–`R29`) and 250 decisions (`D0000`–`D0249`), and we need the `id` of the first decision that evaluates to `deny`.

The rules break down into two separate steps:

1. **Static applicability:** A revision is applicable iff no revision lists it in `withdraws` and every revision in its `requires` list is also applicable.
2. **Decision evaluation:** Given `(t, group)`, filter down to applicable revisions with `effective <= t` that define a rule for `group`, pick the one with the maximum `(effective, id)` tuple, and check its rule (`allow` or `revoke` -> allow; `deny` -> deny; no matching revision -> allow).

## Where implementations usually trip up

Looking at the first ~25 rows of [decisions.csv](file:///home/centeye/.gemini/antigravity/brain/aaa5ebf7-7a75-431c-91df-b9d8460f8717/scratch/unpacked/decisions.csv), the challenge author clearly placed a few edge cases right before the real answer:

1. **Transitive withdrawals (`D0002`, `t=25, g=g0`)**
   Only three revisions have non-empty `withdraws`:
   - `R04` withdraws `R19`
   - `R14` withdraws `R07`
   - `R15` withdraws `R02`

   Because `requires` forms a dependency chain, withdrawing `R02` and `R19` knocks out 10 revisions total: `R02`, `R07`, `R19` directly, plus `R05`, `R06`, `R16`, `R20`, `R22`, `R25`, and `R28` transitively.
   At `D0002` (`t=25, g=g0`), `R22` (`effective: 25`, `g0: deny`) would match if you only checked direct withdrawals, since `R22` isn't directly withdrawn—it just requires `R19` (and `R15`). Once `R22` is disqualified, `R12` (`effective: 17`, `g0: revoke`) wins, allowing `D0002`.

2. **`revoke` is not a no-op (`D0005`, `t=44, g=g0`)**
   At `D0005`, `R14` (`effective: 38`) sets `g0` to `deny`, while `R18` (`effective: 42`) sets `g0` to `revoke`. If you strip out `revoke` entries when indexing rules instead of treating them as an explicit reset to `allow`, `R14` falls through and falsely denies `D0005`. That's the reason for the challenge title: a newer `revoke` ("silence") still takes precedence over an older `deny`.

3. **Prerequisites don't check `effective <= t` (`D0021`, `t=19, g=g4`)**
   Applicability is defined strictly on the `withdraws`/`requires` graph without comparing `effective` to `t`. In [revisions.json](file:///home/centeye/.gemini/antigravity/brain/aaa5ebf7-7a75-431c-91df-b9d8460f8717/scratch/unpacked/revisions.json), `R12` has `effective: 17` and `g4: allow`, even though its prerequisite `R11` has `effective: 46` (requiring `R10` at `42` -> `R08` at `12`). None of those four are withdrawn, so `R12` is applicable. At `D0021` (`t=19, g=g4`), `R12` beats `R15` (`effective: 8`, `g4: deny`) and allows it. If you required every prerequisite in the chain to satisfy `effective <= t`, `D0021` would wrongly resolve to `R15` and return `deny`.

## Tracing the first `deny` (`D0024`)

`D0000` through `D0023` all resolve to `allow`, `revoke`, or no matching rule. At `D0024` (`time = 18`, `group = g5`):

- `R05` (`effective: 7`, `g5: revoke`) and `R28` (`effective: 9`, `g5: allow`) are both non-applicable because they require `R02` (withdrawn by `R15`).
- `R21` (`effective: 13`, `g5: deny`) requires `R08`, which has no prerequisites and isn't withdrawn -> applicable.
- `R24` (`effective: 13`, `g5: deny`) requires `R09` (`effective: 17`), which requires `R04` (`effective: 38`); none are withdrawn -> applicable.

Sorting candidates by `(effective, id)`, `(13, "R24")` wins over `(13, "R21")`, and both set `g5` to `deny`. So `D0024` is the first denied decision.

## Solve script

```python
import csv
import json
from functools import cache

with open("revisions.json") as f:
    revs = json.load(f)

by_id = {r["id"]: r for r in revs}
withdrawn = {w for r in revs for w in r["withdraws"]}

@cache
def applicable(rid):
    if rid in withdrawn:
        return False
    return all(applicable(req) for req in by_id[rid]["requires"])

active = [r for r in revs if applicable(r["id"])]

with open("decisions.csv") as f:
    for row in csv.DictReader(f):
        t = int(row["time"])
        g = row["group"]
        hits = [r for r in active if r["effective"] <= t and g in r["rules"]]
        if hits:
            winner = max(hits, key=lambda r: (r["effective"], r["id"]))
            if winner["rules"][g] == "deny":
                print(f"flag{{{row['id']}}}")
                break
```

Running this prints:

```text
flag{D0024}
```