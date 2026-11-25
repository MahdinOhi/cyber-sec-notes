---
title: Windows Security Descriptors
aliases:
  - Windows SD
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Descriptors

> [!info]+ Key idea
> A Windows security descriptor is the data structure attached to a securable object that records its owner, primary group, discretionary access list and system audit list, and it is the object side of every access check.

## 1. Fundamentals

A security descriptor is the set of security information attached to a securable object. Almost every Windows object that can be shared has one: files, folders, registry keys, processes, services, printers and kernel objects.

The descriptor contains four main parts. The owner is the security identifier of the account that controls the object. The primary group is used mainly by POSIX support. The discretionary access control list, shortened to DACL, lists who may use the object. The system access control list, shortened to SACL, lists which attempts should be audited.

A descriptor also has control flags. They record whether the DACL or SACL is present, whether entries were auto-inherited and whether inheritance is protected. A NULL DACL is different from an empty DACL. A NULL DACL grants everyone full access, while an empty DACL grants no one access. Confusing the two is a common configuration error.

Security descriptors can be expressed in a compact text form called Security Descriptor Definition Language, shortened to SDDL. SDDL is used in documentation, scripts and Group Policy. Learning to read it makes permission analysis much faster.

> [!note]+ Owner rights
> The owner can always read and write the DACL, even when no entry in the list grants that access. This prevents an owner from losing control of an object, but it also means ownership transfer is a powerful operation.

## 2. Technical Internals

The structure has a header followed by the four components. The header contains a revision number, control flags and offsets to the owner, group, DACL and SACL. Offsets allow the components to be stored in any order.

Each access control list is a header followed by access control entries. An entry contains a type flag, rights mask and a security identifier. The DACL uses allow and deny entries. The SACL uses audit and alarm entries. The Security Reference Monitor evaluates the lists in order, so entry position matters.

Inheritance controls how descriptors propagate. On NTFS folders, entries can be marked to inherit by child files, child folders, or both. When a new file is created, the file system combines inherited entries with explicitly assigned ones. The control flags record which entries came from a parent. Blocking inheritance sets a protected flag and prevents parent entries from flowing down.

SDDL encodes each part with short labels. "D:" begins the DACL and "S:" begins the SACL. "O:" begins the owner and "G:" begins the group. Inside a list, parentheses surround each entry. "A" means allow, "D" means deny and "AU" means audit. Rights such as "FA" for file all access or "KR" for key read are abbreviated. The string "O:SYG:SYD:PAI(A;;FA;;;SY)" describes an object owned by System with one allow entry for System.

The Security Reference Monitor reads the descriptor when a handle is opened. It uses the owner, DACL and SACL during its algorithm. The primary group is rarely used in modern access checks. Because the descriptor is stored with the object, the same access-check code works for unrelated object types.

```mermaid
flowchart TD
    A["Securable object"] --> B["Security descriptor header"]
    B --> C["Owner SID"]
    B --> D["Primary group SID"]
    B --> E["DACL access control entries"]
    B --> F["SACL audit entries"]
    E --> G["Security Reference Monitor access decision"]
    F --> H["Audit event generation"]
    C --> I["Implicit owner rights"]
    I --> G
```

The diagram shows that one structure feeds both access control and auditing. A change to the descriptor changes both behaviours.

## 3. Security Analysis

Security descriptors are the policy store for Windows authorization. Incorrect descriptors are a leading cause of privilege escalation and data exposure. A folder with a NULL DACL allows any user to modify its contents. A service with a writable binary path allows a standard user to replace the executable and gain the service's privilege.

A key risk is inheritance. Administrators often expect a permission change on a parent folder to apply everywhere. Existing objects may have protected inheritance or explicit entries that override the change. Auditing effective access is more reliable than inspecting a single parent entry. See [[NTFS-Permissions-Windows]].

A second risk is ownership. Taking ownership requires SeTakeOwnershipPrivilege or being the current owner. Once ownership is acquired, the DACL can be rewritten. Attackers with administrative privilege commonly take ownership of protected objects to bypass restrictions. Monitoring ownership changes is therefore valuable.

A third risk is descriptor tampering in the kernel. A driver with arbitrary write access can change a descriptor in memory without generating a normal audit event. Virtualization-based security and code integrity reduce this class of attack.

> [!warning]+ NULL and empty are opposites
> A NULL DACL grants all access to everyone. An empty DACL denies all access. Always verify which one a tool reports before concluding that an object is protected.

## 4. Practical Implementation

These commands read descriptors. They do not change permissions.

```powershell
Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts' | Format-List
```

Get-Acl reads the security descriptor of the file. The Path parameter identifies the target. Format-List shows owner, group, access entries and audit entries. This is the descriptor the reference monitor would use.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.Owner
$acl.Group
```

The first line stores the descriptor. The second and third lines print owner and group security identifiers. This separates the two fields clearly.

```powershell
$acl.Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

The Access property lists discretionary entries. Select-Object prints trustee, rights, allow or deny type and inheritance flag. This is the DACL in readable form.

```powershell
$acl.GetSecurityDescriptorSddlForm('All')
```

The GetSecurityDescriptorSddlForm method returns the descriptor in SDDL. The argument 'All' requests owner, group, DACL and SACL. The output is a single compact string. This is read-only.

```powershell
$acl.Sddl
```

The Sddl property is a shortcut for the same string on many descriptor objects. Use it to verify the result of the previous method.

```powershell
Get-Command Get-Acl -Syntax
```

Get-Command prints the syntax of Get-Acl so you can confirm safe parameters before scripting.

> [!important]+ No writes
> Do not use Set-Acl or icacls with write switches in this exercise. Changing descriptors can lock you out of files or weaken security. Use a disposable virtual machine for any permission lab.

## 5. Advanced Topics

Advanced analysts use SDDL in Group Policy to set permissions on services, files and registry keys without writing scripts. A Group Policy Object can enforce a descriptor so that local changes are overwritten at the next policy refresh. This is a reliable way to deploy a baseline.

Descriptors also carry conditional access entries. A conditional entry grants access only when a claim in the token matches an expression, such as a department attribute. This is part of dynamic access control and reduces the need for many static groups. It also increases configuration complexity.

The Kernel Security Reference Monitor enforces descriptors on kernel objects such as ALPC ports and events. Attackers enumerate these objects to find weak descriptors that allow a low-privilege process to connect to a privileged service. [[Object-Manager]] explains the namespace where these objects live.

Researchers study descriptor precedence. Deny entries are evaluated before allow entries only if they appear first in the list, because the algorithm scans in order. Windows normally inserts deny entries at the beginning when permissions are edited through standard tools, but a program that appends entries manually can create surprising results.

## Summary

A security descriptor records owner, primary group, DACL and SACL for a securable object. The reference monitor uses it for access decisions and audit generation. A NULL DACL grants everyone access, an empty DACL denies access, and inheritance controls how entries propagate.

## Cross-Links

- [[DACL-and-ACE-Windows]] examines allow and deny entries.
- [[SACL-Windows]] examines audit entries.
- [[Windows-Access-Check-Flow]] applies the descriptor in a full algorithm.
- [[Windows-Permission-Audit-PS]] automates descriptor review.

## References

- [Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. 2026. Accessed 2026-11-25.
- [Security Descriptor Definition Language](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptor-definition-language) — Microsoft. 2026. Accessed 2026-11-25.
- [DACLs and ACEs](https://learn.microsoft.com/en-us/windows/win32/secauthz/discretionary-access-control-list) — Microsoft. 2026. Accessed 2026-11-25.
- [Get-Acl cmdlet](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
