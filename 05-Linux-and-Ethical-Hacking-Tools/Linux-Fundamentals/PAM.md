---
title: Pluggable Authentication Modules (PAM)
aliases:
  - PAM
  - Linux PAM
tags:
  - linux
  - authentication
  - identity
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Pluggable Authentication Modules (PAM)

> [!info]+ Key idea
>
> PAM is a framework that separates an application's authentication logic from the mechanisms that verify credentials. Each service has a stack of modules in `/etc/pam.d`, so login, SSH, and sudo can share the same password policy or use different rules without changing their source code.

## Introduction and purpose

Before PAM, every program that needed to authenticate a user had to implement its own logic for reading passwords, checking hashes, enforcing expiry, and setting up sessions. This duplicated effort and produced inconsistent behaviour: a policy changed for one program often was not applied to another. PAM, introduced on Solaris in the 1990s and adopted by Linux through the Linux-PAM project, solves this by providing a common framework. An application calls the PAM library, and the library consults a stack of pluggable modules configured for that application.

The practical benefit is centralization. If an organization decides that passwords must be at least twelve characters and that failed logins should be locked out after five attempts, those rules can be implemented once in the PAM stack and automatically apply to login, SSH, sudo, and other services. Conversely, a service can have a special stack, for example one that adds smart-card authentication for a remote access gateway.

PAM is relevant to cybersecurity because it sits exactly at the authentication boundary. Misconfigured PAM stacks can allow authentication bypass, weak locking behaviour, or unexpected session setup. Attackers who gain root often modify PAM or account files to create a backdoor, so integrity monitoring of `/etc/pam.d` is a worthwhile detection control.

PAM works alongside [[Root-User]], [[Sudo]], [[Password-Management]], and [[SSH-Authentication-Linux]]. The account records it consults live in [[passwd-File]], [[shadow-File]], and [[group-File]].

## The four management groups

PAM organizes module calls into four management groups, sometimes called facilities or module types. Each line in a PAM configuration file specifies which group it belongs to.

- auth verifies the user's identity, typically by prompting for a password and checking it. It can also set credentials such as Kerberos tickets.
- account checks non-authentication properties of the account, such as whether it has expired, whether the password has expired, and whether the user is allowed to log in at this time. This is authorization within the PAM framework.
- session sets up and tears down the session, for example mounting a home directory, setting environment variables, or recording login time. Session modules run both at open and at close.
- password updates the authentication token, such as a password, and enforces complexity and history rules when a password is changed.

Keeping auth and account separate is deliberate. A user may authenticate correctly but still be refused because the account is expired or locked. This is another instance of the authentication versus authorization distinction introduced in [[Root-User]] and [[Sudo]].

## Control flags and stack evaluation

Each line in a PAM file has a control flag that determines how the module's result affects the overall decision. The common flags are:

- required: the module must succeed. If it fails, the overall result is failure, but PAM continues evaluating the rest of the stack. This means the user is not told which specific check failed, which helps prevent information leakage.
- requisite: like required, but a failure stops the stack immediately.
- sufficient: if this module succeeds and no required module has failed, the stack succeeds immediately. If it fails, evaluation continues.
- optional: the result is ignored unless no other module gives a decisive result.

A newer syntax uses bracketed expressions such as `[success=ok new_authtok_reqd=ok ignore=ignore default=bad]`, which give precise control over each possible return value. This appears in modern Debian configurations.

Stacks are processed in order from top to bottom for auth, account, and password groups, and in reverse order for session close. The order matters because a `sufficient` module placed before a `required` one can short-circuit later checks.

## Real configuration examples

PAM configuration lives in `/etc/pam.d/`, with one file per service. Debian and Ubuntu also use included common files to share policy. The following examples are representative of Ubuntu 24.04; RHEL-based systems use different files such as `system-auth` and `password-auth` and will not match exactly.

A typical `/etc/pam.d/sudo` on Ubuntu contains:

```text
#%PAM-1.0

@include common-auth
@include common-account
@include common-session-noninteractive
```

This means sudo reuses the shared authentication, account, and session policy rather than defining its own. The `@include` directive inserts the contents of the referenced file.

A typical `/etc/pam.d/sshd` contains lines such as:

```text
#%PAM-1.0
@include common-auth
account    required       pam_nologin.so
@include common-account
@include common-session
@include common-password
session    optional       pam_motd.so
session    optional       pam_mail.so standard noenv
```

Here `pam_nologin.so` denies login when `/etc/nologin` exists, which is often used before maintenance or shutdown. The `pam_motd` and `pam_mail` modules display the message of the day and mail status. The `standard noenv` arguments are module-specific options.

The shared file `/etc/pam.d/common-auth` on a Debian system typically includes:

```text
auth       [success=1 default=ignore]      pam_unix.so nullok
auth       requisite                       pam_deny.so
auth       required                        pam_permit.so
auth       optional                        pam_ecryptfs.so unwrap
```

