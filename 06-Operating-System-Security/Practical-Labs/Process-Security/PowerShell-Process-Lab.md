---
title: PowerShell Process Lab
aliases:
  - Windows Process Inventory with PowerShell
  - Process Analysis PowerShell Exercise
tags:
  - operating-system-security
  - process-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# PowerShell Process Lab

> [!info]+ Key idea
>
> PowerShell can query Windows process data through both .NET objects and WMI classes. In this lab you build a process inventory, map parent-child relationships, compare process objects with WMI objects, and check the logging settings that make later investigations possible.

## Title and Objective

This lab is titled "Inventorying and analysing Windows processes with PowerShell". Its objective is to give you a repeatable script for process evidence. You will collect identifiers, owners, executable paths, command lines, and parents, then build a simple tree from the results.

By the end of this lab you will be able to:

1. Retrieve processes with `Get-Process` and `Get-CimInstance`.
2. Explain why `Get-Process` and `Win32_Process` expose different fields.
3. Map a process to its parent using `ParentProcessId`.
4. Find processes launched by PowerShell itself.
5. Check whether script block logging is enabled as an evidence source.

The theory behind this lab is in [[Windows-Process-PowerShell]], [[Windows-Event-Logs-Process]], and [[Process-Tree-Analysis]].

## Difficulty

Beginner to intermediate. The commands are read-only and safe on any lab VM.

## Learning Outcomes

After this lab you can produce a process inventory with useful columns, construct a parent-child view in PowerShell, explain the value of command-line capture, and verify that PowerShell logging is configured before an incident occurs.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell 7 or Windows PowerShell 5.1.
- Permission to read process information; some fields require an elevated session.
- Completion of [[Process-Tree-Lab]] is helpful for the tree concept.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-Process` | Fast process snapshot with .NET process objects | `Get-Process | Select-Object -First 3 Id,ProcessName` |
| `Get-CimInstance` | Query the `Win32_Process` WMI class | `Get-CimInstance Win32_Process` |
| `Get-WinEvent` | Read PowerShell operational events | `Get-WinEvent -ListLog *PowerShell*` |
| Registry provider | Read logging policy values | `Get-ItemProperty HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging` |

No extra packages are required.

## Lab Environment

> [!warning+] Read-only lab work
>
> Take a snapshot named `psprocess-clean`. Every command in this lab reads information. Do not stop or modify processes that you did not start. All output shown is illustrative and was not generated in the writing environment; identifiers and paths will differ.

Create `C:\Lab\PowerShellProcess` for your scripts and reports.

## Initial Configuration

Create the workspace and confirm the session:

```powershell
# Purpose: prepare the directory and record the session identity.
New-Item -ItemType Directory -Force -Path C:\Lab\PowerShellProcess | Out-Null
Set-Location C:\Lab\PowerShellProcess
$PSVersionTable.PSVersion
[System.Security.Principal.WindowsIdentity]::GetCurrent().Name
```

## Safety Requirements

- Use only read-only cmdlets in this lab.
- Do not call `Stop-Process` on system services.
- If you change a logging policy for inspection, restore the original value before cleanup.
- Treat all sample identifiers, paths, and event counts as illustrative.
- Keep the work inside the VM.

## Step-by-Step Procedure

1. Run `Get-Process` and sort by CPU to find the busiest processes.
2. Use `Get-CimInstance Win32_Process` to collect identifier, parent identifier, name, path, and command line.
3. Filter the result to PowerShell processes and inspect their parent identifiers.
4. Use `Get-Process -IncludeUserName` to see which account owns each process.
5. Build a parent-child map in memory and print the tree for a chosen root.
6. Compare `Get-Process` output with `Win32_Process` output and note which fields are unique to each.
7. Read the script block logging registry value and, if present, query recent Event ID 4104 records.
8. Write the inventory to a CSV file for later review.
9. Explain why the executable path is stronger evidence than the process name.
10. Close the session and prepare for cleanup.

## Commands and Scripts

Run these commands one at a time and record the output:

```powershell
# Purpose: show the ten processes using the most CPU.
Get-Process | Sort-Object CPU -Descending |
    Select-Object -First 10 Id, ProcessName, CPU, WorkingSet64

# Purpose: collect rich process data from WMI.
$procs = Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
$procs | Format-Table -AutoSize | Out-String -Width 200

# Purpose: focus on PowerShell processes and their parents.
Get-CimInstance Win32_Process -Filter "Name = 'powershell.exe' OR Name = 'pwsh.exe'" |
    Select-Object ProcessId, ParentProcessId, CommandLine

# Purpose: show process owners where the session is allowed to read them.
Get-Process -IncludeUserName -ErrorAction SilentlyContinue |
    Select-Object -First 10 Id, ProcessName, UserName

# Purpose: save a reusable inventory.
$procs | Export-Csv -Path .\process-inventory.csv -NoTypeInformation
```

Build a small parent-child view in memory:

```powershell
# Purpose: print the children of a chosen process identifier.
$all = Get-CimInstance Win32_Process
$root = $PID
$children = $all | Where-Object ParentProcessId -eq $root
"Current PowerShell PID: $root"
$children | Select-Object ProcessId, Name, CommandLine | Format-Table -AutoSize
```

Check script block logging:

```powershell
# Purpose: read the policy value that enables script block logging.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ErrorAction SilentlyContinue

# Purpose: list PowerShell event logs and a sample of script block events.
Get-WinEvent -ListLog '*PowerShell*' | Select-Object LogName, RecordCount
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id = 4104
} -MaxEvents 3 -ErrorAction SilentlyContinue |
    Select-Object TimeCreated, Id, ProviderName
