
### Objective

Replay the supplied cache events, identify the body served for request R4, and decode its audit token.

### Submit

Decode the served body’s hexadecimal audit token as ASCII. Submit `flag{<token>}` exactly as decoded.

Here is a clean, human-written writeup you can use or adapt directly.

---

# Vary By Nobody — Writeup

## Overview

Extracting `vary-by-nobody.zip` gives two files: [README.md](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/README.md) and [cache.txt](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/cache.txt). The goal is to trace four sequential HTTP requests through an edge cache, figure out which response body actually got served to the client for `R4`, and decode its hex audit token.

Even from the challenge title, you can guess the bug: the cache is missing `Vary` on user identity, so one user's response gets cached and served to another.

## Reading the Evidence

[README.md](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/README.md) lays out the general model:
- Cache key is `(path, Vary header values)`
- TTL is `20` seconds
- Requests arrive in the listed order
- On a cache hit, the edge serves the cached body directly without hitting origin

[cache.txt](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/cache.txt) gives the actual incident configuration and event log:

```text
Configuration: key=(path only); TTL=20s; FIFO eviction at capacity 2.
Origin responses (token field is ASCII hex):
  R1 /receipt user=ALFA body=ALFA token_hex=424f4f54307b766172795f62795f6e6f626f64797d
  R2 /receipt user=BETA body=BETA token_hex=424f4f54307b6f746865725f757365727d
Edge receipts:
  R1 MISS→ALFA at t=0
  R2 HIT→ALFA at t=3
  R3 /health MISS at t=4
  R4 /receipt user=BETA HIT→ALFA at t=6
Origin log shows BETA for R2 and R4, but edge receipts are authoritative.
```

Two details matter right away:

1. **The cache key is path-only.** Whatever `Vary` header should have separated `ALFA` and `BETA` isn't there (hence *Vary By Nobody*). Both `/receipt` requests collide on the same cache key `/receipt`.
2. **The origin log is a red herring.** Seeing `BETA` in the origin log for `R2` and `R4` makes it look like `BETA` received their own receipt, and `cache.txt` even includes an origin response for `R2` (`body=BETA`). The file explicitly notes that edge receipts are authoritative—when the edge has a cache hit, the client gets the cached response, regardless of what an origin-side trace claims.

## Replaying the Cache

We start with an empty FIFO cache of capacity `2` and TTL `20s`:

- **`t=0` — `R1` (`/receipt`, `user=ALFA`)**  
  The cache is empty, so `/receipt` misses. Origin returns `body=ALFA`, and the edge stores it under the key `/receipt` (valid until `t=20`).  
  *Cache state:* `[/receipt -> ALFA (exp t=20)]` (1/2 slots used)

- **`t=3` — `R2` (`/receipt`, `user=BETA`)**  
  Even though the account is `BETA`, the cache key only checks the path `/receipt`. That entry is still fresh (`3 < 20`), so `R2` is a cache **HIT** and the edge serves `ALFA`.  
  *Cache state:* `[/receipt -> ALFA (exp t=20)]` (1/2 slots used)

- **`t=4` — `R3` (`/health`)**  
  `/health` isn't cached yet, so it misses and gets inserted. Since capacity is `2` and only `1` slot was occupied, nothing gets evicted. (`/receipt` stays in the cache—this is why checking capacity and FIFO order matters; if capacity had been `1`, `R3` would have evicted `/receipt` before `R4`.)  
  *Cache state:* `[/receipt -> ALFA (exp t=20), /health -> ... (exp t=24)]` (2/2 slots used)

- **`t=6` — `R4` (`/receipt`, `user=BETA`)**  
  `/receipt` is still in the cache and hasn't expired (`6 < 20`). The edge gets another **HIT** and serves **`ALFA`** to `BETA`.

## Decoding the Token

From the origin responses in [cache.txt](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/cache.txt), the two hex tokens are:

- `ALFA` (`R1`): `424f4f54307b766172795f62795f6e6f626f64797d`
- `BETA` (`R2`): `424f4f54307b6f746865725f757365727d`

Decoding both from hex in Python:

```bash
python3 -c '
print(bytes.fromhex("424f4f54307b766172795f62795f6e6f626f64797d").decode())
print(bytes.fromhex("424f4f54307b6f746865725f757365727d").decode())
'
```

Output:

```text
BOOT0{vary_by_nobody}
BOOT0{other_user}
```

`R4` was served `ALFA`, so the decoded audit token is `BOOT0{vary_by_nobody}` (whereas `BOOT0{other_user}` corresponds to the decoy `BETA` body).

## Flag Format Note

The submission instructions ask for `flag{<token>}` "exactly as decoded," which literally gives:

```text
flag{BOOT0{vary_by_nobody}}
```

It is worth noting that the "Submission-shaped wrong answer" section in [README.md](file:///home/centeye/.gemini/antigravity/brain/125b74ed-d823-4fa5-9246-8d1069bbec45/scratch/vary-by-nobody/README.md) writes the decoy as `flag{other_user}` rather than `flag{BOOT0{other_user}}`. Depending on whether the grading platform expects the literal decoded string or strips the `BOOT0{...}` prefix, the flag is either `flag{BOOT0{vary_by_nobody}}` or `flag{vary_by_nobody}`.