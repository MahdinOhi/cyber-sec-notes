---
title: Windows Registry Permissions
aliases:
  - Registry Permissions Privilege Escalation
  - Registry Security Descriptor Analysis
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

# Windows Registry Permissions

> [!info]+ Key idea
>
> Registry keys control services, startup programs, and security policy. A key writable by a standard user becomes a privileged control plane when a privileged process reads it.

> [!warning]+ Authorization boundary
>
> Inspect and modify registry keys only in an authorized lab. Do not change real security policy, do not edit production service keys, and do not use registry access to read personal data.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, registry paths, and output shapes are illustrative and were not executed on a live host.

The registry is a hierarchical database that stores operating system and application configuration. Keys can hold values and child keys. Each key has a security descriptor that decides who may read or write it. Because services and startup mechanisms read the registry, a permission error on a key can become a privilege boundary crossing. This note explains registry structure, the relevant keys for escalation analysis, how to read permissions with native tools, and how to validate with harmless lab values. [[Windows-Services-PE]] covers the service side; [[Windows-Token-Privileges]] covers token privileges that the registry can change; [[Scheduled-Task-Misconfigurations-Windows]] covers task definitions.

## 1. Fundamentals

### Registry structure

The registry has hives, of which `HKEY_LOCAL_MACHINE` (HKLM) and `HKEY_CURRENT_USER` (HKCU) matter most here. HKLM holds machine-wide configuration. HKCU holds per-user settings. A key is like a folder, and values are named entries inside it. A value has a type such as string, expanded string, or 32-bit number. A path such as `HKLM\SYSTEM\CurrentControlSet\Services\LabSvc` identifies a key.

Security descriptors on keys use the same concepts as file security descriptors. An owner, a discretionary access control list, and a system access control list apply. Trustees are users and groups identified by security identifiers. Deny entries take precedence over allow entries. Inheritance can pass entries from parent keys to children.

### Keys that control privileged behavior

- Service keys under `HKLM\SYSTEM\CurrentControlSet\Services\`. The `ImagePath` and `ObjectName` values decide what runs and as whom.
- Run keys such as `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`. Values there execute at logon.
- Windows Installer policy values such as `AlwaysInstallElevated`, which can cause MSI packages to run with elevated rights.
- Local Security Authority settings under `HKLM\SYSTEM\CurrentControlSet\Control\Lsa`, which affect authentication packages.
- Task cache keys under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Tasks`, which store scheduled task definitions.
- Application configuration keys that a privileged service reads.

A tester reviews keys that a privileged process consumes. A writable key with no privileged consumer is not a path.

### Why registry permissions are overlooked

File permissions receive most of the attention in hardening guides. Registry permissions are equally important because registry values are executable intent. An administrator who protects a service binary but leaves its registry key writable has not protected the service. A grant to a broad group may be inherited from a parent key created years earlier. A tester must read the effective descriptor, not the intended one.

## 2. Core theory

### Security descriptors on keys

A key's descriptor records the owner and access rules. Access rights include querying values, setting values, creating subkeys, deleting keys, and changing the descriptor. A right to set a value on a service key can change the executable path. A right to create a subkey under a Run key can add a startup program. A right to change the descriptor is stronger because it allows granting further rights.

Inheritance flags control whether entries apply to child keys. An entry marked with container inherit applies to subkeys. A tester reads both direct and inherited entries. A deny entry that applies through inheritance can block access even when a direct allow entry exists.

### Access check algorithm

When a process opens a registry key, Windows compares the process token with the key's security descriptor. Deny entries are evaluated first. Allowed rights are accumulated from matching allow entries. Mandatory integrity control may add a restriction before the discretionary check. A process at medium integrity cannot write to a high integrity object even if the DACL allows it. A tester records integrity level along with permissions.

### Service keys as control plane

The `ImagePath` value is the most important value in a service key. A user who can set it controls what the Service Control Manager starts. The `ObjectName` value controls the account. A user who can change either value has influence over a privileged process. [[Windows-Services-PE]] covers the binary side. This note covers the descriptor side.

### Startup keys and logon

Run keys under HKLM cause programs to start when any user logs on. Run keys under HKCU apply to one user. A writable HKLM Run key is a stronger finding than a writable HKCU key because it affects privileged contexts and other users. A tester identifies which hive and which key before classifying impact.

### Policy values

Policy values such as `AlwaysInstallElevated` change how Windows Installer behaves. A writable policy value lets a user alter that behavior. The tester records the value location and the current setting. A finding must describe the effect of the setting, not just its writability. In a lab, the owner sets a fictional value that produces a harmless marker when a lab installer runs.

## 3. Technical internals

### Reading registry values

```powershell
# Illustrative commands. NOT_TESTED on a live host.
reg query "HKLM\SYSTEM\CurrentControlSet\Services\LabSvc"
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc" -Name ImagePath,ObjectName
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
```

