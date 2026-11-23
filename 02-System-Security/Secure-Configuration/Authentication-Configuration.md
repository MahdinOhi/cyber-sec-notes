---
title: Authentication Configuration
aliases:
  - PAM Stack Configuration
  - Windows Authentication Packages
tags:
  - system-security
  - secure-configuration
  - authentication
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Authentication Configuration

> [!info]+ Key idea
>
> Authentication configuration decides how a host proves who a user is. Linux delegates this to the PAM framework, where ordered stacks of modules check identity, account validity, password quality, and session setup. Windows uses authentication packages and security providers such as NTLM and Kerberos, with MFA added through additional providers or conditional access.

## Version assumptions

Assume Ubuntu 24.04 LTS with Linux PAM 1.5.3 and OpenSSH 9.6p1, or Windows Server 2022. PAM module names and parameters changed across versions: `pam_tally2` was removed in favour of `pam_faillock`, and OpenSSH renamed `ChallengeResponseAuthentication` to `KbdInteractiveAuthentication`. Check `dpkg -l libpam-modules` and `ssh -V`.

> [!warning]+ Options differ by version
>
> Before editing any PAM file, keep a root session open and copy the original file. A malformed PAM stack can prevent all logins. Test with a separate session before closing the first.

## What PAM is

PAM (Pluggable Authentication Modules) is a framework that separates an application from the method used to authenticate. Instead of each program implementing password checking, account rules, and session setup, the program calls a shared PAM library, which reads a stack of modules from `/etc/pam.d`.

The benefits are centralisation and flexibility. One change to a PAM stack can improve authentication for many services, and different services can have different stacks. SSH, `login`, `su`, and `sudo` each have their own file under `/etc/pam.d`.

## The four PAM phases

A PAM stack is divided into four management groups, called phases or facilities.

1. auth: establishes identity, normally by checking a password or key.
2. account: checks whether the identity is allowed, for example whether the account has expired or is restricted by time.
3. password: handles changing credentials and enforcing password quality.
4. session: sets up and tears down the session, applying limits and mounting home directories.

The diagram shows the order and the fact that any phase can deny access.

```mermaid
flowchart TD
    U["Login attempt via a PAM-aware service"] --> AU["auth phase: verify credential"]
    AU --> ACC{"account phase: allowed?"}
    ACC -->|No| DENY["Access denied and event logged"]
    ACC -->|Yes| PW{"password phase relevant?"}
    PW -->|Change requested| QUAL["Check quality and history"]
    PW -->|No| SESS["session phase: apply limits and environment"]
    QUAL --> SESS
    SESS --> OK["Session established"]
```

The important point is that phases are independent but sequential. A valid password in the auth phase does not help if the account phase finds the account expired.

## Control flags

Each PAM line begins with a type and a control flag. Common control flags include:

- `required`: failure denies the overall result, but later modules still run.
- `requisite`: failure immediately denies and stops processing.
- `sufficient`: success satisfies this phase and stops further modules, unless a previous `required` failed.
- `optional`: affects the result only if no other module decides it.
- `[success=1 default=ignore]`: a jump expression used to skip the next module on success.

INSECURE example, a common-auth stack that accepts any password and has no failure tracking:

```text
# Insecure /etc/pam.d/common-auth
auth    sufficient  pam_permit.so
auth    required    pam_unix.so
```

SECURE replacement on Ubuntu 24.04:

```text
# Secure /etc/pam.d/common-auth
auth    [success=1 default=ignore]  pam_unix.so nullok
auth    requisite                   pam_deny.so
auth    required                    pam_permit.so
auth    required                    pam_faillock.so preauth silent deny=5 unlock_time=900
auth    [default=die]               pam_faillock.so authfail deny=5 unlock_time=900
auth    optional                    pam_cap.so
```

What changed and why:

- The `pam_permit` module is moved out of the success path so it cannot grant access unconditionally.
- `pam_unix` checks the actual password hash from `/etc/shadow`. `nullok` permits empty passwords and should be removed once every account has a password; check its use carefully.
- `pam_deny` and `pam_permit` form a fail-closed tail: if no module produced a success, access is denied.
- `pam_faillock` counts failures and locks an account after five attempts for 900 seconds. The `preauth` and `authfail` entries are placed around the password check. [[Account-Lockout-Policies]] explains this stack in full.

Required privileges: root. Apply by editing with a text editor while a root session remains open. Verify with `pamtester` if available or a real login in the lab. Common error: placing `pam_faillock` entries in the wrong order, which can lock out every user including root.

