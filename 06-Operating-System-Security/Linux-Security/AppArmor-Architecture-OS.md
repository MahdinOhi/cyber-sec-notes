---
title: AppArmor Architecture
aliases:
  - AppArmor internals
  - AppArmor LSM
tags:
  - linux
  - mac
  - apparmor
  - lsm
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# AppArmor Architecture

> [!info]+ Key idea
>
> AppArmor is an LSM-based mandatory access control system that confines programs by path-based profiles. Profiles list allowed file, network, and capability operations, and violations are blocked or logged.

## Introduction and purpose

AppArmor was created as a simpler alternative to SELinux. Instead of labels on every object, it identifies programs by path and describes what each program may do in a human-readable profile. It is active by default on Debian and Ubuntu.

The design goal is usability. A profile is a text file that lists allowed operations. Administrators can put a new application into complain mode, observe what it does, and then switch to enforce mode.

## Internal operation

### Profile attachment

A profile is attached to a program by path or by other attributes. When a process executes a program, an LSM hook in the exec path looks for a matching profile. If one exists, the process is confined by it from that point.

Profiles can be stored as text in `/etc/apparmor.d/` or compiled into a binary cache. `apparmor_parser` compiles and loads them into the kernel.

### Profile rules

- File rules: `/etc/nginx/** r,` grants read access to a path tree.
- Network rules: `network inet tcp,` grants IPv4 TCP access.
- Capability rules: `capability net_bind_service,` grants one capability.
- Signal rules: `signal peer=...` controls signalling.
- Mount and pivot_root rules for container use.
- Include directives pull in common rule sets.

Rules are allow-based by default. Anything not listed is denied in enforce mode and logged in complain mode.

```mermaid
flowchart TD
    A["execve of a program"] --> B["LSM hook checks profile attachment"]
    B --> C{"Profile exists?"}
    C -->|"No"| D["Process remains unconfined"]
    C -->|"Yes"| E["Load profile rules into task"]
    E --> F["Operation: file read, socket, capability"]
    F --> G{"Rule allows it?"}
    G -->|"Yes"| H["Proceed"]
    G -->|"No and enforce"| I["Deny and log to kernel log"]
    G -->|"No and complain"| J["Allow and log a warning"]
```

### Modes

- Enforce mode: unlisted operations are denied.
- Complain mode (formerly complain or learning): unlisted operations are allowed and logged. This is for profile development.
- Audit mode: allowed operations are also logged, useful for testing.

`aa-status` reports profiles and the number of processes in each mode. `aa-complain` and `aa-enforce` switch modes.

### Kernel objects

AppArmor stores the profile name in the LSM security blob of a task. The path-based rules are resolved against the filesystem at check time. This is simpler than SELinux labels but depends on path names, which can be affected by mount namespaces and renames.

## Security analysis

### Threats addressed

A confined daemon cannot read files outside its profile, cannot use unlisted capabilities, and cannot make arbitrary network connections. This contains a compromised service.

### Root causes of failure

Profiles that are too broad, such as `/** rwk,`, provide no containment. Profiles that are too narrow break the application. Path changes after a rename can invalidate rules.

### Detection and mitigation

Denials appear in the kernel log and in Journald. Use `journalctl -k` and `dmesg`. Tools such as `aa-logprof` help turn log events into profile rules, but generated rules need review.

> [!warning]+ Unconfined processes remain unrestricted
>
> AppArmor only confines programs that have a profile. Check `aa-status` to see which processes are unconfined.

## Practical implementation

### Read-only state checks

```bash
aa-status                                  # Summarise loaded profiles and confined processes
sudo apparmor_status --profiled            # List profiled processes, needs root on some systems
cat /sys/kernel/security/apparmor/profiles # Read the kernel's loaded profile list
journalctl -k -n 30 --no-pager             # Read recent kernel log messages
```

`aa-status` is the standard view. Reading `/sys/kernel/security/apparmor/profiles` shows loaded profiles directly. `journalctl -k` shows kernel messages where denials appear. All commands are read-only.

### A Python AppArmor status reader

```python
#!/usr/bin/env python3
'''Report loaded AppArmor profiles from sysfs.'''
from pathlib import Path

path = Path("/sys/kernel/security/apparmor/profiles")
if not path.exists():
    print("AppArmor interface unavailable")
    raise SystemExit
profiles = [ln.strip() for ln in path.read_text(encoding="utf-8").splitlines() if ln.strip()]
print("loaded profiles:", len(profiles))
for name in profiles[:10]:
    print(name)
```

`read_text` is read-only. The slice keeps output short. Verification: compare the count with `aa-status` output.

## Advanced topics

AppArmor supports profile stacking for containers, where a container runtime profile and a container-specific profile both apply. It works with user namespaces, though path resolution inside a namespace needs care.

Compared with SELinux, AppArmor is easier to learn and quicker to deploy, but it does not label network packets or files independently of paths. SELinux offers finer granularity and multi-level security. The trade-offs are summarised in [[Linux-Security-Comparison]].

## Summary

AppArmor confines programs with path-based profiles loaded through LSM. Rules allow file, network, and capability operations; unlisted actions are denied in enforce mode. Use complain mode for development, `aa-status` for state, and kernel logs for denials.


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

AppArmor attaches a named profile to a program at exec time through an LSM hook. Rules inside the profile allow file paths, network families, and capabilities. Anything not listed is denied in enforce mode and logged in complain mode. The kernel stores the profile attachment in the task security blob, and user-space tools such as apparmor_parser and aa-status load and report profiles. Because rules use paths, mount layout matters. Path-based profiles are easier to read than label-based policies but less precise when paths change. Compare with SELinux in Linux-Security-Comparison.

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

- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation) — AppArmor Project. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [SELinux Project documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. 2026. Accessed 2026-11-25.
- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
