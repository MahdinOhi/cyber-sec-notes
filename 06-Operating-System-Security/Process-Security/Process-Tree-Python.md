---
title: Process Tree Analysis with Python
aliases:
  - Process Tree Python
tags:
  - operating-system-security
  - process-security
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Tree Analysis with Python

> [!info]+ Key idea
>
> A Python script can turn a flat list of process records into a navigable tree, then flag chains that do not match a baseline. The hard parts are identifier reuse, missing parents, and deciding which chains are genuinely meaningful.

## Introduction

[[Process-Tree-Analysis]] explains how to read a tree. This note shows how to build one. The input may come from `psutil`, from `/proc`, or from exported Sysmon events. The output is an indented tree plus a list of suspicious chains.

Building a tree is easy when identifiers are unique and every parent is present. Real data breaks both assumptions. Identifiers are recycled, parents exit, and events go missing. A useful script handles these cases explicitly instead of crashing or silently attaching a child to the wrong parent.

All code here is read-only analysis. Run it on lab data first. Related notes cover [[Process-Inventory-Python]] and [[Suspicious-Process-Python]].

## Data Model

Each process record needs at least four fields: identifier, parent identifier, name, and start time. Add executable path, command line, and hash when available. Start time is essential because it disambiguates reused identifiers.

```python
from dataclasses import dataclass


@dataclass
class Proc:
    pid: int
    ppid: int
    name: str
    start: int
    exe: str = ""
    cmdline: str = ""
```

`dataclass` generates a simple container with the listed fields. Defaults allow records from limited sources to omit optional data.

## Building the Tree Safely

A naive builder maps each identifier to one record. When an identifier appears twice, the second record overwrites the first, and children may attach to the wrong parent. The solution is to key the map by the pair of identifier and start time, then attach each child to the most recent record with its parent identifier that started before the child.

```python
from collections import defaultdict


def build_tree(rows):
    by_key = {(r.pid, r.start): r for r in rows}
    by_pid = defaultdict(list)
    for r in rows:
        by_pid[r.pid].append(r)
    for candidates in by_pid.values():
        candidates.sort(key=lambda r: r.start)

    children = defaultdict(list)
    orphans = []
    for r in rows:
        parents = [p for p in by_pid.get(r.ppid, []) if p.start <= r.start]
        if parents:
            parent = parents[-1]
            children[(parent.pid, parent.start)].append(r)
        else:
            orphans.append(r)
    return children, orphans
```

Explanation:

- `by_key` allows a record to be found by identifier and start time.
- `by_pid` groups all records that ever used an identifier.
- Candidates are sorted by start time, so the most recent earlier record can be chosen.
- For each record, the script selects the parent with the same identifier whose start time is not after the child's.
- Records with no matching parent go into `orphans` rather than being discarded.

This approach handles reuse and missing parents without guessing. The expected result is a child map and an orphan list.

## Printing the Tree

```python
def print_tree(rows, children, orphans):
    roots = [r for r in rows if r not in orphans
             and all(r not in kids for kids in children.values())]
    for root in roots:
        walk(root, children, 0)
    if orphans:
        print("[orphans]")
        for o in orphans:
            print("  " + o.name)


def walk(node, children, depth):
    label = node.exe or node.name
    print("  " * depth + f"- {label} (pid={node.pid})")
    for child in sorted(children.get((node.pid, node.start), []),
                        key=lambda r: r.start):
        walk(child, children, depth + 1)
```

`roots` are records that are not orphans and do not appear as anyone's child. `walk` prints each node and recurses into its children in start order. The expected output is an indented tree followed by an orphan section.

## Loading Records from psutil

```python
import psutil
from datetime import datetime


def from_psutil():
    rows = []
    for p in psutil.process_iter(attrs=["pid", "ppid", "name", "create_time"]):
        try:
            i = p.info
            rows.append(Proc(
                pid=i["pid"],
                ppid=i["ppid"],
                name=i["name"],
                start=int(i["create_time"]),
                exe=p.exe(),
                cmdline=" ".join(p.cmdline()),
            ))
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue
    return rows
```

`process_iter` collects attributes in one pass. `p.exe()` and `p.cmdline()` may fail for protected processes, so they are inside the try block. `create_time` is converted to an integer so it can be compared reliably. The expected result is a list of `Proc` records.

## Flagging Suspicious Chains

A chain is suspicious when a rare pair or triple of names appears. Build the baseline from clean data and compare.

