---
title: Process Inventory with Python
aliases:
  - Process Inventory Python
tags:
  - operating-system-security
  - process-security
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Inventory with Python

> [!info]+ Key idea
>
> A process inventory is a repeatable snapshot of what is running, who owns it, and where it came from. Python can build that inventory from `/proc` on Linux or from Windows APIs through `psutil`, then export it for comparison over time.

## Introduction

Manual inspection with `ps` or `Get-Process` answers a question once. A script answers it the same way every time, on many machines, and stores the result for comparison. That repeatability is what turns inspection into monitoring.

Python is a good choice because it is available on both Linux and Windows and because the `psutil` library provides a cross-platform interface to process data. For deeper Linux inspection, Python can also read `/proc` files directly. This note explains both approaches, provides complete scripts, and describes how to interpret the output.

All scripts here are read-only. Run them in an isolated lab first. Related notes cover [[Linux-proc-Process]], [[Process-Inventory-Python]] style analysis in [[Suspicious-Process-Python]], and [[Process-Tree-Python]].

## Prerequisites and Setup

Python 3.11 or later is assumed. Install `psutil` in a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install psutil==5.9.8
```

`python3 -m venv` creates a virtual environment. `source` activates it on Linux; on Windows use `.venv\Scripts\Activate.ps1`. `pip install` adds the library at a pinned version. The expected output is an installation message. Use a pinned version in real deployments so results are reproducible.

Verify the installation:

```bash
python3 -c "import psutil; print(psutil.__version__)"
```

The expected output is the version number. If the import fails, the environment is not active or the package was not installed.

## Inventory from proc

This Linux script reads `/proc` directly. It collects identifier, parent, name, user, state, executable link, and command line. It does not need `psutil`.

```python
#!/usr/bin/env python3
"""Read a process inventory from the Linux proc filesystem."""

import os
from pathlib import Path

PROC = Path("/proc")


def read_field(status_text: str, key: str) -> str:
    for line in status_text.splitlines():
        if line.startswith(key + ":"):
            return line.split(":", 1)[1].strip()
    return ""


def inventory():
    rows = []
    for entry in PROC.iterdir():
        if not entry.name.isdigit():
            continue
        try:
            status = (entry / "status").read_text(encoding="utf-8", errors="replace")
            cmdline = (entry / "cmdline").read_bytes().replace(b"\x00", b" ").decode(
                "utf-8", errors="replace"
            ).strip()
            exe = os.readlink(entry / "exe")
        except (OSError, PermissionError):
            continue
        rows.append({
            "pid": int(entry.name),
            "ppid": read_field(status, "PPid"),
            "name": read_field(status, "Name"),
            "state": read_field(status, "State"),
            "uid": read_field(status, "Uid"),
            "exe": exe,
            "cmdline": cmdline,
        })
    return sorted(rows, key=lambda r: r["pid"])


if __name__ == "__main__":
    for row in inventory():
        print(
            f"{row['pid']:>6} {row['ppid']:>6} {row['state']:<2} "
            f"{row['name']:<20} {row['exe']}"
        )
```

Explanation of the code:

- `PROC.iterdir()` walks entries in `/proc`. Only numeric directory names are processes.
- `read_field` scans the status text for a labeled line and returns the value after the colon.
- `read_bytes` reads the command line with null separators, which are replaced with spaces.
- `os.readlink` resolves the `exe` symbolic link. This is the kernel-backed executable path.
- The `try` block skips processes the script cannot read. This is normal for other users' processes on a hardened system.
- The final loop prints an aligned table. The expected output is one line per readable process with identifier, parent, state, name, and executable path.

Common errors include an empty `exe` link for kernel threads, permission warnings, and very long command lines that disturb alignment. The script handles these by skipping unreadable entries and using simple formatting.

## Cross-Platform Inventory with psutil

`psutil` hides platform differences. This script works on Linux and Windows.

```python
#!/usr/bin/env python3
"""Cross-platform process inventory using psutil."""

import psutil
import csv
import sys


def collect():
    rows = []
    for p in psutil.process_iter(
        attrs=["pid", "ppid", "name", "username", "status", "create_time"]
    ):
        try:
            info = p.info
            rows.append({
                "pid": info["pid"],
                "ppid": info["ppid"],
                "name": info["name"],
                "user": info["username"],
                "state": info["status"],
                "started": int(info["create_time"]),
                "exe": p.exe(),
                "cmdline": " ".join(p.cmdline()),
            })
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue
    return rows


