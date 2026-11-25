---
title: NTFS Permissions on Windows
aliases:
  - Windows NTFS Access Control
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NTFS Permissions on Windows

> [!info]+ Key idea
> NTFS permissions are discretionary access control entries stored in file and folder security descriptors, and effective access is the combined result of explicit entries, inherited entries, group membership and sharing permissions.

## 1. Fundamentals

NTFS is the default Windows file system. It supports per-file and per-folder permissions through security descriptors. Each entry grants or denies a specific right to a user or group. This is discretionary access control applied to storage.

Windows presents two permission views. Basic permissions group low-level rights into familiar options such as Full control, Modify, Read and execute, List folder contents, Read and Write. Advanced permissions expose the individual rights such as Traverse folder, Create files, Write data and Delete subfolders and files.

Permissions apply at two levels for network access. NTFS permissions control local and network file system access. Share permissions control access through a network share. When both apply, the effective access is the more restrictive of the two. This is a common source of confusion.

Ownership matters on NTFS. The owner can change the DACL even if no entry grants that right. Taking ownership requires SeTakeOwnershipPrivilege or current ownership. Administrators often take ownership to recover access to files.

Inheritance propagates entries from a parent folder to children. Entries can apply to the folder only, to subfolders and files, or to both. A child object can block inheritance, which stops parent entries from flowing down.

> [!note]+ Deny and inheritance
> An inherited deny entry still affects a child. To remove it, either change the parent or explicitly block inheritance on the child and remove the inherited entry.

## 2. Technical Internals

NTFS stores security descriptors in the master file table alongside file metadata. When a file is opened, the I/O Manager and Object Manager work with the Security Reference Monitor to evaluate the descriptor before returning a handle. The granted rights are stored with the handle.

File rights are bit masks. Common examples include ReadData, WriteData, AppendData, ReadEA, WriteEA, Execute, ReadAttributes, WriteAttributes and Delete. Basic permissions are predefined combinations. Full control includes all rights including ChangePermissions and TakeOwnership.

Effective access is computed by combining all matching entries. The rules are the same as the general DACL algorithm described in [[DACL-and-ACE-Windows]]. The subject token provides the user SID and group SIDs. Inherited entries are included in the list. A deny entry matching any requested right blocks it if encountered before the right is granted.

Special identities affect evaluation. Creator Owner is replaced by the object's owner during access checks. Authenticated Users includes all users who authenticated, which excludes anonymous access in modern configurations. Everyone includes all interactive and authenticated users.

Share permissions have only three basic levels: Read, Change and Full control. They are evaluated separately from NTFS permissions for network access. The most restrictive result wins. The practical guidance is to grant Everyone Full control at the share level and control access with NTFS permissions, which avoids unexpected intersections.

Reparse points and junctions can redirect a path to another location. Access checks follow the redirect, so permissions on the target apply. Attackers use junctions to mislead applications that validate a path and then operate on a redirected target.

```mermaid
flowchart TD
    A["User requests file access"] --> B{"Network path"}
    B --> C["Share permission evaluated"]
    B --> D["NTFS DACL evaluated"]
    C --> E["More restrictive result chosen"]
    D --> E
    E --> F["Integrity policy applied"]
    F --> G{"Access granted"}
    G --> H["Handle returned with rights"]
    G --> I["Access denied"]
```

The diagram shows two independent permission layers for network paths. Administrators must check both when diagnosing an access failure.

## 3. Security Analysis

NTFS misconfiguration is a frequent cause of privilege escalation. A folder under a user-writable path that is included in a service's DLL search path allows malicious DLL placement. A directory used by a scheduled task that standard users can write allows the task to be replaced or its dependencies hijacked.

Inheritance errors cause over-permissive access. When a folder is created and permissions are copied from a parent that grants broad access, sensitive files inherit those entries. Auditors should inspect the effective access on actual files, not only on the top-level folder.

Ownership abuse is another path. An attacker with the ability to take ownership can rewrite the DACL. Monitoring ownership changes and restricting SeTakeOwnershipPrivilege reduces this risk.

