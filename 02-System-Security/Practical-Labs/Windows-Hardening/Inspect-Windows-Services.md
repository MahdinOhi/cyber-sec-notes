---
title: Inspect Windows Services
aliases:
  - Windows Service Audit
  - Service Hardening Lab
  - Unnecessary Windows Services
tags:
  - system-security
  - windows-hardening
  - services
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Windows Services

> [!info]+ Key idea
>
> Windows services are background programs that often listen on the network, so each one is part of the attack surface. This lab teaches you to inventory services, inspect their configuration and executable paths, identify unnecessary ones, and disable a selected service with a rollback plan.

## Lab Title

Inspect Windows Services and Reduce Attack Surface on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to list services and their status, distinguish the start type from the current running state, find the executable path and account a service runs under, identify candidates for disabling, stop and disable one selected service, and verify the change. You will also confirm that the VM remains manageable after the change.

## Difficulty Level

Intermediate. Disabling the wrong service can break the system or your management channel, so you must inspect dependencies and keep a recovery path.

## Required Knowledge

A Windows service is a long-running program managed by the Service Control Manager, similar to a Linux daemon. Each service has a start type (Automatic, Manual, Disabled) that controls whether it starts at boot, and a current state (Running or Stopped) that describes now. Many services run under a virtual account such as Local System, Network Service, or Local Service, which defines their privileges. A dependency is another service or driver that a service needs to function. Read [[Service-Management]], [[Unnecessary-Services]], and [[Process-and-Daemon-Security]] before this lab.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network, snapshot named `pre-service-lab`.
- An elevated PowerShell terminal.
- Cmdlets `Get-Service`, `Get-CimInstance`, `Set-Service`, and `Stop-Service`, plus `sc.exe` and the Services console (`services.msc`).
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows VM on `192.168.56.0/24`. Only services native to Windows are examined; you will not install third-party software. Take the snapshot before changing any service state. Keep the hypervisor console open, because stopping a service that supports remote management can disconnect you.

## Network and System Architecture

The diagram shows a service running under an account and exposing a network port, with the console as the recovery path.

```mermaid
flowchart TD
    SCM["Service Control Manager"]
    SVC["Candidate service (e.g. Spooler)"]
    ACCT["Service account (Local System)"]
    PORT["Network port or pipe"]
    CONSOLE["Hypervisor console (recovery)"]
    SNAP["Snapshot: pre-service-lab"]
    SCM --> SVC
    SVC --> ACCT
    SVC --> PORT
    CONSOLE --- SCM
    SCM --- SNAP
```

The service account in the diagram matters: a service running as Local System has very high privilege, so a vulnerability in it can have a large impact. Verify each service's account with the commands below.

## Safety Requirements

Do not stop or disable core services such as the RPC service, Windows Event Log, Plug and Play, or anything you do not recognise. Choose a low-impact practice service such as Print Spooler (`Spooler`) only after checking that the VM does not need printing. Keep the console available and take the snapshot first. If you lose management access, use the console to re-enable the service or restore the snapshot. Work only inside the isolated VM.

## Initial System State

Start from the snapshot-ready VM, open elevated PowerShell, and capture the starting service list:

```powershell
Get-Service | Sort-Object Status, Name | Select-Object Status, Name, DisplayName | Format-Table -AutoSize
```

`Get-Service` lists services with their status and display names; `Sort-Object` groups running and stopped ones. This is read-only. Verification: note the number of running services so you can compare after the change.

## Step-by-Step Procedure

1. List all services and identify those set to start automatically.
2. Open the Services console for a visual view of status and start type.
3. Inspect a candidate service's executable path and account with `Get-CimInstance`.
4. Check its dependencies so you understand what it supports.
5. Decide whether the service is unnecessary on this VM.
6. Stop the service for the current session.
7. Set its start type to Disabled so it does not return at boot.
8. Verify status, start type, and that the VM is still manageable.
9. Record the before-and-after state, then restore the service during cleanup.

## Commands and Scripts

```powershell
# Purpose: list services that start automatically and are currently running.
Get-Service | Where-Object { $_.StartType -eq 'Automatic' -and $_.Status -eq 'Running' } |
  Sort-Object Name | Select-Object Name, DisplayName | Format-Table -AutoSize
```

`Where-Object` filters to automatic and running services, which are the ones that will be active after a reboot and therefore contribute to attack surface. `# Example output on Windows 11 23H2 (illustrative): names such as Spooler, EventLog, and Dhcp appear depending on edition.`

```powershell
# Purpose: open the Services management console for visual inspection.
services.msc
```

This launches the graphical console where you can see Name, Description, Status, Startup Type, and Log On As for each service. Double-clicking a service shows its dependencies. No special privilege is needed to view, but changes require administrator rights. Close the console after inspecting.

```powershell
# Purpose: inspect a candidate service's configuration.
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
  Select-Object Name, State, StartMode, PathName, StartName
```

`Get-CimInstance Win32_Service` reads detailed service configuration from Windows Management Instrumentation (WMI). `PathName` is the executable launched by the service, and `StartName` is the account it runs under. A `LocalSystem` account means very high privilege. Verification: confirm the path points to a legitimate Windows binary such as `spoolsv.exe` in `C:\Windows\System32`.

```powershell
# Purpose: list what depends on the candidate service.
sc.exe qc Spooler
sc.exe enumdepend Spooler
```

`sc.exe` is the Service Control command-line tool. `qc` shows configuration including dependencies, and `enumdepend` lists services that depend on this one. If a critical service depends on your candidate, do not disable it. `sc.exe` needs an elevated terminal for some queries.

