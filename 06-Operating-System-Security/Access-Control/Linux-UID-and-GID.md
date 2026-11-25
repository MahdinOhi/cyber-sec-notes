---
title: Linux UID and GID
aliases:
  - Linux UID and GID
  - User ID and Group ID
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux UID and GID

> [!info]+ Key idea
>
> A user ID (UID) and group ID (GID) are the numeric identities the Linux kernel uses for access decisions. Processes carry real, effective, and saved IDs, and the effective UID and group list determine which permission bits apply.

## Introduction and purpose

Linux does not make access decisions using account names. It uses numbers. A UID identifies a user, and a GID identifies a group. Every process carries a set of these numbers, and every file records an owner UID and an owning GID. The kernel compares the two during a permission check.

The details matter because a process can hold more than one identity at a time. It has a real UID, an effective UID, and a saved set-user ID. Similar distinctions exist for groups. These fields support legitimate privilege elevation through set-user-ID programs, and they are also central to many privilege escalation attacks. See [[SUID]] and [[Process-Credentials-Linux]].

> [!note]+ UID zero
>
> A process whose effective UID is 0 is the superuser and bypasses ordinary permission checks. The name root is only a label; the number 0 is what the kernel recognises. Any account with UID 0 has full power.

## Depth level 1: fundamentals

### Real, effective, and saved IDs

The real UID identifies who started the process. The effective UID is used for permission checks. The saved set-user ID stores a previous effective UID so a privileged program can temporarily drop and regain rights. Normally all three are the same. A set-user-ID executable changes the effective UID to the file's owner while it runs.

Groups have a similar structure. A process has a real GID, an effective GID, a saved set-group ID, and a list of supplementary groups. Permission checks consider the effective GID and the supplementary list. See [[SGID]].

### Range conventions

The kernel treats UIDs as unsigned 32 bit values, with 65534 often used for the nobody user. Distributions reserve low numbers for system accounts and start regular users at 1000. These are conventions, not kernel rules. A surprise high UID or a second account with UID 0 deserves investigation.

### Filesystem IDs

Some systems support a separate filesystem UID that is used for file permission checks while the effective UID is used for other operations. This is less common today. Be aware that documentation may mention it when reading older material.

## Depth level 2: technical internals

### Where IDs are stored

The kernel keeps identity in a credentials structure attached to each task. The structure holds the UIDs, GIDs, supplementary group list, and capabilities. On fork, a child inherits a copy. On exec of a set-user-ID file, the kernel changes the effective UID. See [[Process-Credentials-Linux]].

Files store an owner UID and group GID in their inode metadata. Directory entries also carry a UID and GID. When a file is created, the kernel sets the owner to the process effective UID and the group to the effective GID or to the parent directory's group if the set-group-ID bit is set. See [[SGID]].

### How a permission check selects an ID

```mermaid
flowchart TD
    A["Process requests file operation"] --> B{"Effective UID equals file owner"}
    B -->|Yes| C["Use owner permission bits"]
    B -->|No| D{"Effective GID or supplementary group equals file group"}
    D -->|Yes| E["Use group permission bits"]
    D -->|No| F["Use other permission bits"]
    C --> G{"Requested right present"}
    E --> G
    F --> G
    G -->|Yes| H["Allow"]
    G -->|No| I["Deny"]
```

The order is significant. Only one set of bits is used; rights are not combined across owner, group, and other. A user who is the owner gets only the owner bits even if the group bits are more generous.

### System calls that change IDs

Programs use system calls such as `setuid`, `setgid`, `seteuid`, and `setgroups` to change identity. An unprivileged process can only switch between its real, effective, and saved values. Changing to an arbitrary UID requires capability. Privileged programs use these calls to drop rights after startup. See [[Linux-Capabilities]].

## Depth level 3: security analysis

### UID zero accounts

A second account with UID 0 is a backdoor with a different name. Audit the account database for any UID 0 entry besides root. Attackers sometimes create such an account because it is less obvious than changing the root password. See [[Linux-Users-and-Groups]].

### Set-user-ID abuse

A set-user-ID program runs with the file owner's effective UID. If it contains a flaw that lets a user influence a file path or command, the user can act with the owner's rights. Root owned set-user-ID programs are high value targets. Inventory them and remove the bit where possible. See [[SUID]].

### Group inheritance mistakes

The set-group-ID bit on a directory makes new files inherit the directory's group. This is useful for shared directories but can grant unintended access if the group is broad. Check directory modes when investigating why a file has an unexpected group. See [[SGID]].

### Detection

Audit changes to credentials and account databases. The audit subsystem can record executions of set-user-ID programs and changes to UIDs. File integrity monitoring can detect a new set-user-ID bit on a file. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. These commands only inspect or change a local test file.

### Inspecting IDs

