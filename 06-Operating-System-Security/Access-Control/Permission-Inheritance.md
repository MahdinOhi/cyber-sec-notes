---
title: Permission Inheritance
aliases:
  - Permission Inheritance
  - Windows ACL Inheritance
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Permission Inheritance

> [!info]+ Key idea
>
> Windows permission inheritance copies access control entries from a parent folder to new children. It reduces repetitive configuration but can spread a broad grant across a whole tree, so inheritance flags and protected descriptors must be understood and reviewed.

## Introduction and purpose

Setting permissions separately on every file is impractical. Windows solves this by letting a folder pass its DACL entries to new files and subfolders. When you create a file inside a folder, the file receives entries marked as inherited. Later changes to the parent can propagate to children depending on the flags. See [[NTFS-Permissions]] and [[DACL-and-ACE]].

Inheritance is convenient and dangerous in equal measure. A single broad entry at the top of a share can reach thousands of files. A change made to fix one folder can expose another. Careful use of inheritance flags and periodic review are the controls.

> [!note]+ Inheritance is not the same as group membership
>
> Inheritance passes rules from a parent object to child objects. Group membership grants rights to a user across many objects. Both widen access, but they are configured in different places. See [[Linux-Users-and-Groups]] for the Linux comparison.

## Depth level 1: fundamentals

### Inheritance flags

An access control entry carries flags that describe where it applies.

- This folder only: the entry affects the folder itself and is not passed down.
- This folder, subfolders and files: the entry applies everywhere below.
- Subfolders and files only: the entry does not apply to the folder itself.
- Subfolders only: the entry applies to child folders, not files.
- Files only: the entry applies to files, not child folders.

These are called inheritance flags. A separate set of propagation flags controls whether an inherited entry is further inherited and whether it can be edited on the child.

### Inherited versus explicit entries

A child DACL contains inherited entries from the parent and explicit entries added directly. Inherited entries are marked and can often be edited on the child unless a protection flag prevents it. During an access check, both kinds are evaluated in order. See [[DACL-and-ACE]].

### Blocking inheritance

An administrator can block inheritance on a folder. Windows either removes the inherited entries or converts them to explicit entries, depending on the choice made at the time. After blocking, changes to the parent no longer affect that folder. This is useful for exceptions but creates a place where stale rules persist.

## Depth level 2: technical internals

### When inheritance is applied

Inheritance is applied when an object is created. Windows looks at the parent's DACL and copies entries whose flags allow inheritance. The child's resulting DACL is a mix of those inherited entries and any explicit entries supplied by the creator. Changing a parent later does not automatically update all children unless propagation is configured and the change is applied recursively.

```mermaid
flowchart TD
    A["Parent folder DACL has entries with inheritance flags"] --> B["New child object created"]
    B --> C["Windows copies applicable entries"]
    C --> D["Child DACL receives inherited entries"]
    D --> E["Administrator may add explicit entries"]
    E --> F["Access check evaluates both sets in order"]
```

The diagram shows that inheritance is a creation time event in the common case. This is why changing a parent may not fix existing children until permissions are reapplied.

### Protected descriptors

A control flag marks a descriptor as protected from inheritance. Protected descriptors keep their exact entry list and do not merge parent entries. Windows uses this for sensitive objects that must not inherit broad rules. The graphical security editor offers a checkbox for this. See [[Security-Descriptors]].

### Effective access after inheritance

Because inherited and explicit entries are evaluated in the same ordered list, a broad inherited allow can still shadow a later explicit deny. Review the full DACL in order rather than looking only at entries added directly to an object. See [[Rule-Based-Access-Control]].

## Depth level 3: security analysis

### Broad inheritance exposure

A broad grant on a root folder propagates to every child. If the root grants Full Control to a wide group, the entire tree is exposed. This is one of the most common real world permission failures. Audit root and near root folders first.

### Stale copied entries

When inheritance is blocked, inherited entries may be converted to explicit entries. They no longer update when the parent is corrected. A folder can therefore keep rights that were removed elsewhere. Periodic review of protected folders is essential.

### Propagation surprises

Reapplying permissions recursively to a large tree can take time and can change many objects. Test the command on a small subset first. Take a snapshot of the DACLs so that a mistake can be reversed. See [[Access-Control-Auditing]].

### Detection

Compare DACLs against a baseline and look for unexpected changes to inherited entries. Alert on broad entries at high levels of a directory tree. Review protected descriptors that contain outdated explicit rules. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Create a small lab tree before making changes.

### Viewing inheritance flags

```powershell
# Show entries with inheritance details
$acl = Get-Acl -Path C:\Lab\parent
$acl.Access | Select-Object IdentityReference, FileSystemRights,
    AccessControlType, IsInherited, InheritanceFlags, PropagationFlags
```

