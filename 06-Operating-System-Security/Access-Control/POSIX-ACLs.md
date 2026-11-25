---
title: POSIX ACLs
aliases:
  - POSIX ACLs
  - Access Control Lists Linux
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# POSIX ACLs

> [!info]+ Key idea
>
> POSIX access control lists extend Linux file modes with named entries for specific users and groups. They let an administrator grant precise rights without changing ownership or giving rights to everyone, and a default ACL passes rules to new files.

## Introduction and purpose

Mode bits divide the world into owner, group, and others. That is often too coarse. Suppose one user outside the owning group needs read access to a file. With mode bits alone, you must either add them to the group, which may grant more rights than intended, or give access to everyone. An access control list (ACL) solves this by naming the user directly.

POSIX ACLs are stored as extended attributes on files and are supported by most common Linux file systems. They are evaluated by the kernel during the same permission check as mode bits. See [[Linux-File-Permissions]] and [[Access-Control-Matrix]].

> [!note]+ Not the same as Windows ACLs
>
> Windows DACLs are ordered lists of allow and deny entries. POSIX ACLs are unordered and follow a specific precedence rule. Do not transfer intuitions between the two. See [[DACL-and-ACE]].

## Depth level 1: fundamentals

### Entry types

A POSIX ACL contains several kinds of entries.

- Owner entry: rights for the file owner.
- Named user entry: rights for a specific user ID.
- Owning group entry: rights for the file's group.
- Named group entry: rights for a specific group.
- Mask entry: the maximum rights available to named users and groups.
- Other entry: rights for everyone else.

The mask is a key concept. Even if a named user entry grants write, the mask can remove it. This lets an administrator lower all named rights with one change.

### Access and default ACLs

An access ACL controls the object itself. A default ACL is attached to a directory and is inherited by new files and subdirectories. The default ACL does not affect the directory itself. This mirrors the way SGID passes group ownership to children. See [[SGID]].

### Recognising an ACL

A mode string ending with a plus sign, such as `-rw-r--r--+`, indicates an access ACL. Use `getfacl` to see the entries. The mode bits shown by `ls -l` reflect the ACL mask for group rights, which can be confusing. See [[Linux-File-Permissions]].

## Depth level 2: technical internals

### Evaluation order

The kernel evaluates the ACL in a fixed order. It checks the owner entry first. If the process is the owner and the requested right is present, access is granted; otherwise it is denied without considering other entries. If the process is not the owner, it looks for a named user entry matching the effective UID. If found, rights are the intersection of that entry and the mask. If not found, it checks the owning group and named group entries that match the process group list, again limited by the mask. Finally it uses the other entry.

```mermaid
flowchart TD
    A["Process requests access"] --> B{"Is process the owner"}
    B -->|Yes| C["Apply owner entry only"]
    B -->|No| D{"Named user entry matches"}
    D -->|Yes| E["Rights are named user AND mask"]
    D -->|No| F{"Any group entry matches"}
    F -->|Yes| G["Union of matching group entries AND mask"]
    F -->|No| H["Apply other entry"]
    C --> I{"Requested right present"}
    E --> I
    G --> I
    H --> I
    I -->|Yes| J["Allow"]
    I -->|No| K["Deny"]
```

The owner entry is decisive: a file owner is never treated as a named user or group member. This often surprises people who add a named entry for the owner.

### Storage and system calls

ACLs are stored as extended attributes in a file system specific format. The kernel provides system calls to get and set them. Tools such as `setfacl` and `getfacl` present a readable form. Not all file systems support them; check mount options and file system type. See the references.

### Effect on mode bits

When an ACL exists, the group bits of the mode correspond to the mask, not to the owning group entry. Changing the group bits with `chmod` changes the mask. This is why `chmod g+w` can appear not to grant rights to a named user: it changes the mask and may need a matching named entry.

## Depth level 3: security analysis

### Unexpected inherited rights

A default ACL can grant rights to users who never explicitly received them. When reviewing permissions, check both the access ACL and the default ACL on parent directories. A broad default ACL can expose every new file in a tree.

### Mask confusion

A named entry that appears to grant write may be ineffective because the mask denies it. Always review the mask when diagnosing an ACL denial. Tools show an effective comment line for each entry; use it to confirm the real rights.

### Deny is not explicit

POSIX ACLs have no deny entries. Rights are granted by matching entries; absence of a grant is a denial. This makes them simpler than Windows DACLs but less able to express a specific prohibition. To deny one user within a permitted group, give the group the right and then give the user a named entry with reduced rights.

### Detection

Audit changes to ACLs and default ACLs on sensitive directories. Report files whose ACL grants rights to unexpected users or groups. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Install the `acl` package if `getfacl` is missing.

### Viewing ACLs

