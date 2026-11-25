---
title: Process Inspection with ps, top, htop and lsof
aliases:
  - ps top htop lsof
tags:
  - operating-system-security
  - process-security
  - linux-tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Inspection with ps, top, htop and lsof

> [!info]+ Key idea
>
> `ps`, `top`, `htop`, and `lsof` are the four standard Linux tools for asking what is running, what it is doing, and what it has open. Each answers a different question, and a defender who combines them gets a fast picture of a live system.

## Introduction

The `/proc` filesystem, covered in [[Linux-proc-Process]], contains the raw data about processes. Reading it file by file is possible but slow. Four tools turn that data into useful views.

`ps` takes a snapshot of processes at one moment. `top` shows a continuously updating view with CPU and memory usage. `htop` is a more readable interactive version of `top`. `lsof` lists open files and the processes that hold them, including network sockets.

This note explains each tool, its important options, expected output, and security uses. All commands are read-only and safe on a system you administer. Some options need privilege to see other users' details.

## ps: Snapshot of Processes

The name `ps` stands for process status. It supports two option styles: Unix-style options with a single dash and BSD-style options without a dash. Mixing them works but can confuse new users, so this note uses one form where possible.

A useful all-process listing:

```bash
ps -eo pid,ppid,user,stat,etime,%cpu,%mem,comm
```

The `-e` flag selects every process. `-o` chooses columns: `pid` is the identifier, `ppid` the parent, `user` the effective user, `stat` the state, `etime` the elapsed running time, `%cpu` and `%mem` the resource usage, and `comm` the command name. The expected output is a table with one row per process.

To include the full command line:

```bash
ps -eo pid,ppid,user,args --sort=start_time | tail -20
```

`args` shows the command with arguments. Sorting by start time and taking the last twenty rows highlights recently started processes, which is useful during incident response. See [[Suspicious-Process-Behavior]].

To display a tree:

```bash
ps -eo pid,ppid,comm --forest
```

`--forest` indents children under their parents. This is a quick way to inspect relationships. See [[Parent-and-Child-Processes]].

To view threads:

```bash
ps -eLf | head -20
```

`-L` adds thread rows and the `LWP` column shows the thread identifier. A process with many threads produces many rows.

Common errors include using `-C` with a name that does not exist, which produces only a header, and expecting `%cpu` to reflect average usage over the process lifetime. `ps` reports CPU usage averaged over a short recent window, not since start.

> [!note]+
>
> The `stat` column uses letters such as R, S, D, T, and Z. Their meanings are explained in [[Process-States-and-Lifecycle-OS]].

## top: Live View

`top` shows a continuously updated display of processes sorted by CPU usage by default.

```bash
top
```

Press `q` to quit. The header shows uptime, load averages, task counts, CPU states, and memory totals. The columns include `PID`, `USER`, `PR` for priority, `NI` for nice value, `VIRT`, `RES`, `SHR` for memory, `S` for state, `%CPU`, `%MEM`, `TIME+`, and `COMMAND`.

Useful interactive keys:

- `P` sorts by CPU usage.
- `M` sorts by memory usage.
- `k` prompts for a process identifier and a signal to send. Use with care.
- `u` filters by user.
- `H` toggles thread display.
- `1` shows each CPU core separately.
- `q` quits.

`top` is useful for spotting a process that consumes a core or grows in memory. It is less useful for reading command lines because the default display truncates them. Press `c` to show the full command line.

Security caution: never send a signal from `top` to a process you do not understand. Ending a critical service can disrupt the machine. Use a lab for practice.

## htop: Interactive View

`htop` is a newer interactive viewer with a colour display, mouse support, and easier process selection. It may need installation:

```bash
sudo apt install htop
```

The package name and command depend on the distribution. On Red Hat based systems use `dnf install htop`. Installation requires privilege and network access; in an offline lab, use `top` instead.

`htop` shows CPU bars per core, memory and swap bars, and a process table. You can scroll vertically and horizontally, filter by user with `u`, search with `/`, and show a process tree with `F5`. Sending a signal is done with `F9`, which presents a menu of signals.

The tree view is especially useful for security work because it shows relationships while updating live. Combine it with [[Process-Tree-Analysis]] for interpretation.

## lsof: Open Files and Sockets

`lsof` lists open files. On Unix-like systems, sockets, pipes, and devices are represented as file descriptors, so `lsof` can reveal network connections as well as files.

```bash
lsof -p 1234 | head -30
```

