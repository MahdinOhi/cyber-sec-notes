---
title: Fail-Safe Defaults
aliases:
  - Fail-Safe Default
  - Default Deny
  - Secure by Default
tags:
  - system-security
  - fundamentals
  - principles
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Fail-Safe Defaults

> [!info]+ Key idea
>
> A secure system starts in a safe state and grants access only by explicit permission. If something is missing, broken, or misconfigured, the result should be "denied," not "allowed" — because failures are far more common than attackers with perfect timing.

## Definition and origin

Fail-safe defaults is one of the eight principles in Saltzer and Schroeder's 1975 paper. They stated it as: the default action should be to deny access, and the design should ensure that the mechanism starts with the most restrictive settings. Access is then granted deliberately, case by case, with evidence that the grant is appropriate.

The principle has two parts that are easy to separate in practice.

Fail-safe refers to failure behaviour: when the system cannot decide, when a component is missing, or when an error occurs, the outcome must be safe. Deny by default refers to the starting state: no permission exists until someone creates it explicitly.

The opposite pattern is "allow by default, then try to block bad cases." It fails whenever the blocking list is incomplete — and lists are always incomplete, because attackers invent new bad cases. The asymmetry is the point: a false deny causes inconvenience that gets reported and fixed; a false allow causes a breach that may go unnoticed for months.

> [!note]+ Failure is normal
>
> Networks drop packets, services crash, configuration files are empty after a bad deployment, and directory lookups time out. A design that assumes everything works will eventually assume wrongly.

## Where defaults appear

Defaults exist at every layer described in [[What-Is-a-Computer-System]].

- Firmware: whether Secure Boot is enabled, whether the administrator password is set, and whether boot from external devices is allowed.
- Operating system installer: which services start automatically, whether the firewall is on, and whether remote login is enabled.
- Accounts: whether new users get administrative rights, and whether a default password exists.
- Filesystems: the permissions applied when a file is created, controlled by the `umask` on Linux.
- Network services: which interface a service binds to, and whether authentication is required.
- Applications: whether debug mode, directory listings, and verbose errors are on.
- Cloud: whether a storage bucket is private and whether a firewall rule permits all inbound traffic.

Each of these is a decision that someone made, often years before the current administrator encountered it. Checking them is a core hardening activity in Module 2.

## Example 1: firewall default deny

A host firewall can be configured with either a default-allow or a default-deny inbound policy. With default allow, every port is reachable unless explicitly blocked; the administrator must anticipate all dangerous services. With default deny, nothing is reachable until a rule permits it; the administrator must enumerate only the services that should be public.

Ubuntu's Uncomplicated Firewall (ufw) makes the choice explicit. The following commands change firewall behaviour and can break remote access. Run them only in a lab, on the console or with a rollback plan, and take a snapshot first.

```bash
# Set the default policies (run in an isolated lab VM only).
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp comment 'lab SSH'

# Enable the firewall. If you are connected over SSH, ensure rule 22 is present first.
sudo ufw enable
# Example output (illustrative)
# Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
# Firewall is active and enabled on system startup

# Verify the result.
sudo ufw status verbose
# Example output on Ubuntu 24.04 (illustrative)
# Status: active
# Default: deny (incoming), allow (outgoing), disabled (routed)
# To                         Action      From
# 22/tcp                     ALLOW IN    Anywhere
```

`default deny incoming` sets the fallback for inbound traffic; `default allow outgoing` avoids breaking updates and DNS; `allow 22/tcp` creates the single explicit exception for SSH; `enable` activates the rules and makes them survive reboot; `status verbose` verifies both the defaults and the exception.

> [!warning]+ Lockout risk
>
> Setting a default-deny policy before adding your SSH rule can disconnect you from a remote machine. On a real server, use a console session or a management interface, add the allow rule first, and keep a rollback command ready. On Windows, do not change firewall profiles over a remote desktop session without an out-of-band path.

The Windows equivalent uses PowerShell:

```powershell
# Windows 11 23H2 / Windows Server 2022 (lab only; illustrative output)
Set-NetFirewallProfile -Profile Domain,Public,Private -DefaultInboundAction Block -DefaultOutboundAction Allow
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
# Name     Enabled DefaultInboundAction
# ----     ------- --------------------
# Domain   True    Block
# Public   True    Block
# Private  True    Block
```

`Set-NetFirewallProfile` changes the default action for the named profiles; `Get-NetFirewallProfile` verifies it. Again, ensure remote management is allowed before applying this remotely.

## Example 2: locked defaults in software and accounts

Secure-by-default software ships with dangerous features disabled. Examples include:

- Web servers that do not enable directory listing (nginx `autoindex off` by default) and do not expose source files.
- Databases that require a password rather than accepting an empty one.
- SSH configurations that refuse root login (`PermitRootLogin no`) and password authentication where keys are enforced.
- New files created with restrictive permissions: a `umask` of `077` gives new files mode `600` (owner read/write only), while `022` gives `644` (world-readable).

