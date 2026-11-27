---
title: PowerShell Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - powershell
  - automation
url: https://learn.microsoft.com/en-us/powershell/scripting/overview
related_modules:
  - 02-System-Security/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# PowerShell Cheat Sheet

> [!info]+ Key idea
>
> PowerShell is a cross-platform shell, scripting language, and configuration framework. Unlike shells that pass only text, PowerShell passes .NET objects through the pipeline, so a command can select and filter properties without parsing strings.

## 1. Topic and Purpose

Microsoft Learn describes PowerShell as a cross-platform task automation solution made of a command-line shell, a scripting language, and a configuration management framework. It runs on Windows, Linux, and macOS. The fetched overview lists the default documentation moniker as PowerShell 7.6 and notes compatibility from Windows PowerShell 5.1 onward. Cmdlets are the built-in commands, and the pipeline chains them. `Get-Help` provides in-console documentation similar to Unix man pages.

This cheat sheet covers cmdlet naming, discovery, the object pipeline, filtering and formatting, variables and operators, common parameters, providers, scripts and functions, remoting basics, and common errors. It supports Windows labs in `06-Operating-System-Security/`. Windows administration tasks are in [[Windows-Administration-Cheat-Sheet]] and event logs in [[Windows-Event-Logs-Cheat-Sheet]].

> [!note]+ Version differences
>
> Windows PowerShell 5.1 is built into Windows and uses .NET Framework. PowerShell 7.x is a separate, open source, cross-platform build. Some cmdlets and parameters differ. Check `$PSVersionTable` in the lab.

## 2. Prerequisites

- A Windows 11 or Windows Server lab machine, or PowerShell 7 on Linux.
- A user account with the rights needed for the task.
- Basic shell concepts from [[Linux-Commands-Cheat-Sheet]].
- Willingness to inspect objects with `Get-Member`.

## 3. Command Summary

| Cmdlet | Purpose | Basic syntax |
|---|---|---|
| `Get-Help` | Show cmdlet documentation | `Get-Help Get-Process -Detailed` |
| `Get-Command` | Discover commands | `Get-Command -Verb Get` |
| `Get-Member` | Inspect object properties and methods | `Get-Process | Get-Member` |
| `Where-Object` | Filter pipeline objects | `Get-Process | Where-Object CPU -gt 10` |
| `Select-Object` | Choose properties | `Get-Process | Select-Object Name,Id` |
| `Sort-Object` | Sort objects | `Get-Process | Sort-Object CPU -Descending` |
| `Measure-Object` | Compute counts and statistics | `Get-Process | Measure-Object` |
| `ForEach-Object` | Act on each object | `Get-Service | ForEach-Object { $_.Name }` |
| `Format-Table` | Display a table | `Get-Process | Format-Table Name,Id` |
| `Export-Csv` | Write objects to CSV | `Get-Process | Export-Csv out.csv -NoTypeInformation` |
| `ConvertTo-Json` | Convert objects to JSON | `Get-Process | Select-Object -First 1 | ConvertTo-Json` |
| `Test-Path` | Check whether a path exists | `Test-Path C:\Lab` |
| `Get-ChildItem` | List items | `Get-ChildItem C:\Lab -Filter *.log` |
| `Invoke-WebRequest` | Make an HTTP request | `Invoke-WebRequest https://lab.example/` |

## 4. Syntax and Parameters

### Cmdlet structure

Cmdlets use a Verb-Noun naming pattern, such as `Get-Process` or `Set-Service`. The verb describes the action and the noun describes the target. `Get-Command -Verb Get` lists commands with that verb. Aliases such as `ls`, `cd`, and `cat` map to cmdlets; `Get-Alias ls` reveals the mapping.

```powershell
Get-Command -Verb Get | Select-Object -First 10 Name
Get-Help Where-Object -Examples
$PSVersionTable.PSVersion
```

### Parameters

Parameters follow the cmdlet name. Named parameters use `-Name value`. Switch parameters have no value, such as `-Recurse`. Positional parameters can be supplied without a name. Common parameters available on most cmdlets include `-Verbose`, `-ErrorAction`, `-WarningAction`, `-WhatIf`, and `-Confirm`.

```powershell
Get-ChildItem -Path C:\Lab -Filter *.log -Recurse -ErrorAction SilentlyContinue
Remove-Item C:\Lab\scratch.txt -WhatIf
```

`-WhatIf` shows what a command would do without doing it, which is valuable when learning destructive commands.

### The object pipeline

Each stage passes objects to the next. `$_` refers to the current object in a script block. `Get-Member` reveals the properties available.

