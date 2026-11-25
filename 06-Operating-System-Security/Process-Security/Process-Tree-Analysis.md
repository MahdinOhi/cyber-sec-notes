---
title: Process Tree Analysis
aliases:
  - Process Tree Analysis
tags:
  - operating-system-security
  - process-security
  - detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Tree Analysis

> [!info]+ Key idea
>
> Process tree analysis reconstructs who created whom and uses that structure to find abnormal chains. A tree turns a flat list of processes into a story, but it must be built from creation events and checked against baselines.

## Introduction

Every process has a creator. Linking processes to their parents produces a tree, and the tree carries meaning. A browser spawning renderer processes is expected. A document viewer spawning a command shell that opens a network tool is not.

Tree analysis is one of the most widely used techniques in security operations. It helps analysts separate related activity from unrelated processes on a busy machine. It also supports detection rules that look for specific parent-child pairs.

This note explains how trees are built, how to read them, where they can mislead, and how to script basic analysis. Related notes cover [[Parent-and-Child-Processes]], [[Process-Tree-Python]], and [[Suspicious-Process-Behavior]].

## Building a Tree

A tree can be built from two kinds of data.

A live snapshot uses current parent identifiers from `ps`, `Get-CimInstance`, or an endpoint agent. This is quick but incomplete: short-lived processes are gone, and reparenting may have changed links.

Creation events use Sysmon event 1 on Windows or audit `execve` records on Linux. Each event records the creator at the moment of creation. This is more accurate for historical analysis because the relationship is frozen in the record.

For incident response, creation events are preferred. For a quick view of the current machine, a snapshot is fine. Mixing the two without noting the source leads to incorrect conclusions.

```bash
ps -eo pid,ppid,comm --forest | head -40
```

`ps --forest` builds a live tree from current parent identifiers. The expected output is an indented list. See [[ps-top-htop-lsof]].

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Format-Table -Wrap
```

`Get-CimInstance Win32_Process` reads process data through Windows Management Instrumentation. The expected output is a table with identifiers, parent identifiers, names, and command lines. See [[Windows-Process-PowerShell]].

## Reading a Tree

Start from the process that concerns you and walk upward. Name each ancestor and ask whether the chain makes sense. A process whose ancestors include a shell, an editor, and a document viewer tells a different story from one whose ancestors include only system services.

Then walk downward. List what the process created and in what order. A single child may be harmless; a sequence of a shell, a network tool, and a script interpreter is a pattern.

Add time. Two processes with the same parent but created hours apart are probably unrelated. Add command lines and hashes. The structure suggests where to look; the attributes decide what happened.

```mermaid
flowchart TD
    A["Explorer"] --> B["Browser"]
    A --> C["Office application"]
    C --> D["Command shell"]
    D --> E["Script interpreter"]
    E --> F["Network tool"]
    B --> G["Renderer process"]
