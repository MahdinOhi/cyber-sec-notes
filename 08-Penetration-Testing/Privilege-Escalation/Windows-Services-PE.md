---
title: Windows Services Privilege Escalation
aliases:
  - Windows Services PE
  - Service Configuration Privilege Analysis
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

# Windows Services Privilege Escalation

> [!info]+ Key idea
>
> Windows services often run as LocalSystem or another privileged account. If a standard user can change the service binary, its path, or its registry configuration, the user controls what that privileged account executes.

> [!warning]+ Authorization boundary
>
> Inspect services only in an authorized lab. Do not stop, restart, or reconfigure production services. Do not use a service to read data outside the lab.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, registry paths, and output shapes are illustrative and were not executed on a live host.

A Windows service is a long-lived process managed by the Service Control Manager. Services perform backups, monitoring, printing, scheduling, and many other functions. Because they run without an interactive user, they use accounts such as LocalSystem, Network Service, Local Service, or a domain service account. A flaw in service configuration affects a privileged context. This note explains how to enumerate services, read their configuration from the registry and PowerShell, identify common misconfigurations, and validate a path with harmless lab markers. [[Unquoted-Service-Paths]] and [[Windows-Registry-Permissions]] cover two specific subclasses. [[DLL-Search-Order-Issues]] covers library loading inside a service.

## 1. Fundamentals

### How services are defined

Each service has a registry key under `HKLM\SYSTEM\CurrentControlSet\Services\`. The key contains values such as `ImagePath`, `ObjectName`, `Start`, `ServiceType`, and `DisplayName`. `ImagePath` names the executable and may include arguments. `ObjectName` names the account under which the service runs. `Start` indicates whether the service starts automatically, on demand, or is disabled. The Service Control Manager reads these values when starting the service.

The executable file has its own access control list. The registry key has a security descriptor. Either can be the weak link. A writable binary lets a user replace the code. A writable registry key lets a user change the path. A writable parent folder can allow replacement even when the binary itself is protected.

### Service accounts

LocalSystem is a built-in account with extensive local rights. Network Service and Local Service have narrower rights and present the computer identity on the network with different scopes. A domain service account may hold rights in Active Directory. A tester records the configured account and the rights associated with it. A service running as a standard account may still be interesting if that account holds delegated directory rights. [[Active-Directory-Privilege-Escalation-Concepts]] covers that case.

### Common misconfigurations

- The service binary or its folder is writable by standard users.
- The service registry key is writable by standard users.
- The `ImagePath` contains spaces and is not enclosed in quotes. [[Unquoted-Service-Paths]].
- The service loads a DLL by name from a search path that includes a writable folder. [[DLL-Search-Order-Issues]].
- The service runs as LocalSystem without a need for that level.
- The service uses a domain account with excessive rights.
- A dependency service is weaker and can influence the stronger one.

### Read-only enumeration first

`Get-Service`, `Get-CimInstance Win32_Service`, `sc.exe qc`, and `reg query` are read-only. They produce the facts needed for analysis. State changes such as restarting a service must be authorized and confined to the lab.

## 2. Core theory

### The service lifecycle and influence points

A service definition is read at install time and start time. The Service Control Manager resolves the executable path, creates the process under the configured account, and applies the token. The process then loads libraries and reads configuration. Each step has an influence point. The registry key controls the path. The filesystem controls the binary. The loader search order controls libraries. The application configuration controls behavior. A tester maps all four before deciding which one is weakest.

### Registry security descriptors

Registry keys have security descriptors like files. Access control entries name trustees and rights. A grant to Authenticated Users on a service key is significant because every lab account belongs to that group. Inheritance can pass a grant from a parent key. Deny entries take precedence. `Get-Acl` on a registry path shows owner and access rules. `reg query` shows values but not permissions. A complete review needs both.

### Service account tokens

A service process has an access token. LocalSystem tokens hold many privileges, including `SeDebugPrivilege` and `SeTakeOwnershipPrivilege`. Service accounts may hold fewer. The token's user and group SIDs control object access. [[Windows-Token-Privileges]] explains the analysis. A tester records the account from `ObjectName` and the privileges from the token when the lab permits inspection.

### Quoting and path parsing

A path with spaces that is not enclosed in quotes is ambiguous. Windows tries several interpretations in a documented order. A user who can create a file at an intermediate path may cause Windows to execute it. This is a parsing problem, not a permission problem on the binary. [[Unquoted-Service-Paths]] covers it in detail. A tester reads the raw `ImagePath` value, including quotes, rather than a formatted display that may hide them.

### DLL loading in services

A service that loads a library by bare name may search directories in a defined order. If an earlier directory is writable, the service loads the user's library with its own privilege. [[DLL-Search-Order-Issues]] covers the order and a harmless lab proof. The safe demonstration uses a stub library that only writes a marker.

## 3. Technical internals

### Enumerating services

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Service | Format-Table Name,Status,StartType
Get-CimInstance Win32_Service | Select-Object Name,PathName,StartName,State
sc.exe qc LabSvc
reg query "HKLM\SYSTEM\CurrentControlSet\Services\LabSvc"
```

