---
title: Native API and Win32
aliases:
  - Windows Native API
  - Win32 Subsystem
tags:
  - operating-system-security
  - windows-security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Native API and Win32

> [!info]+ Key idea
> Win32 is the documented application interface that most programs use, while the Native API in ntdll.dll is the lower-level interface that translates Win32 calls into Windows system calls.

## 1. Fundamentals

An application programming interface, shortened to API, is a set of functions a program can call. Windows exposes several layers of API. The Win32 API is the documented, stable layer used by most applications. Functions such as CreateFile, RegOpenKeyEx and CreateProcess belong to Win32.

Below Win32 sits the Native API. Its functions live in ntdll.dll and have names beginning with Nt or Zw. The Native API is closer to the Executive services. It is not a supported programming interface for ordinary applications, and Microsoft may change it between builds.

The relationship is straightforward. A Win32 function in kernel32.dll, advapi32.dll or user32.dll performs checks and translations, then calls a matching Native API function. For example, CreateFile eventually calls NtCreateFile. RegOpenKeyEx eventually calls NtOpenKey. The Native API stub then issues the system call described in [[Windows-System-Calls]].

Environment subsystems are the user-mode servers that present these APIs. Win32 is the main subsystem. Its client DLLs run in every process, while parts of the window manager run in a privileged user-mode process. This is why desktop applications depend on a working Win32 subsystem.

> [!note]+ Stability boundary
> Microsoft supports Win32 for application developers. The Native API is documented for driver and system developers but is not guaranteed to remain stable. A security tool that uses it must account for version differences.

## 2. Technical Internals

The main Win32 libraries have distinct roles.

- kernel32.dll contains core services such as file, process and memory functions.
- advapi32.dll contains security, registry and service functions.
- user32.dll contains window management and user interface functions.
- gdi32.dll contains graphics device interface functions.
- shell32.dll and shlwapi.dll contain shell-related helpers.

Each library links against ntdll.dll. When a function is called, it may validate arguments, convert Unicode strings, acquire a lock, or merge several Native calls into one operation. The Native API stub then prepares registers and executes the syscall instruction.

Ntdll.dll also contains the loader. The loader maps executable images, resolves imports and runs initializers. It is present in every user-mode process and is the first library loaded. Because the loader runs before most security products can initialize, attackers target it with techniques such as DLL search order hijacking and side loading.

The Native API exposes information that Win32 does not. Examples include detailed process information, system information classes and direct object operations. Security tools use these functions to build a more complete view than Win32 allows. The cost is fragility: a structure layout can change between builds, and an incorrect assumption can crash the tool.

Some Native API calls allow operations that Win32 intentionally restricts. NtQueryInformationProcess can reveal debug ports and image base addresses. NtSetInformationProcess can change process properties. These functions are legitimate but are also used by malware for anti-analysis and injection. Understanding them helps an analyst interpret behaviour.

```mermaid
flowchart TD
    A["Application calls Win32 function"] --> B["kernel32 advapi32 or user32"]
    B --> C["Argument conversion and validation"]
    C --> D["ntdll Native API stub"]
    D --> E["syscall instruction"]
    E --> F["Kernel Executive handler"]
    F --> G["Result status returned"]
    G --> H["Win32 converts status and sets last error"]
    H --> I["Application receives result"]
```

The diagram shows that Win32 adds a translation layer on both sides. On the way in it validates and converts. On the way out it converts NTSTATUS values into Win32 error codes. This is why the same failure can appear with different codes in different tools.

Direct Native API use bypasses the Win32 layer but not the kernel. An attacker who calls NtCreateFile directly still faces the Object Manager and Security Reference Monitor. The benefit is reduced visibility to tools that hook only Win32 functions. This is why modern endpoint agents place hooks or callbacks at lower levels.

WOW64 adds another layer for 32-bit processes on 64-bit Windows. A 32-bit process loads a 32-bit ntdll.dll that translates calls into the 64-bit Native API. Structure layouts differ between the two, so the translation layer converts them. Analysts must know the process architecture when interpreting module lists and memory addresses.

## 3. Security Analysis

The layering gives defenders both advantages and problems. Win32 is stable and documented, so ordinary applications are easy to analyse. The Native API gives deeper visibility, so security products use it. Attackers also use it to reduce their footprint.

A major risk is API hooking. Security products historically patched user-mode functions to observe behaviour. Malware responded by loading a clean copy of ntdll.dll from disk and calling syscalls directly. This cat-and-mouse game showed that user-mode hooks are not a security boundary. Kernel callbacks and event tracing are more robust because they do not depend on the integrity of a process's loaded modules.

