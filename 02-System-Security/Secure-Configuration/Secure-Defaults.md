---
title: Secure Defaults
aliases:
  - Fail-Safe Defaults
  - Secure by Default
tags:
  - system-security
  - secure-configuration
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure Defaults

> [!info]+ Key idea
>
> A secure default is the setting that applies when nothing else is specified: deny rather than allow, hide rather than expose, and require authentication rather than trust. Secure defaults protect systems even when an administrator forgets to configure them, because the safe state is the one that happens automatically.

## What a default is

A default is the value a system uses when no explicit setting is provided. Defaults appear at several levels: compiled into a program, shipped in a vendor configuration file, or supplied by a framework when an option is omitted.

Defaults are powerful because they are inherited. Most settings are never touched, so the shipped value governs most of the system. If the shipped value is permissive, the whole installation inherits that permissiveness. If it is restrictive, the whole installation starts safe.

> [!note]+ Fail-safe defaults principle
>
> The principle is also called fail-safe defaults or default deny: when a control is missing, misconfigured, or fails, access should be denied. Module 1 covers `Fail-Safe-Defaults` as a security principle. This note applies it to concrete configuration files.

## Why secure defaults matter

Consider three common failure modes that secure defaults prevent.

- An administrator forgets to restrict a service. With a permissive default, the service listens on all interfaces and accepts anyone. With a restrictive default, it binds to localhost until someone deliberately changes it.
- A new application is deployed without a policy. With a default-allow firewall, every port is reachable. With a default-deny firewall, nothing is reachable until a rule is added.
- A configuration file is partly corrupted. A parser that fails closed stops the service rather than starting it with no restrictions.

Secure defaults also reduce cognitive load. Administrators cannot review thousands of settings on every host. If the defaults are safe, attention can focus on the small number of intentional exceptions.

The diagram shows what happens when a setting has no explicit value. A restrictive default produces a safe state without any action; a permissive one exposes the host until someone notices.

```mermaid
flowchart TD
    N["New setting with no explicit value"] --> D{"Vendor default exists?"}
    D -->|No| F["Fail closed: deny the operation"]
    D -->|Yes| V["Default is applied automatically"]
    V --> Q{"Is the default restrictive?"}
    Q -->|Yes| OK["Safe state inherited by the host"]
    Q -->|No| EXP["Host remains exposed until reviewed"]
```

The important detail is the fail-closed branch. A system that denies an unknown operation is safer than one that allows it while waiting for an administrator to decide.

## Security analysis: the danger of convenient defaults

Vendors often choose defaults that make first-time setup easy. This is understandable but creates predictable risk. Examples seen across real products include default passwords, services bound to all interfaces, guest or anonymous access enabled, directory listings on, and verbose version banners that help attackers fingerprint software.

Attacks that exploit defaults are cheap because they need no creativity. Automated scanners try a fixed list of default credentials and check whether management interfaces are exposed. The attack surface is created by the setting, not by a software bug.

Root causes are usually organisational rather than technical: a desire for a smooth out-of-box experience, backward compatibility with old clients, or a lack of secure configuration review.

## Before and after: default-deny firewall

> [!warning]+ Check the version before copying any directive
>
> The examples below assume Ubuntu 24.04 with ufw 0.36.2 and nginx 1.24. Command flags and default values differ across releases. Confirm the installed version with `ufw version`, `nginx -v`, and `cat /etc/os-release` before applying any value, and test in a lab first.

INSECURE example, a host firewall policy that accepts everything unless told otherwise:

```bash
# Insecure concept: permissive default on Ubuntu with ufw
sudo ufw default allow incoming
sudo ufw default allow outgoing
sudo ufw enable
```

SECURE replacement:

```bash
# Secure: deny unsolicited inbound, allow outbound, allow only SSH in
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'lab SSH'
sudo ufw enable
sudo ufw status verbose
```

What changed and why:

- The inbound default moved from `allow` to `deny`. Any service the administrator forgets about is now unreachable from the network instead of exposed.
- Outbound stays `allow` so the host can reach updates and repositories; a restrictive outbound policy is a valid but more advanced choice.
- Only TCP port 22 is explicitly allowed, and a comment records why. Explicit exceptions are visible and reviewable.
- `ufw status verbose` verifies the result. Expected result on Ubuntu 24.04 is a default incoming policy of deny and a listed rule for port 22.

