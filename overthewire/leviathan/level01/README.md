# Leviathan 1 → 2

<p align="center">
  <strong>REVERSE ENGINEERING · DYNAMIC ANALYSIS · SUID PRIVILEGE ESCALATION</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Challenge-Leviathan%201--2-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Architecture-ELF%2032--bit-black?style=flat-square" />
  <img src="https://img.shields.io/badge/Analysis-Dynamic-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square" />
</p>

---

## Objective

Investigate a password-protected executable, understand its internal behavior, identify the authentication mechanism, and exploit its SUID functionality to obtain access as `leviathan2`.

## 01 / Initial Enumeration

After logging into `leviathan1`, I inspected the home directory.

```bash
ls -la
```

A binary named `check` was present.

I inspected its properties:

```bash
file check
```

**Output:**

```text
check: setuid ELF 32-bit LSB executable,
Intel 80386, version 1 (SYSV),
dynamically linked,
interpreter /lib/ld-linux.so.2,
not stripped
```

### Initial observations

- ELF executable.
- 32-bit Intel architecture.
- Dynamically linked.
- Not stripped.
- SUID enabled.

The SUID property suggested that the executable could operate with privileges belonging to its owner.

This made the binary a good candidate for dynamic analysis.

## 02 / Dynamic Analysis with Ltrace

Instead of immediately disassembling the executable, I started with `ltrace`.

```bash
ltrace ./check
```

The program prompted:

```text
password:
```

After providing an incorrect input, I observed:

```c
strcmp("\nPi", "sex") = -1
```

### Understanding strcmp()

The program was calling:

```c
strcmp(str1, str2);
```

`strcmp()` compares two null-terminated strings.

| Return value | Meaning |
|---|---|
| `0` | Strings are identical |
| Negative | First string is lexicographically smaller |
| Positive | First string is lexicographically greater |

The second argument exposed the expected password: `sex`.

This was the key discovery from the initial dynamic analysis.

## 03 / Confirming the Authentication Mechanism

I executed the program again through `ltrace` and supplied the discovered password.

```bash
ltrace ./check
```

Input:

```text
sex
```

Relevant output:

```c
getchar(...) = 115
getchar(...) = 101
getchar(...) = 120

strcmp("sex", "sex") = 0
```

The program was reading input character by character using `getchar()`.

The returned decimal values represented ASCII characters:

| Decimal | ASCII |
|---|---|
| 115 | s |
| 101 | e |
| 120 | x |

The comparison returned `0`, confirming successful authentication.

## 04 / Investigating Privilege Handling

The trace revealed additional function calls:

```c
geteuid() = 12001
geteuid() = 12001
setreuid(12001, 12001) = 0
system("/bin/sh")
```

These functions were particularly important.

- `geteuid()` retrieves the effective user ID.
- `setreuid()` changes the real and effective user IDs.
- `system()` executes a shell command through a command interpreter.

The program attempted to change its user identity and launch `/bin/sh`.

However, the traced execution did not provide the expected elevated privileges.

## 05 / Understanding the SUID Mechanism

I inspected the executable's permissions:

```bash
ls -la
```

Relevant output:

```text
-r-sr-x--- 1 leviathan2 leviathan1 15080 ... check
```

### Permission analysis

| Property | Value |
|---|---|
| Owner | leviathan2 |
| Group | leviathan1 |
| Owner permissions | Read, Write, Execute + SUID |
| Group permissions | Read, Execute |
| Others | No permissions |

The important detail was:

```text
-r-sr-x---
```

The `s` in the owner's execute position indicates the SUID bit.

When executed normally, the binary runs with the effective UID of its owner, `leviathan2`.

### Why did Ltrace prevent privilege elevation?

Linux suppresses SUID privilege elevation when a program is executed under tracing mechanisms such as `ptrace`.

Since `ltrace` relies on tracing, the executable did not receive its expected elevated effective UID during the traced execution.

This explained why the shell initially remained under `leviathan1`.

## 06 / Executing the Binary Normally

After identifying the password and understanding the SUID behavior, I exited the traced shell.

```bash
exit
```

Then executed the binary without `ltrace`:

```bash
./check
```

Entered the password:

```text
sex
```

The program successfully launched a shell.

## 07 / Verifying Privilege Escalation

Inside the newly spawned shell, I checked the current identity.

```bash
whoami
```

Output:

```text
leviathan1
```

At first, this appeared confusing.

I then checked the complete user identity:

```bash
id
```

The output showed:

```text
uid=12001(leviathan1) gid=12001(leviathan1) groups=12001(leviathan1)
```

The shell had dropped its elevated privileges.

This is an important distinction: spawning a shell from a SUID program does not guarantee that the shell will retain the elevated effective UID.

## 08 / Understanding the Shell Privilege Drop

The shell launched through `system("/bin/sh")` did not preserve the expected effective privileges.

Some shells voluntarily drop elevated privileges when real and effective user IDs differ, as a security measure.

Therefore, the successful password comparison and SUID execution alone were not sufficient to guarantee an elevated shell.

The observed result demonstrated why privilege verification is essential.

## 09 / Key Concepts Learned

| Concept | What I learned |
|---|---|
| ELF | Identifying executable format and architecture |
| `ltrace` | Observing dynamically linked library calls |
| `getchar()` | Understanding character-by-character input |
| `strcmp()` | Discovering string comparison logic |
| ASCII | Interpreting decimal character values |
| SUID | Understanding executable privilege inheritance |
| Effective UID | Understanding process privilege identity |
| `ptrace` | Understanding why tracing suppresses SUID elevation |
| `system()` | Understanding shell command execution |
| Privilege dropping | Understanding shell security behavior |

## 10 / Tools Used

- `ltrace`
- `file`
- `ls`
- Linux Shell
- `getchar()`, `strcmp()`, `geteuid()`, `setreuid()`, `system()`

## Conclusion

This challenge introduced dynamic binary analysis and demonstrated how a seemingly simple password-protected executable can expose sensitive authentication logic through library-call tracing.

More importantly, it demonstrated the interaction between SUID permissions, effective user identities, tracing restrictions, and shell privilege handling.

The key takeaway was that identifying a password is only one part of reverse engineering. Understanding the complete execution flow and verifying the resulting privileges are equally important.

**Leviathan 1 → 2 completed.**

---

<p align="center">
  <strong>ANALYZE THE CODE. TRACE THE EXECUTION. UNDERSTAND THE PRIVILEGES.</strong>
  <br/>
  <sub>OverTheWire · Leviathan Wargame</sub>
</p>
