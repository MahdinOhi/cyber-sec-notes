---
title: DLL Search Order Issues
aliases:
  - DLL Search Order Hijacking
  - Windows Library Loading Privilege Escalation
tags:
  - penetration-testing
  - privilege-escalation
  - windows
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# DLL Search Order Issues

> [!info]+ Key idea
>
> A program that loads a dynamic-link library by name causes Windows to search a list of directories. If a writable directory is searched before the trusted one, a privileged process can load a user-supplied library.

> [!warning]+ Authorization boundary
>
> Test library loading only in an authorized lab with a disposable application. Use a harmless stub library that writes a marker. Do not deploy real payloads, do not disable security products, and do not affect other systems.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, paths, and output shapes are illustrative and were not executed on a live host.

A dynamic-link library (DLL) is a shared library that a Windows program loads at runtime. A program may name the library with a full path or with a bare name such as `labutil.dll`. A bare name triggers a search. The search order depends on settings, the process, and the Windows version. This is a name resolution problem, similar in spirit to [[PATH-Hijacking]] on Linux. When a privileged process searches a writable directory, the user controls code loaded into that process. This note explains the search order at a conceptual level, how to identify candidates, how to build a harmless lab demonstration, and how to detect and prevent the issue. [[Windows-Services-PE]] covers services that may load libraries.

## 1. Fundamentals

### What a DLL is

A DLL is a file containing code and data that a program can load. It provides functions the program calls. Libraries allow code reuse and modular updates. A program loads a library at startup or on demand. The loader resolves the library name to a file using a search process. Once loaded, the library runs inside the process and inherits its identity and privileges.

### Name resolution for libraries

An absolute path such as `C:\Windows\System32\labutil.dll` names one file. A bare name requires a search. The loader looks in a sequence of locations. Important factors include Safe Dynamic-link library search mode, whether the library is in the Known DLLs list, the application directory, system directories, the current working directory, and directories in the PATH variable. The exact order is documented by Microsoft and varies with settings. A tester should verify behavior in the lab rather than relying on memory.

### Why this becomes privilege escalation

If a privileged process loads a library by bare name and one of the searched directories is writable by a standard user, the user can supply the library. The library executes as part of the privileged process. A harmless stub can write a marker file in a protected folder. That marker proves the boundary crossing. A real payload would be both dangerous and unnecessary for a report.

### Safe DLL search mode

Safe Dynamic-link library search mode changes the order so that system directories are searched before the current working directory and PATH entries. It is enabled by default on modern Windows versions. A legacy application may disable it through a registry setting. A tester records the setting in the lab. When safe mode is enabled, many classic paths are blocked, but the application directory may still be writable.

### Known DLLs

Known DLLs are a set of system libraries that Windows loads from a protected location regardless of the search path. A name in that list cannot be hijacked by a file in a user directory. A tester checks whether the library name in question is a Known DLL before claiming a path. Record the result.

## 2. Core theory

### The loader search concept

The loader first checks whether the library is already loaded. It then checks the Known DLLs list. If neither applies, it searches according to the current mode. Factors that influence the search include the application's directory, system folders, the current working directory, and PATH entries. A process launched with a different working directory may search different locations. A service's working directory is often the system directory, which reduces risk. An interactive application launched from a user folder has more exposure.

### Delay loading and load timing

Some applications load libraries only when a feature is used. A tester may need to trigger the feature in the lab for the load to occur. Others load all dependencies at startup. The timing matters for validation and for detection. A stub library that writes a marker at load time can show when the load happened.

### Architecture and bitness

A 32-bit process loads 32-bit libraries. A 64-bit process loads 64-bit libraries. A stub built for the wrong architecture will not load. A tester records the process architecture and builds the lab stub accordingly. This is a practical source of failed demonstrations.

### Signature and integrity checks

Some applications verify library signatures before loading. A stub that is not signed will be rejected. A tester records this constraint. A path claim requires that the library actually loads. A rejected stub is evidence that the application has a control. [[Mitigation-and-Hardening-PE]] covers signature enforcement as a defense.

### Relationship to unquoted service paths

Both classes arise from ambiguous name resolution. An unquoted service path chooses which executable runs. A DLL search issue chooses which library a process loads. [[Unquoted-Service-Paths]] covers the executable case. A single service can have both issues. Report them separately because remediation differs.

## 3. Technical internals