```powershell
# Purpose: stop and disable the chosen practice service.
Stop-Service -Name 'Spooler' -Force
Set-Service -Name 'Spooler' -StartupType Disabled
```

`Stop-Service` halts the running instance; `-Force` also stops dependent services if allowed, so use it with care. `Set-Service -StartupType Disabled` prevents the service from starting at boot. Both require elevated privileges. Warning: verify you selected the intended service before running these; on the isolated VM this is safe, but on a real host it could remove needed functionality.

```powershell
# Purpose: verify status, start type, and management access.
Get-Service -Name 'Spooler' | Select-Object Name, Status, StartType
Test-NetConnection -ComputerName 127.0.0.1 -Port 3389 -InformationLevel Quiet
```

The first command should report `Stopped` and `Disabled`. The second checks that the Remote Desktop port is still reachable locally, confirming you did not break remote management; on a non-RDP image this may be false, so also confirm you can still run commands in the console. `# Example output on Windows 11 23H2 (illustrative): Spooler Stopped Disabled.`

## Expected Output

Before the change, the candidate service appears as Running with start type Automatic (or Manual). After the change, `Get-Service` reports it Stopped and Disabled. The WMI query shows a legitimate executable path and a service account. Other services remain unchanged and the VM stays manageable. Exact service lists vary between Windows editions, so rely on your own output as evidence; the sample status line is illustrative.

## Technical Explanation

The Service Control Manager is the authority that starts, stops, and tracks services. It distinguishes intent (start type) from reality (current state), which is why both must be addressed: `Stop-Service` changes only the current state, while `Set-Service -StartupType Disabled` changes future behavior. A service left running but disabled would return on the next reboot, and a service stopped but still automatic is only a temporary change.

Inspecting `PathName` and `StartName` matters for security. A service that runs as Local System can access nearly everything on the host, so a flaw in that service can lead to full compromise. An unexpected executable path, especially one under a user profile or a temporary directory, can be a sign of malware that registered itself as a service for persistence. Checking dependencies prevents collateral damage: disabling a service that others rely on can cause those services to fail, which may break management or logging.

Attack surface reduction means removing capability you do not need. Print Spooler is a frequent example on servers because printing is rarely required there and the service has historically been the subject of serious vulnerabilities. The broader method is to inventory, understand role, test removal in a lab, and then include the decision in a baseline, as described in [[Hardening-Methodology]] and [[Attack-Surface-Reduction]]. Detection of malicious service changes is covered in [[Persistence-Detection]], and the corresponding host records appear in [[Inspect-Windows-Event-Logs]].

## Verification Procedure

Confirm the change persisted and nothing critical broke:

```powershell
Get-Service -Name 'Spooler' | Select-Object Name, Status, StartType
Get-Service | Where-Object { $_.Status -eq 'Running' } | Measure-Object | Select-Object Count
Get-CimInstance Win32_Service -Filter "Name='Spooler'" | Select-Object State, StartMode
```

The first command must show Stopped and Disabled. The running-service count should be one less than the baseline you recorded at the start. The WMI query should agree with `Get-Service`. If you cannot sign back in after a reboot, use the console to run `Set-Service -Name 'Spooler' -StartupType Manual; Start-Service -Name 'Spooler'` or restore the snapshot.

## Common Errors

- Using only `Stop-Service` and expecting the service to stay off after reboot.
- Disabling a service without checking dependencies, causing other services to fail.
- Assuming the display name equals the service name; `Get-Service -Name` needs the internal name.
- Forgetting elevated privileges, so `Set-Service` returns access denied.
- Treating a stopped service as harmless when its files and vulnerabilities remain installed.

## Troubleshooting

If `Stop-Service` reports that the service cannot be stopped, check `sc.exe enumdepend` and stop dependents in the correct order, or restore the snapshot. If `Set-Service` is denied, relaunch PowerShell as administrator. If a service re-enables itself after reboot, check for a scheduled task or Group Policy that manages it. If you disabled the wrong service, re-enable it with `Set-Service -Name '<name>' -StartupType Automatic; Start-Service -Name '<name>'` from the console.

## Security Observations

Reducing running services removes both a network target and a privileged code path. Each service also adds patching and logging burden, so the benefit compounds. The limitation is that disabling services changes behavior: printing, discovery, or management features may stop working, which is why changes are tested in a lab and recorded in a baseline. A service that reappears after being disabled is a notable finding because it suggests another mechanism is managing it. This lab complements [[Configure-Windows-Defender-Firewall]], since a disabled service need not be exposed through a firewall rule, and both are part of [[System-Hardening-Automation]] when applied at scale.

## Cleanup Procedure

Re-enable the practice service and restore the snapshot:

```powershell
Set-Service -Name 'Spooler' -StartupType Automatic
Start-Service -Name 'Spooler'
Get-Service -Name 'Spooler' | Select-Object Name, Status, StartType
```

The final command should show Running and Automatic, matching the original state. If the original start type was Manual, set it back to Manual instead. Then shut down the VM and restore the `pre-service-lab` snapshot so no service state carries into the next lab. Do not leave services disabled in the shared VM.

## Questions

1. What is the difference between a service's start type and its current state?
2. Why should you check `PathName` and `StartName` during a service audit?
3. How do dependencies affect the decision to disable a service?
4. Why is Print Spooler a common candidate on servers?
5. Describe the recovery path if you disable a service needed for remote management.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Microsoft Learn: Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Windows services](https://learn.microsoft.com/en-us/windows/win32/services/services) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: sc.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-config) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
