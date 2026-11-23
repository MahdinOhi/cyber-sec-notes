---
title: Account Lockout Policies
aliases:
  - Account Lockout Configuration
  - pam_faillock Setup
tags:
  - system-security
  - secure-configuration
  - authentication
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Account Lockout Policies

> [!info]+ Key idea
>
> An account lockout policy temporarily disables an account after a number of failed login attempts. It limits online password guessing, but it can also be used by an attacker to deny service to legitimate users. Good configuration balances a threshold high enough to avoid accidental lockouts with a duration short enough to slow an attacker.

## Version assumptions

Assume Ubuntu 24.04 LTS with PAM 1.5.3, or Windows Server 2022. Older Linux notes describe `pam_tally2`, which was removed from PAM in version 1.4 and is absent in Ubuntu 24.04. The supported replacement is `pam_faillock`. Check with `dpkg -l libpam-modules` and `man pam_faillock`.

> [!warning]+ Options differ by version
>
> Do not add `pam_tally2` lines to a modern PAM stack; they will be ignored or cause errors. On RHEL 9 and Rocky 9, `pam_faillock` is configured through `authselect` features, which generate the stack for you. Editing generated files directly can be overwritten.

## What lockout achieves

Lockout is a rate limit on authentication failures. Without it, an attacker can try large numbers of passwords against a single account, a technique called online brute force or password spraying. With a threshold of five attempts, the attacker gets at most five guesses before the account is locked for a set period.

Lockout does not replace strong passwords, MFA, or good logging. It is one layer. It also has a dark side: because an attacker can trigger the lockout, the policy can become a denial-of-service tool. That is why the threshold and duration must be chosen carefully.

## The three Windows parameters

Windows Account Lockout Policy has three settings.

- Account lockout threshold: the number of failed attempts before lockout. Common value: 5 to 10.
- Account lockout duration: how long the lock lasts. A value of 0 means locked until an administrator unlocks it, which is risky for availability.
- Reset account lockout counter after: the period after which the failure count returns to zero. This should usually equal or exceed the duration.

INSECURE example:

```text
Account lockout threshold = 0 (never lock out)
Account lockout duration = Not applicable
Reset account lockout counter after = Not applicable
```

SECURE replacement:

```text
Account lockout threshold = 10 invalid logon attempts
Account lockout duration = 15 minutes
Reset account lockout counter after = 15 minutes
```

What changed and why:

- A threshold of 10 stops sustained guessing while tolerating a few genuine mistakes. Zero means unlimited attempts.
- A 15-minute duration slows an attacker but does not let them lock an account all day. A value of zero creates indefinite lockouts and a support burden.
- A 15-minute counter reset means a slow attack spread over hours does not stay below the threshold forever.

Apply through Local Security Policy → Account Policies → Account Lockout Policy, or a domain GPO. Verify with:

```powershell
secedit /export /cfg C:\lab\lockout.inf /areas SECURITYPOLICY
Select-String -Path C:\lab\lockout.inf -Pattern 'LockoutDuration','LockoutObservationWindow','LockoutBadCount'
```

Expected result: values of 15, 15, and 10 minutes/attempts respectively. Common error: setting the duration to zero to "be stricter"; this creates permanent lockouts that attackers can trigger.

To unlock an account in the lab:

```powershell
Unlock-ADAccount -Identity labuser    # domain account, requires RSAT
```

On a standalone machine, the lockout can be cleared in Local Users and Groups or by waiting for the duration.

## Linux: pam_faillock

`pam_faillock` records failed attempts per user and locks the account. It is configured in the auth phase of `/etc/pam.d/common-auth` on Debian-family systems.

INSECURE example, no failure tracking:

```text
# Insecure common-auth: no lockout
auth    [success=1 default=ignore]  pam_unix.so
auth    requisite                   pam_deny.so
auth    required                    pam_permit.so
```

SECURE replacement on Ubuntu 24.04:

```text
# Secure /etc/pam.d/common-auth with faillock
auth    required                    pam_faillock.so preauth silent deny=5 unlock_time=900 fail_interval=900 even_deny_root
auth    [success=1 default=ignore]  pam_unix.so
auth    [default=die]               pam_faillock.so authfail deny=5 unlock_time=900 fail_interval=900 even_deny_root
auth    requisite                   pam_deny.so
auth    required                    pam_permit.so
```

What changed and why:

- The `preauth` entry checks whether the account is already locked before the password is tested.
- The `authfail` entry with `[default=die]` records a failure and stops processing immediately.
- `deny=5` sets the threshold, `unlock_time=900` sets a 15-minute lock, and `fail_interval=900` defines the window over which failures count.
- `even_deny_root` applies lockout to root. This is safer against attack but can lock out the only administrator; use it only with a documented break-glass path.
- `silent` suppresses the lockout message during preauth so an attacker cannot easily enumerate account state.

Required privileges: root. Apply by editing the file with a root session open. Verify the current state with:

```bash
faillock --user labuser
faillock --user labuser --reset
```

Expected result: after failed attempts, `faillock` shows a count and lock status; `--reset` clears it. Common errors: placing the `preauth` line after `pam_unix`, which defeats the check, or using `pam_tally2` commands on a system that has no `pam_tally2`.

> [!note+] pam_tally2 history
>
> Earlier Ubuntu versions used `pam_tally2.so` with commands `pam_tally2 --user labuser` and `pam_tally2 --user labuser --reset`. It is documented here only for reading old material. Modern systems use `pam_faillock` and the `faillock` command. Do not mix the two.

## Avoiding self-inflicted denial of service

Because lockout can be triggered by anyone who knows a username, plan for resilience.

- Keep at least one break-glass administrative account with a long, randomly generated password stored offline, and exclude it from lockout or give it a separate, carefully controlled path.
- Avoid `even_deny_root` unless you have console or out-of-band access.
- Monitor lockout events and alert on bursts, which may indicate a password-spraying campaign.
- Coordinate with password policy: a short lockout plus a strong password and MFA is usually better than a very long lockout.
- For services using API keys or certificates, use authentication methods that are not subject to password lockout.

The diagram shows how failures accumulate and how both legitimate use and attack feed the same counter.

```mermaid
flowchart TD
    A["Login attempt"] --> B{"Credential correct?"}
    B -->|Yes| C["Reset failure counter, session starts"]
    B -->|No| D["Increment failure counter"]
    D --> E{"Count at threshold?"}
    E -->|No| F["Allow next attempt"]
    E -->|Yes| G["Lock account for configured duration"]
    G --> H["Log and alert"]
    G --> I{"Counter reset window elapsed?"}
    I -->|No| G
    I -->|Yes| C
```

The important detail is that an attacker and a forgetful user are indistinguishable to the counter. That is the reason for conservative thresholds and durations.

## Detection and logging

On Linux, lockout events appear in the auth log and can be queried with `journalctl -u ssh` or by searching `/var/log/auth.log`. On Windows, event ID 4740 records a lockout, and 4625 records failed logons. Correlating a spike in 4625 with several 4740 events across accounts is a strong sign of spraying. [[Configuration-Auditing]] and Module 6's endpoint logging notes cover the collection of these events.

## Summary

Account lockout limits online guessing by disabling an account after a set number of failures. Windows uses threshold, duration, and counter-reset values; a threshold of 10 with 15-minute duration and reset is a balanced lab example. Linux uses `pam_faillock` with `preauth` and `authfail` entries; the obsolete `pam_tally2` should not be used on modern systems. Because an attacker can trigger lockouts, thresholds must be conservative and a break-glass account must exist.

## References

- [Linux man-pages: pam_faillock(8)](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Red Hat Documentation — Configuring account lockout with pam_faillock](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-23.
- [Microsoft Learn — Account Lockout Policy](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-and-platform-security/account-lockout-policy) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — secedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-63B — Digital Identity Guidelines](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
