---
title: DACL and ACE
aliases:
  - DACL and ACE
  - Discretionary Access Control List
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DACL and ACE

> [!info]+ Key idea
>
> A discretionary access control list (DACL) is an ordered list of access control entries attached to a Windows object. Each entry grants or denies specific rights to a trustee, and the kernel walks the list in order until the requested rights are all granted or a denial stops the check.

## Introduction and purpose

The DACL is where Windows records who may use an object. It is stored inside the object's security descriptor. Each entry is an access control entry (ACE) that names a trustee, usually a security identifier, and a set of rights with an allow or deny type. The ordered nature of the list is crucial: placement changes outcomes. See [[Security-Descriptors]] and [[Windows-SIDs]].

This model is more expressive than Unix mode bits but harder to reason about. A single object may have dozens of entries mixing users, groups, inherited rules, and conditions. Understanding the evaluation order is the key skill. See [[Rule-Based-Access-Control]].

> [!note]+ DACL versus SACL
>
> The DACL controls access. The SACL controls auditing of access attempts. Both live in the same security descriptor but serve different purposes. See [[SACL-and-Auditing]].

## Depth level 1: fundamentals

### Entry structure

An ACE contains a type (allow or deny), a set of access rights, and a trustee SID. Some ACE types include conditions or object specific identifiers. A simple example allows the group Users to read and execute a file. Another denies a specific user write access. See [[Windows-SIDs]].

### Access rights

Rights can be basic values such as read, write, execute, and full control, or finer values such as reading a file's attributes. A set of rights is called an access mask. When a thread requests access, it asks for a mask; the check succeeds when the DACL grants every requested bit.

### Allow and deny

An allow entry grants rights to its trustee. A deny entry blocks rights. Because evaluation is ordered, a deny before an allow wins for overlapping rights; a deny after a broad allow is shadowed. Microsoft documents a preferred order for this reason. See [[Default-Deny]].

## Depth level 2: technical internals

### Evaluation algorithm

The kernel walks the DACL from the first entry. If a deny entry matches a requested right, the check fails immediately. If an allow entry grants rights, those rights are accumulated. The check succeeds when all requested rights are accumulated. If the list ends with rights still missing, access is denied. A null DACL grants all access; an empty DACL grants none. See [[Windows-Access-Tokens]].

```mermaid
flowchart TD
    A["Thread requests an access mask"] --> B["Take next DACL entry"]
    B --> C{"Deny entry matches requested right"}
    C -->|Yes| D["Deny immediately"]
    C -->|No| E{"Allow entry grants rights"}
    E -->|Yes| F["Add rights to accumulated set"]
    F --> G{"All requested rights granted"}
    G -->|Yes| H["Allow and return handle"]
    G -->|No| B
    E -->|No| B
    B --> I{"End of list"}
    I -->|Yes| D
```

The loop shows why order matters. A broad allow early in the list can satisfy the request before a later deny is seen.

### Preferred entry order

Microsoft recommends: explicit deny entries first, then explicit allow entries, then inherited deny entries, then inherited allow entries. This ensures that a deliberate denial is evaluated before any grant that could shadow it. Administrators often violate this order by appending new allow rules at the end.

### Inherited entries

Entries can be marked as inherited from a parent. Windows applies inheritance when an object is created, and can propagate changes from parent to child depending on flags. Inherited entries appear in the DACL alongside explicit entries and are evaluated in the same order. See [[Permission-Inheritance]].

## Depth level 3: security analysis

### Shadowed deny entries

A deny entry placed after an allow that covers the same right never takes effect. This is a common and dangerous mistake. Tools that display the list in order help reveal it. A security review should simulate requests against the list. See [[Rule-Based-Access-Control]].

### Broad grants

An entry granting full control to a broad group such as Everyone or Authenticated Users exposes the object to many accounts. Review entries that name well known groups. Prefer narrow groups and specific rights. See [[Least-Privilege]].

### ACE conditions

Modern Windows supports conditional ACEs that evaluate attributes of the token, such as device membership or claims. These add expressiveness but also complexity. A condition that references an attribute that is absent may evaluate in a surprising way. Test conditions with representative tokens.

