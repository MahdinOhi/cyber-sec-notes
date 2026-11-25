---
title: Process Credentials Linux
aliases:
  - Process Credentials Linux
  - Linux Process Credentials
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Credentials Linux

> [!info]+ Key idea
>
> Linux attaches a credentials structure to every process, holding UIDs, GIDs, supplementary groups, capabilities, and security labels. The kernel uses this structure for access checks, so understanding it explains how identity flows through a program.

## Introduction and purpose

When the kernel checks whether a process may open a file, it does not read the password file or ask who logged in. It reads the credentials attached to that process. These credentials are a snapshot of identity created at login and modified by controlled system calls. Every access decision uses them.

The structure is central to several topics in this chapter. Set-user-ID programs change it at exec time. Capabilities live in it. Mandatory modules read labels from it. Audit records try to preserve the original login identity even after it changes. See [[Linux-UID-and-GID]], [[Linux-Capabilities]], and [[Accounting-and-Auditing]].

> [!note+] Process or thread
>
> Linux represents threads as tasks that share many resources but can have distinct credential pointers. In most programs all threads share the same credentials. Security decisions are made per task with the current credential set.

## Depth level 1: fundamentals

### Fields in the credentials structure

The main fields are the real UID, effective UID, saved set-user ID, real GID, effective GID, saved set-group ID, supplementary group list, filesystem UID and GID, and capability sets. A security label from a loaded module is also attached. The kernel uses the effective UID and group list for most checks. See [[Linux-UID-and-GID]].

### Why several UIDs exist

The real UID identifies who started the process. The effective UID is the active identity used for checks. The saved set-user ID lets a privileged program switch between elevated and normal identity. This design supports set-user-ID programs that need to perform a privileged step and then work with reduced rights. See [[SUID]].

### Inheritance

A child process inherits a copy of the parent's credentials through fork. When the child executes a new program, the kernel may change credentials according to set-user-ID, set-group-ID, and file capability rules. This is how privilege is both passed and limited. See [[Sudo-Architecture]].

## Depth level 2: technical internals

### Immutable credentials and copying

Modern kernels treat credentials as immutable objects shared by tasks until a change is needed. When a task changes identity, the kernel creates a private copy and updates the pointer. This prevents one thread from silently changing another's identity. The design also makes access checks fast because the structure can be read without locking in many paths.

### System calls that change credentials

Programs use calls such as `setuid`, `setgid`, `seteuid`, `setegid`, `setgroups`, and `capset`. An unprivileged process can only switch among the real, effective, and saved values it already holds. Changing to an arbitrary user or group requires capability. A privileged helper typically drops rights after startup. See [[Linux-Capabilities]].

```mermaid
flowchart TD
    A["Process starts with inherited credentials"] --> B["Exec of set-user-ID file changes effective UID"]
    B --> C["Program performs privileged work"]
    C --> D["Program drops unneeded rights"]
    D --> E["Main loop runs with reduced credentials"]
    E --> F["Kernel uses effective UID for each access check"]
```

The diagram shows the credential lifecycle of a well designed privileged helper. The key point is that the kernel always reads the current structure, so a drop takes effect immediately.

### Where to observe credentials

The `/proc/<pid>/status` file exposes the fields in readable form. Lines named Uid, Gid, and Groups list the numeric values. The `status` file in this chapter's source list is a useful reference. See the manual page in the references.

## Depth level 3: security analysis

### Credential confusion

A bug that lets an attacker control credential changes can lead to privilege escalation. For example, a helper that restores saved privileges after processing untrusted input gives the attacker a window of elevated rights. Safe helpers drop rights before handling input and never restore them. See [[Privilege-Escalation-AC]].

### Audit identity versus effective identity

The audit subsystem records an audit UID that preserves the login identity. This matters when a set-user-ID program changes effective UID: logs must still show who initiated the action. Linux audit fields such as `auid` and `uid` capture both. See [[Accounting-and-Auditing]].

### File descriptors carry old rights

A descriptor opened while privileged remains usable after credentials are dropped, because the kernel granted rights at open time and the descriptor carries them. A helper that opens a protected file as root and then drops rights can still read it through the descriptor. This is useful but must be understood when reviewing privilege dropping code. See [[Complete-Mediation]].

### Detection

Monitor credential changing system calls in high value programs. Audit rules can record set-user-ID execution and UID changes. Compare the effective UID in an event with the audit UID to spot elevation. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. These commands only inspect credentials.

### Inspecting your own credentials

