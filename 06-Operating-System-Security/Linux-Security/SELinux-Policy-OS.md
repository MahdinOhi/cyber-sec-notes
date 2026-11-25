---
title: SELinux Policy
aliases:
  - SELinux policy language
  - SELinux booleans and types
tags:
  - linux
  - mac
  - selinux
  - policy
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SELinux Policy

> [!info]+ Key idea
>
> An SELinux policy is a compiled set of type-enforcement rules, transitions, and constraints. It defines which domains may access which types and under which conditions, and it is loaded into the kernel at boot.

## Introduction and purpose

The SELinux policy is the rule set that the security server consults. Without a policy, labels have no meaning. Writing and tuning policy is the practical work of SELinux administration.

Most administrators use a distribution-provided policy and make small adjustments: set file contexts, toggle booleans, and add narrow modules for custom applications. Writing a full policy from scratch is rare and complex.

## Internal operation

### Policy language elements

- Types: categories for processes and objects. `httpd_t` is a process type; `httpd_config_t` is a file type.
- Attributes: groups of types, used to write rules that apply to many types.
- Allow rules: `allow source target:class permission;`. For example, `allow httpd_t httpd_config_t:file { read getattr };`.
- Type transitions: `type_transition source target:process new_type;` decides the label of a child process.
- Role rules: control which types a role may enter.
- Constraints: extra conditions on permissions.
- Booleans: named switches that turn conditional rules on or off.

Classes represent object kinds such as `file`, `dir`, `socket`, `process`, and `capability`. Permissions are class-specific, such as `read`, `write`, `connect`, or `bind`.

### Compilation and loading

Policy source is compiled with `checkmodule` and `semodule_package` into a binary policy module. `semodule -i` installs it. The active policy lives under `/etc/selinux/<name>/policy` and is loaded by the kernel at boot.

Booleans are changed at run time with `setsebool -P`, where `-P` makes the change persistent by rewriting the policy. `getsebool -a` lists them.

### File contexts

File context rules map paths to types. They are stored in `/etc/selinux/<name>/contexts/files/file_contexts`. A rule may contain regular expressions. `restorecon` applies the rules to a path, using `matchpathcon` to look up the expected label.

```mermaid
flowchart TD
    A["Administrator edits a custom application"] --> B["Write a type and allow rules"]
    B --> C["Compile with checkmodule"]
    C --> D["Package with semodule_package"]
    D --> E["Install with semodule -i"]
    E --> F["Kernel loads module into policy"]
    G["Set file contexts with semanage fcontext"] --> H["Apply with restorecon"]
    H --> I["Process and files now have intended labels"]
```

### Decision process for a denial

When a denial occurs, the kernel logs an AVC message containing the source context, target context, object class, and permissions. `audit2why` explains whether a boolean, a missing type, or a missing allow rule caused it. `audit2allow` can generate a rule, but generated rules should be reviewed because they may be broader than necessary.

## Security analysis

### Threats

A policy that allows a confined domain to write system binaries defeats containment. A broad transition rule can give a shell a powerful domain. Unlabeled files get a default type that may be too open.

### Root causes of failure

The usual cause is comparing only Unix permissions and forgetting SELinux. Another is using `audit2allow` blindly, which can turn a single legitimate denial into a wide rule.

### Detection and mitigation

Use `ausearch -m AVC` to inspect denials and `sealert` for analysis. Check contexts with `ls -Z`. Prefer `semanage fcontext` plus `restorecon` over adding allow rules when the target is simply mislabelled.

> [!important]+ Fix labels before rules
>
> Most "SELinux is blocking my app" cases are wrong file labels. Check with `matchpathcon` and fix with `restorecon` before writing new policy.

## Practical implementation

### Read-only policy inspection

```bash
getsebool -a | head -n 20                 # List booleans and current values
semodule -l                               # List installed policy modules
semanage fcontext -l | grep httpd | head  # Find file context rules for a service
matchpathcon /var/www/html/index.html     # Show expected context for a path
seinfo -t httpd_t                         # Show information about a type, if seinfo is installed
```

`getsebool -a` lists all booleans. `semodule -l` lists modules. `semanage fcontext -l` lists context rules. `matchpathcon` prints the expected context without changing files. `seinfo` comes from setools and may need installation. All commands are read-only.

### A Python policy summary script

```python
#!/usr/bin/env python3
'''Count active SELinux booleans without changing them.'''
from pathlib import Path

base = Path("/sys/fs/selinux/booleans")
if not base.is_dir():
    print("booleans interface unavailable")
    raise SystemExit
enabled = disabled = 0
for entry in base.iterdir():
    if entry.is_file():
        try:
            value = entry.read_text(encoding="utf-8").strip()
        except OSError:
            continue
        if value == "1":
            enabled += 1
        else:
            disabled += 1
print("enabled booleans", enabled)
print("disabled booleans", disabled)
```

The script reads boolean values from sysfs. Each file contains 0 or 1. It writes nothing. Verification: compare the total with `getsebool -a | wc -l`.

## Advanced topics

CIL (Common Intermediate Language) is a newer policy language that is more expressive than the classic language. It supports macros and better modularity. Policy developers use `secilc` to compile CIL.

Policy optimisation matters at scale. A large policy increases boot time and cache misses. Attributes help keep rules compact. Enterprise deployments manage policy through configuration management and review generated modules like code.

## Summary

SELinux policy defines types, allow rules, transitions, roles, and booleans. It is compiled into a binary module loaded at boot. File contexts assign labels on disk. Diagnose denials with audit tools and prefer correcting labels over broad allow rules.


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

An SELinux policy is a compiled set of types, allow rules, transitions, roles, constraints, and booleans. The security server consults it when the access vector cache has no decision. File context rules assign types to paths on disk, and restorecon applies them. Booleans switch conditional rules at run time. Denials are logged as AVC records and should be diagnosed by checking labels before adding rules. CIL is the modern policy language. Keep policy modules under version control and review generated rules carefully.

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

- [SELinux Project documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [auditctl(8) — Linux man-pages](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
