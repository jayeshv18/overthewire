
# OverTheWire Leviathan — Level 4 → Level 5

> Reverse Engineering | Linux Privilege Escalation | ELF Analysis | ASCII Encoding | SetUID

## Overview

This challenge involves analyzing a small Linux executable that produces the contents of the next level's password file in an encoded format.

Unlike the previous levels, which involved exploiting unsafe command execution and understanding program behavior through library calls, this level focuses on identifying what a privileged executable does with file contents and interpreting its output.

The executable does not print the password directly. Instead, it prints each character as an 8-bit binary representation of its ASCII value.

The objective is to understand the executable's behavior, decode its output, and use the recovered password to access the next level.

---

## Challenge Environment

| Property | Details |
|---|---|
| Platform | OverTheWire |
| Wargame | Leviathan |
| Starting Level | Leviathan 4 |
| Target Level | Leviathan 5 |
| Binary | `bin` |
| Binary Format | ELF |
| Architecture | 32-bit Intel 80386 |
| Endianness | Little-endian |
| Executable Type | Dynamically linked |
| Security Mechanism | SetUID |

Working directory:

```bash
/home/leviathan4/.trash/
```

---

## 1. Initial Reconnaissance

After logging in as `leviathan4`, the first step was to inspect the home directory.

```bash
ls
```

The directory appeared empty.

However, hidden files and directories are not displayed by default. Therefore, the next command was:

```bash
ls -la
```

This revealed a hidden directory:

```text
.trash
```

Navigate into it:

```bash
cd .trash
ls
```

The directory contained an executable named:

```text
bin
```

### Why inspect hidden files?

Linux filenames beginning with a dot (`.`) are hidden from normal directory listings.

In security challenges, hidden directories can contain executables, configuration files, or other resources relevant to the challenge.

Never assume an apparently empty directory contains nothing useful.

---

## 2. Identifying the Executable

Before executing an unknown binary, inspect its file format and properties.

```bash
file bin
```

Output:

```text
bin: setuid ELF 32-bit LSB executable, Intel 80386,
version 1 (SYSV), dynamically linked,
interpreter /lib/ld-linux.so.2,
BuildID[sha1]=12f7352f9149ab6f2b4f5fb16967bdfa029c1e70,
for GNU/Linux 3.2.0, not stripped
```

Let's break down the important information.

| Property | Meaning |
|---|---|
| `ELF` | Executable and Linkable Format |
| `32-bit` | Compiled for a 32-bit architecture |
| `LSB` | Least Significant Byte first (little-endian) |
| `Intel 80386` | x86 architecture |
| `dynamically linked` | Uses shared libraries |
| `setuid` | Has the SetUID permission bit |
| `not stripped` | Some symbol and debugging information remains |

### Understanding SetUID

SetUID is a Linux permission mechanism that allows an executable to run with the effective user ID of its owner rather than simply the identity of the user executing it.

For example, if the executable is owned by `leviathan5` and has the SetUID bit enabled, executing it as `leviathan4` may allow it to access resources available to `leviathan5`.

Inspect its permissions:

```bash
ls -l bin
```

A SetUID executable typically has permissions resembling:

```text
-r-sr-x---
```

The `s` in the owner's execute position indicates the SetUID bit.

This matters because the executable may have permission to read the next level's password file even though the current user cannot read it directly.

---

## 3. Static Analysis with strings

The next step was to inspect the printable strings embedded in the executable.

```bash
strings bin
```

Among the output, the following strings were particularly interesting:

```text
fgets
putchar
fopen
strlen
/etc/leviathan_pass/leviathan5
bin.c
__wrap_main
```

### Why these strings matter

The presence of:

- `fopen` suggests that the program opens a file.
- `fgets` suggests that it may read file contents.
- `strlen` suggests that it may calculate the length of a string.
- `putchar` suggests that it may output individual characters.
- `/etc/leviathan_pass/leviathan5` reveals the target password file path.

The important discovery was the hardcoded path:

```text
/etc/leviathan_pass/leviathan5
```

This strongly suggests that the program is designed to access the next level's password file.

However, `strings` only reveals embedded text. It does not prove how the program uses those strings or functions.

A reverse engineer must distinguish between evidence and assumptions.

---

## 4. Dynamic Analysis with ltrace

To understand the program's library calls, I used `ltrace`.

