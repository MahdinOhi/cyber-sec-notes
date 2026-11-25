---
title: Privilege Dropping on Linux
aliases:
  - dropping privileges Linux
  - setuid privilege drop
tags:
  - linux
  - privilege
  - process
  - secure-programming
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Privilege Dropping on Linux

> [!info]+ Key idea
>
> Privilege dropping is the practice of permanently removing rights that a process no longer needs. On Linux it means clearing saved user IDs, bounding and effective capabilities, and removing privileged file descriptors before handling untrusted input.

## Introduction and purpose

Programs often start with more privilege than they need. A network daemon may bind to a low port as root, then handle untrusted requests. Keeping root while parsing input is dangerous: any bug becomes root-level compromise. Privilege dropping removes the extra rights after the privileged setup step.

The principle is least privilege in time. A process uses privilege only for the short initial phase, then discards it permanently so that a later bug cannot regain it.

## Internal operation

### The credential fields that must change

A full drop on Linux must address:

- Real, effective, saved, and filesystem user and group IDs.
- All capability sets, especially effective, permitted, and bounding.
- Ambient capabilities.
- Supplementary groups.
- LSM labels, if a policy transition is intended.

Dropping only the effective UID is insufficient. If the saved UID remains zero, the process can call `seteuid(0)` again. This is the classic mistake.

### The system calls

- `setresuid(ruid, euid, suid)` sets all three user IDs in one atomic call.
- `setresgid(rgid, egid, sgid)` does the same for groups.
- `setgroups(0, NULL)` clears supplementary groups.
- `prctl(PR_CAPBSET_DROP, cap)` removes a capability from the bounding set.
- `capset` adjusts effective, permitted, and inheritable sets.
- `prctl(PR_SET_NO_NEW_PRIVS, 1)` prevents later gain of privilege through exec.

The order matters. Drop bounding capabilities and groups before changing IDs, because after the UID change the process may lose the right to do so.

```mermaid
flowchart TD
    A["Process starts with privilege"] --> B["Bind port or read protected file"]
    B --> C["Drop bounding capabilities with prctl"]
    C --> D["Clear supplementary groups"]
    D --> E["setresgid and setresuid to unprivileged ID"]
    E --> F["Adjust capability sets with capset"]
    F --> G["Set no_new_privs"]
    G --> H["Process handles untrusted input with minimal rights"]
```

### Interaction with execve

`execve` can grant privilege through a SUID bit or file capabilities. Setting `no_new_privs` with `prctl` disables that. This is important after a drop: without it, a later exec of a SUID binary could restore privilege. The formula for capability recomputation is in [[Linux-Capabilities-OS]].

### Other resources

A privileged process may hold open file descriptors to sensitive files. Closing them before the drop prevents a later bug from using them. Similarly, a process should drop filesystem roots and change its working directory to a safe path.

## Security analysis

### Threats addressed

A remote code execution bug in a daemon that has dropped privileges yields only an unprivileged shell. This turns a critical incident into a contained one.

### Root cause of failure

Incomplete drops are the usual problem. Developers forget the saved UID, the bounding set, or ambient capabilities. Each forgotten field is a path back to privilege.

### Detection and mitigation

Inspect a running daemon's status file after startup. Verify all ID fields and capability masks. Audit rules on `setuid` and `capset` can record changes.

> [!note]+ Containers also drop privileges
>
> Container runtimes apply capability drops, seccomp filters, and namespace isolation. Those mechanisms are described in [[Linux-Capabilities-OS]], [[Seccomp-OS]], and [[Linux-Namespaces-OS]].

## Practical implementation

### Verifying a dropped process

```bash
ps -eo pid,user,euid,comm | grep nginx     # Find the daemon process
sudo cat /proc/<pid>/status | grep -E '^Uid|^Gid|^Cap(Prm|Eff|Bnd)|^NoNewPrivs'
```

Replace `<pid>` with the value from the first command. `NoNewPrivs` shows whether the flag is set. The commands are read-only.

### A demonstrative C program

```c
/* Educational example: drop root privileges completely, then verify. */
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/prctl.h>
#include <sys/capability.h>

static void die(const char *msg) { perror(msg); exit(1); }

int main(void) {
    /* Remove every capability from the bounding set first. */
    for (int c = 0; c <= CAP_LAST_CAP; c++) {
        if (prctl(PR_CAPBSET_DROP, c, 0, 0, 0) != 0) die("PR_CAPBSET_DROP");
    }
    if (setgroups(0, NULL) != 0) die("setgroups");
    if (setresgid(65534, 65534, 65534) != 0) die("setresgid");
    if (setresuid(65534, 65534, 65534) != 0) die("setresuid");
    if (prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0) != 0) die("no_new_privs");
    printf("now uid=%d euid=%d\n", getuid(), geteuid());
    return 0;
}
```

This program is intentionally simple and safe. UID 65534 is the conventional `nobody` account. The loop drops all bounding capabilities. `setgroups(0, NULL)` clears supplementary groups. `setresgid` and `setresuid` set real, effective, and saved IDs together, so no path back to root remains. `PR_SET_NO_NEW_PRIVS` blocks later privilege gain. Compile with `gcc -o drop drop.c -lcap` on a lab VM and run it as root inside the VM. It does not modify the host.

Expected output: `now uid=65534 euid=65534`. Verification: run `id` after the program in a shell won't reflect the change because the child exits; instead run a long-lived variant and inspect `/proc/<pid>/status`.

## Advanced topics

Modern service managers can drop privileges declaratively. systemd units use `User=`, `Group=`, `CapabilityBoundingSet=`, `AmbientCapabilities=`, `NoNewPrivileges=`, `ProtectSystem=`, and `PrivateTmp=`. This is safer than ad-hoc code because the settings are visible and testable. See [[Service-Hardening-OS]].

File capabilities offer an alternative to a SUID binary. A binary with only `CAP_NET_BIND_SERVICE` can bind a low port without starting as full root, which reduces the amount of privilege to drop.

## Summary

Privilege dropping removes rights permanently after setup. Clear bounding capabilities, groups, and all ID fields, then set `no_new_privs`. Verify the result in `/proc/<pid>/status`. Dropping only the effective UID leaves a saved-ID path back to root and is not sufficient.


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
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [sudoers(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