- `Get-Acl` reads the descriptor.
- `$acl.Access` lists entries.
- `Select-Object` prints the trustee, rights, type, whether the entry is inherited, the inheritance flags, and propagation flags.

Expected output is a table showing values such as ContainerInherit and ObjectInherit. No elevation is needed for a folder you can read. See [[DACL-and-ACE]].

### Applying and blocking inheritance

```powershell
# Grant a group modify rights that inherit to files and folders
icacls C:\Lab\parent /grant "LabUsers:(OI)(CI)M"

# Create a child and inspect inherited entries
New-Item -ItemType Directory -Path C:\Lab\parent\child | Out-Null
(Get-Acl -Path C:\Lab\parent\child).Access |
    Select-Object IdentityReference, IsInherited, FileSystemRights

# Block inheritance on the child while copying current entries
$acl = Get-Acl -Path C:\Lab\parent\child
$acl.SetAccessRuleProtection($true, $true)
Set-Acl -Path C:\Lab\parent\child -AclObject $acl
```

- `icacls /grant "LabUsers:(OI)(CI)M"` grants modify with object and container inheritance.
- `New-Item` creates a child folder. `Out-Null` hides the result.
- `Get-Acl` on the child shows entries with `IsInherited` set to True.
- `SetAccessRuleProtection($true, $true)` blocks inheritance and preserves the copied entries as explicit. The second argument controls preservation. Use `$false` to remove them instead.

Expected result is a child folder whose entries are now explicit and no longer follow parent changes. Keep this in the lab. See [[NTFS-Permissions]].

## Depth level 5: advanced topics

### Active Directory inheritance

Organisational units in Active Directory also pass access control entries to child objects. Delegated administration relies on this. A broad entry at the domain root can affect every object below. Use the security descriptor viewer in administrative tools to trace where an entry is inherited from.

### Inheritance and deny entries

A deny entry can be inherited just like an allow entry. An inherited deny placed before an explicit allow can block access even though the administrator added the allow later. The order in the resulting DACL decides. Review the complete list. See [[Default-Deny]].

### Linux equivalents

Linux does not inherit mode bits in the same way. New files get modes from the creating process and umask. SGID on a directory passes group ownership, and a default POSIX ACL passes named rules. These mechanisms are analogous but not identical to Windows inheritance. See [[SGID]] and [[POSIX-ACLs]].

### Auditing large trees

For a large file server, export DACLs with SDDL and analyse them offline. Look for root level broad grants, protected folders with stale entries, and entries that grant rights to unexpected trustees. Reapply correct permissions during a maintenance window and verify with a post change snapshot. See [[Access-Control-Auditing]].

## Worked example: fixing a broad inherited grant

An administrator finds that a top level project folder grants Modify to Authenticated Users with inheritance to all children. This exposes every project file. They create a restrictive group, grant Modify to that group at the top folder, remove the broad entry, and reapply permissions recursively. They then check a sample of child files to confirm the broad entry is gone. A protected subfolder is reviewed separately because it no longer inherits changes. This is a typical remediation task. See [[NTFS-Permissions]].

## Comparison of inheritance mechanisms

| Platform | Mechanism | Applies when | Can block |
|---|---|---|---|
| Windows NTFS | Inherited ACEs with flags | Object creation and propagation | Yes, protected descriptor |
| Linux SGID | Group of new files | File creation | No direct block |
| Linux default ACL | Inherited ACL entries | File creation | Yes, remove default |
| Active Directory | OU inherited entries | Object creation | Yes, protection flag |

## Common mistakes and misconceptions

- Changing a parent and expecting all existing children to update immediately.
- Blocking inheritance without reviewing copied entries.
- Ignoring inherited allow entries that shadow explicit denies.
- Granting broad rights at a high folder level for convenience.

## Summary

Windows permission inheritance copies DACL entries from parent to child. Inheritance flags decide which objects receive an entry, and protected descriptors stop the flow. Inherited and explicit entries are evaluated together, so order still matters. Audit root level grants and protected folders carefully.




## Applied practice

The best way to make the ideas in Permission Inheritance stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Changing a parent does not always update existing children immediately.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[NTFS-Permissions]] covers a related part of the same decision and is worth reading next.
- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[POSIX-ACLs]] covers a related part of the same decision and is worth reading next.
- [[Security-Descriptors]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Rules flow from parent to child, which is convenient and dangerous in equal measure.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A broad allow is set on a root folder; describe what new children receive.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

Inheritance is blocked and copied entries remain; explain why they are stale.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A parent change does not reach existing children; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Inheritance of access control entries](https://learn.microsoft.com/en-us/windows/win32/secauthz/ace-inheritance-rules) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Security descriptor control flags](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-setsecuritydescriptorcontrol) — Microsoft. Accessed 2026-11-25.
- [[DACL-and-ACE]] and [[NTFS-Permissions]].
