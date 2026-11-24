---
title: Account Locking on Linux
aliases:
  - Locking Linux Accounts
  - Account Disable
tags:
  - linux
  - identity
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Account Locking on Linux

> [!info]+ Key idea
>
> Locking a Linux account means preventing it from being used for authentication without necessarily deleting it. Several mechanisms exist, from prefixing the password hash to expiring the account, and they differ in which login paths they block, so effective disabling requires combining them.

## Introduction and purpose

There are many reasons to disable an account temporarily rather than delete it. An employee may be on leave, an account may be under investigation, a contractor's engagement may be paused, or an administrator may want to preserve audit records that reference the user name. Deleting an account destroys information and can orphan files, so locking is the reversible and usually safer first step.

Locking is also a security control in its own right. After a suspected compromise, disabling the affected account quickly stops further access while preserving the account record and its files for investigation. It is the first action in most incident-response playbooks for a compromised credential.

The subtlety is that "locked" is not a single state on Linux. Different commands set different flags, and some authentication paths ignore those flags. An account can have its password locked but still accept an SSH key, or be expired but still be usable by a daemon that does not consult the shadow ageing fields. Understanding the mechanisms precisely is what makes locking effective. This note builds on [[shadow-File]], [[Password-Management]], [[PAM]], and [[User-Deletion]].

## The locking mechanisms

Linux offers several overlapping ways to prevent account use:

- Prefixing the password hash with `!` using `passwd -l` or `usermod -L`. This blocks password authentication because the stored value no longer matches any computed hash.
- Setting the account expiry date to a past date with `chage -E`, which makes PAM's account check fail.
- Setting the hash field to a value that cannot match, such as a single `!` or `*`, which is how system accounts are marked as having no password login.
- Setting the maximum password age to zero with `chage -M 0` combined with a past last-change date, which forces an immediate change and can be combined with other controls.
- Removing all SSH authorized keys and denying the user in SSH configuration, which blocks the key-based path.
- Removing the account from privileged groups, which reduces the damage if another path remains.

These mechanisms act at different layers. The `!` prefix affects password verification. The expiry field affects the account stage of PAM. SSH keys bypass the local password entirely. A root process or a service configured to run as the user may not consult any of these controls. Therefore, a complete lock considers every path by which the account could be used.

## Practical: locking and unlocking

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative. All commands require root unless stated otherwise.

Lock a user's password:

```bash
sudo passwd -l alice
```

Illustrative output:

```text
passwd: password expired.
```

Actually, on modern systems the typical output is simply:

```text
passwd: password unchanged.
```

or no output at all. The authoritative check is:

```bash
sudo passwd -S alice
```

Illustrative output:

```text
alice L  11/24/2026 0 99999 7 -1
```

The `L` status confirms the password is locked. Inspecting the shadow entry shows the hash now begins with `!`.

Unlock the password:

```bash
sudo passwd -u alice
```

This removes the leading `!` and restores the previous hash. If the lock followed a suspected compromise, do not simply unlock; set a new password with `sudo passwd alice` instead.

Lock with usermod:

```bash
sudo usermod -L alice
```

This has the same effect on the shadow hash as `passwd -l`. The counterpart is `usermod -U alice`.

Expire the account entirely:

```bash
sudo chage -E 0 alice
```

Setting the expiry to `0` means 1 January 1970, which is in the past, so the account is expired immediately. To set a future expiry, use a date such as `2026-12-31`. To remove an expiry, use `chage -E -1`.

Verify the result:

```bash
sudo chage -l alice
```

Illustrative output:

```text
Account expires                                         : Jan 01, 1970
```

Locking root's password on Ubuntu, where this is the default:

```bash
sudo passwd -l root
```

This prevents password login as root but does not prevent sudo or single-user recovery, as discussed in [[Root-User]].

To test the effect safely in a lab, attempt to switch to the locked user:

```bash
su - alice
```

With a locked password, password authentication fails. But if alice has an SSH key and you test over SSH, the login may still succeed, which demonstrates why a single mechanism is not enough.

> [!warning]+ Authorized use only
>
> Lock accounts only on a local lab VM or an authorized system. Never disable accounts on systems you do not administer. In an incident, preserve logs and evidence before changing account state, and follow your organization's response procedure.

## Locking versus expiry versus deletion

These three states are distinct and are often confused.

