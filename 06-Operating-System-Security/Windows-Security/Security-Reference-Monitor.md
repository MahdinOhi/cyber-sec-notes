---
title: Security Reference Monitor
aliases:
  - Windows SRM
  - Windows Access Check Engine
tags:
  - operating-system-security
  - windows-security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Security Reference Monitor

> [!info]+ Key idea
> The Security Reference Monitor is the Windows component that compares a subject's access token with an object's security descriptor and produces the allow, deny and audit decision for every protected object access.

## 1. Fundamentals

A reference monitor is an abstract security concept. It is a component that mediates every access between subjects and objects, cannot be bypassed, is small enough to be analysed, and is tamperproof. Windows implements this concept as an Executive component called the Security Reference Monitor, usually shortened to SRM.

A subject is an active entity that requests access, normally a process or thread acting under an access token. An object is a resource such as a file, registry key, process or device. The security descriptor attached to an object records who owns it, who may use it and which attempts must be audited. The SRM reads that descriptor and the subject's token, then applies an algorithm to reach a decision.

The SRM is central to Windows security because it is invoked by the Object Manager when a handle is opened. That single integration point multiplies its reach to all object types. When Microsoft added mandatory integrity levels, the check was placed in the same path and immediately applied across the system. When auditing policy was expanded, the SRM became the place where audit records are generated.

> [!note]+ Where the decision happens
> The SRM does not perform the file read or the registry write. It decides whether that operation may proceed. The I/O Manager or Configuration Manager then carries it out. Separating decision from action is what makes the mechanism a reference monitor.

## 2. Technical Internals

The internal routine that performs the check is commonly named SeAccessCheck in Microsoft documentation. Its inputs are the security descriptor, the subject's access token, the desired access mask, a set of generic mapping routines and an object type. Its outputs are a grant status, the granted access mask and any remaining access that was denied.

The check proceeds in ordered stages.

1. The SRM checks whether the requested access is granted to the token's user or to one of the token's groups. Each entry in the discretionary access control list is examined in order. An allow entry adds rights to a running grant set. A deny entry removes rights that match. The scan stops when all requested rights are granted or when all entries have been examined.
2. The SRM applies owner rights. The owner of an object has an implicit right to read and write the discretionary access control list, even when no entry says so. This prevents an owner from being locked out of their own object.
3. The SRM evaluates privileges held by the token. Privileges such as SeTakeOwnershipPrivilege and SeBackupPrivilege can override the normal access result. A privilege only helps if it is present and enabled in the token.
4. The SRM applies mandatory integrity policy. A subject at a lower integrity level cannot write to an object at a higher integrity level, even if its user account is listed in the discretionary access control list. Read access is normally allowed upward, and write access downward.
5. The SRM records an audit event when the object's system access control list contains a matching entry and the corresponding audit policy subcategory is enabled.

```mermaid
flowchart TD
    A["Object open request arrives"] --> B["Caller token and desired access mask"]
    B --> C["Object security descriptor loaded"]
    C --> D["Evaluate DACL allow and deny entries"]
    D --> E{"All rights granted"}
    E --> F["Check owner rights and privileges"]
    F --> G["Apply mandatory integrity policy"]
    G --> H{"Final decision"}
    H --> I["Deny and return status"]
    H --> J["Grant and record granted access"]
    J --> K["Evaluate SACL audit entries"]
    K --> L["Write audit event if policy enabled"]
```

This diagram shows that the decision has several layers. A user may satisfy the discretionary list yet still be denied by integrity policy. Conversely, a denial in the discretionary list may be overridden by a privilege that is explicitly enabled.

The access mask is a bit field. Generic rights such as GENERIC_READ and GENERIC_WRITE are translated into object-specific rights through a generic mapping table. File objects, registry keys and process objects each have their own mapping. This is why the same generic constant means slightly different concrete rights on different object types.

The SRM also implements privilege checks used by privileged operations. A caller who wants to shut down the system or load a driver must present a token containing the relevant privilege. This check is similar to an object access check but uses the token's privilege array instead of a security descriptor.

Access tokens carry user and group security identifiers, privileges, a default owner, a default discretionary access control list and an integrity level security identifier. Security descriptors carry owner, group, discretionary list and system audit list. Together they provide both identity and policy. These structures are explained in [[Windows-Access-Tokens-Sec]], [[Windows-SIDs-Sec]] and [[Windows-Security-Descriptors]].

