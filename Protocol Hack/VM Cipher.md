

`program.bin` is bytecode for a small register VM. The VM takes a byte array as input, executes the program, and halts with `OK` only if the input is accepted.

Recover an input that halts with `OK`. That input is the flag. Submit it exactly.

## Initial Inspection

Unzipping the challenge gives two files: [README.md](file:///home/centeye/.gemini/antigravity/brain/8b1f3abb-2076-4003-baea-b4bc3b261783/scratch/vm_cipher/README.md) and [program.bin](file:///home/centeye/.gemini/antigravity/brain/8b1f3abb-2076-4003-baea-b4bc3b261783/scratch/vm_cipher/program.bin) (`436` bytes).

The README describes a minimal 8-bit register VM with 16 registers (`r0`–`r15`) and 10 opcodes. Instructions are either 1 byte (`0x60` halt OK, `0x61` halt FAIL) or 3 bytes (`opcode reg imm/reg`). Notably, there are no jump or branch instructions anywhere in the ISA—the only control flow is `0x50`, which halts with `FAIL` if a register doesn't match an immediate value, and otherwise falls through to the next instruction.

The README also warns that the bytecode contains no-ops and dead code.

## Disassembling `program.bin`

Since the instruction encoding is fixed-width (1 byte for `0x60`/`0x61`, 3 bytes for everything else), writing a quick Python disassembler takes a few lines:

```python
data = open("program.bin", "rb").read()
i = 0
while i < len(data):
    op = data[i]
    if op in (0x60, 0x61):
        print(f"{i:04x}: {'HALT_OK' if op == 0x60 else 'HALT_FAIL'}")
        i += 1
    else:
        r, imm = data[i + 1], data[i + 2]
        names = {
            0x10: f"r{r} = 0x{imm:02x}",
            0x20: f"r{r} ^= r{imm}",
            0x21: f"r{r} ^= 0x{imm:02x}",
            0x30: f"r{r} = (r{r} + 0x{imm:02x}) & 0xff",
            0x31: f"r{r} = (r{r} + r{imm}) & 0xff",
            0x40: f"r{r} = rotl8(r{r}, {imm & 7})",
            0x50: f"assert r{r} == 0x{imm:02x}",
            0x70: f"r{r} = input[{imm}]",
        }
        print(f"{i:04x}: {names[op]}")
        i += 3
```

Looking at the start of the output immediately makes the structure obvious:

```text
0000: r1 = input[1]
0003: r1 ^= 0xbc
0006: r1 = rotl8(r1, 0)
0009: r1 = (r1 + 0x00) & 0xff
000c: assert r1 == 0xd0
000f: r15 ^= r12
0012: r1 = input[15]
0015: r1 ^= 0x65
0018: r1 = rotl8(r1, 1)
001b: r1 = (r1 + 0x07) & 0xff
001e: assert r1 == 0x15
0021: r8 ^= r7
...
01a4: r1 = input[2]
01a7: r1 ^= 0x56
01aa: r1 = rotl8(r1, 7)
01ad: r1 = (r1 + 0xa1) & 0xff
01b0: assert r1 == 0x3c
01b3: HALT_OK
```

There isn't even a hidden jump table or unreachable `0x60`—the entire 436-byte program runs straight through from `0x0000` to `0x01b3` (`HALT_OK`).

A few observations from scanning the full disassembly:

1. **All real checks go through `r1`.** Every `0x50` check in the file asserts on `r1`, and `r1` never reads from any other register (`0x20`/`0x31` never target `r1`).
2. **Everything touching other registers is junk.** Operations on `r0`, `r2`, `r4`–`r6`, `r8`–`r12`, `r14`, and `r15` never feed into `r1` or any assertion. There's also one dead `r1 = 0xec` at `0x0147` that gets immediately overwritten by `r1 = input[19]` at `0x014a`.
3. **Input bytes are checked out of order.** Each check loads one byte `input[idx]` (for `idx` from `0` to `23` in scrambled order) and applies the exact same 4-step pipeline:
   - `r1 = input[idx]` (`0x70`)
   - `r1 ^= xor_imm` (`0x21`)
   - `r1 = rotl8(r1, rot & 7)` (`0x40`)
   - `r1 = (r1 + add_imm) mod 256` (`0x30`)
   - `assert r1 == target` (`0x50`)

## Inverting the Checks

Because each input byte is tested independently with invertible byte operations, we can reverse the math directly for every `0x70` block:

1. Subtract the addition constant mod 256: `v = (target - add_imm) & 0xff`
2. Rotate right by `rot & 7` bits: `v = rotr8(v, rot & 7)`
3. Undo the XOR: `input[idx] = v ^ xor_imm`

For example, the first block at `0x0000` checks `input[1]`:
- `target = 0xd0`, `add_imm = 0x00`, `rot = 0`, `xor_imm = 0xbc`
- `((0xd0 - 0x00) >>> 0) ^ 0xbc = 0x6c` (`'l'`)

The second block at `0x0012` checks `input[15]`:
- `target = 0x15`, `add_imm = 0x07`, `rot = 1`, `xor_imm = 0x65`
- `(0x15 - 0x07) = 0x0e`
- `rotr8(0x0e, 1) = 0x07`
- `0x07 ^ 0x65 = 0x62` (`'b'`)

## Solve Script & Verification

Here is the full solver along with a minimal VM simulator to verify that the recovered input actually executes `program.bin` cleanly to `0x60`:

```python
data = open("program.bin", "rb").read()

def rotl8(v, n):
    n &= 7
    return ((v << n) | (v >> (8 - n))) & 0xff

def rotr8(v, n):
    n &= 7
    return ((v >> n) | (v << (8 - n))) & 0xff

# Parse instructions
insns = []
i = 0
while i < len(data):
    op = data[i]
    if op in (0x60, 0x61):
        insns.append((op, 0, 0))
        i += 1
    else:
        insns.append((op, data[i + 1], data[i + 2]))
        i += 3

# Invert every LOAD r1 -> XOR -> ROTL -> ADD -> ASSERT block
flag = {}
for j, (op, r, idx) in enumerate(insns):
    if op == 0x70 and r == 1:
        _, _, xor_imm = insns[j + 1]
        _, _, rot_imm = insns[j + 2]
        _, _, add_imm = insns[j + 3]
        _, _, target  = insns[j + 4]

        v = (target - add_imm) & 0xff
        v = rotr8(v, rot_imm)
        flag[idx] = v ^ xor_imm

candidate = bytes(flag[k] for k in range(max(flag) + 1))
print("Flag:", candidate.decode())

# Verify by running the VM from offset 0
regs = [0] * 16
for op, r, imm in insns:
    if op == 0x60:
        print("VM halted with OK")
        break
    elif op == 0x61:
        raise RuntimeError("VM halted with FAIL")
    elif op == 0x10:
        regs[r] = imm
    elif op == 0x20:
        regs[r] ^= regs[imm]
    elif op == 0x21:
        regs[r] ^= imm
    elif op == 0x30:
        regs[r] = (regs[r] + imm) & 0xff
    elif op == 0x31:
        regs[r] = (regs[r] + regs[imm]) & 0xff
    elif op == 0x40:
        regs[r] = rotl8(regs[r], imm)
    elif op == 0x50:
        if regs[r] != imm:
            raise RuntimeError(f"Check failed: r{r}={regs[r]:#x} != {imm:#x}")
    elif op == 0x70:
        regs[r] = candidate[imm]
```

Running it outputs:

```text
Flag: flag{tr4c3_th3_bytec0d3}
VM halted with OK
```