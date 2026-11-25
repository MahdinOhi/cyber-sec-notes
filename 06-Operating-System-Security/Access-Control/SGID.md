---
title: SGID
aliases:
  - SGID
  - Set Group ID
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SGID

> [!info]+ Key idea
>
> The set-group-ID bit changes a program's effective group to the file's owning group, and on directories it makes new files inherit the directory's group. It supports shared workspaces but can grant unintended group rights if applied carelessly.

## Introduction and purpose

The set-group-ID bit, shortened to SGID, has two different effects depending on the object. On an executable file, it changes the effective group ID to the file's owning group while the program runs. On a directory, it causes new files and subdirectories to inherit the directory's group instead of the creator's primary group. The first effect is a privilege mechanism; the second is a collaboration mechanism.

Both uses are common. A program that needs access to a protected device may run with a device group's rights. A shared project directory uses SGID so that every new file belongs to the project group. Understanding which effect applies prevents mistakes. See [[SUID]] for the parallel user based feature.

> [!note]+ Two meanings, one bit
>
> The same bit has different semantics on files and directories. Always check the file type before interpreting an `s` in the group execute position. See [[Linux-File-Permissions]].

## Depth level 1: fundamentals

### On an executable file

When a user runs a file with SGID set, the process effective GID becomes the file's owning group. This is analogous to SUID but changes group identity. The saved set-group ID records the previous value. Permission checks during execution use the new effective GID and the supplementary group list. See [[Linux-UID-and-GID]].

### On a directory

When a file is created inside a directory with SGID set, the kernel assigns the file's owning group from the directory rather than from the creator's primary group. The creator remains the owner. This makes all new files accessible to the directory's group, which is exactly what a shared workspace needs.

### Recognising the bit

A long listing shows `s` in the group execute position for an executable file, such as `-rwxr-sr-x`. On a directory it might show `drwxrwsr-x`. An uppercase `S` means the group execute bit is absent, which is usually a mistake. In octal notation the bit is 2000, so 2755 sets SGID with typical executable rights.

## Depth level 2: technical internals

### The exec transition for files

```mermaid
flowchart TD
    A["User executes an SGID file"] --> B["Kernel reads file group and mode"]
    B --> C{"SGID bit set"}
    C -->|No| D["Effective GID stays as caller"]
    C -->|Yes| E["Effective GID becomes file group"]
    E --> F["Saved set-group ID records group"]
    F --> G["Supplementary groups remain"]
    G --> H["Program runs with group rights"]
```

The supplementary group list is unchanged; only the effective GID is replaced. Permission checks use both, so a program may satisfy a group check through either path.

### Group inheritance on creation

When a process creates a file, the kernel normally sets the owning group to the process effective GID. If the parent directory has SGID set, the kernel uses the directory's group instead. The process must have write and execute rights on the directory to create the file. This behaviour is implemented at file creation time, so changing the bit later does not alter existing files.

### Interaction with access control lists

A default access control list on a directory can also set the group for new files. When both SGID and a default ACL exist, the ACL's group setting may take precedence. Test in a lab before relying on one mechanism. See [[POSIX-ACLs]].

## Depth level 3: security analysis

### Risks of SGID executables

An SGID program with a flaw can act with the owning group's rights. If that group owns sensitive files, a bug can expose them. The risk is usually lower than root owned SUID but can still be serious for device groups or application data groups. Inventory SGID binaries and review unusual ones.

### Shared directory mistakes

SGID on a directory is useful, but if the group is broad, every member can read new files. Combine it with a restrictive umask and careful group membership. Use 2770 to restrict access to the group and block others. See [[Least-Privilege]].

### Inheritance does not fix old files

Setting SGID on an existing directory does not change the group of files already in it. An administrator who expects immediate consistency will be surprised. Use `chgrp -R` to update existing files, and set the bit for future ones. See [[Linux-Users-and-Groups]].

### Detection

Audit changes to SGID bits and review SGID binaries periodically. Alert on SGID files in user writable directories. Check shared directories to confirm that the group is correct. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab for all commands.

### Finding SGID files and directories

```bash
# Find SGID regular files owned by root
find / -perm -2000 -user root -type f 2>/dev/null | head -n 30

# Find SGID directories in a lab area
find /opt/lab -perm -2000 -type d -ls

# Show a known SGID program if present
ls -l /usr/bin/wall
```

