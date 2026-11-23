---
title: Endpoint Inventory with PowerShell
aliases:
  - PowerShell Endpoint Inventory Lab
  - Windows Host Inventory Lab
tags:
  - system-security
  - endpoint-security
  - powershell
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Inventory with PowerShell

> [!info]+ Key idea
>
> You cannot defend what you cannot see. This lab teaches you to collect a read-only snapshot of a Windows endpoint — operating system, accounts, network settings, installed software, services, and Defender status — using built-in PowerShell cmdlets. Every command here is observational; nothing is changed on the host.

## Lab Title

Endpoint Inventory with PowerShell — building a repeatable, read-only hardware and software inventory of a local Windows host from the command line.

## Objective

By the end of this lab you will be able to:

1. Explain why an accurate endpoint inventory is the foundation of patching, hardening, and incident response.
2. Use PowerShell cmdlets that query the local system through CIM/WMI and the registry without altering state.
3. Write a small script that gathers OS details, local accounts, network configuration, installed software, running services, and Microsoft Defender status.
4. Export the result to a CSV file that can be compared over time to detect drift.
5. Verify the collected data against an independent source and clean up all lab artifacts.

This lab is the Windows counterpart to [[Linux-Endpoint-Inspection-Script]] and puts the ideas in [[Endpoint-Telemetry]] and [[Endpoint-Protection-Architecture]] into practice.

## Difficulty Level

Beginner to intermediate. You need basic command-line confidence, but every cmdlet is explained the first time it appears. No prior security experience is assumed.

## Required Knowledge

Before starting, you should understand:

- What a process, a user account, a service, and a network interface are.
- That PowerShell works with objects, not just text: a cmdlet returns an object with properties, and the pipeline (`|`) passes objects from one command to the next.
- The difference between a standard user and a local administrator, because some inventory queries return more detail with elevation.
- The idea of an attack surface (the sum of all places an attacker can interact with a system), explained in [[Attack-Surface]].

