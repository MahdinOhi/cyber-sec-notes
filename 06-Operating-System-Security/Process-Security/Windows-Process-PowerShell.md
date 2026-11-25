---
title: Windows Process Inspection with PowerShell
aliases:
  - Windows Process PowerShell
tags:
  - operating-system-security
  - process-security
  - powershell
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Process Inspection with PowerShell

> [!info]+ Key idea
>
> PowerShell provides built-in cmdlets and WMI classes for listing processes, reading command lines, and finding parents. It is the standard Windows equivalent of `ps` and `/proc` inspection, and it is available on every modern Windows system.

## Introduction

PowerShell is both a shell and a scripting language. For process inspection it offers several layers. Simple cmdlets such as `Get-Process` give quick views. The CIM cmdlets give richer records including command lines and parent identifiers. .NET classes give access to identity and token information. Event log cmdlets give history.

This note explains these layers, provides complete commands, and describes security uses. All examples run in a lab virtual machine. Read-only commands are safe on systems you administer; any command that stops or modifies a process should be used only in a lab.

Related notes cover [[Windows-Event-Logs-Process]], [[Sysmon-Process]], and [[Process-Tree-Analysis]].

## Get-Process

The simplest view:

```powershell
Get-Process | Select-Object Id, ProcessName, Path, StartTime
```

`Get-Process` returns process objects. `Select-Object` keeps the identifier, name, executable path, and start time. The expected output is a table. Some `Path` values may be empty for protected or system processes. This needs no elevation for your own processes.

To sort by start time and see what began recently:

```powershell
Get-Process | Sort-Object StartTime -Descending |
    Select-Object -First 15 Id, ProcessName, StartTime, Path
```

`Sort-Object` orders by start time and `-Descending` puts newest first. `Select-Object -First 15` keeps fifteen rows. The expected output is a table of recently started processes. This is a quick triage step during an incident.

To inspect CPU and memory:

```powershell
Get-Process | Sort-Object CPU -Descending |
    Select-Object -First 10 Id, ProcessName, CPU, WorkingSet64
```

`CPU` is accumulated processor time, and `WorkingSet64` is current physical memory in bytes. The expected output is a table of the ten processes with the highest CPU use. A process with high values may be doing legitimate work or looping.

## CIM for Command Lines and Parents

`Get-Process` does not show command lines. Use Windows Management Instrumentation through `Get-CimInstance`.

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine |
    Format-Table -Wrap -AutoSize
```

`Get-CimInstance` reads the `Win32_Process` class. `Select-Object` keeps the identifiers, name, executable path, and command line. `Format-Table -Wrap` prevents long command lines from being cut. The expected output is a table. Some command lines may be empty for protected processes.

To find the parent of a specific process:

```powershell
$p = Get-CimInstance Win32_Process -Filter "ProcessId = 1234"
Get-CimInstance Win32_Process -Filter "ProcessId = $($p.ParentProcessId)" |
    Select-Object ProcessId, Name, CommandLine
```

Replace 1234 with a real identifier. The first command retrieves the process record. The second retrieves its parent. The expected output is the parent's details. This is how an analyst walks upward in a tree. See [[Process-Tree-Analysis]].

To list children of a process:

```powershell
Get-CimInstance Win32_Process -Filter "ParentProcessId = 1234" |
    Select-Object ProcessId, Name, CommandLine
```

The expected output is a list of child processes. A document viewer with a command shell child is suspicious.

> [!note]+
>
> WMI records the parent at creation time. This is more reliable than a live snapshot on Linux, where reparenting can change the link. See [[Parent-and-Child-Processes]].

## Identity and Token Information

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent() |
    Select-Object Name, User, AuthenticationType
```

This reads the identity of the current PowerShell process. `Name` is the account name, `User` is its security identifier, and `AuthenticationType` describes how it authenticated. The expected output is a small table.

To display groups and privileges:

```powershell
whoami /groups
whoami /priv
```

`whoami` is a Windows command available from PowerShell. The expected output is tables of groups and privileges with their state. Many privileges appear disabled, which is normal. See [[Windows-Access-Tokens-Process]].

## Event Log Queries

History comes from event logs.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Microsoft-Windows-Sysmon/Operational'
    Id=1
} -MaxEvents 10 | Select-Object TimeCreated, Message
```

The expected output is recent Sysmon process creation events. Sysmon must be installed. See [[Sysmon-Process]].

For built-in auditing:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
    StartTime=(Get-Date).AddHours(-1)
} | Select-Object TimeCreated, Message
```

The expected output is process creation events from the last hour, if auditing is enabled. See [[Windows-Event-Logs-Process]].

## Building a Simple Report

This script combines live data with a unique-process summary.

```powershell
$procs = Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine

$procs | Group-Object Name |
    Sort-Object Count -Descending |
    Select-Object -First 10 Count, Name |
    Format-Table -AutoSize

$procs | Where-Object {
    $_.ExecutablePath -and $_.ExecutablePath -notlike 'C:\Windows\*'
} | Select-Object -First 20 ProcessId, Name, ExecutablePath |
    Format-Table -AutoSize
```

