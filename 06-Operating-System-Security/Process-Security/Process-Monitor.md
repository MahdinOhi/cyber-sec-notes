---
title: Process Monitor for Windows Process Analysis
aliases:
  - Process Monitor
  - Procmon
tags:
  - operating-system-security
  - process-security
  - windows-tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Monitor for Windows Process Analysis

> [!info]+ Key idea
>
> Process Monitor, often called Procmon, records file system, registry, process, thread, and network activity in real time. It is the Windows equivalent of `strace` for interactive investigation, showing exactly what a program does on the system.

## Introduction

Windows Event Logs and Sysmon record selected events for later analysis. Process Monitor takes a different approach: it captures a continuous stream of operations with filters, so an investigator can watch a program interact with the file system, registry, and process manager. It is a diagnostic tool rather than a logging product, and it is intended for short, focused captures.

For process security, Procmon answers questions that event logs cannot. Which files did a program try to open before it failed? Which registry key did it write for persistence? Which other process did it open a handle to? These details turn a generic alert into a concrete understanding.

This note explains Procmon architecture, filters, columns, and interpretation. It uses harmless programs in an isolated virtual machine. Related notes cover [[Sysmon-Process]], [[strace]], and [[Process-Injection-Concepts]].

## Architecture and Operation

Procmon consists of a driver and a user interface. The driver registers callbacks for file system, registry, and process and thread operations. It sends events to the user interface, which displays them in a table and writes them to a backing file.

Because the driver runs in kernel mode, the tool sees operations from all processes, including those that do not cooperate. This is similar to Sysmon's architecture, but Procmon keeps events in memory and a local file rather than writing to the Windows Event Log.

Capturing every operation is expensive. Procmon can generate tens of thousands of events per second on a busy system. Filters are therefore essential, both to reduce load and to make the output readable.

> [!warning]+
>
> Run Procmon only in a lab or during a focused investigation on a system you are authorised to analyse. A long unfiltered capture can fill disk space and slow the machine.

## Starting a Capture

Download the official tool from Microsoft Learn, extract it, and run `Procmon.exe` from a lab directory. The tool starts capturing immediately. Stop capture with Control-E or the capture button. Clear the table with Control-X.

To reduce noise, set a process name filter before starting. The filter dialog allows conditions such as "Process Name is notepad.exe" with an include action. Common filters include:

- Process Name equals a target program.
- Operation is `Process Create` or `CreateFile`.
- Path contains a directory of interest.
- Result is `ACCESS DENIED`.

Filters can be saved to a file and reused. A good filter set is one of the most valuable artifacts a defender builds, because it encodes hard-won knowledge about the environment.

## Reading the Table

Each row has columns such as:

- Time of Day. When the operation occurred.
- Process Name. The executing program.
- PID. The process identifier.
- Operation. The type of action, such as `CreateFile`, `RegSetValue`, or `Process Create`.
- Path. The target path or registry key.
- Result. The outcome, such as SUCCESS or ACCESS DENIED.
- Detail. Extra information such as flags or the access requested.

Interpreting a capture is a matter of following sequences. A program that fails to start may show a series of `CreateFile` attempts with NAME NOT FOUND results until it finds a library. A persistence action appears as a `RegSetValue` under a startup key. An injection preparation step appears as an operation on another process with broad access requested.

## Security Uses

Finding payload drops. Filter for `CreateFile` with a write disposition under user-writable directories. A process that writes an executable to a temporary folder and then starts it is a common pattern.

Finding persistence. Filter for registry writes under Run keys, service keys, or scheduled task locations. See [[Privilege-Escalation-Process]].

Finding process manipulation. Look for operations targeting another process, especially with memory or thread rights. This complements Sysmon event 10. See [[Process-Permissions]].

Understanding masquerading. A process that reads a legitimate binary but writes a different file reveals that its name is misleading. See [[Process-Masquerading]].

Understanding failed execution. A program that cannot find a library shows repeated failed path lookups. This is relevant to search-order problems. See [[DLL-Injection-Concepts]].

## The Investigation Flow

```mermaid
flowchart TD
    A["Start with an alert"] --> B["Identify process name"]
    B --> C["Filter Procmon to that process"]
    C --> D["Capture short session"]
    D --> E["Read file and registry operations"]
    E --> F["Look for writes and process access"]
    F --> G["Correlate with Sysmon events"]
    G --> H["Form a conclusion"]
```

