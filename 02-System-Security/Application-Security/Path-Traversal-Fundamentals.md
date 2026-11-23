---
title: Path Traversal Fundamentals
aliases:
  - Directory Traversal
  - Path Traversal Root Cause and Fix
tags:
  - application-security
  - path-traversal
  - file-access
  - owasp
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Path Traversal Fundamentals

> [!info]+ Key idea
>
> Path traversal (also called directory traversal) happens when an application builds a filesystem path from untrusted input and the input contains `../` sequences that escape the intended directory. The fix is to resolve the path to a canonical form and prove it stays inside the allowed base directory, or better, to map input to an allowlisted set of filenames.

## What path traversal is

Applications often accept a filename from a user: "download this report", "show my avatar", "load this template". If the application joins that name to a base directory without checking where the result actually points, an attacker can supply a path like `../../etc/passwd` and read a file outside the base directory.

Path traversal is CWE-22 and appears in OWASP Top 10 A01:2021 Broken Access Control. It affects web servers, file-download endpoints, archive extractors, and any code that opens files based on user input. The impact is usually confidentiality loss (reading secrets such as configuration files, password hashes, or private keys), but it can also be integrity loss when the application writes files, allowing an attacker to place a web shell or overwrite a configuration file.

> [!warning]+ Authorized-lab boundary
>
> All examples are for an authorized lab: a local VM or isolated container with a dummy directory of harmless text files. Use made-up filenames, never real secrets. Take a snapshot first. Never attempt traversal against a system you do not own or have written permission to assess.

> [!note]+ Relationship to other notes
>
> [[Input-Validation]] covers allowlisting as a general technique. [[Security-Misconfiguration]] covers directory listing and web-server settings that worsen the impact. [[Database-Security]] and [[SQL-Injection-Fundamentals]] address a different target (the database). File permission hardening is in Module 2's [[File-Permission-Hardening]].

---

## Level 1: how traversal works

A path tells the operating system where to find a file. Relative paths can include special components:

- `.` means the current directory.
- `..` means the parent directory.

If an application does `open("/var/www/uploads/" + user_filename)` and the user supplies `../../etc/passwd`, the resulting string is:

```text
/var/www/uploads/../../etc/passwd
```

The operating system resolves `uploads/..` to `/var/www`, then the next `..` to `/`, then `etc/passwd`, yielding `/etc/passwd`. The attacker has escaped the intended folder.

Attackers use many encodings to bypass naive filters:

- URL encoding: `%2e%2e%2f` decodes to `../`.
- Double encoding: `%252e%252e%252f` decodes once to `%2e%2e%2f`, then again to `../` if the application decodes twice.
- Absolute paths: supplying `/etc/passwd` outright may work if the application naively joins paths, because in Python `os.path.join(base, "/etc/passwd")` discards the base.
- Backslashes on Windows: `..\..\windows\win.ini`.
- Mixed separators and null bytes in some older systems.

Because of this variety, filtering out the string `../` is unreliable. The robust approach is to resolve and contain.

## Level 2: canonicalisation and containment

Canonicalisation (converting a path to its unique, absolute, normalised form) removes `.` and `..` components and resolves symbolic links. Once you have the canonical path, you can check containment: does it still live under the allowed base directory?

The algorithm is:

1. Define a fixed base directory as an absolute path.
2. Join the user-supplied relative name to it.
3. Resolve the result to a canonical absolute path (following symlinks).
4. Check that the canonical path is equal to the base or lies beneath it.
5. Only then open the file.

```mermaid
flowchart TD
    U["User filename: ../../etc/passwd"] --> J["Join to base directory"]
    J --> R["Resolve to canonical absolute path"]
    R --> C{Is path inside base?}
    C -->|no| D["Reject: 400 or 403"]
    C -->|yes| O["Open the file safely"]
```

The containment check is the security boundary. Without it, step three merely produces a correct path to a file the attacker should not see.

## Level 2: vulnerable and corrected Python

### Vulnerable version

```python
# VULNERABLE LAB EXAMPLE - never deploy
from pathlib import Path

BASE = Path("/lab/uploads").resolve()

def read_file(filename):
    # FLAW: input joined directly; ../ escapes BASE.
    target = BASE / filename
    return target.read_text()
```

Line by line: `BASE` is the expected directory. `BASE / filename` uses path joining, but if `filename` is `../../etc/passwd` the resulting path points outside `BASE`. `read_text()` opens whatever that path resolves to. If `filename` is absolute, pathlib's `/` operator discards `BASE` entirely, an easy mistake to miss.

### Corrected version with containment

```python
# CORRECTED - canonicalise and enforce containment
from pathlib import Path

BASE = Path("/lab/uploads").resolve()

def read_file(filename):
    # Reject absolute paths and anything containing separators.
    if Path(filename).is_absolute() or "/" in filename or "\\" in filename:
        raise ValueError("invalid filename")

    target = (BASE / filename).resolve()       # removes .. and follows symlinks

    # Python 3.9+ : is_relative_to enforces containment.
    if not target.is_relative_to(BASE):
        raise ValueError("path escapes base directory")
    if not target.is_file():
        raise ValueError("not a file")

    return target.read_text()
```

Why this is correct, line by line:

- The first check rejects absolute paths and any separator, so the caller can only provide a single name in a flat directory. This rules out most traversal payloads immediately.
- `(BASE / filename).resolve()` produces the canonical absolute path, collapsing `..` and resolving symlinks. Resolving symlinks matters: a symlink inside the uploads directory pointing to `/etc` would otherwise bypass a purely textual check.
- `is_relative_to(BASE)` is true only if `target` is `BASE` itself or a descendant. `../../etc/passwd` resolves outside and is rejected.
- `is_file()` avoids reading directories or special files.
- Only after all checks does `read_text()` open the file.