```bash
# Show real, effective, saved, and filesystem UIDs and GIDs for the shell
id

# Show detailed ID fields from process status
grep -E '^(Uid|Gid|Groups):' /proc/$$/status

# Show owner and group numerically for a file
ls -ln /etc/passwd
```

- `id` prints effective values by default. Add `-a` on some systems for more detail.
- `/proc/$$/status` exposes kernel fields. The `Uid` line lists real, effective, saved, and filesystem UIDs in order. `Gid` does the same for groups, and `Groups` lists supplementary GIDs. `grep -E` filters those lines. See [[Process-Credentials-Linux]].
- `ls -ln` prints numeric owner and group instead of names.

Expected output for the `Uid` line is four numbers, commonly identical for a normal shell. A common error is expecting names from `/proc`; it contains numbers only. See [[etc-passwd]] for name resolution.

### Changing ownership in the lab

```bash
# Create a test file
echo data > /tmp/uid-demo.txt

# Show its numeric owner and group
ls -ln /tmp/uid-demo.txt

# Change owner and group, then verify
sudo chown alice:projectlab /tmp/uid-demo.txt
ls -ln /tmp/uid-demo.txt
```

- `echo data > file` creates the file with your effective UID.
- `ls -ln` shows numeric IDs.
- `sudo chown alice:projectlab` sets owner and group in one command. The colon separates user and group. Root rights are required to change ownership to another user.

Expected output is the new numeric IDs. Common errors include a group that does not exist or insufficient rights. Keep this inside the lab. See [[Linux-File-Permissions]].

## Depth level 5: advanced topics

### Credentials are immutable after fork

Modern Linux kernels use a copy on write approach for credentials. A task's credentials are shared until they change, at which point a private copy is made. This prevents one thread from altering the identity of another unexpectedly. Threads normally share credentials, though the kernel permits per-thread credentials in some cases.

### Capabilities and UID transitions

When a process changes from UID 0 to an unprivileged UID, it normally loses all capabilities. To let a program keep a narrow privilege, capabilities can be adjusted explicitly across the transition. Tools that drop rights use this feature. See [[Linux-Capabilities]].

### Container ID mapping

User namespaces map host UIDs to container UIDs. A container process that appears to be UID 0 inside may be UID 100000 on the host. Permission checks on host resources use the host UID. This mapping is a core isolation mechanism and a frequent source of confusion when troubleshooting mounted volumes. See `03-Linux-Security/` in this vault.

### Audit identity

The audit subsystem records both the current UID and the audit UID, which is the identity at login. This distinction is essential when a set-user-ID program changes effective UID. See [[Accounting-and-Auditing]].

## Worked example: tracing an unexpected write

A file is modified by a process you did not expect. Start with `ls -ln` to get the numeric owner and group. Use audit records to find the process effective UID at the time of the write. Compare with the current account database to resolve the number to a name. If the effective UID differs from the login UID, look for a set-user-ID executable in the process ancestry. This sequence identifies whether the write came from the user directly or through a privileged helper. See [[SUID]] and [[Process-Credentials-Linux]].

## Comparison of ID types

| ID | Purpose | Changed by | Used in permission check |
|---|---|---|---|
| Real UID | Identifies process owner | Privileged or set-ID transitions | No |
| Effective UID | Active identity | seteuid or set-ID exec | Yes |
| Saved set-user ID | Allows temporary switching | Privileged transitions | No |
| Real and effective GID | Group identity | setgid or set-ID exec | Yes |
| Supplementary GIDs | Extra groups | setgroups at login | Yes |

## Common mistakes and misconceptions

- Assuming only the effective UID matters and ignoring supplementary groups.
- Expecting rights to combine across owner, group, and other triples.
- Leaving a second account with UID 0 in place.
- Forgetting that a container root may be unprivileged on the host.

## Summary

UIDs and GIDs are the numeric identities used in Linux permission checks. Processes hold real, effective, and saved values plus supplementary groups, and only the effective UID and group list are used to select permission bits. Audit UID 0 accounts and set-user-ID files, and remember that containers can remap these numbers.




## Applied practice

The best way to make the ideas in Linux UID and GID stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Container namespaces can make the same number mean different things on host and guest.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Linux-Users-and-Groups]] covers a related part of the same decision and is worth reading next.
- [[Process-Credentials-Linux]] covers a related part of the same decision and is worth reading next.
- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[Linux-Capabilities]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Several identity values exist because privileged programs need to move between them safely.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A set-user-ID program runs; list the real, effective, and saved values.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A second UID zero account is found; describe the response.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A container root appears powerful inside but not outside; explain the mapping.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [setuid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setuid.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: UIDs and GIDs](https://www.kernel.org/doc/html/latest/admin-guide/uids-gids.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Process-Credentials-Linux]] and [[Linux-Users-and-Groups]].
