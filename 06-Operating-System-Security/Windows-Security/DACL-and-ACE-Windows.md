---
title: DACL and ACE on Windows
aliases:
  - Windows Discretionary Access Control List
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DACL and ACE on Windows

> [!info]+ Key idea
> The discretionary access control list is an ordered set of access control entries that grants or denies specific rights to specific security identifiers, and its order determines the result of a Windows access check.

## 1. Fundamentals

A discretionary access control list, shortened to DACL, is part of a security descriptor. It answers the question of who may use an object. Each item in the list is an access control entry, shortened to ACE. An ACE contains a type, a set of rights and a security identifier.

The most common types are access allowed and access denied. An allow ACE grants the listed rights to the listed trustee. A deny ACE blocks the listed rights for the listed trustee. Trustees can be users, groups, well-known identities or integrity levels.

A DACL can be present and empty, which denies everyone. It can be absent, which is a NULL DACL and grants everyone full access. These two states are different and must not be confused.

The list is ordered. The Security Reference Monitor walks it from first to last. When requested rights have all been granted, the scan stops. If a deny entry matches a right that has not yet been granted, the request fails. This is why entry order matters and why Windows tools normally place deny entries first.

> [!note]+ Discretionary means user-controlled
> The owner of an object can normally edit its DACL. This is the defining property of discretionary access control. Mandatory integrity policy described in [[Windows-Integrity-Levels-Sec]] sits above it and cannot be overridden by the owner.

## 2. Technical Internals

An ACE has several fields. The ACE type identifies allow, deny, audit or alarm. Flags record inheritance behaviour. The access mask is a bit field of rights. The security identifier names the trustee. Conditional ACEs add an expression that must evaluate true.

Rights are represented in two forms. Generic rights such as GENERIC_READ are translated into object-specific rights through a mapping table. File rights include ReadData, WriteData, AppendData, ReadPermissions and Delete. Registry rights include QueryValue, SetValue and CreateSubKey. Process rights include Terminate, VM_READ and VM_WRITE.

For files, Windows presents a convenient set of basic rights in the graphical interface. Full control, modify, read and execute, list folder contents, read and write are combinations of the lower-level rights. Advanced permissions expose the individual entries.

Inheritance flags control propagation. "This folder only" applies to the object itself. "Subfolders and files only" applies to descendants but not the folder. "This folder, subfolders and files" applies everywhere. "Apply to this folder and subfolders only" applies to containers. When a new child is created, inherited ACEs are copied into its descriptor and marked with an inherited flag.

Explicit entries take precedence in display over inherited ones, but the access-check algorithm does not treat them specially. It simply scans the combined list in order. Windows normally places explicit deny entries first, then explicit allow entries, then inherited entries.

The evaluation algorithm can be summarised as follows. Start with the requested access mask. Walk the list in order. For each allow ACE whose trustee matches the token, remove the granted rights from the remaining request. For each deny ACE whose trustee matches, remove the denied rights from the granted set and fail if any requested right is denied. When the remaining request is empty, grant. If the list ends with rights still remaining, deny.

```mermaid
flowchart TD
    A["Requested access mask"] --> B["Scan DACL entries in order"]
    B --> C{"Entry type"}
    C --> D["Allow and trustee matches"]
    C --> E["Deny and trustee matches"]
    D --> F["Remove granted rights from request"]
    E --> G["Remove denied rights from grant set"]
    F --> H{"Request empty"}
    G --> I["Access denied"]
    H --> J["Access granted"]
    H --> B
```

The loop in the diagram ends either when all rights are granted or when the list is exhausted. A deny entry seen after an allow has already granted that right does not undo it, which is why order matters.

## 3. Security Analysis

DACL misconfiguration is one of the most common Windows security problems. A folder that grants write access to Users allows any interactive user to plant a malicious DLL. A service binary that users can modify gives them the service's privilege. A registry key that grants write access to a standard user allows persistence through startup values.

Deny entries are useful but easy to misuse. A deny entry that targets a group a user belongs to will block that user even if another entry grants access, because deny entries are normally placed first. Broad deny entries can therefore cause outages. Prefer narrow allow lists over broad denies.

