

# Character-by-Character Password Validation

## Overview

This challenge demonstrates a simple but interesting password-validation mechanism implemented directly through assembly instructions.

Unlike traditional password checks that use functions such as `strcmp()`, this executable validates the input one character at a time using:

- Memory access through pointers.
- Byte extraction and zero-extension.
- CPU comparison instructions (`cmp`).
- Conditional jumps (`je`).
- Explicit null-terminator validation.

The objective was to reverse-engineer the validation routine and reconstruct the expected password by understanding the program's control flow.

**Challenge:** Crackme6  
**Architecture:** x86-64  
**Format:** ELF executable  
**Linking:** Dynamically linked  
**PIE:** Disabled  
**Symbols:** Not stripped  
**Tools:** `file`, `strings`, `readelf`, `ltrace`, `GDB`

---

## 1. Initial Binary Identification

The first step was identifying the executable and understanding its basic properties.

```bash
file crackme6
```

Output:

```text
crackme6: ELF 64-bit LSB executable, x86-64, version 1 (SYSV),
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2,
for GNU/Linux 2.6.24, not stripped
```

Important observations:

| Property | Observation |
|---|---|
| Architecture | x86-64 |
| Binary format | ELF |
| Executable type | Dynamically linked |
| Position independence | Non-PIE |
| Symbol information | Not stripped |

The binary initially did not have executable permissions, so they were added:

```bash
chmod +x ./crackme6
```

Running it without arguments revealed the expected invocation format:

```bash
./crackme6
```

Output:

```text
Usage : ./crackme6 password
Good luck, read the source
```

This establishes that the program expects a password supplied as a command-line argument.

Testing an arbitrary password:

```bash
./crackme6 abcdef
```

Output:

```text
password "abcdef" not OK
```

---

## 2. Initial Dynamic Analysis with Ltrace

Before opening the executable in a disassembler, I attempted to identify whether the program used familiar library functions for password validation.

```bash
ltrace ./crackme6 abced
```

Output:

```text
__libc_start_main(0x400711, 2, ...)
printf("password \"%s\" not OK\n", "abced")
password "abced" not OK
```

Interestingly, there was no visible `strcmp()` call.

This was an important observation.

In previous challenges, `ltrace` exposed calls such as:

```c
strcmp(expected_password, user_input);
```

That made the expected password relatively easy to identify.

However, this binary did not expose such a comparison through its library calls.

### Why didn't Ltrace reveal the validation?

`ltrace` primarily observes calls to dynamically linked library functions.

It does not automatically translate ordinary CPU instructions into high-level operations.

For example, these instructions can perform character comparisons entirely inside the executable:

```asm
movzbl (%rax),%eax
cmp    $0x31,%al
je     target
```

No external comparison function is required.

This suggested that the password-validation mechanism was implemented manually using assembly-level comparisons.

The next step was static analysis.

---

## 3. Inspecting Strings and Symbols

First, I inspected the readable strings:

```bash
strings crackme6
```

Among the output were:

```text
password OK
password "%s" not OK
Usage : %s password
Good luck, read the source
```

There was also:

```text
my_secure_test
```

At first, this looked potentially interesting.

However, the presence of a name in `strings` does not establish that it is a password. It may simply be a function or symbol name.

To investigate further, I examined the ELF symbol table:

```bash
readelf -s ./crackme6 | grep -E 'my_secure_test|compare_pwd|main'
```

Output:

```text
52: 00000000004006d1    64 FUNC GLOBAL DEFAULT 13 compare_pwd
62: 0000000000400711    74 FUNC GLOBAL DEFAULT 13 main
66: 000000000040057d   340 FUNC GLOBAL DEFAULT 13 my_secure_test
```

This revealed three important functions:

| Function | Address | Size |
|---|---:|---:|
| `my_secure_test` | `0x40057d` | 340 bytes |
| `compare_pwd` | `0x4006d1` | 64 bytes |
| `main` | `0x400711` | 74 bytes |

The most interesting function was `my_secure_test`.

Its name and size suggested that it was responsible for validating the password.

Since the binary was not stripped, its function symbols were available to GDB.

---

## 4. Disassembling the Validation Function

I opened the binary using GDB:

```bash
gdb -q ./crackme6
```

Then disabled pagination to prevent GDB from stopping after each screen:

```gdb
set pagination off
```

Finally, I disassembled the suspected validation function:

```gdb
disassemble my_secure_test
```

The beginning of the function was:

```asm
0x000000000040057d <+0>:   push   %rbp
0x000000000040057e <+1>:   mov    %rsp,%rbp
0x0000000000400581 <+4>:   mov    %rdi,-0x8(%rbp)
```

