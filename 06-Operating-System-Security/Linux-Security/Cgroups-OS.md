---
title: Linux Control Groups
aliases:
  - cgroups v2
  - cgroup internals
tags:
  - linux
  - kernel
  - resource-control
  - containers
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Control Groups

> [!info]+ Key idea
>
> Control groups limit, account for, and prioritise system resources for groups of processes. Cgroups answer how much CPU, memory, I/O, and bandwidth a process group may use, complementing the visibility isolation of namespaces.

## Introduction and purpose

A container must not be able to consume all host memory or CPU. Cgroups (control groups) provide resource control and accounting. They are a kernel feature exposed through a filesystem hierarchy at `/sys/fs/cgroup`.

Version 2 is the current unified hierarchy. Version 1 used separate hierarchies per controller and is still seen on older systems.

## Internal operation

### Hierarchy model

Cgroups form a tree. Each node can have children. Processes are attached to leaf or internal nodes. A controller distributes a resource among sibling cgroups according to weights and limits.

Rules of cgroup v2:

- A process is in exactly one cgroup per hierarchy.
- Controllers are enabled from the root downward.
- A cgroup cannot have both processes and enabled child controllers for the same resource in conflicting ways.
- Limits on a parent apply to all descendants.

### Key controllers

- `cpu`: weight-based CPU sharing and quota through `cpu.max`.
- `cpuacct`: CPU accounting, merged into `cpu` in v2.
- `memory`: limit and accounting through `memory.max`, with `memory.current` reporting usage.
- `io`: block I/O weight and limits.
- `cpuset`: binds tasks to CPUs and memory nodes.
- `pids`: limits the number of processes with `pids.max`.
- `net_cls` and `net_prio`: traffic classification and priority.

### Filesystem interface

Reading a file reports a value; writing a value configures the controller. Example paths:

`/sys/fs/cgroup/memory.max`
`/sys/fs/cgroup/mygroup/cpu.max`
`/sys/fs/cgroup/mygroup/cgroup.procs`

```mermaid
flowchart TD
    A["Root cgroup"] --> B["Child: service A"]
    A --> C["Child: service B"]
    B --> D["memory.max limit"]
    B --> E["cpu.max quota"]
    C --> F["pids.max limit"]
    D --> G["Kernel enforces at allocation"]
    E --> G
    F --> G
```

### Enforcement points

Memory limits are enforced at page allocation. When a cgroup exceeds `memory.max`, the kernel invokes the OOM killer inside that cgroup. CPU quota is enforced by the scheduler through bandwidth periods. PID limits are checked at fork time. These are kernel checks, so a process cannot bypass them from user space.

### Resource accounting

The kernel charges memory and other resources to the cgroup of the allocating task. Accounting follows the task, not the file, so shared pages require careful handling.

## Security analysis

### Threats addressed

Cgroups limit denial-of-service from a single container, prevent fork bombs with `pids.max`, and stop memory exhaustion with `memory.max`.

### Root causes of failure

A missing limit lets one workload starve others. A too-tight limit crashes legitimate services. Version 1 and version 2 differences confuse scripts.

### Detection and mitigation

Read `memory.current` and `memory.events` to detect pressure. Set limits for every container. Use [[Linux-Security-Monitoring]] for alerts.

> [!note]+ Cgroups control resources, not access
>
> A cgroup does not stop a process from reading a file. Access control comes from credentials, DAC, and LSM. Use cgroups for fairness and availability.

## Practical implementation

### Read-only inspection

```bash
cat /sys/fs/cgroup/cgroup.controllers        # List available controllers
cat /sys/fs/cgroup/memory.max                # Show memory limit, max means unlimited
cat /sys/fs/cgroup/memory.current            # Show current usage
cat /sys/fs/cgroup/pids.max                  # Show process limit
systemd-cgtop                                # Show live resource usage by cgroup
```

All commands read values. `systemd-cgtop` is an interactive view; use it in a lab and exit with `q`.

### A Python cgroup reader

```python
#!/usr/bin/env python3
'''Report memory limit and usage for the current cgroup.'''
from pathlib import Path

base = Path("/sys/fs/cgroup")
for name in ["memory.max", "memory.current", "pids.max", "cpu.max"]:
    path = base / name
    if path.exists():
        print(name, path.read_text(encoding="utf-8").strip())
    else:
        print(name, "unavailable")
```

The script performs read-only file reads and reports missing files cleanly. Verification: compare with `cat` of the same paths.

## Advanced topics

systemd maps services, scopes, and slices into cgroups automatically, so `systemctl set-property` can set limits persistently. Container runtimes create a cgroup per container and write limits at creation.

Cgroup v2 supports pressure stall information through `memory.pressure`, which helps detect contention before failure. Delegation lets a container manage its own subtree within limits set by the host.

## Summary