A specific risk is the Everyone group with write access. It effectively allows any process on the network to modify files if the share also allows it. Flag such entries in audits.

NTFS also supports encrypted file system and alternate data streams. Alternate data streams can hide data from directory listings and from some tools. Malware uses them for persistence and staging. They do not change the permission model but matter during investigation.

> [!warning]+ Effective access is the goal
> Do not infer access from one ACE. Combine explicit and inherited entries, group membership, share permissions and integrity policy before concluding that a file is protected.

## 4. Practical Implementation

These commands inspect permissions. They do not change them.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' |
    Select-Object -ExpandProperty Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited -AutoSize
```

Get-Acl reads the descriptor. Select-Object with ExpandProperty prints entries as a list. Format-Table prints four useful columns. This is a safe view of the file DACL.

```powershell
icacls 'C:\Windows\System32\drivers\etc\hosts'
```

The icacls command displays or modifies NTFS permissions. With a single path and no switches it only displays. Output lists trustees and rights in abbreviated form. This is read-only.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' -Audit |
    Select-Object -ExpandProperty Audit
```

Get-Acl normally reads the DACL. The Audit parameter requests the SACL. Select-Object prints audit entries. Viewing them may require SeSecurityPrivilege. This is read-only.

```powershell
Get-SmbShare | Select-Object Name, Path, ShareType
```

Get-SmbShare lists file shares. Select-Object prints name, local path and type. This helps identify where share permissions apply in addition to NTFS permissions.

```powershell
Get-SmbShareAccess -Name 'C$' | Select-Object AccountName, AccessControlType, AccessRight
```

Get-SmbShareAccess reads share permissions for a named share. Select-Object prints trustee, allow or deny type and right. The administrative share C$ is a useful example. This command is read-only.

```powershell
Get-Command icacls -Syntax
```

Get-Command prints syntax for icacls. Confirm switches before using any command that can modify permissions.

> [!important]+ Safe lab work
> Do not run icacls with grant or remove switches on this exercise. When practising permission changes, use a disposable virtual machine and save the original SDDL first.

## 5. Advanced Topics

Effective access tools simulate a specific user and answer whether an operation would be allowed. This is more reliable than manual interpretation. Windows includes an effective access view in the advanced security dialog, and PowerShell scripts can use access-check routines to approximate it. [[Windows-Permission-Audit-PS]] builds a reporting script.

Permission inheritance can be represented in SDDL with flags such as CI for container inherit and OI for object inherit. Reading SDDL allows an auditor to predict what will happen to future children. It is also how Group Policy deploys consistent descriptors.

Dynamic access control uses conditional ACEs based on claims such as department or classification. A file can require both membership in a group and a matching device claim. This reduces the number of groups but complicates troubleshooting.

Researchers study NTFS permission bypasses through symbolic links and junctions. An application that checks a path string and then opens it may be redirected to a different target. Using handles rather than path strings and enabling restrictions on reparse points reduces the risk. This pattern appears in many local privilege-escalation bugs.

## Summary

NTFS permissions are security descriptors on files and folders. Effective access combines explicit and inherited ACEs, group membership, share permissions and integrity policy. Ownership and inheritance are common sources of error. Auditing should compute effective access rather than interpret a single entry.

## Cross-Links

- [[DACL-and-ACE-Windows]] explains the entry model.
- [[Windows-Security-Descriptors]] stores the descriptor.
- [[Windows-Permission-Audit-PS]] automates review.
- Permission labs: `06-Operating-System-Security/Practical-Labs/Access-Control/Windows-NTFS-Permissions-Lab.md`.

## References

- [File system permissions](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights) — Microsoft. 2026. Accessed 2026-11-25.
- [Icacls command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. 2026. Accessed 2026-11-25.
- [Share permissions](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview) — Microsoft. 2026. Accessed 2026-11-25.
- [Access control inheritance](https://learn.microsoft.com/en-us/windows/win32/secauthz/ace-inheritance-rules) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
