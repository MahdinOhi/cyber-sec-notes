---
title: Windows Update
aliases:
  - Windows Update Commands
  - Patching Windows Systems
  - Hotfix and KB Verification
tags:
  - system-security
  - patch-management
  - windows
  - updates
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Update

> [!info]+ Key idea
>
> Windows Update delivers quality, feature, driver, and emergency fixes, identified by KB numbers. On a single machine you can scan and install through Settings or commands, and you verify the result with `Get-HotFix` or a CIM query.

## Scope and assumptions

This note assumes Windows 11 23H2 or Windows Server 2022 in a lab or standalone context. Managed fleets use Windows Update for Business, WSUS, or Intune, which are covered in [[Windows-Update-for-Business]]. Examples use fictional KB numbers and invented output; they illustrate format, not real updates.

## Types of Windows updates

Windows as a service delivers several update categories.

- Quality updates: monthly cumulative updates containing security and reliability fixes. They are cumulative, so the latest includes earlier fixes.
- Feature updates: larger twice-yearly upgrades that move the system to a new Windows version, such as 23H2 to 24H2.
- Out-of-band updates: emergency releases outside the monthly cycle for urgent problems ([[Emergency-Patching]]).
- Driver updates: fixes for hardware drivers, sometimes optional.
- Definition updates: frequent Microsoft Defender signature updates.
- Microsoft product updates: fixes for other Microsoft software delivered through the same channel.

Understanding the categories matters for prioritisation: a cumulative quality update can close many CVEs at once, while a feature update is a major change requiring a project plan ([[Operating-System-Updates]]).

## Settings and policy basics

On a standalone machine, update behaviour is controlled in Settings under Windows Update. Key options include Windows Update settings, active hours (a period when the device is in use and restarts are avoided), and advanced options such as whether to receive updates for other Microsoft products.

In an organisation, policy controls these settings through Group Policy or Mobile Device Management. Examples include:

- Configure Automatic Updates: whether updates are downloaded and installed automatically and on what schedule.
- No auto-restart with logged on users: prevents an automatic restart while someone is signed in.
- Specify deadline for automatic Updates and restart: forces a restart after a grace period.
- Select when Quality Updates are received: defers quality updates by a number of days.
- Select when Feature Updates are received: defers feature updates and selects a servicing profile.

These are the building blocks of Windows Update for Business ([[Windows-Update-for-Business]]).

## Scanning, downloading, and installing from the command line

### UsoClient

`UsoClient` is an undocumented command-line tool that talks to the Update Session Orchestrator, the component that manages update scans and installation. Because it is undocumented, its available options can change between Windows versions, and it should not be the foundation of a production process.

```powershell
# Windows (undocumented; illustrative)
UsoClient StartScan
UsoClient StartDownload
UsoClient StartInstall
UsoClient RestartDevice
```

Purpose and meaning:

- `StartScan` begins a scan for available updates.
- `StartDownload` downloads updates found by the scan.
- `StartInstall` installs downloaded updates.
- `RestartDevice` triggers a restart if one is pending.

Privileges: an elevated command prompt or PowerShell session is usually required. There is little structured output; verification is done by checking the update history or `Get-HotFix`.

An older command, `wuauclt /detectnow`, was used in Windows 7 and 8. It is deprecated and unreliable on modern Windows; prefer `UsoClient` in a lab or management tooling in production.

### PSWindowsUpdate and Get-WindowsUpdate

`Get-WindowsUpdate` is not a built-in Windows cmdlet. It comes from the PSWindowsUpdate module, published in the PowerShell Gallery.

```powershell
# Install the module from the PowerShell Gallery (illustrative)
Install-Module -Name PSWindowsUpdate -Scope CurrentUser

# List applicable updates (illustrative)
Get-WindowsUpdate
# ComputerName Status KB        Size Title
# ------------ ------ --        ---- -----
# LABPC        -      KB5034121 45MB  2026-11 Cumulative Update for Windows 11

# Install a specific update (illustrative)
Install-WindowsUpdate -KBArticleID KB5034121 -AcceptAll -AutoReboot
```