The first block loads process records once into a variable. The second groups by name and shows the ten most common names. The third filters for executables outside the Windows directory and shows up to twenty. The expected output is two tables. This is a simple way to spot processes running from user or temporary directories.

## The Inspection Diagram

```mermaid
flowchart TD
    A["PowerShell"] --> B["Get-Process for live basics"]
    A --> C["Get-CimInstance for command lines"]
    A --> D["WindowsIdentity for token data"]
    A --> E["Get-WinEvent for history"]
    B --> F["Current state"]
    C --> F
    D --> F
    E --> G["Historical state"]
    F --> H["Investigation"]
    G --> H
```

The diagram shows that live and historical commands answer different questions. An analyst uses both because a process that has exited appears only in history.

## Security Uses

Finding unknown listeners. Combine `Get-NetTCPConnection` with `Get-Process` to map a port to a process. An unexpected listener is a common sign of a backdoor.

Finding scripts. Search command lines for `powershell`, `-enc`, or `wscript`. Encoded arguments deserve investigation. See [[Suspicious-Process-Behavior]].

Finding persistence. Query event logs for service installation and scheduled task creation events. See [[Windows-Event-Logs-Process]].

Verifying identity. Compare the executable path with the process name. A familiar name in an unusual directory is suspicious. See [[Process-Masquerading]].

## Common Mistakes and Misconceptions

`Get-Process` may show empty paths for protected processes. This is a policy decision, not a missing process.

Command lines may contain secrets. Handle exported data carefully and avoid printing it to shared screens.

`Get-CimInstance` is slower than `Get-Process` because WMI queries are more expensive. Use it when the extra fields are needed.

## Additional Lab Exercise

In an isolated Windows virtual machine, start Notepad from PowerShell. Use `Get-CimInstance` to find its identifier and parent, then walk upward to the PowerShell process. Query Sysmon event 1 for the creation event if Sysmon is installed. Export the results to a CSV file. Close Notepad and confirm that the live commands no longer show it but the event log still does.

## Advanced Perspective

PowerShell remoting lets an analyst run these commands on many machines. Use it only with authorisation and with logging enabled, because the same capability is useful to attackers. Script block logging records the content of executed scripts and is a key detection source. See `06-Operating-System-Security/Windows-Security/`.

The CIM cmdlets support remote sessions through `New-CimSession`, which is more efficient than repeated remoting calls for large inventories. Filtering on the remote side with `-Filter` reduces network traffic.

## Historical Background

Windows administrators originally inspected processes through Task Manager, which showed names and resource use but little else. Command-line tools were limited. PowerShell, released in 2006, changed this by exposing management information as objects rather than formatted text.

Windows Management Instrumentation had existed earlier, but its query interface was awkward. PowerShell cmdlets made WMI classes usable from a shell, which is why `Get-CimInstance Win32_Process` became the standard way to read command lines and parent identifiers. Newer PowerShell versions replaced the older `Get-WmiObject` cmdlet with `Get-CimInstance`, which is faster and works better remotely.

Security teams adopted PowerShell for incident response because it is available on every modern Windows system and needs no installation. Attackers adopted it for the same reason, which is why script block logging and constrained language mode are important controls. See `06-Operating-System-Security/Windows-Security/`.

## Comparison with Linux Commands

`Get-Process` resembles `ps` but returns objects with named properties. `Get-CimInstance Win32_Process` resembles a combination of `ps -o args` and `/proc/<pid>/status` because it provides command lines and parents. `Get-WinEvent` resembles the audit log query tools on Linux.

A key difference is that Windows does not expose process data through a filesystem like `/proc`. PowerShell cmdlets and WMI classes are the interface. Another difference is that the recorded parent in Windows is the creator at creation time, while Linux parent pointers can change. See [[Linux-proc-Process]] and [[Parent-and-Child-Processes]].

## Troubleshooting Queries

If `Get-CimInstance` returns an access denied error, use an elevated session. Some process fields are protected by default.

If command lines are empty, either the process is protected or the data was not collected. Built-in process creation auditing with command lines is a separate policy setting. See [[Windows-Event-Logs-Process]].

If a process disappears between queries, store the results in a variable first, as the report script does. Re-querying a live list repeatedly produces inconsistent data.

If an event query returns no records, confirm the log name and identifier and whether Sysmon or auditing is enabled. A missing log is a common cause.

## Common Mistakes and Misconceptions Revisited

A process name in PowerShell output is not proof of identity. Use `ExecutablePath` and a hash. See [[Process-Masquerading]].

CPU values from `Get-Process` are accumulated processor time, not a percentage. Compare samples over an interval to compute usage.

WMI queries can be slow on large machines. Use `-Filter` to narrow results on the remote side rather than retrieving everything and filtering locally.

## Additional Lab Exercises

