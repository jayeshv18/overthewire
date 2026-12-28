

# Substitution Sorcery — Reverse Engineering Writeup

## 1. Challenge Overview

**Challenge:** Substitution Sorcery  
**Binary:** `/challenge/substitution-sorcery`  
**Architecture:** x86-64  
**Format:** ELF 64-bit  
**Linking:** Dynamically linked  
**Security:** PIE, stack canary  
**Objective:** Reverse engineer the input transformation and recover the original 16-byte key.

### What makes this challenge interesting?

Unlike a straightforward password checker, this program does not compare the user's input directly against the expected key.

Instead, it performs a byte-by-byte substitution using a lookup table stored in the program's memory.

The input is transformed first, and the transformed result is compared against a predefined 16-byte sequence.

This means that knowing the expected sequence is not enough. We need to understand how each input byte is transformed and reverse that transformation.

The central objective is to recover the inverse mapping of the substitution table.

---

## 2. Initial Binary Enumeration

The first step was identifying the binary and understanding its basic properties.

```bash
file /challenge/substitution-sorcery
```

Output:

```text
setuid ELF 64-bit LSB pie executable,
x86-64, version 1 (SYSV),
dynamically linked,
interpreter /lib64/ld-linux-x86-64.so.2,
not stripped
```

This tells us several things:

- **ELF 64-bit:** The executable uses the ELF format and targets a 64-bit architecture.
- **x86-64:** The program uses the AMD64 instruction set.
- **PIE:** The executable can be loaded at different virtual addresses due to address randomization.
- **Dynamically linked:** It depends on shared libraries, including libc.
- **Not stripped:** Symbol and debugging information may be available, making analysis easier.

### Looking for interesting strings

```bash
strings /challenge/substitution-sorcery
```

Some interesting strings included:

```text
memcmp
fread
setvbuf
win
Enter a %d-byte key:
```

There were also unusual character sequences, including:

```text
PwAnlCmXH
RjPPjPcNH
```

These strings were useful clues, but they did not immediately reveal the original input.

A string found inside a binary is not necessarily the password. It could be an expected comparison value, an intermediate value, or unrelated program data.

The presence of `memcmp` and `fread` suggested that the program probably reads a fixed-size input and compares processed data against an expected sequence.

---

## 3. Understanding the Program Through Dynamic Analysis

Before examining the assembly in depth, I used `ltrace` to observe calls to library functions.

```bash
ltrace /challenge/substitution-sorcery
```

After supplying a test input:

```text
asdfghjklpoiuytr
```

The trace showed a call resembling:

```text
fread(..., 1, 16, stdin) = 16
memcmp(..., ..., 16) = ...
```

This revealed two important details.

1. The program reads 16 bytes from standard input.
2. It compares two memory regions containing 16 bytes each.

The `memcmp` function compares memory byte by byte.

Its general C declaration is:

```c
int memcmp(const void *ptr1, const void *ptr2, size_t num);
```

It returns:

- `0` when both memory regions are identical.
- A negative value when the first differing byte in the first region is smaller.
- A positive value when the first differing byte in the first region is greater.

At this stage, the likely program structure was:

```text
Read 16 bytes
      |
      v
Transform input
      |
      v
Compare transformed input
      |
      v
Success or failure
```

However, the exact transformation was still unknown.

---

## 4. Inspecting the Comparison in GDB

To understand what was being compared, I used GDB.

First, I located `memcmp`:

```gdb
break memcmp
run
```

When execution stopped at the breakpoint, I inspected the argument registers.

Under the System V AMD64 calling convention, the first three integer or pointer arguments are passed through:

| Register | Purpose |
|---|---|
| RDI | First argument |
| RSI | Second argument |
| RDX | Third argument |

For `memcmp`, this means:

```text
RDI = first memory region
RSI = second memory region
RDX = number of bytes to compare
```

Inspecting the registers:

```gdb
info registers rdi rsi rdx
```