`Get-Service` shows name, status, and start type. The CIM query adds the binary path and account. `sc.exe qc` shows configuration. `reg query` shows raw registry values. Expected output is a table and a set of registry lines. Interpretation focuses on services running as LocalSystem or a privileged domain account, and on binary paths in user-writable folders.

Common errors include access denied on some registry keys and long output that needs filtering. Limitations include localized group names and services managed by newer package formats. Record the exact output.

### Checking permissions on service objects

```powershell
# Illustrative commands. NOT_TESTED on a live host.
$key = "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc"
Get-Acl -Path $key | Format-List Owner,Access
$path = (Get-ItemProperty -Path $key -Name ImagePath).ImagePath
icacls $path
Get-Acl -Path $path | Format-List Owner,Access
```

The first command reads the registry key descriptor. The second extracts `ImagePath`. The third and fourth read the binary's permissions. Expected output is access control entries. Interpretation asks whether any trustee controlled by the current user has write access to the key, the binary, or the binary's folder. A grant to `BUILTIN\Users` with modify rights is significant. A grant to a protected deployment group is expected.

### Observing the service process

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-CimInstance Win32_Process | Where-Object { $_.Name -match "svc|lab" } | Select-Object ProcessId,Name,CommandLine
Get-Process -Id 1234 -IncludeUserName
```

These queries show the running process, its command line, and its owner. A mismatch between `ObjectName` and the observed owner may indicate a stale process. Expected output is a short table. Interpretation uses the observed owner as the effective identity.

### Safe lab demonstration

The lab defines a service running as LocalSystem whose binary folder grants modify rights to the Users group. The tester records the service configuration and the folder permissions. With authorization, the tester places a harmless stub in the folder and restarts the lab service. The stub writes a marker file to a protected folder and exits. The marker is owned by LocalSystem. The tester restores the original binary and the snapshot. No real data is read and no other service is affected.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine in an isolated network. Create fictional accounts. Install a lab-only service with a deliberately relaxed folder permission. Snapshot the machine. Define which service restarts are permitted and which marker path may be used.

### Step-by-step workflow

1. Record identity with `whoami /all`.
2. List services and select those running as privileged accounts.
3. Read raw `ImagePath` and `ObjectName` values.
4. Check registry key and binary permissions.
5. Check the binary's parent folder permissions.
6. Check whether the path is quoted.
7. Check library loading behavior if the service uses a custom DLL.
8. Form a hypothesis naming the writable link and the privileged consumer.
9. Validate with a harmless marker and an authorized restart.
10. Restore the snapshot.

### Expected output and interpretation

Expected output is service definitions and permission listings. A finding requires a privileged account, a writable link, and an observed effect. A service running as LocalSystem with all inputs protected is not a finding. A service running as a narrow account with a writable binary is still a finding if that account holds rights worth reaching. Record the account and its rights.

### Common errors

- Reading a formatted path that hides missing quotes. Use raw registry output.
- Ignoring the parent folder when the binary itself is protected.
- Assuming all services run as LocalSystem. Check `ObjectName`.
- Restarting a service without authorization.
- Treating a deny entry as an allow entry.

## 5. Advanced practice

### Extended theory: service dependencies

Services depend on other services and drivers. A weak dependency can influence a strong service. For example, a low-privilege service writes a configuration file that a LocalSystem service reads. The tester traces dependencies through the `DependOnService` values in the registry. A finding may name the weak dependency as the root cause. Remediation protects both services. This is a common pattern in enterprise labs where legacy components remain installed.

### Extended workshop: three lab cases

Case one: a LocalSystem service binary folder grants modify rights to Authenticated Users. The tester places a harmless stub and restarts the service. The marker is owned by LocalSystem. Root cause is the folder access control list. Remediation restricts the folder to a protected group.

Case two: a service key grants write access to a lab user. The binary is protected. The tester changes the lab `ImagePath` to a harmless stub path in the lab and restarts. The marker proves control. Root cause is the registry security descriptor. Remediation protects the key.

Case three: a service runs as a domain account with excessive rights in the lab domain. The binary is protected. The finding is a delegated-rights issue rather than a local service configuration issue. [[Active-Directory-Privilege-Escalation-Concepts]] covers it.

### Extended workshop: practice questions

1. Explain why the registry key matters as much as the binary.
2. Read a raw `ImagePath` and determine whether it is quoted.
3. Identify a service running as LocalSystem and list its writable inputs.
4. Explain why a parent folder can be more important than the file.
5. Describe how a dependency can create a path between two services.
6. State the evidence needed to confirm a service path in the lab.

## Extended reference: service configuration values in detail

### ImagePath and argument parsing

The `ImagePath` value is a string that may contain the executable path and arguments. A tester must read it raw, because formatted views can add or hide quotes. A path with spaces that is not quoted is ambiguous: Windows tries the path as written, then progressively shorter prefixes with executable extensions. This behavior is covered in [[Unquoted-Service-Paths]]. Arguments after the executable may themselves contain paths or options that the service uses. A writable file referenced in an argument is another input to record. A tester records the full raw string in evidence.

### ObjectName and account forms

`ObjectName` may hold `LocalSystem`, `NT AUTHORITY\NetworkService`, `NT AUTHORITY\LocalService`, a local account name, or a domain account in the form `DOMAIN\account`. A value ending with a dollar sign usually names a computer or managed service account. The form matters because it determines where rights are granted. A managed service account has a password managed by the domain, which reduces credential exposure. A standard user account used as a service account may have an interactive logon and a password stored somewhere. The tester records the form and notes any implications for [[Credential-and-Secret-Exposure]].

### Start type and trigger

`Start` values commonly use numeric codes for boot, system, automatic, manual, and disabled. A disabled service may still be started by an authorized process. A manual service may be triggered by a socket, an event, or a task. A tester should not ignore a stopped service. The trigger defines when the weak configuration becomes active. Reading the service's dependencies and triggers is part of the enumeration.

### ServiceType and shared processes

Some services share a process with other services. A configuration error in one service may affect all services in that process. The `ServiceType` value identifies this. A tester records it because it changes the impact of a finding. A shared process with a weak service can give that service's influence to a stronger neighbor.

### Registry inheritance and deny entries

Access control entries on a service key may be inherited from a parent. An entry marked with inheritance applies because the key sits under a broad parent. A deny entry for a group overrides an allow entry. A tester reads both the direct and inherited entries before concluding that a key is writable. Effective access tools in the lab can confirm. A conclusion based on a single allow entry is incomplete.

## Extended workshop: analysis discipline

### Building the input inventory

For each service selected for review, create a row with the service name, the account, the raw path, the key permissions, the binary permissions, the folder permissions, the dependencies, and the libraries it loads. Fill every cell with an observation or an explicit not checked note. A blank cell invites a false conclusion. The inventory is the artifact a reviewer reads, not a screenshot of one command.

### Writing the hypothesis

A hypothesis joins three facts: the service runs as this account, this input is writable by this identity, and the service consumes the input at a known point in its lifecycle. If the consumption point is unknown, the hypothesis is incomplete. Read documentation or observe the service in the lab to find it. Do not claim a path from writability alone.

### Validating without disrupting the lab

Choose a marker write that does not depend on service function. A stub binary that writes a marker and exits is safer than a stub that pretends to perform the real service function. Confirm that the service can be restarted without affecting other lab services. If a restart would disrupt a dependency, stop and record the limitation. After the proof, restore the original binary and verify the service returns to its normal state.

### Troubleshooting table

| Observation | Likely explanation | Safe action |
|---|---|---|
| Service not running | Stopped or trigger not fired | Record state and do not force start |
| Path shows no quotes | Ambiguous parsing case | Read raw registry value |
| Binary protected but folder writable | Replacement possible | Record folder permission as root cause |
| Key writable but binary protected | Path change possible | Record registry descriptor as root cause |
| Access denied on key | Restricted descriptor | Record as limitation |

### Practice questions

1. Explain why a stopped service can still matter.
2. Identify a service in the lab running as LocalSystem and record its raw path.
3. Explain how inheritance can grant write access to a service key.
4. Describe why a shared process changes the impact of a finding.
5. State the evidence needed to prove that a standard user controls a service action.
6. Describe the cleanup steps after a service stub test.

## Additional evidence notes

Record the exact service name, account, raw path, start type, and both registry and binary permissions in one evidence file. A screenshot of a single command is not enough for a reviewer to reconstruct the chain. State whether the service shares a process with other services, because a stub can affect them. Confirm the original binary path after restoration.

## Detection

Useful signals include a change to a service binary, a change to a service registry key, a service starting an unexpected child process, a new service with a suspicious path, and a service loading a library from a user-writable folder. Sysmon process creation events show the parent-child relationship. Windows event logs record service installation and configuration changes. Central logging prevents local tampering. Baseline normal service updates before writing alerts. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Run services under the least privileged account that works. Prefer managed service accounts for domain services. Protect service registry keys with strong access control lists. Keep binaries in protected folders owned by administrators. Quote all service paths and use absolute paths. Enable safe DLL search mode and load libraries by full path. Remove unused services. Review service account rights in Active Directory. Centralize service logs. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Restore original binaries, registry values, and folder permissions from the snapshot. Delete markers and stubs. Confirm that services start normally. Remove enumeration output from shared locations. Keep only approved evidence. Report any unreverted change.

## Summary

Service misconfigurations put privileged accounts under user influence. Enumerate with `Get-Service`, CIM queries, `sc.exe`, and `reg query`. Check the registry key, the binary, the parent folder, and quoting. Validate with harmless lab markers and restore the machine.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Windows service misconfigurations. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are service account, registry descriptor, and icacls. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- service account: the starting fact that gives the rest of the analysis context.
- registry descriptor: the condition that makes a configuration meaningful rather than merely unusual.
- parent folder: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use Get-CimInstance Win32_Service and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-Acl and follow the path they name.
4. What does icacls add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A LocalSystem service binary folder granted modify rights to Authenticated Users, and a harmless stub produced a system-owned marker. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [Services — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/services/services) — Microsoft. Accessed 2026-11-26.
- [Service security and access rights — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights) — Microsoft. Accessed 2026-11-26.
- [Get-Service — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service) — Microsoft. Accessed 2026-11-26.
- [Get-CimInstance — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-26.
- [reg — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg) — Microsoft. Accessed 2026-11-26.
- [Get-Acl — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