The diagram shows Procmon as one step in a workflow. It provides detail; Sysmon and event logs provide history and breadth. Combining them is stronger than either alone.

## Procmon versus Sysmon

Procmon is interactive and short-lived. It shows every operation for selected processes, including failed ones. It is ideal for understanding why something happened.

Sysmon is continuous and selective. It records a defined set of events to the Windows Event Log for long-term analysis. It is ideal for detecting what happened across the fleet.

A defender uses Sysmon to find the incident and Procmon to understand a specific behaviour, often by reproducing it in a lab. Running Procmon on a production host during an incident is possible but should be authorised and brief.

## Common Mistakes and Misconceptions

An unfiltered capture is overwhelming. Start with a process filter and add conditions as needed.

A `NAME NOT FOUND` result is often normal. Programs probe for optional configuration and libraries. Look for repeated patterns, not single failures.

Procmon does not record everything. Network activity is limited compared with dedicated network tools, and some kernel operations are not visible. Use complementary sources.

## Additional Lab Exercise

In an isolated Windows virtual machine, start Procmon and set an include filter for Notepad. Start Notepad, wait a few seconds, stop capture, and examine the operations. Identify the configuration files it reads and any registry values it queries. Next, add a filter for `RegSetValue` and confirm that a normal launch produces few or no writes. Save the filtered view and clean up the output file.

## Comparison with Linux Tools

Procmon combines the roles of `strace`, `lsof`, and audit rules on Linux. `strace` shows system calls for one process, `lsof` shows open resources, and audit rules record selected events over time. No single Linux tool provides the same interactive combined view.

This difference reflects the design of the operating systems. Windows has a unified object manager, which makes one tool able to observe files, registry keys, and processes through similar callbacks. Linux exposes these through separate interfaces, so tooling is more fragmented.

## Defensive Checklist

- Use a process-name filter before capturing.
- Keep captures short to control volume.
- Look for writes to user-writable paths and startup locations.
- Correlate findings with Sysmon and Security events.
- Save useful filters for reuse.
- Treat captures as sensitive because they contain paths and registry data.

## Historical Background

Process Monitor was created by Sysinternals and released in the 2000s. It combined two earlier tools: FileMon for file system activity and RegMon for registry activity. Merging them into one tool with a shared filter engine made it far more useful, because an investigator could see file and registry operations in a single time-ordered stream.

Microsoft acquired Sysinternals in 2006 and continued to develop the tools. Process Monitor gained process and thread events, better filtering, and a more capable display. It became a standard part of Windows troubleshooting and security investigation.

The design has remained deliberately focused. It is not a log management system and has no central collector. It is a short-term reconnaissance tool, which is why it fits so well with Sysmon: one provides depth for a single machine, the other provides breadth over time.

## Understanding Filters in Depth

Filters are the core skill in using Process Monitor. A filter has a column, a condition, a value, and an action. Actions are Include or Exclude. Multiple filters are combined, and exclusions are evaluated quickly to reduce load.

A good starting filter set excludes noisy system processes that are not relevant to the question. For a process-specific investigation, include only the target process name. For a persistence investigation, include registry operations and writes to startup paths. For a payload investigation, include file creation under user-writable directories.

Save filters that work. A library of tested filters is more valuable than memorising the interface. Review saved filters after tool upgrades because column names can change.

## Detailed Interpretation Examples

Example one: a program fails to start. The capture shows a sequence of `CreateFile` operations with `NAME NOT FOUND` results, followed by a `SUCCESS` when a library is found in a different directory. This indicates a search path that includes an unexpected location. The security question is whether an attacker placed a library there. See [[DLL-Injection-Concepts]].

Example two: a process writes to a Run key. The capture shows `RegSetValue` under a startup location with a path to an executable in a user profile. This is a persistence action. Follow it with Sysmon process creation events to identify when that executable first ran.

Example three: a process opens another process with broad rights. The capture shows an `OpenProcess` operation with a requested access mask that includes memory write. This may be injection preparation. See [[Process-Permissions]].

## Comparison with Sysmon

| Property | Procmon | Sysmon |
|---|---|---|
| Duration | Short, interactive | Continuous |
| Storage | Local file and memory | Windows Event Log |
| Detail | Every selected operation | Defined event set |
| Filtering | During capture | In configuration |
| Central collection | No | Yes, through forwarding |
| Best use | Understand one behaviour | Detect across the fleet |