```python
def find_chains(rows, children, suspicious_pairs):
    hits = []
    for (pid, start), kids in children.items():
        parent = next((r for r in rows
                       if r.pid == pid and r.start == start), None)
        if parent is None:
            continue
        for child in kids:
            pair = (parent.name.lower(), child.name.lower())
            if pair in suspicious_pairs:
                hits.append((parent, child))
    return hits
```

The function checks each parent-child pair against a set of known suspicious pairs. For example, an office application launching a command shell. The expected output is a list of matching pairs. An empty list means no matches.

A more advanced version checks three-step chains by walking two levels deep. It should also compare hashes and command lines, because names alone are weak evidence. See [[Suspicious-Process-Behavior]].

## Full Example

```python
#!/usr/bin/env python3
"""Build and print a process tree from live data."""

import psutil
from collections import defaultdict
from dataclasses import dataclass


@dataclass
class Proc:
    pid: int
    ppid: int
    name: str
    start: int
    exe: str = ""


def collect():
    out = []
    for p in psutil.process_iter(attrs=["pid", "ppid", "name", "create_time"]):
        try:
            i = p.info
            out.append(Proc(i["pid"], i["ppid"], i["name"],
                            int(i["create_time"]), p.exe()))
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            continue
    return out


def build(rows):
    by_pid = defaultdict(list)
    for r in rows:
        by_pid[r.pid].append(r)
    for v in by_pid.values():
        v.sort(key=lambda r: r.start)
    children = defaultdict(list)
    orphans = []
    for r in rows:
        candidates = [p for p in by_pid.get(r.ppid, []) if p.start <= r.start]
        if candidates:
            children[(candidates[-1].pid, candidates[-1].start)].append(r)
        else:
            orphans.append(r)
    return children, orphans


def walk(node, children, depth=0):
    print("  " * depth + f"- {node.exe or node.name} (pid={node.pid})")
    for c in sorted(children.get((node.pid, node.start), []),
                    key=lambda r: r.start):
        walk(c, children, depth + 1)


if __name__ == "__main__":
    rows = collect()
    children, orphans = build(rows)
    roots = [r for r in rows if r not in orphans
             and all(r not in v for v in children.values())]
    for root in sorted(roots, key=lambda r: r.start):
        walk(root, children)
    if orphans:
        print("[orphans]", ", ".join(o.name for o in orphans))
```

The expected output is an indented tree with one line per process and an optional orphan summary. The script needs `psutil` installed. Run it in a lab; it is read-only.

## Common Mistakes and Misconceptions

A process with no parent in the data is not necessarily malicious. The parent may have exited before collection. Treat it as unknown, not hostile.

A deep tree is not automatically suspicious. Modern applications create many helpers. Compare against a baseline.

Names can be changed. Use executable paths and hashes when flagging chains. See [[Process-Masquerading]].

## Additional Lab Exercise

In an isolated Linux virtual machine, start a harmless script that launches three children. Run the full example and confirm the tree shows the children under the script. Then start a short-lived child that exits before the script runs. Observe that it is absent from the tree. Explain why event-based data would capture it. Clean up test processes.

## Limitations

A live tree is a snapshot. Short-lived processes are missed. For historical analysis, export Sysmon event 1 or Linux audit records and feed them to the same builder using creation events.

The script assumes start times are available and consistent. Clock changes can break ordering. Record the time source when using exported data.

## Historical Background

Early tree tools in Unix were written in C and read the process table directly. They assumed identifiers were unique among live processes, which was fine for a snapshot. When security teams began building trees from event logs, they found that identifiers were reused across days, and the naive approach attached children to the wrong process.

The fix was to treat a process as a pair of identifier and start time. This idea comes from log analysis practice, where an entity key must be unique over the whole time window. Python made the change easy because dictionaries can use tuples as keys.

Modern endpoint platforms apply the same principle. They store a process instance key rather than a bare identifier, which lets them correlate events years later without confusion.

## Handling Event-Based Input

Live data has one record per process. Event logs have one record per creation, which is a better basis for historical trees. A Sysmon CSV export can be read with the `csv` module and converted to `Proc` records.

```python
import csv
from datetime import datetime


def from_sysmon_csv(path):
    rows = []
    with open(path, newline="", encoding="utf-8") as fh:
        for r in csv.DictReader(fh):
            ts = datetime.fromisoformat(r["UtcTime"])
            rows.append(Proc(
                pid=int(r["ProcessId"]),
                ppid=int(r["ParentProcessId"]),
                name=r["Image"].split("\\")[-1],
                start=int(ts.timestamp()),
                exe=r["Image"],
            ))
    return rows
```

`fromisoformat` parses the timestamp in Sysmon's exported form. `timestamp` converts it to seconds. The path is split to derive a short name. The expected result is a list of records suitable for the same builder used with live data.

