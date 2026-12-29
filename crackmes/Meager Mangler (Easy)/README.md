# Meager Mangler (Easy)

\<p align="center">   \<strong>Reverse Engineering • Binary Analysis • Byte-Level Transformations\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-Linux-blue?style=flat-square&logo=linux](https://img.shields.io/badge/Platform-Linux-blue?style=flat-square\&logo=linux)" />   \<img src="[https://img.shields.io/badge/Architecture-x86__64-informational?style=flat-square](https://img.shields.io/badge/Architecture-x86__64-informational?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Challenge-Easy-success?style=flat-square](https://img.shields.io/badge/Challenge-Easy-success?style=flat-square)" />   \<img src="[https://img.shields.io/badge/Focus-Reverse%20Engineering-purple?style=flat-square](https://img.shields.io/badge/Focus-Reverse%20Engineering-purple?style=flat-square)" /> \</p>

---

## Overview

**Meager Mangler (Easy)** is a reverse-engineering challenge that validates a license key after applying multiple byte-level transformations.

Instead of directly comparing the supplied input against a password, the program applies a sequence of operations:

- XOR transformation using `0x61`
- Byte sequence reversal
- XOR transformation using `0xd0`

The objective is to reconstruct the original 16-byte input by analysing the transformation pipeline and reversing each operation.

**Core concept:** Inverse transformations and runtime memory analysis.

## Challenge Environment

| Attribute     | Details                          |
| :------------ | :------------------------------- |
| Target        | `/challenge/meager-mangler-easy` |
| Binary format | ELF 64-bit                       |
| Architecture  | x86-64                           |
| Input         | Standard Input (`stdin`)         |
| Comparison    | `memcmp()`                       |
| Primary tools | GDB, `strings`, Python           |
| Difficulty    | Easy                             |

## 01 — Initial Reconnaissance

Started by executing the challenge:

```bash
/challenge/meager-mangler-easy
```

The program requested a license key through standard input.

An initial test input was supplied:

```text
oncdosnvsd
```

The program displayed the following initial buffer:

```text
6f 6e 63 64 6f 73 6e 76 73 64 0a 00 00 00 00 00
```

**Observation:** The input is processed as a fixed 16-byte buffer.

| Bytes   | Description              |
| :------ | :----------------------- |
| `0–9`   | User-supplied characters |
| `10`    | Newline (`0x0a`)         |
| `11–15` | Zero padding (`0x00`)    |

This is important because the mangling operations affect the entire buffer, including the newline and padding bytes.

## 02 — Identifying the Transformation Pipeline

The program explicitly revealed three sequential operations.

\<pre>
&#x20;    ORIGINAL INPUT
&#x20;          |
&#x20;          v
&#x20;    XOR 0x61
&#x20;          |
&#x20;          v
&#x20;    REVERSE BYTES
&#x20;          |
&#x20;          v
&#x20;    XOR 0xd0
&#x20;          |
&#x20;          v
&#x20;    TRANSFORMED INPUT
&#x20;          |
&#x20;          v
&#x20;      memcmp()
&#x20;          |
&#x20;          v
&#x20;    EXPECTED RESULT
\</pre>

### Transformation 1 — XOR `0x61`

Each byte is XORed with the constant `0x61`.

[
B_i = A_i \oplus 0x61
]

Example:

```text
Input byte : 0x6f
XOR key    : 0x61
Output     : 0x0e
```

Resulting buffer:

```text
0e 0f 02 05 0e 12 0f 17 12 05 6b 61 61 61 61 61
```

### Transformation 2 — Reverse

The entire byte sequence is reversed.

```text
Before:
0e 0f 02 05 0e 12 0f 17 12 05 6b 61 61 61 61 61

After:
61 61 61 61 61 6b 05 12 17 0f 12 0e 05 02 0f 0e
```

### Transformation 3 — XOR `0xd0`

Every byte is XORed with `0xd0`.

[
C_i = B_i \oplus 0xd0
]

Example:

```text
0x61 ^ 0xd0 = 0xb1
```

Final transformed buffer:

```text
b1 b1 b1 b1 b1 bb d5 c2 c7 df c2 de d5 d2 df de
```

## 03 — Extracting the Expected Result

The program provided the expected comparison bytes:

```text
da d9 d9 d6 cb d4 c0 de
cb cb d9 d3 dd d3 da c2
```

The binary also contained useful strings and symbols.

```bash
strings /challenge/meager-mangler-easy
```

Notable entries:

```text
memcmp
EXPECTED_RESULT
read
open
/flag
You win! Here is your flag:
```

The presence of `memcmp()` suggested that the final validation involved comparing two memory regions.

## 04 — Runtime Analysis with GDB

Started GDB and placed a breakpoint at `memcmp()`:

```bash
gdb -q /challenge/meager-mangler-easy
```

```gdb
break memcmp
run
```

After supplying a test input, inspected the argument registers:

```gdb
info registers rdi rsi rdx
```

Observed:

```text
rdi  0x7ffe40827a50
rsi  0x56e41ed34010
rdx  0x10
```

### System V AMD64 Calling Convention

The first three function arguments are passed through `RDI`, `RSI`, and `RDX`.

For:

```c
memcmp(ptr1, ptr2, n);
```

| Register | Purpose                   |
| :------- | :------------------------ |
| `RDI`    | Transformed input pointer |
| `RSI`    | Expected result pointer   |
| `RDX`    | Comparison length         |

`RDX = 0x10` confirms that 16 bytes are compared.

### Inspecting the Expected Buffer

```gdb
x/16bx $rsi
```

Output:

```text
0xda 0xd9 0xd9 0xd6 0xcb 0xd4 0xc0 0xde
0xcb 0xcb 0xd9 0xd3 0xdd 0xd3 0xda 0xc2
```

This confirmed the expected result directly from the process memory.

**Technical note:** GDB's `x/16cb` can display bytes as signed character values. Using `x/16bx` avoids confusion by displaying the hexadecimal representation directly.

## 05 — Reversing the Algorithm

The original transformation was:

[
F(X) = XOR\_{0xd0}(Reverse(XOR\_{0x61}(X)))
]

To recover the original input, each operation must be inverted in reverse order.

\<pre>
&#x20;      EXPECTED RESULT
&#x20;             |
&#x20;             v
&#x20;       XOR 0xd0
&#x20;             |
&#x20;             v
&#x20;        REVERSE
&#x20;             |
&#x20;             v
&#x20;       XOR 0x61
&#x20;             |
&#x20;             v
&#x20;     RECOVERED INPUT
\</pre>

### Why XOR Is Reversible

XOR has a useful mathematical property:

[
(A \oplus K) \oplus K = A
]

Applying the same XOR key twice restores the original byte.

Reversal also reverses itself:

[
Reverse(Reverse(X)) = X
]

Therefore, all three operations can be inverted.

### Step 1 — XOR with `0xd0`

Input:

```text
da d9 d9 d6 cb d4 c0 de cb cb d9 d3 dd d3 da c2
```

Output:

```text
0a 09 09 06 1b 04 10 0e 1b 1b 09 03 0d 03 0a 12
```

### Step 2 — Reverse

```text
12 0a 03 0d 03 09 1b 1b 0e 10 04 1b 06 09 09 0a
```

### Step 3 — XOR with `0x61`

```text
73 6b 62 6c 62 68 7a 7a 6f 71 65 7a 67 68 68 6b
```

Converting the bytes to ASCII:

```text
skblbhzzoqezghhk
```

## 06 — Automating the Inverse Transformation

The inverse operations can be reproduced using Python:

```python
expected = bytes.fromhex(
    "da d9 d9 d6 cb d4 c0 de "
    "cb cb d9 d3 dd d3 da c2"
)

# Invert the final XOR
stage1 = bytes(b ^ 0xd0 for b in expected)

# Invert the reversal
stage2 = stage1[::-1]

# Invert the first XOR
license_key = bytes(b ^ 0x61 for b in stage2)

print("[+] Recovered key:", license_key.decode("ascii"))
print("[+] Hex:", license_key.hex(" "))
```

Expected output:

```text
[+] Recovered key: skblbhzzoqezghhk
[+] Hex: 73 6b 62 6c 62 68 7a 7a 6f 71 65 7a 67 68 68 6b
```

## 07 — Submitting the Recovered Input

Submit the reconstructed key through standard input:

```bash
printf 'skblbhzzoqezghhk\n' | /challenge/meager-mangler-easy
```

Alternatively, submit the exact byte sequence:

```bash
printf '\x73\x6b\x62\x6c\x62\x68\x7a\x7a\x6f\x71\x65\x7a\x67\x68\x68\x6b\n' | /challenge/meager-mangler-easy
```

The expected successful outcome is license verification followed by flag retrieval.

## 08 — Technical Takeaways

| Concept             | What I learned                                                |
| :------------------ | :------------------------------------------------------------ |
| XOR                 | Reversing byte transformations using the same XOR key         |
| Reversal            | Understanding positional transformations                      |
| Inverse operations  | Applying transformations in reverse execution order           |
| Memory analysis     | Inspecting buffers directly in GDB                            |
| Calling conventions | Identifying function arguments through registers              |
| `memcmp()`          | Understanding fixed-length memory comparisons                 |
| Byte representation | Distinguishing signed display values from actual byte values  |
| Input handling      | Recognising newline and padding effects on fixed-size buffers |

## Conclusion

This challenge reinforced an important reverse-engineering principle:

**A transformed input is not necessarily an irreversible input.**

By identifying the operations, inspecting the expected memory buffer, and applying the inverse transformations in the correct order, the original license key can be reconstructed without brute-forcing it.

The real objective was not simply to discover the correct bytes, but to understand the algorithm responsible for producing them.

---

\<p align="center">
&#x20; \<strong>REVERSE ENGINEERING LOG\</strong>\<br/>
&#x20; \<sub>Understand the instructions. Trace the data. Reconstruct the logic.\</sub>
\</p>