The table shows that the tools are complementary. Procmon answers why; Sysmon answers when and where across many machines.

## Troubleshooting Capture Problems

If the capture is empty, confirm that capture is active and that the filter includes the process you started. A filter set to exclude the target process is a common mistake.

If the tool slows the machine, add exclusions and shorten the capture. High-volume file activity from an indexing service can dominate the table.

If an expected operation is missing, check whether the tool captures that category. Process Monitor focuses on file, registry, process, and thread activity. Network details are better collected with network tools or Sysmon.

## Additional Lab Exercises

In an isolated Windows virtual machine, complete these exercises. First, capture Notepad starting and identify the first ten file operations. Second, add a filter for registry writes and confirm that a normal launch produces few writes. Third, use a harmless tool that opens another process with limited rights and observe the operation. Fourth, save the filter set and export the capture to a file. Review the file for sensitive paths before storing it.

## Defensive Checklist

- Capture only with authorisation and for a defined question.
- Set filters before starting to control volume.
- Keep captures short and stop when the question is answered.
- Read operations as sequences, not isolated rows.
- Correlate findings with Sysmon and Security events.
- Save useful filters under version control.
- Treat capture files as sensitive data.

## Process and Thread Operations

Process Monitor records events such as `Process Create`, `Process Exit`, `Thread Create`, and `Thread Exit`. These events are useful for understanding how an application builds its process tree without switching to another tool.

A `Process Create` row includes the image path and the parent process identifier. Compare it with Sysmon event 1 to verify that the recorded parent agrees. A disagreement may indicate a live snapshot was taken after reparenting, while the event records the true creator.

`Thread Create` events reveal how an application parallelises work. A process that suddenly creates a thread whose start address is in an unexpected module deserves further attention. This connects to the injection signals described in [[Process-Injection-Concepts]].

## Registry Operations

The registry is a hierarchical configuration database. Programs read settings from it and write state to it. Process Monitor records operations such as `RegOpenKey`, `RegQueryValue`, and `RegSetValue`.

For security work, writes are more interesting than reads. A write under a Run key creates persistence. A write under a service key changes what starts at boot. A write to a browser extension setting can redirect traffic. Filter for `RegSetValue` and examine the path and data.

Reads can still be informative. A program that queries many registry keys in sequence may be enumerating installed software or security products, a common discovery step.

## Interpreting Results

The Result column carries the outcome. `SUCCESS` means the operation completed. `NAME NOT FOUND` means the path did not exist. `ACCESS DENIED` means a permission check failed. `PATH NOT FOUND` means a directory in the path was missing.

Sequences matter more than individual rows. A program probing ten paths and succeeding on the last reveals its search order. A program repeatedly receiving `ACCESS DENIED` on a protected object may be trying to escalate. A program that writes a file and immediately executes it reveals a payload drop.

Record the time of each significant row. When you later correlate with Sysmon or Security events, timestamps let you place the operation in the wider timeline.

## Key Takeaways

Procmon provides depth for one machine over a short period. Sysmon provides breadth across the fleet over a long period.

Filters determine whether a capture is useful. Build and save them.

Read operations as sequences, and correlate significant rows with event logs.

## Final Note on Scope

Process Monitor is powerful enough to expose sensitive paths and registry values. Use it in an isolated lab for learning, and restrict production use to authorised investigations with a defined question. Stop capture as soon as the question is answered and store outputs according to your data policy.

## Summary

Process Monitor is an interactive Windows tool that records file, registry, process, and thread operations. Use a process filter, keep captures short, and read rows as sequences of operations. Security uses include finding payload drops, persistence, process manipulation, and failed execution. Procmon provides detail; Sysmon provides continuous history. Combine them in an isolated lab to understand behaviour without risking production systems.

## References

- [Process Monitor — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon) — Microsoft. Accessed 2026-11-25.
- [Process Monitor documentation — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/resources/process-monitor) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [strace(1) — Linux manual page](https://man7.org/linux/man-pages/man1/strace.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Windows Event Log — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-25.
- [Registry — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1055 Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-25.
- [MITRE ATT&CK: T1547 Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547/) — MITRE. Accessed 2026-11-25.
