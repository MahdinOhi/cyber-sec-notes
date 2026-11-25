---
title: Sticky Bit
aliases:
  - Sticky Bit
  - Restricted Deletion Flag
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sticky Bit

> [!info]+ Key idea
>
> The sticky bit on a directory allows everyone to create files but permits only the file owner or root to delete or rename them. It is the mechanism that makes shared directories such as `/tmp` safe from mutual interference.

## Introduction and purpose

A shared directory needs two conflicting properties. Everyone should be able to create files, but nobody should be able to delete other people's files. Directory write permission alone cannot express this: write access to a directory permits removing any entry in it. The sticky bit adds the missing rule.

The classic example is `/tmp`, which usually has mode 1777. The 1 is the sticky bit; the 777 lets everyone create files. Without the sticky bit, any user could delete any other user's temporary files. With it, deletion is restricted to the file owner, the directory owner, and root. See [[Linux-File-Permissions]].

> [!note]+ Name from history
>
> The bit is called sticky because of an old feature on executable files that kept them in memory after use. That meaning is obsolete. On modern systems the bit matters only on directories.

## Depth level 1: fundamentals

### What it protects

The sticky bit protects directory entries from deletion by other users. It does not hide files: everyone can still read files whose own modes allow it. It does not prevent modification of a file whose mode permits writing. It only controls removal and renaming of the entry.

### Who can delete

A file in a sticky directory can be removed by the file's owner, the directory's owner, or root. A user who is neither cannot delete it, even though they have write access to the directory. This is the single rule to remember.

### Recognising the bit

A long listing shows a `t` in the others execute position of the directory mode, for example `drwxrwxrwt`. An uppercase `T` means the others execute bit is absent, which is unusual. In octal notation the bit is 1000, so 1777 sets the sticky bit with full basic rights.

## Depth level 2: technical internals

### Where the check happens

Deletion removes a name from a directory. The kernel checks write and execute permission on the directory, then applies the sticky rule. If the directory has the sticky bit set, the kernel also requires that the process effective UID match the file owner or the directory owner, or that the process have root rights. See [[Linux-UID-and-GID]].

```mermaid
flowchart TD
    A["Process requests deletion of a directory entry"] --> B["Check write and execute on directory"]
    B --> C{"Allowed"}
    C -->|No| D["Deny"]
    C -->|Yes| E{"Sticky bit set on directory"}
    E -->|No| F["Allow deletion"]
    E -->|Yes| G{"Effective UID is file owner or directory owner or root"}
    G -->|No| D
    G -->|Yes| F
```

The sticky check is an additional condition after the ordinary directory permission check. This is why write access alone is not enough in a sticky directory.

### Interaction with set-group-ID

A directory can have both SGID and sticky bits, for example mode 3770. SGID makes new files inherit the group; sticky restricts deletion. This combination is useful for a shared workspace where members should collaborate but not delete each other's work. See [[SGID]].

### Files versus directories

On regular files the sticky bit is ignored by modern Linux kernels. Older systems used it to keep executable code resident in memory. Do not rely on any file behaviour from the bit today.

## Depth level 3: security analysis

### Preventing deletion wars

Without the sticky bit, a malicious user can delete or rename files that belong to others in a shared directory. This is a denial of service and can be used to replace a file with a different one, potentially causing a privileged program to use attacker content. The sticky bit removes the deletion part of that attack.

### What it does not prevent

The sticky bit does not stop a user from modifying a file that is world writable. It does not stop a user from creating many files and filling the directory. It does not validate content. It is one rule, not a complete sharing policy.

### Common mistakes

Creating a shared directory with mode 777 and forgetting the sticky bit is the most common error. The result is that any user can delete any file. Another error is setting the bit on a directory owned by a user rather than root, which lets that owner delete everything.

### Detection

Audit shared directories to confirm the sticky bit is present. Alert if `/tmp` loses it. File integrity monitoring can detect mode changes on important shared paths. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Create test files under your own account.

### Inspecting sticky directories

```bash
# Show the mode of the system temporary directory
ls -ld /tmp

# List all world writable directories without the sticky bit
find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null | head -n 20

# Show modes in octal form
stat -c '%a %n' /tmp /var/tmp
```