Locking the password with `passwd -l` prevents password authentication but generally leaves other authentication methods intact. It is reversible with `passwd -u`.

Expiring the account with `chage -E` makes the PAM account stage reject the login, which blocks more paths than password locking because PAM is consulted by login, SSH, and sudo. However, services that do not go through PAM may ignore it. It is reversible by setting a future or empty expiry.

Deleting the account with `userdel` removes the account records entirely. It is the most thorough but also the most destructive, and it creates the orphaned-file and UID-reuse problems described in [[User-Deletion]].

A good offboarding sequence is: lock and expire immediately, investigate and archive data, then delete after the retention period if policy requires. For an incident, lock and expire first, collect evidence, and defer deletion until the investigation is complete.

## The authentication-path problem

The key insight about locking is that Linux has multiple authentication paths, and not all of them consult the same flag.

Password login through a console or SSH with password authentication consults `/etc/shadow` and PAM, so a locked hash or expired account blocks it.

SSH public-key authentication checks `authorized_keys` and the account's validity. A locked password does not necessarily block key login, because no password is checked. However, PAM's account stage still runs by default in OpenSSH when `UsePAM yes` is set, so account expiry does block it. This is why `chage -E 0` is stronger than `passwd -l` for SSH.

Sudo with `NOPASSWD` rules bypasses password authentication entirely, so a locked password does not stop sudo. Removing the user from the sudo group or editing their rules is required.

Cron jobs and daemons that are configured to run as the user do not perform interactive authentication at all, so locking has no effect on them. They must be disabled separately.

Setuid programs run as their owner, not as the invoking user, so they are unaffected by locking the invoking user's password.

A complete lock therefore includes: `passwd -l`, `chage -E 0`, removal of SSH keys, removal from privileged groups, and disabling of any scheduled tasks or services tied to the account.

## Security analysis

Account locking is both a defensive control and a target for attackers.

Attack patterns include:

- An attacker with root access locking out legitimate administrators to cause denial of service or delay response.
- An attacker unlocking or modifying a previously locked account to create a persistence path.
- Reusing a locked account's old password after unlocking, when the original compromise was never remediated.
- Over-reliance on password locking while SSH keys remain valid, giving a false sense of security.

Detection commands:

```bash
sudo passwd -S alice
sudo chage -l alice
grep -R '^[^:]*:[^:]*:0:' /etc/shadow 2>/dev/null
sudo grep -E 'Failed password|Account expired|Locked' /var/log/auth.log
```

The third command is not a standard lock check and should be replaced with a review of shadow status fields for all accounts:

```bash
sudo awk -F: '{print $1, substr($2,1,1)}' /etc/shadow
```

A leading `!` or `*` indicates a locked or non-password account. The fourth command searches authentication logs for relevant events; on RHEL use `/var/log/secure`.

Remediation when an account is found unexpectedly locked is to determine who changed it and why, using audit records. If a legitimate administrator did it, restore access after verifying identity. If not, treat it as an incident and check for other account changes. File-integrity monitoring on `/etc/shadow` and audit watches, as suggested in [[Users]], provide detection.

## Advanced: lockout policy and PAM

Beyond manual locking, systems can lock accounts automatically after repeated failed logins. The `pam_faillock` module maintains a count of failures and denies further attempts for a configured time. A typical configuration in `/etc/pam.d/common-auth` or the distribution-specific equivalent looks like:

```text
auth required pam_faillock.so preauth silent deny=5 unlock_time=900
auth [success=1 default=ignore] pam_unix.so
auth [default=die] pam_faillock.so authfail deny=5 unlock_time=900
account required pam_faillock.so
```

The `deny=5` setting locks after five failures, and `unlock_time=900` releases the lock after 900 seconds. The `preauth` call checks whether the account is already locked, and `authfail` records a failure. The account-stage line is needed so that a locked account is reported correctly.

Getting this stack wrong can lock out all users or fail to lock anyone, so it must be tested carefully in a lab and validated with a non-production account. The exact placement differs between Debian and RHEL configurations, and other modules such as `pam_succeed_if` may be needed to exempt root from lockout.

An alternative is `pam_tally2` on older systems, but it is deprecated in favour of `pam_faillock`. Recognising which module is present prevents using obsolete syntax. [[PAM]] explains the stack mechanism in detail.

