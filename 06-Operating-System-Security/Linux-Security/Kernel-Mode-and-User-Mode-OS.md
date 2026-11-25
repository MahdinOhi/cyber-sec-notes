---
title: Kernel Mode and User Mode on Linux
aliases:
  - Kernel mode Linux
  - User mode Linux
  - Privilege rings Linux
tags:
  - linux
  - kernel
  - privilege
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Kernel Mode and User Mode on Linux

> [!info]+ Key idea
>
> The CPU provides at least two privilege levels. Linux runs the kernel in supervisor mode with full hardware access and applications in user mode with restricted access, so a buggy application cannot directly touch memory or devices.

## Introduction and purpose

A modern CPU supports more than one privilege level. On x86 these are called rings. Ring 0 is the most privileged and ring 3 is the least. Linux uses ring 0 for the kernel and ring 3 for ordinary programs. ARM uses exception levels with a similar split. This hardware split is the foundation of operating-system security. Without it, any program could read any memory or reprogram a device.

The purpose is containment. A crash in a user program affects only that program. A bug in a kernel driver can crash or compromise the whole machine. The security boundary is therefore also a reliability boundary.

## Internal operation

### The privilege boundary

The CPU tracks the current privilege level in a control register. Instructions that change memory mappings, disable interrupts, or access devices are privileged. If a user-mode program executes one, the CPU raises a fault and transfers control to the kernel.

User mode cannot read kernel memory. The memory management unit (MMU) enforces this with page-table Permission bits. Kernel pages are marked supervisor-only. A user-mode access to such a page causes a page fault.

```mermaid
flowchart TD
    U["User process, ring 3"] -->|"system call or fault"| G["Gate: syscall instruction or interrupt"]
    G --> K["Kernel handler, ring 0"]
    K --> CHK{"Security checks pass?"}
    CHK -->|"Yes"| OP["Perform privileged operation"]
    CHK -->|"No"| ERR["Return error or signal"]
    OP --> RET["Return to ring 3 with results"]
    ERR --> RET
```

The diagram shows the only legal ways to cross from user mode to kernel mode: a system call, a hardware interrupt, or an exception such as a page fault. This is called controlled entry. There is no general jump from ring 3 into ring 0 code.

### System-call transition details

On x86-64 Linux, a user program places the system-call number in the `rax` register and arguments in `rsi`, `rdx`, `r10`, `r8`, and `r9`. The `syscall` instruction switches to ring 0 and jumps to a handler loaded into a model-specific register at boot. The kernel saves the user registers, runs the handler, checks permissions, and returns with `sysret`. The details are in [[System-Calls-OS]].

### Kernel address-space protections

Several kernel features reduce the damage of a kernel bug:

- Kernel page-table isolation (KPTI) uses separate page tables for user and kernel mode, so user-mode code cannot even map most kernel memory. This mitigates the Meltdown class of hardware attacks.
- Supervisor mode access prevention (SMAP) faults when kernel code accidentally reads user memory.
- Supervisor mode execution prevention (SMEP) faults when kernel code tries to execute user memory.
- Write protection of kernel text marks kernel code read-only.

These controls are hardware features enabled by kernel configuration. They are examined in [[Kernel-Hardening-OS]] and in the memory-protection chapter.

### Loadable kernel modules

A loadable kernel module (LKM) is code inserted into the running kernel. Modules run in ring 0 with full privileges. A malicious or buggy module bypasses every user-space security control. For this reason, module loading is a sensitive operation. Some distributions require modules to be signed, and Secure Boot signing keys are described in the boot-security chapter.

```bash
cat /proc/sys/kernel/modules_disabled   # 0 modules allowed, 1 blocked until reboot
lsmod                                   # List loaded modules (read-only)
cat /proc/cpuinfo | grep -E 'smap|smep' | head -n 2  # Check reported CPU flags
```

`modules_disabled=1` prevents further module loading until reboot. `lsmod` reads `/proc/modules` and is safe. The `grep` on `/proc/cpuinfo` checks CPU flags; flags describe hardware support, not whether Linux enabled the protection. To confirm kernel use of a protection, check the boot command line with `cat /proc/cmdline` and the kernel configuration where available.

## Security analysis

### Threats

- A user-space exploit that gains ring 0 by abusing a kernel bug. This is privilege escalation and defeats all user-space controls.
- A malicious LKM that hooks system calls or hides processes.
- Hardware side channels that leak kernel memory despite software separation, such as Spectre and Meltdown.

### Root cause

The kernel is large and written partly in C, a language without automatic memory safety. A single out-of-bounds write in a driver can become arbitrary code execution in ring 0. The boundary is strong in design but only as strong as kernel code.

### Mitigation

Mitigation has three parts. First, reduce attack surface by unloading unused modules and disabling unused features. Second, harden the kernel with the options in [[Kernel-Hardening-OS]]. Third, apply updates promptly through [[Security-Updates-Linux]]. Detection relies on [[Linux-Audit-Subsystem]] and integrity tools.

> [!important]+ The boundary is enforced by hardware
>
> Software alone cannot keep user mode out of kernel memory. The MMU and the CPU privilege levels do the enforcement. Kernel security settings either enable or configure those hardware features.

## Practical implementation

The following read-only commands verify privilege separation on a lab host.

```bash
id -u                                # Print the effective user ID: 0 means root
cat /proc/self/status | grep -E '^Uid|^CapEff'  # Show real/effective UIDs and capability set
python3 - <<'PY'
import os
print("uid", os.getuid(), "euid", os.geteuid())
try:
    with open("/proc/kcore", "rb") as fh:
        fh.read(1)
    print("unexpected: kernel memory readable")
except PermissionError:
    print("expected: kernel core image denied to user mode")
PY
```

`id -u` prints the effective UID. `/proc/self/status` shows credential fields; `CapEff` is the effective capability set discussed in [[Linux-Capabilities-OS]]. The Python snippet calls `getuid` and `geteuid`, then tries to open `/proc/kcore`, a virtual view of kernel memory. A normal user should receive a permission error. This is a read-only test and does not access kernel memory.

Expected outcome: a non-root user sees a nonzero UID and a denied `/proc/kcore` open. Root may read it, which demonstrates why root processes are part of the trusted computing base.

## Advanced topics

Virtualisation adds another privilege layer. A hypervisor runs below the kernel and uses hardware virtualisation extensions to isolate guest kernels. Containers do not add a new privilege level; they run on the same kernel and rely on namespaces, cgroups, capabilities, and seccomp. This distinction is a common misconception. A container escape is usually a kernel bug or a configuration error, not a break of a hardware boundary.

Research continues on memory-safe kernels and language-based isolation. Rust support in the Linux kernel aims to reduce memory-safety bugs in new drivers. These efforts do not change the ring 0 and ring 3 model; they reduce the chance of a bug inside ring 0.

## Summary

Kernel mode and user mode are hardware-enforced privilege levels. Controlled entries through system calls, interrupts, and faults cross the boundary. Kernel memory is protected by page tables and CPU features. The kernel remains the trusted core, so hardening and patching it protects every other control.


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
- [sysctl / kernel parameters](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Kernel Self-Protection Project](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project) — kernsec. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