This deserves careful reading. The first line calls `pam_unix.so`, which checks the local password hash. Its control expression says: on success, skip the next line; on any other result, ignore it and continue. If authentication succeeds, the stack jumps past `pam_deny.so` to `pam_permit.so` and succeeds. If it fails, `pam_deny.so` is encountered and the stack fails immediately because it is `requisite`. This pattern is a standard way to implement "allow if the local password works, deny otherwise". The `nullok` argument historically allowed accounts with no password, which is insecure and should be avoided; modern defaults usually omit it.

The shared account file `/etc/pam.d/common-account` often contains:

```text
account    [success=1 new_authtok_reqd=done default=ignore] pam_unix.so
account    requisite                       pam_deny.so
account    required                        pam_permit.so
```

This checks account status through `pam_unix`, which consults expiry fields in `/etc/shadow`, then denies if the check failed. The `new_authtok_reqd=done` result allows a login that must immediately change its password, so the user can get in far enough to perform the change.

The shared password file `/etc/pam.d/common-password` typically includes:

```text
password   [success=1 default=ignore]      pam_unix.so obscure sha512
password   requisite                       pam_deny.so
password   required                        pam_permit.so
```

The `pam_unix.so` module performs the hash update. The `sha512` argument selects the SHA-512 based password hashing scheme, and `obscure` enables some basic complexity checks. Stronger setups use `yescrypt`, which is the default on recent Debian and Ubuntu releases and is a memory-hard scheme. Password hashing is covered in [[Password-Management]] and in the cryptography domain.

> [!note]+ Illustrative configuration
>
> Exact PAM files vary by distribution, release, and installed packages. The examples above are representative of Debian and Ubuntu systems and are for learning, not for copying verbatim into production. Always inspect the actual files on your system with `cat /etc/pam.d/<service>` before changing anything.

## PAM flow diagram

The following diagram shows a simplified authentication and session flow for a service such as SSH. Labels are quoted and contain no semicolons.

```mermaid
flowchart TD
    A["User starts a PAM aware service"] --> B["Service calls pam_start"]
    B --> C["Load stack from /etc/pam.d/service"]
    C --> D["auth group verifies identity"]
    D --> E{"auth result"}
    E -- Fail --> Z["Access denied and event logged"]
    E -- Pass --> F["account group checks expiry and locks"]
    F --> G{"account result"}
    G -- Fail --> Z
    G -- Pass --> H["session open sets up the environment"]
    H --> I["User works in the session"]
    I --> J["session close cleans up"]
    J --> K["Service calls pam_end"]
```

The diagram shows why a failed account check denies access even when authentication succeeded. It also shows that session setup is a distinct phase, which is where modules such as `pam_motd`, home directory mounting, and cgroup setup run.

## Practical: inspecting and testing PAM

The following commands are safe read-only inspections on Ubuntu 24.04 or Kali 2025.x.

To list all PAM service configurations:

```bash
ls -l /etc/pam.d/
```

To read a specific stack:

```bash
cat /etc/pam.d/sudo
cat /etc/pam.d/common-auth
```

To find which modules are installed and linked to a service:

```bash
pam-auth-update --list
```

On Debian-based systems, `pam-auth-update` is the supported way to enable common features such as fingerprint authentication or Kerberos. It generates the common files and reduces the risk of hand-editing errors. Direct manual edits to `common-*` files can be overwritten by a later package update, so prefer the tool where possible.

To test whether an account can authenticate without opening a session, you can use a small program linked against libpam, but this is advanced and should be done only in a lab. A simpler practical test is to attempt SSH login as a test user and observe `/var/log/auth.log` on Debian or `/var/log/secure` on RHEL:

```bash
sudo tail -f /var/log/auth.log
```

Illustrative log lines for a successful public-key login include references to the user, source address, and authentication method. Failed password attempts produce "Failed password" messages. These logs are the primary detection source for authentication attacks.

> [!warning]+ Authorized use only
>
> Never experiment with PAM configuration on a production or shared machine. A broken PAM stack can lock out every user, including root, and may require booting into recovery mode to repair. Always work in a lab VM, keep a root shell open, and take a snapshot before changes. Test with dummy credentials only.

## Security analysis

PAM-related attack patterns include:

- Authentication bypass through a misordered or overly permissive `sufficient` module.
- Weak password hashing if `pam_unix` is configured with an outdated scheme such as DES or MD5 instead of yescrypt or SHA-512.
- Lockout weaknesses where repeated failures are not limited, enabling brute-force attacks. The `pam_faillock` module on RHEL or `pam_tally2` on older systems implements retry limits.
- Backdoor modules or modified configuration planted by an attacker with root access, for example a rule that accepts a secret password for any user.
- Home directory auto-mounting through `pam_mkhomedir`, which if misconfigured can create world-writable directories.

