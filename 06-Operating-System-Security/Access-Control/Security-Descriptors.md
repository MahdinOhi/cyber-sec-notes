---
title: Security Descriptors
aliases:
  - Security Descriptors
  - Windows Security Descriptor
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Security Descriptors

> [!info]+ Key idea
>
> A security descriptor is the data structure Windows attaches to a securable object. It contains the owner, the primary group, a discretionary access control list that grants or denies rights, and a system access control list that controls auditing.

## Introduction and purpose

Every securable object in Windows carries a security descriptor. Files, registry keys, processes, services, and kernel objects all use the same structure. This uniformity is a design strength: the same access check routine works for many object types. The descriptor answers who owns the object, who may use it, and which attempts should be logged. See [[DACL-and-ACE]] and [[SACL-and-Auditing]].

Understanding descriptors is the key to Windows authorization. The access token is the subject side; the descriptor is the object side. The kernel compares them. See [[Windows-Access-Tokens]].

> [!note+] Securable objects
>
> Not every Windows object has a security descriptor. Kernel objects that are exposed to user mode and named objects typically do. The concept is defined by the Windows security model and documented in the references.

## Depth level 1: fundamentals

### The four components

A security descriptor contains:

- an owner SID, which identifies who can change the descriptor;
- a primary group SID, mainly used by POSIX subsystems;
- a discretionary access control list (DACL), which controls access;
- a system access control list (SACL), which controls auditing.

Each component is optional. A descriptor with no DACL grants full access, while a descriptor with an empty DACL grants none. This distinction is a frequent source of error. See [[Default-Deny]].

### Control flags

A set of control flags records which components are present and whether entries are auto inherited. Flags also indicate whether the descriptor is protected from inheritance. See [[Permission-Inheritance]].

### Self relative and absolute form

A descriptor can be stored in absolute form, with pointers, or self relative form, with offsets. The self relative form can be moved as a single block, which is how it is stored on disk in many file systems. Tools usually present a readable or SDDL form. See the references for security descriptor definition language.

## Depth level 2: technical internals

### How the kernel uses a descriptor

When a thread opens an object, the object manager retrieves the descriptor. The security reference monitor reads the owner, then evaluates the DACL against the token SIDs, and checks the integrity level. It also checks the SACL to decide whether to generate an audit event. The result is a granted access mask that is attached to the handle. See [[Authorization]].

```mermaid
flowchart TD
    A["Thread requests object handle"] --> B["Object manager retrieves security descriptor"]
    B --> C["Read owner and control flags"]
    C --> D["Evaluate DACL against token SIDs"]
    D --> E["Apply mandatory integrity check"]
    E --> F{"All requested rights granted"}
    F -->|No| G["Deny and audit if SACL requires"]
    F -->|Yes| H["Return handle with access mask"]
    H --> I["Audit success if SACL requires"]
```

The descriptor is consulted at handle creation. Later operations use the handle's access mask, which avoids repeating the full decision. See [[Complete-Mediation]].

### Storage on NTFS

On NTFS, descriptors are stored in the file record or in a security descriptor stream. A common security identifier allows many files with identical descriptors to share one stored copy, which saves space. When you change permissions on many files, Windows may create new descriptors. See [[NTFS-Permissions]].

### SDDL representation

Security descriptor definition language encodes a descriptor as a string, for example `O:SYG:BAD:(A;;FA;;;SY)(A;;FR;;;BU)`. The `O:` field is the owner, `G:` the group, `D:` the DACL, and `S:` the SACL. Parentheses hold access control entries. Reading SDDL is useful because it shows exact entries without name resolution. See [[DACL-and-ACE]].

## Depth level 3: security analysis

### Null versus empty DACL

A descriptor with no DACL is called null and grants full access to everyone. A descriptor with an empty DACL grants no access. Creating an object with a null DACL is a serious misconfiguration. Security tools look for null DACLs on services, registry keys, and files. See [[Default-Deny]].

### Ownership and take ownership

The owner can change the DACL even without being granted write access. A user with the Take Ownership privilege can change the owner, then change the DACL. This path is legitimate for administrators but is also used in privilege escalation. Monitor ownership changes. See [[Windows-Privileges]].

### Protected descriptors and inheritance

A protected descriptor blocks inherited entries. This is useful when a folder must have its own exact rules. However, blocking inheritance can leave stale entries that were copied when protection was enabled. Review both explicit and inherited entries. See [[Permission-Inheritance]].

### Detection

Audit changes to descriptors on sensitive objects. Windows Security events can record DACL changes when object access auditing is configured. Tools such as `icacls` and PowerShell can export descriptors for comparison. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. The commands below are read-only unless noted.