### Finding bare-name library loads

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-CimInstance Win32_Process | Select-Object ProcessId,Name,ExecutablePath
Get-Process -Name LabApp -Module | Select-Object ModuleName,FileName
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager" /v SafeDllSearchMode
```

The CIM query shows process paths. `Get-Process -Module` lists loaded libraries and their file names. The registry query reads the safe search mode setting. Expected output is a module list and a registry value. Interpretation asks which libraries are loaded from writable directories and whether safe search mode is enabled. Common errors include access denied when listing modules of a privileged process and a missing registry value that means the default applies. Record both.

### Checking directory writability

```powershell
# Illustrative commands. NOT_TESTED on a live host.
$dirs = @("C:\LabApp", "C:\Program Files\LabApp", (Get-Location).Path)
foreach ($d in $dirs) { if (Test-Path $d) { icacls $d | Select-String "Users|Everyone|Authenticated" } }
```

The loop checks access entries for broad trustees in likely search directories. Expected output is filtered access control entries. Interpretation asks whether a trustee controlled by the current user has create-file rights. Deny entries take precedence. A writable application directory is the most common candidate because the loader often searches there early.

### Safe lab demonstration

The lab application runs as LocalSystem from `C:\Program Files\LabApp\service.exe`. It loads `labutil.dll` by bare name. The application directory grants the standard user create rights. Safe search mode is enabled, but the application directory is still searched. The tester builds a harmless stub DLL with a fixed exported function name that the lab application calls. The stub writes a marker file to a lab-only folder when loaded. With authorization, the tester places the stub in the application directory and starts the lab application. A LocalSystem-owned marker confirms the load. The stub is removed and the snapshot reverted. No real payload is used.

The stub source is illustrative and lab-only:

```c
/* Illustrative lab-only stub DLL. NOT_TESTED. Compile for the target architecture. */
#include <windows.h>

