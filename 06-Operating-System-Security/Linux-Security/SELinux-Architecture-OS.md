---
title: SELinux Architecture
aliases:
  - SELinux internals
  - Security-Enhanced Linux architecture
tags:
  - linux
  - mac
  - selinux
  - lsm
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Architecture

> [!info]+ Key idea
>
> SELinux is an LSM-based mandatory access control system that assigns a security context to every process and object and applies type-enforcement rules to each request, so even root is constrained by policy.

## Introduction and purpose

Security-Enhanced Linux (SELinux) was developed by the NSA and released as open source in 2000. It brings mandatory access control to Linux through the LSM framework. In SELinux, every process and object carries a label, and a central policy decides whether a labelled process may perform an operation on a labelled object.

The purpose is containment. A compromised web server should not be able to read SSH keys or modify system binaries, even if it runs as root. SELinux enforces this by policy rather than by ownership.

The dominant policy is called targeted policy. It labels and constrains selected daemons while leaving most user processes unconfined. A strict policy confines everything but is harder to operate.

## Internal operation

### Security contexts

A security context, also called an SELinux label, has four parts:

`user:role:type:range`

For example, `system_u:system_r:httpd_t:s0`.

- The user field is an SELinux user, not a Linux account. It groups roles.
- The role field controls which types a process may enter.
- The type field is the core of type enforcement. Process types are often called domains.
- The range field holds Multi-Level Security or Multi-Category Security levels, used in specialised policies.

Type enforcement is the main decision mechanism. A rule such as `allow httpd_t httpd_config_t:file read;` lets a process of type `httpd_t` read files of type `httpd_config_t`.

### Components

- The policy database: compiled rules loaded into the kernel at boot.
- The security server: the in-kernel component that computes access decisions.
- The access vector cache (AVC): a cache of recent decisions for speed.
- The security filesystem at `/sys/fs/selinux`: the interface between user-space tools and the kernel.
- Userspace object managers: programs that label objects they manage, such as the X server or a database.

```mermaid
flowchart TD
    A["Process with context httpd_t requests file read"] --> B["LSM hook in kernel"]
    B --> C{"AVC has cached decision?"}
    C -->|"Yes"| D["Use cached allow or deny"]
    C -->|"No"| E["Security server consults policy"]
    E --> F["Store decision in AVC"]
    F --> D
    D --> G{"Allowed?"}
    G -->|"Yes"| H["Operation proceeds"]
    G -->|"No"| I["Deny and log AVC message to audit"]
```

The cache is why SELinux has low overhead after a policy is warm. Denials are also cached, which is why a single mislabel produces many log entries.

### Label storage

Labels are stored as extended attributes on files. The attribute name is `security.selinux`. Processes inherit labels on fork and may change them on exec through a type transition rule. Network objects and ports are labelled too, which allows rules about which domain may bind a port.

### Modes

- Enforcing: policy is applied and violations are blocked and logged.
- Permissive: violations are logged but allowed. Useful for policy development.
- Disabled: SELinux is not active; a reboot is required to change from disabled.

`getenforce` reports the mode. `setenforce 1` switches to enforcing and `setenforce 0` to permissive at run time, subject to policy.

### Initial security identifier and transitions

At boot, the kernel starts with an initial security identifier. The first userspace process transitions to the initial process context through policy. This is the SELinux equivalent of the boot trust chain for labels.

## Security analysis

### Threats addressed

- Daemon compromise: a type-enforcement policy limits file and network access.
- Privileged malware: root processes remain subject to policy.
- Cross-container leakage: SELinux can isolate containers with distinct types.

### Root causes of failure

The most frequent problem is a wrong file label. A file created by an unconfined process may carry a generic type that a daemon cannot read. The fix is `restorecon` or `semanage fcontext`. Another problem is a policy that is too permissive, often caused by large `unconfined` domains.

### Detection and mitigation

Denials appear as AVC messages in the audit log. `ausearch -m AVC -ts recent` and `sealert` help interpret them. Do not simply add an allow rule for each denial; first check whether the label is wrong. See [[SELinux-Policy-OS]].

> [!warning]+ Permissive mode is not a solution
>
> Permissive mode logs violations but lets them happen. Use it briefly for diagnosis, then return to enforcing.

## Practical implementation

### Read-only state checks

```bash
getenforce                                       # Report enforcing, permissive, or disabled
sestatus                                         # Show detailed SELinux status and policy name
ls -Z /etc/passwd                                # Show SELinux context of a file
ps -eZ | head -n 10                              # Show process contexts
ausearch -m AVC -ts recent | head -n 20          # Read recent denial records
```

`ls -Z` adds the security context column. `ps -eZ` shows contexts for all processes. `ausearch -m AVC -ts recent` reads audit records of type AVC from the recent time window; it needs root on many systems. All commands are read-only.

### A Python SELinux state reporter

```python
#!/usr/bin/env python3
'''Report SELinux state and policy without any write operation.'''
from pathlib import Path

status = Path("/sys/fs/selinux/status")
enforce = Path("/sys/fs/selinux/enforce")
if not status.exists():
    print("SELinux filesystem unavailable")
    raise SystemExit
if enforce.exists():
    value = enforce.read_text(encoding="utf-8").strip()
    print("enforce flag:", "1" if value == "1" else "0")
print("security filesystem present")
```

Reading `/sys/fs/selinux/enforce` returns 1 for enforcing and 0 for permissive. `read_text` is read-only. Verification: compare with `getenforce`.

## Advanced topics

Multi-Level Security (MLS) uses the range field to enforce information flow by sensitivity level. Multi-Category Security (MCS) adds categories for container isolation. SELinux also supports labelled networking and labelled NFS.

Policy modules can be loaded at run time with `semodule`, which makes development easier but also creates a change surface that should be audited. The compiled policy is a binary file in `/etc/selinux/<policy>/policy`.

SELinux and capabilities interact: the `capable` LSM hook lets SELinux deny an operation even when a process holds the capability. This is why root under a confined domain cannot perform certain actions.

## Summary

SELinux labels processes and objects and enforces type rules through the LSM framework. The access vector cache keeps decisions fast, and denials are logged through audit. Enforcing mode blocks violations. Correct labels and a well-scoped policy are essential; permissive mode is only for diagnosis.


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

- [SELinux Project documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