- `ls -ld /tmp` shows the directory itself. The mode should include a `t`.
- `find / -xdev -type d -perm -0002 ! -perm -1000` finds directories writable by others but lacking the sticky bit. `-xdev` keeps the search on one file system, `!` negates the sticky test, and `2>/dev/null` hides errors.
- `stat -c '%a %n'` prints octal modes and names.

Expected output for `/tmp` is a mode such as 1777. The `find` result is a security relevant list; investigate any unexpected entries. No special rights are needed, but some directories will be skipped.

### Setting the sticky bit in the lab

```bash
# Create a shared directory with full rights and no sticky bit
mkdir -p /tmp/shared-demo
chmod 777 /tmp/shared-demo

# Create a file as the current user
echo mine > /tmp/shared-demo/alice.txt

# Demonstrate that another user could delete it before the bit is set
ls -ld /tmp/shared-demo

# Add the sticky bit and verify
chmod 1777 /tmp/shared-demo
ls -ld /tmp/shared-demo
```

- `mkdir -p` creates the directory.
- `chmod 777` gives everyone full rights.
- `echo mine > file` creates a file owned by the current user.
- `chmod 1777` adds the sticky bit while keeping the basic rights.
- `ls -ld` shows `drwxrwxrwt` after the change.

Expected result is the trailing `t`. To test the rule properly, use two lab accounts and attempt deletion from the non-owner; that attempt should fail with an operation not permitted error. Keep this in the lab. See [[Linux-File-Permissions]].

## Depth level 5: advanced topics

### Sticky bit on network file systems

Network file systems may implement the sticky rule differently or may ignore it. Check the server and client behaviour before relying on it for shared storage. NFS has its own semantics for directory permissions and root mapping. Verify with a two user test in a lab.

### Combining with access control lists

An access control list can grant deletion rights to a named user through directory entries. The sticky rule still applies. A named user who is not the file owner cannot delete the file even if an ACL grants write on the directory. Test this interaction if you use ACLs on shared directories. See [[POSIX-ACLs]].

### Container and namespace behaviour

Inside a container, the sticky rule uses the container's user IDs. With user namespace mapping, a container root may be an unprivileged host user, which changes what the root exception means on the host. See `03-Linux-Security/` in this vault.

### Alternative designs

Some systems use access control lists or mandatory policy instead of the sticky bit for shared spaces. These can express finer rules, such as allowing a group manager to delete files. The sticky bit remains popular because it is simple and widely supported.

## Worked example: hardening a shared upload directory

A service accepts uploads into a directory writable by a service group. The administrator sets mode 1770 on the directory: owner and group can create files, others have no access, and the sticky bit prevents one service account from deleting another's uploads. Existing files are checked for ownership and modes. Audit rules watch the directory for mode changes. If the sticky bit is ever removed, an alert fires. This is a practical use of the bit in a service context.

## Comparison of special bits

| Bit | Octal | On a directory | Main purpose |
|---|---|---|---|
| Sticky | 1000 | Restrict deletion to owner | Shared temporary space |
| SGID | 2000 | Inherit group on new files | Collaboration |
| SUID | 4000 | Ignored | Execute as owner on files |

## Common mistakes and misconceptions

- Creating a world writable directory without the sticky bit.
- Expecting the sticky bit to prevent reading or modifying files.
- Setting it on regular files and expecting an effect.
- Assuming network file systems behave like local ones.

## Summary

The sticky bit protects directory entries so that only the file owner, directory owner, or root can delete them. It makes `/tmp` safe and is useful for any shared directory. Combine it with SGID for group inheritance and audit shared directories to ensure the bit stays set.




## Applied practice

The best way to make the ideas in Sticky Bit stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

The bit restricts deletion only and does not protect content from being changed.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Linux-File-Permissions]] covers a related part of the same decision and is worth reading next.
- [[SGID]] covers a related part of the same decision and is worth reading next.
- [[POSIX-ACLs]] covers a related part of the same decision and is worth reading next.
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

One extra condition makes a shared directory safe from mutual deletion.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A world writable directory lacks the sticky bit; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user cannot delete a file in a sticky directory; explain the rule.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A network file system ignores the bit; describe the test needed.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [inode(7) — Linux manual page](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Linux-File-Permissions]] and [[SGID]].