Purpose and flags:

- `Install-Module` downloads the third-party module; `-Scope CurrentUser` avoids needing administrator rights for the installation itself.
- `Get-WindowsUpdate` scans and lists applicable updates.
- `Install-WindowsUpdate` installs updates. `-KBArticleID` narrows to one update, `-AcceptAll` approves the installation, and `-AutoReboot` allows a restart.
- `Remove-WindowsUpdate` can uninstall updates where possible.

Privileges: installing updates requires administrator rights.

> [!warning]+ PSWindowsUpdate is third-party software
>
> Only obtain it from the official PowerShell Gallery, verify the publisher, and review it before use on managed systems. Do not assume it is present on servers. It is useful for labs and ad hoc administration, not as the backbone of an enterprise update strategy.

Common errors: `Install-Module` may fail if the PowerShell Gallery is unreachable or the execution policy blocks scripts; update installation may fail if another update is pending a restart. Verify with `Get-HotFix`.

## Verifying installed updates: Get-HotFix

`Get-HotFix` is a built-in cmdlet that lists updates installed on a computer.

Syntax: `Get-HotFix [-Id <KB>] [-ComputerName <name>]`

Privileges: local reads need no elevation; remote reads require appropriate credentials and firewall access.

```powershell
# Windows 11 / Server 2022 (illustrative output)
Get-HotFix | Select-Object -First 5 HotFixID, InstalledOn, Description
# HotFixID   InstalledOn  Description
# --------   -----------  -----------
# KB5034121  11/23/2026   Update
# KB5033118  10/12/2026   Update
# KB5032278  9/14/2026    Update
```

To check one specific update:

```powershell
# Illustrative
Get-HotFix -Id KB5034121
# Source  Description  HotFixID  InstalledBy           InstalledOn
# ------  -----------  --------  -----------           -----------
# LABPC   Update       KB5034121 NT AUTHORITY\SYSTEM   11/23/2026 12:00:00 AM
```

If the KB is absent, PowerShell returns `Get-HotFix : No hotfixes found matching the specified criteria`. That is the signal to investigate: the update was not installed, or a later cumulative update superseded it. Confirm supersession with the Microsoft Security Response Center (MSRC) advisory.

## Verifying with WMI: Get-CimInstance, Get-WmiObject, and wmic

Windows stores installed quick fix engineering (QFE) updates in the `Win32_QuickFixEngineering` WMI class.

```powershell
# Modern CIM query (illustrative)
Get-CimInstance Win32_QuickFixEngineering |
    Select-Object HotFixID, InstalledOn |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 5
# HotFixID   InstalledOn
# --------   -----------
# KB5034121  11/23/2026 0:00:00
```

`Get-WmiObject Win32_QuickFixEngineering` is the older cmdlet with similar output. `Get-CimInstance` is preferred on modern Windows because it uses the newer Common Information Model infrastructure and is the direction Microsoft has taken.

The deprecated `wmic qfe list` command produces a plain-text table and is included here so you can recognise it in older guides:

```powershell
# Deprecated; shown for recognition only (illustrative)
wmic qfe list full /format:table
```

WMIC is deprecated and removed from recent Windows releases. Do not build new processes on it.

## Reboot handling

Many Windows security updates require a restart to become effective. A host can show a KB as installed while remaining vulnerable until the restart completes. This is a common verification trap.

Check for pending reboots with registry indicators:

```powershell
# Illustrative pending-reboot checks
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending"
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired"
# True
```

A `True` result means a restart is pending. Other indicators include the Pending File Rename Operations registry value and the Windows Update RebootRequired key. Dedicated modules such as PSWindowsUpdate provide a `Get-PendingReboot` function that checks several indicators at once.

To restart from the command line in a controlled lab:

```powershell
# Restart immediately (illustrative; disruptive)
Restart-Computer -Force
```

> [!warning]+ Restart-Computer interrupts users and services
>
> Use it only inside a maintenance window and after warning stakeholders. In production, rely on update policies with active hours and deadlines so restarts are predictable.

