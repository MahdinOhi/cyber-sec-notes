---
title: The /etc/shadow File
aliases:
  - shadow File
  - /etc/shadow
tags:
  - linux
  - authentication
  - passwords
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# The /etc/shadow File

> [!info]+ Key idea
>
> `/etc/shadow` stores local password hashes and ageing information in a file readable only by root. Separating hashes from the world-readable `/etc/passwd` prevents ordinary users from collecting them for offline cracking, and the ageing fields let the system enforce expiry and lockout policy.

## Introduction and purpose

The shadow file is the protected companion to `/etc/passwd`. It holds the actual password hash for each account together with fields that control when the password was last changed, when it expires, and how the account behaves around expiry. The file is owned by root and typically has mode 640 or 600, so a normal user cannot read it. This is the core security improvement over early Unix, which kept hashes in the world-readable passwd file and allowed any local user to launch an offline cracking attack.

Shadow passwords were introduced in the 1980s and became standard in the 1990s. The change required updates to many utilities, because programs that needed to verify a password had to gain privileged access to read the hash. PAM, described in [[PAM]], now provides the common interface that lets applications check passwords without handling the file directly. The setuid `passwd` program and the `login`, `sshd`, and `sudo` paths all rely on this arrangement.

Understanding `/etc/shadow` matters because it is the local store of authentication secrets. Attackers who read it can crack hashes offline and recover passwords, which is why protecting it is a priority. Defenders inspect it to verify hashing strength, detect locked or passwordless accounts, and confirm that ageing policy is applied. The file connects to [[passwd-File]], [[Password-Management]], [[Account-Locking]], and [[PAM]].

## Field format

Each line has nine colon-separated fields. A representative entry is:

```text
alice:$y$j9T$8Kq3...$Xe12...:20180:0:99999:7:::
```

Because the hash string is long, it is shown abbreviated here. The fields are:

- username: the login name, matching an entry in `/etc/passwd`.
- password hash: the encoded hash, or a special value. A leading `!` or `*` means the account is locked or cannot use password authentication. An empty field means no password is required, which is extremely dangerous. The `$y$` prefix indicates the yescrypt scheme on modern Debian and Ubuntu; `$6$` indicates SHA-512; `$1$` indicates the obsolete MD5-crypt.
- last change: the number of days since 1 January 1970 (the Unix epoch) when the password was last changed. The value 20180 corresponds to a date in 2025.
- minimum age: the number of days that must pass before the password may be changed again. This prevents a user from cycling passwords to reuse an old one.
- maximum age: the number of days after which the password expires. The value 99999 effectively means never.
- warning period: the number of days before expiry during which the user is warned at login.
- inactive period: the number of days after expiry before the account is disabled. An empty field means no inactivity lock.
- expiry date: an absolute date, in days since the epoch, when the account itself expires regardless of password status. An empty field means no account expiry.
- reserved: a ninth field reserved for future use, currently empty.

The use of days since the epoch rather than calendar dates is a Unix tradition that is compact but not human-friendly. The `chage` command translates these values into readable dates.

## Hash schemes and why they differ

The string in the password field is not a plain hash. It is an encoded value containing the algorithm identifier, a salt, and the derived hash. For SHA-512 the format is:

```text
$6$salt$hashed_value
```

The `$6$` identifies SHA-512 crypt. The salt is random data unique to the account, and the hashed value is the result of many iterations of the hashing algorithm over the password and salt. The salt ensures that two users with the same password have different hashes, and that precomputed rainbow tables cannot be used directly.

Yescrypt, identified by `$y$`, is the default on recent Debian and Ubuntu releases. It is a memory-hard scheme, meaning it requires a significant amount of RAM to compute, which makes GPU and ASIC cracking much more expensive. Older systems used DES crypt, MD5 crypt (`$1$`), or SHA-256/512 crypt (`$5$`, `$6$`). SHA-512 crypt is still common on RHEL systems and is far better than MD5, but it is not memory-hard. Password hashing is explored in depth in the cryptography domain and in [[Password-Management]].

To see which scheme your system uses without exposing the full hash:

```bash
sudo awk -F: '{print $1, substr($2,1,3)}' /etc/shadow | head -20
```