## 3. Security Analysis

The SRM is the most important enforcement point in Windows. Its correctness determines whether the operating system has a meaningful access-control model. A bug that causes an incorrect allow decision is a privilege-escalation vulnerability. A bug that causes an incorrect deny decision is a reliability problem.

The design has several strengths. Centralizing the decision means one implementation can be reviewed and hardened. The separation of token and descriptor means policy can be changed without changing subjects. The integrity layer adds a mandatory control that a user cannot override by editing their own object permissions.

The main analytical caution is that the SRM is only as good as the inputs. If a token contains a forged group, or if a descriptor has been changed by someone with write access to the DACL, the decision will follow those inputs. Attacks against Windows access control often focus on obtaining a token with stronger groups rather than on breaking the SRM algorithm itself. Token theft, delegation abuse and SID history all work this way.

A second caution is that access rights are cached in handles. The SRM runs when the handle is created, not on every later use. A permission change does not revoke an existing handle. This is a performance choice with a security consequence. Incident responders should terminate processes rather than rely only on permission edits.

A third caution is audit volume. The SRM can generate an event for every allowed or denied access when a SACL and audit policy are configured. On a busy file server this can overwhelm the event log and hide meaningful events. Auditing must be scoped carefully. See [[SACL-Windows]] and [[Windows-Security-Auditing]].

> [!warning]+ Deny is not always absolute
> A deny entry in a discretionary list blocks the matching rights for matching trustees. Owner rights and enabled privileges can still produce access to parts of the descriptor. Always evaluate the full algorithm, not a single list entry.

## 4. Practical Implementation

These commands observe the inputs and outputs of access decisions. They are read-only unless noted.

```powershell
whoami /groups
```

The whoami utility prints identity information. The parameter groups requests the list of groups and integrity level in the current token. This shows the exact subjects the SRM will consider. No privilege is needed to read your own token.

```powershell
whoami /priv
```

The parameter priv lists privileges in the current token and whether each is enabled. Privileges appear in the SRM decision after the discretionary list. Interpreting this output helps explain why an operation succeeded or failed.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.Access | Select-Object IdentityReference, FileSystemRights, AccessControlType
```

Get-Acl reads the security descriptor of a file. The Path parameter names the target. The pipeline prints each access control entry with its trustee, rights and allow or deny type. This is the discretionary list the SRM reads. The command only reads.

```powershell
$acl.GetSecurityDescriptorSddlForm('Access')
```

The GetSecurityDescriptorSddlForm method belongs to the .NET DirectorySecurity object returned by Get-Acl. The argument 'Access' requests the discretionary portion in Security Descriptor Definition Language. The output is a compact string used in documentation and scripts.

```powershell
Get-Command Test-Path -Syntax
```

Get-Command prints the syntax of Test-Path. That cmdlet returns whether a path exists, which is a simple form of access check from user code. Knowing its parameters prepares for safe use in later scripts.

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
```

This static .NET call returns the security identifier of the current user. The Value property prints it in string form. That identifier is the first identity the SRM matches against descriptor entries.

> [!important]+ Explain before changing
> Do not edit the hosts file or its permissions for this exercise. Reading a descriptor is safe. Writing one requires ownership or appropriate rights and can break name resolution in the lab.

## 5. Advanced Topics

The SRM caches results in the form of granted access stored in handles. There is no central revocation list. Security researchers study this behaviour when designing revocation systems and when analysing live response, because an attacker's open handles survive permission changes.

Kernel debugging reveals the internal structures used by the SRM, including the subject context built from a token. Analysts can observe SeAccessCheck calls with breakpoints in a lab. This is valuable for understanding why a specific operation failed despite an apparently correct group membership.

The SRM also participates in restricted tokens and AppContainer sandboxes. A restricted token contains two lists of security identifiers, and access is granted only if both the normal token and the restricted list allow it. This implements a form of two-key access control used by sandboxed applications such as browsers. See [[Windows-Access-Tokens-Sec]] for token variants.

Researchers evaluate mandatory integrity policy as a mandatory access control layer. Unlike a discretionary list, the user cannot edit an object's integrity label without the appropriate write right. However, the policy is coarse compared with systems such as SELinux. [[Windows-Integrity-Levels-Sec]] explains the limits, and `06-Operating-System-Security/Linux-Security/SELinux-Architecture-OS.md` offers a comparison by path text.