> [!note+] Distribution differences
>
> Debian and Ubuntu split stacks into `common-auth`, `common-account`, `common-password`, and `common-session`, which service files include with `@include`. RHEL-family systems use files such as `system-auth` and `password-auth`. Do not copy a stack between families without adapting file names.

## Password phase and quality

The password phase enforces quality when credentials are changed. The secure example in [[Linux-Security-Configuration]] shows `pam_pwquality` and `pam_pwhistory`. The key rule is that the modules must be chained so that `pam_unix` uses the token already validated, via `use_authtok`, rather than accepting a weaker password directly.

## Windows authentication packages

Windows authentication is provided by packages (dynamic-link libraries) that implement the Security Support Provider Interface (SSPI). The main ones are:

- Kerberos, the default in domain environments, using tickets from a domain controller.
- NTLM, a challenge-response protocol kept for compatibility; NTLMv1 and LM are weak.
- Negotiate, which selects Kerberos and falls back to NTLM.
- CredSSP, used for remote authentication in some contexts.

The LAN Manager compatibility level controls which responses a host will send and accept. The secure value, 5, means "send NTLMv2 only, refuse LM and NTLM". Verify with:

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LmCompatibilityLevel
```

INSECURE example, allowing LM responses:

```text
LmCompatibilityLevel = 1    # send LM & NTLM responses
```

SECURE replacement:

```text
LmCompatibilityLevel = 5    # send NTLMv2 only, refuse LM and NTLM
```

What changed and why: LM and NTLMv1 use weak cryptography and are vulnerable to capture, cracking, and relay. Raising the level removes those protocols. Test compatibility first, because legacy clients may fail to authenticate.

## MFA integration

Multi-factor authentication (MFA) requires two or more factors from different categories: something you know (password), something you have (token or phone), or something you are (biometric). MFA greatly reduces the value of a stolen password.

Integration points on the two platforms:

- Linux PAM: modules such as `pam_google_authenticator.so` or `pam_oath.so` add a one-time code check to the auth phase. For SSH, combine with `AuthenticationMethods publickey,keyboard-interactive` in `sshd_config` so both a key and a code are required.
- Windows: Windows Hello for Business, smart cards, and Azure MFA or conditional access through Entra ID. On standalone servers, smart card logon can be enforced through Security Options.

INSECURE example, SSH accepting a single factor:

```text
# Insecure sshd_config
PasswordAuthentication yes
PubkeyAuthentication yes
```

SECURE replacement requiring two factors:

```text
# Secure sshd_config (Ubuntu 24.04, OpenSSH 9.x)
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive:pam
UsePAM yes
```

What changed and why:

- A key is required first, and the keyboard-interactive method is routed through PAM, where an OTP module can demand a second factor.
- `PasswordAuthentication no` removes ordinary password login, so a stolen password alone cannot authenticate.
- `UsePAM yes` connects SSH to the PAM stack so account and session rules apply.

> [!warning]+ Test before enforcing
>
> Enforcing two factors can lock out automation and accounts without an enrolled token. Roll out in monitoring mode, confirm every required account has a working second factor, and keep a break-glass account under separate control.

## Detection and monitoring

Authentication configuration should be paired with logging. Relevant sources include Linux `/var/log/auth.log` or `journald`, SSH `LogLevel VERBOSE`, and Windows Security event IDs 4624 (logon), 4625 (failed logon), and 4648 (explicit credential use). Repeated failures, logons at unusual hours, and use of service accounts interactively are signals worth alerting on. [[Configuration-Auditing]] covers audit tooling.

## Summary

Authentication configuration is about stacking independent checks so no single mistake grants access. Linux uses four PAM phases with control flags that decide pass or fail; secure stacks chain a real credential check, a fail-closed tail, and failure tracking with `pam_faillock`. Windows uses authentication packages, with LAN Manager level 5 removing weak protocols. MFA adds a second factor through PAM modules on Linux or Windows Hello, smart cards, and conditional access on Windows. Every change needs a test path and a rollback.

## References

- [Linux man-pages: pam(7) and pam.conf(5)](https://man7.org/linux/man-pages/man7/pam.7.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Linux man-pages: pam_faillock(8)](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [OpenSSH sshd_config manual page](https://man.openbsd.org/sshd_config) — OpenBSD, current. Accessed 2026-11-23.
- [Microsoft Learn — Authentication packages and SSPI](https://learn.microsoft.com/en-us/windows/win32/secauthn/authentication-packages) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — LM Compatibility Level](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-and-platform-security/network-security-settings) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-63B — Digital Identity Guidelines: Authentication](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