```powershell
Get-Process | Get-Member
Get-Process | Where-Object { $_.WorkingSet -gt 100MB } | Select-Object Name,Id,WorkingSet
```

In PowerShell 7, comparison shorthand such as `Where-Object WorkingSet -gt 100MB` is valid. The script block form works in 5.1 and 7.x.

### Variables and operators

Variables begin with `$`. Comparison operators are textual: `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le`, `-like`, `-match`, `-contains`, and `-not`. Logical operators are `-and`, `-or`, and `-not`. String interpolation works inside double quotes.

```powershell
$labHost = "192.168.56.10"
if ($labHost -eq "192.168.56.10") { "Lab host confirmed" }
$names = @("alpha", "beta")
$names.Count
```

### Formatting versus conversion

`Format-Table` and `Format-List` produce display output intended for humans and should be the last stage of a pipeline. `Select-Object` preserves objects for further processing. `ConvertTo-Json` and `Export-Csv` create data formats suitable for reports.

```powershell
Get-Process | Select-Object Name,Id | ConvertTo-Json -Depth 2
Get-Service | Select-Object Name,Status | Export-Csv C:\Lab\services.csv -NoTypeInformation
```

### Providers

PowerShell providers expose data stores as drives. `Get-PSDrive` lists them. The FileSystem provider exposes `C:`, the Registry provider exposes `HKLM:` and `HKCU:`, and the Certificate provider exposes `Cert:`.

```powershell
Get-PSDrive
Get-ChildItem HKLM:\SOFTWARE\Microsoft -ErrorAction SilentlyContinue
```

### Scripts and execution policy

A script file uses the `.ps1` extension. Execution Policy is a safety setting that controls whether scripts may run; it is not a security boundary. Check it with `Get-ExecutionPolicy` and set it per process in a lab with `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`.

```powershell
Get-ExecutionPolicy -List
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\lab-script.ps1
```

### Remoting basics

`Enter-PSSession` opens an interactive remote session. `Invoke-Command` runs commands on one or more remote lab hosts. Remoting must be enabled and authenticated; use it only on owned systems.

```powershell
Invoke-Command -ComputerName LABHOST -ScriptBlock { Get-ComputerInfo | Select-Object CsName }
```

## 5. Practical Examples

### Example 1 — Find large processes

```powershell
Get-Process | Sort-Object WorkingSet -Descending | Select-Object -First 5 Name,Id,WorkingSet
```

Purpose: list the five processes with the largest working set. Prerequisites: local process read rights. Output: a table with three columns.

### Example 2 — Count services by status

```powershell
Get-Service | Group-Object Status | Select-Object Name,Count
```

`Group-Object` groups objects by a property. `Select-Object` shows the group name and count.

### Example 3 — Check a listener

```powershell
Get-NetTCPConnection -State Listen | Where-Object LocalPort -eq 22 | Select-Object LocalAddress,LocalPort,OwningProcess
```

This shows the process owning a listener. Use `Get-Process -Id PID` to resolve the owner.

### Example 4 — Read a synthetic log file

```powershell
Get-Content C:\Lab\synthetic.log | Select-String -Pattern "denied" | Measure-Object | Select-Object -ExpandProperty Count
```

`Select-String` filters text lines. `Measure-Object` counts them. `-ExpandProperty` returns the value rather than an object wrapper.

### Example 5 — Produce a lab report object

```powershell
$report = [PSCustomObject]@{
    Host  = $env:COMPUTERNAME
    User  = $env:USERNAME
    Time  = Get-Date
}
$report | ConvertTo-Json
```

`[PSCustomObject]` creates an object with named properties. `ConvertTo-Json` emits structured output suitable for a report. All values are synthetic lab facts.

## 6. Output Format

Illustrative output from Example 1:

```text
Name      Id  WorkingSet
----      --  ----------
labapp    1234   201326592
browser   2222   180000000
```

Columns come from `Select-Object`. Illustrative JSON output:

```json
{
  "Host": "LABHOST",
  "User": "labuser",
  "Time": "2026-11-27T10:00:00"
}
```

All names and values are synthetic and were not generated in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `running scripts is disabled` | Execution Policy blocks the script | Use `Set-ExecutionPolicy -Scope Process` in the lab |
| `The term '...' is not recognized` | Typo or module not loaded | Use `Get-Command` to find the correct name |
| `Cannot bind argument to parameter` | Wrong type or null value | Inspect with `Get-Member` and validate input |
| Format output cannot be piped further | `Format-Table` used too early | Move formatting to the last stage |
| Access denied on a registry or log path | Insufficient privilege | Use an authorized elevated session in the lab |
| Remote command fails | Remoting not enabled or authentication issue | Check `Test-WSMan` and lab configuration |
| Empty `Where-Object` result | Wrong property name | Inspect with `Get-Member` |
| CRLF or encoding issues in scripts | Wrong file encoding | Save PowerShell scripts as UTF-8 with BOM when needed |