if __name__ == "__main__":
    rows = collect()
    if len(sys.argv) > 1:
        with open(sys.argv[1], "w", newline="", encoding="utf-8") as fh:
            writer = csv.DictWriter(fh, fieldnames=list(rows[0].keys()))
            writer.writeheader()
            writer.writerows(rows)
        print(f"wrote {len(rows)} rows to {sys.argv[1]}")
    else:
        for r in rows:
            print(f"{r['pid']:>6} {r['user']:<16} {r['name']:<20} {r['exe']}")
```

Explanation of the code:

- `process_iter` asks `psutil` to fetch a set of attributes for every process in one pass, which is faster than querying each attribute separately.
- `p.exe()` and `p.cmdline()` are separate calls because they need more permissions and can fail.
- `NoSuchProcess` handles a process that exited during collection. `AccessDenied` handles a process the user may not inspect.
- `create_time` is a timestamp in seconds. Convert it with `datetime.fromtimestamp` when needed. Pair it with the identifier to handle reuse.
- If a file path is supplied as an argument, the script writes CSV. Otherwise it prints a table. The expected output is a line per process or a confirmation message with a row count.

Privileges matter. On Windows, a standard user cannot read `exe` or `cmdline` for some processes. Run from an elevated prompt in a lab if full data is needed, and document that choice. On Linux, `hidepid` may hide other users' processes entirely.

## Comparing Inventories

A single inventory is useful; two inventories over time are more useful. Save a baseline on a clean system, then compare later snapshots.

```python
#!/usr/bin/env python3
"""Compare two CSV inventories and report new executable paths."""

import csv


def load(path):
    with open(path, newline="", encoding="utf-8") as fh:
        return list(csv.DictReader(fh))


old = load("baseline.csv")
new = load("current.csv")
old_paths = {r["exe"] for r in old if r["exe"]}
for row in new:
    if row["exe"] and row["exe"] not in old_paths:
        print("NEW", row["pid"], row["name"], row["exe"])