The `umask` command shows or sets the mask that removes permission bits from newly created files:

```bash
umask
# Example output (illustrative)
# 0027

umask 0077
touch /tmp/lab-note
stat -c '%a %n' /tmp/lab-note
# Example output (illustrative)
# 600 /tmp/lab-note
```

`umask 0077` removes all group and other bits from new files. The resulting `600` means only the owner can read and write. This is a fail-safe default for data creation: a forgotten `chmod` does not expose the file.

On Windows, a comparable concern is whether new shares and new user home directories grant access to `Everyone`. Group Policy can enforce restrictive defaults organisation-wide; see [[Security-Policies-and-Procedures]].

## Example 3: failing closed under error

Fail-safe behaviour also matters when a system cannot complete a check. Consider an authentication service that cannot reach its user directory because the network is down. Two designs are possible:

- Fail open: if the directory is unreachable, allow the login using cached credentials or no check. Users keep working, but an attacker who can disrupt the directory can walk in.
- Fail closed: if the directory is unreachable, deny new logins. Attackers cannot exploit the outage, but users cannot work until it is fixed.

Most secure systems choose fail closed for access decisions and fail open only for non-critical convenience features. The trade-off is discussed in [[Availability]]: fail-closed designs sacrifice some availability to protect confidentiality and integrity.

A related case is error handling in code. A function that checks "is this user allowed?" should return "deny" on any unexpected error, not "allow." A try/except block whose exception path skips the check is a classic fail-open bug.

> [!important]+ Ask what happens when the config file is empty
>
> A useful design test: delete or corrupt the configuration and observe the behaviour. A fail-safe mechanism becomes more restrictive; an unsafe one becomes permissive.

## How failures happen

Despite the principle being simple, real systems violate it in predictable ways.

- Permissive factory defaults: a product ships with a public admin interface and a known password so setup is easy.
- Explicit allow lists that start too broad: "temporarily allow all" rules that are never removed.
- Fail-open error paths: authentication or authorisation code that grants access when a lookup fails.
- Missing configuration: a new service with no policy defaults to allowing everything.
- Backups of defaults: restoring a configuration from before hardening silently reopens access.
- Usability pressure: teams relax defaults because strict ones generate support tickets.
- Confusion about scope: a firewall rule that allows a whole subnet instead of one host.

Defences include secure configuration baselines ([[Security-Controls]]), automated compliance checks, a rule that exceptions need an owner and expiry date, and testing the failure paths during design review.

## Verification

Fail-safe defaults must be verified in two states: the configured state and the failed state.

For configured state, read the policy back after applying it — `ufw status verbose`, `Get-NetFirewallProfile`, `sshd -T` for effective SSH settings, or a config audit. Never assume a command worked because it returned no error.

For failed state, test in a lab: stop the directory service temporarily, break a configuration path, or remove a credential, then confirm that access is denied rather than granted. This must be done only in an isolated environment with a rollback plan.

A minimal logic example shows the intended pattern:

```python
# Lab example: fail-closed authorisation check.
def may_read(user, record):
    try:
        if user is None or record is None:
            return False
        return user.role in record.allowed_roles
    except Exception:
        # Any unexpected error denies access; log the reason in real code.
        return False
```

The `except` branch returns `False`, not `True`. Returning `True` there would mean that a database error, a malformed record, or a programming mistake silently grants access. Production code should also log the exception, because a fail-closed decision still needs investigation.

## Advanced considerations

Fail-safe defaults interact with availability. A medical device that denies access during a network outage could harm a patient, so designers may deliberately choose a narrow, controlled fail-open path with time limits and local logging. Such exceptions must be explicit, bounded, and reviewed — not an accident of missing configuration.

In distributed systems, the principle becomes more subtle. A service that fails closed on every dependency failure can cascade outages: if each component denies requests when any dependency is slow, the whole system becomes unavailable. Techniques such as short timeouts, cached decisions with strict expiry, and circuit breakers manage this while keeping the security decision conservative.

Cloud identity policies follow the same rule. A role with no explicit allow has no permission; a storage bucket without a public access grant is private. Widening a policy is an explicit act that should be reviewed, and automated scanners exist to find public grants.

## Summary

Fail-safe defaults make denial the starting point and the failure outcome. They appear in firewall policies, account settings, file permissions, application configuration, and error-handling code. The pattern is simple but easily undermined by permissive factory settings, fail-open error paths, and broad temporary exceptions. Verify both the configured state and the failure state, and accept the availability trade-off explicitly when an exception is necessary.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn: Windows Defender Firewall with Advanced Security](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/) — Microsoft, current. Accessed 2026-11-23.
- [OpenSSH sshd_config manual page](https://man.openbsd.org/sshd_config) — OpenBSD Project, current. Accessed 2026-11-23.
