---
title: Sudo Architecture
aliases:
  - sudo internals
  - sudoers policy engine
tags:
  - linux
  - authorization
  - privilege
  - sudo
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Sudo Architecture

> [!info]+ Key idea
>
> sudo is a set-user-ID root program that reads the sudoers policy, authenticates the caller, and then executes a command with controlled privileges. Its value comes from running one command with elevated rights instead of opening a full root shell.

## Introduction and purpose

Administrators need to run privileged commands, but sharing the root password gives every user full and untraceable power. sudo (superuser do) solves this. A user runs `sudo <command>` and sudo checks a policy. If allowed, the command runs as root or another target user, and the event is logged with the invoking user's name.

The design goal is accountability and least privilege. Each privileged action is attributed to a person, and the policy can limit exactly which commands may run.

## Internal operation

### The set-user-ID bootstrap

The sudo binary is owned by root and has the SUID bit set. When a normal user executes it, the kernel sets its effective UID to root at `execve`. sudo then parses `/etc/sudoers`, authenticates the caller, and decides whether to run the command. This bootstrap is the only privileged step; everything else is policy logic in user space running as root.

Because sudo itself is a root process, bugs in sudo are serious. The program is deliberately small and carefully audited.

### Policy evaluation

The sudoers file defines users, hosts, target users, and commands. A simplified rule has this form:

`alice ALL=(root) /usr/bin/systemctl restart nginx`

The fields mean: user `alice`, on any host, may run as root, the command `/usr/bin/systemctl restart nginx`. Command names are matched by path, so using absolute paths in policy avoids `PATH` hijacking.

sudo reads the policy with `sudoers` plugin. Modern versions support plugins for LDAP and other sources. The evaluation steps are:

1. Find matching rules for user and host.
2. Check whether the requested command matches an allowed command specification.
3. Apply defaults such as `env_reset` and `secure_path`.
4. Authenticate the caller using PAM, unless `NOPASSWD` applies.
5. Record the event.
6. Fork and execute the command with the target credentials.

```mermaid
flowchart TD
    A["User runs sudo command"] --> B["SUID binary gains euid root"]
    B --> C["Parse /etc/sudoers and plugins"]
    C --> D{"Command allowed for user and host?"}
    D -->|"No"| E["Deny and log"]
    D -->|"Yes"| F["Apply Defaults: env_reset, secure_path"]
    F --> G{"NOPASSWD set?"}
    G -->|"No"| H["Authenticate via PAM"]
    G -->|"Yes"| I["Skip password prompt"]
    H --> F2{"Auth OK?"}
    F2 -->|"No"| E
    F2 -->|"Yes"| J["Log event"]
    I --> J
    J --> K["Execute command as target user"]
```

### Environment handling

`env_reset` clears most environment variables before running the command. `secure_path` fixes the `PATH` used for command lookup. These defaults stop a user from injecting a malicious library path or a fake command earlier in `PATH`. The `env_keep` list can preserve selected variables.

### Logging and timestamps

sudo writes to syslog or Journald with the invoking user, target user, working directory, and command. A per-user timestamp file allows a short grace period so that a user does not retype a password for every command. `sudo -k` invalidates that timestamp.

### Credential caching and plugins

The `timestamp_type` option selects how the grace period is stored. Plugins extend policy, authentication, and event logging. The I/O logging plugin can record a full session, which is powerful but creates sensitive data that must be protected.

## Security analysis

### Threats

- An overly broad rule such as `ALL=(ALL) ALL` gives full root.
- `NOPASSWD` on a shell or editor allows trivial escalation, because editors can spawn shells.
- Wildcards in command arguments can be exploited if a program accepts unexpected options.

### Root cause of failure

The most common failure is granting a command that has a shell escape. Tools such as editors, pagers, and interpreters can run arbitrary commands from inside themselves. Granting them is equivalent to granting root.

### Detection and mitigation

Review sudoers with `sudo -l -U <user>` and audit changes to `/etc/sudoers`. Use `visudo` for editing because it checks syntax before saving. See [[Linux-Security-Configuration-Audit]].

> [!warning]+ Never grant NOPASSWD to an editor or shell
>
> An editor started as root can execute a shell. The policy rule then grants unrestricted root despite looking narrow.

## Practical implementation

### Reading sudo policy safely

```bash
sudo -n -l                           # List current user's privileges without prompting
sudo -l -U alice                     # List privileges for user alice, needs root
visudo -c -f /etc/sudoers            # Check sudoers syntax without editing
grep -R 'NOPASSWD' /etc/sudoers.d/    # Find rules that skip authentication
```

`-n` is non-interactive and safe in scripts. `-U` names a user and needs administrative rights. `visudo -c` checks syntax; `-f` selects a file. `grep -R` scans drop-in files where broad rules often hide. All commands are read-only.

### A Python sudoers rule summariser

```python
#!/usr/bin/env python3
'''Flag broad or risky sudoers rules without modifying them.'''
from pathlib import Path

files = [Path("/etc/sudoers")]
dropin = Path("/etc/sudoers.d")
if dropin.is_dir():
    files.extend(p for p in sorted(dropin.iterdir()) if p.is_file())
for path in files:
    try:
        lines = path.read_text(encoding="utf-8", errors="replace").splitlines()
    except PermissionError:
        print("read denied:", path)
        continue
    for number, line in enumerate(lines, 1):
        stripped = line.strip()
        if not stripped or stripped.startswith("#"):
            continue
        if "NOPASSWD" in stripped or " ALL" in stripped and "ALL" in stripped.split("=")[-1]:
            print("REVIEW", path.name, number, stripped[:120])
```

The script reads sudoers files only. It flags lines containing `NOPASSWD` or a broad command specification. The slice `[:120]` limits output length. It is a heuristic and needs human review.

Verification: compare flagged lines with `sudo -l -U <user>` output for the same account.

## Advanced topics

sudo can run commands as a non-root target user, which supports separation of duties. I/O logging records input and output for audit, but stored session data may contain secrets, so retention and encryption matter.

On SELinux systems sudo transitions to a different context for the command, controlled by policy. On systemd hosts sudo events appear in Journald with structured fields. Central logging sends them to a SIEM for correlation.

## Summary

sudo is a SUID root policy engine. It parses sudoers, authenticates through PAM, applies environment protections, logs the event, and executes one command with elevated rights. Keep rules narrow, avoid NOPASSWD for shells and editors, use absolute paths, and audit rules regularly.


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

- [sudoers(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [PAM(8) and pam.conf(5) — Linux man-pages](https://man7.org/linux/man-pages/man8/pam.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [CIS Benchmarks — Linux](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
