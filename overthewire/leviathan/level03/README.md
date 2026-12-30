
# OverTheWire: Leviathan — Level 3 → Level 4

<p align="center">
  <strong>Reverse Engineering · Linux Internals · Privilege Escalation</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-OverTheWire-blue?style=flat-square" alt="Platform"/>
  <img src="https://img.shields.io/badge/Architecture-x86%2032--bit-orange?style=flat-square" alt="Architecture"/>
  <img src="https://img.shields.io/badge/Language-C%20%2F%20Assembly-informational?style=flat-square" alt="Language"/>
  <img src="https://img.shields.io/badge/Focus-Reverse%20Engineering-red?style=flat-square" alt="Focus"/>
</p>

---

## Table of Contents

- [1. Challenge Overview](#1-challenge-overview)
- [2. Initial Reconnaissance](#2-initial-reconnaissance)
- [3. Dynamic Analysis with ltrace](#3-dynamic-analysis-with-ltrace)
- [4. Understanding the String Comparisons](#4-understanding-the-string-comparisons)
- [5. Password Discovery](#5-password-discovery)
- [6. Understanding the Privilege Transition](#6-understanding-the-privilege-transition)
- [7. The ltrace Privilege Confusion](#7-the-ltrace-privilege-confusion)
- [8. Retrieving the Next Level Password](#8-retrieving-the-next-level-password)
- [9. Technical Concepts Explained](#9-technical-concepts-explained)
- [10. Lessons Learned](#10-lessons-learned)
- [11. Tools Used](#11-tools-used)
- [12. Conclusion](#12-conclusion)

---

## 1. Challenge Overview

| Property | Details |
|---|---|
| Platform | OverTheWire — Leviathan |
| Challenge | Level 3 → Level 4 |
| Binary | `level3` |
| Architecture | ELF 32-bit, Intel 80386 |
| Language | C (reconstructed from binary behaviour) |
| Primary technique | Dynamic analysis |
| Security concept | SetUID privilege transition |
| Important functions | `strcmp()`, `fgets()`, `geteuid()`, `setreuid()`, `system()` |

### Objective

The objective was to reverse engineer the `level3` executable, understand its authentication mechanism, identify the expected password, and investigate how the program creates a shell with elevated privileges.

The investigation focused on understanding:

1. How the program validates user input.
2. What the `strcmp()` calls reveal about the authentication logic.
3. How the password is stored and compared.
4. How the program changes its process identity.
5. Why execution under `ltrace` behaves differently from normal execution.

The goal was not simply to discover a password, but to understand the complete execution flow.

---

## 2. Initial Reconnaissance

After logging in as `leviathan3`, the first step was to inspect the available executable.

```bash
ls -la
```

The directory contained:

```text
level3
```

Before attempting to execute it, I wanted to understand its behaviour through dynamic analysis.

### Identify the executable

```bash
file ./level3
```

This helps identify:

- ELF executable format.
- Target architecture.
- Linking information.
- Whether the executable is stripped.

### Inspect printable strings

```bash
strings ./level3
```

String extraction can reveal:

- Authentication messages.
- Error messages.
- Hardcoded strings.
- Function-related messages.
- Potentially interesting constants.

However, strings alone do not explain the program's control flow.

---

## 3. Dynamic Analysis with ltrace

The next step was to trace dynamically linked library calls.

```bash
ltrace ./level3
```

The program produced the following relevant output:

```text
__libc_start_main(["./level3"] <unfinished ...>

strcmp("h0no33", "kakaka") = -1

printf("Enter the password> ") = 20

fgets("hjhjh\n", 256, ...) = ...

strcmp("hjhjh\n", "snlprintf\n") = -1

puts("bzzzzzzzzap. WRONG") = 19

+++ exited (status 0) +++
```

Two calls to `strcmp()` immediately stood out.

### Understanding the first comparison

```c
strcmp("h0no33", "kakaka");
```

The function compares two strings lexicographically.

It returned:

```text
-1
```

This means the strings are not equal, and the first string is lexicographically smaller.

An important observation was that the program continued executing after this comparison.

Therefore, the first comparison was not necessarily a password validation gate.

Its actual purpose needed to be determined by inspecting the program's control flow.

### Understanding the second comparison

```c
strcmp("hjhjh\n", "snlprintf\n");
```

This comparison was more interesting.

The input was supplied through `fgets()`, which retains the newline character when there is sufficient space in the destination buffer.

Therefore, the comparison included:

```text
User input:       hjhjh\n
Expected input:   snlprintf\n
```

The comparison returned `-1`, resulting in:

```text
bzzzzzzzzap. WRONG
```

This exposed the expected password:

```text
snlprintf
```

---

## 4. Understanding the String Comparisons

Before proceeding, it is important to understand what `strcmp()` actually does.

### Function signature

```c
int strcmp(const char *str1, const char *str2);
```

It compares two null-terminated strings.

| Return value | Meaning |
|---|---|
| `0` | Both strings are identical |
| Negative | First differing character in `str1` is smaller |
| Positive | First differing character in `str1` is greater |

For example:

```c
strcmp("hello", "hello");  // 0
strcmp("hello", "world");  // negative
strcmp("world", "hello");  // positive
```

The return value does not represent the number of differing characters.

It simply indicates the ordering relationship between the strings.

### Why the newline matters

Consider:

```c
char password[256];

fgets(password, sizeof(password), stdin);
```

If the user enters:

```text
snlprintf
```

The buffer typically contains:

```text
snlprintf\n\0
```

Consequently:

```c
strcmp(password, "snlprintf\n");
```

returns zero.

If the program instead compared against:

```c
strcmp(password, "snlprintf");
```

the newline would cause the comparison to fail unless the input newline had first been removed.

This is an important detail when reversing authentication routines.

---

## 5. Password Discovery

After identifying the expected string through `ltrace`, I tested it directly.

```bash
./level3
```

Input:

```text
snlprintf
```

Output:

```text
Enter the password> snlprintf
[You've got shell]!
```

The trace from the successful execution showed:

```text
strcmp("snlprintf\n", "snlprintf\n") = 0
```

This confirmed that the password comparison succeeded.

The program then proceeded to create a shell.

### Successful authentication flow

```text
              Program starts
                    |
                    v
          First strcmp() call
                    |
                    v
            Password prompt
                    |
                    v
             fgets() input
                    |
                    v
          Second strcmp() call
                    |
             +------+------+
             |             |
          Incorrect      Correct
             |             |
             v             v
        WRONG message   Shell creation
                           |
                           v
                    Privilege transition
                           |
                           v
                       /bin/sh
```

The important distinction is that successful password validation only allows execution to continue. The subsequent privilege transition is a separate operation.

---

## 6. Understanding the Privilege Transition

The successful `ltrace` execution revealed:

```text
geteuid() = 12003
geteuid() = 12003

setreuid(12003, 12003) = 0

system("/bin/sh")
```

These calls explain how the program prepares to launch the shell.

### 6.1 `geteuid()`

Function signature:

```c
uid_t geteuid(void);
```

It returns the effective user ID of the current process.

The effective UID is important because Linux uses it for many permission checks.

### 6.2 `setreuid()`

Function signature:

```c
int setreuid(uid_t ruid, uid_t euid);
```

It changes the real and effective user IDs of the calling process.

The program effectively performs:

```c
setreuid(geteuid(), geteuid());
```

The intention is to make both identities equal to the executable's effective user ID.

### 6.3 `system()`

Function signature:

```c
int system(const char *command);
```

The program invokes:

```c
system("/bin/sh");
```

This launches a shell.

The shell inherits the process identity established before the call.

Therefore, if the SetUID executable successfully retains its elevated effective UID, the resulting shell can operate under the executable owner's identity.

---

## 7. The ltrace Privilege Confusion

One of the most important observations occurred when comparing traced execution with normal execution.

### Execution under ltrace

```bash
ltrace ./level3
```

The trace showed:

```text
geteuid() = 12003
setreuid(12003, 12003) = 0
system("/bin/sh")
```

Inside the shell:

```bash
whoami
```

Output:

```text
leviathan3
```

Attempting to access the next password failed:

```bash
cat /etc/leviathan_pass/leviathan4
```

Output:

```text
Permission denied
```

Initially, this appeared inconsistent with the successful `setreuid()` call.

### Normal execution

I then exited the traced shell and executed the binary normally:

```bash
./level3
```

After entering the correct password:

```text
[You've got shell]!
```

I checked the identity:

```bash
whoami
```

Output:

```text
leviathan4
```

This time, the shell had the expected elevated identity.

### Why did the behaviour differ?

Linux applies special security rules to traced SetUID executables.

When a process is being traced using mechanisms such as `ptrace`, the kernel suppresses normal SetUID privilege elevation in relevant execution scenarios.

`ltrace` relies on tracing mechanisms that can interfere with this behaviour.

As a result:

- Under tracing, the process may run without the normal elevated effective UID.
- Under normal execution, the SetUID transition can take effect.
- The same source-level logic can therefore produce different privilege outcomes.

This is a crucial lesson in reverse engineering security-sensitive binaries.

**Dynamic analysis tools can alter the behaviour of the program being analysed.**

A trace is evidence of what happened under the tracing environment, not necessarily proof of what happens during an ordinary execution.

---

## 8. Retrieving the Next Level Password

Once the shell was confirmed to be running as `leviathan4`, the next step was to inspect the password directory.

```bash
ls -la /etc/leviathan_pass/
```

The directory contained password files for the different levels.

The relevant file was:

```text
/etc/leviathan_pass/leviathan4
```

Read it:

```bash
cat /etc/leviathan_pass/leviathan4
```

The command successfully returned the next level's password.

### Why did this work?

The password file has restrictive permissions:

```text
-r-------- 1 leviathan4 leviathan4 ...
```

Only its owner has read permission.

The shell created by the normally executed SetUID binary was running as `leviathan4`, so the file could be read.

The earlier attempt under `ltrace` failed because the shell was running as `leviathan3`.

This confirms that the difference was privilege context, not an incorrect pathname.

---

## 9. Technical Concepts Explained

### 9.1 SetUID

SetUID is a Unix/Linux permission mechanism that allows an executable to run with the effective user ID of its owner.

Inspect executable permissions:

```bash
ls -l ./level3
```

An executable with SetUID enabled may display an `s` in the owner's execute position.

For example:

```text
-r-sr-x---
```

This allows the executable to operate with its owner's effective identity when the kernel permits the privilege transition.

### 9.2 Real UID vs Effective UID

Linux processes maintain multiple user identifiers.

| Identifier | Purpose |
|---|---|
| Real UID | Identifies the user who launched the process |
| Effective UID | Used for many permission checks |
| Saved SetUID | Supports certain privilege transitions |

A process can have a real UID belonging to one account and an effective UID belonging to another.

This is the foundation of many privileged-program security challenges.

### 9.3 `fgets()` and Input Handling

Function signature:

```c
char *fgets(char *str, int size, FILE *stream);
```

It reads characters from a stream into a buffer.

Important behaviour:

- Reads at most `size - 1` characters.
- Retains the newline if it reads one.
- Adds a terminating null byte.
- Returns the destination pointer on success.

This explains why the expected password contained a newline in the `ltrace` output.

### 9.4 `ltrace` vs `strace`

These tools observe different aspects of program execution.

| Tool | Main purpose |
|---|---|
| `ltrace` | Traces dynamically linked library calls |
| `strace` | Traces system calls and signals |
| `gdb` | Debugging and inspecting program execution |
| `objdump` | Disassembling executable instructions |

For this challenge, `ltrace` revealed the strings passed to `strcmp()`.

However, disassembly would still be necessary to understand the complete branch structure.

### 9.5 Authentication vs Authorization

These are separate security concepts.

**Authentication** determines whether the supplied credentials are accepted.

**Authorization** determines what resources or operations the authenticated identity can access.

In this challenge:

1. The password comparison validates the supplied password.
2. The program then changes its process identity.
3. The resulting shell receives the permissions associated with that identity.

A successful password comparison alone does not guarantee elevated privileges.

---

## 10. Lessons Learned

This challenge provided practical exposure to several important low-level security concepts.

### Reverse Engineering

- Used `ltrace` to identify function calls and their arguments.
- Identified a hardcoded expected password through `strcmp()`.
- Examined how `fgets()` affects string comparisons.
- Distinguished observed behaviour from assumptions about control flow.

### Linux Internals

- Studied real and effective user IDs.
- Investigated SetUID execution.
- Understood how `setreuid()` changes process identity.
- Observed how the identity of a child shell depends on its parent process.

### Security Analysis

- Learned that tracing can interfere with SetUID behaviour.
- Distinguished authentication from authorization.
- Verified privilege transitions using `whoami`.
- Compared traced execution with normal execution instead of relying on a single observation.

### Most Important Takeaway

Never assume that a successful function call proves the security outcome you expect.

For example:

```text
setreuid(...) = 0
```

Only establishes that the system call succeeded.

It does not independently establish which identity the process ultimately has. Always verify the actual execution context.

---

## 11. Tools Used

| Tool | Purpose |
|---|---|
| `file` | Identify executable format and architecture |
| `strings` | Extract printable strings |
| `ltrace` | Trace library calls |
| `strace` | Inspect system calls |
| `objdump` | Disassemble the binary |
| `gdb` | Inspect registers and execution flow |
| `whoami` | Verify current account identity |
| `id` | Inspect UID and GID information |
| `ls` | Inspect files and permissions |
| `cat` | Read accessible files |

---

## 12. Conclusion

The Leviathan Level 3 challenge demonstrated how dynamic analysis can expose authentication logic and reveal the behaviour of a privileged executable.

The investigation began with tracing library calls and identifying the two `strcmp()` operations. The expected password was discovered through the second comparison, and successful authentication led to the execution of `/bin/sh`.

The most valuable part of the investigation was comparing traced and normal execution.

Although `ltrace` showed a successful `setreuid()` call, the traced shell did not have the expected elevated identity. Running the binary normally demonstrated the actual SetUID behaviour.

This challenge reinforced an important principle of security research:

> Understanding a program requires more than identifying its functions. You must understand its execution context, operating-system interactions, and the security mechanisms that influence its behaviour.

---

<p align="center">
  <strong>Reverse Engineering is not just about discovering what a program does.</strong>
  <br/>
  It is about understanding why it behaves that way.
</p>