### Understanding the function prologue

The first two instructions establish the stack frame:

```asm
push %rbp
mov  %rsp,%rbp
```

The next instruction is particularly important:

```asm
mov %rdi,-0x8(%rbp)
```

Under the System V AMD64 calling convention, the first function argument is passed through the `RDI` register.

The function saves this argument at:

```text
[rbp - 0x8]
```

This strongly suggests that the function receives a pointer as its first argument.

The following instructions repeatedly load this saved pointer and access memory through it.

Therefore, the function is operating on a character buffer, most likely the password supplied by the user.

---

## 5. Understanding the First Character Check

The first validation block:

```asm
mov    -0x8(%rbp),%rax
movzbl (%rax),%eax
test   %al,%al
je     0x40059b

mov    -0x8(%rbp),%rax
movzbl (%rax),%eax
cmp    $0x31,%al
je     0x4005a5

mov    $0xffffffff,%eax
jmp    0x4006cf
```

Let's understand the instructions individually.

### Loading the input pointer

```asm
mov -0x8(%rbp),%rax
```

The saved argument is loaded into `RAX`.

At this point:

```text
RAX = address of the input string
```

### Reading the first character

```asm
movzbl (%rax),%eax
```

This instruction reads one byte from the memory address contained in `RAX`.

Breaking down the instruction:

- `mov` means move.
- `z` means zero-extension.
- `b` means byte.
- `l` means 32-bit destination.

In other words, it reads a byte and zero-extends it into `EAX`.

The first character is now available in the low byte register:

```text
AL = input[0]
```

### Checking for a null terminator

```asm
test %al,%al
je   0x40059b
```

`test` performs a bitwise AND and updates the CPU flags without storing the result.

Testing a register against itself effectively checks whether it is zero.

If the first character is zero, the input is an empty string.

The `je` instruction jumps when the Zero Flag is set.

The destination leads to the failure path.

### Comparing the character

```asm
cmp $0x31,%al
je  0x4005a5
```

The instruction compares the first input character with hexadecimal `0x31`.

Converting it:

```text
0x31 = decimal 49 = ASCII '1'
```

Therefore, the first character must be:

```text
'1'
```

If the comparison succeeds, execution continues to the next character check.

Otherwise, the function returns `-1`.

### Equivalent high-level logic

The first block can be represented approximately as:

```c
if (input[0] == '\0')
    return -1;

if (input[0] != '1')
    return -1;
```

This is the first major discovery: the function validates the input directly, character by character.

---

## 6. Reconstructing the Remaining Characters

The same general structure repeats throughout the function.

For each position, the executable:

1. Loads the original input pointer.
2. Adds an offset to reach the required character.
3. Reads one byte.
4. Checks whether the character is null.
5. Compares the byte against a hardcoded ASCII value.
6. Continues if the comparison succeeds.
7. Returns `-1` if validation fails.

For example, the second character:

```asm
mov    -0x8(%rbp),%rax
add    $0x1,%rax
movzbl (%rax),%eax
test   %al,%al
je     0x4005c3

mov    -0x8(%rbp),%rax
add    $0x1,%rax
movzbl (%rax),%eax
cmp    $0x33,%al
je     0x4005cd
```

The important instruction is:

```asm
add $0x1,%rax
```

Since `RAX` contains the input string's address, adding one moves the pointer to the next byte.

Conceptually:

```c
input[1]
```

The comparison:

```asm
cmp $0x33,%al
```

means that the second character must be ASCII `0x33`, which is `'3'`.

The remaining blocks follow this same pattern.

### Extracted character comparisons

By decoding each hexadecimal immediate value into its corresponding ASCII character, the expected password can be reconstructed.

| Input offset | Comparison | Decimal | ASCII |
|---:|---:|---:|---|
| 0 | `0x31` | 49 | `1` |
| 1 | `0x33` | 51 | `3` |
| 2 | `0x33` | 51 | `3` |
| 3 | `0x37` | 55 | `7` |
| 4 | `0x5f` | 95 | `_` |
| 5 | `0x70` | 112 | `p` |
| 6 | `0x77` | 119 | `w` |
| 7 | `0x64` | 100 | `d` |

Combining the characters:

```text
1337_pwd
```

The password is now reconstructed without using a password-cracking tool or relying on a readable password string.

---

## 7. The Final Character and String-Length Validation

One of the most important parts of this challenge is the final validation block.

```asm
mov    -0x8(%rbp),%rax
add    $0x8,%rax
movzbl (%rax),%eax
test   %al,%al
je     0x4006ca

mov    $0xffffffff,%eax
jmp    0x4006cf
```

Notice that this block does not compare the character against another ASCII value.

