---
title: Introduction to Secure Configuration
aliases:
  - Secure Configuration Overview
  - Configuration Security Basics
tags:
  - system-security
  - secure-configuration
  - fundamentals
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Secure Configuration

> [!info]+ Key idea
>
> Secure configuration is the practice of writing the settings of an operating system, service, or application so that it behaves safely by default. Policy decides what should be true; configuration files and policy objects make it true. This module teaches how to write, review, and audit those settings on Linux and Windows.

## What configuration means

Every computer system is controlled by settings stored outside the program itself. A setting (also called a configuration directive, parameter, or option) is a named value that changes how software behaves without changing its code. Examples include `PermitRootLogin no` in the SSH daemon, a password length rule in Windows Local Security Policy, or `ssl_protocols TLSv1.2 TLSv1.3;` in nginx.

Configuration matters because the same program can be safe or dangerous depending on its settings. An SSH server that allows password login from the root account is exposed to online password guessing. The identical program with `PermitRootLogin no` and key-only authentication removes that entire class of attack. No code changed; only a text file did.

Configuration is also where security policy becomes reality. A written rule such as "administrators must use multi-factor authentication" has no technical effect until someone expresses it in an authentication stack or a policy object. This conversion from human intent to machine-enforced behavior is the central theme of this module.

> [!note]+ Configuration versus hardening
>
> Module 2, `System-Hardening/`, decides what to change, such as removing an unnecessary service or restricting a permission. This module, `Secure-Configuration/`, shows how to express that change correctly and keep it consistent over time. The two are complementary: hardening is the plan, configuration is the implementation.

## Why secure configuration matters

Misconfiguration is one of the most common causes of security failures. It appears consistently in major weakness catalogs. The OWASP Top 10 includes Security Misconfiguration as a distinct category, and CIS Benchmarks exist specifically because vendors ship defaults that are convenient rather than safe.

Several properties make configuration a high-value target for defenders and attackers alike.

- Configuration is powerful. A single directive can disable encryption, expose a service to the internet, or grant administrative rights.
- Configuration is often overlooked. Teams patch software carefully but leave default settings untouched for years.
- Configuration drifts. A setting that was correct at deployment can be changed by an update, an administrator, or an emergency fix and never restored.
- Configuration is testable. Unlike some security properties, a setting can usually be checked with a command, which makes it ideal for automation and audit.

The following diagram shows where configuration sits in the chain from policy to enforced behavior.

```mermaid
flowchart LR
    P["Written security policy"] --> B["Baseline and standard"]
    B --> C["Configuration files and policy objects"]
    C --> D["Service behaviour at runtime"]
    D --> E["Observed security posture"]
    E -->|Audit and monitoring| P
```

The loop in the diagram is important. Configuration is not a one-time task. Audit results feed back into policy, which updates the baseline, which changes the configuration again. This is the configuration lifecycle that appears in [[Security-Configuration-Baselines]] and [[Configuration-Management]].

## The five depth levels used in this module

Each note applies five levels of understanding so that a beginner can start and an advanced reader can go deep.

1. Fundamental: definition, purpose, background, terminology, and why the setting matters.
2. Technical: internal mechanism, file location, processing order, and security boundary.
3. Security analysis: attack surface, common mistakes, root causes, impact, and detection.
4. Practical: real commands, annotated configuration files, expected output, and verification.
5. Advanced: automation, performance and compatibility trade-offs, enterprise use, and failure scenarios.

Not every note needs equal weight at every level. A simple setting gets a shorter technical section; a complex stack such as PAM or TLS gets a long one. The style is always longer but to the point, never padded.

## A first before-and-after example

> [!warning]+ Check the version before copying any directive
>
> The examples in this module assume specific versions, such as Ubuntu 24.04, OpenSSH 9.x, nginx 1.24, PostgreSQL 16, and Windows Server 2022. Directive names and defaults change between releases. Confirm the installed version with commands such as `ssh -V`, `nginx -v`, `psql --version`, or the Windows build number before applying any value, and test in a lab first.

Before-and-after pairs are the core teaching device of this module. Here is a minimal example using an SSH server.

INSECURE example, an sshd_config fragment on Ubuntu 24.04:

```text
# Insecure: defaults that favour convenience
PermitRootLogin yes
PasswordAuthentication yes
PermitEmptyPasswords yes
```

SECURE replacement:

```text
# Secure: disable direct root login and password guessing
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
PubkeyAuthentication yes
AllowUsers labuser
```

What changed and why:

- `PermitRootLogin` moved from `yes` to `no`. Direct root login removes accountability and gives an attacker a guaranteed username to guess. Administrators sign in as `labuser` and elevate with sudo instead.
- `PasswordAuthentication` moved from `yes` to `no`. Passwords can be guessed, reused, and phished; SSH keys are not. This requires working key-based access before it is applied.
- `PermitEmptyPasswords` moved from `yes` to `no`. An empty password means no secret at all.
- `PubkeyAuthentication yes` and `AllowUsers labuser` make the intended access path explicit and reduce the set of accounts that can even attempt login.

The secure block is only safe if a key for `labuser` is already installed and tested. Applying it blindly can lock everyone out, which is why every note includes a test step such as `sshd -t` and a rollback path. The full annotated file is in [[SSH-Configuration]].

> [!warning]+ Authorized environments only
>
> All examples in this module are intended for virtual machines, isolated lab networks, intentionally vulnerable applications, or systems you administer. Take a snapshot or backup before changing configuration. Never apply experimental settings to production or to systems you do not own.

## Core principles that govern configuration

Four principles from Module 1 apply directly here.

- Least privilege: give each account, process, and service only the rights it needs. In configuration this appears as specific `AllowUsers` lists, narrow sudo rules, and database roles with limited grants.
- Fail-safe defaults: when a control is missing or broken, the system should deny access rather than allow it. Firewall policies that end in `drop` and configuration validation that refuses to start on invalid input are examples.
- Complete mediation: every access must be checked. A rule that protects the web interface but not the local console is incomplete.
- Defense in depth: several independent controls should protect the same asset. Password policy, account lockout, and MFA together are stronger than any one of them.

These ideas are developed in `System-Security-Fundamentals/Security-Principles`, `Principle-of-Least-Privilege`, and `Fail-Safe-Defaults`.

## Scope of this module

The module is organised into three layers.

1. Foundation and process: [[Security-Configuration-Baselines]], [[Configuration-Management]], [[Secure-Defaults]], [[Operating-System-Configuration]].
2. Platform controls: Linux and Windows configuration, users and groups, authentication, passwords, lockout, filesystem, registry, services, network, firewall, and DNS.
3. Services and assurance: SSH, TLS, certificates, application and database configuration, environment variables, secrets, auditing, compliance, and automation.

> [!tip]+ How to read this module
>
> Read the foundation notes first because later notes assume their vocabulary. When a note shows a configuration file, read both the insecure and secure versions, then read the explanation of what changed and why. Always check the assumed software version before copying any directive.

## Summary

Secure configuration turns written policy into enforced machine behavior. It matters because the same software can be safe or unsafe depending on settings, because defaults are often convenient rather than secure, and because configuration drifts over time. The module uses before-and-after examples across real files, states assumed versions before giving guidance, and requires verification after every change.

## References

- [Security Misconfiguration — OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2021 edition. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: Security documentation](https://learn.microsoft.com/en-us/security/) — Microsoft, current. Accessed 2026-11-23.