This prints each account name and the first three characters of its hash field, which reveal the prefix. Treat this output as sensitive and do not share it.

## Practical: inspecting the shadow file

All commands in this section require root. Assume Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

To view permissions and ownership:

```bash
sudo stat -c '%a %U %G %n' /etc/shadow
```

Illustrative output:

```text
640 root shadow /etc/shadow
```

The group is often `shadow`, and mode 640 means only root can write and the shadow group can read. On some systems the mode is 600 and the group is root. Either is acceptable; what matters is that ordinary users cannot read it.

To read a single account's record:

```bash
sudo getent shadow alice
```

`getent shadow` honours NSS and is preferable to grepping the file, though on a local-only system the result is the same.

To see password ageing in readable form:

```bash
sudo chage -l alice
```

Illustrative output:

```text
Last password change                                    : Nov 24, 2025
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```

This translates the numeric shadow fields into dates and explains the policy in a way that is easy to audit.

To find accounts with an empty password field:

```bash
sudo awk -F: '($2 == "") {print $1}' /etc/shadow
```

This should produce no output. An account with an empty password can be logged into with no credential and is a critical finding.

To find accounts with no password login possible:

```bash
sudo awk -F: '($2 ~ /^[!*]/) {print $1}' /etc/shadow
```

These are locked or passwordless-by-design accounts, often system accounts. Root itself may appear here on Ubuntu because its password is locked and sudo is used instead.

To check for weak hash schemes:

```bash
sudo awk -F: '$2 ~ /^\$1\$/ {print $1}' /etc/shadow
```

This finds MD5-crypt hashes, which should be upgraded. Similar patterns can detect DES or other obsolete formats.

To verify consistency between passwd and shadow:

```bash
sudo pwck
```

This reports accounts missing a shadow entry or with malformed fields.

> [!warning]+ Authorized use only
>
> Reading `/etc/shadow` requires root and should be done only on a local lab VM or an authorized system. Never copy real hashes to another machine or share them, and never attempt to crack hashes that you are not explicitly authorized to test. Use generated test hashes in labs, as described in the password-tool modules of this vault.

## Locking and account control

Several shadow field values control whether an account can authenticate. Prefixing the hash with `!` locks the account's password; this is what `passwd -l` and `usermod -L` do. Prefixing with `*` is used for accounts that have no password set and cannot log in with one. Setting the maximum age field to 0 forces a password change at next login. Setting the expiry date to a past value disables the account.

The command `passwd -S alice` gives a compact status:

```bash
sudo passwd -S alice
```

Illustrative output:

```text
alice P  11/24/2025 0 99999 7 -1
```

The status letter is `P` for a usable password, `L` for locked, or `NP` for no password. These states are explored fully in [[Account-Locking]].

It is important to understand that locking a password does not disable every login path. SSH key authentication, sudo rules with `NOPASSWD`, and services that authenticate through other means may still work. A thorough account disable therefore combines password locking, account expiry, key removal, and group removal.

## Security analysis

The shadow file is a high-value target. Attack patterns include:

- Reading the file through a mispermission, a backup, a misconfigured web server, or a compromised root process, then cracking hashes offline.
- Exploiting weak hash schemes such as MD5 or DES that allow fast guessing.
- Creating a new account with a known hash for persistence.
- Modifying the hash field of a legitimate account to a known value.

Detection measures:

```bash
sudo stat -c '%a %U %G' /etc/shadow
sudo find / -xdev -name 'shadow*' -type f -print 2>/dev/null
sudo ausearch -k identity_change 2>/dev/null
```

The first verifies permissions. The second finds shadow copies that may have been left in unexpected places by backups or misconfiguration; each should be justified and protected. The third looks for audit events if a watch on `/etc/shadow` has been configured, as suggested in [[Users]].

AIDE or another file-integrity tool can detect unauthorized modification by comparing checksums with a baseline stored on read-only media. Centralized logging ensures that even a root-level attacker cannot erase evidence of account changes.

Remediation for weak hashes is to update the PAM configuration to use a modern scheme and force a password change, which regenerates the stored hash. Remediation for a shadow copy in an insecure location is to remove it or restrict it. If the file itself was read by an attacker, treat all local passwords as compromised and rotate them.

## Advanced:shadowing in enterprise and containers