```

The diagram shows two branches. The browser branch with a renderer is normal. The office branch leading to a shell, script interpreter, and network tool is suspicious. An analyst reading this tree would focus on the second branch.

## Common Suspicious Chains

Office application to command shell to script interpreter. This is a common pattern for malicious documents. The command line of the shell or script usually reveals the intent.

Web server process to shell. A compromised web application may spawn a shell to run commands. This is a strong signal on a server that should only serve requests.

Service host to user-directory executable. A service running as SYSTEM that launches a binary from a temporary or user directory is a common escalation outcome. See [[Privilege-Escalation-Process]].

Script interpreter to system utility. PowerShell or `bash` calling a utility that encodes or downloads data is suspicious when the parent is a document or browser.

Short-lived chains. A process that creates a child, waits briefly, and exits leaves a gap in a live tree but appears clearly in event logs. This is why event-based trees are essential.

## Where Trees Mislead

Reparenting. On Linux, when a parent exits, its children are adopted by a reaper. The live tree then shows a different parent than the original creator. See [[Parent-and-Child-Processes]].

Parent spoofing. Some techniques set the apparent parent of a new process to a trusted program. The recorded parent at creation may be misleading. Corroborate with command line and hash.

Shared parents. Many legitimate processes share a parent such as a service host. A rule that flags any child of a common parent generates noise.

Missing events. If creation logging was disabled, the tree has gaps. Absence of a link is not evidence that no relationship existed.

Containers. A process inside a container has different identifiers than the host view. Trees built inside and outside disagree. See [[Linux-Namespaces-Process]].

> [!note]+
>
> Treat a process tree as a hypothesis generator. It tells you where to look, not what to conclude.

## Detection Rules

A basic rule looks for a specific parent-child pair that is rare in the environment. For example, an office application spawning a command shell. Refine it with a time window and a command-line condition.

A stronger rule looks for a chain of three steps within seconds. A rare chain produces far fewer false positives than a single pair.

A rarity-based rule flags any parent-child pair that has not been observed in the baseline. This can discover new behaviour but needs careful tuning.

Include context in the alert. An analyst needs the full chain, command lines, hashes, users, and timestamps. An alert that says only "unusual parent" is not actionable.

## Practical Exercises

In an isolated Linux virtual machine, start a shell script that launches three children with different names, then inspect the tree with `ps --forest`. On Windows, start Notepad from PowerShell and inspect the parent with `Get-CimInstance`. Compare the two results.

Write a short Python script that reads a list of process records with identifiers and parent identifiers and prints an indented tree. See [[Process-Tree-Python]] for a full explanation. Do not run the script on production data until it is tested.

## Common Mistakes and Misconceptions

A deep tree is not necessarily suspicious. Modern applications legitimately create many helpers. Depth alone is a weak signal.

The root of a tree is not necessarily the cause. Long-running reapers adopt unrelated orphans. Focus on the part of the tree near the alert.

A process name in a tree can be changed. Verify with a hash or executable path. See [[Process-Masquerading]].

## Advanced Perspective

Security platforms represent process relationships as a graph rather than a strict tree, because one process may be linked to files, registry keys, and network destinations. Analysts pivot from a process to a file and back to another process that touched it. This graph view handles cases where the parent-child link is misleading.

Graph analysis scores edges by rarity and by the type of relationship. An edge from a document to a shell is rarer and more meaningful than an edge from a shell to a utility. Combining edge scores across a path gives a chain score.

Research in this area focuses on handling missing data and on distinguishing legitimate administrative chains from malicious ones. Baselines built per machine role perform better than generic rules.

## Historical Background

Process trees became visible when Unix tools began showing parent identifiers. The `ps` utility gained tree display options, and administrators used them to understand shell jobs and service hierarchies. At that time the tree was mostly an operational aid.

Security analysts adopted the same structure when endpoint tools began logging parent and child identifiers. They found that many attacks produce characteristic chains: an office application launching a shell, a web server launching a command interpreter, or a service launching an executable from a temporary directory.

Modern platforms represent the tree as part of a larger graph that includes files, registry keys, and network destinations. The tree remains the most intuitive starting point because it matches how people think about cause and effect.

## Building a Tree from Events

A robust tree builder reads creation events and stores each record with a timestamp, identifier, parent identifier, path, and command line. It then links each record to the record whose identifier matches its parent identifier, choosing the most recent one when identifiers have been reused.

```python
records = [
    {"pid": 100, "ppid": 1, "name": "explorer.exe"},
    {"pid": 200, "ppid": 100, "name": "WINWORD.EXE"},
    {"pid": 300, "ppid": 200, "name": "cmd.exe"},
]

by_pid = {r["pid"]: r for r in records}
children = {}
for r in records:
    children.setdefault(r["ppid"], []).append(r)

def show(parent, depth=0):
    for child in children.get(parent, []):
        print("  " * depth + child["name"])
        show(child["pid"], depth + 1)