Then inspecting the memory:

```gdb
x/16bx $rdi
x/16bx $rsi
```

The second memory region consistently contained:

```text
50 77 41 6e 6c 43 6d 58
52 6a 50 50 6a 50 63 4e
```

Converting these hexadecimal bytes to ASCII:

```text
PwAnlCmXRjPPjPcN
```

This was the expected transformed output.

An important observation was that the first memory region changed depending on the input, while the second remained the same.

Therefore:

- `RDI` contained the transformed input.
- `RSI` contained the expected sequence.
- `RDX` was `16`.

The comparison was effectively:

```c
memcmp(transformed_input, expected_output, 16);
```

This gave us the target sequence that our transformation must produce.

---

## 5. Understanding the Assembly in `main`

The next step was disassembling the main function.

```gdb
disassemble main
```

The disassembly revealed the complete input-processing routine.

Rather than treating the assembly as a collection of unrelated instructions, it is useful to divide it into logical stages.

### 5.1 Function prologue and stack allocation

The function begins with instructions similar to:

```asm
endbr64
push rbp
mov rbp, rsp
add rsp, 0xffffffffffffff80
```

Explanation:

- `endbr64` is associated with Intel Control-flow Enforcement Technology.
- `push rbp` saves the previous frame pointer.
- `mov rbp, rsp` establishes the current stack frame.
- The final instruction adjusts the stack pointer to reserve local stack space.

The immediate value:

```text
0xffffffffffffff80
```

represents `-128` in two's complement.

Therefore, the instruction effectively subtracts 128 bytes from `RSP`.

This space is used for local variables and buffers.

### 5.2 Stack canary initialization

The following instructions are important:

```asm
mov rax, QWORD PTR fs:0x28
mov QWORD PTR [rbp-0x8], rax
xor eax, eax
```

The first instruction reads the stack canary from thread-local storage.

The second saves it in the current stack frame.

A stack canary is a security mechanism used to detect certain stack-buffer overflows.

At the end of the function, the program checks whether the saved value has changed.

The relevant instructions are:

```asm
mov rsi, QWORD PTR [rbp-0x8]
xor rsi, QWORD PTR fs:0x28
je normal_exit
call __stack_chk_fail
```

The XOR operation produces zero when both values are identical.

Consequently:

- If the saved canary matches the original canary, execution continues.
- If it differs, the program calls `__stack_chk_fail`.

This is a compiler-generated security check, not part of the key transformation.

### 5.3 Standard input and output configuration

The program calls:

```asm
call setvbuf
```

This configures buffering for standard input and output.

It is important not to confuse this with the actual input buffer used later by `fread`.

`setvbuf` configures stream buffering. It does not perform the key transformation or allocate the 16-byte key buffer.

---

## 6. Discovering the Expected Key

One of the most interesting sections of the disassembly was:

```asm
mov QWORD PTR [rbp-0x50], 0x10

movabs rax, 0x586d436c6e417750
movabs rdx, 0x4e63506a50506a52

mov QWORD PTR [rbp-0x40], rax
mov QWORD PTR [rbp-0x38], rdx
```

The first instruction stores the required input length:

```text
0x10 = 16 bytes
```

The next two instructions load 64-bit constants into registers.

The `movabs` instruction allows a full-width immediate constant to be loaded into a 64-bit register.

The constants are then written into the stack.

### Understanding little-endian representation

The x86-64 architecture uses little-endian byte ordering.

This means the least significant byte is stored at the lowest memory address.

For example:

```text
64-bit value:

0x586d436c6e417750
```

Its actual byte representation in memory is:

```text
50 77 41 6e 6c 43 6d 58
```

Similarly:

```text
0x4e63506a50506a52
```

becomes:

```text
52 6a 50 50 6a 50 63 4e
```

Combining both:

```text
50 77 41 6e 6c 43 6d 58
52 6a 50 50 6a 50 63 4e
```

ASCII:

```text
PwAnlCmXRjPPjPcN
```