Detection measures:

```bash
ls -l /etc/pam.d/
sudo find /lib/security /lib/x86_64-linux-gnu/security -type f -newermt '2026-11-01' 2>/dev/null
grep -R 'nullok\|md5\|descrypt' /etc/pam.d/ 2>/dev/null
```

The first shows configuration file ownership and modes; they should be owned by root and not writable by others. The second lists recently changed module files, which may indicate tampering. The third searches for weak hashing or passwordless options. File-integrity tools such as AIDE or Tripwire provide stronger detection by comparing checksums against a baseline.

Remediation for weak hashing is to update the `pam_unix` arguments and force a password change so hashes are regenerated with the stronger scheme. Remediation for missing lockout is to add `pam_faillock` to the auth stack. Remediation for suspected tampering is to restore configuration from a trusted source, rotate credentials, and investigate how root was obtained. Related hardening is discussed in [[Password-Management]] and [[Privilege-Escalation-Misconfigurations]].

## Advanced: PAM in enterprise environments

PAM is the local integration point for centralized authentication. The `pam_sss.so` module connects to SSSD, which can authenticate against LDAP, FreeIPA, or Active Directory. The `pam_krb5.so` module obtains Kerberos tickets. Smart-card login uses `pam_pkcs11.so` or `pam_p11.so`. Multi-factor setups may insert a module that requires a one-time code after the password module succeeds.

A common enterprise pattern is to use `[success=done default=ignore]` control expressions so that a successful centralized authentication completes the stack, while failure falls through to a local account for break-glass access. Getting these expressions right requires understanding both PAM's control language and the directory service behaviour, and it should be tested with a non-production account.

Another advanced area is the interaction between PAM and systemd. The `pam_systemd.so` module registers the session with systemd, which creates a cgroup for it and makes the session visible to `loginctl`. This is why `loginctl list-sessions` shows user sessions; the information originates in the PAM session hook. Container environments often deliberately omit `pam_systemd` because there is no systemd session manager inside the container.

PAM also plays a role in password changes for remote services. When a user changes an LDAP password through `passwd`, pam_unix may be bypassed and pam_sss handles the operation, propagating the change to the directory. Misconfiguration here leads to the confusing situation where a password appears to change locally but remote authentication still uses the old value.

## Resource limits and session setup

The session group of the PAM stack is where much of the user environment is established, and it is often overlooked. The `pam_limits.so` module applies the rules in `/etc/security/limits.conf` and files under `/etc/security/limits.d/`, setting limits such as the maximum number of open files, the maximum process count, and the maximum core dump size. These limits matter for both stability and security: a user who can open unlimited processes can exhaust system resources, and a user who can create unlimited core dumps may write large files to disk.

A typical limits entry looks like:

```text
@students hard nproc 50
alice soft nofile 4096
```

The first line limits the `students` group to 50 processes, with `hard` meaning the user cannot raise the limit themselves. The second sets a soft limit of 4096 open files for alice, which she may increase up to the hard limit. For these rules to take effect, `pam_limits.so` must be present in the session stack of the relevant service, which it is by default on most distributions.

Other session modules include `pam_umask.so`, which sets the default file creation mask, and `pam_env.so`, which loads environment variables from configuration files. The `pam_systemd.so` module registers the session with systemd so it appears in `loginctl`. In containers this module is often omitted because there is no host session manager. Understanding that environment variables and limits originate in the PAM session phase explains why they can differ between a local console login, an SSH session, and a cron job, which does not go through PAM at all.

## Common mistakes and misconceptions

Thinking PAM only handles passwords is wrong. It also handles account checks and session setup.

Editing common PAM files directly on Debian is risky because `pam-auth-update` may overwrite them; prefer the tool.

Believing `required` stops the stack on failure is wrong; only `requisite` stops immediately. `required` continues so the user cannot learn which check failed.

Assuming all distributions use the same PAM files is wrong; RHEL uses `system-auth` and `password-auth` rather than the Debian `common-*` set.

Forgetting that a failed account check denies login even when the password was correct is a frequent source of confusion.

## Summary

PAM is the pluggable framework that connects applications to authentication, account, session, and password mechanisms. Stacks in `/etc/pam.d` combine modules with control flags that decide how results propagate. Understanding PAM explains why SSH, sudo, and login can share one password policy, and it gives administrators a place to implement lockout, strong hashing, and centralized authentication consistently.

## References

- [pam(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pam.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pam.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/pam.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux-PAM documentation](http://www.linux-pam.org/Linux-PAM-html/) — Linux-PAM project, current. Accessed 2026-11-25.
- [pam_unix(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_unix.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pam_faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Debian PAM configuration reference](https://wiki.debian.org/PAM) — Debian community, current. Accessed 2026-11-25.
