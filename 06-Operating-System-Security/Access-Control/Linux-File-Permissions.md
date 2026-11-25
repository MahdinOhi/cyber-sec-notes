---
title: Linux File Permissions
aliases:
  - Linux File Permissions
  - Unix Mode Bits
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux File Permissions

> [!info]+ Key idea
>
> Linux file permissions are stored as an owner UID, an owning GID, and three sets of read, write, and execute bits for owner, group, and others. The kernel selects one set based on the process credentials and compares it with the requested operation.

## Introduction and purpose

File permissions are the access-control mechanism most people encounter first. They are simple enough to learn quickly and subtle enough to cause real problems. Every file and directory has an owner, a group, and a mode. The mode describes what the owner, the group, and everyone else may do. The kernel enforces these bits on every open, create, rename, and delete operation.

This note explains the bit layout, the check order, the meaning of permissions on directories, and the practical commands used to inspect and change them. It also covers the special bits that change inheritance and execution behaviour. See [[SUID]], [[SGID]], and [[Sticky-Bit]].

> [!note]+ Layers on top
>
> Mode bits are not the whole story. POSIX access control lists can add named users and groups, and mandatory modules can deny an operation that the bits allow. Always check all layers when diagnosing a denial. See [[POSIX-ACLs]] and [[SELinux-Architecture]].

## Depth level 1: fundamentals

### The three permission classes

Each object has three classes: owner, group, and others. The owner is the user who owns the file. The group is the owning group. Others means every subject that is neither. A process uses exactly one class. If it is the owner, only owner bits apply; group bits are ignored even if they are more generous.

### The three rights

Read allows viewing content. Write allows changing content. Execute allows running a file as a program. On a directory, the meanings change: read lists names, write creates or removes entries, and execute allows traversing the directory to reach a named child. Execute on a directory is often called search permission.

### Reading a mode string

A long listing shows a string such as `-rw-r--r--`. The first character is the file type: `-` for a regular file, `d` for a directory, `l` for a symbolic link. The next nine characters are three triples for owner, group, and others. Each triple is read, write, execute in that order, with a dash meaning the right is absent. See [[Linux-Users-and-Groups]].

### Octal notation

Each triple is one octal digit: read is 4, write is 2, execute is 1. Adding them gives 0 through 7. A mode of 644 means owner read and write, group read, others read. A mode of 755 adds execute for all. A mode of 700 gives the owner everything and others nothing.

## Depth level 2: technical internals

### Inode metadata

The kernel stores the owner UID, owning GID, and mode in the file's inode. When a path is resolved, the kernel finds the inode and reads these fields. It then compares the process effective UID and group list with the inode fields. See [[Linux-UID-and-GID]].

### The selection algorithm

```mermaid
flowchart TD
    A["Process requests operation on file"] --> B{"Effective UID equals owner UID"}
    B -->|Yes| C["Select owner bits"]
    B -->|No| D{"Effective GID or supplementary group equals file GID"}
    D -->|Yes| E["Select group bits"]
    D -->|No| F["Select other bits"]
    C --> G{"Required right present"}
    E --> G
    F --> G
    G -->|Yes| H["Allow"]
    G -->|No| I["Deny"]
```

The order matters. A user who owns a file but has removed their own write bit cannot write, even if the group bits allow it. The kernel does not combine classes.

### Directory permissions in detail

Directory rights are often misunderstood. Read alone lets you list names but not access the files. Execute alone lets you traverse to a file you already know by name. Write plus execute lets you create and delete entries. Removing a file depends on the directory's write permission, not the file's mode. This explains why a read only file can still be deleted if the directory is writable by the user.

### Special bits

Beyond the nine basic bits, three special bits exist. Set-user-ID (4000) changes the effective UID when executing a file. Set-group-ID (2000) changes the effective GID on files and controls group inheritance on directories. Sticky bit (1000) on a directory restricts deletion to the file owner or root. See [[SUID]], [[SGID]], and [[Sticky-Bit]].

## Depth level 3: security analysis

### World writable files and directories

A file with mode 666 can be changed by anyone. A directory with mode 777 lets anyone create and delete entries. These are common misconfigurations and are frequently exploited. Attackers look for world writable directories to plant files or to abuse programs that follow paths. Use the audit script approach in [[Access-Control-Auditing]] to find them.

### Umask and creation defaults

New files get their mode from the creating program, modified by the process umask. A umask of 022 removes write for group and others, giving files 644 and directories 755. A umask of 077 gives private files 600. A loose umask is a common source of exposure. Check it with `umask`.

### Special bit risks

Set-user-ID and set-group-ID binaries run with elevated identity. If such a program has a flaw, the attacker inherits its rights. Inventory them and remove the bit when not needed. The sticky bit is protective on shared directories such as `/tmp`. See [[SUID]] and [[Sticky-Bit]].

### Detection

Audit changes to modes and ownership. Watch for new set-user-ID files and world writable files in sensitive locations. File integrity monitoring can detect mode changes on important files. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. The commands change metadata; create test files first.

### Inspecting permissions

