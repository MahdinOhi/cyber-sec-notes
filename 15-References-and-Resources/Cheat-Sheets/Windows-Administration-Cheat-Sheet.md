---
title: Windows Administration Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - administration
  - cmdlets
url: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands
related_modules:
  - 02-System-Security/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# Windows Administration Cheat Sheet

> [!info]+ Key idea
>
> Windows administration is done with Command Prompt tools, PowerShell cmdlets, and graphical snap-ins. PowerShell is preferred for automation because it returns objects that can be filtered and exported.

## 1. Topic and Purpose

A Windows administrator manages users, groups, services, networking, firewall rules, updates, shares, and scheduled tasks. Older commands such as `net`, `netsh`, and `sc` remain available, while PowerShell provides a consistent object-based alternative. This sheet collects the commands most useful in a lab environment and explains their flags.

The purpose is to give the learner a safe working vocabulary before studying hardening in `06-Operating-System-Security/Windows-Security/`. Account and directory topics are in [[Active-Directory-Cheat-Sheet]] and [[User-and-Group-Cheat-Sheet]]; log queries are in [[Windows-Event-Logs-Cheat-Sheet]]; PowerShell fundamentals are in [[PowerShell-Cheat-Sheet]].

> [!warning]+ Elevated privileges
>
> Many administrative commands require an elevated session. Use a local lab virtual machine. Do not apply changes to a work or production machine.

## 2. Prerequisites

- Windows 11 or Windows Server lab machine.
- An account with local administrator rights in the lab.
- Command Prompt and PowerShell available.
- Basic networking from [[TCP-IP-Cheat-Sheet]] and [[IPv4-IPv6-Cheat-Sheet]].

## 3. Command Summary

| Command or cmdlet | Purpose | Basic syntax |
|---|---|---|
| `whoami` | Show current identity | `whoami /groups` |
| `systeminfo` | Show system configuration | `systeminfo` |
| `hostname` | Show the computer name | `hostname` |
| `ipconfig` | Show network configuration | `ipconfig /all` |
| `netstat` | Show connections and listeners | `netstat -ano` |
| `Get-NetTCPConnection` | Object-based connection query | `Get-NetTCPConnection -State Listen` |
| `tasklist` | List processes | `tasklist /v` |
| `Get-Process` | Object-based process query | `Get-Process | Sort-Object CPU -Descending` |
| `sc` | Manage services | `sc query sshd` |
| `Get-Service` | Object-based service query | `Get-Service | Where-Object Status -eq Running` |
| `net user` | Manage local users | `net user labuser` |
| `net localgroup` | Manage local groups | `net localgroup Administrators` |
| `New-LocalUser` | Create a local user in PowerShell | `New-LocalUser -Name labuser -NoPassword` |
| `New-NetFirewallRule` | Create a firewall rule | `New-NetFirewallRule -DisplayName Lab -LocalPort 8080 -Protocol TCP -Action Allow` |
| `schtasks` | Manage scheduled tasks | `schtasks /query /fo LIST` |
| `robocopy` | Robust file copy | `robocopy C:\Lab D:\Backup /E` |
| `sfc` | Verify system files | `sfc /scannow` |

## 4. Syntax and Parameters

### Identity and system information

`whoami` prints the current user. `whoami /groups` lists groups and security identifiers (SIDs). `whoami /priv` lists privileges held by the token. `systeminfo` prints OS version, hardware, hotfixes, and network configuration. `hostname` prints the computer name.

```cmd
whoami /groups
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```

`findstr` is the Command Prompt text filter. PowerShell's `Select-String` is the object-friendly alternative.

### Network configuration

`ipconfig` shows adapters and addresses. `/all` adds DNS, DHCP, MAC address, and lease information. `/flushdns` clears the DNS resolver cache. `/release` and `/renew` manage DHCP leases. `Get-NetIPAddress` returns address objects. `Test-NetConnection` combines DNS, ping, and TCP port checks.

