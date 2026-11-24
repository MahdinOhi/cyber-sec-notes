---
title: Password Management on Linux
aliases:
  - Linux Passwords
  - passwd Command
  - chage
tags:
  - linux
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Password Management on Linux

> [!info]+ Key idea
>
> Linux password management covers how passwords are set, hashed, aged, and verified. The `passwd` command updates a hash stored in `/etc/shadow`, while `chage` controls expiry, and PAM modules enforce complexity and lockout at authentication time.

## Introduction and purpose

Passwords remain the most common authentication factor on Linux systems, despite the growth of SSH keys, certificates, and hardware tokens. Managing them well means ensuring that hashes are strong, that passwords are changed when needed, that weak or empty passwords are rejected, and that the whole process is auditable. Poor password management is one of the most common causes of account compromise.

It is important to separate the different pieces of the system. The `passwd` command changes a password by computing a new hash and writing it to `/etc/shadow`. The `chage` command changes the ageing fields in the same file. PAM modules such as `pam_unix` and `pam_pwquality` enforce policy when a password is changed and when a user authenticates. These components cooperate, but they are distinct, and confusing them leads to incorrect conclusions such as believing that `chage` sets password complexity.

Password management connects to [[shadow-File]], [[PAM]], [[Account-Locking]], [[Password-Management]] practices, and the cryptographic discussion of hashing in the cryptography domain. It also relates to [[Root-User]] and [[Sudo]] because administrative password policy is often stricter than for ordinary users.

## How a password change works internally

When a user runs `passwd`, the following happens:

1. The program may prompt for the current password and verifies it through PAM, unless the caller is root.
2. The new password is checked against policy, historically by `pam_unix` with the `obscure` option and on modern systems by `pam_pwquality`, which checks length, character classes, dictionary words, and similarity to the old password.
3. A random salt is generated.
4. The password and salt are passed to a password-hashing function, commonly yescrypt or SHA-512 crypt, which performs many iterations to produce a derived value.
5. The algorithm identifier, salt, and derived value are combined into an encoded string and written to the user's shadow entry.
6. The shadow file is updated atomically, with a lock to prevent concurrent writes.

The resulting string looks like `$y$j9T$...` for yescrypt or `$6$salt$hash` for SHA-512 crypt. Verification later recomputes the derivation using the stored salt and compares the result. The salt ensures that identical passwords produce different hashes, and the high iteration count or memory cost makes guessing expensive. See [[shadow-File]] for the field format and the cryptography domain for the underlying mathematics.

The `passwd` binary is setuid root, which is how an ordinary user can write to `/etc/shadow`. Its security depends on correct privilege handling; a flaw in it would be a local privilege-escalation vulnerability. Setuid mechanisms are explained in [[SUID]].

## Practical: changing and managing passwords

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative. Use dummy passwords in labs.

Change your own password:

```bash
passwd
```

The program prompts for the current password, then the new password twice. It reports success with `passwd: password updated successfully`, or an error if the policy rejected the choice.

Change another user's password, as root:

```bash
sudo passwd alice
```

Root does not need to know the old password. This is how an administrator issues a new password after a forgotten-password request.

Show account password status:

```bash
sudo passwd -S alice
```

Illustrative output:

```text
alice P  11/24/2026 0 99999 7 -1
```

The status letter is `P` for a usable password, `L` for locked, or `NP` for no password.

Lock and unlock a password:

```bash
sudo passwd -l alice
sudo passwd -u alice
```

Locking prefixes the hash with `!`. It is one part of [[Account-Locking]], but it does not block SSH key or sudo access.

Delete a password entirely, leaving the account with no password:

```bash
sudo passwd -d alice
```

This is dangerous and should almost never be used. It creates an account that can be authenticated with an empty password where the service permits it.

Force a password change at next login:

```bash
sudo chage -d 0 alice
```

This sets the last-change day to zero, making the password immediately expired. The user is prompted to choose a new one at login.

Set ageing parameters:

```bash
sudo chage -m 1 -M 90 -W 7 alice
```