`-p` selects a process identifier. The expected output is a table with columns for command, process identifier, user, file descriptor, file type, device, size, and name. Replace 1234 with a real identifier.

To find which process holds a file:

```bash
lsof /var/log/syslog
```

The expected output lists processes that have that path open. On some systems the log file name differs, such as `/var/log/messages`.

To list network sockets:

```bash
lsof -i -n -P | head -30
```

`-i` selects network files, `-n` disables name resolution, and `-P` disables port name lookup. Disabling resolution makes the output faster and less dependent on DNS. The expected output shows processes, protocols, and local and remote addresses.

To list sockets for one user:

```bash
lsof -u root -i | head -20
```

This requires privilege to see all root processes. Without it, the output may be partial.

Common errors include empty output when the process exited before the command ran, and permission warnings when reading another user's descriptors. Warnings do not necessarily indicate an error; they often reflect normal restrictions.

## Comparison of the Four Tools

| Tool | View | Best for | Limitation |
|---|---|---|---|
| ps | Snapshot | Inventories, trees, command lines | No live change, short CPU window |
| top | Live, sorted | CPU and memory problems | Truncated command lines by default |
| htop | Live, interactive | Navigation, tree view | May not be installed |
| lsof | Open resources | Files, sockets, descriptor leaks | Needs privilege for full detail |

The table shows why the tools complement each other. Use `ps` to find a process, `top` or `htop` to see what it is doing now, and `lsof` to see what it holds open.

## Security Uses

Finding unknown listeners. `lsof -i` reveals which process owns a listening port. An unexpected listener is a common sign of a backdoor.

Finding deleted files still in use. `lsof` marks deleted files with a suffix. An attacker may delete a payload after execution, but a running process still holds it open. This is a valuable forensic clue.

Finding leaks. A child process inheriting a sensitive descriptor can be spotted by comparing `lsof` output for parent and child. See [[Fork-and-Exec-OS]].

Spotting resource abuse. A process with rapidly growing memory appears clearly in `top` or `htop`. A process with many threads appears clearly with `ps -L`.

Verifying identity. Combine `ps` command lines with `/proc/<pid>/exe` links. A mismatch is a reason to investigate. See [[Process-Masquerading]].

## Common Mistakes and Misconceptions

`ps` does not show a history. A short-lived process may never appear in a snapshot. Use audit logs or endpoint telemetry for creation history.

CPU percentage is not total CPU time. `top` shows recent usage; `ps` shows a short average. Use the `TIME` field for accumulated CPU time.

`lsof` output can be incomplete without privilege. A missing socket does not prove it is absent.

## Additional Lab Exercise

In an isolated Linux virtual machine, start a harmless background process that opens a file and a listening socket. Use `ps` to find it, `top` to observe its resource use, `htop` tree view to see its parent, and `lsof -p` to list its descriptors. Record what each tool reveals and what it does not. Terminate the process and confirm the descriptors disappear.

## Historical Background

`ps` comes from early Unix, where it reported a snapshot of process table entries. Its many option styles reflect a history of competing Unix variants, which is why modern versions accept both single-dash and dashless flags.

`top` appeared later when interactive terminals made live updates practical. It combined process data with CPU and memory statistics in a full-screen display. `htop` was written as a more readable alternative with colour, scrolling, and mouse support.

`lsof` was developed to answer a different question: which process has a given file open. On Unix-like systems, where sockets and devices are represented as descriptors, this tool became useful for network investigations as well as file management.

Together these tools form the standard toolkit for live system inspection. They predate modern endpoint agents but remain valuable because they are installed almost everywhere and require no central infrastructure.

## Practical Option Reference

Useful `ps` patterns:

```bash
ps -u alice -o pid,stat,%cpu,comm
ps --ppid 1234 -o pid,comm
ps -eo pid,ppid,args | grep -i 'python'
```

The first lists processes for one user. The second lists children of a process. The third searches command lines for a keyword; add `grep -v grep` to remove the search process itself.

Useful `lsof` patterns:

```bash
lsof -c python3 | head -20
lsof -iTCP -sTCP:LISTEN -n -P
lsof +D /tmp
```

The first selects a command name. The second lists listening TCP sockets with numeric addresses. The third finds files opened under a directory tree; it can be slow on large trees.

> [!note]+
>
> Option names vary between distributions. Check the local manual page with `man ps` or `man lsof` if an option fails.

## Common Mistakes and Misconceptions

