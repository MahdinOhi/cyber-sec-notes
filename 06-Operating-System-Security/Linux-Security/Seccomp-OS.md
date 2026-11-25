---
title: Seccomp on Linux
aliases:
  - seccomp-bpf
  - secure computing mode
tags:
  - linux
  - kernel
  - sandbox
  - syscalls
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Seccomp on Linux

> [!info]+ Key idea
>
> Seccomp restricts the system calls a thread may make. In filter mode, a classic BPF program runs on each syscall and returns allow, errno, kill, or trace, so a compromised process cannot reach calls it does not need.

## Introduction and purpose

Most programs use a small subset of the hundreds of available system calls. A bug that reaches an unused call is still exploitable unless the call is blocked. Seccomp (secure computing mode) removes that possibility by filtering calls before the kernel dispatches them.

Browsers, containers, and systemd services use seccomp to reduce attack surface. It is a defence against unknown bugs because it limits the interface, not a specific vulnerability.

## Internal operation

### Modes

- Strict mode: only `read`, `write`, `exit`, and `sigreturn` are allowed. Rarely used because it is too limiting.
- Filter mode: a user supplies a classic BPF program that decides each call. This is the mode used in practice.

### Filter evaluation

A filter is installed with `seccomp(SECCOMP_SET_MODE_FILTER, flags, prog)` or through `prctl(PR_SET_SECCOMP)`. Once installed, it cannot be removed. By default filters apply to the calling thread; `SECCOMP_FILTER_FLAG_TSYNC` applies them to all threads.

On each syscall, the kernel runs the BPF program with a `seccomp_data` structure containing the syscall number, architecture, instruction pointer, and up to six arguments. The program returns an action:

- `SECCOMP_RET_ALLOW`: proceed.
- `SECCOMP_RET_ERRNO`: return a chosen error.
- `SECCOMP_RET_KILL_THREAD` or `SECCOMP_RET_KILL_PROCESS`: terminate.
- `SECCOMP_RET_TRAP`: deliver SIGSYS.
- `SECCOMP_RET_TRACE`: notify a tracer.

```mermaid
flowchart TD
    A["Thread issues system call"] --> B{"No new privs set or root?"}
    B -->|"No"| C["Install or use denied"]
    B -->|"Yes"| D["Run seccomp BPF filter"]
    D --> E{"Verdict"}
    E -->|"ALLOW"| F["Normal syscall dispatch"]
    E -->|"ERRNO"| G["Return error to user"]
    E -->|"KILL"| H["Terminate process"]
    E -->|"TRAP"| I["Deliver SIGSYS"]
```

### Multiple filters

Several filters can be stacked. Each is run in reverse order of installation, and the most restrictive verdict wins. A process can add restrictions but never remove them. This property makes seccomp safe for layered sandboxes.

### no_new_privs

To install a filter without `CAP_SYS_ADMIN`, a thread must set `PR_SET_NO_NEW_PRIVS`. This flag prevents later exec from granting privilege through SUID or file capabilities. It is the safety condition that makes unprivileged seccomp possible.

## Security analysis

### Threats addressed

Seccomp limits kernel attack surface. If a browser renderer is compromised, the attacker cannot use calls such as `ptrace`, `mount`, or `keyctl` if the filter blocks them.

### Root causes of failure

A filter that is too strict breaks legitimate libraries, especially when malloc or locale code uses unexpected calls. A filter that is too loose provides little protection. Tracing and emulation add complexity.

### Detection and mitigation

Check `/proc/<pid>/status` fields `Seccomp` and `NoNewPrivs`. Audit SECCOMP events through the audit subsystem. Use libseccomp to build filters rather than hand-writing BPF.

> [!warning]+ Seccomp is not an access-control policy
>
> It controls which calls may run, not which files may be read. Combine it with LSM, namespaces, and capabilities.

## Practical implementation

### Read-only inspection

```bash
grep -E '^Seccomp|^NoNewPrivs' /proc/self/status    # Current process seccomp state
cat /proc/self/status | grep -E '^Seccomp'          # 0 disabled, 1 filter, 2 strict
auditctl -l | grep -i seccomp                      # Check for seccomp audit rules
```

`Seccomp` mode 2 means strict, which is rare. All commands are read-only.

### A libseccomp-style Python demonstration

Python does not ship libseccomp bindings by default. The following script checks state only and does not install a filter, keeping it safe and portable.

```python
#!/usr/bin/env python3
'''Report seccomp mode from /proc/self/status.'''
from pathlib import Path

status = Path("/proc/self/status").read_text(encoding="utf-8")
for line in status.splitlines():
    if line.startswith("Seccomp:") or line.startswith("NoNewPrivs:"):
        key, _, value = line.partition(":")
        print(key.strip(), value.strip())
```

This is a read-only observer. To install a filter in a lab, use a compiled C program with libseccomp or `seccomp-tools`; always test in an isolated VM because a bad filter can terminate the process.

### Example C filter skeleton

```c
/* Educational skeleton: allow read, write, exit, exit_group; errno everything else. */
#include <seccomp.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(void) {
    scmp_filter_ctx ctx = seccomp_init(SCMP_ACT_ERRNO(EPERM));
    if (!ctx) return EXIT_FAILURE;
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(read), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(write), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit), 0);
    seccomp_rule_add(ctx, SCMP_ACT_ALLOW, SCMP_SYS(exit_group), 0);
    if (seccomp_load(ctx) < 0) { seccomp_release(ctx); return EXIT_FAILURE; }
    write(1, "filter active\n", 14);
    seccomp_release(ctx);
    return 0;
}
```

`seccomp_init` sets a default action of errno. `seccomp_rule_add` adds allow rules for four calls. `seccomp_load` installs the filter permanently. Compile with `gcc -o demo demo.c -lseccomp` in a lab VM. This program is intentionally minimal and does not access files or network.

## Advanced topics

Userspace notification lets a monitor process decide certain syscalls on behalf of the filtered process, enabling fine-grained policy. This adds complexity and a new trust component.

eBPF-based security tools can attach at different points than seccomp. The two are complementary: seccomp limits syscall reach, while LSM controls object access.

## Summary

Seccomp filters system calls with a classic BPF program evaluated on every call. Verdicts include allow, errno, kill, and trap. Filters are permanent and stack restrictively, and unprivileged use requires `no_new_privs`. Combine seccomp with LSM and namespaces for defence in depth.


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

Seccomp filters system calls with a classic BPF program evaluated on every call. Filters are permanent and stack restrictively, with the most restrictive verdict winning. Verdicts include allow, errno, thread or process kill, trap, and trace. Unprivileged installation requires PR_SET_NO_NEW_PRIVS, which also prevents later privilege gain through exec. Use libseccomp to construct filters and test in a lab because a wrong verdict can terminate the process immediately.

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

- [seccomp — secure computing mode](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Namespaces in operation](https://www.kernel.org/doc/html/latest/admin-guide/namespaces/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-190: Application Container Security Guide](https://doi.org/10.6028/NIST.SP.800-190) — NIST. 2017. Accessed 2026-11-25.