This is the expected output of the transformation.

**Learning point:** When a compiler places a 64-bit immediate value into memory, do not read its hexadecimal digits directly as the byte sequence. Always account for the architecture's endianness.

---

## 7. Understanding Input Acquisition

The program then prepares to read the input.

The relevant instructions are:

```asm
mov rcx, QWORD PTR [rip+...]
mov rdx, QWORD PTR [rbp-0x50]
lea rax, [rbp-0x30]
mov esi, 1
mov rdi, rax
call fread
```

The corresponding C function is:

```c
fread(buffer, size, count, stream);
```

Under the System V AMD64 calling convention, the arguments are passed as follows:

| Register | Argument |
|---|---|
| RDI | Buffer address |
| RSI | Size of each element |
| RDX | Number of elements |
| RCX | Input stream |

Therefore, the call is equivalent to:

```c
fread(input_buffer, 1, 16, stdin);
```

The input buffer starts at:

```text
[rbp-0x30]
```

The return value from `fread` is stored in a local variable:

```asm
mov QWORD PTR [rbp-0x48], rax
```

The program then checks whether exactly 16 bytes were read:

```asm
mov rax, QWORD PTR [rbp-0x48]
cmp rax, QWORD PTR [rbp-0x50]
je transformation_loop
```

If the number of bytes read is not 16, the program prints an error instead of proceeding with the transformation.

This is why the input must be exactly 16 bytes.

---

## 8. The Core: Understanding the Substitution Algorithm

This is the most important part of the challenge.

The transformation loop contained the following instructions:

```asm
mov QWORD PTR [rbp-0x58], 0

lea rdx, [rbp-0x30]
mov rax, QWORD PTR [rbp-0x58]
add rax, rdx

movzx eax, BYTE PTR [rax]
and eax, 0x7f

mov BYTE PTR [rbp-0x5a], al

movzx eax, BYTE PTR [rbp-0x5a]
movzx eax, al
cdqe

lea rdx, [rip+0xbd7]  # address of table d

movzx eax, BYTE PTR [rax+rdx*1]

mov BYTE PTR [rbp-0x59], al

movzx eax, BYTE PTR [rbp-0x59]

lea rcx, [rbp-0x20]
mov rdx, QWORD PTR [rbp-0x58]
add rdx, rcx

mov BYTE PTR [rdx], al

add QWORD PTR [rbp-0x58], 1

cmp QWORD PTR [rbp-0x58], QWORD PTR [rbp-0x50]
jb transformation_loop
```

Let's break down what happens.

### 8.1 The loop counter

```asm
mov QWORD PTR [rbp-0x58], 0
```

This initializes the loop counter to zero.

The loop processes one byte at a time.

Conceptually:

```c
size_t i = 0;
```

### 8.2 Reading an input byte

```asm
lea rdx, [rbp-0x30]
mov rax, QWORD PTR [rbp-0x58]
add rax, rdx
movzx eax, BYTE PTR [rax]
```

The program calculates:

```text
input_buffer + i
```

Then it reads one byte from that address.

`movzx` means move with zero extension.

It loads the byte into `EAX` and fills the remaining higher bits with zeros.

For example:

```text
Loaded byte: 0x41

EAX = 0x00000041
```

### 8.3 The significance of `AND 0x7F`

Next:

```asm
and eax, 0x7f
```

This is a critical instruction.

The hexadecimal value `0x7F` is:

```text
0111 1111
```

Applying an AND operation with this mask clears the most significant bit.

Mathematically:

\[
x' = x \ \& \ 0x7F
\]

For example:

```text
Input:       1100 0001
Mask:        0111 1111
             ---------
Result:      0100 0001
```

Both `0x41` and `0xC1` therefore produce the same index:

```text
0x41
```

Because only seven bits remain, the possible lookup-table indexes are:

\[
2^7 = 128
\]

The index range is:

```text
0 to 127
```

This is why we inspected 128 entries in the lookup table.

