---
title: Unquoted Service Paths
aliases:
  - Unquoted Service Path Vulnerability
  - Service Path Parsing Ambiguity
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

# Unquoted Service Paths

> [!info]+ Key idea
>
> A service path containing spaces and no enclosing quotes is parsed in several ways. If a user can create a file at one of the intermediate paths, Windows may execute it with the service's privilege.

> [!warning]+ Authorization boundary
>
> Test path parsing only in an authorized lab with a disposable service. Do not place files in real program directories and do not restart production services.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, paths, and output shapes are illustrative and were not executed on a live host.

Windows service configuration stores an executable path in the `ImagePath` value. When that path contains spaces and is not enclosed in double quotes, the operating system cannot know where the executable name ends and the arguments begin. It tries a sequence of interpretations. This is a parsing ambiguity, not a permission error on the intended binary. The issue becomes a privilege escalation path when a standard user can write to a directory in one of the attempted locations. This note explains the parsing order, how to find unquoted paths, how to validate safely in a lab, and how to remediate. [[Windows-Services-PE]] covers the wider service model; [[Windows-Registry-Permissions]] covers the key that holds the value.

## 1. Fundamentals

### What quoting does

Quotes group text into a single string. An `ImagePath` such as `"C:\Program Files\LabApp\service.exe" --service` tells Windows that the executable is the full path inside quotes and that `--service` is an argument. Without quotes, the same text is ambiguous. Windows may try `C:\Program.exe`, then `C:\Program Files\LabApp.exe`, then `C:\Program Files\LabApp\service.exe`. Each shorter prefix is treated as a possible executable path. The exact search behavior depends on Windows version and configuration, but the ambiguity is the core issue.

### Why the issue persists

Installers sometimes write paths to the registry without quotes when the path contains spaces. Developers may assume that Windows will handle it. The service works because the final, correct path exists, so nobody notices. The issue only matters when an earlier prefix is writable by a less privileged user. On a default system, writing `C:\Program.exe` requires administrative rights, so the condition is often absent. In a lab with a deliberately writable folder, the condition is present.

### The condition for a path

Three conditions must hold. The `ImagePath` contains spaces and is not quoted. A standard user can write to a directory in one of the attempted prefix locations. The service runs with a privileged account. If the user cannot write to any of those locations, the path is theoretical and should be reported as a configuration weakness with limited impact, or not at all. If the service runs as a standard account, the impact is lower.

### Safe demonstration principle

The harmless proof uses a stub executable that writes a marker file to a lab folder and exits. It does not start a shell, contact a network, or read data. The original binary is restored and the snapshot reverted after the test.

## 2. Core theory

### Parsing order concepts

Windows treats the first token as the executable. If that token does not exist, it may extend the token with the next word and try again. This continues until a file is found or the string is exhausted. The result is a sequence of candidate paths. A tester does not need to memorize every detail of the algorithm. The tester needs to read the raw `ImagePath`, identify the space-separated components, and check which corresponding directories a user can write to.

### Why directory writability matters

Creating a file requires write access to the parent directory. For `C:\Program.exe`, the parent is `C:\`. For `C:\Program Files\LabApp.exe`, the parent is `C:\Program Files`. For `C:\Program Files\LabApp\service.exe`, the parent is `C:\Program Files\LabApp`. A tester checks each parent directory with `icacls` or `Get-Acl`. A grant to Users or Authenticated Users with create rights is significant. A protected directory means that candidate is not usable.

### Interaction with service restarts

The ambiguous path is resolved when the service starts. A service that starts at boot may be influenced after a reboot. A manual service may be started by an authorized lab action. The tester records the start type from `Get-Service` or the `Start` value. A service that never starts in the lab window cannot be validated; record the limitation.

### Relationship to DLL search order

An unquoted path affects which executable runs. A DLL search order issue affects which library a running executable loads. Both arise from name resolution and both can be influenced by writable directories. [[DLL-Search-Order-Issues]] covers the library case. The remediation is similar: use explicit, quoted, absolute paths.

### CWE mapping

This class is commonly mapped to CWE-428, unquoted search path or element. Using the CWE identifier in a report helps a reader connect the lab finding to a standard classification. It does not replace the specific evidence. `Vulnerability-Analysis/` coverage in this domain explains the use of CWE identifiers.

## 3. Technical internals

### Finding unquoted service paths

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-CimInstance Win32_Service | Where-Object { $_.PathName -match " " -and $_.PathName -notmatch '^\s*"' } | Select-Object Name,PathName,StartName
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\*" -Name ImagePath -ErrorAction SilentlyContinue | Where-Object { $_.ImagePath -match " " -and $_.ImagePath -notmatch '^\s*"' }
```

