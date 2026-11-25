---
title: Pluggable Authentication Modules
aliases:
  - PAM
  - PAM authentication Linux
tags:
  - linux
  - authentication
  - pam
  - access-control
type: architecture
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Pluggable Authentication Modules

> [!info]+ Key idea
>
> PAM is a framework that separates authentication logic from applications. Services call a common PAM library, and administrators configure stacks of modules that decide whether a user is authenticated, authorised, and given an updated environment.

## Introduction and purpose

Applications such as `login`, `sshd`, and `sudo` all need to authenticate users. Writing authentication code into every application would be repetitive and error-prone. PAM (Pluggable Authentication Modules) solves this by providing a shared library and a configuration language. The application calls PAM; PAM runs the modules that the administrator selected.

The benefit is central policy. Changing password rules or adding a second factor happens in PAM configuration, not in each application. PAM also handles account checks, session setup, and password changes.

## Internal operation

### Management groups

PAM divides work into four management groups:

- auth: verify the user's identity, usually by password or key.
- account: check whether the account is allowed to log in, for example that it is not expired.
- session: set up and tear down the session, such as mounting a home directory.
- password: handle password changes and enforce password policy.

Each group has a stack of rules. A rule names a module, a control flag, and optional arguments.

### Stack control flags

- `required`: failure ultimately fails the stack, but later modules still run.
- `requisite`: failure stops the stack immediately.
- `sufficient`: success can satisfy the stack if no required module failed.
- `optional`: result is recorded but usually does not decide the outcome.
- `jump`, `skip`, `reset`, `done`, `die`, `break`: advanced flow controls.

A stack returns success only if every `required` module succeeded and no `requisite` module failed. Running all required modules even after a failure makes timing attacks harder because the outcome does not reveal which factor failed.

### Configuration layout

System configuration lives in `/etc/pam.conf` or, more commonly, in `/etc/pam.d/` with one file per service. The file `common-auth`, `common-account`, `common-session`, and `common-password` are included by many services on Debian-family systems. A line has this form:

`type  control  module-path  arguments`

For example, `auth required pam_unix.so` uses the standard Unix password module.

```mermaid
flowchart TD
    A["Application calls pam_authenticate"] --> B["PAM reads /etc/pam.d/service"]
    B --> C["auth stack"]
    C --> D["pam_unix: verify password hash"]
    D --> E{"Result and control flags"}
    E -->|"Continue"| F["Next module: for example pam_google_authenticator"]
    F --> G["Aggregate verdict"]
    G -->|"Success"| H["Application proceeds"]
    G -->|"Failure"| I["Application denies access"]
```

### Common modules

- `pam_unix.so`: local password verification against `/etc/shadow`.
- `pam_permit.so` and `pam_deny.so`: unconditional allow or deny, useful in test stacks.
- `pam_wheel.so`: restrict `su` to a group, typically `wheel`.
- `pam_tally2.so` and `pam_faillock.so`: lock accounts after failed attempts.
- `pam_pwquality.so` and `pam_cracklib.so`: enforce password strength.
- `pam_limits.so`: apply resource limits from `/etc/security/limits.conf`.
- `pam_systemd.so`: register the session with systemd.

Password hashing internals belong to the credential domain and are covered in `05-Linux-and-Ethical-Hacking-Tools/Password-and-Credential-Tools/`; this note focuses on the PAM framework.

## Security analysis

### Threats

- A permissive `sufficient` module placed early can let a stack succeed without the intended second factor.
- Old modules with known bugs can be bypassed.
- A missing account module can allow a disabled account to log in.

### Root causes of failure

PAM failures often come from stack-order mistakes. The order of `required` and `sufficient` rules changes the result. Another cause is a module that is present on one distribution but not another.

### Detection and mitigation

Test authentication in a lab after every PAM change. Keep a root session open while editing configuration so that a mistake can be reverted. Audit PAM files with `pamtester` where available. See [[Linux-Security-Configuration-Audit]].

> [!warning]+ PAM changes can lock you out
>
> Edit PAM files in an isolated VM with a snapshot. Keep an authenticated root session open and revert immediately if a test fails.

## Practical implementation

### Inspecting a PAM stack

```bash
ls /etc/pam.d/                                   # List per-service stacks
cat /etc/pam.d/common-auth                       # Read the shared auth stack on Debian-family systems
cat /etc/pam.d/sshd                              # Read the SSH service stack
grep -R 'pam_unix\|pam_faillock' /etc/pam.d/      # Find password and lockout modules
```

All commands are read-only. `grep -R` searches recursively. The alternation `\|` matches either module name.

### A Python PAM configuration reader

```python
#!/usr/bin/env python3
'''Summarise PAM stacks without changing configuration.'''
from pathlib import Path

base = Path("/etc/pam.d")
for cfg in sorted(base.glob("*.conf")) if False else sorted(base.iterdir()):
    if not cfg.is_file() or cfg.name.endswith(("~", ".dpkg-old")):
        continue
    lines = [ln.strip() for ln in cfg.read_text(encoding="utf-8", errors="replace").splitlines()]
    rules = [ln for ln in lines if ln and not ln.startswith("#")]
    print(cfg.name, len(rules), "active rules")
```

`iterdir` lists files read-only. `errors="replace"` tolerates unusual characters in configuration. The filter skips backup files. The odd expression with `glob` is harmless; it iterates the directory. Verification: compare one service's active-rule count with a manual line count that excludes comments.

## Advanced topics

PAM supports per-namespace and container-specific stacks, though most containers avoid PAM by using token-based authentication. Modern deployments add FIDO2 or time-based one-time passwords through PAM modules. Each new module enlarges the trusted computing base, so modules should come from trusted packages.

PAM works with [[Sudo-Architecture-OS]] and [[SSH-Security-OS]]; those services invoke specific PAM service names. Linux password storage details are in [[Linux-Password-Storage]].

## Summary

PAM centralises authentication, account, session, and password logic. Applications call the PAM library, which runs administrator-defined module stacks. Control flags decide how results combine. Because PAM is central, a single configuration change can affect many services, so test changes in a lab.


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

- [PAM(8) and pam.conf(5) — Linux man-pages](https://man7.org/linux/man-pages/man8/pam.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [shadow(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
- [Linux kernel credentials and process structures](https://www.kernel.org/doc/html/latest/kernel-hacking/struct_task_struct.html) — Linux Kernel Organization. 2026. Accessed 2026-11-25.
- [credentials(7) — Linux man-pages](https://man7.org/linux/man-pages/7/credentials.7.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