### Detection

Audit DACL changes on sensitive objects and review entries periodically. Export DACLs in SDDL form and compare against a baseline. Alert when a broad group receives rights on a protected resource. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Create a test folder in the lab before changing entries.

### Viewing entries in order

```powershell
# Show DACL entries with their position
$acl = Get-Acl -Path C:\Lab
$index = 0
$acl.Access | ForEach-Object {
    "$index : $($_.AccessControlType) $($_.IdentityReference) $($_.FileSystemRights) inherited=$($_.IsInherited)"
    $index++
}
```

- `Get-Acl` reads the descriptor.
- `$acl.Access` is the entry list in order.
- `ForEach-Object` prints the position, type, trustee, rights, and inheritance flag.
- `$index++` advances the counter.

Expected output is a numbered list. No elevation is needed to read a DACL you have rights to. See [[Security-Descriptors]].

### Adding a deny entry in the correct order

```powershell
# Build a deny ACE for a lab user
$acl = Get-Acl -Path C:\Lab\demo.txt
$sid = [System.Security.Principal.NTAccount]::new("LabUser").Translate(
    [System.Security.Principal.SecurityIdentifier])
$deny = New-Object System.Security.AccessControl.FileSystemAccessRule(
    $sid, "Write", "Deny")

# Insert it at the beginning using a fresh descriptor
$acl.SetAccessRuleProtection($true, $false)
$acl.AddAccessRule($deny)
Set-Acl -Path C:\Lab\demo.txt -AclObject $acl
```

- `NTAccount` and `Translate` resolve a name to a SID.
- `FileSystemAccessRule` builds a deny entry with the Write right.
- `SetAccessRuleProtection($true, $false)` removes inherited entries.
- `AddAccessRule` adds the deny. Because inherited entries are removed, it appears near the front.
- `Set-Acl` writes the descriptor.

Expected result is a deny entry that takes effect. Verify by attempting a write as that user. Keep this in the lab; a wrong rule can lock you out. See [[NTFS-Permissions]].

## Depth level 5: advanced topics

### Object specific ACEs

Some objects support ACEs that apply only to a class of child objects, such as a user or group in Active Directory. These use object GUIDs to identify the class. They allow fine control over which objects a delegated administrator can create. See [[Permission-Inheritance]].

### Conditional ACEs and claims

Claims are attributes in a token supplied by a trusted issuer. A conditional ACE can grant access only when a claim matches a value, for example a department name. This is an application of attribute based access control inside the Windows DACL. The token must be validated for the condition to be trustworthy. See [[ABAC]].

### DACLs on non-file objects

Services, registry keys, printers, and kernel objects all use DACLs. Tools differ: `sc.exe sdshow` for services, `Get-Acl` for registry and files, and specialised APIs for kernel objects. Weak DACLs on services are a well known escalation path. See [[Privilege-Escalation-AC]].

### Comparison with POSIX ACLs

| Feature | Windows DACL | POSIX ACL |
|---|---|---|
| Order | Significant | Irrelevant |
| Explicit deny | Yes | No |
| Evaluation | Accumulate until satisfied | Single matching entry set |
| Inheritance | ACE flags | Default ACL |
| Conditions | Conditional ACEs | None |

## Worked example: fixing a shadowed deny

A folder has an allow entry for Users with Full Control followed by a deny entry for a specific user with Write. The user can still write because the allow is evaluated first. To fix it, export the SDDL, rebuild the DACL with the deny placed before the broad allow, and apply it. Test with the specific user and confirm a write attempt fails. Then test another Users member and confirm their access is unchanged. This demonstrates why entry order is part of the policy. See [[Rule-Based-Access-Control]].

## Reading a DACL like a policy

A disciplined review of an access control list follows the evaluation order and asks a fixed set of questions at each entry. Who is the trustee, and is it a specific account, a group, or a well known SID? What rights does it grant or deny? Is the entry explicit or inherited, and if inherited, from which parent? Does an earlier entry already satisfy the request before this one is reached? Is the entry broader than the trustee needs?

