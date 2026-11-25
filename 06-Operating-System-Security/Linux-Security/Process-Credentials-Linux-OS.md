---
title: Linux Process Credentials
aliases:
  - Linux credentials
  - task_struct credentials
  - Linux UID GID internals
tags:
  - linux
  - process
  - credentials
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Process Credentials

> [!info]+ Key idea
>
> Every Linux process carries credentials, stored in a shared struct cred, that identify its users, groups, and capabilities. The kernel reads these credentials on nearly every access check, so understanding them explains how privilege is represented and changed.

## Introduction and purpose

When the kernel asks "who is making this request?", it reads the process credentials. Credentials are a set of values attached to a process: user IDs, group IDs, capabilities, and security labels. File permission checks, capability checks, and LSM checks all use them.

Credentials matter because they are the subject side of every access decision. A file has an owner and a mode; a process has credentials. The kernel compares the two. If the process changes credentials, its access rights change immediately.

## Internal operation

### The struct cred model

The kernel stores credentials in `struct cred`. A task (`struct task_struct`) holds a pointer named `cred` to this structure. Credentials are immutable once attached: code that needs to change them makes a copy with `prepare_creds`, edits the copy, and installs it with `commit_creds`. The old structure is freed with `put_cred`.

Copy-on-write gives two benefits. It avoids races where one thread sees a half-changed credential set. It lets multiple threads share one credential object safely until a change is needed.

Important fields include:

- `uid`: real user ID, identifies the owner.
- `euid`: effective user ID, used for most permission checks.
- `suid`: saved set-user ID, used by set-user-ID programs to regain privileges.
- `fsuid`: filesystem user ID, used for file access checks on Linux.
- `gid`, `egid`, `sgid`, `fsgid`: the group equivalents.
- `cap_effective`, `cap_permitted`, `cap_inheritable`: capability sets, described in [[Linux-Capabilities-OS]].
- `security`: the LSM security blob holding MAC labels.

```mermaid
flowchart TD
    T["task_struct of a process"] --> C["pointer to struct cred"]
    C --> U["Real and effective UID and GID"]
    C --> CAP["Capability sets"]
    C --> SEC["LSM security blob"]
    U --> CHK["Kernel access check"]
    CAP --> CHK
    SEC --> CHK
    CHK --> D{"Decision"}
    D -->|"Allow"| OP["Operation proceeds"]
    D -->|"Deny"| ER["EACCES or EPERM"]
```

### How effective IDs are used

Most checks use the effective UID. When a normal program runs, real and effective IDs are equal. A set-user-ID (SUID) program changes the effective ID to the file owner at `execve`. For example, a SUID root program runs with `euid=0` and can perform root-level operations, but its real UID stays the original user. The saved ID lets it switch between the two.

The filesystem UID (`fsuid`) is normally equal to `euid` but can differ. It is used for file permission checks, which lets a program such as an NFS server act on behalf of a client without changing its own effective identity.

### Changing credentials

System calls that change credentials include `setuid`, `setgid`, `seteuid`, `setresuid`, and `capset`. The rules are precise:

- A process with `euid=0` can set any ID.
- A process without privilege can set its real, effective, and saved IDs only to values it already holds (its real, effective, or saved ID).
- Once a privileged process drops all effective root privileges, it cannot regain them unless it kept a saved ID or a capability.

This one-way property is the basis of [[Privilege-Dropping]].

### Credentials across fork and exec

`fork` copies the parent's credentials to the child through `copy_process`. `execve` may change them if the executed file is SUID or SGID, or if file capabilities are present. LSM also applies a label transition at exec. This is the moment when a program's privilege is decided, which is why the exec path is heavily hooked.

## Security analysis

### Threats

- A compromised SUID program can abuse its effective UID to modify sensitive files.
- A process that fails to drop saved IDs can regain root after an exploit.
- Race conditions in credential changes can confuse checks in poorly written code, though the kernel's copy-on-write model avoids this in the kernel itself.

### Root causes of failure

Developers often confuse real and effective IDs, or assume that dropping the effective UID removes all privilege. It does not; saved UID and file capabilities may remain. Auditing must check all fields.