`ps aux` and `ps -eo` produce similar but not identical columns. Mixing styles is legal but confusing. Pick one style per script.

`top` CPU percentages can exceed 100 on a multi-core system for a multi-threaded process. This is expected, not an error.

`lsof` may show deleted files with a suffix. That means a process still holds a descriptor to a file that no longer has a directory entry. This is a useful forensic clue.

## Additional Lab Exercise

In an isolated Linux virtual machine, start one harmless background process that sleeps and one that listens on a socket. Use `ps` to find both, `top` and `htop` to observe their state, and `lsof` to identify the socket owner. Document which tool answered each question fastest. Terminate both processes and confirm the socket disappears.

## Limitations of Live Tools

These four tools describe the present. They cannot tell you what happened five minutes ago. A process that appeared and exited between two `ps` runs is invisible. This is why security monitoring relies on event logs and endpoint telemetry rather than periodic snapshots. See [[Windows-Event-Logs-Process]] and [[EDR-Telemetry]].

They also depend on the view of the namespace they run in. A tool inside a container sees container processes; a tool on the host sees all processes with different identifiers. Record where you ran the command before comparing outputs. See [[Linux-Namespaces-Process]].

Finally, they can be affected by rootkits. A compromised kernel could hide a process from these tools because they all read kernel data. This is a strong argument for collecting telemetry from a source the attacker cannot easily change, such as a remote log server.

## Defensive Checklist

- Use `ps -eo` with full command lines when hunting.
- Use `ps --forest` to inspect relationships.
- Use `top` or `htop` for live resource problems.
- Use `lsof -i` to identify unknown listeners.
- Use `lsof -p` to inspect the resources of a suspicious process.
- Remember that these tools show current state, not history.
- Run tools from the correct namespace when containers are involved.

## Reading a Process Listing Like an Analyst

Start with the columns that carry identity: user, identifier, parent, and executable path. Then look at state and resource use. A sleeping process with low CPU is usually idle; a running process with high CPU may be doing work or looping. Next, read the start time. A process that began moments before an incident is more interesting than one that has run for weeks.

Then examine the command line. Compare it with what the program normally receives on that machine. Look for encoded strings, unusual paths, and references to remote addresses. Finally, inspect the tree. Ask whether the parent makes sense for the child.

This order prevents the common mistake of jumping to a conclusion from a single field. A process with high CPU may be a compiler doing its job; a process with a strange parent but normal command line may be a helper started by an installer. Correlate before escalating.

## Comparing Snapshot and Live Views

A snapshot answers "what exists now". A live view answers "what is changing now". These are different questions, and an analyst moves between them. Use `ps` to capture a list for a report, then `htop` to watch a suspicious entry. Use `lsof` to confirm the resources it holds.

Record both views with timestamps. A process list without a time is difficult to correlate with an event log. A live observation without a start and end time cannot be placed in an incident timeline.

## Common Mistakes and Misconceptions Revisited

A zombie process appearing in `ps` does not need a signal; it needs its parent to collect it. A sleeping process is not necessarily stuck. A socket shown by `lsof` may belong to a process outside your user account and show limited detail. Each of these cases is explained by kernel rules, not by a failure of the tool.

## Key Takeaways

One tool never tells the whole story. Snapshots, live views, and open-resource lists answer different questions, and an analyst moves between them as the investigation develops.

Live tools show current state. Use event logs and endpoint telemetry when the question concerns history.

Namespace and privilege context change what a tool can see. Record both before comparing outputs from different machines or users.

## Final Note on Scope

All commands in this note are read-only except the signal-sending keys in `top` and `htop`, which were described for completeness. Do not use them on processes you do not own outside a lab. Practise interpretation with harmless programs.

## Summary

`ps` gives snapshots with identifiers, parents, states, and command lines. `top` and `htop` give live views of CPU, memory, and process trees. `lsof` reveals open files, pipes, and sockets. Combine them to identify processes, understand current activity, and find unexpected resources. Some options need privilege, and no single tool provides historical creation data.

## References

- [ps(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [top(1) — Linux manual page](https://man7.org/linux/man-pages/man1/top.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [htop — official site](https://htop.dev/) — htop project. Accessed 2026-11-25.
- [lsof(8) — Linux manual page](https://man7.org/linux/man-pages/man8/lsof.8.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [signal(7) — Linux manual page](https://man7.org/linux/man-pages/man7/signal.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
- [procps-ng utilities](https://gitlab.com/procps-ng/procps) — procps-ng project. Accessed 2026-11-25.
