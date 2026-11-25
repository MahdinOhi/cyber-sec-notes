---
title: NTFS Permissions
aliases:
  - NTFS Permissions
  - Windows File Permissions
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# NTFS Permissions

> [!info]+ Key idea
>
> NTFS permissions are access control entries stored in file and folder security descriptors. They apply on the file system itself, follow files when moved within a volume, and interact with sharing permissions and inheritance to produce the effective access.

## Introduction and purpose

NTFS is the standard Windows file system. Along with storing data, it stores a security descriptor for each file and folder. The DACL in that descriptor controls who may read, write, execute, or change the object. These are called NTFS permissions or file system permissions.

NTFS permissions are different from share permissions. A shared folder has its own share level rules, and the effective access over a network is the more restrictive of the share and NTFS permissions. Understanding both prevents the common surprise where a user has full NTFS rights but still cannot access a share. See [[DACL-and-ACE]] and [[Permission-Inheritance]].

> [!note]+ Local and remote access
>
> NTFS permissions apply to local users and to network users. Share permissions apply only when the folder is accessed over the network. When both apply, Windows uses the intersection of the two masks. See the worked example below.

## Depth level 1: fundamentals

### Basic and advanced rights

Basic rights are convenient bundles. Read allows viewing files and properties. Write allows creating files and folders and changing content. Execute allows running programs. Modify combines read, write, execute, and delete. Full Control includes changing permissions and taking ownership.

Advanced rights are individual values such as reading data, writing data, appending data, reading attributes, deleting subfolders, and changing permissions. A precise rule can grant one advanced right instead of a broad basic bundle. See [[Windows-Privileges]].

### Allow and deny

NTFS entries may allow or deny rights. Deny entries take precedence when evaluated in the correct order. Microsoft recommends explicit denies first. A deny for a group affects any user in that group, even if another entry allows the user directly, unless the allow is evaluated first. See [[DACL-and-ACE]].

### Ownership

Every file has an owner. The owner can change the DACL even without being granted that right explicitly. An administrator can take ownership using a privilege, then change permissions. This is legitimate recovery and also an attack path. See [[Security-Descriptors]].

## Depth level 2: technical internals

### Where permissions are stored

NTFS stores descriptors in the master file table or in a security descriptor stream. A common descriptor can be shared by many files with identical rules, which saves space. When you change permissions on a single file, Windows may create a private copy of the descriptor.

### Inheritance

Folders pass entries to children through inheritance flags. An entry can be set to apply to the folder only, to subfolders and files, or to subfolders only. Inherited entries are evaluated in the same DACL but are marked as inherited. Blocking inheritance converts them to explicit entries or removes them. See [[Permission-Inheritance]].

```mermaid
flowchart TD
    A["Folder DACL has entries with inheritance flags"] --> B["Create new child file or folder"]
    B --> C["Windows copies inheritable entries"]
    C --> D["Child DACL contains inherited entries"]
    D --> E["Access check evaluates inherited and explicit entries together"]
```

The diagram shows why a change at the top can affect many children. Propagation flags control whether existing children update when the parent changes.

### Effective access calculation

Windows can compute effective access for a user by considering group membership, nested groups, deny entries, and inherited entries. The `icacls` tool and graphical dialogs can display it. The result is the rights the user actually has, which may differ from a simple reading of one entry.

## Depth level 3: security analysis

### Excessive broad grants

A common finding is a folder granting Full Control to a broad group such as Authenticated Users. This often happens when a share is created quickly and tightened later, but the tightening never occurs. Review entries for broad trustees and high rights. See [[Least-Privilege]].

### Inheritance surprises

A broad entry on a root folder can propagate to thousands of files. Changing it may expose data widely. Conversely, blocking inheritance can leave a child folder with stale entries that were copied when blocking occurred. Snapshot the DACL before large changes. See [[Access-Control-Auditing]].

### Share and NTFS mismatch

Administrators sometimes set a broad share permission and expect NTFS to protect the files, or set tight NTFS permissions and forget the share is broad. Effective access is the more restrictive mask, so a mistake on either side can cause denial, but a mistake on both can cause exposure. Test from a standard user account over the network.

### Detection

Audit DACL changes on sensitive folders and review effective access periodically. Look for new entries naming broad groups and for protected descriptors that stop inheritance. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Create test files under C:\Lab.

### Viewing NTFS permissions