```bash
ltrace ./bin
```

Output:

```text
__libc_start_main(["./bin"] <unfinished ...>
fopen("/etc/leviathan_pass/leviathan5", "r") = nil
+++ exited (status 255) +++
```

This was an important observation.

The program attempted to open:

```text
/etc/leviathan_pass/leviathan5
```

using:

```c
fopen("/etc/leviathan_pass/leviathan5", "r");
```

However, the call returned:

```text
nil
```

In C, this corresponds to a `NULL` pointer, meaning the file could not be opened.

### Why did fopen fail?

The likely explanation is the interaction between SetUID executables and tracing.

Tools such as `ltrace` use tracing mechanisms that can interfere with the privilege elevation of SetUID executables.

Linux security mechanisms generally prevent a traced SetUID program from retaining its elevated privileges in the normal way.

Consequently, the executable may run without the effective privileges it normally receives.

This creates an important distinction:

| Execution method | Expected behavior |
|---|---|
| Normal execution | SetUID privileges can be applied |
| Execution under `ltrace` | Privilege elevation may be suppressed |

Therefore, a failed file access under `ltrace` does not necessarily mean the executable is broken.

**Important lesson:** Dynamic analysis can change the behavior of the program being analyzed, especially when privilege boundaries are involved.

---

## 5. Understanding the Executable's Normal Behavior

After observing the failed file access under `ltrace`, I executed the program normally.

```bash
./bin
```

Output:

```text
01000010 01110101 01100010 00111001 01100111 01011010 00110011 01000010 01000111 01010101 00001010
```

This was the key discovery.

The program successfully accessed the password file and printed its contents in binary form.

Instead of displaying ordinary ASCII characters, it represented every character as an 8-bit binary value.

The output initially looked like a sequence of unrelated binary numbers, but each group represented one byte.

---

## 6. Understanding the Encoding

Computers represent characters using character encoding schemes such as ASCII.

In standard ASCII, each character is represented by a numerical value.

That numerical value can be represented in decimal, hexadecimal, or binary.

For example:

| Character | Decimal | Hexadecimal | Binary |
|---|---:|---|---|
| A | 65 | 0x41 | `01000001` |
| B | 66 | 0x42 | `01000010` |
| C | 67 | 0x43 | `01000011` |
| a | 97 | 0x61 | `01100001` |
| b | 98 | 0x62 | `01100010` |
| 1 | 49 | 0x31 | `00110001` |

The executable outputs each character as an 8-bit binary value.

For example:

```text
01000010
```

Converting binary to hexadecimal:

```text
01000010 = 0x42
```

Converting hexadecimal to decimal:

```text
0x42 = 66
```

ASCII value 66 represents:

```text
B
```

Therefore:

```text
01000010 → B
```

Repeating this process for every byte reconstructs the original password.

---

## 7. Decoding the Password

The complete output was:

```text
01000010 01110101 01100010 00111001 01100111
01011010 00110011 01000010 01000111 01010101
00001010
```

Each 8-bit group represents one character.

The decoded values are:

| Binary | Hex | Decimal | Character |
|---|---|---:|---|
| `01000010` | `0x42` | 66 | B |
| `01110101` | `0x75` | 117 | u |
| `01100010` | `0x62` | 98 | b |
| `00111001` | `0x39` | 57 | 9 |
| `01100111` | `0x67` | 103 | g |
| `01011010` | `0x5A` | 90 | Z |
| `00110011` | `0x33` | 51 | 3 |
| `01000010` | `0x42` | 66 | B |
| `01000111` | `0x47` | 71 | G |
| `01010101` | `0x55` | 85 | U |
| `00001010` | `0x0A` | 10 | Newline |

The final byte:

```text
00001010
```

is a newline character (`\n`), not part of the password.

The recovered password is:

```text
Bub9gZ3BGU
```

---

## 8. Verifying the Decoding Using Linux Tools

Instead of manually converting every byte, Linux provides tools that can perform binary-to-text conversion.

The `xxd` utility supports binary input with its `-b` option.

Command:

```bash
echo '01000010 01110101 01100010 00111001 01100111 01011010 00110011 01000010 01000111 01010101' | xxd -r -b
```

Expected output:

```text
Bub9gZ3BGU
```

### Understanding the command