Inheritance causes surprises. A permission change on a parent folder may not affect an existing child that was created before the change or that has protected inheritance. Always inspect effective access on the actual object rather than assuming the parent applies.

Another risk is the Everyone group. Modern versions exclude anonymous users, but Everyone still includes all authenticated users. An Everyone full-control entry is effectively a public write grant. Auditors should flag it.

> [!warning]+ Order changes meaning
> The algorithm stops when all requested rights are granted. A deny entry placed after an allow entry may have no effect. Do not assume that deny always wins; verify the actual list order.

## 4. Practical Implementation

These commands read DACLs. They do not modify them.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' | Select-Object -ExpandProperty Access
```

Get-Acl reads the descriptor. Select-Object with ExpandProperty prints the access entries as a list rather than a nested collection. Each entry shows trustee, rights, access control type and inheritance state.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.Access | Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited -AutoSize
```

The first line stores the descriptor. The second line prints a compact table of DACL entries. Format-Table with AutoSize adjusts column widths. This is a read-only view.

```powershell
$acl.Access | Where-Object { $_.AccessControlType -eq 'Deny' } | Select-Object IdentityReference, FileSystemRights
```

Where-Object filters to deny entries. Select-Object prints trustees and rights. An empty result is common. This is a useful audit step because deny entries deserve extra scrutiny.

```powershell
$acl.Access | Where-Object { $_.IsInherited } | Measure-Object | Select-Object -ExpandProperty Count
```

Where-Object keeps inherited entries. Measure-Object counts them and ExpandProperty prints the number. A count of zero means all entries are explicit.

```powershell
$acl.GetSecurityDescriptorSddlForm('Access')
```

This method prints the DACL in SDDL. Allow entries begin with (A, deny entries with (D. Reading this string helps compare systems.

```powershell
Get-Command Get-Acl -Syntax
```

Get-Command prints syntax for Get-Acl to confirm parameters before scripting.

> [!important]+ Lab boundary
> Use icacls or Set-Acl only in a disposable virtual machine when practising permission changes. Always record the original SDDL so you can restore it.

## 5. Advanced Topics

Conditional ACEs extend the basic model. An entry can grant access only when a claim in the user's token matches an expression, such as a department or a device attribute. This supports dynamic access control scenarios without creating many groups. The trade-off is complexity in troubleshooting.

Restricted tokens add a second DACL evaluation. When the subject has restricted security identifiers, the reference monitor evaluates the object's DACL twice: once with the normal token and once with the restricted set. Access is granted only if both succeed. Sandboxed applications rely on this.

Auditors use effective access tools to answer "can this user do this" directly. Those tools simulate the token and descriptor rather than asking an administrator to interpret entries manually. Windows provides an effective access view in the graphical properties dialog, and PowerShell scripts can approximate it with access-check routines. [[Windows-Permission-Audit-PS]] builds a safe reporting script.

Researchers study ACE ordering bugs in software installers. An installer that rewrites a descriptor by appending entries can accidentally place a deny entry after an allow entry, weakening intended restrictions. Reviewing generated SDDL after a software installation is a good verification step.

## Summary

The DACL is an ordered list of allow and deny ACEs that decides object access. Rights are bit masks mapped per object type, and inheritance propagates entries to children. Order matters because the scan stops when all requested rights are granted. Misconfiguration is a common privilege-escalation path.

## Cross-Links

- [[Windows-Security-Descriptors]] holds the DACL within the descriptor.
- [[Security-Reference-Monitor]] evaluates the list.
- [[SACL-Windows]] covers the audit list.
- [[NTFS-Permissions-Windows]] applies the model to files.

## References

- [DACLs and ACEs](https://learn.microsoft.com/en-us/windows/win32/secauthz/discretionary-access-control-list) — Microsoft. 2026. Accessed 2026-11-25.
- [Access control entries](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-entries) — Microsoft. 2026. Accessed 2026-11-25.
- [How DACLs control access](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-an-object) — Microsoft. 2026. Accessed 2026-11-25.
- [ACE inheritance rules](https://learn.microsoft.com/en-us/windows/win32/secauthz/ace-inheritance-rules) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