### Viewing a descriptor

```powershell
# Show a descriptor as a formatted list
Get-Acl -Path C:\Lab | Format-List

# Show the descriptor in SDDL form
(Get-Acl -Path C:\Lab).GetSecurityDescriptorSddlForm("All")

# Show only the owner
(Get-Acl -Path C:\Lab).Owner
```

- `Get-Acl -Path C:\Lab` retrieves the descriptor.
- `Format-List` displays all properties in a vertical layout.
- `GetSecurityDescriptorSddlForm("All")` prints the owner, group, DACL, and SACL in SDDL. The argument selects sections; "All" requests everything.
- `.Owner` prints the owner SID resolved to a name where possible.

Expected output includes an owner such as `NT AUTHORITY\SYSTEM` and a list of access entries. Reading a descriptor needs read rights on the object. See [[DACL-and-ACE]].

### Exporting descriptors for comparison

```powershell
# Export access entries for a folder tree to a text file
Get-ChildItem -Path C:\Lab -Recurse |
    ForEach-Object {
        $acl = Get-Acl -LiteralPath $_.FullName
        "$($_.FullName) | $($acl.Owner) | $($acl.GetSecurityDescriptorSddlForm('Access'))"
    } | Set-Content -Path C:\Lab\acl-snapshot.txt
```

- `Get-ChildItem -Recurse` walks the folder tree.
- `ForEach-Object` processes each item.
- `Get-Acl -LiteralPath` reads the descriptor. `-LiteralPath` treats the string literally, which avoids problems with wildcard characters in names.
- The string interpolation prints the path, owner, and SDDL.
- `Set-Content` writes the lines to a file.

Expected result is a text file with one line per object. Reading descriptors this way may be denied for protected objects. This is a read-only snapshot method; the file it writes is inside the lab. See [[Access-Control-Auditing]].

## Depth level 5: advanced topics

### Descriptors in the registry and services

Registry keys and services also have descriptors. PowerShell providers expose them differently from files. For services, tools such as `sc.exe sdshow` display the SDDL. Weak service descriptors are a classic privilege escalation path because a user who can change a service configuration may be able to run code as the service account. See [[Privilege-Escalation-AC]].

### Descriptor inheritance and privileges

Windows applies inheritance when an object is created. The creator's rights and the parent's descriptor determine the result. A creator with specific privileges may override inherited rules in defined ways. Understanding this helps explain why a new file's DACL differs from expectations. See [[Permission-Inheritance]].

### Comparison with Linux metadata

| Aspect | Windows descriptor | Linux inode metadata |
|---|---|---|
| Owner | Owner SID | Owner UID |
| Group | Primary group SID | Owning GID |
| Access rules | Ordered DACL | Mode bits and optional ACL |
| Audit rules | SACL | Audit subsystem rules |
| Inheritance | Inherited ACEs | Default ACL or SGID |

### Descriptor editing safety

Editing descriptors with a script can accidentally remove needed entries. Always snapshot first, change one object in a lab, and verify with SDDL. Avoid broad scripts on production systems without review. See [[DACL-and-ACE]].

## Worked example: finding a null DACL

An administrator suspects that a service has weak permissions. They display the service descriptor with a tool that prints SDDL. If the DACL section is missing or contains no entries, the object may grant full access to everyone. They confirm with a second tool and then apply a restrictive descriptor based on a known good template. They verify by attempting access from a standard user account in the lab. This is a common hardening task. See [[NTFS-Permissions]].

## Common mistakes and misconceptions

- Confusing a null DACL with an empty DACL.
- Assuming the primary group is used for access checks on Windows as it is on Linux.
- Ignoring the SACL when troubleshooting missing audit events.
- Editing descriptors without a snapshot and verification.

## Summary

A security descriptor stores the owner, primary group, DACL, and SACL of a securable object. Windows uses it with the access token to make decisions and generate audits. A null DACL grants everything and an empty DACL grants nothing. Snapshot descriptors before changing them and verify the result in SDDL form.




## Applied practice

The best way to make the ideas in Security Descriptors stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A null DACL and an empty DACL are easy to confuse and have opposite effects.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[SACL-and-Auditing]] covers a related part of the same decision and is worth reading next.
- [[NTFS-Permissions]] covers a related part of the same decision and is worth reading next.
- [[Windows-SIDs]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

One uniform structure lets the same access check work for many object types.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

An object has an empty DACL; describe effective access.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A descriptor has no DACL at all; contrast with the previous case.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An owner changes the DACL despite a deny entry; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Security descriptors](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Security descriptor definition language](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptor-definition-language) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[DACL-and-ACE]] and [[Windows-Access-Tokens]].
