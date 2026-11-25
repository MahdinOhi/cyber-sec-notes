---
title: Linux Security Architecture
aliases:
  - Linux OS Security Architecture
  - Linux security model
tags:
  - linux
  - operating-system
  - security
  - architecture
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Security Architecture

> [!info]+ Key idea
>
> Linux security is built from layered mechanisms: a privileged kernel that mediates all resource access, per-process credentials, discretionary file permissions, mandatory access control through Linux Security Modules, and user-space tools for authentication, logging, and hardening.

## Introduction and purpose

Linux is a multi-user operating system. Many processes and many users share one machine. The operating system must keep them separated. It must decide which process may read a file, send a packet, or change a setting. The collection of mechanisms that makes these decisions is the Linux security architecture.

Understanding the architecture matters because no single control protects a Linux system. File permissions, process credentials, capabilities, mandatory access control, the firewall, the audit system, and patch management each cover part of the problem. A student who understands how the pieces fit together can reason about a security failure instead of memorising commands.

The design follows a simple rule. The kernel is the trusted core. Everything else is untrusted, including programs that run as root in user space. The kernel owns every resource and checks every request. User-space tools only change the rules that the kernel enforces. This idea is called a reference monitor (an abstract component that mediates all access between subjects and objects). Root AGENTS describes the general model in `01-Networking-Fundamentals` and `02-System-Security`; this note focuses on how Linux implements it.

## Layered architecture

The architecture can be viewed as four layers. Each layer passes requests downward, and each layer can refuse a request.

1. User space: shells, applications, daemons, and administrative tools. They issue system calls, which are controlled entry points into the kernel.
2. System-call interface: the boundary between untrusted programs and the trusted kernel. On x86-64 Linux this uses the `syscall` instruction.
3. Kernel core: process management, memory management, the virtual file system, the network stack, and the Linux Security Modules (LSM) framework.
4. Hardware: the CPU, memory management unit, and devices. Hardware features such as privilege rings and the no-execute bit support the software controls.

```mermaid
flowchart TD
    U["User applications and shells"] --> SC["System call interface"]
    A["Administrative tools: sudo, nft, setenforce"] --> KCF["Kernel configuration and LSM hooks"]
    SC --> CORE["Kernel core: VFS, networking, scheduling"]
    KCF --> CORE
    CORE --> LSM["LSM mandatory access checks"]
    LSM --> DEC{"Allowed?"}
    DEC -->|"Yes"| HW["Hardware and kernel objects"]
    DEC -->|"No"| DENY["Return EACCES or EPERM"]
```

The diagram shows that an access request travels through several checks. Discretionary checks (owner, group, other permissions) run first. Mandatory checks through LSM run after. If any layer refuses, the operation fails with an error such as `EACCES` (permission denied) or `EPERM` (operation not permitted).

### The trusted computing base

The trusted computing base (TCB) is the set of components that must be correct for security to hold. On Linux the TCB includes the kernel, loadable kernel modules, the initial RAM disk (initramfs), and privileged user-space programs. A flaw in any TCB component can defeat all higher controls. This is why kernel hardening and secure boot matter: they protect the very code that enforces every other rule.

## Key mechanisms and how they interact

The following mechanisms appear throughout this chapter. Each has a dedicated note.

| Mechanism | Question it answers | Primary note |
|---|---|---|
| Process credentials | Who is the requester? | [[Process-Credentials-Linux-OS]] |
| Unix file permissions | May this user read or write this file? | `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` |
| Capabilities | May this root process perform this privileged action? | [[Linux-Capabilities-OS]] |
| PAM | How is a user authenticated? | [[PAM-Authentication-OS]] |
| LSM and SELinux or AppArmor | May this labelled process touch this labelled object even if Unix permissions allow it? | [[LSM]], [[SELinux-Architecture-OS]], [[AppArmor-Architecture-OS]] |
| Netfilter | May this packet enter, leave, or pass through? | [[Netfilter-OS]] |
| Audit | What happened, and who did it? | [[Linux-Audit-Subsystem]] |
| Namespaces and cgroups | What can this container see and consume? | [[Linux-Namespaces-OS]], [[Cgroups-OS]] |
| seccomp | Which system calls may this process use? | [[Seccomp-OS]] |

These controls are cumulative. A process must pass all of them. For example, a web server process may own its configuration file (discretionary access), still be blocked by AppArmor (mandatory access), and be limited by seccomp to a small set of system calls.

### The two security models

Linux first inherited discretionary access control (DAC). In DAC, the owner of a resource decides who may access it. This is flexible but weak against a compromised root process, because root can override owner decisions.

Linux added mandatory access control (MAC) through LSM. In MAC, an administrator-defined policy decides access, and no user, not even root, can ignore it. SELinux and AppArmor are the two widely used MAC systems. The difference is important and is developed in [[Linux-Security-Comparison]].

## Security analysis

### Threats addressed

- Unauthorised file access: stopped by credentials and DAC, and limited further by MAC.
- Privilege abuse: limited by capabilities, sudo policies, and privilege dropping.
- Network exposure: limited by Netfilter and service hardening.
- Lateral movement inside a host: limited by namespaces, cgroups, and MAC.
- Undetected intrusion: addressed by audit and centralised logging.

