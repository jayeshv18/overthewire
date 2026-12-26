# Leviathan 0 → 1

<p align="center">
  <strong>FILESYSTEM ENUMERATION · LINUX PERMISSIONS · INFORMATION DISCOVERY</strong>
</p>

---

## Objective

Discover the password for `leviathan1` by investigating the files and directories accessible to `leviathan0`.

## 01. Initial Enumeration

Started by navigating to the home directory and listing all files, including hidden entries.

```bash
cd
ls -la
```

**Observation:**

An unusual hidden directory named `.backup` was discovered.

```text
drwxr-x--- 2 leviathan1 leviathan0 4096 .backup
```

### Permission Analysis

| Property | Value |
|---|---|
| Owner | leviathan1 |
| Group | leviathan0 |
| Permissions | 750 |
| Directory | `.backup` |

Although the directory belongs to `leviathan1`, the current user belongs to the group `leviathan0`.

Therefore, group permissions allow directory traversal and listing.

## 02. Directory Investigation

Inspected the contents of `.backup`.

```bash
ls -la .backup
```

**Discovery:**

```text
-rw-r----- 1 leviathan1 leviathan0 133259 bookmarks.html
```

A file named `bookmarks.html` was discovered.

The file was relatively large (approximately 133 KB), making manual inspection inefficient.

## 03. Targeted Information Extraction

Instead of manually reading the entire HTML document, used `grep` to search for references containing `levi`.

```bash
grep "levi" ./.backup/bookmarks.html
```

**Interesting discovery:**

The output revealed an HTML bookmark containing a reference to the password for `leviathan1`.

This exposed the information required to progress to the next level.

## 04. Key Concepts

| Concept | Explanation |
|---|---|
| Hidden directories | Files and directories beginning with `.` |
| `ls -la` | Displays hidden files and permission information |
| Linux permissions | Owner, group and other access controls |
| Group permissions | Access granted through group membership |
| `grep` | Searches text for matching patterns |
| Targeted enumeration | Searching large files efficiently instead of manually inspecting them |

## 05. Tools Used

- Linux Terminal
- `ls`
- `grep`
- `cd`

## 06. Conclusion

The challenge demonstrated the importance of filesystem enumeration and Linux permission analysis.

A seemingly ordinary hidden directory contained a large HTML file with useful information. By understanding group permissions and using targeted text searching, the required information was discovered without needing to inspect the entire file manually.

**Level 0 → 1 completed.**

---

<p align="center">
  <sub>OverTheWire · Leviathan Wargame · Systems Security</sub>
</p>