### 8.4 Understanding the lookup-table access

The next important instructions are:

```asm
cdqe

lea rdx, [rip+0xbd7]

movzx eax, BYTE PTR [rax+rdx*1]
```

The `lea` instruction calculates the address of the table.

The disassembler identified the destination as:

```text
<d>
```

Therefore, `RDX` holds the base address of the lookup table.

The `cdqe` instruction sign-extends `EAX` into `RAX`.

Since the index is between 0 and 127, it is non-negative. The resulting 64-bit value can safely be used as an address offset.

The final instruction:

```asm
movzx eax, BYTE PTR [rax+rdx*1]
```

reads one byte from:

```text
table_base + index
```

In C-like pseudocode:

```c
output_byte = d[index];
```

Combining the operations:

\[
\boxed{y = d[x \ \& \ 0x7F]}
\]

Where:

- \(x\) is the original input byte.
- \(d\) is the substitution table.
- \(y\) is the transformed output byte.

This is a lookup-table substitution rather than an arithmetic transformation such as addition, XOR, or rotation.

### 8.5 Writing the transformed byte

The transformed byte is written into the output buffer:

```asm
mov BYTE PTR [rdx], al
```

The output buffer begins at:

```text
[rbp-0x20]
```

Conceptually:

```c
output_buffer[i] = d[input_buffer[i] & 0x7F];
```

### 8.6 Loop termination

The loop counter is incremented:

```asm
add QWORD PTR [rbp-0x58], 1
```

Then:

```asm
cmp QWORD PTR [rbp-0x58], QWORD PTR [rbp-0x50]
jb transformation_loop
```

`cmp` compares the loop counter against the required input length.

`jb` means jump if below, using an unsigned comparison.

The loop continues while:

```text
i < 16
```

Therefore, every byte is processed independently.

The complete transformation can be represented in C-like pseudocode:

```c
for (int i = 0; i < 16; i++) {
    unsigned char index = input[i] & 0x7F;
    output[i] = d[index];
}
```

This pseudocode captures the actual transformation logic.

---

## 9. Extracting the Lookup Table with GDB

Once the table's address was identified in the assembly, the next step was inspecting its contents.

The disassembly contained:

```asm
lea rdx, [rip+0xbd7]  # <d>
```

GDB resolved the table address in the debugging session to:

```text
0x5a28024f2140
```

The table was inspected using:

```gdb
x/128cb 0x5a28024f2140
```

The command means:

| Component | Meaning |
|---|---|
| `x` | Examine memory |
| `128` | Display 128 units |
| `c` | Display as characters |
| `b` | Each unit is one byte |

To inspect the values in hexadecimal:

```gdb
x/128bx 0x5a28024f2140
```

The extracted table contained 128 byte entries.

A few relevant entries were:

| Table index | Decimal value | Hex value | Character |
|---:|---:|---:|---|
| 25 | 80 | `0x50` | P |
| 29 | 88 | `0x58` | X |
| 33 | 109 | `0x6D` | m |
| 54 | 67 | `0x43` | C |
| 55 | 65 | `0x41` | A |
| 65 | 108 | `0x6C` | l |
| 66 | 89 | `0x59` | Y |
| 67 | 7 | `0x07` | Control character |
| 68 | 47 | `0x2F` | / |
| 71 | 119 | `0x77` | w |
| 78 | 82 | `0x52` | R |
| 91 | 106 | `0x6A` | j |
| 121 | 99 | `0x63` | c |

The entries at indexes 65 through 68 also matched earlier dynamic experiments:

```text
A -> l
B -> Y
C -> 0x07
D -> /
```

This confirmed that the lookup-table interpretation was correct.

**Important:** The address shown above is specific to that debugging session. Since the executable is PIE, its runtime address can change under ASLR. The symbol `d` is a more reliable way to refer to the table in GDB.

For example:

```gdb
p/x &d
x/128bx &d
```

---

