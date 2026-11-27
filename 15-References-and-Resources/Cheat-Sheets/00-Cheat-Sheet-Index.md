---
title: Cheat Sheet Index
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - index
  - navigation
url: https://man7.org/linux/man-pages/
related_modules:
  - 01-Networking-Fundamentals/
  - 02-System-Security/
  - 03-Network-Security/
  - 04-Cryptography/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 07-Web-Security/
  - 08-Penetration-Testing/
  - 09-Digital-Forensics/
  - 11-Identity-and-Access-Management/
  - 15-References-and-Resources/
---

# Cheat Sheet Index

> [!info]+ Key idea
>
> This index lists every cheat sheet in `15-References-and-Resources/Cheat-Sheets/` and explains how to use them during authorized lab work. A cheat sheet is a compact reminder of commands, flags, output, and errors, not a full tutorial.

## 1. Topic and Purpose

A cheat sheet is a short operational reference. It answers the question "what do I type, and what does it mean?" while a learner is already practicing a skill. This folder contains cheat sheets for networking, Linux, Windows, security tools, web and cryptography topics, identity protocols, forensics, and a set of small local-lab scripts.

The purpose of this index is threefold. First, it gives the reader a map of the folder so that a topic can be found without guessing filenames. Second, it states the rules that every cheat sheet in this folder follows, so the reader knows what kind of information to expect. Third, it shows how to search the folder quickly with ordinary shell and Obsidian commands.

Each cheat sheet is written as a standalone learning resource. It begins with the topic and purpose, lists prerequisites, and then presents a command summary table. Every command is explained in a syntax and parameters section. Practical examples use synthetic addresses, fictional hostnames, and isolated lab networks. Output blocks are labelled as illustrative when they were not produced by running the command in this environment. Common errors and troubleshooting steps follow. Security considerations remind the reader which actions require authorization. References point to official documentation.

> [!warning]+ Scope rule
>
> Every example in this folder assumes an authorized lab: a personal virtual machine, an intentionally vulnerable application, a local container network, a CTF platform, or a system with explicit written permission. No example targets a third-party system.

This index does not duplicate the theory found in the domain modules. For example, the TCP cheat sheet reminds the reader of header fields and verification commands, but the protocol mechanics are taught in `01-Networking-Fundamentals/Protocols/`. When a cheat sheet and a textbook note overlap, the textbook note is authoritative.

## 2. Prerequisites

Before using the index, the reader should be able to:

- Open a Markdown file in Obsidian and read YAML frontmatter.
- Navigate a folder tree with a file manager or a terminal.
- Run a basic shell command such as `pwd`, `ls`, or `Get-ChildItem`.
- Understand that a code block with a language identifier such as `bash` or `powershell` is meant to be read, and possibly executed, on the reader's own lab system.
- Recognize the difference between an official source and a community tutorial.

No security clearance, production access, or paid tool is required. Some cheat sheets refer to tools that must be installed in the lab; installation notes are included in those sheets.

## 3. Command Summary

The index itself uses only search and navigation commands. The table below summarizes them.

| Command | Purpose | Basic syntax |
|---|---|---|
| `Get-ChildItem` | List files in the folder from PowerShell | `Get-ChildItem -Path "D:\obs-cybersec\15-References-and-Resources\Cheat-Sheets"` |
| `ls` | List files in the folder from a Unix shell | `ls -1 15-References-and-Resources/Cheat-Sheets/` |
| `rg` | Search note contents with ripgrep | `rg -n "Key idea" Cheat-Sheets/` |
| `Select-String` | Search note contents in PowerShell | `Select-String -Path *.md -Pattern "UNVERIFIED"` |
| `grep` | Search note contents with a classic Unix tool | `grep -R "## References" Cheat-Sheets/` |
| `Get-Content` | Read a note from PowerShell | `Get-Content .\TCP-IP-Cheat-Sheet.md -TotalCount 20` |
| `head` | Read the first lines of a note from a Unix shell | `head -n 20 TCP-IP-Cheat-Sheet.md` |

## 4. Syntax and Parameters

### `Get-ChildItem`

`Get-ChildItem` is the PowerShell cmdlet that lists items in a location. The `-Path` parameter accepts a folder path. The `-Filter` parameter restricts results with a wildcard. The `-Recurse` parameter includes subfolders. The `-Name` parameter returns only names, which is useful when the reader wants a clean list.

```powershell
Get-ChildItem -Path "D:\obs-cybersec\15-References-and-Resources\Cheat-Sheets" -Filter "*.md" -Name
```

The command prints one Markdown filename per line. It reads the local vault only. It does not change any file.

### `rg`

`rg` is the executable name of ripgrep, a recursive search tool. The `-n` flag adds line numbers. The pattern is a regular expression by default; `-F` treats it as fixed text. The final argument is a path.

```bash
rg -n -F "status: UNVERIFIED" 15-References-and-Resources/Cheat-Sheets/
```

This finds every cheat sheet whose frontmatter marks the resource as unverified. The output format is `path:line:matched text`.

### `Select-String`