```

The script loads two CSV files into lists, builds a set of executable paths from the baseline, and prints any current path not present before. The expected output is zero or more lines beginning with `NEW`. An empty result means no new paths appeared. A new path deserves investigation, especially if it is in a user-writable directory.

This comparison is intentionally simple. A production version should compare hashes rather than paths, because a path can be reused with different content. See [[Process-Masquerading]].

## Security Uses

Baseline drift. A new executable path on a server may indicate an unauthorised tool.

Unexpected users. A process running as an account that does not normally use that machine is a signal.

Sandbox verification. Check `NoNewPrivs` and seccomp fields from `/proc` when auditing hardened services. Extend the first script to read those fields.

Orphan detection. Processes whose parent identifier does not appear in the inventory may have been reparented or started by a process that exited. See [[Process-Tree-Python]].

## Common Mistakes and Misconceptions

A snapshot misses short-lived processes. Use event logs when history matters.

`psutil` may report an empty executable path for protected or kernel processes. An empty value is not necessarily suspicious.

Comparing paths alone can miss a replaced binary with the same name. Compare hashes where possible.

## Additional Lab Exercise

In an isolated Linux virtual machine, run the `/proc` inventory script and confirm the row count matches a rough `ps -e` count. Export a baseline with the `psutil` script, start a harmless new program, export a current inventory, and run the comparison script. Confirm that the new executable appears. Remove test files afterwards.

## Limitations

Python scripts run with the privileges of the user who starts them. They cannot see everything on a hardened system without elevation. They also take time; a large inventory may span seconds during which processes change. Record the collection time.

For continuous monitoring, use an endpoint agent rather than a periodic script. See [[EDR-Telemetry]] and [[Process-Monitoring-Architecture]].

## Historical Background

System administrators originally built inventories with shell one-liners that parsed `ps` output. Those commands were quick but fragile: column widths changed between systems, and locale settings altered the text. Python scripts replaced them because structured data and explicit error handling made results reproducible.

The `/proc` filesystem made Linux inventory straightforward because each process has a directory of files. Windows required API access through WMI or the native process APIs. The `psutil` library emerged to hide these differences and is now the standard choice for cross-platform process inspection in Python.

Security teams adopted inventory scripts for baseline work. A clean inventory captured before an incident provides the comparison point that makes later anomalies visible. This practice predates modern endpoint agents but remains useful in environments where agents are not permitted.

## Extending the Inventory

The examples collect a useful core set of fields. Several extensions are worth considering.

Hashes. Compute a SHA256 of the executable file. This detects a replaced binary with the same path. Guard against files that disappear during hashing.

Network connections. Use `psutil.net_connections()` and map each connection to a process identifier. This reveals unexpected listeners. It requires privilege on many systems.

Open files. Use `p.open_files()` to list files held by a process. Access is often restricted.

Environment. On Linux, read `/proc/<pid>/environ` for your own processes. Treat this as sensitive data.

Sandbox flags. Read `NoNewPrivs` and `Seccomp` from `/proc/<pid>/status` to assess hardening.

Each extension adds data but also adds collection time and permission requirements. Add only fields that answer a question you actually have.

## Data Handling

Inventory files contain user names, paths, and command lines. Store them with appropriate access controls and delete them when the retention period ends. Do not place them in a shared directory accessible to all users.

Use a consistent schema so that comparisons remain valid across versions. When a field is added, record the schema version in the file. A comparison script should reject files with incompatible schemas rather than producing misleading results.

## Common Mistakes and Misconceptions Revisited

A process that disappears during collection is normal. The scripts skip it rather than failing. A high rate of skipped processes may indicate that the collection takes too long or that permissions are wrong.

`psutil` caches some information for a short period. Two calls close together may return the same snapshot. This is usually helpful, but it means the inventory is not a single instant.

CSV output preserves empty fields. An empty executable path is not the same as a missing process; it often reflects a protected process or kernel thread.

## Additional Lab Exercises

In an isolated Linux virtual machine, complete these exercises. First, extend the `/proc` script to include the `NoNewPrivs` field and confirm it appears in output. Second, run the `psutil` script with a CSV argument and verify the file contents. Third, create a baseline, start a harmless program, and run the comparison script. Fourth, compute a hash of one executable and add it to the inventory. Restore the original scripts afterwards.

## Defensive Checklist

- Pin library versions for reproducible results.
- Record collection time with every inventory.
- Store files with restricted permissions.
- Compare hashes as well as paths where possible.
- Handle permission failures explicitly.
- Use inventories for baselines, not as a replacement for continuous telemetry.

## Comparison of Collection Approaches

The direct `/proc` approach gives the most detail on Linux and depends on no third-party library. It is tied to one platform and must be updated when kernel interfaces change.

The `psutil` approach is portable and stable, with a maintained API across platforms. It hides some detail, such as capability masks and namespace links, which must be read from `/proc` separately.

Shell commands such as `ps` are the quickest for ad hoc checks but are hard to parse reliably. A script with structured output is better for repeatable work.

A good solution often combines approaches: use `psutil` for the core inventory and read `/proc` directly for Linux-specific security fields. Document which source supplied each field so that later comparisons remain valid.

## Presenting Results

An inventory report should state when it was collected, on which host, by which account, and with which tool version. Without those details, a reader cannot judge completeness.

Group rows by user when the question concerns accountability. Group by executable path when the question concerns software inventory. Sort by start time when the question concerns recent activity.

Highlight differences from a baseline rather than printing every row. A report that lists thousands of unchanged processes hides the few that matter.

## Further Reading Path

After mastering these scripts, explore process tree construction in [[Process-Tree-Python]] and rule-based scoring in [[Suspicious-Process-Python]]. Those notes reuse the same data model and show how an inventory becomes the input to deeper analysis. The three notes together form a small but complete Python toolkit for process investigation. Before extending the scripts, decide which question you are trying to answer; adding fields without a question produces data that nobody interprets. Each new field should have a named consumer, whether that is a report, a comparison, or an alert.

## Closing Perspective

A process inventory is a small tool with a long life. The same script that documents a clean system today becomes the comparison point for an incident months later. That value depends on consistency: the same fields, the same format, and a record of how the data was collected. Treat the inventory as a dataset, not a one-off command.

## Key Takeaways

Structured collection beats parsing human-readable command output. A script returns the same fields every time.

Kernel-backed sources such as `/proc/<pid>/exe` are more trustworthy than labels a process can change.

Compare inventories over time, and record the context of each snapshot.

## Practice Questions

1. Why is `os.readlink` on the `exe` entry more reliable than a process name?
2. Which exceptions should a process inventory handle, and why?
3. Why should a baseline comparison use hashes as well as paths?
4. What information must be recorded alongside an inventory for it to be useful later?

Answer these from the note before moving on.

## Final Note on Scope

All scripts in this note are read-only. Run them first in a virtual machine with a known process set so you can verify the output. Avoid collecting secrets from command lines and environment variables unless the investigation requires it and policy permits it. Compare the script's output with `ps -e` on Linux or `Get-Process` on Windows to confirm that the row count is plausible; a large difference usually indicates a permission problem rather than a bug in the code.

## Summary

A process inventory script collects identity, parent, state, executable path, and command line in a repeatable way. The direct `/proc` version works on Linux; the `psutil` version works on both major platforms. Export to CSV, compare against a baseline, and investigate new paths or users. Remember that snapshots miss short-lived processes and that paths alone cannot detect a replaced binary.

## References

- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [psutil documentation](https://psutil.readthedocs.io/en/latest/) — psutil project. Accessed 2026-11-25.
- [Python documentation: pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-25.
- [Python documentation: csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-ciminstance) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