| Component | Purpose |
|---|---|
| `echo` | Prints the binary input |
| `|` | Pipes the output into another command |
| `xxd` | Hexadecimal and binary dump utility |
| `-r` | Reverses a dump into its original byte representation |
| `-b` | Uses binary input format |

This converts the binary representation back into the corresponding byte sequence.

The result is the original ASCII string.

---

## 9. Accessing the Next Level

Once the password was recovered, the next step was to authenticate as `leviathan5`.

```bash
su leviathan5
```

Enter the recovered password when prompted.

The password obtained from the binary output:

```text
Bub9gZ3BGU
```

After successful authentication, verify the current account:

```bash
whoami
```

Expected output:

```text
leviathan5
```

This confirms successful progression to the next level.

---

## 10. Technical Concepts Learned

### 10.1 ELF Executable Analysis

The `file` command provides an initial understanding of an executable's architecture, format, linking model, and permissions.

This information helps determine which tools and disassembly settings are appropriate.

### 10.2 Static Analysis

The `strings` command can reveal:

- Embedded file paths.
- Function names.
- Error messages.
- Potentially interesting program constants.

However, strings alone do not explain control flow or program logic.

### 10.3 Dynamic Analysis

`ltrace` reveals calls to dynamically linked library functions.

It is useful for identifying:

- File access operations.
- String comparisons.
- Memory operations.
- Process execution.
- Program interactions with system libraries.

However, tracing can affect privileged execution.

### 10.4 SetUID and Effective User IDs

SetUID is a Linux privilege mechanism.

Understanding real user IDs and effective user IDs is essential when analyzing privileged programs.

A process may have a real UID belonging to the user who launched it and an effective UID associated with the executable's owner.

This distinction explains why an executable can access files that its invoking user cannot.

### 10.5 ASCII Encoding

ASCII maps numerical values to characters.

A byte can be represented in several equivalent ways:

```text
Binary:      01000010
Hexadecimal: 42
Decimal:     66
ASCII:       B
```

Understanding these representations is fundamental to reverse engineering, debugging, binary analysis, and protocol inspection.

### 10.6 Program Behavior vs. Program Output

An executable does not necessarily display data in the same representation in which it stores or reads it.

The program read a password file but transformed the output into binary representations before printing it.

Recognizing the difference between underlying data and its displayed representation is an important reverse engineering skill.

---

## 11. Tools Used

| Tool | Purpose |
|---|---|
| `ls` | Directory enumeration |
| `file` | ELF and executable identification |
| `ls -l` | Permission inspection |
| `strings` | Embedded string extraction |
| `ltrace` | Dynamic library call tracing |
| `xxd` | Binary-to-byte conversion |
| `su` | Switching to another user account |
| `whoami` | Verifying the current effective identity |

---

## 12. Key Takeaways

This challenge reinforced several important ideas:

1. **Start with reconnaissance.** Inspect directories and executable properties before attempting to understand program behavior.
2. **Use multiple analysis techniques.** Static and dynamic analysis provide different kinds of evidence.
3. **Understand privilege boundaries.** SetUID programs may behave differently under tracing tools.
4. **Recognize data representations.** Binary output may simply be an encoded representation of ordinary text.
5. **Verify assumptions.** A function name or embedded file path is a clue, not proof of program behavior.
6. **Understand the underlying mechanism.** Decoding the output is more valuable than blindly copying a password.

---

## Final Result

| Item | Result |
|---|---|
| Starting User | `leviathan4` |
| Target User | `leviathan5` |
| Executable | `.trash/bin` |
| Target File | `/etc/leviathan_pass/leviathan5` |
| Encoding | 8-bit binary representation of ASCII |
| Recovered Password | `Bub9gZ3BGU` |
| Result | Successfully decoded the password |

**Challenge completed: Leviathan Level 4 → Level 5.**

---

## Repository Structure

A suggested structure for documenting this challenge:

```text
reverse-engineering/
└── OverTheWire/
    └── Leviathan/
        ├── Level-00-to-01/
        ├── Level-01-to-02/
        ├── Level-02-to-03/
        ├── Level-03-to-04/
        └── Level-04-to-05/
            └── README.md
```

> **Disclaimer:** This documentation is for educational purposes and records the analysis of a deliberately vulnerable executable in the OverTheWire Leviathan wargame environment.