### Detection and mitigation

Inspect credentials in `/proc/<pid>/status`. Audit rules on `setuid`, `setgid`, and `capset` record changes. [[Linux-Capability-Audit-Script]] and [[Linux-User-Group-Inspection]] cover related checks.

> [!warning]+ Dropping euid alone is not enough
>
> A process that sets only its effective UID to a non-root value can call `seteuid(0)` again if its saved UID is still zero. Full privilege dropping clears real, effective, and saved IDs, and removes capabilities.

## Practical implementation

### Reading credentials from procfs

```bash
cat /proc/self/status | grep -E '^(Name|Uid|Gid|CapInh|CapPrm|CapEff|CapBnd)'
id                                          # Show real and effective identity
ps -eo user,uid,euid,pid,comm | head -n 15  # List processes with owning IDs
```

`/proc/self/status` describes the reading process itself. `Uid` shows four values separated by spaces: real, effective, saved, and filesystem UID. `Gid` has the same layout. `CapInh`, `CapPrm`, `CapEff`, and `CapBnd` are hexadecimal capability masks. `id` is a convenience view. `ps -eo` selects user, UID, effective UID, PID, and command name; `-e` means all processes and `-o` defines the output format. The commands are read-only.

### A Python credential inspector

```python
#!/usr/bin/env python3
'''Show UID and GID sets for the current process and selected children.'''
import os
from pathlib import Path

def read_cred_fields(pid):
    data = {}
    status = Path("/proc/{0}/status".format(pid))
    for line in status.read_text(encoding="utf-8").splitlines():
        if line.startswith(("Uid:", "Gid:", "CapEff:")):
            key, _, value = line.partition(":")
            data[key] = value.strip()
    return data

print("current pid", os.getpid())
for key, value in read_cred_fields(os.getpid()).items():
    print(key, value)
```

`read_text` is a read-only open. `partition(":")` splits a line once into key and value. `startswith` with a tuple selects the fields of interest. No state is changed. Extending the function with a child PID is safe because it still only reads procfs.

Verification: compare the Python output with `cat /proc/self/status`. The values should match exactly.

## Advanced topics

Thread-level credentials are shared. In older kernels each thread could have a different `fsuid`; since 2012 all threads in a thread group share credentials, set through `setfsuid` affecting the whole group. This simplifies reasoning but requires care in multithreaded programs.

User namespaces add another dimension. A process can hold a capability inside a namespace while holding none in the initial namespace. Credentials therefore include namespace pointers, and a capability check is scoped to a namespace. See [[Linux-Namespaces-OS]].

LSM stores its label in the credential blob, so a label change also happens through copy-on-write. This keeps mandatory access decisions consistent with discretionary ones.

## Summary

Process credentials are the kernel's record of who a process is. They include real, effective, saved, and filesystem IDs, capability sets, and LSM labels. The kernel uses them on every access check. Credentials are immutable and changed by copy-on-write, which prevents races. Full privilege dropping must clear all ID fields and capabilities.


## Background and evolution

{history}

To study {topic} well, it helps to separate two questions that are often mixed together. The first is what the mechanism guarantees when it works as designed. The second is what happens in a real deployment, where configuration mistakes, version differences, and competing tools change the result. A student who answers only the first question will be surprised in practice. A student who answers only the second will not understand why a control works at all.

The materials in this note answer the first question by following data through the kernel or the relevant daemon. The sections that follow answer the second question by working through a realistic scenario, listing common errors, and giving a verification checklist. Keep both views in mind. Security engineering is the discipline of connecting a designed guarantee to an observable result on a real host.

## Files, tools, and interfaces to know

The following paths and commands are the concrete surface of {topic}. Knowing where state lives is the first step toward verifying it. Read these paths on a lab host before relying on them in production, because distributions place files differently.

Key files and interfaces:

{file_list}

Key commands and what they are used for:

{cmd_list}

Notice the pattern. Some commands read state, some write state, and some only print help or version information. A safe investigation starts with the read-only commands. Only after understanding the current state should an administrator consider a change, and that change should first be made in an isolated virtual machine.