Active hours tell Windows when the device is usually in use, so automatic restarts avoid that period. Deadline policies set a point after which a restart is enforced. Together they balance availability with the need to make fixes effective.

## Update history and logs

Windows records update activity in several places:

- Settings > Windows Update > Update history shows installed updates and any failures.
- `Get-HotFix` lists installed updates but not all details of the installation.
- The Windows Update log can be produced with `Get-WindowsUpdateLog`, which consolidates trace files into a readable text file.

```powershell
# Generate the Windows Update log (illustrative)
Get-WindowsUpdateLog
# WindowsUpdate.log written to the current directory
```

This is useful when an update fails with a cryptic error code, because the log shows the underlying failure.

## Windows Update services and components

When scanning or installation fails, the underlying services are the first place to look. Windows Update relies on several background services:

- Windows Update service (`wuauserv`): coordinates detection and installation.
- Background Intelligent Transfer Service (`bits`): transfers update files.
- Cryptographic Services (`cryptsvc`): verifies update signatures.
- Update Orchestrator service (`UsoSvc`): manages the scan, download, and install workflow used by `UsoClient`.

```powershell
# Check the state of update-related services (illustrative)
Get-Service wuauserv, bits, cryptsvc, UsoSvc |
    Select-Object Name, Status, StartType
# Name     Status  StartType
# ----     ------  ---------
# wuauserv Running Automatic
# bits     Running Manual
# cryptsvc Running Automatic
# UsoSvc   Running Manual
```

If a service is stopped, start it with `Start-Service <name>` after confirming why it stopped. Restarting these services or clearing the update cache are common repair steps, but they change system state and should be done in a maintenance window with a restore point. Privileges: administrator. Verification: after repair, run a scan and confirm with `Get-HotFix` that the expected KB is present.

> [!warning]+ Clearing the update cache is destructive
>
> Deleting the contents of `C:\Windows\SoftwareDistribution` forces Windows to rebuild its update history and cache. It can remove the record of previously installed updates from the local view. Use it only when other fixes fail, and keep the advisory and `Get-HotFix` evidence you already collected.

## Security analysis

- Unpatched Windows systems are frequent targets because exploits for known KBs are widely available.
- Cumulative updates simplify patching but mean that declining one update can leave many CVEs open.
- Running updates from untrusted sources or third-party updaters can introduce malware.
- Pending reboots create a false sense of security: the update appears installed but is not active.
- Local administrator rights are required to install updates, so limiting who has those rights reduces the chance of unauthorized or accidental changes.

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| Update fails with an error code | Corrupted update cache, network, or disk space | Check the Windows Update log; ensure free disk space; retry |
| Update installs but vulnerability remains | Reboot pending or superseded KB | Check pending reboot; confirm supersession with MSRC |
| Get-HotFix returns no match | KB not installed or wrong ID | Re-check the advisory and the exact KB number |
| Scan finds nothing | Service stopped or policy defers updates | Check the Windows Update service and applicable policy |
| Module not found | PSWindowsUpdate not installed | Install from the official PowerShell Gallery |

## Summary

Windows Update delivers cumulative quality fixes, feature upgrades, drivers, and emergency updates. On a single machine, `UsoClient` can trigger scanning and installation in a lab, while the third-party PSWindowsUpdate module provides `Get-WindowsUpdate` and `Install-WindowsUpdate` with useful flags. Verification uses the built-in `Get-HotFix` and `Get-CimInstance Win32_QuickFixEngineering`, with `Get-WmiObject` and `wmic qfe` appearing in older documentation. Reboot handling through active hours, deadlines, and pending-reboot checks is essential because an update is not effective until the system restarts.

## References

- [Microsoft Learn: Get-HotFix](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-hotfix) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows Update overview](https://learn.microsoft.com/en-us/windows/deployment/update/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows Update Agent API](https://learn.microsoft.com/en-us/windows/win32/api/wuapi/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Configure Automatic Updates](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update) — Microsoft, current. Accessed 2026-11-23.
