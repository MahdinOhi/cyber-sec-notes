---
title: Windows Process Inventory with PowerShell
aliases:
  - PowerShell Process Inventory
tags:
  - operating-system-security
  - windows-security
  - scripting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Process Inventory with PowerShell

> [!info]+ Key idea
> A PowerShell process inventory collects image path, command line, parent, user and integrity context for every running process, giving an analyst a safe starting point for detecting suspicious execution.

## 1. Fundamentals

A process inventory is a list of processes running on a host with enough detail to assess them. The built-in Get-Process cmdlet gives basic data such as name, identifier and memory use. For security work that is not enough. An analyst also wants the executable path, command line, parent process, start time and owner.

Windows Management Instrumentation exposes these details through the Win32_Process class. PowerShell reaches that class with Get-CimInstance. Combining the two sources produces a useful inventory.

The inventory is read-only. It does not change processes or services. It is safe to run on any machine where the user has permission to read process information.

A good inventory answers several questions. Which processes are running from user-writable directories. Which processes have unusual command lines. Which processes have a parent that does not make sense. Which processes are running under unexpected accounts.

> [!note]+ Baseline first
> An inventory is most useful when compared with a known-good baseline. Collect the list on a clean machine and compare later inventories against it.

## 2. Technical Internals

Get-Process returns process objects from the operating system. Useful properties include Id, ProcessName, Path, StartTime, HandleCount and Threads. Some protected processes do not expose Path, so scripts must handle null values.

Get-CimInstance with Win32_Process returns management objects. Useful properties include ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine, CreationDate and SessionId. The parent identifier lets a script build a process tree.

Get-CimInstance can be slower than Get-Process because it queries a management service. On a busy host, limit the number of processes or select only needed properties. Use ErrorAction to avoid stopping the script when one process cannot be read.

User context is not directly in Win32_Process. The GetOwner method can be called on each process object to obtain the account. This is a per-object call and can be slow, so use it selectively.

Integrity level is not exposed by these cmdlets. Use whoami for the current process or Sysmon event 1 for all processes. [[Windows-Integrity-Levels-Sec]] explains why integrity matters.

```mermaid
flowchart TD
    A["Start inventory script"] --> B["Get-CimInstance Win32_Process"]
    B --> C["Select security-relevant properties"]
    C --> D["Handle null paths safely"]
    D --> E["Resolve parent identifiers"]
    E --> F["Flag paths in writable directories"]
    F --> G["Flag unusual command lines"]
    G --> H["Output table or report"]
```

The diagram shows the flow. The key design rule is that every step reads state and tolerates missing data.

## 3. Security Analysis

An inventory supports several detections. An executable running from a temporary directory is suspicious. A process whose parent is an Office application may indicate a malicious document. A long or encoded command line may indicate a script-based attack.

The main limitation is that an inventory is a snapshot. A short-lived process may disappear before collection. Continuous telemetry from [[Sysmon-OS]] is better for detection. Use the inventory for triage and baselining.

A second limitation is that legitimate software can look unusual. Installers, build tools and management agents spawn many child processes. Correlate with known software inventory before escalating.

A third limitation is that a compromised process can hide its own command line by overwriting its process environment block. Advanced threats do this. Compare the image path with the command line and with module lists.

> [!warning]+ Do not terminate from an inventory
> A listing script should never kill processes. Investigate first, then act through an approved response process.

## 4. Practical Implementation

The following script is read-only. It collects a process inventory and flags suspicious paths. No process is modified.

```powershell
$processes = Get-CimInstance Win32_Process -ErrorAction SilentlyContinue |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine, CreationDate
```

Get-CimInstance queries Win32_Process. ErrorAction with SilentlyContinue prevents the script from stopping on an inaccessible object. The pipeline passes results to Select-Object, which keeps six security-relevant properties. The variable stores the inventory in memory.

```powershell
$suspiciousPaths = @('\Temp\', '\Users\Public\', '\AppData\Local\Temp\')
$flagged = $processes | Where-Object {
    $path = $_.ExecutablePath
    $path -and ($suspiciousPaths | Where-Object { $path -like "*$_*" })
}
$flagged | Select-Object ProcessId, Name, ExecutablePath, CommandLine
```

The first line defines an array of path fragments common in user-writable locations. The second line stores matching processes. Where-Object checks that ExecutablePath is present, then tests each fragment with the -like operator and wildcards. The last line prints the results. This is a heuristic, not proof of malicious activity.

```powershell
$processes | Where-Object { $_.ParentProcessId -eq 0 } |
    Select-Object ProcessId, Name, ExecutablePath
```

This selects processes with no parent, which is typical for system processes. It is a read-only way to understand the top of the process tree.

```powershell
$processes | Group-Object Name | Sort-Object Count -Descending |
    Select-Object -First 10 Name, Count
```

Group-Object groups processes by name. Sort-Object orders by count descending. Select-Object prints the ten most common names. This helps spot unusual duplication.

```powershell
Get-Command Get-CimInstance -Syntax
```

Get-Command prints syntax for Get-CimInstance so you can confirm the ClassName and Filter parameters before extending the script.

```powershell
$processes.Count
```

The Count property of the stored array reports how many processes were collected. Use it to confirm the script captured a complete inventory.

> [!important]+ Safe script design
> Every command above reads process data. The script never calls Stop-Process, never changes priority and never injects code. Run it in a lab first and save the output as evidence.

## 5. Advanced Topics

A more complete inventory resolves the user for each process. The GetOwner method on Win32_Process returns a user and domain. Call it selectively because each call adds overhead. Compare the owner with the expected account for that service.

Parent-child analysis becomes more powerful when combined with Sysmon. Sysmon event 1 records the parent at creation time, which remains accurate even if the parent has exited. The live inventory only shows the current parent identifier and cannot recover an exited parent.

Command-line analysis should look for encoded content, long paths with spaces, and references to scripting interpreters. PowerShell with an encoded command is a common pattern. [[PowerShell-Logging]] explains the matching script block events.

Researchers study process masquerading. An attacker can rename a binary to match a trusted name or place it in a trusted directory. Compare the file hash and signature with a known-good baseline rather than trusting the name.

## Summary

A PowerShell process inventory combines process and management class data to show path, command line, parent and timing. It is safe, read-only and useful for baselining and triage. Continuous detection still requires Sysmon or similar telemetry.

## Cross-Links

- [[Process-Manager-Windows]] explains the process objects.
- [[Sysmon-OS]] provides continuous process telemetry.
- [[Windows-Security-Monitoring]] covers correlation.
- Process analysis: `06-Operating-System-Security/Process-Security/Windows-Process-PowerShell.md`.

## References

- [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. 2026. Accessed 2026-11-25.
- [Win32_Process class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-process) — Microsoft. 2026. Accessed 2026-11-25.
- [Sysmon event 1](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