- `find / -perm -2000` matches the SGID bit. `-type f` selects files and `-type d` selects directories.
- `2>/dev/null` hides unreadable directory errors and `head` limits output.
- `ls -l /usr/bin/wall` commonly shows an SGID program on many distributions; the exact path may differ.

Expected output is a list of paths. No special rights are needed to search.

### Building a shared directory

```bash
# Create a group and a shared directory
sudo groupadd projectlab
sudo mkdir -p /srv/shared
sudo chgrp projectlab /srv/shared
sudo chmod 2770 /srv/shared

# Confirm the mode and group
ls -ld /srv/shared

# As a group member, create a file and check its group
umask 007
touch /srv/shared/newfile.txt
ls -l /srv/shared/newfile.txt
```

- `groupadd` creates the group.
- `chgrp` sets the directory's owning group.
- `chmod 2770` sets SGID plus full rights for owner and group, none for others.
- `umask 007` removes write for others from new files.
- `touch` creates a file; its group should be projectlab because of SGID.

Expected output shows the directory mode `drwxrws---` and the new file owned by the creating user with group projectlab. Common errors include insufficient rights to change the group or a group that does not exist. Keep this in the lab. See [[Linux-File-Permissions]].

## Depth level 5: advanced topics

### SGID and file capabilities

File capabilities can replace SGID programs that need only one group related privilege. This reduces the rights granted. Evaluate whether a capability can express the need before using SGID. See [[Linux-Capabilities]].

### nosuid mount option

Mounting a file system with `nosuid` disables both SUID and SGID on that mount. It is common for home directories and removable media. This limits the risk of a user created SGID binary. Check mount options with `mount` or `/proc/mounts`.

### Set-group-ID and supplementary groups

A process keeps its supplementary groups when SGID changes the effective GID. This means a program may have more group rights than expected. Privileged programs should explicitly clear supplementary groups if they are not needed. This is a common hardening step in privileged helpers.

### Container defaults

Container runtimes often set SGID on directories used for shared volumes and drop it from executables. User namespace mapping means a container group may be unprivileged on the host. See `03-Linux-Security/` in this vault.

## Worked example: fixing a shared folder

A team creates files in a shared folder, but each file belongs to the creator's primary group, so colleagues cannot edit them. The fix is to set the directory's group to the team group, set SGID on the directory, and instruct members to use a umask of 007. Existing files need `chgrp -R` to join the group. After the change, new files inherit the team group and are group writable. Verify with `ls -l` on a newly created file. This is a routine and safe use of SGID. See [[Sticky-Bit]] for preventing accidental deletion in such a folder.

## Comparison of SUID and SGID

| Aspect | SUID | SGID on file | SGID on directory |
|---|---|---|---|
| Octal | 4000 | 2000 | 2000 |
| Changes | Effective UID | Effective GID | Group of new children |
| Common use | Privileged commands | Device access | Shared workspaces |
| Main risk | Root escalation | Group privilege abuse | Broad group access |

## Common mistakes and misconceptions

- Expecting SGID on a directory to change existing files.
- Assuming SGID replaces supplementary groups. It does not.
- Giving a shared directory to a group that is too broad.
- Confusing uppercase S with a working bit.

## Summary

The set-group-ID bit changes a program's effective group or makes a directory pass its group to new files. It is valuable for shared workspaces and controlled group access, but creates risk when attached to flawed programs or broad groups. Audit SGID files, use restrictive directory modes, and remember that the bit does not fix existing files.




## Applied practice

The best way to make the ideas in SGID stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

The bit does not correct the group of files that already exist.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[Sticky-Bit]] covers a related part of the same decision and is worth reading next.
- [[Linux-File-Permissions]] covers a related part of the same decision and is worth reading next.
- [[Linux-Users-and-Groups]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

The same bit changes group identity on files and group inheritance on directories.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A shared directory gives new files the wrong group; describe the fix.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A set-group-ID program has a flaw; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

Existing files keep old groups after the bit is set; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [setgid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setgid.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [MITRE ATT&CK: Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE. Accessed 2026-11-25.
- [[SUID]] and [[Linux-File-Permissions]].