The CIM query filters service paths that contain spaces and do not begin with a quote. The registry query does the same against raw values. Expected output is a list of service names and paths. Interpretation asks for each: does the path contain spaces, is it quoted, what account runs it, and which parent directories are writable. Common errors include paths that begin with a quote after whitespace, and services whose display name differs from the registry key name. Record the raw string.

### Checking writable parent directories

```powershell
# Illustrative commands. NOT_TESTED on a live host.
icacls "C:\Program Files"
Get-Acl -Path "C:\Program Files" | Format-List Owner,Access
icacls "C:\Program Files\LabApp"
```

`icacls` shows access entries. `Get-Acl` shows owner and rules. Expected output is a list of trustees and rights. Interpretation asks whether a trustee controlled by the current user has create-file rights. A grant to `BUILTIN\Users` with `(CI)` inheritance is significant. A deny entry overrides an allow entry. Record both.

### Safe lab demonstration

The lab defines a service with an unquoted path such as `C:\Program Files\LabApp\service.exe` running as LocalSystem. The lab grants the standard user write access to `C:\Program Files`. With authorization, the tester places a harmless stub at `C:\Program Files\LabApp.exe` that writes a marker file in the lab. The service is restarted within the lab. If the marker appears with LocalSystem ownership, the parsing ambiguity is confirmed. The stub is removed, the original configuration restored, and the snapshot reverted. No other service is touched.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine. Create a lab-only service with an unquoted path and a deliberately writable parent directory. Snapshot the machine. Define which file creations and service restarts are permitted. Use a fictional application name.

### Step-by-step workflow

1. Record identity with `whoami /all`.
2. List services with unquoted paths.
3. Read the raw `ImagePath` and `Start` values.
4. Identify each candidate prefix and its parent directory.
5. Check permissions on each parent directory.
6. Record the service account.
7. Form a hypothesis: this prefix is writable and the service runs as this account.
8. Validate with a harmless stub and an authorized restart.
9. Record the marker result and restore the snapshot.

### Expected output and interpretation

Expected output is a path list and permission tables. A confirmed finding requires an unquoted path, a writable prefix location, a privileged service account, and an observed marker. A path with no writable prefix is a configuration weakness with limited impact. A path with a writable prefix but a standard service account is a lower-severity finding. Interpretation must include the start type, because it determines when the ambiguity is exercised.

### Common errors

- Reading a formatted path that shows quotes added by the tool. Use raw registry output.
- Checking only the full path directory and ignoring earlier prefixes.
- Ignoring deny entries.
- Restarting a service without authorization.
- Reporting a path without checking whether a writable prefix exists.

## 5. Advanced practice

### Extended theory: parser behavior across versions

The exact candidate sequence for an unquoted path has changed across Windows versions and service configurations. Some versions also consider the current working directory. A tester should not claim a specific sequence without testing in the lab. The reliable method is to enumerate the space-separated components, check each parent directory, and observe which stub is executed. Record the Windows build so a reader knows the context. This is a case where version-sensitive behavior matters and must be verified on the target.

### Extended workshop: three lab cases

Case one: an unquoted path with a writable `C:\Program Files` directory and a LocalSystem service. A stub at the first prefix produces a LocalSystem-owned marker. Confirmed vertical escalation. Remediation quotes the path and restricts the directory.

Case two: an unquoted path where all parent directories are protected. The reading is a configuration weakness but not a demonstrated path. Report it as hardening guidance, not escalation.

Case three: a quoted path whose binary folder is writable by Users. This is not an unquoted path issue. It belongs to [[Windows-Services-PE]]. The tester records the distinction so the two findings are not conflated.

### Extended workshop: practice questions

1. Explain why quotes matter in a service path.
2. List the candidate prefix directories for a lab path with three space-separated components.
3. Explain why parent directory permissions decide the result.
4. Describe why the service start type matters.
5. Explain how this issue differs from a writable binary folder.
6. State the evidence needed to confirm the path in the lab.

### Extended workshop: reporting checklist

Include the raw `ImagePath` string, the service name and account, the start type, each candidate prefix with its directory permission evidence, the stub result with marker ownership, and the remediation that quotes the path. State the Windows build and that the test was performed in a disposable lab. Separate this finding from any unrelated permission issue on the binary.

## Extended study guide

### Glossary for path parsing

An executable path is the string that names a program. An argument is additional text passed to that program. A quoted string is text enclosed in double quotes and treated as one unit. A prefix is the beginning portion of a path up to a space. A parent directory is the folder that contains a candidate executable. A stub is a harmless program used to prove which path was executed. A marker is a file created by the stub. A start type says when the service runs. A registry value is a named entry under a service key. An access control entry names a trustee and allowed rights. A snapshot is the restorable lab state.