This enforces a minimum of one day between changes, a maximum lifetime of 90 days, and a warning period of seven days. View the result with `chage -l alice`.

Set an account expiry date:

```bash
sudo chage -E 2026-12-31 alice
```

This disables the account entirely after the given date, regardless of password state. Note the difference between password expiry, which the user can resolve by changing the password, and account expiry, which requires administrative action.

Check password policy configuration:

```bash
grep -R 'pam_pwquality\|pam_unix' /etc/pam.d/
cat /etc/security/pwquality.conf 2>/dev/null
```

The first shows which PAM modules are active for password changes. The second reveals settings such as `minlen`, `minclass`, and `difok`, which control minimum length, character classes, and how many characters must differ from the old password.

> [!warning]+ Authorized use only
>
> Practise password commands only on a local lab VM or an authorized system. Use generated dummy passwords, never real credentials. Never test password-guessing tools against accounts you are not authorized to assess.

## Password policy and PAM

Password complexity is enforced by PAM when the password is changed, not by the shadow file itself. On Debian and Ubuntu, the `pam_pwquality` module reads `/etc/security/pwquality.conf`. Typical settings include:

```text
minlen = 12
minclass = 3
difok = 4
retry = 3
```

These mean a minimum length of 12 characters, at least three character classes, at least four characters different from the previous password, and three attempts before the operation fails.

On RHEL systems, `pam_pwquality` is also used but the configuration file location and defaults may differ. Older systems used `pam_cracklib`, whose options are similar but whose names differ, such as `cracklib` arguments passed directly to `pam_unix` in older Debian releases. Recognising which module is configured avoids applying the wrong settings.

Retry limits for failed logins are implemented by `pam_faillock` on RHEL and recent Debian, or the older `pam_tally2` on legacy systems. These are authentication controls rather than password-change controls, and they belong to [[PAM]] and [[Account-Locking]].

Modern guidance from NIST in SP 800-63B has shifted away from arbitrary complexity rules and frequent forced rotation. The current recommendation favours long passwords, screening against known-breached values, and rotation only when compromise is suspected. Linux can support this by setting a long minimum length, avoiding short maximum lifetimes, and using a breached-password check where available. When writing policy, prefer length over complex character requirements because longer passwords have more entropy and are easier for users to remember correctly.

## Security analysis

Password management weaknesses include:

- Weak hashing schemes such as DES or MD5 crypt that allow fast offline guessing.
- Short or empty passwords, especially on service or break-glass accounts.
- Password reuse across accounts and systems, which turns one breach into many.
- Generic shared passwords that defeat accountability.
- Passwords passed on command lines, where they appear in the process table and shell history.
- No lockout policy, enabling online brute-force attacks.
- Password ageing set so aggressively that users write passwords down or choose predictable patterns.

Detection commands:

```bash
sudo awk -F: '$2 ~ /^\$1\$/ {print $1}' /etc/shadow
sudo awk -F: '($2 == "") {print $1}' /etc/shadow
sudo passwd -S root
grep -R 'pam_pwquality\|pam_faillock' /etc/pam.d/
```

The first finds MD5-crypt hashes that should be upgraded. The second finds empty password fields. The third checks root's status. The fourth confirms that policy and lockout modules are configured.

Remediation for weak hashes is to update PAM to use yescrypt or SHA-512 and force a password change so the stored value is regenerated. Remediation for missing lockout is to add `pam_faillock`. Remediation for weak passwords is to enforce a longer minimum length and screen new passwords against a breached-password list. Because password changes write to a sensitive file, audit rules on `/etc/shadow` provide detection of unauthorized changes. [[shadow-File]] and [[Audit-Framework]] cover these areas.

## Advanced: hashing cost and password storage design

The strength of a stored password depends on the hashing scheme and its cost parameters. SHA-512 crypt applies thousands of iterations, which slows guessing but is still efficient on GPUs. Yescrypt and Argon2 are memory-hard, meaning they require substantial RAM per guess, which dramatically raises the cost of large-scale cracking. Choosing a memory-hard scheme is one of the most effective defences against offline attack after a hash leak.

