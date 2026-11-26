---
title: Windows Privilege Escalation
aliases:
  - Windows Local Privilege Escalation
  - Windows Privilege Escalation Methodology
tags:
  - penetration-testing
  - privilege-escalation
  - windows
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Windows Privilege Escalation

> [!info]+ Key idea
>
> Windows privilege escalation is the authorized analysis of how a process can obtain a stronger access token or influence a process that already holds one. Most paths come from token privileges, group membership, service configuration, registry permissions, scheduled tasks, library loading, or directory delegation.

> [!warning]+ Authorization boundary
>
> Use only a local Windows evaluation virtual machine, an isolated lab domain, or a system with written permission. Do not collect real credentials, disable security products, or clear logs on any system.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, registry paths, and output shapes are illustrative and were not executed on a live host.

This note is the Windows hub for Module 07. It introduces the access token model, lists the major path classes, and gives a workflow built on native commands. Deep token architecture belongs in [[Windows-Security-Token-Model]] and in `06-Operating-System-Security/`. Individual mechanisms have their own notes: [[Windows-Token-Privileges]], [[Windows-Services-PE]], [[Windows-Registry-Permissions]], [[Unquoted-Service-Paths]], [[DLL-Search-Order-Issues]], [[Scheduled-Task-Misconfigurations-Windows]], [[Active-Directory-Privilege-Escalation-Concepts]], and [[Container-Privilege-Boundaries]].

## 1. Fundamentals

### The access token

Windows creates an access token at logon. The token describes who the user is and what the user may do. It contains a user security identifier (SID), SIDs for groups, a set of privileges, an integrity level, and other attributes. Every process started by that user receives a copy or a variant of the token. Permission checks compare the token with a security descriptor on the object being accessed.

A security identifier is a variable-length value that uniquely identifies a user, group, or computer account. Well-known SIDs identify built-in groups such as Administrators. A privilege is an account right such as `SeDebugPrivilege` or `SeShutdownPrivilege`, distinct from an ordinary permission on a file. An integrity level is a mandatory trust label such as Low, Medium, High, or System.

### Security descriptors

Every securable object has a security descriptor. It records the owner, a discretionary access control list (DACL), and a system access control list (SACL). The DACL grants or denies rights to trustees identified by SID. The SACL defines which access attempts are audited. A null DACL allows everyone. An empty DACL allows no one. Confusing the two is a common student error.

### User Account Control

User Account Control (UAC) gives an administrator two tokens at logon. A filtered token with medium integrity is used for ordinary work. A full token with high integrity is available when the user confirms an elevation prompt. Many escalation analyses are really questions about whether a process obtained the full token without the expected prompt. UAC is a convenience and a boundary, not a complete security product.

### Common path classes

Windows local escalation paths fall into familiar groups.

- Token privileges. An account holds `SeImpersonatePrivilege`, `SeDebugPrivilege`, or another right that enables a stronger context. [[Windows-Token-Privileges]].
- Services. A service runs as LocalSystem with a writable binary or writable configuration. [[Windows-Services-PE]].
- Registry. A key that controls a service or startup action is writable by a standard user. [[Windows-Registry-Permissions]].
- Unquoted paths. A service binary path contains spaces and no enclosing quotes, so Windows tries intermediate paths. [[Unquoted-Service-Paths]].
- Library loading. An application loads a dynamic-link library (DLL) from a directory the user controls. [[DLL-Search-Order-Issues]].
- Scheduled tasks. A task runs with high privilege but its action target is writable. [[Scheduled-Task-Misconfigurations-Windows]].
- Directory delegation. An account holds rights over directory objects. [[Active-Directory-Privilege-Escalation-Concepts]].
- Containers. A container runs with host mounts or elevated privileges. [[Container-Privilege-Boundaries]].

## 2. Core theory

### The Windows token model diagram

The diagram shows how a logon becomes an access decision. Each stage narrows or expands what the process can do.

```mermaid
flowchart TD
  A["User logon"] --> B["Access token created"]
  B --> C["User SID and group SIDs"]
  C --> D["Privileges assigned"]
  D --> E["Integrity level set"]
  E --> F["Process uses token"]
  F --> G["Security descriptor check"]
  G --> H["Allowed or denied access"]
```