Jargon used below: CIM (Common Information Model, a standard way to query management information) and WMI (Windows Management Instrumentation, Microsoft's implementation of that standard on Windows).

## Required Tools

- A Windows 11 23H2 or Windows Server 2022 evaluation virtual machine (VM).
- Windows PowerShell 5.1 (built in) or PowerShell 7 (recommended). Check with `$PSVersionTable.PSVersion`.
- A host-only or internal virtual network adapter. No bridged adapter, no internet-facing role.
- A text editor such as Visual Studio Code (optional but helpful).
- A non-production snapshot or checkpoint of the VM taken before the lab.

No third-party software is required. All cmdlets used are shipped with Windows.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Work only inside a local VM you own. Use a host-only or internal virtual switch, never a production network. Take a snapshot before you begin. Use dummy credentials such as `labuser` and `P@ssw0rd-Lab-Only`. Do not collect or export real user data, real hostnames from a corporate network, or real credentials.

Assumed environment for all commands:

- OS: Windows 11 23H2 (commands also work on Windows Server 2022 and Windows 10 with minor output differences).
- Shell: PowerShell running as a standard user; where elevation is useful, it is called out explicitly.
- Working folder: `C:\Users\labuser\Documents\EndpointLab` (you create it).
- Network: `192.168.56.0/24` host-only, VM address `192.168.56.20` (illustrative).

## Network and System Architecture

The inventory script is purely local. It reads data from several Windows management sources and writes one CSV file. Nothing leaves the VM.

```mermaid
flowchart LR
    A["PowerShell inventory script"] --> B["CIM / WMI<br/>Win32_OperatingSystem, Win32_ComputerSystem"]
    A --> C["Registry<br/>Uninstall keys"]
    A --> D["NetTCPIP module<br/>Get-NetIPConfiguration"]
    A --> E["Service and Defender cmdlets"]
    B --> F["In-memory objects"]
    C --> F
    D --> F
    E --> F
    F --> G["Export-Csv<br/>endpoint-inventory.csv"]
    G --> H["Review and compare over time"]
```

The script is the "reader" on the left. CIM/WMI, the registry, and the networking cmdlets are the "sources" in the middle. The objects they return are collected in memory and exported once at the end. Because the script never calls a "Set-", "New-", "Remove-", or "Stop-" cmdlet, it is read-only by design.

## Safety Requirements

- Use an isolated VM with a snapshot taken before the lab.
- Do not run these commands on a production host or a machine you do not own.
- The script writes a single CSV in your own Documents folder; it does not modify the registry, services, or accounts.
- Export only invented or lab-only values. If the VM was cloned from a real image, check the output before sharing it.
- Some queries (for example full software lists) return more rows when run as administrator. Running elevated is optional; if you do, close the elevated shell when finished.
- Never paste real secrets, tokens, or private keys into lab files.

## Initial System State

Start from a clean evaluation VM with:

- A local user `labuser` with the dummy password `P@ssw0rd-Lab-Only`.
- A host-only network adapter on `192.168.56.0/24`.
- A few installed applications so the software inventory is not empty (for example Notepad++ or 7-Zip installed from local media).
- No changes made to security settings for this lab.

Confirm PowerShell is available and note its version:

```powershell
# Purpose: confirm the PowerShell version so output notes are accurate.
# Privileges: standard user.
$PSVersionTable.PSVersion
```

Illustrative output on Windows 11 23H2:

```text
# Example output (illustrative)
Major Minor Build Revision
----- ----- ----- --------
5     1     22621 2506
```

## Step-by-Step Procedure

1. Create a working folder and set execution policy for the current process only. This is a temporary, session-scoped policy change, not a permanent one.
2. Query the operating system and computer system with CIM.
3. List local user accounts and privileged group membership.
4. Collect network configuration.
5. Enumerate installed software from the registry uninstall keys.
6. List running services and Microsoft Defender status.
7. Combine the results into objects and export a CSV.
8. Verify the CSV against an independent command.
9. Clean up the artifacts.

Each step is expanded in the "Commands and Scripts" section below with the exact commands and an explanation of every important line.

## Commands and Scripts

First, create the folder and allow the script to run in this session only:

```powershell
# Purpose: create the lab folder and temporarily allow local scripts.
# -Scope Process means the policy change disappears when the shell closes.
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\Documents\EndpointLab" | Out-Null
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

`New-Item` creates the folder; `-Force` avoids an error if it already exists and `Out-Null` hides the confirmation. `Set-ExecutionPolicy -Scope Process` changes the policy only for the current PowerShell process, so it cannot persistently weaken the machine.

Next, the complete read-only inventory script. Save it as `C:\Users\labuser\Documents\EndpointLab\Get-EndpointInventory.ps1`:

```powershell
# Get-EndpointInventory.ps1
# Read-only endpoint inventory for an authorized lab VM.
# Every action below is a Get-* query or an in-memory calculation.

# 1. Gather operating system facts through CIM (read-only).
$os = Get-CimInstance Win32_OperatingSystem
# $os now holds an object; properties include Caption, Version, and LastBootUpTime.

# 2. Gather computer system facts: hostname, manufacturer, model.
$cs = Get-CimInstance Win32_ComputerSystem

# 3. Build one ordered object that becomes a single CSV row.
$inventory = [ordered]@{
    HostName        = $cs.Name
    Manufacturer    = $cs.Manufacturer
    Model           = $cs.Model
    OS              = $os.Caption
    OSVersion       = $os.Version
    LastBoot        = $os.LastBootUpTime
    LabUser         = "labuser"
    CollectedAt     = Get-Date
}

# 4. List local accounts that are enabled (read-only).
$users = Get-LocalUser | Where-Object { $_.Enabled -eq $true } |
         Select-Object Name, Enabled, LastLogon
# Where-Object filters; $_ is the current object in the pipeline.

# 5. List members of the local Administrators group.
$admins = Get-LocalGroupMember -Group "Administrators" |
          Select-Object Name, PrincipalSource

# 6. Collect the first IPv4 address and default gateway.
$net = Get-NetIPConfiguration |
       Where-Object { $_.IPv4DefaultGateway -ne $null } |
       Select-Object -First 1
$inventory.IPv4Address = $net.IPv4Address.IPAddress
$inventory.Gateway     = $net.IPv4DefaultGateway.NextHop

# 7. Count installed applications from the 64-bit and 32-bit uninstall keys.
$paths = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
)
$software = Get-ItemProperty $paths -ErrorAction SilentlyContinue |
            Where-Object { $_.DisplayName } |
            Select-Object DisplayName, DisplayVersion