The salt must be random and unique per account. Without it, identical passwords produce identical hashes, letting an attacker crack many accounts at once with a single effort. The encoded hash string stores the salt alongside the derived value so verification is possible without a separate database.

Password managers change the threat model. If users generate long unique random passwords stored in a manager, the per-account password can be very strong, and the risk shifts to protecting the manager's master password and vault. SSH keys and certificates remove the password from routine authentication entirely, which is why key-based SSH is recommended in [[SSH-Authentication-Linux]].

Another advanced concern is password hashing in web applications versus system authentication. Linux uses PAM and the schemes above for local accounts, but an application should use a dedicated password-hashing library such as Argon2id and never reuse the system's crypt interface. This distinction is important when auditing a full stack; the cryptography domain covers application password storage in detail.

## Policy trade-offs in practice

Choosing a password policy means balancing security against usability. Long minimum lengths are effective because they increase the search space dramatically. Complexity requirements that force mixed case, digits, and symbols add some entropy but often lead users to predictable patterns such as "Password1!". Frequent forced rotation has largely fallen out of favour because it encourages small predictable changes; current NIST guidance recommends rotation on evidence of compromise rather than on a fixed schedule.

A reasonable modern policy for interactive accounts is a minimum length of 14 or more, screening against known-breached passwords, a generous maximum lifetime or no forced expiry, and account lockout after several failed attempts. On Linux this translates to `pam_pwquality` settings focused on `minlen`, optionally a breached-password check, `pam_faillock` for lockout, and shadow ageing that does not force frequent changes. Service accounts should use long random credentials or, better, keys or tokens with no interactive password at all.

Another trade-off concerns passphrases versus random passwords. A passphrase of several words can be both long and memorable, which reduces the temptation to write it down. A random password generated by a manager has higher entropy per character but requires the manager. Both are better than a short complex-looking password. The role of password managers is discussed in the cryptography domain.

## Common password command errors

`passwd: Authentication token manipulation error` usually means `/etc/shadow` is not writable, the filesystem is full, or the account has no shadow entry. Check `df -h` and run `pwck`.

`passwd: You may not view or modify password information for alice` means a non-root user tried to change another account's password. Use sudo or log in as that user.

`BAD PASSWORD: The password is shorter than 8 characters` comes from `pam_pwquality` or the older `pam_cracklib`. Choose a longer password; do not weaken the policy to accept it.

`passwd: Have exhausted maximum number of retries for service` means the configured number of attempts was reached. Wait or contact an administrator if lockout is active.

`getent shadow alice` returning nothing on a domain-joined host is expected if alice is a directory account; password changes then go through SSSD to the directory, and local shadow fields are irrelevant.

## Password changes in enterprise environments

On a domain-joined Linux host, `passwd` may change a directory password rather than a local hash. The PAM stack for `passwd` includes `pam_sss`, which forwards the change to LDAP or Active Directory. Policies such as complexity and history are then enforced by the directory, and local `pwquality.conf` settings may have no effect. Administrators must know which system is authoritative before tuning a policy.

For service accounts, the modern preference is to avoid passwords entirely. SSH keys with restrictions, TLS client certificates, or short-lived tokens remove the reusable secret that passwords represent. Where a password is unavoidable, it should be long, random, stored in a secrets manager, and rotated automatically. Passing such a password in an environment variable or command line is unsafe because it is visible in process listings and logs.

## Verifying policy actually applies

A policy file that contains a setting is not proof that the setting is in effect. Distribution PAM stacks include multiple files, and later modules or include files can change behaviour. After changing password policy, create a throwaway test account and attempt to set passwords of increasing weakness, observing which ones are rejected. This empirical test is more reliable than reading configuration alone.

```bash
sudo useradd -m pwtest
sudo passwd pwtest
sudo userdel -r pwtest
```

Use dummy values and delete the test account afterwards. Similarly, after enabling `pam_faillock`, test with a non-production account and confirm the lock and its release. Verification belongs in every policy change because a misordered PAM stack can silently do nothing or lock out everyone.

