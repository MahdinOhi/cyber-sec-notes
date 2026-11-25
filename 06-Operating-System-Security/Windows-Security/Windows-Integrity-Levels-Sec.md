---
title: Windows Integrity Levels
aliases:
  - Mandatory Integrity Control
  - Windows MIC
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Integrity Levels

> [!info]+ Key idea
> Mandatory Integrity Control places subjects and objects into ordered trust levels and blocks a lower-integrity process from writing to a higher-integrity object even when its user account is allowed by the discretionary list.

## 1. Fundamentals

Windows integrity levels add a mandatory access control layer on top of discretionary access control. Every process token and every securable object can carry an integrity level. The common levels are untrusted, low, medium, medium plus, high, system and protected process.

The default integrity level for a standard user process is medium. An elevated administrator process runs at high. A protected browser renderer often runs at low. System services run at system. The integrity level is stored as a special security identifier in the token or object descriptor.

The core rule is simple. A subject may read an object at a higher integrity level, but may not write to it. A subject may write to an object at a lower or equal level. This is sometimes described as no write up, read up allowed.

Mandatory Integrity Control matters because discretionary permissions are user-controlled. If malware runs inside the user's account, it could otherwise edit any object the user can edit. By giving sensitive objects a higher integrity label, Windows prevents that malware from changing them without elevation.

> [!note]+ Mandatory means not user-controlled
> The owner of an object can edit the DACL but cannot simply ignore the integrity label. Writing a higher-integrity label requires the appropriate privilege, which a normal user process does not have.

## 2. Technical Internals

The integrity level is represented by a security identifier with the form S-1-16 followed by a level value. Medium integrity is S-1-16-8192 and high integrity is S-1-16-12288. The token holds this SID with a special attribute that marks it as the mandatory label.

Objects carry the integrity SID in their security descriptor. When a file or registry key has no explicit label, Windows assigns a default based on the location and the creating process. Files in a user profile normally inherit medium integrity. Some system resources carry higher labels.

During an access check the Security Reference Monitor applies a stage after the discretionary evaluation and privileges. It computes an effective write access mask and compares the subject integrity SID with the object integrity SID. If the subject level is lower and the requested access includes write rights, the check fails regardless of the DACL result.

The policy can be tuned with flags. Some objects allow read up to be restricted, which prevents a lower-integrity process from reading higher-integrity data. This is used for special cases such as the virtualized registry and certain APIs. Most objects use the default policy of read up allowed.

User Interface Access, shortened to UIAccess, is a special integrity-related flag. A process with UIAccess can interact with the secure desktop and elevated windows, which makes it powerful. Only signed binaries in secure locations can request it. Malware that obtains UIAccess could potentially interact with elevation prompts, which is why Windows restricts it.

Integrity levels interact with User Account Control. The filtered token from UAC has medium integrity, and the full token has high integrity. A medium-integrity process cannot write to a high-integrity object such as a protected system binary. This is one reason UAC reduces the impact of malware.

```mermaid
flowchart TD
    A["Access request from subject"] --> B["Token integrity SID read"]
    B --> C["Object integrity SID read"]
    C --> D{"Requested access includes write"}
    D --> E["No mandatory write restriction"]
    D --> F["Subject level below object level"]
    F --> G["Write access denied"]
    E --> H["Discretionary DACL decision stands"]
    G --> I["Audit event if configured"]
    H --> I
```

The diagram shows that the mandatory check can override a discretionary allow. An attacker who edits the DACL to grant themselves access still cannot write up.

## 3. Security Analysis

Mandatory Integrity Control is a coarse but reliable boundary. It protects system binaries, privileged registry keys and secure desktops from processes running at medium or low integrity. Browser sandboxes rely on low integrity to limit the damage of a compromised renderer.

The main limitation is granularity. Levels are ordered but there are few of them. Unlike SELinux, Windows integrity levels do not express detailed types or per-resource policies. A low-integrity process can still read much of the file system and connect to network resources. See `06-Operating-System-Security/Linux-Security/SELinux-Architecture-OS.md` for a richer mandatory model.