Microsoft continues to add checks around the SRM. Virtualization-based security protects LSASS and selected secrets, and code-integrity policy restricts which binaries can run. None of these replace the SRM; they add preconditions that decide which subjects and code can be trusted in the first place.

## 7. Worked Access Decision

A concrete example makes the algorithm easier to follow. Imagine a user in the Users group opening a file for read and write access. The file's security descriptor lists three entries. The first entry denies WriteData to a group the user belongs to. The second entry allows ReadData and WriteData to Users. The third entry allows Full control to Administrators.

The desired access mask contains ReadData and WriteData. The reference monitor scans the list in order. The deny entry matches the user's group and removes WriteData from the grant set. The allow entry for Users adds ReadData, but WriteData remains denied. The Administrators entry does not match. The scan ends with WriteData still absent, so the check fails. The Object Manager returns an access denied status and no handle is created.

If the deny entry is moved to the end of the list, the result changes. The Users allow entry grants both rights, and the scan stops as soon as all requested rights are granted. The later deny entry is never examined. This is why entry order is part of the policy, not just presentation.

Privileges can change the outcome in narrow ways. SeRestorePrivilege can override some write checks during a restore operation. SeSecurityPrivilege is required to read or write the SACL. SeTakeOwnershipPrivilege permits taking ownership, after which owner rights allow editing the DACL. A privilege only counts when it is present in the token and enabled. A disabled privilege appears in whoami output but does not influence a decision until AdjustTokenPrivileges enables it.

Integrity policy is the final gate. Suppose the user's token is low integrity because it runs inside a sandbox, and the file is medium integrity. Even if the DACL grants write access, the mandatory policy denies the write. Read access would normally be allowed because the default policy permits reading up. This layered behaviour is why an analyst must check the integrity label as well as the DACL when diagnosing a failure.

Generic rights add another step. A caller that requests GENERIC_READ expects different concrete rights on a file than on a registry key. The generic mapping table translates the request before evaluation. A script that prints a file DACL and a registry DACL side by side will therefore see different masks even though both used the same generic constant.

Restricted tokens perform two evaluations. The reference monitor checks the DACL with the normal identifiers and again with the restricted identifiers. Access is granted only when both pass. A sandboxed browser uses this so that a compromised renderer cannot reach resources outside its grant.

The audit step is independent of the decision. A matching SACL entry and an enabled subcategory produce an event regardless of whether access was granted or denied. Event 4663 records object access with the specific right that was attempted. Event 4656 records the handle request itself. Analysts use both to reconstruct a sequence.

## 8. Troubleshooting Access Decisions

When an access check fails unexpectedly, work through the inputs in order. First confirm the token with whoami /user, whoami /groups and whoami /priv. Look for deny-only groups and disabled privileges. Second read the object descriptor with Get-Acl and examine both explicit and inherited entries. Third check the integrity label. Fourth verify that the object type mapping matches the rights you expected. Finally confirm that a handle opened before a permission change is not the real explanation, because cached grants survive edits.

When an audit event is missing, check both the SACL and the audit policy. A missing entry on the object or a disabled subcategory is enough to suppress the record. Use auditpol /get to inspect policy and Get-Acl -Audit to inspect the object. Only after both are correct should you test again.

> [!note]+ Verification habit
> Change one input at a time in a lab and record the result. This builds an intuitive model of the algorithm that is hard to gain from reading alone.

## Summary

The Security Reference Monitor implements the Windows reference monitor concept. It evaluates the token against the object's security descriptor, applies privileges and integrity policy, grants or denies access, and optionally records audit events. Handles cache the granted rights, so later permission changes do not revoke open handles.

## Cross-Links

- [[Object-Manager]] invokes the SRM when a handle is opened.
- [[Windows-Access-Check-Flow]] presents the complete algorithm as a worked flow.
- [[Windows-Security-Descriptors]] and [[Windows-Access-Tokens-Sec]] define its two main inputs.
- SELinux comparison: `06-Operating-System-Security/Linux-Security/SELinux-Architecture-OS.md`.

## References

- [Security Reference Monitor](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/securing-windows-drivers) — Microsoft. 2026. Accessed 2026-11-25.
- [Access check algorithm](https://learn.microsoft.com/en-us/windows/win32/secauthz/how-dacls-control-access-to-an-object) — Microsoft. 2026. Accessed 2026-11-25.
- [SeAccessCheck documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-seaccesscheck) — Microsoft. 2026. Accessed 2026-11-25.
- [Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