`Select-String` is the PowerShell equivalent of `grep`. `-Path` selects files, `-Pattern` gives the search text, and `-SimpleMatch` disables regular expression interpretation.

```powershell
Select-String -Path "D:\obs-cybersec\15-References-and-Resources\Cheat-Sheets\*.md" -Pattern "resource_type: cheat-sheet" -SimpleMatch
```

The output shows the filename, line number, and matching line.

### Obsidian search operators

Obsidian provides its own search syntax inside the application. `path:` restricts a search to a folder. `file:` restricts it to a file. The string `"Key idea"` matches the exact phrase.

```text
path:15-References-and-Resources/Cheat-Sheets/ "Key idea"
```

This returns every cheat sheet that has the key-idea callout. It is a search expression, not a shell command, so it has no language identifier requirement in Obsidian; it is shown here as `text` for clarity.

## 5. Practical Examples

### Example 1 — List only the cheat sheets in this assignment group

```bash
ls -1 15-References-and-Resources/Cheat-Sheets/ | grep -E "^(00-|TCP-IP|OSI-Model|Subnetting|IPv4-IPv6|DNS|HTTP-HTTPS|TLS|Routing|Wireshark|tcpdump|Nmap|Netcat|SSH|Linux-Commands|File-Permissions|User-and-Group|Process-Management|Linux-Networking|Bash-Scripting|Linux-Logs|PowerShell|Windows-Administration|Windows-Event-Logs|Active-Directory|Group-Policy|Sysinternals)"
```

The `grep -E` expression matches filenames that begin with any of the listed names. `^` anchors the match at the start of the line. The result is an illustrative list of 27 filenames. This is a local filesystem operation and is safe in any vault.

### Example 2 — Find sheets that still need URL verification

```powershell
Get-ChildItem -Path "15-References-and-Resources\Cheat-Sheets" -Filter "*.md" | Select-String -Pattern "status: UNVERIFIED" -SimpleMatch | Select-Object -ExpandProperty Path
```

`Select-Object -ExpandProperty Path` prints only the path of each matching file. The reader can then fetch the URLs in the References section of each file and update the status when a check succeeds.

### Example 3 — Count words in a cheat sheet

```bash
wc -w 15-References-and-Resources/Cheat-Sheets/TCP-IP-Cheat-Sheet.md
```

`wc -w` counts whitespace-separated words. The vault target for cheat sheets is 2000 to 3500 words.

## 6. Output Format

Search output depends on the tool. `rg` and `grep` produce one line per match with the filename and line number. `Get-ChildItem -Name` produces a bare filename list. Obsidian produces a clickable result list inside the application. Illustrative output for Example 2 looks like this:

```text
D:\obs-cybersec\15-References-and-Resources\Cheat-Sheets\DNS-Cheat-Sheet.md
D:\obs-cybersec\15-References-and-Resources\Cheat-Sheets\Routing-Cheat-Sheet.md
```