## 10. Reversing the Substitution

At this point, we knew the transformation:

\[
y = d[x \ \& \ 0x7F]
\]

We also knew the expected output:

```text
PwAnlCmXRjPPjPcN
```

The objective was to find an input byte for each expected output byte.

This is an inverse lookup problem.

### Forward lookup

The original program performs:

```text
Input index -> Lookup table -> Output byte
```

For example:

```text
Index 65 -> d[65] -> 108 ('l')
```

### Reverse lookup

We need to perform the opposite operation:

```text
Expected output byte -> Find matching table entry -> Input index
```

Mathematically:

\[
d[i] = y
\]

We search for the index \(i\) that satisfies this condition.

For example:

```text
Expected output: 'P'
ASCII value:     80

d[25] = 80
```

Therefore:

```text
Input index = 25 = 0x19
```

This is the first byte of the recovered input.

### Why this works

The lookup table maps indexes to output bytes.

By searching for each expected byte in the table, we can recover the corresponding index.

The inverse relationship is:

\[
x = d^{-1}(y)
\]

Strictly speaking, this notation assumes that the relevant output values have unique preimages. The recovered target values in this challenge each have a matching table index.

Because the program masks the input with `0x7F`, the recovered index represents the lowest seven bits of the original input byte.

---

## 11. Recovered Input

The expected output was:

```text
PwAnlCmXRjPPjPcN
```

Reversing the lookup table produced the following input bytes:

| Position | Expected output | ASCII value | Recovered index | Hex input |
|---:|---|---:|---:|---:|
| 1 | P | 80 | 25 | `0x19` |
| 2 | w | 119 | 71 | `0x47` |
| 3 | A | 65 | 55 | `0x37` |
| 4 | n | 110 | 27 | `0x1B` |
| 5 | l | 108 | 65 | `0x41` |
| 6 | C | 67 | 54 | `0x36` |
| 7 | m | 109 | 33 | `0x21` |
| 8 | X | 88 | 29 | `0x1D` |
| 9 | R | 82 | 78 | `0x4E` |
| 10 | j | 106 | 91 | `0x5B` |
| 11 | P | 80 | 25 | `0x19` |
| 12 | P | 80 | 25 | `0x19` |
| 13 | j | 106 | 91 | `0x5B` |
| 14 | P | 80 | 25 | `0x19` |
| 15 | c | 99 | 121 | `0x79` |
| 16 | N | 78 | 70 | `0x46` |

The recovered key is:

```text
19 47 37 1b 41 36 21 1d 4e 5b 19 19 5b 19 79 46
```

Notice that several bytes are non-printable ASCII characters.

This is why entering the key as an ordinary terminal string is not appropriate.

---

## 12. Supplying the Binary Key

The input must be passed as raw bytes rather than as a normal text string.

I used Python's `sys.stdout.buffer.write()` to send the exact byte sequence:

```bash
python3 -c 'import sys; sys.stdout.buffer.write(bytes.fromhex("19 47 37 1b 41 36 21 1d 4e 5b 19 19 5b 19 79 46"))' | /challenge/substitution-sorcery
```

### Why not use `echo`?

A normal shell string or `echo` command is not suitable for arbitrary binary input.

Some bytes represent control characters, and shell or terminal handling can alter how they are interpreted.

The command above works because:

1. `bytes.fromhex()` converts hexadecimal pairs into actual byte values.
2. `sys.stdout.buffer.write()` writes those bytes directly.
3. The pipe forwards the binary data to the challenge's standard input.

The program receives exactly 16 bytes and performs its substitution.

The transformed result matches:

```text
PwAnlCmXRjPPjPcN
```

The comparison succeeds, and the challenge reaches the success path.

---

## 13. Understanding the Final Comparison

After the substitution loop, the program executes:

```asm
mov rdx, QWORD PTR [rbp-0x50]

lea rcx, [rbp-0x40]
lea rax, [rbp-0x20]

mov rsi, rcx
mov rdi, rax

call memcmp
```