On systems joined to a directory, many accounts have no local shadow entry. Their authentication is handled by SSSD or Kerberos through PAM, and `getent shadow` may return only local accounts. Auditing must therefore consider both local files and directory policy. Tools such as `chage` may have no effect on directory-backed accounts, where expiry is set in the directory instead.

In containers, `/etc/shadow` exists inside the image but the container usually has no real login users; it is mostly a placeholder. A root process in a container can read the container's shadow file, but thanks to user namespaces this does not grant access to the host's shadow file. Bind-mounting a host `/etc` into a container is extremely dangerous precisely because it exposes these secrets.

Shadow files also interact with system recovery. If root's hash is lost or corrupted, the standard recovery procedure boots into single-user mode or a live environment and edits the file directly. This is why physical or hypervisor access is equivalent to full control: it bypasses every software control on the file. Full-disk encryption with LUKS, described in the security fundamentals material, mitigates the data-confidentiality aspect of this.

The `getent shadow` output may include entries whose hash begins with `!` followed by a hash, which indicates a locked account that still has a stored hash. This state arises when an account is locked with `passwd -l` and later unlocked, allowing the original password to work again. It is a subtle detail that matters when investigating account history.

## A worked ageing example

Password ageing is easier to understand with a concrete scenario. Suppose an administrator wants a user named contract to have a password that must be changed every 30 days, cannot be changed more than once per day, and gives a seven-day warning. The command is:

```bash
sudo chage -m 1 -M 30 -W 7 contract
```

The `-m` flag sets the minimum number of days between changes, `-M` sets the maximum lifetime, and `-W` sets the warning period. To force the user to change the password at the next login:

```bash
sudo chage -d 0 contract
```

The `-d 0` option sets the last-change day to the epoch, which makes the password immediately expired. At next login, PAM's account and password modules require a change before the session proceeds. This is the standard way to issue a temporary password to a new user.

To set an absolute account expiry, for example at the end of a contract:

```bash
sudo chage -E 2026-12-31 contract
```

After that date, authentication fails at the account stage even if the password is correct. The difference between password expiry and account expiry is important: the former can be resolved by changing the password, while the latter requires an administrator to re-enable the account.

Reading the result with `chage -l contract` shows the translated dates, which confirms the numeric shadow fields were written correctly. Verifying after any ageing change is good practice because the day-based arithmetic is easy to misread.

## Common shadow-related errors

`passwd: Authentication token manipulation error` often means `/etc/shadow` is not writable, the filesystem is full, or the account has no shadow entry. Check disk space with `df -h` and the account with `pwck`.

`getent shadow alice` returning nothing on a domain-joined machine is normal if alice is a directory account; use `getent passwd alice` to confirm the account source.

A hash beginning with `!` followed by another hash indicates a locked account whose password is still stored. Unlocking with `passwd -u` restores the previous password, which may be undesirable if the lock followed a suspected compromise. In that case set a new password instead.

If `pwck` reports that `/etc/shadow` has an entry with no matching passwd record, the orphan should be removed carefully, because it may represent a deleted user whose files still exist.

## Common mistakes and misconceptions

Assuming `/etc/shadow` is encrypted as a whole is wrong. Individual hashes are stored; the file is protected by permissions, not encryption.

Thinking that a locked password means the account cannot log in at all is wrong; other authentication paths may remain.

Copying a hash from shadow into a note or ticket is a security mistake; it is a credential-equivalent secret.

Using `cat /etc/shadow` without root and being surprised by "Permission denied" is normal and desirable.

Assuming every account has a local shadow entry is wrong on domain-joined systems.

## Summary

`/etc/shadow` is the root-only store of local password hashes and ageing policy. Its separation from `/etc/passwd` is a foundational security design, and its nine fields control hashing, expiry, warning, and inactivity. Auditing its permissions, hash schemes, and account states, while protecting it from exposure, is central to local authentication security.

## References

- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chage(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [passwd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/passwd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [crypt(3) — Linux manual page](https://man7.org/linux/man-pages/man3/crypt.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pwck(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pwck.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Debian Wiki — Shadow passwords](https://wiki.debian.org/PasswordsAndSecurity) — Debian community, current. Accessed 2026-11-25.