Instead, it checks whether the byte at offset 8 is zero.

Remember that C strings are terminated by a null byte:

```text
'\0' = 0x00
```

Therefore, the function requires:

```c
input[8] == '\0';
```

This means the password must contain exactly eight characters.

For example:

```text
1337_pwd
```

is eight characters long.

But:

```text
1337_pwdx
```

contains an additional character and fails the final check.

This is a significant detail.

Without the final null-terminator check, the function could accept a longer string beginning with the expected eight characters.

The validation is therefore not just checking a prefix. It checks both the required characters and the exact string length.

---

## 8. Understanding the Return Values

Throughout the function, failed checks lead to:

```asm
mov $0xffffffff,%eax
jmp 0x4006cf
```

The immediate value:

```text
0xffffffff
```

represents `-1` when interpreted as a signed 32-bit integer.

The successful path reaches:

```asm
mov $0x0,%eax
```

This returns zero.

The resulting behavior is:

| Condition | Return value |
|---|---:|
| Any character mismatch | `-1` |
| Unexpected extra character | `-1` |
| All eight characters match and string ends | `0` |

This is a common convention in C programs: zero indicates success, while a nonzero value indicates failure.

---

## 9. Reconstructed Validation Logic

After examining the assembly, we can reconstruct the essential behavior in C-like pseudocode:

```c
int my_secure_test(char *input)
{
    if (input[0] == '\0' || input[0] != '1')
        return -1;

    if (input[1] == '\0' || input[1] != '3')
        return -1;

    if (input[2] == '\0' || input[2] != '3')
        return -1;

    if (input[3] == '\0' || input[3] != '7')
        return -1;

    if (input[4] == '\0' || input[4] != '_')
        return -1;

    if (input[5] == '\0' || input[5] != 'p')
        return -1;

    if (input[6] == '\0' || input[6] != 'w')
        return -1;

    if (input[7] == '\0' || input[7] != 'd')
        return -1;

    if (input[8] != '\0')
        return -1;

    return 0;
}
```

This is a behavioral reconstruction, not the original source code. It expresses the conditions observed in the disassembly.

The important point is that the compiler has translated a sequence of individual character checks into loads, comparisons, and conditional branches.

---

## 10. Password Verification

After reconstructing the expected input, I tested it against the executable:

```bash
./crackme6 1337_pwd
```

Output:

```text
password OK
```

To verify the length restriction, I also tested an input with an additional character:

```bash
./crackme6 1337_pwdx
```

Output:

```text
password "1337_pwdx" not OK
```

The results match the behavior reconstructed from the assembly.

---

## 11. Key Reverse-Engineering Concepts Learned

### 1. Not every password check uses `strcmp()`

A program can implement password validation using direct memory access and CPU comparison instructions.

When `ltrace` does not reveal a comparison function, inspect the executable's own code.

### 2. Understand the calling convention

On Linux x86-64, the first six integer or pointer arguments are normally passed through:

| Argument | Register |
|---|---|
| 1 | RDI |
| 2 | RSI |
| 3 | RDX |
| 4 | RCX |
| 5 | R8 |
| 6 | R9 |

Recognising this makes it easier to determine what a function receives.

### 3. Learn the difference between `mov` and `lea`

These instructions are not interchangeable:

```asm
mov (%rax),%eax
```

Reads memory at the address stored in RAX.

```asm
lea (%rax),%eax
```

Computes an address expression.

Understanding pointer dereferencing is essential when analysing compiled C programs.

### 4. Recognise common comparison patterns

This combination:

```asm
test %al,%al
je   failure

cmp  $0x31,%al
jne  failure
```

can be understood as checking whether a character is nonzero and then comparing it against a required value.

### 5. Understand ASCII and hexadecimal values

Assembly frequently represents characters as numeric constants.

For example:

```text
0x31 = '1'
0x33 = '3'
0x5f = '_'
0x70 = 'p'
```

Converting these values is a basic but important reverse-engineering skill.

### 6. Understand null termination

The final check for `input[8] == '\0'` demonstrates how compiled programs enforce exact string lengths.

---

## Conclusion

Crackme6 was a useful exercise in understanding how high-level string validation becomes low-level machine instructions.

The previous challenge relied on reconstructing a hidden string through a transformation function. This challenge took a different approach: it embedded individual character comparisons directly into the validation routine.

The key was not simply finding the expected characters. It was understanding:

- How the input pointer was passed into the function.
- How individual bytes were accessed.
- How ASCII values were compared.
- How conditional jumps controlled execution.
- How the function enforced an exact string length.
- How return values represented success and failure.

**Final result: `1337_pwd`**


