# LEVIATHAN

<p align="center">
  <strong>UNDERSTANDING SYSTEMS. EXPLOITING WEAKNESSES. LEARNING BY DOING.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux-black?style=flat-square&logo=linux" />
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Focus-Systems%20%26%20Reverse%20Engineering-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange?style=flat-square" />
</p>

---

## 01 / OVERVIEW

A personal documentation repository for solving the **[OverTheWire — Leviathan](https://overthewire.org/wargames/leviathan/)** wargame.

Leviathan is a Linux-based security challenge that explores filesystem enumeration, binary analysis, program behavior, and privilege-related weaknesses.

This repository serves as my technical notebook: documenting discoveries, methodologies, tools, mistakes, and the underlying concepts encountered throughout the challenges.

The objective isn't just to complete levels. It's to understand what's happening underneath.

## 02 / AREAS OF EXPLORATION

- **Linux Internals** — Users, groups, permissions, processes and privilege management.
- **Reverse Engineering** — Understanding executable behavior and program logic.
- **Binary Analysis** — ELF structure, symbols, strings and disassembly.
- **Dynamic Analysis** — Observing runtime behavior and library interactions.
- **Privilege Escalation** — SUID binaries and Linux security mechanisms.
- **Systems Security** — Understanding how operating-system mechanisms affect security.

## 03 / TOOLKIT

| Tool | Application |
|---|---|
| Linux CLI | Enumeration and system interaction |
| `file` | Binary identification |
| `strings` | Printable string extraction |
| `ltrace` | Library call tracing |
| `strace` | System call tracing |
| `GDB` | Debugging and runtime inspection |
| `objdump` | Disassembly |
| `readelf` | ELF inspection |

## 04 / PROGRESS

| Challenge | Documentation | Status |
|---|---|---|
| Leviathan 0 → 1 | [Walkthrough](./level00/) | Pending |
| Leviathan 1 → 2 | [Walkthrough](./level01/) | Completed |
| Leviathan 2 → 3 | [Walkthrough](./level02/) | Pending |
| Leviathan 3 → 4 | [Walkthrough](./level03/) | Pending |
| Leviathan 4 → 5 | [Walkthrough](./level04/) | Pending |
| Leviathan 5 → 6 | [Walkthrough](./level05/) | Pending |
| Leviathan 6 → 7 | [Walkthrough](./level06/) | Pending |

## 05 / REPOSITORY STRUCTURE

```text
leviathan/
│
├── README.md
│
├── level00/
│   └── README.md
│
├── level01/
│   ├── README.md
│   └── screenshots/
│
├── level02/
│   └── README.md
│
├── level03/
│   └── README.md
│
├── ...
│
└── notes/
    ├── linux-internals.md
    ├── reverse-engineering.md
    ├── elf-analysis.md
    └── useful-commands.md
```

## 06 / DOCUMENTATION APPROACH

Each level has its own documentation containing:

- Initial enumeration and observations.
- Investigation methodology.
- Commands and tools used.
- Technical explanation of discovered behavior.
- Exploitation methodology.
- Lessons learned and additional research.

The goal is to document the reasoning, not merely the final answer.

## 07 / OBJECTIVE

Build practical knowledge in Linux security, systems programming, reverse engineering, and low-level computer security through hands-on experimentation.

Every challenge is an opportunity to understand the interaction between software, operating systems, and security boundaries.

---

<p align="center">
  <strong>THINK LOW-LEVEL. ANALYZE DEEPLY. BREAK THINGS TO UNDERSTAND THEM.</strong>
  <br/>
  <sub>Learning systems security, one binary at a time.</sub>
</p>