```

## Expected Output

Illustrative CPU listing:

```text
   Id ProcessName       CPU WorkingSet64
   -- -----------       --- -------------
 4820 chrome         184.32     231887872
 1204 Sysmon64        22.66      19865600
 7412 notepad          0.09      12328960
```

Illustrative WMI excerpt:

```text
ProcessId ParentProcessId Name           ExecutablePath                       CommandLine
--------- --------------- ----           --------------                       -----------
7412      6180            notepad.exe    C:\Windows\System32\notepad.exe      notepad.exe C:\Lab\marker.txt
6180      5120            powershell.exe C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe  powershell.exe -File launch.ps1
```

Illustrative owner output:

```text
   Id ProcessName UserName
   -- ----------- --------
 7412 notepad    WIN11VM\LabUser
 4820 chrome     WIN11VM\LabUser
```

Illustrative logging policy:

```text
EnableScriptBlockLogging : 1
```

Illustrative event summary:

```text
TimeCreated          Id ProviderName
-----------          -- -------------
11/25/2026 12:31:22 4104 Microsoft-Windows-PowerShell
11/25/2026 12:30:58 4104 Microsoft-Windows-PowerShell
```

All identifiers, paths, and timestamps are examples. The structure of the output is what matters.

## Technical Explanation

`Get-Process` returns .NET process objects. It is fast and convenient for CPU, memory, threads, and modules, but it does not expose the parent identifier or full command line in a simple property. `Get-CimInstance Win32_Process` queries the Windows Management Instrumentation class that represents processes. WMI includes `ParentProcessId`, `ExecutablePath`, and `CommandLine`, which are the fields most useful for security analysis.

Process identifiers are numbers assigned by Windows and can be reused after a process exits. For long-term correlation, Windows event logs include a process GUID when Sysmon is installed, as shown in [[Sysmon-Process-Lab]]. The lab uses identifiers only for a short-lived snapshot.

Script block logging writes Event ID 4104 records when PowerShell executes script blocks. Module logging writes Event ID 4103, and transcription records a session transcript. These sources make later investigation possible because process command lines disappear when a process exits. The registry value `EnableScriptBlockLogging` controls the feature through policy.

```mermaid
flowchart TD
    A["Get-Process"] --> B["CPU memory and thread view"]
    C["Get-CimInstance Win32_Process"] --> D["Parent path and command line view"]
    B --> E["Correlate by ProcessId"]
    D --> E
    E --> F["Inventory CSV"]
    G["Script block logging"] --> H["Event ID 4104 history"]
    H --> F
```

## Security Analysis

A process inventory answers what is running and how it started. The executable path is stronger evidence than the name because multiple binaries can share a name. The command line is stronger still because it reveals arguments, although it can be spoofed by a process that changes its own command line. Parent information helps reconstruct a chain of events but can be misleading after injection or reparenting.

PowerShell itself is a common administrative tool and a common attacker tool. Seeing PowerShell launched by an office application or a web server process deserves investigation, while PowerShell launched by an administrator's terminal is normal. This is why parent and command-line fields matter more than the process name alone.

Logging is a prerequisite for investigation. Without script block logging, a malicious PowerShell command may leave only a short-lived process record. Policy should be enabled before an incident, and log forwarding should be sized for the volume. Execution Policy is not a security boundary and should not be treated as one; the security value comes from logging, constrained language mode, and application control.

## Verification

- `Get-Process` returns a list with identifiers and CPU values.
- `Get-CimInstance Win32_Process` returns `ParentProcessId`, `ExecutablePath`, and `CommandLine`.
- PowerShell processes found by the filter show a parent identifier that belongs to an existing process.
- `Get-Process -IncludeUserName` returns a user name for at least some processes.
- `process-inventory.csv` exists and contains rows with the selected columns.
- The script block logging policy value reads `1` or is reported as absent.
- Event ID 4104 records appear if logging was already enabled.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Get-Process -IncludeUserName` shows blank users | Session lacks required privilege | Open PowerShell as Administrator inside the VM |
| `Get-CimInstance` is slow | WMI throttling or a large process count | Filter with `-Filter "Name = '...'"` where possible |
| `CommandLine` is empty for some processes | Protected processes restrict the field | Note the gap and rely on Sysmon or audit data instead |
| Registry path does not exist | Script block logging never configured | Read the value as absent and enable it only in the lab if needed |
| No 4104 events found | Logging disabled or channel name differs | List channels with `Get-WinEvent -ListLog '*PowerShell*'` |
| CSV contains no rows | Pipeline object had no matching properties | Confirm the `Select-Object` property names match your PowerShell version |

## Cleanup

1. Remove the generated inventory: `Remove-Item -Recurse -Force C:\Lab\PowerShellProcess`.
2. Revert any logging policy you changed and confirm with `Get-ItemProperty`.
3. Shut down the VM and restore the `psprocess-clean` snapshot.
4. Keep only your comparison table of `Get-Process` and `Win32_Process` fields.

## Review Questions

1. Which fields are available from `Win32_Process` but not from a basic `Get-Process` object?
2. Why can a process identifier be unreliable for long-term correlation?
3. Why is an executable path stronger evidence than a process name?
4. Give a benign and a suspicious reason for PowerShell to be launched by another process.
5. What are Event ID 4104 records used for?
6. Why is Execution Policy not a security boundary?

## References

- [Get-Process — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft, current. Accessed 2026-11-25.
- [Get-CimInstance — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft, current. Accessed 2026-11-25.
- [Win32_Process class — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft, current. Accessed 2026-11-25.
- [About Script Block Logging — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows) — Microsoft, current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-windeven) — Microsoft, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Command and Scripting Interpreter, PowerShell](https://attack.mitre.org/techniques/T1059/001/) — MITRE, current. Accessed 2026-11-25.
