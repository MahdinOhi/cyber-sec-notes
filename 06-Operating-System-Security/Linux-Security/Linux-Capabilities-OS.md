---
title: Linux Capabilities
aliases:
  - POSIX capabilities Linux
  - Linux capability sets
tags:
  - linux
  - privilege
  - access-control
  - kernel
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Capabilities

> [!info]+ Key idea
>
> Linux capabilities split the all-or-nothing power of root into about forty independent units, so a process can be granted only the privilege it needs instead of full superuser rights.

## Introduction and purpose

Traditionally, a process either had UID 0 and could do everything, or it had a non-zero UID and could do very little. That coarse model forced dangerous designs. A program that only needed to bind to port 80 had to run as root.

Capabilities divide root's power into distinct rights. `CAP_NET_BIND_SERVICE` allows binding to low ports. `CAP_CHOWN` allows changing file ownership. `CAP_DAC_OVERRIDE` bypasses file permission checks. A service can receive one capability and remain unprivileged in every other respect. This is least privilege applied inside the kernel.

The mechanism was standardised in POSIX and implemented in Linux since the 2.2 kernel. The current model is documented in `capabilities(7)`.

## Internal operation

### Capability sets

Each process has three capability sets stored in `struct cred`:

- Permitted set: the capabilities the process may use. It is the upper bound.
- Effective set: the capabilities currently active in checks.
- Inheritable set: the capabilities that can pass to a child across `execve`.

A fourth set, the bounding set, is a system-wide limit inherited by children and cannot be regained once removed. Ambient capabilities, added in Linux 4.3, let a non-root process pass capabilities to children without file capabilities.

The kernel checks a capability before a privileged operation. For example, binding to a port below 1024 requires `CAP_NET_BIND_SERVICE` in the effective set. The check is performed by the `capable()` function, which also invokes an LSM hook so that SELinux or AppArmor can override the result.

### Transition rules across execve

When a process calls `execve`, the kernel recomputes capabilities using this formula:

`P'(ambient) = (file is privileged) ? 0 : P(ambient)`
`P'(permitted) = (P(inheritable) & F(inheritable)) | (F(permitted) & P(bounding)) | P'(ambient)`
`P'(effective) = F(effective) ? P'(permitted) : P'(ambient)`
`P'(inheritable) = P(inheritable)`

Here `F` means file capabilities stored in an extended attribute. This formula explains why a binary with file capabilities runs with elevated rights while a normal binary does not. It also explains why removing a capability from the bounding set permanently prevents a child from gaining it through file capabilities.

```mermaid
flowchart TD
    A["Process before execve"] --> B["Old sets: permitted, effective, inheritable, ambient"]
    B --> C["Read file capability xattr and bounding set"]
    C --> D["Compute new permitted set"]
    D --> E["Compute new effective set"]
    E --> F["Install new credentials on task"]
    F --> G["Program starts with exactly these capabilities"]
```

### Root behaviour

A process with effective UID 0 is treated as having all capabilities in its permitted and effective sets, subject to the bounding set. This is why root looks all-powerful. If root drops a capability from the bounding set, it cannot use it even with UID 0. Conversely, a non-root process with one effective capability can perform that one privileged operation.

### File capabilities

File capabilities are stored in the `security.capability` extended attribute. The `setcap` tool writes them and `getcap` reads them. Because the attribute is part of the file, it survives a copy only if the copy preserves extended attributes. This is a common source of confusion when moving binaries between hosts.

## Security analysis

### Threats

- A SUID root binary with broad privileges can be abused if it has a bug. Replacing SUID with file capabilities narrows the privilege to one right.
- A process holding `CAP_SYS_PTRACE` can read another process's memory, which defeats isolation.
- A process holding `CAP_DAC_OVERRIDE` can read files regardless of mode bits.

### Detection and mitigation

Audit capability changes with rules on `capset`. Inventory file capabilities regularly, because an unexpected capability on a writable binary is a privilege-escalation path. See [[Linux-Capability-Audit-Script]].

> [!warning]+ Capabilities and root interact
>
> Changing a file's owner or mode can clear its file capabilities. Always verify with `getcap` after a package update or a file copy.

## Practical implementation

### Viewing capabilities

```bash
capsh --print                                   # Show current capability sets in readable form
cat /proc/self/status | grep '^Cap'              # Show raw capability masks for current process
getcap -r /usr/bin 2>/dev/null | head -n 20      # Recursively list file capabilities under /usr/bin
setcap -v cap_net_bind_service=+ep /path/to/bin  # Verify a file's capability value without changing it
```

`capsh --print` is the readable view from libcap. `grep '^Cap'` selects the raw masks. `getcap -r` walks a directory tree; redirecting stderr hides permission errors on normal files. `setcap -v` only verifies, so it is read-only. Do not run `setcap` without `-v` on the host.

### A read-only capability inventory script

```bash
#!/usr/bin/env bash
# List files with capabilities and flag those writable by group or other.
set -uo pipefail
getcap -r /usr/bin /usr/sbin /usr/local/bin 2>/dev/null |
while IFS= read -r line; do
    path="${line%% *}"
    perms=$(stat -c '%A' "$path" 2>/dev/null || echo unknown)
    case "$perms" in
        *w*w*) echo "REVIEW $path $perms" ;;
        *)     echo "OK     $path $perms" ;;
    esac
done
```

The loop reads `getcap` output. `${line%% *}` keeps the text before the first space, which is the path. `stat -c '%A'` prints symbolic permissions. The `case` pattern looks for two write positions beyond the owner, a rough indicator of a risky file; it is a heuristic, not a proof. The script changes nothing.

Verification: run `getcap -r /usr/bin` manually and compare the file list. Investigate any `REVIEW` line with [[Linux-Permission-Audit-Script]].

## Advanced topics

Ambient capabilities solve a practical problem: a process started by an unprivileged launcher can pass a capability to its children across exec without file capabilities. They are inherited only when both file inheritable and ambient bits are set, as the formula shows.

Namespaces change capability meaning. `CAP_SYS_ADMIN` inside a user namespace grants administrative rights over resources owned by that namespace but not over the initial namespace. This is the basis of unprivileged containers, discussed in [[Linux-Namespaces-OS]].

Performance is not a concern because a capability check is a bitmask test in the credential, though LSM adds a hook call.

## Summary

Capabilities replace the single root privilege with about forty specific rights. Permitted, effective, inheritable, bounding, and ambient sets control how rights are used and passed across exec. File capabilities store rights on executables. Use them to run services with minimal privilege and audit them regularly.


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

- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
