

`voters.csv` gives each voter's `weight`. `ballots.csv` gives each voter's `choice`: either a candidate name, or `-><voter>` meaning a delegation to that voter. `policy.json` is a signed round policy with a `max_depth` and a `signature` (the SHA-256 of the policy fields).

Resolve each voter: follow delegations up to `max_depth` hops; a chain that exceeds `max_depth` or enters a cycle contributes nothing. A voter who reaches a candidate contributes their weight to that candidate.

Report the candidate with the most total weight (ties broken by candidate order) as `flag{<candidate>}`.



## Recon & File Layout

Unzipping `bloodred-the-quorum-that-cannot.zip` gives five files:

- `README.md` — rules for resolving delegated votes and reporting the winner as `flag{<candidate>}`
- `policy.json` — round parameters (`round`, `max_depth`, `threshold`) plus a `signature`
- `voters.csv` — 120 voters (`V000`–`V119`) and their integer weights (total weight: `361`)
- `ballots.csv` — each voter's choice, either a candidate name or `->Vxxx` to delegate to another voter
- `first_preferences.json` — counts for 9 candidates summing to `400`

A couple of things stood out right away. First, `policy.json` mentions a `signature` ("the SHA-256 of the policy fields"), so it's worth checking that the policy hasn't been tampered with. Second, `first_preferences.json` has 9 candidates (`ada`, `bob`, `cy`, `dee`, `eve`, `fay`, `gus`, `hal`, `ivy`) totaling 400, whereas `voters.csv` only sums to 361 and `gus`, `hal`, `ivy` never show up in `ballots.csv`. Even though `policy.json` includes `"threshold": 40` and `ada` (39) and `cy` (37) are under 40 in `first_preferences.json`, both still appear as valid choices in `ballots.csv`, and `README.md` only asks us to resolve delegations using `max_depth`. So `first_preferences.json` and `threshold` are just leftover context from an earlier round / setup rather than an elimination filter we need to apply.

## Checking the Policy Signature

`policy.json` contains:

```json
{
  "round": 2,
  "max_depth": 2,
  "threshold": 40,
  "signature": "d9b75e1efe172c788a1b760ce714043db29b7019cc72f05adac15381739958d5"
}
```

Testing the usual JSON serializations in Python confirms `signature` is just `sha256` over `json.dumps` with `sort_keys=True` and default separators:

```python
import hashlib, json

policy = json.load(open("policy.json"))
sig = policy.pop("signature")
digest = hashlib.sha256(json.dumps(policy, sort_keys=True).encode()).hexdigest()
assert digest == sig
```

`json.dumps({"round": 2, "max_depth": 2, "threshold": 40}, sort_keys=True)` produces `{"max_depth": 2, "round": 2, "threshold": 40}`, whose SHA-256 is `d9b75e1efe172c788a1b760ce714043db29b7019cc72f05adac15381739958d5`. So `max_depth = 2` is legitimate.

## Resolving Delegations

Each voter starts at 0 hops:
- Voting directly for a candidate takes 0 hops.
- Delegating once (`V000 -> V109 -> dee`) is 1 hop.
- Delegating twice (`V013 -> V118 -> V020 -> dee`) is 2 hops, which is still within `max_depth = 2`.
- Anything over 2 hops or stuck in a cycle is discarded.

Looking through the chains in `ballots.csv`, there are two failure cases:

1. **Cycle:** `V003` (weight 1) and `V004` (weight 2) delegate to each other (`V003 -> V004 -> V003`). Both contribute nothing.
2. **Chain longer than 2 hops:** Seven voters exceed `max_depth = 2`:
   - `V005` (5 hops), `V006` (4 hops), `V007` (3 hops) on the chain `V005 -> V006 -> V007 -> V008 -> V009 -> V010 -> ada` (while `V008` and `V009` are within 2 hops and still count for `ada`)
   - `V063` (3 hops), `V083` (4 hops), `V117` (3 hops) heading toward `dee`
   - `V113` (3 hops) heading toward `eve`

In total, 9 voters (22 weight) get dropped, leaving 339 weight across the six candidates present in `ballots.csv`.

## Solve Script

```python
import csv
import hashlib
import json
from collections import defaultdict

with open("policy.json") as f:
    policy = json.load(f)

sig = policy.pop("signature")
assert hashlib.sha256(json.dumps(policy, sort_keys=True).encode()).hexdigest() == sig
max_depth = policy["max_depth"]

with open("voters.csv") as f:
    weights = {r["voter"]: int(r["weight"]) for r in csv.DictReader(f)}

with open("ballots.csv") as f:
    choices = {r["voter"]: r["choice"] for r in csv.DictReader(f)}

totals = defaultdict(int)

for voter, weight in weights.items():
    cur = voter
    seen = {cur}
    hops = 0

    while choices[cur].startswith("->"):
        nxt = choices[cur][2:]
        hops += 1
        if hops > max_depth or nxt in seen:
            cur = None
            break
        seen.add(nxt)
        cur = nxt

    if cur is not None:
        totals[choices[cur]] += weight

for cand, score in sorted(totals.items(), key=lambda x: (-x[1], x[0])):
    print(f"{cand}: {score}")

winner = max(totals, key=lambda c: totals[c])
print(f"flag{{{winner}}}")
```

## Output

Running the script gives:

```text
dee: 114
ada: 57
eve: 57
cy: 55
fay: 33
bob: 23
flag{dee}
```

`dee` leads comfortably (69 direct + 29 from 1-hop delegations + 16 from 2-hop delegations = 114), double the runner-ups `ada` and `eve`.

**Flag:** `flag{dee}`