```bash
# Long listing with names
ls -l

# Long listing with numeric IDs
ls -ln

# Show modes in octal form
stat -c '%a %n' /etc/passwd

# Show the current umask
umask
```

- `ls -l` prints type, mode, link count, owner, group, size, date, and name.
- `ls -ln` substitutes numeric IDs for names.
- `stat -c '%a %n'` prints the octal mode and name. The `-c` flag selects the output format.
- `umask` prints the bitmask that removes rights from new files.

Expected output is a mode string or octal number. No special rights are needed for most files.

### Changing permissions

```bash
# Create a test file and set a restrictive mode
echo lab > /tmp/perm-demo.txt
chmod 600 /tmp/perm-demo.txt

# Add group read using symbolic notation
chmod g+r /tmp/perm-demo.txt

# Remove all rights for others
chmod o-rwx /tmp/perm-demo.txt

# Set a directory mode with the sticky bit
mkdir -p /tmp/perm-dir
chmod 1777 /tmp/perm-dir

# Verify
ls -ld /tmp/perm-demo.txt /tmp/perm-dir
```

- `chmod 600` sets owner read and write only.
- `chmod g+r` adds group read. The symbolic form uses `u`, `g`, `o`, `a` for classes and `+`, `-`, `=` for operations.
- `chmod o-rwx` removes read, write, and execute from others.
- `chmod 1777` sets the sticky bit plus full rights on a directory.
- `ls -ld` shows the directory itself rather than its contents.

Expected output shows modes `-rw-r-----` and `drwxrwxrwt` respectively. A trailing `t` indicates the sticky bit. Common errors include "Operation not permitted" when you do not own the file. Keep this in the lab. See [[Sticky-Bit]].

## Depth level 5: advanced topics

### Access control lists and the plus sign

If a file has an access control list, the mode string ends with a plus sign. The extended rules may grant or restrict access beyond the mode bits. Use `getfacl` to see them. The kernel evaluates the most specific matching entry. See [[POSIX-ACLs]].

### Mandatory checks

SELinux or AppArmor can deny an operation that mode bits allow. A `ls -Z` shows the security context. A denial does not necessarily mean the mode is wrong. Check the audit log before changing permissions. See [[SELinux-Architecture]].

### File capability sets

Some executables carry file capabilities that grant privileges when run, without a set-user-ID bit. They appear with a `p` or other letters in the execute position in some listings. Use `getcap` to inspect them. See [[Linux-Capabilities]].

### Network file systems

Network file systems may map UIDs and GIDs differently, or may not support all mode bits. Permissions can behave unexpectedly across NFS or SMB mounts. Check mount options and server side exports when diagnosing. Do not assume local semantics apply unchanged.

## Worked example: why a read-only file was deleted

A user reports that a file with mode 444 was deleted. The file's own mode forbids writing, but deletion removes a directory entry, so the directory's write and execute permissions decide. If the user had write access to the directory, deletion succeeded. This surprises people who think file modes control deletion. The fix is to tighten the directory mode or set the sticky bit on a shared directory. See [[Sticky-Bit]].

## Comparison of rights on files and directories

| Right | On a file | On a directory |
|---|---|---|
| Read | View content | List entry names |
| Write | Change content | Create, rename, delete entries |
| Execute | Run as a program | Traverse to reach children |





## Applied practice

The best way to make the ideas in Linux File Permissions stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Mode bits alone cannot express named users or mandatory flow rules.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[POSIX-ACLs]] covers a related part of the same decision and is worth reading next.
- [[Sticky-Bit]] covers a related part of the same decision and is worth reading next.
- [[SGID]] covers a related part of the same decision and is worth reading next.
- [[SELinux-Architecture]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A single permission class is selected for each check, and that detail explains most surprising denials.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A file is mode 444 but was deleted; explain which permission allowed it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user owns a file with no owner write bit; explain why group write does not help.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A new file is created with unexpected permissions; identify the umask.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Owner class: rights applied when the process owns the file
- Group class: rights applied when a group matches the file group
- Other class: rights applied when no identity matches
- Umask: bitmask that removes rights from newly created files
- Execute on a directory: search permission to traverse to a child
- Mode string: the ten character display of type and permissions

### Review questions

1. Which permission class does the kernel select for the owner?
2. How do directory rights differ from file rights?
3. Why can a read-only file still be deleted?
4. What does a trailing plus sign in a mode string indicate?
5. How does the umask affect new files?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Assuming group bits apply when the user is the owner.
- Thinking a file's mode controls its deletion.
- Ignoring the umask when new files are unexpectedly private or open.
- Forgetting that ACLs or mandatory modules can override mode bits.

## Summary

Linux file permissions store an owner, a group, and three sets of read, write, and execute bits. The kernel selects one class and checks the requested right. Directory rights have different meanings, and special bits add inheritance and execution behaviour. Inspect all layers with `ls -l`, `getfacl`, and `ls -Z` before changing anything.

## References

- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [inode(7) — Linux manual page](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [[SUID]] and [[POSIX-ACLs]].