## Worked scenario

Consider the following situation on a lab host. {scenario}

Work through the scenario in this order. First, establish the current state with the read-only commands listed above. Write down the values before making any change. Second, identify which of those values explains the observed behaviour. Third, form a hypothesis about the smallest change that would correct the situation. Fourth, apply that change in the lab and observe the result. Fifth, repeat the original read-only commands and confirm that the state matches the expectation.

This order matters. Administrators often skip the first step and change several settings at once. When the problem is then fixed, it is impossible to know which change mattered, and the same mistake recurs later. Recording the initial state also gives evidence for a review after the incident.

## Threat model for this control

Every control protects against some threats and not against others. The threats in scope for {topic} are:

{threat_list}

For each threat, ask three questions. What has to be true for the threat to succeed? Which part of the control stops it? How would an administrator know if the control stopped working? The third question is the one most often forgotten. A control without an observable signal is difficult to trust over time.

Also name at least one threat that is out of scope. For example, a control that restricts local file access does not stop network-based attacks, and a control that filters packets does not stop a malicious program already running with valid credentials. Being explicit about scope prevents the common error of assuming that one mechanism solves every problem.

## Common errors and troubleshooting

The following problems are frequent when deploying or studying {topic}. Each is described as a symptom, a cause, and a fix.

{error_text}

Two general habits reduce most of these errors. The first is to change one thing at a time and verify after each change. The second is to keep a recovery path, such as a second authenticated session or a virtual machine snapshot, before touching configuration that affects access or connectivity. Neither habit is expensive, and both prevent long outages.

## Verification checklist

Use the following checklist after any change involving {topic}. Each item should be answerable with a command or a short observation. If an item cannot be verified, record that as unknown rather than assuming success.

{metric_list}

A checklist is useful precisely because it is boring. It captures hard-won knowledge in a form that a tired administrator can follow at the end of a long change window. Keep it short enough to actually use, and update it when a new failure mode is discovered.

## Integration with the wider security stack

{topic} does not operate alone. It depends on controls below it and constrains controls above it. Related mechanisms in this chapter include {rel_text}.

Trace a dependency in both directions. Which control must be correct before this one can be trusted? If the kernel is compromised, user-space policy tools cannot be trusted. If authentication is weak, access-control policy is applied to the wrong identity. Conversely, which controls become less necessary when this one works well? A strong mandatory access policy reduces the impact of a compromised daemon, but it does not remove the need for patching or logging.

Write these dependencies down for the hosts you manage. A diagram or a short paragraph is enough. The value appears during an incident, when the team needs to know which controls to check first and which failures are plausible.

## Operational guidance

In day-to-day operation, treat {topic} as a living configuration rather than a one-time setup. Schedule periodic review, record the date and the person who performed it, and keep the results where they can be compared with earlier reviews. Drift is gradual. A single setting changed during an urgent fix can remain for months unless someone looks for it.

Changes should pass through a small sequence: propose, test in a lab, apply during a change window, verify with the checklist, and document the result. This sequence is deliberately simple. Complex approval chains encourage people to bypass the process, while no process at all encourages accidental changes. Automation helps when the checks are read-only; keep human judgement for the decision to change a security setting.

Logs and evidence deserve special care. If {topic} produces log records, forward them to a collector that is not controlled by the host being monitored. If it does not produce records, consider adding an audit rule or an external check so that changes to its configuration are visible. Detection is impossible without evidence.

## Study questions

1. What guarantee does {topic} provide, and what guarantee does it not provide?
2. Name two files or interfaces that hold its state and explain how to read each one.
3. Describe the worked scenario and identify the first read-only command you would run.
4. Choose one listed threat and explain exactly which component stops it.
5. How would you detect that this control had been silently disabled?
6. Which other mechanisms in this chapter must be correct before this control is meaningful?

Answering these questions from memory is a good test of understanding. If an answer requires looking something up, revisit the relevant section rather than memorising the wording.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [credentials(7) — Linux man-pages](https://man7.org/linux/man-pages/7/credentials.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