A second limitation is that integrity labels must be applied correctly. If a sensitive object is not labelled high, the mandatory layer provides no protection. Administrators must identify and label high-value resources explicitly.

A third issue is write up blocking does not stop reading. A low-integrity process can read a high-integrity file if the DACL allows it. Data theft is therefore still possible. Policies that require read-up restriction exist but are less common.

> [!warning]+ Integrity is coarse
> Mandatory Integrity Control protects against straightforward write escalation. It does not provide fine-grained policy or prevent reading. Combine it with DACLs, application control and Credential Guard.

## 4. Practical Implementation

These commands display integrity levels. They are read-only.

```powershell
whoami /groups
```

The whoami utility prints groups and the mandatory label in the current token. Look for the Mandatory Label entry and its level. This is the subject integrity used by access checks.

```powershell
Get-Process -Id $PID | Select-Object Id, ProcessName, StartTime
```

Get-Process selects the current process. Select-Object prints basic metadata. Process integrity is not exposed directly by this cmdlet, so whoami remains the primary source.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' | Format-List
```

Get-Acl reads the descriptor. Format-List shows all properties, including the SACL where the integrity label may appear as a mandatory label entry. This is read-only.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.GetSecurityDescriptorSddlForm('All')
```

The method prints the full descriptor in SDDL. A mandatory label entry appears with the label S-1-16 value. This helps verify object integrity.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().Groups |
    Where-Object { $_.Value -like 'S-1-16-*' } | Select-Object Value
```

This expression gets group security identifiers from the current identity. Where-Object keeps integrity SIDs, which begin with S-1-16. Select-Object prints their values. It is read-only.

```powershell
Get-Command Get-Acl -Syntax
```

Get-Command prints syntax for Get-Acl so you can confirm parameters before scripting.

> [!important]+ No relabelling
> Do not change integrity labels in a production system. Setting a label incorrectly can make files unwritable by legitimate processes. Practise only in a disposable lab.

## 5. Advanced Topics

Protected Process Light builds on integrity concepts. A protected process has a protection level stored in the process object. Higher levels cannot be opened with powerful rights by lower levels. LSASS can run as a Protected Process Light, which blocks credential dumping by normal user-mode tools. See [[LSASS]].

AppContainer sandboxes use integrity plus capability SIDs. A store application runs at low integrity and can only access resources granted by its capabilities. This is stronger than integrity alone because access requires both the level and a specific capability.

Researchers study integrity policy flags. The NoWriteUp policy is the default for writes. Some objects use NoReadUp to block reading from lower integrity subjects. Misconfigured flags can create unusable resources or unexpected leaks.

For defenders, integrity level telemetry is useful in process monitoring. A low-integrity process that spawns a high-integrity child without a consent event is suspicious. Endpoint agents record integrity levels in process creation events, which supports this detection. [[Sysmon-OS]] covers event collection.

## Summary

Mandatory Integrity Control adds ordered trust levels to Windows. A lower-integrity subject cannot write to a higher-integrity object even with DACL permission. The default is medium for user processes and high for elevated ones. It is a coarse but reliable layer that supports sandboxes and protects privileged resources.

## Cross-Links

- [[Windows-Access-Tokens-Sec]] stores the integrity SID in the token.
- [[UAC-Windows]] produces medium and high tokens.
- [[Security-Reference-Monitor]] applies the mandatory check.
- SELinux comparison: `06-Operating-System-Security/Linux-Security/SELinux-Architecture-OS.md`.

## References

- [Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. 2026. Accessed 2026-11-25.
- [Integrity levels and policies](https://learn.microsoft.com/en-us/windows/win32/secauthz/windows-integrity-levels) — Microsoft. 2026. Accessed 2026-11-25.
- [UIAccess](https://learn.microsoft.com/en-us/windows/win32/winauto/uiaccess) — Microsoft. 2026. Accessed 2026-11-25.
- [Protected processes](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/protected-processes) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
