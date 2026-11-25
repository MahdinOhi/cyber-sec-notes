---
title: Linux System Calls
aliases:
  - Linux syscall interface
  - System call mechanism Linux
tags:
  - linux
  - kernel
  - syscalls
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux System Calls

> [!info]+ Key idea
>
> System calls are the controlled entry points from user programs into the kernel. Every file, process, network, and credential operation crosses this boundary, and the kernel checks the calling process's credentials at each call.

## Introduction and purpose

An application cannot read a file or create a socket by itself. Those operations touch hardware and shared kernel data structures. The application asks the kernel to do them through a system call (a controlled function-like entry into the kernel). The system-call interface is the most important boundary in an operating system.

The purpose is mediation. Because every privileged operation passes through a system call, the kernel has one place to check credentials, capabilities, mandatory access policy, and resource limits. This is complete mediation in practice.

Linux provides hundreds of system calls. Common examples are `read`, `write`, `openat`, `fork`, `execve`, `clone`, `socket`, `connect`, `setuid`, and `ptrace`. The authoritative list is in `syscalls(2)`.

## Internal operation

### The fast path on x86-64

1. The user program loads the system-call number into `rax` and up to six arguments into registers.
2. The `syscall` instruction atomically switches to ring 0 and jumps to the entry point stored in a model-specific register.
3. The kernel saves user registers into a `pt_regs` structure on the kernel stack.
4. `do_syscall_64` validates the number and dispatches to the matching handler in the syscall table.
5. The handler performs permission checks using current process credentials, capabilities, and LSM hooks.
6. On success the kernel writes a return value into `rax`; on failure it returns a negative errno such as `-EACCES`.
7. `sysret` restores user state and returns to the next instruction.

The glibc wrapper functions hide this sequence from programmers. A call such as `open()` in C becomes a `syscall` instruction through the wrapper.

```mermaid
flowchart TD
    P["User program calls glibc wrapper"] --> S["syscall instruction, switch to ring 0"]
    S --> SV["Save registers and identify call number"]
    SV --> D["Dispatch to kernel handler"]
    D --> CRED["Check credentials, capabilities, limits"]
    CRED --> LSM["Run LSM security hooks"]
    LSM --> Q{"All checks pass?"}
    Q -->|"Yes"| DO["Perform operation on kernel object"]
    Q -->|"No"| ER["Return negative errno"]
    DO --> RT["Restore user registers and sysret"]
    ER --> RT
    RT --> P
```

The two check stages matter. Credential checks implement Unix rules, such as "only the owner may change this file's mode". LSM hooks implement mandatory policy. Both must pass.

### Return values and errors

Linux returns `-1` from the C wrapper on failure and sets `errno`. In the kernel the handler returns a negative error number. `strace` shows the symbolic name. Students often confuse `EACCES` ( DAC denied ) with `EPERM` ( operation not permitted, often capability or policy related ). The distinction helps diagnose failures.

### System-call tables and architectures

Each architecture has its own syscall table and numbering. x86-64 calls use the native table; 32-bit compatibility calls use a different table. The `audit` subsystem records calls by number, so a 64-bit and a 32-bit process can produce different records for the same logical operation. This matters in [[Linux-Audit-Subsystem]].

### Seccomp and filtered system calls

Seccomp (secure computing mode) attaches a filter to a thread. On every system call, the kernel runs the filter first. A filter can allow, deny, or return a specific errno. A denied call never reaches the normal handler. This is how browsers and containers reduce attack surface, and it is explained in [[Seccomp-OS]].

```mermaid
flowchart TD
    A["System call from thread"] --> B{"Seccomp filter attached?"}
    B -->|"No"| C["Normal syscall dispatch"]
    B -->|"Yes"| D["Run classic BPF filter program"]
    D --> E{"Filter verdict"}
    E -->|"ALLOW"| C
    E -->|"ERRNO or KILL"| F["Blocked before kernel handler"]
```

## Security analysis

### Threats

- Abuse of a powerful call such as `ptrace` to inject code into another process.
- Use of `openat` on sensitive paths after a path-traversal bug.
- Exploitation of a kernel bug reachable through a rarely used call.

### Defensive controls

Seccomp limits which calls a process may use. Capabilities limit what a privileged call may change. LSM limits which objects a call may touch. Audit records sensitive calls. Layered together, these controls turn a broad interface into a narrow one.

> [!note]+ Not every kernel entry is a system call
>
> Interrupts, faults, and `vdso` functions also cross the boundary. The vDSO (virtual dynamic shared object) lets user code read the clock without a system call, for speed. It is mapped read-only and is not a security bypass.

## Practical implementation

### Observing system calls with strace

```bash
strace -f -e trace=openat,read,write,setuid -o /tmp/trace.log whoami
grep -E 'setuid|openat' /tmp/trace.log | head -n 20
```

`-f` follows child processes, `-e trace=` selects calls, `-o` writes to a file, and `whoami` is the example command. The `grep` then inspects the log. This is read-only with respect to the system; it only writes a log file in `/tmp`. Use it in a lab because tracing may slow a process.

`strace` uses `ptrace`, which is itself a system call. Hardened systems often restrict `ptrace` through `kernel.yama.ptrace_scope`, described in [[Kernel-Hardening-Sysctl]].

### A Python syscall inventory helper

```python
#!/usr/bin/env python3
'''Print the numeric syscall numbers present in this kernel's headers.'''
import re
from pathlib import Path

header = Path("/usr/include/x86_64-linux-gnu/asm/unistd_64.h")
if not header.exists():
    raise SystemExit("header not present on this system")
text = header.read_text(encoding="utf-8")
pairs = re.findall(r"#define\s+__NR_(\w+)\s+(\d+)", text)
print("discovered", len(pairs), "system calls")
for name, number in pairs[:15]:
    print(number, name)
```

The script reads a header file and extracts `__NR_` definitions with a regular expression. It never calls `ptrace` and never changes state. `Path.read_text` opens the file read-only. The slice `[:15]` keeps output short. If the header path differs on another architecture, the script exits with a clear message.

Verification: the count should match the architecture's header. Compare with `ausyscall --dump` if the audit tools are installed.

## Advanced topics

Performance matters because a system call crosses the boundary twice. Kernel developers reduce overhead with fast paths and with the vDSO. Security features such as seccomp add a filter evaluation to every call, which is why filters are compiled to classic BPF for speed.

Research on syscall filtering shows that a typical desktop program uses a small fraction of the available calls. This supports allow-list filters. The trade-off is maintenance: an update that adds a new call may break a too-strict filter.

## Summary

System calls are the gateway between user programs and kernel services. The kernel dispatches each call, checks credentials, capabilities, and LSM policy, then returns a value or an error. Seccomp can block calls before dispatch. Understanding this flow explains where access decisions happen and where to place controls.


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

- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [seccomp — secure computing mode](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