```bash
# Show the mode string, which may end with a plus sign
ls -l /srv/shared

# Show the full access ACL
getfacl /srv/shared

# Show effective rights in a compact form
getfacl --absolute-names -p /srv/shared/file.txt
```

- `ls -l` shows a plus sign when an ACL exists.
- `getfacl` prints entries such as `user::rwx`, `user:alice:r--`, `group::r--`, `mask::r--`, and `other::---`.
- `--absolute-names` avoids stripping leading slashes, and `-p` preserves absolute paths in output.

Expected output is a set of entries with comments showing effective rights. No special rights are needed to read an ACL if you can read the file's metadata.

### Setting access and default ACLs

```bash
# Create a lab directory and file
mkdir -p /srv/acl-lab
echo data > /srv/acl-lab/file.txt

# Grant a named user read access
setfacl -m u:alice:r /srv/acl-lab/file.txt

# Grant a named group read and write access
setfacl -m g:developers:rw /srv/acl-lab/file.txt

# Set a default ACL on the directory
setfacl -m d:g:developers:rwx /srv/acl-lab

# Verify
getfacl /srv/acl-lab/file.txt
getfacl /srv/acl-lab
```

- `setfacl -m u:alice:r` modifies the ACL with a named user entry. The form is `u:name:rights`.
- `g:developers:rw` adds a named group entry.
- `d:g:developers:rwx` sets a default group entry on the directory, which new children inherit.
- `getfacl` verifies both ACLs.

Expected output includes the named entries and the mask. Common errors include a user or group that does not exist and a file system that does not support ACLs. Keep this in the lab. See [[Linux-File-Permissions]].

## Depth level 5: advanced topics

### ACLs and mandatory modules

SELinux and AppArmor apply their checks independently. An ACL grant cannot override a mandatory denial. When a user still cannot access a file after an ACL change, check the security context and audit log before changing the ACL further. See [[SELinux-Architecture]].

### Backup and restore

Not all backup tools preserve ACLs by default. A restore that loses ACLs can silently change access. Use tools and options that save extended attributes, and test a restore in a lab. Verify with `getfacl` after restoring.

### Comparison with Windows DACL

Windows DACLs are ordered and contain explicit deny entries. POSIX ACLs are unordered and use a precedence rule with a mask. Windows evaluates until all requested rights are granted; POSIX finds one applicable entry set. Both are stored with the object and both can be inherited. See [[DACL-and-ACE]] and [[Permission-Inheritance]].

### Performance

ACL evaluation is slightly slower than checking mode bits, but the cost is small and cached in practice. Very long ACLs are hard to manage and hard to audit. Prefer groups over long lists of named users.

## Worked example: granting one user access

A file is owned by root, group developers with mode 640, and a user outside the group needs read access. Adding the user to developers would give them group rights on every file owned by that group. Instead, use `setfacl -m u:contractor:r file`. The named entry grants read only on that file. Check with `getfacl` and confirm the mask allows read. If a default ACL exists on the directory, remove it with `setfacl -k` if the right should not be inherited. This is precise least privilege. See [[Least-Privilege]].

## Comparison of ACL systems

| Feature | POSIX ACL | Windows DACL |
|---|---|---|
| Entry order | Irrelevant | Significant |
| Explicit deny | No | Yes |
| Named users and groups | Yes | Yes via SIDs |
| Mask or limit | Mask entry | Access mask on handle |
| Inheritance | Default ACL | Inherited ACEs |

## Common mistakes and misconceptions

- Treating the mask as optional; it limits all named entries.
- Adding a named entry for the file owner and expecting it to apply.
- Forgetting default ACLs when reviewing a directory tree.
- Assuming Windows deny semantics apply to POSIX ACLs.

## Summary

POSIX ACLs extend mode bits with named user and group entries plus a mask that limits them. The kernel evaluates entries in a fixed order, with the owner entry decisive. Default ACLs pass rules to new files. Use them for precise grants, watch the mask, and check mandatory layers when access still fails.




## Applied practice

The best way to make the ideas in POSIX ACLs stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

An absent grant is a denial, so a missing entry can look like a correct rule.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Linux-File-Permissions]] covers a related part of the same decision and is worth reading next.
- [[DACL-and-ACE]] covers a related part of the same decision and is worth reading next.
- [[Access-Control-Matrix]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Named entries add precision, and the mask quietly limits all of them.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A named user entry grants write but the mask denies it; predict the result.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A default ACL grants a group access to new files; describe the discovery step.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

The owner is also named in a named entry; explain which entry applies.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [setfacl(1) — Linux manual page](https://man7.org/linux/man-pages/man1/setfacl.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Access control lists](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control-lists) — Microsoft. Accessed 2026-11-25.
- [[Linux-File-Permissions]] and [[DACL-and-ACE]].