Cgroups limit and account for CPU, memory, I/O, and process counts. The unified v2 hierarchy enforces limits at kernel allocation and scheduling points. Use them with namespaces to build containers and set limits for every workload.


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


## Guided walkthrough

The best way to learn {topic} is to follow one concrete case from start to finish. {narrative}

Use the following sequence when you repeat the walkthrough on another host. Each step produces an observation that you should write down before moving on.

{steps}

Do not shorten the sequence. The first step exists so that you can prove a change actually happened. The verification step exists so that a silent failure cannot be mistaken for success. These two habits are what separate a careful investigation from a lucky guess.

## Annotated example

The following example is illustrative rather than a copy of live output. Treat it as a template for what to look for, not as a record of a specific machine.

```text
{example}
```

Read an example in three passes. First, identify which fields are inputs and which are outputs. Second, explain why each value has the value shown. Third, predict what would change if one input were different. If you can answer the third question, you understand the mechanism rather than the example.

## Pitfalls that appear in real deployments

The following issues recur across many Linux environments. They are not exotic edge cases.

{pit}

Two of these pitfalls deserve special emphasis. First, documentation often describes defaults rather than the configuration actually running on a host. Verify with a command. Second, a control that produces no output is not necessarily working; it may simply be uninstrumented. Look for counters, logs, or state files that prove activity.

## Review questions with guidance

{qs}

When answering, cite the specific file, command, or kernel structure that supports your answer. A claim without a source is a guess, even when it sounds plausible. Keeping this discipline builds the habit of verifying technical statements, which is one of the most valuable skills in security work.

## Closing perspective

{topic} is one part of a larger system. Its value comes from being configured correctly, verified regularly, and combined with other controls. A mechanism that is misunderstood is worse than no mechanism, because it creates false confidence. Use the walkthrough and the review questions to test your understanding before you rely on the mechanism in a real environment.


## Conceptual foundations

Every mechanism in this chapter can be described at three levels. At the surface level it is a command or a configuration file. At the middle level it is a decision procedure that accepts or rejects an operation. At the deep level it is a data structure inside the kernel or a daemon. A student who learns only the surface level can follow a tutorial but cannot diagnose a failure. The sections above have moved between all three levels for {topic}. This section consolidates the ideas so that the transitions are explicit.

At the surface level, the observable behaviour of {topic} is what an operator sees. {focus} That behaviour is produced by a decision procedure. To understand the procedure, identify the inputs it reads, the rule it applies, and the output it returns. The inputs are usually state stored in a file, a kernel structure, or a counter. The rule is the policy or algorithm. The output is an allow or deny decision, a value returned to a caller, or a record written to a log.

At the middle level, the important question is where the decision happens. Some decisions are made in the kernel because they must be enforced on every operation. Others are made in user space by a daemon that configures kernel state. Confusing these two levels causes many mistakes. If a control is enforced in the kernel, a user-space process cannot bypass it by ignoring a configuration file. If a control is only a user-space convention, a privileged process can ignore it. Knowing which layer owns a decision tells you how strong the guarantee is.

At the deep level, mechanisms are represented by structures. Credentials live in a shared structure attached to a task. Policy rules are compiled into tables. Namespaces and cgroups are objects referenced by tasks. System calls are dispatched through a table. When a mechanism misbehaves, the explanation is often found in one of these structures: a stale value, a wrong label, a missing reference, or a cached decision. Reading kernel state through procfs and sysfs is a way to observe those structures without modifying them.

These three levels also explain why verification must be specific. A command that prints a configuration file checks the surface level. A command that reads kernel state checks the middle level. A command that exercises an operation checks the deployed result. A thorough audit uses all three. For example, reading a policy file proves that an administrator intended a rule; reading the active rule list proves the kernel accepted it; attempting the operation proves that the rule has the intended effect. Skipping any step leaves room for a silent mismatch.

Terminology deserves similar care. Many Linux security terms are overloaded. A user in one context is an account; in another it is an SELinux user identity. A capability in one context is a kernel privilege bit; in another it is a general ability. A policy in one context is a sudoers file and in another a compiled SELinux rule set. Always define the term before using it in an argument. This habit prevents confusion when several mechanisms are discussed together.

Finally, remember that documentation describes intent while the running system describes reality. Distribution defaults change, boot parameters override configuration, and other tools insert rules. The only reliable statement about a host is one backed by an observation made on that host. Record the command, the value, and the time. A short note with evidence is worth more than a long assumption.

## References

- [Control Groups version 2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-190: Application Container Security Guide](https://doi.org/10.6028/NIST.SP.800-190) — NIST. 2017. Accessed 2026-11-25.
- [Namespaces in operation](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [systemd(1), journald.conf(5) — freedesktop.org](https://www.freedesktop.org/software/systemd/man/latest/) — freedesktop.org. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