## 8. Troubleshooting

1. Check the version with `$PSVersionTable`.
2. Discover the command with `Get-Command` and read `Get-Help -Examples`.
3. Inspect the object with `Get-Member`.
4. Test the pipeline one stage at a time.
5. Use `-Verbose` to see what a cmdlet is doing.
6. Use `-WhatIf` before destructive operations.
7. Check execution policy before running a script.
8. Capture errors with `-ErrorAction Stop` and a `try/catch` block when writing scripts.
9. Record commands and output with synthetic data only.

## 9. Security Considerations

- Execution Policy is a convenience control, not a security boundary. Do not rely on it to block determined code.
- Sign scripts in real environments. In a lab, restrict script execution to files you wrote.
- Never store passwords or tokens in scripts. Use secure strings or environment variables.
- `Invoke-WebRequest` and `Invoke-RestMethod` can leak data in URLs and logs. Use HTTPS and synthetic endpoints.
- Deserializing untrusted XML or JSON can be dangerous in older .NET versions. Validate input.
- Remoting expands access. Restrict it to lab hosts and use authentication.
- `Remove-Item` is destructive. Use `-WhatIf` and verify paths.
- Treat cmdlet output as data. Do not pipe untrusted strings into `Invoke-Expression`.

## 10. Related Notes

- [[Windows-Administration-Cheat-Sheet]] — administrative tasks using PowerShell.
- [[Windows-Event-Logs-Cheat-Sheet]] — `Get-WinEvent` queries.
- [[Active-Directory-Cheat-Sheet]] — directory cmdlets.
- [[Bash-Scripting-Cheat-Sheet]] — Linux scripting comparison.
- `Cheat-Sheets/PowerShell-User-Audit-Script.md` — a lab-only script in this folder.

## 11. Scripting Patterns

Another practical detail is parameter validation. Adding `[ValidateSet('Lab','Test')]` to a parameter restricts input to known values and produces a clear error for anything else. `[ValidateRange(1,65535)]` works for port numbers. Validation attributes move checks to the parameter boundary instead of scattering them through the function body.

A note on output: a function should emit objects rather than formatted text. Formatting belongs at the edge of the pipeline, in `Format-Table`, `ConvertTo-Json`, or `Export-Csv`. A function that emits formatted strings cannot be filtered reliably by a caller. This is the single most common difference between a PowerShell script that is pleasant to reuse and one that must be rewritten.

A PowerShell function uses a `param` block for named parameters. Adding `[CmdletBinding()]` enables common parameters such as `-Verbose` and `-ErrorAction`. `Write-Verbose` emits diagnostic output only when `-Verbose` is supplied. This pattern makes a lab script easier to debug without changing normal output.

```powershell
function Get-LabFact {
    [CmdletBinding()]
    param([Parameter(Mandatory)] [string] $Name)
    Write-Verbose "Querying $Name"
    [PSCustomObject]@{ Name = $Name; Value = (Get-Date).ToString("o") }
}
```

Error handling uses `try`, `catch`, and `finally`. Many cmdlets emit non-terminating errors by default. Setting `-ErrorAction Stop` converts them into terminating errors that a `catch` block can handle. `$Error[0]` holds the most recent error record.

```powershell
try {
    Get-Content C:\Lab\synthetic.log -ErrorAction Stop
} catch {
    Write-Warning "Could not read log: $($_.Exception.Message)"
}
```

Comparison with collections is object-based. `-contains` tests whether an array includes a value. `-in` reverses the test. `-match` uses regular expressions and sets the `$Matches` variable. `-like` uses wildcard patterns with `*` and `?`. Choosing the right operator avoids parsing text unnecessarily.

A module groups related functions in a `.psm1` file. `Import-Module` loads it into the session. `Get-Command -Module Name` lists exported commands. Modules are useful for keeping lab scripts organised, but they add complexity; start with plain scripts and move to a module only when reuse demands it.

Before publishing a lab report, remove sensitive values from command history and objects. `Get-History` shows past commands. `Clear-History` removes them from the current session. Never commit a script that contains real credentials, and use environment variables for secrets in any automated workflow.

## References

- [PowerShell Documentation overview](https://learn.microsoft.com/en-us/powershell/scripting/overview) — Microsoft. Fetched 2026-11-27. Confirmed the shell, scripting language, automation platform description, object pipeline, and version monikers.
- [about_Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Get-Help](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-help) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [PowerShell Gallery](https://www.powershellgallery.com/) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