### Questions and answers

1. Why does a space in a path create ambiguity? Because Windows cannot tell whether the space separates the executable from its arguments or belongs to the executable name.

2. Why should the tester read the raw registry value? Formatting tools may add quotes in display output and hide the actual configuration.

3. Which directories must be checked? Every parent directory of each candidate prefix, not just the directory of the intended executable.

4. Why does the service account matter? A writable prefix under a LocalSystem service grants LocalSystem execution. Under a standard account it grants only that account.

5. Why does start type matter? The ambiguous path is resolved when the service starts. A disabled service may never exercise it.

6. What is the difference from a writable binary folder? A writable binary folder replaces the intended executable. An unquoted path can cause a different executable to be chosen.

7. Why use a stub instead of a real payload? A stub proves execution with a harmless marker and avoids data access or shell creation.

8. How should a path with no writable prefix be reported? As a configuration weakness with limited demonstrated impact, or as hardening guidance.

9. Why record the Windows build? Parsing behavior is version-sensitive and a reader needs the context.

10. What belongs in remediation? Quoting the path and restricting write access to the parent directories.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Tool shows quotes but registry does not | Formatted display | Use raw registry value |
| Marker not created | Service did not start or path resolved elsewhere | Record state and stop |
| Marker owned by user | Service account not privileged | Recheck `ObjectName` |
| Write denied on prefix | Protected directory | Record as limiting condition |
| Service fails after stub | Stub incompatible with service control | Restore snapshot and stop |

### Cross-reference map

Service configuration is covered in [[Windows-Services-PE]]. Registry key permissions are covered in [[Windows-Registry-Permissions]]. Library search ambiguity is covered in [[DLL-Search-Order-Issues]]. Folder write rights are covered in [[Permission-Misconfigurations]]. Detection of unexpected executables is covered in [[Privilege-Escalation-Detection]]. Use the raw `ImagePath` string as the common identifier when following a finding across these notes.

### Reporting checklist

Include the raw path string, the service name, the account, the start type, each candidate prefix with its parent directory permission evidence, the stub and marker result, the Windows build, and the quoted remediation value. State that the test used a disposable lab and that the original configuration was restored. Separate the parsing issue from any permission issue on the intended binary.

## Additional notes on scoped validation

A tester should confirm that the lab service is the only process affected by a stub. If the service shares a process with other services, a stub can affect them. Check the service type in the lab before the test. If sharing is present, use a standalone lab service instead. Record this decision.

A tester should also record the exact time of the service start and the marker creation. The time difference supports the conclusion that the service executed the stub. If the marker appears without a service start, another process created it and the conclusion is invalid. Use file timestamps in the evidence.

## Detection

Useful signals include a new executable appearing at an intermediate path such as a prefix of a service path, a service starting an unexpected binary, and a service key change that removes quotes. File integrity monitoring on program directories can detect the new file. Sysmon process creation events can show the executed path and the service parent. Central logging prevents local tampering. Baseline normal software installation activity. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Quote every service path that contains spaces. Use absolute paths without ambiguity. Restrict write access on program directories to administrators and protected deployment groups. Review service definitions after software installation because installers may write unquoted paths. Monitor program directories for unexpected executables. Prefer standard installation paths with controlled permissions. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove stub executables from prefix locations. Delete markers. Restore the original `ImagePath` and directory permissions from the snapshot. Confirm the service starts its original binary. Keep only approved evidence. Report any unreverted change.

## Summary

An unquoted service path with spaces is parsed through several candidate executables. A writable prefix directory turns the ambiguity into a privilege boundary crossing. Enumerate with CIM and raw registry queries, check each parent directory with `icacls`, and validate with a harmless stub in the lab. Quote paths and restrict program directories for remediation.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for unquoted service paths. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are parsing ambiguity, prefix directory, and icacls. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- parsing ambiguity: the starting fact that gives the rest of the analysis context.
- prefix directory: the condition that makes a configuration meaningful rather than merely unusual.
- service account: the property that decides whether a control still applies after a change.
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
3. How do you identify the privileged consumer? Read process and configuration listings with reg query and follow the path they name.
4. What does icacls add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A service path with spaces and no quotes allowed a stub at an intermediate prefix to run as LocalSystem. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [CWE-428: Unquoted Search Path or Element](https://cwe.mitre.org/data/definitions/428.html) — MITRE. Accessed 2026-11-26.
- [CreateServiceA function — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-createservicea) — Microsoft. Accessed 2026-11-26.
- [Services — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/services/services) — Microsoft. Accessed 2026-11-26.
- [Get-CimInstance — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-26.
- [icacls — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
