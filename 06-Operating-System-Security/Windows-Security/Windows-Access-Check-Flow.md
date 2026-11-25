---
title: Windows Access Check Flow
aliases:
  - Windows Access Check Algorithm
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Access Check Flow

> [!info]+ Key idea
> The Windows access check flows from a handle request through the Object Manager and Security Reference Monitor, evaluates the DACL, privileges and integrity policy, then grants cached rights and optionally writes an audit event.

## 1. Fundamentals

This note presents the complete authorization path as one algorithm. It consolidates [[Object-Manager]], [[Security-Reference-Monitor]], [[Windows-Access-Tokens-Sec]], [[Windows-Security-Descriptors]] and [[DACL-and-ACE-Windows]].

The subject is a thread acting under a token. The object is a resource with a security descriptor. The desired access is a bit mask of requested rights. The result is a grant or denial, plus a set of granted rights stored in a handle.

The check happens when a handle is opened, not on every later use. This is an important performance choice. It means the granted rights are a snapshot and permission changes do not revoke open handles.

> [!note]+ Where the flow starts
> The flow begins in user mode with a Win32 function such as CreateFile or RegOpenKeyEx. It ends in kernel mode with a handle table entry. Everything between is privileged code.

## 2. Technical Internals

The complete flow has nine stages.

1. A thread calls a Win32 function with a desired access mask.
2. The Win32 library converts the call into a Native API call, and the syscall instruction transfers execution to kernel mode.
3. The Object Manager parses the object name and locates or creates the object.
4. The Security Reference Monitor receives the caller's token, the desired access and the object's security descriptor.
5. Generic rights are mapped to object-specific rights through a mapping table.
6. The DACL is scanned in order. Allow entries add rights and deny entries remove them. Owner rights are considered.
7. Privileges in the token are evaluated. Enabled privileges can override parts of the result.
8. Mandatory integrity policy is applied. A lower-integrity subject cannot write to a higher-integrity object.
9. On success, the Object Manager stores the granted rights in a handle table entry and returns the handle. On failure, a status is returned. If a SACL matches and policy is enabled, an audit event is written.

```mermaid
flowchart TD
    A["Win32 function called with desired access"] --> B["Native API and system call gate"]
    B --> C["Object Manager resolves object"]
    C --> D["Security Reference Monitor receives token and descriptor"]
    D --> E["Generic rights mapped to object rights"]
    E --> F["DACL entries scanned in order"]
    F --> G["Owner rights and privileges evaluated"]
    G --> H["Mandatory integrity policy applied"]
    H --> I{"Final decision"}
    I --> J["Deny and return status"]
    I --> K["Grant and store rights in handle"]
    K --> L["Evaluate SACL and write audit event"]
    L --> M["Return handle to caller"]
```

The diagram shows that auditing occurs after the decision but before the handle is returned. The grants are cached, which is why later operations are fast.

A subtle point is the order of DACL evaluation. The scan stops when all requested rights are granted. A deny entry that appears after an allow entry for the same right may therefore have no effect. Windows tools normally place deny entries first.

Another subtle point is impersonation. If a thread is impersonating a client, the reference monitor uses the impersonation token rather than the process primary token. The impersonation level controls what the server may do with that token.

Access rights are explicitly passed by the caller. A program that requests more rights than it needs is more likely to be denied and creates a larger grant in the handle. Least privilege applies at the API call as well as at policy level.

## 3. Security Analysis

The flow is the enforcement mechanism for Windows security. Its correctness determines whether the operating system can protect resources. A bug in any stage can produce a privilege-escalation vulnerability.

The main analytical risk is stale grants. Because rights are cached in the handle, an attacker who already holds a handle keeps access after permissions change. Incident responders should terminate processes when immediate revocation is needed.

A second risk is token composition. Group membership and integrity level are decided at logon. A token with unexpected groups produces unexpected grants. Attacks that inject SID history or steal tokens target this input rather than the algorithm.

A third risk is object selection. A path can be redirected by a symbolic link or reparse point after validation. The access check then applies to a different object than the caller expected. Using handles rather than repeated path strings reduces this risk.

> [!warning+] Grant caching is deliberate
> Changing a file's permissions does not close handles already open to that file. This is expected Windows behaviour, not a bug, but it matters during incident response.

## 4. Practical Implementation

These commands observe parts of the flow. They are read-only.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

Get-Acl reads the descriptor that the reference monitor evaluates. Select-Object prints DACL entries. This is the object side of the flow.

```powershell
whoami /user
whoami /groups
whoami /priv
```

These three commands print the user identifier, groups and privileges in the current token. Together they are the subject side of the flow.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
```

This static .NET call returns the current user security identifier as a string. It is read-only and confirms the identity used in access checks.

```powershell
$acl.GetSecurityDescriptorSddlForm('All')
```

This method prints the whole descriptor in SDDL. It includes owner, group, DACL and SACL. Reading it helps compare expected and actual policy.

```powershell
Get-Command Get-Acl -Syntax
```

Get-Command prints syntax for Get-Acl so you can confirm parameters before scripting.

```powershell
Test-Path -Path 'C:\Windows\System32\drivers\etc\hosts' -PathType Leaf
```

Test-Path performs a simple access check from user code. PathType Leaf requires the target to be a file. It returns a Boolean. This is a safe way to see the final result of a simplified check.

> [!important]+ No modification
> Do not change descriptors or tokens in this exercise. The commands only read state and test a path.

## 5. Advanced Topics

Restricted tokens cause the reference monitor to evaluate the DACL twice. Access is granted only when both the normal token and the restricted identifier set allow it. This implements sandboxing for applications such as browsers. AppContainer adds capabilities to the decision.

Conditional access control entries add an expression to the evaluation. The expression can reference claims in the token, such as a department or device attribute. This supports dynamic access control without many static groups.

Kernel debugging reveals the internal call to the access-check routine. An analyst can set a breakpoint and inspect the token, descriptor and desired access. This is advanced study in an isolated lab.

Researchers study time-of-check to time-of-use issues. A program may validate a path and then open it, with an attacker changing the target between the two calls. Using the handle from the validated open avoids the race.

## Summary

The access check flows from a Win32 call through the system call gate, Object Manager and Security Reference Monitor. It maps generic rights, scans the DACL, evaluates privileges and integrity, caches granted rights in a handle and optionally writes an audit event. Cached grants survive permission changes.

## Cross-Links

- [[Security-Reference-Monitor]] is the decision engine.
- [[Object-Manager]] supplies objects and handles.
- [[Windows-Authentication-Flow]] supplies the token.
- [[Windows-Access-Tokens-Sec]] defines the subject.

## References

- [How DACLs control access](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-an-object) — Microsoft. 2026. Accessed 2026-11-25.
- [Access check](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-check) — Microsoft. 2026. Accessed 2026-11-25.
- [SeAccessCheck](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-seaccesscheck) — Microsoft. 2026. Accessed 2026-11-25.
- [Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