```bash
# Show effective identity in readable form
id

# Show all credential ID fields from process status
grep -E '^(Uid|Gid|Groups):' /proc/$$/status

# Show capabilities from the same process
grep '^Cap' /proc/$$/status
```

- `id` prints effective UID, GID, and groups.
- `/proc/$$/status` exposes kernel fields. `Uid` lists real, effective, saved, and filesystem UIDs. `Gid` does the same for groups. `Groups` lists supplementary GIDs.
- `grep '^Cap'` shows capability bitmasks in hexadecimal. Use `getpcaps` for readable names. See [[Linux-Capabilities]].

Expected output is a set of lines with four numbers each for Uid and Gid, normally identical for a regular shell. No special rights are needed.

### Observing credentials of another process

```bash
# List processes with their owners
ps -eo uid,pid,comm | head -n 15

# Show status fields for a chosen process ID
grep -E '^(Uid|Gid|Groups):' /proc/1234/status
```

- `ps -eo uid,pid,comm` prints the effective user ID, process ID, and command name. `-e` selects all processes and `-o` chooses columns.
- `head -n 15` limits the output.
- Replace 1234 with a real process ID from the first command.

Expected output is a table and a set of ID lines. Reading another process's status is generally allowed, though some fields may be restricted by system settings. See [[Linux-Users-and-Groups]].

## Depth level 5: advanced topics

### Credentials in containers

Containers use user namespaces to map host IDs to container IDs. A process that is root inside a container may be an unprivileged user on the host. The credentials structure still holds numeric IDs, but their meaning depends on the namespace. See [[Linux-UID-and-GID]].

### Security labels in credentials

Loaded security modules extend the credentials with a label or context. SELinux stores a context string; AppArmor stores a profile name. The kernel passes these to the module hooks during checks. A process cannot change its label without a policy rule. See [[SELinux-Architecture]].

### Comparison with Windows tokens

Windows bundles similar data in an access token: a user SID, group SIDs, privileges, an integrity level, and a session identifier. The token is created at logon and attached to the process. Linux spreads equivalent data across fields in the credentials structure. Both are snapshots used for kernel checks. See [[Windows-Access-Tokens]].

### Credentials and execve

The exec transition is the main point where credentials change legitimately. Rules for set-user-ID, set-group-ID, and file capabilities are applied at exec, not at fork. This is why a program must execute a new file to gain elevated identity.

## Worked example: a privilege dropping helper

A helper starts as root because it must open a privileged device. It opens the device, keeps the descriptor, then calls `setuid` to become an unprivileged service user. From that point the kernel checks all new operations with reduced credentials. The already opened descriptor still allows device access. If an attacker compromises the helper after startup, they cannot open new privileged files because the effective UID is no longer root. This pattern is used by many daemons. Verify with `getpcaps` and `ps` in a lab. See [[Least-Privilege]].

## Comparison of credential fields

| Field | Used for checks | Can unprivileged process change |
|---|---|---|
| Real UID | No | Limited |
| Effective UID | Yes | Between saved values |
| Saved set-user ID | No | Through privileged transition |
| Supplementary GIDs | Yes | Only at login or with privilege |
| Capability sets | Yes | Only within permitted set |
| Security label | Yes | Only with policy permission |

## Common mistakes and misconceptions

- Assuming the real UID is used for permission checks.
- Expecting a dropped credential to invalidate already opened descriptors.
- Ignoring supplementary groups when reviewing identity.
- Confusing Linux credentials with Windows tokens in documentation.

## Summary

Process credentials are the kernel's record of a process identity. They include several UID and GID fields, supplementary groups, capabilities, and security labels. Access checks read the effective values, and exec is the main point where they change. Audit logs preserve the login identity separately so elevation can be traced.




## Applied practice

The best way to make the ideas in Process Credentials Linux stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Credentials are a snapshot, so a database change does not alter a running process.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Linux-UID-and-GID]] covers a related part of the same decision and is worth reading next.
- [[Linux-Capabilities]] covers a related part of the same decision and is worth reading next.
- [[SUID]] covers a related part of the same decision and is worth reading next.
- [[Accounting-and-Auditing]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

The kernel reads credentials, not user names, when it makes an access decision.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A helper opens a privileged file as root then drops rights; explain what remains usable.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

An audit record shows a UID different from the login user; explain the cause.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

Supplementary groups are ignored during a review; describe the consequence.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [proc_pid_status(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [[SUID]] and [[Linux-Capabilities]].
