

`guard` is a stripped 64-bit ELF executable. It takes one argument and prints `accepted` or `rejected`.

Recover an argument that is accepted. That argument is the flag. Submit it exactly as the binary accepts it.

The binary is statically obfuscated with a decoy check; reverse the real comparison. Use `objdump`, `gdb`, `ltrace`, or write your own emulator.


Here is a writeup for [guard](file:///home/centeye/.gemini/antigravity/brain/4b9dd9ce-6a13-41e1-ae7c-2980b26b6238/scratch/elf_guard/guard) (based on the challenge description in [README.md](file:///home/centeye/.gemini/antigravity/brain/4b9dd9ce-6a13-41e1-ae7c-2980b26b6238/scratch/elf_guard/README.md)):

---

 **Writeup**

## Initial Triage

We're given a single 14 KB binary, `guard`. Running `file` and checking the section table gives us the layout right away:

```text
guard: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, stripped
```

Two things stand out in `readelf -S`:
- `.text` starts at `0x1060` and is only `0x199` bytes long.
- `.rodata` starts at `0x2000` and is `0xc0` bytes long.

Even though the challenge description mentions a decoy check, checking `.init_array` (`0x3dd0`) and `.rela.dyn` shows only the usual CRT stubs (`frame_dummy` at `0x11f0` and `__do_global_dtors_aux` at `0x11a0`). There are no custom constructors or hidden init functions, and `.text` is small enough to read in full with `objdump -d -M intel`.

## Disassembling `main`

From `_start` at `0x1100`, `__libc_start_main` receives `0x1060` in `rdi` as `main`. The entire program logic sits between `0x1060` and `0x10fc`:

```nasm
1060:  push   rbx
1061:  cmp    edi, 0x1             ; argc <= 1?
1064:  jle    10e3                 ; print "usage: %s <key>\n" to stderr, return 1
1066:  mov    rbx, QWORD PTR [rsi+0x8] ; rbx = argv[1]
106a:  mov    rdi, rbx
106d:  call   1040 <strlen@plt>
1072:  cmp    rax, 0x19            ; must be 25 bytes
1076:  jne    10c0                 ; -> "rejected"
```

If `argv[1]` is 25 bytes long, execution sets up two pointers into `.rodata` and drops into a byte-by-byte loop:

```nasm
1078:  xor    edx, edx             ; edx = 0 (running +7 accumulator)
107a:  xor    ecx, ecx             ; rcx = 0 (loop index i)
107c:  lea    rdi, [rip+0xffd]      ; 0x2080 (key table)
1083:  lea    rsi, [rip+0xfb6]      ; 0x2040 (expected output table)
108a:  jmp    10ad

10a0:  add    rcx, 0x1             ; i++
10a4:  add    edx, 0x7             ; edx += 7
10a7:  cmp    rcx, 0x19            ; i == 25?
10ab:  je     10d3                 ; -> "accepted", return 0

10ad:  movzx  eax, BYTE PTR [rbx+rcx*1]
10b1:  xor    al, BYTE PTR [rdi+rcx*1]
10b4:  rol    al, cl
10b6:  xor    eax, 0xffffffa5
10b9:  add    eax, edx
10bb:  cmp    BYTE PTR [rsi+rcx*1], al
10be:  je     10a0
```

A couple of small details worth noting while reading the instructions:
- `83 f0 a5` (`xor eax, 0xffffffa5`) sign-extends the 8-bit immediate `0xa5` into `eax`, which flips the upper 24 bits to `1`, but `10bb` only compares the low byte `al`. Everything effectively happens modulo 256.
- `rol al, cl` rotates an 8-bit register by `cl`, which on x86 uses `cl & 0x1f` modulo 8 (so `i % 8`).
- Dumping `.rodata` shows 64 bytes starting at `0x2080`, while the loop only reads the first 25 bytes (`0x2080`–`0x2098`). The remaining bytes aren't touched.

So for each index `i` from `0` to `24`, the check is:

```text
(((argv[1][i] ^ key[i]) <<< (i % 8)) ^ 0xa5) + 7 * i == target[i]  (mod 256)
```

## Extracting the Tables & Inverting the Check

Dumping `.rodata` with `objdump -s -j .rodata guard` gives the two 25-byte arrays:

- `target` (`0x2040`):
  `c8 6d 0f 0e 8b d8 e1 15 90 53 ee a0 50 ff bb 00 a7 c2 ec 3d 59 fc c6 87 40`
- `key` (`0x2080`):
  `0b 8d 48 ec d7 b0 2a e4 88 ab 20 ea e1 3b 97 3b f0 02 86 fc e0 52 17 f4 40`

Since every step in the forward pass is invertible on a single byte, we just walk backwards through the operations: subtract `7 * i` (mod 256), XOR with `0xa5`, rotate right by `i % 8`, and XOR with `key[i]`.

```python
with open("guard", "rb") as f:
    data = f.read()

target = data[0x2040 : 0x2040 + 25]
key = data[0x2080 : 0x2080 + 25]

def ror8(v, n):
    n %= 8
    return ((v >> n) | (v << (8 - n))) & 0xFF

out = []
for i in range(25):
    v = (target[i] - 7 * i) & 0xFF
    v ^= 0xA5
    v = ror8(v, i)
    v ^= key[i]
    out.append(v)

print(bytes(out).decode())
```

## Verification

Running the script prints `flag{0bfusc4t3d_but_f41r}`, and testing it directly against the binary confirms it passes:

```sh
$ ./guard 'flag{0bfusc4t3d_but_f41r}'
accepted
```

**Flag:** `flag{0bfusc4t3d_but_f41r}`