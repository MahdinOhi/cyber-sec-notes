---
title: Linux Security Modules Framework
aliases:
  - LSM
  - Linux Security Module framework
tags:
  - linux
  - kernel
  - mac
  - lsm
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Security Modules Framework

> [!info]+ Key idea
>
> The Linux Security Modules framework is a generic kernel layer that lets different mandatory access control policies hook the same security-critical operations, so SELinux and AppArmor can coexist as pluggable policy engines.

## Introduction and purpose

Linux originally had only Unix discretionary access control. The owner of a file decided who could read it. That model cannot express rules such as "a web server may read only its own configuration". To add mandatory access control without committing to one policy, the kernel community created the Linux Security Modules (LSM) framework.

LSM (Linux Security Modules) is not a policy. It is a set of hooks and data structures placed at security-critical points in the kernel. A policy module registers with the framework and supplies functions for those hooks. The kernel calls the hooks before it performs an operation. If a hook denies, the operation fails.

The key benefit is separation. The kernel maintains the hooks. Policy authors write modules. Administrators choose which module to load at boot. This is why SELinux and AppArmor can be alternative implementations on the same kernel.

## Architecture and internal operation

### Hook placement

An LSM hook is a function pointer in a table. Kernel code calls the hook with the objects involved in an operation. For a file open, the relevant objects are the process credential and the inode. For a network send, they are the socket and the destination.

Hooks are placed on paths that must be mediated:

- filesystem: `inode_permission`, `file_open`, `path_rename`, `file_mprotect`
- process: `cred_prepare`, `task_alloc`, `task_setuid`, `bprm_set_creds`
- IPC: `msg_msg_alloc_security`, `shm_associate`
- network: `socket_create`, `socket_bind`, `socket_connect`, `net_send_peer`
- capabilities: `capable`, `capset`
- system: `syslog`, `settime`, `quota_on`

The full list is in `include/linux/lsm_hooks.h` and the kernel documentation. Each hook returns `0` for allow or a negative errno for deny.

### The security blob

A security blob (an opaque data area attached to a kernel object) lets a module store its own label on an object. LSM reserves a pointer in structures such as `struct inode`, `struct task_struct`, and `struct sk_buff`. SELinux uses these pointers for security contexts, such as `system_u:object_r:httpd_config_t:s0`. AppArmor uses them for profile names. The kernel treats the blob as opaque and never interprets it.

```mermaid
flowchart TD
    A["User request: open a file"] --> B["VFS permission check, DAC"]
    B --> C["LSM hook: file_open or inode_permission"]
    C --> D["Hook calls each enabled module"]
    D --> E["SELinux module evaluates its policy"]
    D --> F["AppArmor module evaluates its profile"]
    E --> G{"All modules allow?"}
    F --> G
    G -->|"Yes"| H["Operation proceeds"]
    G -->|"No"| I["Return EACCES and audit denial"]
```

The diagram shows stacking. When several modules are active, each evaluates the request. The operation proceeds only if all allow. This is a fail-closed design.

### Registration and initialisation

Modules register with `security_add_hooks` during early boot. The kernel stores hook lists in a global table. At run time, `security_file_open` iterates the list and calls each function. The order is defined by the `CONFIG_LSM` boot parameter, for example `CONFIG_LSM="lockdown,yama,apparmor"`.

Some modules are "minor" LSMs that provide a single function rather than a full policy. Examples are Yama (which restricts `ptrace`) and Lockdown (which limits kernel modes of access). They stack with a major module such as SELinux or AppArmor.

### The access-control decision

A typical decision combines three inputs:

1. Subject label: the security context of the process, stored in its credential blob.
2. Object label: the context of the file, socket, or other object.
3. Policy rules: the administrator-defined rules loaded into the module.

The module asks its policy whether the subject may perform the requested permission on the object. SELinux uses type enforcement rules such as `allow httpd_t httpd_config_t:file read;`. AppArmor uses path-based rules such as `/etc/nginx/** r,`.

## Security analysis

### Threats addressed

LSM blocks a compromised root process from reaching files and capabilities outside its role. It also limits daemons that listen to the network, reducing the impact of a remote code execution bug.

### Root causes of failure

A common failure is a mislabelled file. If a web server's configuration file carries the wrong SELinux type, the daemon cannot read it even though Unix permissions are correct. Another failure is a permissive policy that allows too much. A third is running with the module in permissive mode, which logs denials but does not enforce them.

### Detection and mitigation

Denials are logged through the audit subsystem. On SELinux the tool `ausearch -m AVC` shows them. On AppArmor, `dmesg` and `journalctl -k` show profile rejections. Use these to correct labels and tighten profiles. See [[SELinux-Policy-OS]] and [[AppArmor-Profiles-OS]].

> [!warning]+ LSM is not a replacement for DAC
>
> LSM checks run after normal permission checks. A process must pass both. Removing Unix permissions because "SELinux will handle it" weakens defence in depth.

## Practical implementation

### Inspecting the active module stack

```bash
cat /sys/kernel/security/lsm            # List active LSM modules in hook order
cat /proc/cmdline                        # Show boot parameters that may select the LSM
dmesg | grep -i 'security' | head -n 20 # Show early boot security messages
```

The first file is read-only and lists names such as `lockdown,yama,apparmor`. `/proc/cmdline` shows boot arguments; look for `security=` or `lsm=`. `dmesg` is read-only, though on some systems it needs root. `grep -i` makes the search case-insensitive.

### A Python LSM state reader

```python
#!/usr/bin/env python3
'''Report the active LSM stack from sysfs without changing any state.'''
from pathlib import Path

path = Path("/sys/kernel/security/lsm")
if not path.exists():
    print("LSM sysfs interface unavailable")
else:
    names = path.read_text(encoding="utf-8").strip().split(",")
    for name in names:
        print("active LSM:", name)
```

`read_text` performs a read-only open. Splitting on commas matches the kernel's output format. If the file is missing, the script reports that instead of failing. This is a safe way to document a host's configuration.

Verification: compare the output with the distribution default. Debian and Ubuntu normally show AppArmor; Fedora and RHEL normally show SELinux alongside `yama` and `lockdown`.

## Advanced topics

LSM hooks are a stable contract but the set of hooks grows as the kernel gains features. New filesystems and network protocols must be instrumented or they create gaps. This is an active area of kernel work.

Stacking full MAC modules is difficult because their label formats differ. The kernel allows one major module plus minor modules in most deployments. Research continues on generalised stacking.

LSM also interlocks with capabilities. The `capable` hook lets a MAC module override a capability decision, so a process with `CAP_NET_ADMIN` can still be denied by policy. This is the mechanism behind "root cannot bypass MAC".

## Summary

LSM is the kernel framework that carries mandatory access control. Hooks placed on security-critical operations call registered policy modules. Each module stores labels in security blobs and returns allow or deny. SELinux, AppArmor, Yama, and Lockdown use the same framework, which makes Linux MAC modular and layered.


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
- [SELinux Project documentation](https://selinuxproject.org/page/Main_Page) — SELinux Project. 2026. Accessed 2026-11-25.
- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation) — AppArmor Project. 2026. Accessed 2026-11-25.
- [capabilities(7) — Linux man-pages](https://man7.org/linux/man-pages/7/capabilities.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [Linux Audit subsystem documentation](https://www.kernel.org/doc/html/latest/admin-guide/audit.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