```cmd
ipconfig /all
ipconfig /flushdns
```

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias,IPAddress,PrefixLength
Test-NetConnection -ComputerName 192.168.56.10 -Port 22
```

### Connections and processes

`netstat -ano` shows connections with owning PIDs. `-a` shows all, `-n` uses numbers, and `-o` adds the process ID. `tasklist` lists processes; `/v` adds detail and `/fi` filters. `taskkill /PID number /F` terminates a process, with `/F` forcing termination.

```cmd
netstat -ano | findstr ":22"
tasklist /fi "imagename eq notepad.exe"
```

In PowerShell, `Get-Process`, `Stop-Process`, and `Get-NetTCPConnection` provide objects.

### Services

`sc query SERVICE` shows status. `sc start` and `sc stop` change state. `Get-Service` returns objects; `Start-Service` and `Stop-Service` are the cmdlets. `Get-Service -Name SERVICE | Select-Object -Property *` reveals all properties. Changes require elevation for protected services.

```cmd
sc query Spooler
sc stop Spooler
```

```powershell
Get-Service | Where-Object Status -eq Running | Select-Object Name,DisplayName
```

### Local users and groups

`net user` lists local accounts; `net user USERNAME` shows details; `net user USERNAME *` prompts for a password. `net localgroup` lists groups; `net localgroup Administrators` shows members; `net localgroup GROUP /add USERNAME` adds a member. PowerShell's `Get-LocalUser`, `New-LocalUser`, and `Add-LocalGroupMember` are preferred in 7.x.

```cmd
net user
net localgroup Administrators
```

```powershell
Get-LocalUser | Select-Object Name,Enabled,LastLogon
Add-LocalGroupMember -Group "Users" -Member labuser
```

### Firewall

`netsh advfirewall show allprofiles` displays profiles. `New-NetFirewallRule` creates a rule with a display name, direction, local port, protocol, and action. `Get-NetFirewallRule` lists rules. Lab rules should be narrow and documented.

```powershell
New-NetFirewallRule -DisplayName "Lab 8080" -Direction Inbound -LocalPort 8080 -Protocol TCP -Action Allow
Get-NetFirewallRule -DisplayName "Lab 8080" | Format-List
```

### Scheduled tasks and files

`schtasks /query /fo LIST` lists tasks. `schtasks /create /tn LabTask /tr notepad.exe /sc once /st 10:00` creates a task; use only in the lab. `robocopy SOURCE DEST /E` copies directories including empty ones. `/MIR` mirrors a tree and can delete destination files, so avoid it until the behaviour is understood.

```cmd
schtasks /query /fo LIST | findstr "TaskName"
robocopy C:\Lab D:\LabBackup /E
```

### Repair and update

`sfc /scannow` checks protected system files. `DISM /Online /Cleanup-Image /RestoreHealth` repairs the component store. These can take time and should be used only on a lab machine. Windows Update is managed through Settings or the `PSWindowsUpdate` module in advanced labs.

```cmd
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

## 5. Practical Examples

### Example 1 — Identify the owner of a listening port

```cmd
netstat -ano | findstr "LISTENING"
```

Find the port of interest, note the PID, then run `tasklist /fi "PID eq NUMBER"`. In PowerShell, use `Get-NetTCPConnection` and `Get-Process -Id` in one pipeline.

### Example 2 — List enabled local accounts

```powershell
Get-LocalUser | Where-Object Enabled -eq $true | Select-Object Name,LastLogon
```

This shows accounts that can log on. A disabled account is not necessarily harmless; review group membership too.

### Example 3 — Add a narrow lab firewall rule

```powershell
New-NetFirewallRule -DisplayName "Lab DNS" -Direction Inbound -Protocol UDP -LocalPort 53 -Action Allow
```

Purpose: allow a lab DNS service. Prerequisites: elevated PowerShell. Output: nothing on success; verify with `Get-NetFirewallRule`. Error handling: an existing display name causes a conflict. Security: delete the rule after the lab.

### Example 4 — Copy lab results

```cmd
robocopy C:\LabResults D:\LabArchive\2026-11-27 /E /R:1 /W:1
```

`/R:1` limits retries and `/W:1` sets a one-second wait between retries, which avoids long stalls.

### Example 5 — Gather a system summary

```powershell
[PSCustomObject]@{
  Host    = $env:COMPUTERNAME
  User    = $env:USERNAME
  OS      = (Get-CimInstance Win32_OperatingSystem).Caption
  Time    = Get-Date
} | Format-List
```

This creates a small report object with three named properties. Review property names before publishing a report.

## 6. Output Format

Illustrative `netstat -ano` line:

```text
TCP    0.0.0.0:22     0.0.0.0:0     LISTENING    1234
```

Illustrative `Get-LocalUser` output:

```text
Name     Enabled  LastLogon
----     -------  ---------
labuser  True     11/27/2026 10:00:00 AM
```