At logon, the Local Security Authority creates a token. The token carries the user SID and group SIDs. Privileges are assigned from policy. An integrity level is attached. When a process requests access to an object, Windows compares the token with the object's security descriptor. In a standard user session the token has medium integrity. An elevated administrator token has high integrity. Mandatory integrity control prevents a lower integrity subject from writing to a higher integrity object even when the discretionary list would allow it.

### Primary and impersonation tokens

A primary token represents a process. An impersonation token represents another identity for a thread. Services and server applications use impersonation to act as a client. If a service can impersonate a privileged client, or if a standard user can cause a service to impersonate at a high level, a boundary failure exists. Impersonation levels include anonymous, identify, impersonate, and delegate. The delegate level allows the token to be used on other systems, so it is especially sensitive.

### Integrity levels and mandatory policy

Mandatory integrity control adds a label to subjects and objects. By default, a lower integrity process cannot write to a higher integrity object. The check happens before the discretionary check. This explains why some writes fail even though `icacls` appears to grant access. It also explains why a process at medium integrity cannot inject into a high integrity process without a privilege such as `SeDebugPrivilege`.

### Why services are central

Windows services often run as LocalSystem, a highly privileged built-in account. A flaw in a service affects its powerful context. Service configuration lives in the registry under `HKLM\SYSTEM\CurrentControlSet\Services\`. The `ImagePath` value names the executable. The `ObjectName` value names the account. If a standard user can write the executable or change `ImagePath`, the user controls what LocalSystem runs. If the path contains spaces and is unquoted, Windows may execute a different program at an intermediate path.

### Registry as configuration

The registry is a hierarchical database of keys and values. Many keys control privileged behavior: service definitions, autorun entries, Windows Installer policy, and Local Security Authority settings. A permission error on such a key becomes a privilege issue. `reg query` reads values. PowerShell `Get-Acl` and `icacls`-style analysis of registry keys shows who can write them.

## 3. Technical internals

### Reading the token with whoami

Illustrative lab commands:

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /user
whoami /groups
whoami /priv
whoami /all
```

`whoami /user` prints the account name and SID. `whoami /groups` prints group SIDs, group attributes, and the mandatory integrity level. `whoami /priv` prints privileges with a state of Enabled, Disabled, or Enabled by default. `whoami /all` combines all three views. Interpretation focuses on enabled privileges and group membership that is unusual for a standard user. A disabled privilege cannot be used until enabled, and enabling it may require the right to do so. Record the state exactly.

Expected output is a table. Common errors include the command being unavailable in very old builds, or output being long enough to truncate in a terminal. Use `-outputfile`-style redirection in a lab if needed. Limitations include cached group membership after a group change; a new logon may be required.

### Reading security descriptors

Illustrative commands:

```powershell
# Illustrative commands. NOT_TESTED on a live host.
icacls "C:\Lab\Service"
Get-Acl -Path "C:\Lab\Service" | Format-List
reg query "HKLM\SYSTEM\CurrentControlSet\Services\LabSvc"
Get-ItemProperty -Path "HKLM\SYSTEM\CurrentControlSet\Services\LabSvc" -Name ImagePath,ObjectName
```

`icacls` prints file and folder access control entries. `Get-Acl` returns a richer object with owner and access rules. `reg query` reads registry values. `Get-ItemProperty` reads named values such as `ImagePath` and `ObjectName`. Interpretation: look for write rights granted to Users, Authenticated Users, or a lab account on a path or key that a privileged process uses. A `BUILTIN\Users:(OI)(CI)M` entry means modify rights for the Users group with inheritance. That is significant if the folder holds a service binary.

Limitations include hidden access through group membership and deny entries that override grants. Use the effective access tools in a lab to confirm. Deny entries take precedence in Windows access checks.