> [!warning]+ Time-of-check to time-of-use (TOCTOU)
>
> Between checking and opening, a symlink could change if an attacker can write into the base directory. Mitigate by keeping the base directory unwritable by untrusted users, or by opening the file with `os.open(..., O_NOFOLLOW)` and validating the open file descriptor. At minimum, ensure the upload directory is not writable by the same account that serves files.

### Stronger design: allowlisted basenames

When the set of legitimate files is known, do not accept arbitrary names at all. Map an identifier to a fixed filename from a dictionary or database:

```python
# CORRECTED - allowlist mapping, no user-controlled path text
ALLOWED_REPORTS = {
    "jan": "report-january.txt",
    "feb": "report-february.txt",
}

def read_report(key):
    name = ALLOWED_REPORTS.get(key)
    if name is None:
        raise ValueError("unknown report")
    return (BASE / name).read_text()
```

Here the attacker can only choose `jan` or `feb`; there is no path text to abuse. This is the simplest and strongest design when it fits the requirement.

### Writing files

The same rules apply to writes. A vulnerable download endpoint that saves files with a user-supplied name can be tricked into overwriting application code:

```python
# VULNERABLE - attacker controls the full destination name
(path := BASE / filename).write_bytes(data)   # filename may contain ../
```

Use the same containment check, or generate a server-side random filename and store the user's original name only as metadata.

## Level 3: attack surface and impact

Vulnerable locations include download endpoints, image/avatar loaders, template or theme switches, archive extraction (`zipfile`, `tarfile`), and log viewers that accept a filename parameter.

Impact:

- Reading configuration files, credentials, private keys, or source code.
- On write paths, placing executable files in web-accessible directories, leading to remote code execution.
- Disclosing operating-system version and layout, aiding further attacks.

Detection includes SAST rules for file APIs fed by request parameters, DAST scanners that inject traversal payloads, and monitoring for file access outside expected directories. Web-server logs containing many `../` sequences are a strong signal (see [[Logging-Security]]).

## Level 4: verifying the fix in the lab

1. Create a lab directory `/lab/uploads` with a harmless file `report-january.txt`, and a separate harmless file `/lab/secret-lab.txt`.
2. Call the vulnerable function with `../secret-lab.txt` and confirm it reads the file outside the base.
3. Call the corrected function with the same input and confirm it raises `ValueError("path escapes base directory")`.
4. Try encoded variants such as `%2e%2e%2fsecret-lab.txt` and absolute paths; all must be rejected.
5. Create a symlink inside the base pointing to `/lab` and confirm the containment check rejects traversal through it.
6. Confirm the allowlist version rejects any key not in `ALLOWED_REPORTS`.

## Common errors and troubleshooting

- Checking the string instead of the resolved path. Searching for the substring `..` misses encoded forms, absolute paths, and symlinks. Always resolve first, then check containment.
- Forgetting that `os.path.join(base, absolute)` discards the base. If the user can supply a leading slash, the join produces the absolute path unchanged. Reject absolute input before joining, or use the containment check so the mistake is caught.
- Resolving too late. Checking containment on the unresolved string and then calling `open()` later leaves a gap; resolve and validate immediately before opening.
- Serving files from a writable directory. If users can upload into the same directory you serve from, they may create a symlink or replace a file between check and use. Keep read and write areas separate and apply least privilege ([[File-Permission-Hardening]]).
- Confusing URL decoding. If the framework decodes the path parameter before your code runs, test with a single-encoded payload; if a proxy decodes again, double-encoded input may reach you. Decode once in a known place and validate the decoded value.

## Level 5: advanced considerations

- Windows path semantics. Backslashes, drive letters (`C:`), UNC paths (`\\server\share`), and reserved device names require platform-aware validation. Use `pathlib` with the target OS semantics and test on Windows if the app runs there.
- Archive extraction. Python's `tarfile` and `zipfile` can write members with `../` in their names (Zip Slip). Validate each member path with the same containment check before extraction, and refuse absolute paths and links.
- URL decoding order. Web frameworks may decode the URL before your code sees the parameter, but proxies may decode differently. Decode once, in a known place, and validate the decoded value.
- Virtual directories and chroot-like isolation. Running the application in a container with a minimal filesystem limits what a traversal can reach. It is defence in depth, not a fix for the flaw.
- Permission boundaries. Even with correct code, the application account should not be able to read sensitive files anywhere on the host ([[File-Permission-Hardening]]). Least privilege reduces the value of a successful traversal.
- Testing. Add regression tests with a corpus of traversal payloads for every file-handling endpoint and run them in CI ([[Security-Testing-Automation]]).

---

## References

- [Path Traversal Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Path_Cheat_Sheet.html) — OWASP Cheat Sheet Series. Accessed 2026-11-23.
- [OWASP Top 10: A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP, 2021. Accessed 2026-11-23.
- [CWE-22: Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) — MITRE, current version. Accessed 2026-11-23.
- [Python documentation: pathlib — Path.is_relative_to](https://docs.python.org/3/library/pathlib.html#pathlib.PurePath.is_relative_to) — Python Software Foundation, current version. Accessed 2026-11-23.
- [WSTG: Testing for Path Traversal](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Path_Traversal/) — OWASP Web Security Testing Guide, current version. Accessed 2026-11-23.
- [Snyk: Zip Slip vulnerability research](https://snyk.io/research/zip-slip-vulnerability) — Snyk, 2018. Accessed 2026-11-23.