Another advanced consideration is time-based access. The `pam_time.so` module can restrict logins to certain hours, and `chage` can expire accounts on a schedule. These are useful for temporary accounts and for enforcing that contractors do not have access outside agreed periods.

## Testing a lock safely in a lab

A lock is only as good as its observed behaviour, so verify it in an isolated VM before relying on it. A simple test matrix covers the paths discussed above. First lock and expire a test user:

```bash
sudo useradd -m -s /bin/bash testuser
sudo passwd testuser
sudo passwd -l testuser
sudo chage -E 0 testuser
```

Then try each path from a separate session. A console or SSH password login should fail. If the user has a key in `authorized_keys`, remove it and test again to confirm that key login was also blocked. A cron job configured to run as the user will still run, which demonstrates that locking does not stop non-interactive execution. A process already running as the user continues until it is terminated.

Test unlocking with `passwd -u` and note what happens to the password. Because the original hash was preserved, the old password works again. This is desirable for a temporary administrative hold but undesirable after a compromise; in that case set a new password instead. Testing these behaviours once in a lab prevents painful surprises during a real incident.

## Recovery after an accidental lock

Accidentally locking the wrong account is a common administrative error. Recovery depends on what was done. If only `passwd -l` was used, `sudo passwd -u username` restores the previous hash and the old password works. If the account was expired with `chage -E 0`, set a future date or `-1` to remove the expiry. If PAM lockout is active, `faillock --user username --reset` clears the failure count on systems that provide that tool.

If all administrative accounts are locked out, recovery requires console or single-user access, which is why keeping a break-glass account with a known credential stored securely is prudent. Such an account should itself be audited and rotated regularly, because it bypasses normal controls. In cloud environments, recovery may involve the provider's serial console or a rescue image, so document the procedure before it is needed.

## Locking in enterprise environments

In environments using centralized identity, locking is usually performed in the directory rather than locally. Disabling an account in Active Directory or FreeIPA propagates to Linux hosts through SSSD, and PAM's account stage honours the disabled state. Local `passwd -l` on such an account may have no effect on directory authentication, or may be overwritten when SSSD refreshes. Know which source is authoritative before acting.

Automation can express the desired state declaratively, for example asserting that a user is absent or that their account is expired. This leaves an auditable record of who authorized the change and when. In an incident, speed matters, so a tested one-command disable procedure is valuable. It should combine every relevant path: password lock, account expiry, key removal, group removal, and session termination.

## Comparison of locking methods

| Method | Blocks password login | Blocks key login | Reversible | Affects services |
|---|---|---|---|---|
| `passwd -l` | Yes | No | Yes | No |
| `chage -E 0` | Yes | Yes, via PAM | Yes | No |
| Remove SSH keys | No | Yes | Yes | No |
| Remove from sudo group | No | No | Yes | No |
| `userdel` | Yes | Yes | No | Breaks them |

The table shows why combining methods is necessary. Password locking alone leaves key login open. Account expiry is stronger because PAM's account stage applies to SSH, but services that bypass PAM are unaffected. Only deletion removes all paths, and it does so destructively. For an immediate response, apply password lock, expiry, key removal, and session termination together; follow with deeper cleanup once the situation is understood.

## Common mistakes and misconceptions

Believing `passwd -l` blocks all access is wrong; SSH keys and NOPASSWD sudo can still work.

Unlocking with `passwd -u` after a compromise restores the old password, which may be known to the attacker; set a new one instead.

Confusing account expiry with password expiry leads to incorrect expectations about what the user can fix.

Assuming a locked account cannot run cron jobs or services is wrong; those do not authenticate interactively.

Forgetting that PAM lockout modules must be present and correctly ordered means a policy may not actually be enforced.

## Summary

Account locking on Linux is a set of mechanisms rather than one switch. Password locking, account expiry, key removal, group removal, and service disabling each block different paths. Because SSH keys and NOPASSWD sudo can bypass a locked password, a complete lock combines several controls. Use locking as the reversible first step in offboarding or incident response, and verify the result by testing every relevant authentication path.

## References

- [passwd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/passwd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [usermod(8) — Linux manual page](https://man7.org/linux/man-pages/man8/usermod.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chage(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pam_faillock(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sshd_config(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sshd_config.5.html) — OpenBSD project, current. Accessed 2026-11-25.
- [NIST SP 800-61 — Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST, current. Accessed 2026-11-25.