## Common mistakes and misconceptions

Passing a password on a command line, for example with `echo password | passwd`, exposes it in process listings and shell history. Use the interactive prompt or a secure input mechanism.

Believing `passwd -l` disables the whole account is wrong; other authentication paths may remain.

Confusing password expiry with account expiry leads to incorrect expectations about what a user can fix themselves.

Assuming complexity rules guarantee strong passwords is wrong; length and uniqueness matter more, and predictable patterns still pass many rules.

Editing `/etc/shadow` directly to set a password is dangerous; use `passwd` so hashing and locking are handled correctly.

## Password policy verification in practice

After configuring a policy, verify it with a disposable account in a lab. Attempt a short password, a password containing only lowercase letters, and a password that differs from the previous one by only one character. Each should be rejected if the policy is active. Then confirm that a compliant password is accepted. Delete the test account afterwards.

```bash
sudo useradd -m pwtest
sudo passwd pwtest
sudo userdel -r pwtest
```

Illustrative output for a rejected password:

```text
BAD PASSWORD: The password is shorter than 12 characters
```

The exact message depends on the installed module and configuration. [[Password-Management]] above describes `pam_pwquality` settings, and [[PAM]] explains how the stack invokes them. If a policy appears not to apply, check whether another PAM file overrides the setting or whether the account comes from a directory service with its own rules. [[passwd-File]] explains NSS sources.

## Password ageing and account state

The ageing fields in the shadow file can make an account unusable even when the password is correct. A password that has expired forces a change at login; an account that has expired refuses login entirely. The distinction is described in [[shadow-File]] and [[Account-Locking]]. View both with:

```bash
sudo chage -l alice
```

Illustrative output:

```text
Last password change                                    : Nov 24, 2026
Password expires                                        : Feb 22, 2027
Account expires                                         : never
```

If a user reports that login fails immediately after a password change, check whether the account expired or whether the minimum age prevents the change they attempted. [[Login-Shells]] covers the shell stage that follows authentication, and [[SSH-Authentication-Linux]] covers the remote case.

## Password storage for service accounts

Service accounts should not have interactive passwords. Prefer an SSH key with restrictions, a TLS client certificate, or a token issued by a secrets manager. Where a static credential is unavoidable, generate a long random value, store it in a protected file with mode 600, and inject it at runtime rather than exporting it globally. [[Environment-Variables-Linux]] explains why environment variables are not a safe resting place for secrets.

If a service account does have a password, lock it with `passwd -l` after any necessary setup so it cannot be used for password login, and confirm that the service still works. [[Account-Locking]] explains why locking a password does not stop daemons or key-based access. [[Privilege-Escalation-Misconfigurations]] notes that service-account credentials are a common target after an initial compromise.

## Password recovery and break-glass access

Forgetting a root password is a common lab scenario. Recovery requires console or single-user access, which is why physical or hypervisor control is equivalent to full administrative control, as discussed in [[Root-User]]. In a cloud environment the provider's serial console or rescue image serves the same role. Document the procedure before it is needed and protect the recovery path with strong authentication.

After any recovery, rotate credentials that might have been exposed during the process and review logs for unexpected access. Treat the event as a security incident until proven otherwise. [[Linux-Logging]] and [[Audit-Framework]] describe the logging that helps reconstruct what happened. [[User-Deletion]] and [[Account-Locking]] cover the account actions that may follow.
## Summary

Linux password management combines the `passwd` command for hash updates, `chage` for ageing, and PAM for policy and lockout. Strong memory-hard hashing, unique salts, sensible length-focused policy, and careful handling of expiry and locking form the core of a sound approach. Auditing shadow file permissions, hash schemes, and empty password fields is a practical way to verify that policy is actually applied.

## References

- [passwd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/passwd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chage(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pam_pwquality(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_pwquality.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-63B — Digital Identity Guidelines: Authentication](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST, current. Accessed 2026-11-25.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-25.