```powershell
# Show access entries for a folder in order
icacls C:\Lab

# Show entries in SDDL form with owner and group
(Get-Acl -Path C:\Lab).GetSecurityDescriptorSddlForm("All")

# Show effective access for a specific user using a graphical tool
# The following opens the Windows security dialog for the folder
# properties in a lab session:
# explorer C:\Lab
```

- `icacls C:\Lab` prints access entries in a compact form. Each line shows a trustee and rights such as F for full control, M for modify, RX for read and execute, or W for write.
- `GetSecurityDescriptorSddlForm("All")` prints the owner, group, DACL, and SACL in SDDL.
- The `explorer` line is a comment describing a manual check; it is not executed here.

Expected output is a list of trustees and rights. No elevation is needed to read most DACLs.

### Changing NTFS permissions

```powershell
# Grant a lab user read and execute on a test folder
icacls C:\Lab\demo /grant LabUser:(RX)

# Grant modify rights with inheritance to children
icacls C:\Lab\demo /grant LabUser:(OI)(CI)M

# Remove all rights for a trustee
icacls C:\Lab\demo /remove LabUser

# Verify
icacls C:\Lab\demo
```

- `/grant LabUser:(RX)` adds an allow entry with read and execute rights.
- `(OI)` is object inherit and `(CI)` is container inherit. Together they pass the entry to files and subfolders. `M` is modify.
- `/remove LabUser` removes entries for that trustee.
- The final `icacls` verifies the result.

Expected output is a processed files message and the resulting entries. Changing permissions requires ownership or appropriate rights. Keep this in the lab. See [[Permission-Inheritance]].

## Depth level 5: advanced topics

### Share permissions interaction

When a folder is shared, Windows applies share permissions at the server service layer and NTFS permissions at the file system layer. The effective access is the intersection. A typical secure design grants Everyone Full Control at the share and uses NTFS for precise rules, or sets a narrow share permission as a second layer. Document which layer carries the policy.

### Volume and mount effects

Mounted volumes and junctions can change how a path is resolved. NTFS permissions apply to the target object, not to the name used to reach it. A junction can redirect a user to a different folder with different permissions. Check the target when auditing.

### Descriptor storage and backups

Backups must preserve security descriptors, including inheritance flags and the SACL. Verify a restore by comparing SDDL before and after. A backup tool that drops descriptors can silently widen access on restore. See [[Security-Descriptors]].

### Comparison with Linux file permissions

| Aspect | NTFS permissions | Linux mode bits |
|---|---|---|
| Rule storage | Security descriptor DACL | Mode bits and optional ACL |
| Entry types | Allow and deny ordered | No explicit deny |
| Inheritance | ACE flags from parent | Default ACL or SGID |
| Ownership change | Owner or Take Ownership privilege | Owner or root |
| Effective access | Computed across groups and entries | Single selected triple |

## Worked example: share plus NTFS

A shared folder grants Everyone Change at the share level. Its NTFS DACL grants the Sales group Modify and denies the Blocked group Read. A user in Sales and Blocked connects over the network. The DACL deny stops the read despite the group allow, because deny is evaluated first. The share permission is broad, but NTFS is restrictive, so the effective access is denied. A user in Sales but not Blocked gets Modify. This shows how both layers combine. See [[DACL-and-ACE]].

## Common mistakes and misconceptions

- Granting Full Control at the share and assuming NTFS alone will always protect files.
- Blocking inheritance without reviewing the copied entries.
- Using broad basic rights when one advanced right would suffice.
- Forgetting that ownership allows DACL changes.

## Summary

NTFS permissions are DACL entries stored with files and folders. They support allow and deny, advanced rights, inheritance, and ownership. Effective access over a network is the intersection of share and NTFS permissions. Use narrow groups, review broad grants, snapshot before bulk changes, and verify with `icacls` and SDDL.




## Applied practice

The best way to make the ideas in NTFS Permissions stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Share permissions and NTFS permissions must both be correct for network access to work.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[Permission-Inheritance]] covers a related part of the same decision and is worth reading next.
- [[Security-Descriptors]] covers a related part of the same decision and is worth reading next.
- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

File system rules and share rules combine, so effective access is decided at two layers.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A share grants full control and NTFS is restrictive; describe effective access.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A broad inherited grant is found at the top of a tree; describe remediation.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A user has Full Control NTFS but cannot access over the network; list the cause.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: File system security](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Share and NTFS permissions](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-permissions) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[DACL-and-ACE]] and [[Permission-Inheritance]].