> [!warning]+ Lockout risk
>
> Setting a default-deny inbound policy on a remote machine without first allowing your own management port will cut your connection. Add the SSH rule before enabling the firewall, and keep an existing session open while testing. See [[Firewall-Rules]] for full rule design.

## Before and after: nginx server tokens

INSECURE example, nginx showing its exact version to every client:

```nginx
http {
    server_tokens on;    # default in many distributions
}
```

SECURE replacement:

```nginx
http {
    server_tokens off;   # hide version in responses and error pages
}
```

What changed and why:

- `server_tokens on` includes the nginx version in the `Server` header and error pages. Version information lets an attacker match the server to known vulnerabilities without probing.
- `server_tokens off` removes that information. It is not a substitute for patching, but it raises the cost of reconnaissance.
- Apply with `sudo nginx -t` then `sudo systemctl reload nginx`; verify with `curl -I http://127.0.0.1` and check that the `Server` header no longer contains a version.
- Common error: setting the directive in the wrong context. `server_tokens` is valid in `http`, `server`, and `location` blocks.

## Secure defaults across common software

The table summarises default values worth checking on a fresh installation. All are version-dependent; confirm with the version commands shown.

| Software | Risky default to check | Safer target |
|---|---|---|
| OpenSSH 9.x | Root login and password auth may be permitted | `PermitRootLogin no`, `PasswordAuthentication no` |
| nginx 1.24 | Server version disclosed | `server_tokens off` |
| Apache 2.4 | Version and OS disclosed | `ServerTokens Prod`, `ServerSignature Off` |
| PostgreSQL 16 | Trust authentication on local connections in some setups | `scram-sha-256` with `peer` for local |
| Linux kernel | Some sysctl values permissive | See [[Network-Configuration]] and [[Operating-System-Configuration]] |
| Windows Server 2022 | Some audit categories not enabled | Enable success and failure audit per baseline |

## How secure defaults interact with baselines and automation

Secure defaults and baselines serve different moments. A default applies when nothing is set; a baseline applies when the system is built and checked. Good practice uses both: pick software whose defaults are close to the baseline, then assert the baseline explicitly so you do not depend on a vendor's choices remaining stable.

Automation reinforces this. An idempotent tool such as Ansible sets the desired value whether or not the default already matches, which removes ambiguity. [[Automated-Configuration-Management]] explains idempotence.

> [!tip]+ Verify the default, do not assume it
>
> A distribution can change compiled-in defaults. Check the effective value rather than trusting documentation. On Linux use `sshd -T`, `nginx -T`, or `sysctl -a`; on Windows use `secedit /export` or PowerShell `Get-ItemProperty` to read the actual registry value.

## Common mistakes

- Assuming "secure by default" means "secure for my use case." A default protects against generic risk, not against your specific threats.
- Removing a restrictive default to fix a problem without a narrower alternative. For example, enabling password authentication with a weak password instead of installing a key.
- Hiding version banners and assuming the service is patched. Banner removal is reconnaissance resistance, not vulnerability remediation.
- Leaving a permissive fallback active. If a service fails open when its config is missing, that fallback must be reviewed.

## Summary

Secure defaults make the safe state the automatic one, following the fail-safe principle. They matter because inherited values govern most settings and because convenient vendor defaults create predictable, cheap attacks. Before-and-after examples for a firewall and nginx show the pattern: deny by default, allow only what is needed, verify the effective value, and assert the baseline explicitly with automation.

## References

- [Fail-Safe Defaults — NIST and general principle](https://csrc.nist.gov/glossary/term/fail-safe_defaults) — NIST Computer Security Resource Center, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [nginx Documentation — server_tokens](https://nginx.org/en/docs/http/ngx_http_core_module.html#server_tokens) — NGINX, current. Accessed 2026-11-23.
- [Ubuntu UFW documentation](https://documentation.ubuntu.com/server/how-to/security/install-ufw/) — Canonical, current. Accessed 2026-11-23.
- [OpenSSH sshd_config manual page](https://man.openbsd.org/sshd_config) — OpenBSD, current. Accessed 2026-11-23.
- [Microsoft Learn — Security defaults](https://learn.microsoft.com/en-us/entra/identity/identity-protection/security-defaults) — Microsoft, current. Accessed 2026-11-23.