BOOL APIENTRY DllMain(HMODULE hModule, DWORD reason, LPVOID reserved) {
    if (reason == DLL_PROCESS_ATTACH) {
        FILE *f = NULL;
        fopen_s(&f, "C:\\Lab\\dll-marker.txt", "w");
        if (f) { fclose(f); }
    }
    return TRUE;
}
```

Objective: prove that the privileged process loaded the library from the user-writable directory. Dependencies: a compiler, a fictional application that calls the matching function, and a lab marker folder. Expected output is a marker file owned by the privileged account. Common errors include wrong architecture, a missing export, a signature check, and safe search mode placing system directories first. Limitations include applications that load by full path, which are not affected.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine. Create a lab-only privileged application that loads a library by bare name. Grant the standard user create rights on its application directory. Snapshot the machine. Define the marker path and allowed changes.

### Step-by-step workflow

1. Record identity and integrity with `whoami /all`.
2. List processes and loaded modules.
3. Identify libraries loaded by bare name.
4. Check safe search mode and Known DLL status.
5. Check writability of likely search directories.
6. Form the hypothesis: this process loads this name from this writable directory.
7. Validate with the harmless stub in the lab.
8. Record the module path, marker owner, and process identity.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a module list and a marker file. A finding requires a privileged process, a bare-name load, a writable directory that wins the search, and an observed marker. A library loaded from a protected system directory is not a path. A rejected stub is a positive control. Interpretation must include architecture and safe search mode.

### Common errors

- Building a stub for the wrong architecture.
- Triggering a load that requires a feature the tester did not use.
- Ignoring safe search mode.
- Assuming a Library is not a Known DLL without checking.
- Treating a module listing as proof of writability without checking permissions.

## 5. Advanced practice

### Extended theory: developer-side controls

Applications can prevent this class by loading libraries with full paths, using `SetDefaultDllDirectories`, or calling `LoadLibraryEx` with flags that restrict search locations. Some frameworks add signature checks. A tester reads documentation and observes behavior. A report can recommend these controls as remediation. The choice depends on the application and its deployment model. Test each recommendation in the lab before recommending it for production.

### Extended workshop: three lab cases

Case one: a LocalSystem service loads a library by bare name from its application directory, which is writable by Users. The stub produces a LocalSystem-owned marker. Confirmed. Remediation uses a full path and restricts the directory.

Case two: the same application loads a Known DLL by name. A stub in the application directory is ignored. No path. The tester records the Known DLL check as the reason.

Case three: safe search mode is disabled and the current working directory is writable. The stub in the working directory is loaded. Confirmed. Remediation enables safe search mode and uses full paths.

### Extended workshop: practice questions

1. Explain how a bare library name triggers a search.
2. State two factors that change the search order.
3. Explain why application directory permissions matter.
4. Describe why architecture must match for a stub.
5. Explain how a Known DLL blocks a path.
6. State the evidence needed to confirm a library load in the lab.

### Extended workshop: reporting checklist

Include the process name and identity, the library name, the resolved module path, the directory permission evidence, safe search mode and Known DLL status, the stub and marker result, and the remediation with full paths. State that the stub was harmless and the lab was restored. Separate this finding from an unquoted path issue if both exist.

## Extended study guide

### Glossary of library terms

A dynamic-link library is a shared library loaded by a Windows process. A module is a loaded library in the process address space. A bare name names a library without a path. An absolute path names one file and skips searching. The loader is the operating system component that resolves and maps libraries. Safe search mode is a setting that changes the order of searched locations. A Known DLL is a system library loaded from a protected location. An export is a function the library provides. Delay loading defers a load until the function is used. A stub is a harmless library used to prove a load. Architecture describes whether a library is 32-bit or 64-bit. A marker is the file the stub creates. A signature check verifies the library's publisher.

### Questions and answers

1. Why does a bare library name create risk? Because the loader searches multiple locations and a writable one may win.

2. What does safe search mode change? It places system directories before the current working directory and PATH entries.

3. Why does the application directory matter? It is often searched early and may be writable by users in a lab with weak permissions.

4. Why do Known DLLs block a path? Windows loads them from a protected location regardless of the search path.

5. Why must the stub match the process architecture? A 32-bit process cannot load a 64-bit library.

6. What is delay loading? The application loads the library only when a function is first used, so the tester may need to trigger a feature.

7. Why is a module listing not enough evidence? It shows where a library loaded from, not whether the directory was writable.

8. How does a signature check affect the result? An unsigned stub is rejected, which is a positive control.

9. What should be reported when a stub is rejected? The control that blocked it and the conclusion that no path was demonstrated.

10. What belongs in remediation? Absolute paths, restricted directories, safe search mode, and platform flags that limit search locations.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Stub not loaded | Wrong search location | Recheck mode and directory order |
| Load rejected | Signature or integrity check | Record as positive control |
| Marker absent | Function not called or delay load | Trigger lab feature only |
| Process failed to start | Architecture mismatch | Rebuild for correct architecture |
| Module from system path | Known DLL or safe mode | Record as limiting condition |

### Cross-reference map

Executable path ambiguity is covered in [[Unquoted-Service-Paths]]. Service account context is covered in [[Windows-Services-PE]]. Folder write rights are covered in [[Permission-Misconfigurations]]. Linux name resolution is covered in [[PATH-Hijacking]]. Module load detection is covered in [[Privilege-Escalation-Detection]]. Use the library name and resolved module path as common identifiers across these notes.

### Reporting checklist

Include the process identity, the library name, the resolved module path, the directory permission evidence, safe search mode and Known DLL status, the architecture, the stub and marker result, and the remediation. State that the stub was harmless and the lab was restored. Separate the finding from unquoted path or file permission findings.

## Detection

Useful signals include a privileged process loading a module from a user-writable directory, a new DLL appearing in an application directory, and a process with an unusual module set. Sysmon can record image loads with event identifiers that include the module path. Endpoint telemetry can correlate the load with the parent process. Central logging prevents local tampering. Baseline normal module sets for privileged applications. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Load libraries by absolute path. Use platform flags that restrict search directories. Keep application directories owned by administrators. Remove write grants for broad groups. Keep safe search mode enabled. Review applications that disable it. Verify signatures where the application supports it. Remove unused applications and services. Centralize module load telemetry. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove stub libraries and markers. Restore directory permissions and application configuration from the snapshot. Confirm the application loads its original modules. Keep only approved evidence. Report any unreverted change.

## Summary

A privileged process that loads a library by bare name can be influenced through the search order. Identify bare-name loads with module listings, check search factors and directory permissions, and validate with a harmless stub in the lab. Remediate with full paths, restricted directories, and safe search mode.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for DLL search order issues. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are bare-name load, search order, and icacls. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- bare-name load: the starting fact that gives the rest of the analysis context.
- search order: the condition that makes a configuration meaningful rather than merely unusual.
- stub library: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use Get-Process -Module and note the exact output.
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

In the lab, A privileged application loaded a library by bare name from its writable application directory, and a stub wrote a system-owned marker. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [Dynamic-link library search order — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order) — Microsoft. Accessed 2026-11-26.
- [LoadLibraryExA function — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryexa) — Microsoft. Accessed 2026-11-26.
- [SetDefaultDllDirectories function — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-setdefaultdlldirectories) — Microsoft. Accessed 2026-11-26.
- [Get-Process — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
- [CWE-427: Uncontrolled Search Path Element](https://cwe.mitre.org/data/definitions/427.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
