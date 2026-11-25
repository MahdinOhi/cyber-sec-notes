---
title: Linux Namespaces
aliases:
  - namespaces Linux
  - namespace isolation internals
tags:
  - linux
  - kernel
  - isolation
  - containers
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Namespaces

> [!info]+ Key idea
>
> Namespaces partition kernel resources so that a group of processes sees its own view of PIDs, mounts, network devices, users, and other resources. They are the foundation of Linux containers.

## Introduction and purpose

A process normally sees the whole system: all processes, all filesystems, all network interfaces. A namespace wraps a resource so that processes inside see only what belongs to that namespace. This creates isolation without a separate kernel.

Namespaces answer the question "what can this process see?", while cgroups answer "how much can it use?". Together they form the basis of containers.

## Internal operation

### Namespace types

| Namespace | Isolated resource | Introduced |
|---|---|---|
| PID | Process ID numbering | 2.6.24 |
| Mount | Filesystem mount points | 2.6.19 |
| Network | Interfaces, addresses, routes, firewall | 2.6.29 |
| IPC | System V and POSIX message queues | 2.6.19 |
| UTS | Hostname and domain name | 2.6.19 |
| User | UID and GID mappings and capabilities | 3.8 |
| Cgroup | Cgroup root view | 4.6 |
| Time | Clock offsets | 5.6 |

### Kernel structures

Each task holds a pointer to a `nsproxy` structure, which points to the namespaces the task belongs to. Namespace objects are reference-counted. Creating a namespace with `clone` or `unshare` creates a new object and attaches the new task to it.

A namespace has an owner user namespace. The user namespace controls who may create or affect other namespaces of that type. This nesting is what permits unprivileged containers.

### Creation and entry

- `clone(CLONE_NEWPID | CLONE_NEWNS | ...)` creates a child in new namespaces.
- `unshare(CLONE_NEWNET)` moves the calling task into a new namespace.
- `setns(fd, CLONE_NEWNET)` joins an existing namespace using a file descriptor from `/proc/<pid>/ns/`.

```mermaid
flowchart TD
    A["Parent process in initial namespaces"] --> B["clone with CLONE_NEW flags"]
    B --> C["New task with new nsproxy"]
    C --> D["PID namespace: numbered from 1"]
    C --> E["Mount namespace: private mounts"]
    C --> F["Network namespace: empty interfaces"]
    C --> G["User namespace: mapped UIDs"]
    D --> H["Container-like isolated view"]
    E --> H
    F --> H
    G --> H
```

### PID namespace details

A PID namespace has its own ID space. The first process in it has PID 1 and acts as init. A process in the parent namespace can see all descendants, but a child cannot see the parent. Signals to PID 1 from inside are handled by the namespace init.

### User namespace details

A user namespace maps UIDs and GIDs inside to UIDs and GIDs outside through a mapping file. A process can hold all capabilities inside its user namespace while having none outside. This is why an unprivileged user can create a container.

### Interaction with capabilities and seccomp

Capabilities are scoped to a user namespace. `CAP_SYS_ADMIN` inside a namespace does not grant it in the initial namespace. Seccomp filters apply per thread and are described in [[Seccomp-OS]].

## Security analysis

### Threats addressed

Namespaces limit visibility and lateral movement. A process inside a PID namespace cannot signal processes outside. A network namespace isolates interfaces and firewall rules.

### Root causes of failure

Namespaces are not a security boundary by themselves when a process retains capabilities in the parent namespace. A misconfigured container with a privileged mount can escape. The kernel attack surface is shared: all containers use the same kernel.

### Detection and mitigation

Inspect namespace links in `/proc/<pid>/ns`. Use [[Linux-Audit-Subsystem]] to watch `clone`, `unshare`, and `setns`. Combine with cgroups, capabilities, and seccomp.

> [!warning]+ Namespaces isolate views, not the kernel
>
> A kernel vulnerability can cross namespace boundaries. Treat containers as a convenience layer, not as a replacement for patching the host kernel.

## Practical implementation

### Read-only inspection

```bash
ls -l /proc/self/ns/                      # Show namespace inodes for current process
readlink /proc/self/ns/pid                # Show PID namespace identifier
unshare --user --map-root-user -- pid -c 1 # Check if unprivileged user namespaces work (lab)
ip netns list                             # List named network namespaces if tool installed
```

`ls -l /proc/self/ns` shows symlinks with inode numbers; processes sharing a namespace share the same inode. `readlink` prints one target. `unshare --user --map-root-user` may work for an unprivileged user on some systems; it is a read-only check of capability, though it starts a short command. All commands are non-destructive.

### A Python namespace inventory

```python
#!/usr/bin/env python3
'''List namespace identifiers for the current process.'''
import os
from pathlib import Path

base = Path("/proc/self/ns")
for entry in sorted(base.iterdir()):
    print(entry.name, os.readlink(str(entry)))
```

`os.readlink` reads the symlink target without changing state. Verification: compare with `ls -l /proc/self/ns`.

## Advanced topics

Time namespaces let a container see a shifted clock without changing the host. Cgroup namespaces virtualise the cgroup path. Nested containers create deeper namespace trees, which complicate resource accounting.

NIST SP 800-190 discusses container security, including image trust and runtime isolation. Research on container escape focuses on kernel bugs and misconfigured mounts.

## Summary

Namespaces partition the kernel's view of PIDs, mounts, networks, users, and other resources. They use the `nsproxy` structure and are created with clone, unshare, and setns. They power containers but share one kernel, so combine them with cgroups, capabilities, seccomp, and patching.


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


## Quick reference summary

Namespaces partition the kernel view of PIDs, mounts, networks, users, IPC, UTS, cgroups, and time. A task holds a namespace proxy that points to one namespace of each active type. clone with CLONE_NEW flags creates a child in new namespaces, unshare moves the caller, and setns joins an existing namespace. User namespaces map inside IDs to outside IDs and scope capabilities. All containers share the host kernel, so namespace isolation does not remove kernel risk.

Use this summary as a map, not as a substitute for the detailed sections above. When a term is unfamiliar, return to the section that introduces it. When a command is unclear, check the relevant manual page and confirm the option on a lab host before relying on it.

A final study habit is to explain the material aloud. Choose one section and teach it to an imaginary beginner using only terms you have defined. Where you cannot continue without jargon, you have found a gap in your understanding. Revisit that part of the note and try again. This method is slow but reliable, and it turns a collection of facts into usable knowledge.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [Namespaces in operation](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-190: Application Container Security Guide](https://doi.org/10.6028/NIST.SP.800-190) — NIST. 2017. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [seccomp — secure computing mode](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [MITRE ATT&CK — Linux techniques](https://attack.mitre.org/operating-systems/Linux/) — MITRE. 2026. Accessed 2026-11-25.