A second risk is the loader. DLL search order hijacking, phantom DLL loading and side loading all exploit how ntdll resolves dependencies. A malicious DLL placed earlier in the search path can execute inside a legitimate signed process. Mitigations include using absolute paths, enabling safe DLL search mode and signing binaries. See [[Windows-Hardening]].

A third risk is information leakage through Native API queries. A process can query its own integrity level, token privileges, debug status and loaded modules. Malware uses this to decide whether it is running under analysis. Defenders should expect such checks and avoid treating a clean result as proof of safety.

> [!warning]+ Native API is not stealth
> Calling ntdll directly avoids some user-mode hooks. Kernel-generated telemetry such as process creation and image load events still occurs. Detection should rely on those sources.

## 4. Practical Implementation

These read-only commands show how to inspect the libraries involved.

```powershell
(Get-Process -Id $PID).Modules | Where-Object { $_.ModuleName -match 'ntdll|kernel32|advapi32|user32' } | Select-Object ModuleName, FileName
```

The parentheses evaluate the current process object. The Modules property lists loaded modules. Where-Object uses a regular expression to keep four common libraries. Select-Object prints module names and file paths. This confirms which layers are loaded in the current process.

```powershell
Get-Item 'C:\Windows\System32\ntdll.dll' | Select-Object FullName, Length, LastWriteTime, VersionInfo
```

Get-Item returns a file object. Select-Object prints its path, size, modification time and version information. The VersionInfo property contains product and file version fields. This read-only check helps confirm which Windows build the library belongs to.

```powershell
(Get-Item 'C:\Windows\System32\ntdll.dll').VersionInfo.FileVersion
```

This expression reads the FileVersion field from the version information resource. It returns a string. Use it when comparing behaviour across systems.

```powershell
Get-Process | Where-Object { $_.Modules.ModuleName -contains 'ntdll.dll' } | Select-Object -First 10 ProcessName, Id
```

Get-Process lists processes. Where-Object checks the Modules collection of each process for ntdll.dll. Select-Object limits output. Accessing Modules for every process can be slow and may fail for protected processes, so this is a small lab-only demonstration.

```powershell
Get-Command Get-Process -Syntax
```

Get-Command prints the syntax of Get-Process. Confirming parameters before scripting prevents mistakes with filters and property names.

```powershell
whoami /groups
```

The whoami utility prints group membership and integrity level. It obtains this through Win32 and Native API calls on the current token. This connects the API layers to the access-control topics that follow.

> [!note]+ Illustrative output
> Module lists and versions depend on the machine. Record actual observations rather than assuming a particular list of DLLs.

## 5. Advanced Topics

Security research often uses the Native API to build tools that are harder to mislead. Direct system information queries can reveal the true image base of a process, which helps detect process hollowing. Enumeration of loaded modules through the PEB can be compared with loader data to find manually mapped code.

Another advanced topic is API set resolution. Modern Windows uses API set contracts such as api-ms-win-core-file-l1-1-0.dll to decouple Win32 functions from specific binaries. At run time these contracts resolve to real implementations. Analysts who assume that a function always lives in kernel32.dll may reach the wrong conclusion.

Plug and Play and power management functions also travel through these layers, but their security impact is lower than file and process calls. The most important area for a student is the relationship between Win32 validation and kernel enforcement. A Win32 function that rejects an invalid parameter does so for usability and safety. The kernel repeats critical checks because user-mode code cannot be trusted.

For detection engineering, image load events are especially useful. They are generated by kernel callbacks and include the path of every DLL mapped into a process. A DLL loaded from a user-writable directory into a high-value process is a strong signal. [[Sysmon-OS]] covers the configuration that collects these events.

## Summary

Win32 is the stable documented API, and the Native API in ntdll.dll is the lower layer that turns calls into system calls. Win32 adds validation and error conversion. The Native API offers deeper visibility but no extra privilege. Neither layer bypasses kernel access checks.

## Cross-Links

- [[Windows-System-Calls]] covers the syscall transition itself.
- [[Windows-NT-Architecture]] shows where the layers sit.
- [[Process-Manager-Windows]] explains the loader and process creation.
- Sysmon configuration: [[Sysmon-OS]].

## References

- [Win32 API documentation](https://learn.microsoft.com/en-us/windows/win32/api/) — Microsoft. 2026. Accessed 2026-11-25.
- [API sets](https://learn.microsoft.com/en-us/windows/win32/win7appqual/api-sets) — Microsoft. 2026. Accessed 2026-11-25.
- [Dynamic-link libraries](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-libraries) — Microsoft. 2026. Accessed 2026-11-25.
- [Windows internals reference](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
