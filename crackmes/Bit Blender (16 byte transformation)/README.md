# 02 — Bit Blender 16-Byte Key Transformation

<p align="center">
  <img src="https://img.shields.io/badge/Category-Reverse%20Engineering-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Architecture-x86__64-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Tools-GDB%20%7C%20Linux-orange?style=flat-square" />
</p>

## Overview

This challenge asks for a 16-byte key.

Supplying the apparent expected key does not work because the program transforms the input before comparing it against the stored key.

The objective was to identify the transformation by analysing assembly instructions, understand the underlying bitwise operations, and mathematically reverse the transformation.

**Concepts explored:**

- GDB call-stack analysis
- x86-64 registers and calling conventions
- Stack-frame memory addressing
- `fread()` and `memcmp()`
- Assembly-level program analysis
- Bit shifts and bitwise OR
- Circular bit rotations
- Inverse transformations
- Raw byte input

---

## 1. Finding the Comparison

Launch the executable in GDB:

```bash
gdb -q /path/to/challenge
```

Set Intel assembly syntax:

```gdb
set disassembly-flavor intel
```

Set a breakpoint at `memcmp`:

```gdb
break memcmp
```

Start execution:

```gdb
run
```

Enter a 16-byte test key.

At the breakpoint, inspect the registers:

```gdb
info registers rdi rsi rdx
```

The third argument contained:

```text
RDX = 0x10
```

`0x10` in hexadecimal is 16 in decimal.

This confirms that the program compares 16 bytes.

## 2. Understanding the Call Stack

Use:

```gdb
bt
```

`bt` means backtrace. It displays the functions involved in the current call chain.

The output showed:

```text
#0 __memcmp_sse4_1()
#1 main()
```

This tells us:

- Frame `#0`: The current execution is inside the C library's `memcmp` implementation.
- Frame `#1`: The program's `main()` function called it.

Move to the caller's frame:

```gdb
up
```

Then inspect the assembly:

```gdb
disassemble
```

This displays the assembly instructions for `main()`.

## 3. Finding the Input Buffer

While examining the assembly, this section stood out:

```asm
lea    rax,[rbp-0x30]
mov    esi,0x1
mov    rdi,rax
call   fread@plt
```

The program uses `fread()` to read the input.

Its general C syntax is:

```c
fread(ptr, size, nmemb, stream);
```

The first argument is the destination buffer.

Here, the destination address is calculated using:

```asm
lea rax,[rbp-0x30]
```

This means the original input is stored starting at:

```text
rbp - 0x30
```

We can inspect this memory directly:

```gdb
x/16bx $rbp-0x30
```

This command displays 16 bytes in hexadecimal.

## 4. Inspecting All Three Memory Regions

Rather than guessing what happens to the input, inspect the memory regions directly.

**Original input:**

```gdb
x/16bx $rbp-0x30
```

**Transformed input:**

```gdb
x/16bx $rbp-0x20
```

**Expected key:**

```gdb
x/16bx $rbp-0x40
```

The memory layout was:

| Stack location | Purpose |
|---|---|
| `rbp-0x30` | Original input |
| `rbp-0x20` | Transformed input |
| `rbp-0x40` | Expected key |

The original input and expected key were identical, but the transformed buffer contained different bytes.

This confirmed that the program modified the input before comparison.

## 5. Locating the Transformation

The important assembly instructions were:

```asm
movzx  eax,BYTE PTR [rax]
add    eax,0x21
mov    BYTE PTR [rbp-0x59],al

movzx  eax,BYTE PTR [rbp-0x59]
shr    al,0x6
mov    BYTE PTR [rbp-0x5c],al

movzx  eax,BYTE PTR [rbp-0x59]
shl    eax,0x2
mov    BYTE PTR [rbp-0x5b],al

movzx  edx,BYTE PTR [rbp-0x5c]
movzx  eax,BYTE PTR [rbp-0x5b]
or     eax,edx
mov    BYTE PTR [rbp-0x5a],al
```

Let's break this down.

### A. Addition

```asm
add eax,0x21
```

The program adds `0x21` (33 in decimal) to the input byte.

If the original byte is `x`:

\[
t=(x+33)\bmod256
\]

### B. Logical Right Shift

```asm
shr al,0x6
```

Shifts the byte right by six positions.

This moves the two highest bits into the two lowest bit positions.

### C. Logical Left Shift

```asm
shl eax,0x2
```

Shifts the value left by two positions.

Considering only the lowest eight bits, this moves the original bits two positions to the left.

### D. Bitwise OR

```asm
or eax,edx
```

Combines the results of the two shifts.

**Important distinction:**

- `OR` produces 1 when at least one corresponding bit is 1.
- `XOR` produces 1 when the corresponding bits are different.

This program uses OR, not XOR.

The two shifts and OR together implement a circular left rotation of an 8-bit value by two positions.

## 6. Recognising Circular Rotation

A circular rotation moves bits around rather than discarding them.

For example:

```text
Original:       10110001
Rotate left 2:  11000110
```

The two bits leaving the left side re-enter on the right.

The transformation can therefore be represented as:

\[
y=\operatorname{ROL8}(x+33,2)
\]

Where:

- `x` = original input byte.
- `33` = added constant.
- `ROL8` = 8-bit circular left rotation by two positions.
- `y` = transformed byte.

## 7. Reversing the Transformation

Now that we understand the forward operation, we can derive its inverse.

Forward transformation:

\[
y=\operatorname{ROL8}(x+33,2)
\]

To reverse it:

**First: Rotate right by two bits.**

\[
t=\operatorname{ROR8}(y,2)
\]

**Second: Subtract 33.**

\[
x=t-33
\]

Therefore:

\[
\boxed{x=(\operatorname{ROR8}(y,2)-33)\bmod256}
\]

This gives us the original input byte required to generate a particular transformed byte.

The same inverse operation is applied independently to all 16 expected bytes.

## 8. Supplying Non-Printable Bytes

The calculated input contains bytes that are not all printable ASCII characters.

Typing them directly into the terminal would not reliably send the intended byte values.

Instead, use Python to generate the raw bytes:

```bash
python3 -c 'import sys; sys.stdout.buffer.write(bytes.fromhex("f9 71 6f 3a 7b 39 37 32 fa 30 75 af 74 fd 31 75"))' | /path/to/challenge
```

### Understanding the command

**`bytes.fromhex()`**

Converts hexadecimal text into a byte sequence.

**`sys.stdout.buffer.write()`**

Writes raw bytes rather than converting them into text.

**`|`**

Pipes the generated bytes directly into the challenge executable.

The program receives the calculated input, performs its transformation, and compares the result against the expected key.

## 9. Final Verification

The calculated byte sequence successfully passed the comparison and reached the program's success path.

<details>
<summary>Screenshot references</summary>

Add your screenshots here:

- GDB breakpoint at `memcmp`
- Backtrace output
- `main()` disassembly
- Original input buffer
- Transformed input buffer
- Expected key buffer
- Assembly transformation instructions
- Successful execution

</details>

---

## Key Takeaways

1. `bt` and `up` help identify the function responsible for calling a library function.
2. Stack-frame-relative addressing helps locate local variables and buffers.
3. GDB can inspect memory directly without needing source code.
4. Assembly instructions can reveal the exact input transformation.
5. Bit shifts combined with OR can implement circular rotations.
6. Inverse transformations can be derived mathematically.
7. Raw bytes must be supplied correctly when the expected input is not printable text.

**The important lesson:** Understanding a transformation is more powerful than guessing its output. Once the operation is identified, its inverse can often be derived systematically.