show(1)
```

This simplified Python example builds a child map and prints an indented tree. The expected output lists explorer, then WINWORD under it, then cmd under that. A production version must handle missing parents, identifier reuse, and timestamps. See [[Process-Tree-Python]] for a full treatment.

## Troubleshooting Tree Problems

If a child has no parent in the data, the parent exited before collection began or logging was incomplete. Record it as an orphan rather than dropping it.

If two records share an identifier, the identifier was reused. Use start time to choose the correct parent for each child. A rule that ignores time will attach children to the wrong process.

If a process appears under an unexpected parent, check reparenting before treating it as suspicious. On Linux, the system reaper adopts orphans. On Windows, the recorded creator is usually stable.

If a container is involved, check which namespace produced the identifiers. Host and container trees will not match without mapping.

## Comparison with Other Analysis Methods

A tree answers who created whom. A timeline answers when each event occurred. A graph answers how processes, files, and network destinations relate. All three are useful, and an analyst moves between them.

A tree is strongest for provenance questions. A timeline is strongest for ordering questions. A graph is strongest for questions that cross resource types. Choose the view that matches the question.

## Additional Lab Exercises

In an isolated Linux virtual machine, start a shell script that launches three children, then build a tree from `ps -eo pid,ppid,comm` output using a short Python script. On Windows, export Sysmon event 1 to CSV and build a tree from the ProcessId and ParentProcessId fields. Compare the two trees with the live view. Note which processes are missing from the live view because they exited.

## Defensive Checklist

- Prefer creation events over live snapshots for historical analysis.
- Include timestamps and start times to handle identifier reuse.
- Record orphans instead of discarding them.
- Add command lines and hashes to the tree view.
- Baseline common chains for each machine role.
- Check namespace context when containers are present.
- Corroborate suspicious chains with network and file events.

## Presenting a Tree in a Report

An incident report should present the tree in a form a reader can follow. Start with a short description of the source of the data: live snapshot or creation events, and the time range. Then show the relevant branch rather than the entire machine tree.

Annotate each node with the fields that matter. A line might include the process name, identifier, start time, executable path, and hash. Add a short note where the chain is suspicious and explain why.

Include what is missing. If the parent of the first process is unknown, say so. If creation logging was disabled for part of the window, state that the tree may be incomplete. Honest gaps make a report more trustworthy than a tidy but incomplete picture.

## Handling Large Trees

A busy machine may produce thousands of processes. Start from the alert rather than the root. Walk upward to the nearest known ancestor and downward only far enough to see the consequences. This keeps the analysis focused.

Group repeated children. A browser with twenty renderer processes does not need twenty separate lines if they are identical. Show one representative and state the count.

Use colour or labels in a diagram if the output is visual. Distinguish normal branches from suspicious ones. The reader should see the interesting path immediately.

## Common Mistakes and Misconceptions Revisited

A node with no children is not necessarily harmless. It may be waiting for input or have just started. Combine the tree with network and file events before judging.

A chain with a familiar name is not necessarily safe. Verify the executable path and hash at each step. Attackers rely on analysts stopping at the name.

A tree built from a live snapshot may change while you look at it. Record the collection time and avoid treating the snapshot as permanent evidence.

## Practice Questions

1. Why are creation events better than live snapshots for historical tree analysis?
2. How does identifier reuse affect tree construction?
3. Which three branches in a typical desktop tree would you investigate first?
4. What evidence would you use to corroborate a suspicious chain?

Answer these from the note before continuing.

## Closing Perspective

A process tree is a map of cause and effect on a machine. It is simple enough to draw by hand and rich enough to support serious investigation. Its weakness is that it shows only one kind of relationship. Combine it with timelines and graphs, and it becomes one of the most effective tools an analyst has.

## Key Takeaways

Build trees from creation events for history and from snapshots for a quick view.

Walk upward for origin and downward for consequences. Add time and attributes.

Treat the tree as a lead generator, then corroborate with other telemetry.

## Final Note on Scope

All examples in this note use harmless programs in an isolated lab. The purpose is to learn how to build and read trees, not to construct misleading chains. Keep every experiment inside a virtual machine you control and record the difference between the live and event-based views. That difference is itself a lesson about why historical event data matters in investigations. Note which processes were missing from the live view and explain why, since that habit of accounting for gaps is central to sound analysis.

## Summary

Process tree analysis links processes to their creators and reads the resulting structure for abnormal chains. Build trees from creation events for historical work and from live snapshots for quick checks. Read upward for origin and downward for consequences, and add time, command lines, and hashes. Watch for reparenting, spoofing, shared parents, containers, and missing events. Use trees to generate leads, then corroborate with other telemetry.

## References

- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [Win32_Process class — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft. Accessed 2026-11-25.
- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [pstree(1) — Linux manual page](https://man7.org/linux/man-pages/man1/pstree.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1036 Masquerading](https://attack.mitre.org/techniques/T1036/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, SI-4 Information System Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