Answering these in order exposes the real policy. A file may have a specific deny for a user and an allow for a group that contains that user. Because the deny comes first, the user is blocked even though the group allow exists. A reviewer who reads only the allow entry would reach the wrong conclusion. The SDDL form is useful here because it shows the exact sequence without relying on name resolution. See [[Security-Descriptors]].

## Access masks and requested rights

A program does not ask for full control in general; it asks for a specific access mask. The DACL check succeeds only when every requested bit is granted. An allow entry that grants read satisfies a read request but not a read plus write request. This is why a user may open a file for reading and fail to open the same file for writing even though a single entry seems to cover them. Windows tools often display basic rights such as Read, Write, and Modify, which are bundles of individual bits. Understanding the bundle explains many surprising results.

## Ownership and DACL changes

The owner of an object can change its DACL even if a deny entry blocks other rights. This is a deliberate design: the owner is the final authority for the object. An administrator who is not the owner may still change the DACL if they hold the Take Ownership privilege or were explicitly granted write DACL rights. Monitor changes to ownership and DACLs on sensitive objects, because these changes reshape the policy rather than merely use it. See [[Windows-Privileges]].

## Worked example: a shared project folder

A project folder should be readable by a project group and writable by a smaller editors group, with a specific contractor denied all access. The DACL is built in the preferred order: a deny entry for the contractor, an allow entry with modify rights for editors, an allow entry with read rights for the project group, and an allow entry for the owner. When a member of editors opens a file for writing, the first deny does not match, the second grants all requested rights, and the check succeeds. When the contractor opens the same file for reading, the first deny matches and the check stops. If the deny were placed last, the contractor would be granted by the group allow before reaching it. This shows why order is part of the policy. See [[NTFS-Permissions]].

## Comparison with POSIX ACLs

Windows DACLs are ordered and contain explicit deny entries. POSIX access control lists are unordered and rely on a precedence rule and a mask. Windows evaluates until all requested rights are accumulated; POSIX finds the single applicable entry set. Windows inherits entries through flags; POSIX uses a default access control list. Both are stored with the object and both are evaluated by the kernel. Translating a rule from one system to the other requires understanding these differences, not just copying the trustee and right names. See [[POSIX-ACLs]].



## Scenario review

Order turns a set of entries into a policy, which is why a list must be read from the top.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A deny entry is placed after a broad allow; explain why it has no effect.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user is in a denied group and an allowed group; predict the outcome from the entry order.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An object has a null DACL; describe the exposure and the fix.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- DACL: ordered list of access control entries on a Windows object
- ACE: single entry naming a trustee, rights, and allow or deny type
- Access mask: the set of rights requested or granted in a handle
- Trustee: the user, group, or SID named by an entry
- Shadowed entry: an entry that is never reached because an earlier one matches
- Inherited entry: an entry copied from a parent object

### Review questions

1. In what order does the kernel evaluate a DACL?
2. Why must an explicit deny appear before a broad allow?
3. What is the difference between a null DACL and an empty DACL?
4. How does an access mask affect the outcome of a check?
5. Why does SDDL help when reviewing an ordered list?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Appending a deny after a broad allow and expecting it to work.
- Treating a null DACL as restrictive rather than fully open.
- Forgetting that inherited entries are evaluated too.
- Granting full control to broad groups for convenience.

## Summary

A DACL is an ordered list of allow and deny entries that controls access to a Windows object. The kernel walks the list until all requested rights are granted or a deny stops it. Place explicit denies first, avoid broad grants, verify with SDDL, and watch for shadowed entries.

## References

- [Microsoft Learn: DACLs and ACEs](https://learn.microsoft.com/en-us/windows/win32/secauthz/discretionary-access-control-lists-dacls-and-access-control-entries-aces) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Order of ACEs in a DACL](https://learn.microsoft.com/en-us/windows/win32/secauthz/order-of-aces-in-a-dacl) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: FileSystemAccessRule](https://learn.microsoft.com/en-us/dotnet/api/system.security.accesscontrol.filesystemaccessrule) — Microsoft. Accessed 2026-11-25.
- [[Security-Descriptors]] and [[SACL-and-Auditing]].