All names, addresses, and PIDs are synthetic and were not generated in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| Access is denied | Not elevated | Run an elevated lab session |
| `net user` does not show domain accounts | Local command only | Use Active Directory cmdlets for domain accounts |
| `The service cannot be started` | Dependency or permission issue | Check `sc qc` and the event log |
| Firewall rule not effective | Profile mismatch | Check the active profile with `Get-NetFirewallProfile` |
| `robocopy` exits with code 1 | Files copied successfully | Exit code 1 is success in robocopy, not failure |
| Task not found | Wrong task name or path | List with `schtasks /query` |
| `Get-LocalUser` unavailable | Older PowerShell version | Use `net user` or install the module |
| `sfc` finds corruption it cannot fix | Component store issue | Use DISM in the lab after a backup |

## 8. Troubleshooting

1. Confirm identity with `whoami /groups`.
2. Confirm whether elevation is required and available.
3. Check network settings with `ipconfig /all`.
4. Check listeners with `netstat -ano` or `Get-NetTCPConnection`.
5. Check services with `sc query` or `Get-Service`.
6. Check firewall rules and active profile.
7. Check the Windows event log for service and policy errors, as described in [[Windows-Event-Logs-Cheat-Sheet]].
8. Record the command, output, and lab timestamp.

## 9. Security Considerations

- Use local administrator rights only for the task, then return to a standard account.
- Do not disable User Account Control in a lab unless a specific exercise requires it; document the reason.
- Prefer narrow firewall rules over broad allow rules.
- `net user USERNAME *` prompts securely; avoid passwords on the command line because they appear in history and process listings.
- `robocopy /MIR` deletes destination files. Verify paths before use.
- Scheduled tasks can persist across restarts. Remove lab tasks when finished.
- Do not apply these commands to systems outside the authorized lab.
- Keep a change log so lab changes can be reversed.

## 10. Related Notes

- [[PowerShell-Cheat-Sheet]] — cmdlet and pipeline fundamentals.
- [[Windows-Event-Logs-Cheat-Sheet]] — diagnosing failures through logs.
- [[Active-Directory-Cheat-Sheet]] — domain accounts and groups.
- [[Group-Policy-Cheat-Sheet]] — policy-based configuration.
- [[Sysinternals-Cheat-Sheet]] — deeper process and handle inspection.

## 11. Administrative Workflow

Keep the number of open administrative sessions small. Multiple elevated sessions can hold different working directories and environment variables, which makes results hard to reproduce. Close a session when the task is finished and note the account used for each change.

A useful final check is to compare the state before and after an administrative command rather than trusting the command's success message. A cmdlet can complete without error while the intended setting is overridden by a higher-precedence policy. For domain-joined lab machines, Group Policy may revert a local change at the next refresh.

A repeatable workflow reduces mistakes. Start by recording the current state, make one change, verify the result, and then record the new state. For a service change, the sequence might be `Get-Service`, `Stop-Service`, `Start-Service`, `Get-Service`, with event log review after each step. For a firewall rule, create the rule, list it, test from an authorized host, and remove it when the lab ends.

PowerShell objects support this workflow directly. `Get-Service -Name Spooler | Format-List *` reveals every property before a change. `Set-Service -Name Spooler -StartupType Manual` changes configuration. `Get-Service -Name Spooler | Select-Object Name,Status,StartType` verifies it. Save these commands in a lab report rather than relying on memory.

Command Prompt tools remain useful when PowerShell remoting is unavailable. `netstat -ano` finds a listener, `tasklist /fi` identifies the process, and `sc query` checks service state. Learn both interfaces: an examiner may restrict one of them, and a real console session may offer only the other.

Change documentation should include the hostname, account used, command, timestamp, and result. Add a rollback command where one exists. A firewall rule can be removed by display name; a service startup type can be restored; a local user can be disabled rather than deleted.

Be careful with commands that appear harmless but have broad effects. `net localgroup Administrators /add user` grants significant privilege. `robocopy /MIR` deletes files in the destination. `schtasks /create` establishes persistence across restarts. Each is legitimate in a lab and inappropriate outside it.

Finally, distinguish local from domain administration. The tools in this sheet act on the local machine unless a computer name or domain-aware cmdlet is supplied. Domain-wide change belongs in [[Active-Directory-Cheat-Sheet]] and [[Group-Policy-Cheat-Sheet]].

## References

- [Windows Commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/scripting/overview) — Microsoft. Fetched 2026-11-27.
- [Get-NetFirewallRule](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallrule) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [robocopy documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [NIST SP 800-53 Rev.5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
