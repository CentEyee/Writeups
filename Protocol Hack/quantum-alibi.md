


## Overview

Extracting `quantum-alibi.zip` gives three small files:

- [README.md](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/README.md) — states the objective and the flag format: `flag{<verdict>_alibi}` (lowercase words separated by underscores).
- [observations.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/observations.json) — contains the measurement counts across four setting pairs (`"00"`, `"01"`, `"10"`, `"11"`), each run for `8` shots.
- [rules.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/rules.json) — defines how to turn those counts into correlation values and a signed correlation certificate.

## Inspecting the Data and Rules

Looking at [observations.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/observations.json):

```json
{"shots":8,"pairs":{"00":[7,1],"01":[7,1],"10":[7,1],"11":[1,7]}}
```

And [rules.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/rules.json):

```json
{"first":"same count","second":"different count","E":"(same-different)/shots","certificate":"E00+E01+E10-E11","classical_limit":2,"submit":"certificate value and whether a classical model exists"}
```

This is the standard CHSH (Clauser–Horne–Shimony–Holt) correlation test setup:

1. Each pair `[first, second]` records how many shots had matching outcomes (`same count`) versus opposite outcomes (`different count`).
2. The correlator for each setting pair is:
   $$E_{xy} = \frac{\text{same} - \text{different}}{\text{shots}}$$
3. The signed correlation certificate is:
   $$S = E_{00} + E_{01} + E_{10} - E_{11}$$
4. Any local hidden-variable (classical) explanation has to satisfy $|S| \le 2$ (`classical_limit: 2`). You can see why by assigning deterministic $\pm 1$ outcomes $a_0, a_1, b_0, b_1 \in \{-1, +1\}$:
   $$a_0 b_0 + a_0 b_1 + a_1 b_0 - a_1 b_1 = a_0(b_0 + b_1) + a_1(b_0 - b_1)$$
   Since $b_0, b_1 \in \{-1, +1\}$, one of $(b_0 + b_1)$ or $(b_0 - b_1)$ is $0$ and the other is $\pm 2$, so any convex combination over classical hidden states stays bounded by $2$.

## Computing the Certificate

Plugging the numbers from [observations.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/observations.json) into the correlator formula:

- **Pair `00` (`[7, 1]`):** $E_{00} = \frac{7 - 1}{8} = \frac{6}{8} = 0.75$
- **Pair `01` (`[7, 1]`):** $E_{01} = \frac{7 - 1}{8} = \frac{6}{8} = 0.75$
- **Pair `10` (`[7, 1]`):** $E_{10} = \frac{7 - 1}{8} = \frac{6}{8} = 0.75$
- **Pair `11` (`[1, 7]`):** $E_{11} = \frac{1 - 7}{8} = \frac{-6}{8} = -0.75$

Summing them with the sign pattern from [rules.json](file:///home/centeye/.gemini/antigravity/brain/79bd7233-b446-4549-b81b-15cb7f8b52ce/scratch/quantum-alibi/rules.json):

$$S = 0.75 + 0.75 + 0.75 - (-0.75) = 3.0$$

Quick verification script in Python:

```python
import json

with open("observations.json") as f:
    obs = json.load(f)
with open("rules.json") as f:
    rules = json.load(f)

shots = obs["shots"]
E = {pair: (same - diff) / shots for pair, (same, diff) in obs["pairs"].items()}
certificate = E["00"] + E["01"] + E["10"] - E["11"]

print("E:", E)
print("certificate:", certificate, "classical_limit:", rules["classical_limit"])
```

Output:

```text
E: {'00': 0.75, '01': 0.75, '10': 0.75, '11': -0.75}
certificate: 3.0 classical_limit: 2
```

*(Side note: in an asymptotic quantum experiment, CHSH maxes out at Tsirelson's bound $2\sqrt{2} \approx 2.828$, whereas here $S = 3.0$. With only $8$ shots per setting pair, finite-sample counts like $7/8$ can easily overshoot $2\sqrt{2}$—and either way, the check here is against `classical_limit: 2`.)*

## Verdict & Flag

The certificate comes out to `3.0`, which clears the classical bound of `2`. That rules out a local hidden-variable explanation for the data—there is no classical alibi.

Fitting the prompt's `flag{<verdict>_alibi}` template gives:

```text
flag{no_classical_alibi}
```