### Processes and command lines

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Process | Select-Object Id,ProcessName,Path
Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,CommandLine
Get-CimInstance Win32_Service | Select-Object Name,PathName,StartName,State
```

These queries show process identifiers, binaries, parent relationships, command lines, and service configuration. A service with `StartName` of `LocalSystem` and a `PathName` in a user-writable folder is a candidate. A process whose parent is unexpected is also worth investigation. Some queries require elevation; an access denied result is a normal limitation to record.

### DLL search order concepts

Windows resolves a DLL name through a documented search order. Depending on build and settings, it may look in the application folder, system folders, the current working directory, and directories in the `PATH` variable. Safe Dynamic-link library search mode changes the order and reduces risk. Known DLLs are loaded from a protected list. A vulnerable application calls a DLL by name without an absolute path and loads an attacker-influenced copy from a searched directory. [[DLL-Search-Order-Issues]] covers the full model and a harmless lab proof.

## 4. Practical implementation

### Lab preparation

Use a local Windows evaluation virtual machine in an isolated network. Create two fictional standard accounts. Install a lab-only service with a deliberately relaxed access control entry and a scheduled task with a writable action script. Take a snapshot. Do not join the machine to a production domain. Do not install or run real credential-harvesting tools.

### Step-by-step workflow

1. Record the operating system build.
   ```powershell
   Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber
   ```
2. Record identity, groups, and privileges with `whoami /all`.
3. List local users and groups with `Get-LocalUser` and `Get-LocalGroupMember`.
4. List processes and services with the CIM queries above.
5. Inspect service registry keys and file permissions on service binaries.
6. Inspect scheduled tasks with `schtasks /query /fo LIST /v` or `Get-ScheduledTask`.
7. Check unquoted service paths by reading `ImagePath` values.
8. Check writable directories in `PATH` with PowerShell.
   ```powershell
   $env:PATH -split ';'
   ```
9. Check registry keys that control startup and installation policy.
10. Form hypotheses, validate with harmless markers in the lab, record evidence, restore the snapshot.

### Safe validation pattern

Use a text marker. For a writable service binary, place a harmless replacement in the lab that writes a marker file to a protected folder when the service starts. For a scheduled task, edit the lab script to create a marker. For a registry issue, create a marker under a test value rather than changing a real policy. Verify the marker and the identity that created it. Remove everything afterward.

### Expected output and interpretation

Expected output from `whoami /priv` is a privilege table. A privilege marked Enabled is available now. Disabled means it can potentially be enabled but is not active. Interpretation must consider the account and the scenario: some privileges are normal for service accounts. Expected output from `icacls` is a list of trustees and rights. The key judgment is whether a trustee that the current user controls has write access to something a privileged process trusts.

### Common errors

- Treating `Enabled by default` as enabled. It is a different state.
- Ignoring integrity levels. A write may fail because of mandatory policy.
- Reading a service path without checking who can write its folders.
- Assuming all tasks run as SYSTEM. Check the task principal.
- Forgetting that group changes may need a new logon session.

## 5. Advanced practice

### Active Directory labs

In an authorized lab domain, review group membership, delegated object rights, and certificate template permissions. [[Active-Directory-Privilege-Escalation-Concepts]] explains the concepts. Never enumerate a real production directory without written scope. Keep the lab domain isolated.

### Tool-assisted enumeration

[[WinPEAS-and-Seatbelt]] explains what WinPEAS and Seatbelt check and how to interpret their results. These tools collect a wide range of facts quickly. They also create many artifacts and may trigger endpoint detection. Use them in the lab or under explicit rules of engagement. Treat every result as a lead to verify with native commands.

### Automation boundaries

A PowerShell collection script should perform read-only checks and stop. Do not add automatic state changes. Use absolute paths for any tool it invokes, because a user-controlled `PATH` entry is itself a path class. Store output with timestamps. Keep the script in the lab, not on a shared drive.

### Remediation trade-offs

Removing a privilege from a service account can break a backup or monitoring agent. Restricting registry keys can break installation workflows. Test changes in a lab snapshot first. Prefer managed service accounts, dedicated accounts with narrow rights, and explicit absolute paths. Verify function after each change.

## Detection

Watch for a standard user acquiring a high integrity token, a service binary changing, a new service with a suspicious path, registry writes to service keys or autorun locations, a scheduled task created outside a change window, and a privileged process loading a DLL from a user-writable folder. Sysmon process creation events with parent command lines are useful because they show the chain. Windows event logs record service installation and task creation. Send logs to a collector so host-local records cannot be erased. Baseline normal administrative tools before writing alerts. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Remove unnecessary privileges from accounts. Keep users out of administrative groups. Protect service binaries and registry keys with strong access control lists. Quote every service path and use absolute paths in code. Enable safe DLL search mode and load libraries by full path. Set scheduled tasks to run with the least privileged account that works. Keep the operating system patched. Enable UAC and avoid bypassing it. Use managed service accounts where practical. Review container runtime privileges. Full guidance is in [[Mitigation-and-Hardening-PE]].

## Cleanup

Delete marker files and test accounts. Restore service binaries, registry values, and task definitions from the snapshot. Remove any copied tools. Confirm that Windows Defender and other security products are in their original state. Keep only required evidence. Record any unreverted change and escalate it according to the engagement rules.

## Summary

Windows escalation analysis starts with the access token, then examines services, registry permissions, scheduled tasks, library loading, and directory delegation. Read identity and privilege state first, then check who can write what a privileged process trusts. Validate with harmless markers in an authorized lab, capture evidence, and restore the machine.

## Native command quick reference

| Command | Purpose in this module | Interpretation focus |
|---|---|---|
| `whoami /user` | Current account and SID | SID stability and built-in identities |
| `whoami /groups` | Group SIDs and integrity level | Enabled groups and mandatory level |
| `whoami /priv` | Token privileges and state | Enabled versus disabled privileges |
| `whoami /all` | Combined token view | Consistent identity across all three |
| `Get-LocalUser` | Local accounts and state | Enabled status and last logon |
| `Get-LocalGroupMember` | Group membership | Unexpected members in powerful groups |
| `Get-CimInstance Win32_Service` | Service path and account | Path location and start name |
| `schtasks /query /fo LIST /v` | Scheduled task definitions | Task principal and action path |
| `reg query` | Registry values | Service and startup keys |
| `icacls` | File and folder rights | Write rights for broad groups |
| `Get-Acl` | Owner and access rules | Inheritance and deny entries |
| `Get-NetTCPConnection` | Local listeners | Loopback-only services |

Use these commands in the order shown. Identity first, then accounts and groups, then processes and services, then permissions on what those processes trust. A result without context is not a finding. For example, `whoami /priv` output is only meaningful when the account and its role are known.

## Practice questions for the lab

1. Run `whoami /all` in the lab and explain the difference between a privilege that is enabled and one that is disabled.
2. Identify the integrity level in the groups output and explain what writes it would block.
3. Find a service running as LocalSystem and record its binary path and the rights on its folder.
4. Use `Get-ScheduledTask` to find a task whose action path sits in a writable folder.
5. Explain why a Windows deny entry takes precedence over an allow entry.
6. Describe the evidence needed to show that a standard user caused a privileged action.

## Registry and task checks in the lab

Two checks deserve extra detail because they appear in many paths. First, service keys live under `HKLM\SYSTEM\CurrentControlSet\Services\`. The `ImagePath` value names the executable and `ObjectName` names the account. Read both with `Get-ItemProperty`. Then use `Get-Acl` on the key to determine who can write it. A key writable by a standard account changes the service's behavior even if the binary itself is protected. Second, scheduled tasks can be examined with `Get-ScheduledTask` and `Get-ScheduledTaskInfo`. The task principal determines the execution identity, and the action contains the command line. A task running as SYSTEM with an action path in a writable folder is a candidate. In both cases, validation in the lab uses a harmless marker and a restore snapshot.

## Where OS internals end and this module begins

`06-Operating-System-Security/` explains token construction, integrity policy, and access check design. This module assumes that model and measures a particular host. The OS module explains why an access check works. This module records what the access check allows on the lab machine and whether that deviates from intent. Keeping the two separate avoids duplication and keeps reports evidence-based.

## References

- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Security descriptors — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-26.
- [Mandatory integrity control — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-26.
- [Privileges — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. Accessed 2026-11-26.
- [Services — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/services/services) — Microsoft. Accessed 2026-11-26.
- [Dynamic-link library search order — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order) — Microsoft. Accessed 2026-11-26.
- [Task Scheduler — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