Field names in exports depend on the tool and version. Inspect a sample row before writing a parser. A parser that silently produces empty fields is worse than one that fails loudly.

## Validating the Builder

Test the builder with small synthetic cases before using real data.

- Two processes with the same identifier but different start times. Confirm children attach to the correct one.
- A child whose parent is missing. Confirm it appears in the orphan list.
- A parent with two children. Confirm both appear in start order.
- A cycle where two records claim each other as parent. Confirm the script does not recurse forever.

A cycle is rare but possible in corrupted data. A production walker should track visited nodes and stop when a node repeats.

## Common Mistakes and Misconceptions Revisited

Sorting children by start time is helpful but not essential for correctness. Sorting by identifier produces a stable but less meaningful output.

A root process may be a reaper that adopted many orphans. Do not assume it created them. The tree shows current relationships in live data and recorded creators in event data.

A large tree can exhaust the recursion limit in Python. For very deep trees, use an iterative stack instead of recursive walking.

## Additional Lab Exercises

In an isolated Linux virtual machine, run the full script and save its output. Create a synthetic CSV with a reused identifier and a missing parent, then feed it through the event parser and builder. Confirm the output places each child under the correct instance and lists the orphan. Compare with the live tree. Clean up test files.

## Defensive Checklist

- Key processes by identifier and start time.
- Report orphans instead of dropping records.
- Use event data for historical trees.
- Validate parsers against sample exports.
- Guard against cycles and very deep trees.
- Add paths, hashes, and command lines before flagging chains.

## Comparison with Network Tree Tools

Process tree analysis resembles routing table analysis in networking: both turn flat records into a hierarchy. The difference is that network hierarchies are relatively stable, while process trees change constantly. This is why a process tree builder must handle missing and reused identifiers, while a routing parser usually does not.

Another difference is the meaning of a root. In networking, a root is a deliberate administrative boundary. In process trees, the root may be an init process that adopted orphans. Treat the root as an artifact of data collection, not as the origin of everything below it.

## Integrating with Detection

A tree builder can feed a detection pipeline. Once the tree exists, walk each parent-child pair and compare it with a baseline. Flag chains whose score exceeds a threshold. See [[Suspicious-Process-Python]] for a scoring script that can consume the same records.

Export the tree in a structured format such as JSON so that other tools can read it. A plain-text indented tree is useful for humans but hard to query. Store both if the report serves two audiences.

## Further Reading Path

Continue with [[Suspicious-Process-Python]] to see how tree relationships feed scoring rules, and revisit [[Process-Tree-Analysis]] for the analytical method behind the code. For live Windows work, [[Windows-Process-PowerShell]] shows how to obtain the same records with PowerShell. When moving from a lab to real data, first run the parser on a small export and inspect every field by hand; a parser that works on one tool's format often fails on another's. Keep the parser and the builder separate so that a format change affects only one part of the pipeline. This separation also makes it easy to feed the builder from several sources during a migration.

## Closing Perspective

A tree builder is a small program that encodes a useful idea: relationships matter as much as individual objects. The code in this note is short enough to read in one sitting, yet it handles the two problems that break naive implementations, identifier reuse and missing parents. Those same problems appear in larger detection platforms, where the solution is the same principle applied at scale.

## Key Takeaways

Treat a process as identifier plus start time. Bare identifiers are ambiguous over time.

Report orphans and skipped records explicitly. Silent gaps distort the tree.

Use event data for history and live data for a quick view, and state which one produced a given tree.

## Practice Questions

1. Why must a process be keyed by identifier and start time?
2. What should a builder do with a child whose parent is missing?
3. Why is event data better than a live snapshot for historical trees?
4. How would you guard against a cycle in corrupted input?

Answer these from the note before moving on.

## Final Note on Scope

Every example in this note reads data without changing processes. Test the scripts in a virtual machine with a small known tree before using them on exported event data. Record how many records were skipped and why, since those gaps affect the conclusions an analyst can draw. A tree that silently omits half its records is worse than no tree, because it looks complete.

## Summary

A process tree builder groups records by identifier and start time, attaches each child to the most recent valid parent, and reports orphans explicitly. The Python examples use `psutil` for live data and a `Proc` dataclass for a simple model. Flagging suspicious chains works best with names plus paths, hashes, and command lines. Remember that a live tree misses short-lived processes and that missing parents are common.

## References

- [psutil documentation](https://psutil.readthedocs.io/en/latest/) — psutil project. Accessed 2026-11-25.
- [Python documentation: dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-25.
- [Python documentation: collections](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Win32_Process class — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