### Root causes of failure

Security failures usually come from misconfiguration, not from a broken kernel. Common causes are weak passwords, overly broad sudo rules, unnecessary listening services, missing patches, and disabled MAC. The kernel provides the mechanisms; the administrator must configure them correctly.

> [!warning]+ Root is not all-powerful under MAC
>
> A process with effective UID 0 can read any file that DAC protects. It still cannot bypass an enforcing SELinux or AppArmor policy, and it cannot use a capability it has dropped. Do not assume root means unrestricted.

### Detection and mitigation

Detection uses [[Linux-Audit-Subsystem]], [[Journald]], and [[Linux-Security-Monitoring]]. Mitigation uses [[Kernel-Hardening-OS]], [[Service-Hardening-OS]], and [[Security-Updates-Linux]]. Defence in depth means applying several layers so that the failure of one does not expose the system.

## Practical implementation

The commands below give a quick inventory of the layers on a lab host. Run them with a normal account where possible. Commands that read `/proc` and `/sys` are read-only.

```bash
uname -r                       # Print the running kernel version
cat /proc/sys/kernel/randomize_va_space   # Read ASLR setting (0 off, 1 partial, 2 full)
getenforce                     # Report SELinux state on RHEL-family systems
aa-status                      # Report AppArmor state on Debian-family systems
sudo -n -l                     # List the caller's sudo privileges without a password prompt
ss -tulpen                     # List listening TCP and UDP sockets with owning process
systemctl list-units --type=service --state=running  # List active services
```

Each command is read-only. `uname -r` prints the kernel release and helps match a security notice to the running version. Reading `randomize_va_space` checks address-space layout randomisation. `getenforce` and `aa-status` report which MAC system is active. `sudo -n -l` fails quietly instead of prompting when credentials are missing, which is safe in scripts. `ss -tulpen` shows `-t` TCP, `-u` UDP, `-l` listening, `-p` process, `-e` extended, and `-n` numeric output; numeric output avoids slow name resolution. The `systemctl` query lists running units so that unnecessary services can be found.

### A read-only inventory script

The following Bash script collects a basic security posture report. It never modifies the system. Save it as `security_inventory.sh`, then run `bash security_inventory.sh`.

```bash
#!/usr/bin/env bash
# Read-only Linux security posture inventory for a lab host.
set -uo pipefail

echo "Kernel: $(uname -r)"
echo "Hostname: $(hostname)"
echo "ASLR: $(cat /proc/sys/kernel/randomize_va_space 2>/dev/null || echo unknown)"
echo "Listening sockets:"
ss -tulpen 2>/dev/null | head -n 20
echo "Sudo rules for current user:"
sudo -n -l 2>/dev/null || echo "no passwordless sudo or sudo not installed"
echo "MAC status:"
if command -v getenforce >/dev/null 2>&1; then getenforce; fi
if command -v aa-status >/dev/null 2>&1; then aa-status --enabled 2>/dev/null && echo "AppArmor enabled"; fi
echo "Last 5 audit-tagged events (if auditd is present):"
if command -v ausearch >/dev/null 2>&1; then ausearch -m USER_LOGIN -ts recent 2>/dev/null | tail -n 5; fi
```

`set -uo pipefail` makes unset variables and pipeline failures visible without exiting on every non-zero status, which is useful for an inventory that tolerates missing tools. Each optional command is guarded by `command -v` and `|| echo`, so the script works on systems that lack a tool. `head -n 20` limits output. `ausearch -m USER_LOGIN -ts recent` reads recent login events; it is read-only.

Verification: compare the output with the host documentation. If `ASLR` is `0`, note it as a finding. If unexpected listening sockets appear, investigate with [[Linux-Security-Monitoring]].

## Advanced topics

Enterprise Linux security adds central policy, remote logging, and compliance scanning. [[OpenSCAP]] and [[CIS-Benchmarks-Linux]] turn the architecture into measurable settings. Containers add another layer by combining [[Linux-Namespaces-OS]], [[Cgroups-OS]], and [[Seccomp-OS]]. The kernel self-protection project described in [[Kernel-Hardening-OS]] hardens the TCB itself.

The main limitation is complexity. More controls mean more configuration and more chances for error. A small, well-understood set of controls is safer than a large, poorly understood set. Record decisions and verify them regularly.

## Summary

Linux security is a stack of independent checks around a trusted kernel. Credentials identify the caller, DAC and MAC decide access, capabilities and seccomp restrict privileges and system calls, Netfilter controls network traffic, and audit records events. No single control is sufficient. Understand the stack, configure each layer, and verify the result.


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

- [Linux Security Modules: General Security Hooks for Linux](https://www.kernel.org/doc/html/latest/security/lsm.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [credentials(7) — Linux man-pages](https://man7.org/linux/man-pages/7/credentials.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [syscalls(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/syscalls.2.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST. 2008. Accessed 2026-11-25.
- [CIS Benchmarks — Linux](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. 2026. Accessed 2026-11-25.
- [MITRE ATT&CK — Linux techniques](https://attack.mitre.org/operating-systems/Linux/) — MITRE. 2026. Accessed 2026-11-25.
