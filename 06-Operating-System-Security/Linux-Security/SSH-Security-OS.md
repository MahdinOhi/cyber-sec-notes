---
title: SSH Security on Linux
aliases:
  - OpenSSH hardening
  - sshd security
tags:
  - linux
  - network
  - authentication
  - ssh
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SSH Security on Linux

> [!info]+ Key idea
>
> SSH security on Linux depends on OpenSSH daemon configuration: key-based authentication, disabled password login, restricted protocol features, and correct host-key handling, all enforced by sshd and observable through its logs.

## Introduction and purpose

SSH (Secure Shell) provides encrypted remote login. Its protocol layers are described in `01-Networking-Fundamentals/Protocols/SSH.md`; this note focuses on how the Linux daemon `sshd` is configured and verified. A misconfigured SSH service is one of the most common entry points on an internet-facing Linux host, so hardening it has high value.

The goals are strong authentication, limited exposure, and good logging. Strong authentication means preferring cryptographic keys over passwords. Limited exposure means listening only where needed and refusing weak protocol options. Good logging means recording key fingerprints and failures.

## Internal operation

### The daemon and its configuration

`sshd` reads `/etc/ssh/sshd_config` at start and on reload. Each directive sets one behaviour. The output of `sshd -T` shows the effective configuration after includes and defaults, which is more reliable than reading the file by eye.

Key directives:

- `Port`: listening port, default 22.
- `Protocol`: SSH version; modern OpenSSH supports only 2.
- `PermitRootLogin`: whether root may log in directly; `no` is recommended.
- `PasswordAuthentication`: whether password login is allowed; `no` is recommended after keys are deployed.
- `PubkeyAuthentication`: enable public-key login; `yes` by default.
- `AuthorizedKeysFile`: where user public keys are stored, usually `.ssh/authorized_keys`.
- `ChallengeResponseAuthentication` and `KbdInteractiveAuthentication`: keyboard-interactive methods; disable unless needed.
- `AllowUsers` and `AllowGroups`: login allow-lists.
- `MaxAuthTries`: failed attempts per connection before disconnect.
- `LoginGraceTime`: seconds allowed to authenticate.
- `ClientAliveInterval` and `ClientAliveCountMax`: idle session probing.
- `X11Forwarding` and `AllowTcpForwarding`: forwarding features to disable when unused.
- `Subsystem sftp`: the SFTP handler.

### Authentication path

```mermaid
flowchart TD
    A["TCP connection to SSH port"] --> B["sshd accepts and negotiates algorithms"]
    B --> C["Host key presented and verified by client"]
    C --> D["User authentication methods offered"]
    D --> E{"Public key valid?"}
    E -->|"Yes"| F["PAM account and session checks"]
    E -->|"No"| G{"Password method enabled?"}
    G -->|"Yes"| H["PAM auth checks password"]
    G -->|"No"| I["Authentication denied"]
    H --> F
    F --> J{"Account and session pass?"}
    J -->|"Yes"| K["Start shell or subsystem"]
    J -->|"No"| I
```

The diagram shows that `sshd` delegates password and account checks to PAM, linking this note to [[PAM-Authentication-OS]]. Host-key verification is performed by the client, using `known_hosts`.

### Host keys

Host keys identify the server. They live in `/etc/ssh/ssh_host_*_key`. Algorithms include Ed25519, RSA, and ECDSA. Ed25519 is preferred for new keys. When a client first connects it records the host key fingerprint. A later change triggers a warning that may indicate a man-in-the-middle attack or a legitimate server rebuild.

### Key-based authentication

A user generates a key pair with `ssh-keygen`. The private key stays with the user; the public key is appended to `~/.ssh/authorized_keys` on the server. During login the server sends a challenge, the client signs it with the private key, and the server verifies the signature with the public key. The password is never sent.

## Security analysis

### Threats

- Password guessing against `PasswordAuthentication yes`.
- Direct root login, which gives an attacker an immediate privileged session.
- Weak host keys or ignored host-key warnings, enabling interception.
- Stale authorized keys left by departed users.

### Root causes of failure

Failures are configuration mistakes: a permissive directive later in the file overrides an earlier one because OpenSSH uses the first obtained value for most keywords. Including `Match` blocks can also change rules for selected users. Always use `sshd -T` for the effective view.

### Detection and mitigation

Review `/var/log/auth.log` or Journald with `journalctl -u ssh`. Audit rules can watch the config file and `authorized_keys`. See [[Linux-Authentication-Log-Analysis]] and [[Service-Hardening-OS]].

> [!warning]+ Test before disabling passwords
>
> Confirm key-based login works from a second session before setting `PasswordAuthentication no`. Otherwise you may lose remote access.

## Practical implementation

### Verifying configuration

```bash
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication|port'
sudo sshd -t                         # Test configuration syntax only
ss -tlnp | grep ':22 '               # Confirm the listening socket
journalctl -u ssh -n 20 --no-pager   # Read recent SSH service log entries
```

`sshd -T` prints effective settings; `-t` checks syntax and key permissions without starting the daemon. `ss -tlnp` shows listening TCP sockets with process names. `journalctl -u ssh -n 20` shows the last 20 log lines and `--no-pager` prevents a pager from opening. All are read-only except that `sshd -T` may need root to read host keys.

### A read-only SSH hardening audit script

```bash
#!/usr/bin/env bash
# Check effective sshd settings against a conservative baseline.
set -uo pipefail
effective=$(sudo -n sshd -T 2>/dev/null) || { echo "sshd -T unavailable"; exit 0; }
check() {
    key="$1"; want="$2"
    got=$(printf '%s\n' "$effective" | awk -v k="$key" '$1==k{print $2; exit}')
    if [ "$got" = "$want" ]; then echo "OK     $key=$got"; else echo "REVIEW $key=$got want=$want"; fi
}
check passwordauthentication no
check permitrootlogin no
check pubkeyauthentication yes
check permitemptypasswords no
check x11forwarding no
```

`sudo -n` avoids prompting. The `check` function extracts one setting with `awk` and compares it with the target. `printf` avoids echo portability issues. The script prints recommendations only and changes nothing.

Verification: compare its output with `sudo sshd -T` and with the distribution's CIS profile in [[CIS-Benchmarks-Linux]].

## Advanced topics

Modern deployments add multi-factor authentication through PAM, certificate-based host authentication, and short-lived certificates signed by a CA. `AuthorizedKeysCommand` can fetch keys from a central store. Restrictions in `authorized_keys`, such as `from=`, `no-pty`, and `permitopen=`, limit what a key can do.

SSH also supports FIDO2 security keys as private keys. These require physical presence and resist key theft. Performance tuning focuses on connection multiplexing and cipher selection, but security should take precedence over speed.

## Summary

SSH security is mostly correct configuration of `sshd`. Prefer public keys, disable direct root login and password authentication, restrict forwarding, and verify effective settings with `sshd -T`. Host keys must be protected and their changes investigated. Review logs regularly.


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

- [sshd_config(5) — OpenSSH manual](https://man.openbsd.org/sshd_config) — OpenBSD/OpenSSH project. 2026. Accessed 2026-11-25.
- [PAM(8) and pam.conf(5) — Linux man-pages](https://man7.org/linux/man-pages/man8/pam.8.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [shadow(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. 2026. Accessed 2026-11-25.
- [CIS Benchmarks — Linux](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2024. Accessed 2026-11-25.
- [MITRE ATT&CK — Linux techniques](https://attack.mitre.org/operating-systems/Linux/) — MITRE. 2026. Accessed 2026-11-25.