`reg query` prints all values under a key. `Get-ItemProperty` reads named values. Expected output is value names, types, and data. Interpretation focuses on paths and accounts that a privileged process uses. Common errors include access denied on protected keys and a path that does not exist in that Windows build. Record both.

### Reading registry permissions

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Acl -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc" | Format-List Owner,Access
$acl = Get-Acl -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc"
$acl.Access | Where-Object { $_.IdentityReference -match "Users|Everyone" } | Format-Table IdentityReference,RegistryRights,AccessControlType,IsInherited
```

`Get-Acl` returns the descriptor. The filtered view shows entries for broad trustees and whether they are inherited. Expected output is a table of trustees and rights. Interpretation asks whether a trustee controlled by the current user has set-value or full-control rights. A grant to Authenticated Users on a service key is significant. An inherited entry is as effective as a direct entry.

### Comparing with file permissions

```powershell
# Illustrative commands. NOT_TESTED on a live host.
$img = (Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc" -Name ImagePath).ImagePath
icacls $img
Get-Acl -Path $img | Format-List Owner,Access
```

These commands read the binary referenced by the service key. A complete analysis compares both descriptors. A protected binary with a writable key is still a path. A writable binary with a protected key is also a path. The two checks are complementary.

### Safe lab demonstration

The lab grants a standard user set-value rights on a service key. The service runs as LocalSystem. The tester records the descriptor and the original `ImagePath`. With authorization, the tester changes the value to a harmless stub that writes a marker, restarts the lab service, and observes a root-owned marker. The original value is restored and the snapshot reverted. No real data is read.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine. Create fictional accounts. Configure one lab service key with a relaxed descriptor and one correctly protected key. Snapshot the machine. Define which registry changes and service restarts are permitted.

### Step-by-step workflow

1. Record identity with `whoami /all`.
2. List services and select privileged ones.
3. Read each service key's values and descriptor.
4. Check Run keys and policy values in both hives.
5. For each candidate, record the trustee, rights, inheritance, and privileged consumer.
6. Form a hypothesis.
7. Validate with a harmless value change in the lab.
8. Record evidence and restore the snapshot.

### Expected output and interpretation

Expected output is value listings and access tables. A finding requires a writable key, a privileged consumer, and an observed effect. A writable HKCU Run key affects only that user and is horizontal. A writable HKLM service key affects a privileged service and is vertical. Interpretation must include the integrity level of the current token.

### Common errors

- Reading values but not permissions.
- Ignoring inherited entries.
- Treating a deny entry as an allow entry.
- Assuming a key exists in every Windows build.
- Changing a policy value without documenting the original value.

## 5. Advanced practice

### Extended theory: registry virtualization and redirection

Some writes to protected registry locations are redirected for compatibility. A 32-bit process on a 64-bit host may see a different view of certain keys. A tester should record the architecture of the process used for enumeration. A result from a 32-bit shell may not match a 64-bit shell. This is a common source of confusion in lab guides. Use the native architecture where possible and note it in evidence.

### Extended workshop: three lab cases

Case one: a service key grants set-value rights to Authenticated Users. The binary is protected. Changing `ImagePath` to a harmless stub produces a LocalSystem-owned marker. Root cause is the key descriptor. Remediation restricts the key to administrators and the service account.

Case two: an HKLM Run key has a subkey created by a standard user. The subkey runs a harmless marker at next logon. Root cause is the ability to create subkeys under a machine-wide startup key. Remediation restricts creation rights.

Case three: a policy value is writable but no installer is present in the lab. The tester records exposure but cannot demonstrate effect. The finding states the limitation and recommends restricting the value. This is an honest partial result.

### Extended workshop: practice questions

1. Explain why a registry key is part of the control plane.
2. Use `Get-Acl` on a lab service key and identify an inherited entry.
3. Explain why an HKLM Run key is stronger than an HKCU Run key.
4. Describe how deny precedence changes the conclusion.
5. Explain how registry redirection can affect enumeration results.
6. State the evidence needed to confirm that a standard user can change a service action.

### Extended workshop: reporting checklist

A registry finding should include the full key path, the value name and current data, the trustee and rights, inheritance status, the privileged consumer, the token integrity level, and the harmless demonstration result. State the original value so the owner can restore it. State whether a service restart or logon was required. Separate the permission root cause from any policy weakness that the value exposes.

## Extended study guide

### Glossary of registry terms

A hive is a logical root of the registry, such as HKLM or HKCU. A key is a container that can hold values and child keys. A value is a named entry with a type and data. A security descriptor is the structure that holds owner, discretionary list, and system list. A trustee is the account or group named in an access control entry. An access mask is the set of operations an entry allows or denies. Inheritance is the propagation of entries from a parent key. A deny entry overrides an allow entry. Registry redirection presents different views to processes of different architectures. A control plane is a set of keys that decides what privileged processes do. A marker is a harmless value used to prove effect. A snapshot is a restorable state of the lab machine.

### Questions and answers

1. Why is a registry key part of the control plane? Because privileged processes read it to decide what to execute or how to configure themselves. The key holds intent, not just data.

2. Why must a tester read both values and permissions? Values show what the key currently does. Permissions show who can change it. A writable key with a harmless current value is still a path because the value can change.

3. How does inheritance affect a conclusion? An inherited entry is as effective as a direct entry. A key may appear protected when read alone but writable because of a parent grant.

4. Why do deny entries matter? Windows evaluates deny entries first. A deny entry for a group blocks access even when another group is allowed.

5. What is the difference between HKLM and HKCU startup keys? HKLM keys affect all users and often privileged contexts. HKCU keys affect one user. The impact class differs.

6. Why does process architecture matter? A 32-bit process may see a redirected view of some keys. Record the architecture used for enumeration.

7. What should a tester do when a policy value is writable but no consumer exists? Record the exposure with the limitation. Do not claim a demonstrated effect.

8. Why is the original value important in evidence? The owner needs it to restore the machine and to understand what changed during the test.

9. Why is integrity level relevant? A medium integrity token may be blocked from writing a high integrity object even when the DACL allows it.

10. What makes a marker safe? It uses a fictional value and a path inside the lab. It does not read data or contact other systems.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Key not found | Build-specific path | Record the exact path checked |
| Access denied | Restricted descriptor | Record as limitation |
| Writable key but no effect | No privileged consumer | Record as exposure only |
| Service fails after change | Stub incompatible | Restore snapshot and stop |
| Different view in shell | Registry redirection | Record process architecture |

### Cross-reference map

Service keys connect to [[Windows-Services-PE]]. Unquoted paths connect to [[Unquoted-Service-Paths]]. Token privileges connect to [[Windows-Token-Privileges]]. Startup keys connect to [[Scheduled-Task-Misconfigurations-Windows]]. Domain account rights connect to [[Active-Directory-Privilege-Escalation-Concepts]]. Broad trustee grants connect to [[Permission-Misconfigurations]]. Navigation across these notes should use the registry path as the common identifier, so a reader can follow one key through several mechanisms.

### Reporting checklist

Include the full key path, the value name and original data, the descriptor entries with inheritance markers, the current user's group and integrity level, the privileged consumer, the demonstration result, and the restoration confirmation. State whether a restart or logon was needed. State that no real policy was left changed. Separate the permission root cause from any weakness in the value itself.

## Additional notes on scope and evidence

Registry findings must identify the exact key and value, the trustee, and the consumer. A writable key with no consumer is a configuration observation, not a boundary crossing. Record the hive and view used for enumeration, because a 32-bit process may see a different view. Save the original value data so the owner can restore it. State whether a restart or logon was needed to exercise the value. If a policy value could not be exercised, say so explicitly.

## Detection

Useful signals include writes to service keys, creation of subkeys under Run keys, changes to policy values, and a service starting an unexpected binary after a registry change. Windows event logs can record registry changes when auditing is configured. Sysmon and endpoint telemetry can show a process opening a protected key with write rights. Central logging prevents local tampering. Baseline normal software installation activity because installers legitimately write these keys. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Protect service keys, Run keys, and policy values with strong descriptors. Remove write grants for broad groups. Review inherited entries on parent keys. Use group policy to manage startup programs instead of local Run keys where practical. Restrict who can change Windows Installer policy. Monitor changes to sensitive keys. Review registry descriptors after software installation. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Restore all registry values from the snapshot. Delete test subkeys. Confirm services and startup programs match the original state. Remove enumeration output from shared locations. Keep only approved evidence. Report any unreverted change.

## Summary

Registry keys are executable intent for services and startup. Read values with `reg query` and `Get-ItemProperty`, and permissions with `Get-Acl`. A writable key consumed by a privileged process is a boundary failure. Validate with harmless lab values and restore the machine.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Windows registry permissions. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are control plane, inheritance, and Get-Acl. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- control plane: the starting fact that gives the rest of the analysis context.
- inheritance: the condition that makes a configuration meaningful rather than merely unusual.
- deny precedence: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use reg query and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-ItemProperty and follow the path they name.
4. What does Get-Acl add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A service key granted set-value rights to a lab user, and changing the lab ImagePath produced a system-owned marker. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [Registry — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) — Microsoft. Accessed 2026-11-26.
- [Registry security and access rights — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-security-and-access-rights) — Microsoft. Accessed 2026-11-26.
- [Get-Acl — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-26.
- [reg — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg) — Microsoft. Accessed 2026-11-26.
- [Service security and access rights — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-26.