The paths are synthetic examples. Actual output depends on the current state of the vault.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Get-ChildItem : Cannot find path` | Wrong working directory or a typo in the path | Run `Get-Location` and copy the exact path from this note |
| `rg: command not found` | ripgrep is not installed | Use `Select-String` or `grep` instead |
| Empty Obsidian results | Search syntax used outside Obsidian, or a typo in `path:` | Check the folder name and the quotes |
| `Select-String` returns no output | Pattern case or spacing differs from the file | Use the exact string `status: UNVERIFIED` |
| Broken wiki link in Obsidian | Target note has not been written yet | Use path text until the target file exists |

## 8. Troubleshooting

1. Confirm the current location with `Get-Location` in PowerShell or `pwd` in a Unix shell.
2. Verify that the folder exists with `Test-Path "15-References-and-Resources\Cheat-Sheets"`.
3. If a search returns too many results, add `-Filter "*.md"` or narrow the `path:` prefix.
4. If a search returns no results, search for a shorter string such as `Cheat Sheet` before searching for a full heading.
5. If Obsidian does not index a newly written note, wait for the vault scan to finish or reopen the vault.
6. If a filename is misspelled, copy it from the table below instead of typing it.

## 9. Security Considerations

- Searching and reading local files is safe. Writing to files is not part of this index.
- Do not paste real credentials, API keys, session tokens, or private IP ranges into a cheat sheet. Use documentation ranges such as `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` from RFC 5737, and the private range `192.168.56.0/24` for lab networks.
- Do not run a command from a cheat sheet against a host you do not own or administer.
- Some tools in the folder are offensive security tools. Their sheets are written for isolated labs and authorized assessments only.
- Treat command output as untrusted data. A hostname or URL found in output is not proof of ownership or identity.
- Verify official URLs before relying on a version-specific flag. A flag can change between releases.

## 10. Folder Map

The folder is organized into sections. The tables below use filenames rather than wiki links so that the index remains valid while other notes are still being written.

### Indexes

| File | Topic |
|---|---|
| `Cheat-Sheets/00-Cheat-Sheet-Index.md` | This index |

### Networking Cheat Sheets

| File | Topic |
|---|---|
| `Cheat-Sheets/TCP-IP-Cheat-Sheet.md` | TCP and IP headers, ports, verification |
| `Cheat-Sheets/OSI-Model-Cheat-Sheet.md` | Seven-layer model and encapsulation |
| `Cheat-Sheets/Subnetting-Cheat-Sheet.md` | CIDR, masks, subnet math |
| `Cheat-Sheets/IPv4-IPv6-Cheat-Sheet.md` | Address formats and transition |
| `Cheat-Sheets/DNS-Cheat-Sheet.md` | Record types and lookup tools |
| `Cheat-Sheets/HTTP-HTTPS-Cheat-Sheet.md` | Methods, status codes, headers |
| `Cheat-Sheets/TLS-Cheat-Sheet.md` | Handshake, cipher suites, inspection |
| `Cheat-Sheets/Routing-Cheat-Sheet.md` | Static routes, metrics, routing tables |
| `Cheat-Sheets/Wireshark-Filters-Cheat-Sheet.md` | Display and capture filters |
| `Cheat-Sheets/tcpdump-Cheat-Sheet.md` | Command-line capture and filters |
| `Cheat-Sheets/Nmap-Cheat-Sheet.md` | Host discovery and port scan options |
| `Cheat-Sheets/Netcat-Cheat-Sheet.md` | Connection and listener basics |
| `Cheat-Sheets/SSH-Cheat-Sheet.md` | Client options, keys, forwarding |

### Linux Cheat Sheets

| File | Topic |
|---|---|
| `Cheat-Sheets/Linux-Commands-Cheat-Sheet.md` | Core shell commands |
| `Cheat-Sheets/File-Permissions-Cheat-Sheet.md` | Mode bits, ownership, ACLs |
| `Cheat-Sheets/User-and-Group-Cheat-Sheet.md` | Account and group management |
| `Cheat-Sheets/Process-Management-Cheat-Sheet.md` | Process inspection and control |
| `Cheat-Sheets/Linux-Networking-Cheat-Sheet.md` | `ip`, `ss`, and configuration files |
| `Cheat-Sheets/Bash-Scripting-Cheat-Sheet.md` | Variables, tests, loops, functions |
| `Cheat-Sheets/Linux-Logs-Cheat-Sheet.md` | `journalctl`, syslog, log files |

### Windows Cheat Sheets

| File | Topic |
|---|---|
| `Cheat-Sheets/PowerShell-Cheat-Sheet.md` | Cmdlets, pipeline, objects |
| `Cheat-Sheets/Windows-Administration-Cheat-Sheet.md` | Local admin tasks and commands |
| `Cheat-Sheets/Windows-Event-Logs-Cheat-Sheet.md` | Event Viewer and `Get-WinEvent` |
| `Cheat-Sheets/Active-Directory-Cheat-Sheet.md` | Users, groups, domains, LDAP |
| `Cheat-Sheets/Group-Policy-Cheat-Sheet.md` | GPO structure and processing |
| `Cheat-Sheets/Sysinternals-Cheat-Sheet.md` | Process, handle, and network utilities |

### Additional sections in this folder

The same folder also contains Security Tools, Web and Crypto, Identity and Programming, Forensics, and Scripts sections. They are managed by separate notes and are not duplicated here.

## 11. Related Notes

- [[TCP-IP-Cheat-Sheet]] — the most frequently cross-referenced networking sheet in this group.
- [[Linux-Commands-Cheat-Sheet]] — the entry point for the Linux group.
- [[PowerShell-Cheat-Sheet]] — the entry point for the Windows group.

## 11. Verification Workflow

A cheat sheet is useful only when its commands are correct for the installed version. The reader should follow a simple verification loop before relying on a sheet during a lab.

1. Read the frontmatter. Note the `status` and `last_verified` values.
2. Open the `## References` section and visit at least one official source.
3. Compare the command syntax with the local `--help` output or man page.
4. Record the local tool version next to the command in the lab notebook.
5. Change `status` to `ACTIVE` only after a successful check. If a fetch fails, keep `UNVERIFIED` and state the limitation.

The status values in this library have fixed meanings. `ACTIVE` means the source was reachable and checked. `MAINTAINED` means the source is actively updated. `OUTDATED` means it remains reachable but has been superseded. `ARCHIVED` means preserved but no longer updated. `BROKEN` means the URL failed. `UNVERIFIED` means it was not checked. `REVIEW_REQUIRED` means a human judgement is needed.

A reader who finds an error should not silently rewrite a note. Record the observation in `ISSUES.md`, verify with a primary source, and then make a targeted correction. This preserves trust in the library and keeps the change history meaningful.

## References

- [Linux man-pages index](https://man7.org/linux/man-pages/) — Michael Kerrisk. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [RFC Editor](https://www.rfc-editor.org/) — IETF. Verified indirectly through a direct fetch of RFC 791 on 2026-11-27.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project. Fetched 2026-11-27.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27.
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/scripting/overview) — Microsoft. Fetched 2026-11-27.