In an isolated Windows virtual machine, complete these exercises. First, list all processes and identify which have an empty `Path`. Second, find the parent of PowerShell itself and walk two levels upward. Third, start a harmless process and query its command line with `Get-CimInstance`. Fourth, export all process records to CSV and reopen them with `Import-Csv`. Fifth, query the Sysmon operational log for event 1 if Sysmon is installed. Clean up the CSV afterwards.

## Defensive Checklist

- Use `Get-CimInstance` when command lines or parents are needed.
- Filter with `-Filter` to reduce query cost.
- Store results in a variable before analysing them.
- Pair live views with event log history.
- Handle exported command lines as sensitive data.
- Use an elevated session only when necessary, and record that choice.

## Building Trees in PowerShell

The records from `Get-CimInstance` can be grouped into a tree with a hashtable.

```powershell
$all = Get-CimInstance Win32_Process
$byParent = @{}
foreach ($p in $all) {
    $key = $p.ParentProcessId
    if (-not $byParent.ContainsKey($key)) { $byParent[$key] = @() }
    $byParent[$key] += $p
}

function Show-Tree($parentId, $depth) {
    foreach ($p in $byParent[$parentId]) {
        '  ' * $depth + $p.Name
        Show-Tree $p.ProcessId ($depth + 1)
    }
}
Show-Tree 0 0
```

The script builds a map from parent identifier to children, then walks it recursively. `ContainsKey` avoids errors when a parent has no children yet. The expected output is an indented tree starting from processes whose parent is zero or missing. This is a simple demonstration; production scripts should handle identifier reuse and cycles. See [[Process-Tree-Python]] for a more robust implementation.

## Network Connections and Process Attribution

```powershell
Get-NetTCPConnection -State Listen |
    ForEach-Object {
        $p = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
        [PSCustomObject]@{
            LocalPort = $_.LocalPort
            ProcessId = $_.OwningProcess
            Name = $p.ProcessName
            Path = $p.Path
        }
    } | Format-Table -AutoSize
```

`Get-NetTCPConnection -State Listen` lists listening sockets. `OwningProcess` identifies the process. `Get-Process` resolves the name and path. The expected output is a table of listeners with process details. `ErrorAction SilentlyContinue` skips processes that cannot be read. Some cmdlets may need elevation for full detail. An unknown listener is a common detection lead.

## Practice Questions

1. Which cmdlet provides command lines and parent identifiers?
2. Why should live views be paired with event log history?
3. What does an empty `Path` value usually mean for a protected process?
4. How can you map a listening port to a process?

Answer these from the note before continuing.

## Review Checklist

- Can you list processes with their command lines and parents?
- Can you walk upward from a process to its creator?
- Can you map a listening port to a process?
- Do you know when an event log query is needed instead of a live command?
- Are you handling exported command lines as sensitive data?

These questions test the practical skills in this note.

## Further Reading Path

Continue with [[Process-Tree-Analysis]] to interpret the trees you build, [[Sysmon-Process]] for richer creation events, and [[EDR-Telemetry]] for central collection. The Python notes in this chapter show how to perform equivalent analysis on Linux and Windows with a different toolset. When comparing platforms, remember that the underlying concepts are the same even though the cmdlets and file paths differ. Keep a small cheat sheet of the commands you use most often; it reduces mistakes during an incident when stress makes recall harder. Test the cheat sheet after each major Windows update because cmdlet behaviour and output fields can change. Record the PowerShell version alongside any saved output so results can be reproduced later. Compare the output of `Get-Process` and `Get-CimInstance` for the same process to see how much extra detail the CIM layer provides.

## Closing Perspective

PowerShell turns process inspection into a repeatable, scriptable task. The same commands that answer a quick question on one machine can be wrapped in a script and run across a fleet with remoting. That scalability is useful for defenders and also for attackers, which is why script logging and restricted language modes are part of Windows hardening. Learn the commands in a lab, then learn how to detect their misuse.

## Key Takeaways

Use the lightest cmdlet that answers the question; move to CIM or event logs when more detail is needed.

Live commands show current state. Event logs show history. Investigations need both.

Command lines and paths are sensitive data. Handle exports carefully.

## Final Note on Scope

Every command in this note is read-only. The only action suggested is starting Notepad in a lab. Do not terminate or modify processes on a shared system while practising, and record which commands produced empty fields so you can distinguish policy restrictions from missing data.

## Summary

PowerShell offers layered process inspection: `Get-Process` for basics, `Get-CimInstance Win32_Process` for command lines and parents, .NET identity classes for token data, and `Get-WinEvent` for history. Combine live and historical views, filter with `-Filter`, and handle command-line data as sensitive. Use these commands in a lab before applying them to incident response.

## References

- [Get-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-ciminstance) — Microsoft. Accessed 2026-11-25.
- [Win32_Process class — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-winevent) — Microsoft. Accessed 2026-11-25.
- [whoami — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-25.
- [Get-NetTCPConnection — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) — MITRE. Accessed 2026-11-25.