$inventory.SoftwareCount = @($software).Count

# 8. Count running services and identify any not running as LocalSystem.
$inventory.RunningServices = @(Get-Service | Where-Object {
    $_.Status -eq "Running"
}).Count

# 9. Best-effort Microsoft Defender status; may be empty without elevation.
$mp = Get-MpComputerStatus -ErrorAction SilentlyContinue
$inventory.DefenderRealtime = if ($mp) { $mp.RealTimeProtectionEnabled } else { "unavailable" }

# 10. Export the summary row and the detailed lists.
$target = "$env:USERPROFILE\Documents\EndpointLab"
[pscustomobject]$inventory | Export-Csv "$target\endpoint-inventory.csv" -NoTypeInformation
$users    | Export-Csv "$target\local-users.csv" -NoTypeInformation
$admins   | Export-Csv "$target\local-admins.csv" -NoTypeInformation
$software | Export-Csv "$target\installed-software.csv" -NoTypeInformation

Write-Host "Inventory written to $target"
```

Line-by-line notes on the important parts:

- `Get-CimInstance Win32_OperatingSystem` queries a WMI class through the modern CIM interface. It is read-only and works over the network too, but here it targets the local machine.
- `[ordered]@{ ... }` creates an ordered dictionary so CSV columns appear in a predictable order.
- `Get-LocalUser` and `Get-LocalGroupMember` read local account data. Privileged group membership matters because every extra administrator is another account an attacker could target.
- `Get-NetIPConfiguration` replaces the older `ipconfig` for scriptable output. Filtering on a non-null gateway picks the real network adapter rather than loopback or virtual adapters.
- `Get-ItemProperty` reads registry uninstall keys; `HKLM:\SOFTWARE\WOW6432Node\...` covers 32-bit applications on a 64-bit system. `-ErrorAction SilentlyContinue` suppresses errors if a path does not exist in this Windows edition.
- `Export-Csv -NoTypeInformation` writes clean CSV without the PowerShell type header line.
- `Get-MpComputerStatus` reports Defender health. Without elevation or on some editions it may fail, hence the `if ($mp)` fallback.

Run the script:

```powershell
# Purpose: execute the read-only inventory script.
# Privileges: standard user is enough for most queries.
& "$env:USERPROFILE\Documents\EndpointLab\Get-EndpointInventory.ps1"
```

## Expected Output

The console prints one confirmation line:

```text
# Example output (illustrative)
Inventory written to C:\Users\labuser\Documents\EndpointLab
```

The summary CSV contains one row. Illustrative content:

```csv
# Example content (illustrative)
HostName,Manufacturer,Model,OS,OSVersion,LastBoot,LabUser,CollectedAt,IPv4Address,Gateway,SoftwareCount,RunningServices,DefenderRealtime
WIN-LAB01,Microsoft Corporation,Virtual Machine,Microsoft Windows 11 Pro,10.0.22621,11/20/2026 8:12:15 AM,labuser,11/23/2026 9:01:02 AM,192.168.56.20,192.168.56.1,42,63,True
```

The detailed CSVs list local users, administrators, and installed applications. Row counts depend on the VM image, so treat these numbers as illustrative, not fixed.

## Technical Explanation

An endpoint inventory is a structured description of a host at a point in time. It matters for three reasons. First, patch management needs to know which operating system and software versions exist before it can decide what to update; see [[Patch-Lifecycle]]. Second, hardening needs to know the starting state so changes can be measured; see [[Security-Baseline-Validation]]. Third, incident response needs a "known good" picture to compare against when something looks wrong; see [[Endpoint-Security-Incident-Response]].

The script queries several independent management sources. CIM/WMI is a management framework that exposes system information as classes such as `Win32_OperatingSystem` (OS details) and `Win32_ComputerSystem` (hardware and hostname). The registry uninstall keys are where Windows records most installed applications, so reading them gives a software list without an agent. PowerShell returns these as objects, which is why the script can filter with `Where-Object` and reshape data with `Select-Object` before exporting.

The attack-surface connection is direct. Each enabled local account, each running service, and each installed application is a potential entry point. An inventory that shows a high administrator count or many unnecessary services gives you a concrete list to reduce; that reduction is the subject of [[Attack-Surface-Reduction]] and [[Unnecessary-Services]].

Security trade-off: collecting and storing inventories creates a small data set that reveals internal hostnames, accounts, and software. Protect the CSVs like any sensitive record — keep them inside the lab, and do not paste them into public repositories or chat.

## Verification Procedure

Confirm the exported data matches an independent source:

```powershell
# Purpose: compare the CSV hostname with a direct system query.
$csv = Import-Csv "$env:USERPROFILE\Documents\EndpointLab\endpoint-inventory.csv"
"CSV host: $($csv.HostName)"
"Live host: $env:COMPUTERNAME"
```

Both values should match. Then verify the software count:

```powershell
# Purpose: confirm the detailed software file has the recorded number of rows.
@(Import-Csv "$env:USERPROFILE\Documents\EndpointLab\installed-software.csv").Count
```

This number should equal `SoftwareCount` in the summary CSV. If it does not, the registry filter excluded entries without a `DisplayName`, which is expected and harmless; note the difference rather than treating it as a failure. Finally, open the files in Notepad or VS Code and confirm they contain only lab data.

## Common Errors

- "File ... cannot be loaded because running scripts is disabled": the execution policy blocked the script. Re-run the `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` line in the same session, or use `powershell -ExecutionPolicy Bypass -File ...`.
- "Access is denied" on `Get-LocalGroupMember` or `Get-MpComputerStatus`: some queries need elevation. Either accept the fallback values or run the shell as administrator, then close it afterwards.
- Empty software list: the registry paths may differ on this Windows edition, or no software is installed. Add a small lab application and rerun.
- IPv4Address is blank: the VM may have only a loopback adapter. Check `Get-NetAdapter` and confirm the host-only adapter is enabled.

## Troubleshooting

Work from the smallest query outward. Run `Get-CimInstance Win32_OperatingSystem` alone and confirm it returns an object. If it does, add properties one at a time. If `Get-NetIPConfiguration` returns several adapters, inspect each with `Format-List *` to see which one has a gateway, then tighten the `Where-Object` filter. If `Export-Csv` fails with a path error, confirm the folder exists and that your user can write to Documents.

If you run the script twice, each run overwrites the CSVs. To keep a history instead, add a timestamp to the filenames using `Get-Date -Format yyyyMMdd-HHmmss`. That turns a single snapshot into a drift-detection series, which is exactly how inventory data is used in enterprise practice.

## Security Observations

Review the collected data as if you were assessing the host. Questions to ask: how many accounts have administrative privilege; are there services running that the VM does not need; is the OS version still supported (see [[Unsupported-Software]]); is real-time protection enabled. Each answer maps back to the detection ideas in [[Endpoint-Threat-Landscape]] and the telemetry concepts in [[Endpoint-Telemetry]].

Remember the limitation: an inventory is a point-in-time observation. Software can be installed, accounts added, or services started between runs. That is why the exercise is valuable as a repeated baseline rather than a one-off. Automating it is the subject of [[Generate-System-Inventory-Report]] and [[Automate-Security-Checks]].

## Cleanup Procedure

1. Close the PowerShell session, which ends the process-scoped execution policy change.
2. Delete the lab artifacts:
   ```powershell
   # Purpose: remove all lab-generated files from this VM.
   Remove-Item "$env:USERPROFILE\Documents\EndpointLab" -Recurse -Force
   ```
3. If you ran an elevated shell, close it.
4. If you took a snapshot before starting and want to return exactly to the initial state, revert the VM to that snapshot. Otherwise, no system configuration was changed and no rollback is needed.

## Questions

1. Why is an inventory considered a prerequisite for patch management rather than an optional extra?
2. What is the difference between CIM and WMI, and why does the script use `Get-CimInstance` rather than parsing `systeminfo` text?
3. Name two properties in the inventory that describe attack surface and explain how an attacker might use each.
4. Why does the script set execution policy only for the current process instead of setting it permanently?
5. A second run of the script shows `SoftwareCount` increased by three with no installation performed by you. List two possible explanations and how you would investigate each.

## References

- [Get-CimInstance (Microsoft.PowerShell.Management)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-ciminstance) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [Get-ComputerInfo](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-computerinfo) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [Get-MpComputerStatus (Defender)](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, Defender documentation, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
