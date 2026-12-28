# 01 — Tangled Ticket (Hard)

<p align="center">
  <img src="https://img.shields.io/badge/Category-Reverse%20Engineering-8A2BE2?style=flat-square" />
  <img src="https://img.shields.io/badge/Architecture-x86__64-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Tools-GDB%20%7C%20ltrace-orange?style=flat-square" />
</p>

## Overview

The challenge presents a license-key validation program. A seemingly valid key can be found inside the binary, but entering it directly does not pass the validation.

The objective was to investigate how the program processes the supplied input before comparing it with the expected key.

**Concepts explored:**
- Binary inspection using `strings`
- Dynamic library tracing with `ltrace`
- GDB breakpoints
- x86-64 calling conventions
- Register and memory inspection
- Byte rearrangement and input transformations

---

## 1. Initial Investigation

First, identify the executable:

```bash
file /challenge/tangled-ticket-hard
```

The `file` command reveals information about the executable, including its architecture and binary format.

Next, extract printable strings:

```bash
strings /challenge/tangled-ticket-hard
```

Among the extracted strings, this sequence stood out:

```text
scdfe
```

It looked like a possible license key.

However, entering it directly failed.

**Observation:** The presence of a key-like string inside a binary does not guarantee that it is the exact input expected by the program.

The program might transform the supplied input before validation.

## 2. Investigating Library Calls with ltrace

Run the binary through `ltrace`:

```bash
ltrace /challenge/tangled-ticket-hard
```

`ltrace` displays calls to dynamically linked library functions.

One interesting function appeared:

```c
memcmp(...)
```

`memcmp()` compares two memory regions.

Its general syntax:

```c
memcmp(pointer1, pointer2, number_of_bytes);
```

Return values:

- `0`: Both memory regions are identical.
- Negative: The first differing byte in the first region is smaller.
- Positive: The first differing byte in the first region is larger.

The comparison involved five bytes.

This gave us a useful place to investigate.

## 3. Setting a GDB Breakpoint

Launch GDB:

```bash
gdb -q /challenge/tangled-ticket-hard
```

Use Intel assembly syntax:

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

Enter a test key when prompted.

Execution stops when the program reaches the comparison function.

## 4. Understanding Function Arguments

On Linux x86-64, the System V AMD64 calling convention passes the first six integer or pointer arguments through:

| Register | Argument |
|---|---|
| RDI | 1st |
| RSI | 2nd |
| RDX | 3rd |
| RCX | 4th |
| R8 | 5th |
| R9 | 6th |

For `memcmp`, we only need the first three:

```c
memcmp(RDI, RSI, RDX);
```

Inspect them:

```gdb
info registers rdi rsi rdx
```

Now examine the memory:

```gdb
x/5bx $rdi
x/5bx $rsi
```

The command `x/5bx` means:

- `x`: Examine memory.
- `5`: Examine five units.
- `b`: Each unit is one byte.
- `x`: Display in hexadecimal.

The investigation revealed:

```text
RDI: 73 65 64 66 63
RSI: 73 63 64 66 65
```

Converting the bytes to ASCII:

```text
RDI: s e d f c
RSI: s c d f e
```

Here, `RDI` contained the transformed input, while `RSI` contained the expected sequence.

## 5. Understanding the Transformation

The supplied input was rearranged before comparison.

Observed relationship:

```text
Original input:       s e d f c
After transformation: s c d f e
Expected sequence:    s c d f e
```

The second and fifth positions were exchanged.

Therefore, to produce the expected sequence, the input must be:

```text
sedfc
```

This was obtained by reversing the observed permutation.

## 6. Final Verification

Enter:

```text
sedfc
```

The program successfully passes the comparison and reaches its success path.

<details>
<summary>Screenshot references</summary>

Add your screenshots here:

- Initial binary inspection
- `ltrace` output
- GDB breakpoint at `memcmp`
- Register inspection
- Memory dump showing the byte rearrangement
- Successful execution

</details>

---

## Key Takeaways

1. `strings` provides useful clues, but extracted strings must be verified.
2. `ltrace` helps identify interesting library calls.
3. `memcmp` compares raw memory, not necessarily ordinary strings.
4. CPU registers reveal function arguments.
5. Memory inspection can expose input transformations.
6. Reverse engineering requires verifying hypotheses against actual program behaviour.

**The important lesson:** Don't just search for the correct key. Understand how the program decides whether a key is correct.