This sets up the comparison:

```c
memcmp(output_buffer, expected_buffer, 16);
```

The return value is checked:

```asm
test eax, eax
jne failure
```

`test eax, eax` performs a bitwise AND without storing the result.

This is commonly used to check whether a register is zero.

If `memcmp` returns zero, the Zero Flag is set.

The following `jne` instruction jumps to the failure path if the result is not zero.

Otherwise, execution continues:

```asm
call puts
call win
```

This is the success path.

The overall program logic can now be represented as:

```c
#define KEY_LENGTH 16

unsigned char expected[KEY_LENGTH] = {
    /* Expected bytes */
};

unsigned char input[KEY_LENGTH];
unsigned char output[KEY_LENGTH];

fread(input, 1, KEY_LENGTH, stdin);

for (int i = 0; i < KEY_LENGTH; i++) {
    unsigned char index = input[i] & 0x7F;
    output[i] = d[index];
}

if (memcmp(output, expected, KEY_LENGTH) == 0) {
    win();
}
```

This is a conceptual reconstruction of the program's relevant logic, not a verbatim decompilation.

---

## 14. Important Reverse Engineering Concepts Learned

### 1. Library-call tracing

Using `ltrace` helped identify the functions involved in input acquisition and comparison.

Useful functions to recognize:

- `fread`
- `memcmp`
- `setvbuf`
- `puts`
- `printf`

### 2. System V AMD64 calling convention

Understanding argument registers made it possible to identify what was being compared at the `memcmp` breakpoint.

Remember:

```text
RDI = Argument 1
RSI = Argument 2
RDX = Argument 3
RCX = Argument 4
R8  = Argument 5
R9  = Argument 6
```

### 3. Little-endian representation

A 64-bit constant loaded through `movabs` may appear reversed when interpreted as bytes in memory.

Always convert the integer representation into the actual memory byte order.

### 4. Bitwise masking

The instruction:

```asm
and eax, 0x7f
```

restricts the lookup-table index to seven bits.

This reduces the possible index range to 128 values.

### 5. RIP-relative addressing

The instruction:

```asm
lea rdx, [rip+0xbd7]
```

calculates the address of a global or static object relative to the instruction pointer.

This is commonly used in position-independent executables.

### 6. Lookup-table analysis

Not every transformation involves arithmetic or encryption.

Sometimes the program simply uses a precomputed array to map one byte value to another.

Recognizing this pattern is important when analysing obfuscated password checks, binary validators, and custom encodings.

### 7. Inverse transformations

Understanding the forward transformation is only half the task.

Once the program's transformation is known, the next step is to mathematically reverse it.

For a substitution table:

\[
y = d[x]
\]

The inverse operation is to search for:

\[
d[i] = y
\]

This is a general technique that can be applied to many reverse-engineering problems.

### 8. Binary input handling

A key is not necessarily a printable string.

When a program reads raw bytes, the recovered input may contain control characters, null bytes, or other values that cannot be entered reliably through an ordinary terminal.

Using a binary-safe input method avoids this problem.

---

## 15. Final Takeaways

The most important part of this challenge was not obtaining the 16-byte key. It was recognizing the transformation mechanism.

The investigation followed this progression:

```text
Binary identification
        |
        v
String inspection
        |
        v
Library-call tracing
        |
        v
GDB breakpoint at memcmp
        |
        v
Identify expected output
        |
        v
Disassemble main
        |
        v
Understand the byte transformation
        |
        v
Locate and extract lookup table
        |
        v
Reverse the substitution
        |
        v
Supply raw binary input
        |
        v
Successful validation
```

The central lesson:

**When a program transforms input before comparing it, don't guess the original input. Identify the transformation, reconstruct its data structures, and reverse the operation.**

This challenge provided practical experience with x86-64 assembly, stack memory, calling conventions, RIP-relative addressing, bitwise operations, lookup tables, and binary input handling.


