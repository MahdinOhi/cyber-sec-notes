---
title: /etc/shadow
aliases:
  - etc-shadow
  - Shadow File
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# /etc/shadow

> [!info]+ Key idea
>
> `/etc/shadow` stores password hashes and ageing information for local accounts, readable only by root. Keeping hashes out of the world readable password file makes offline password cracking much harder.

## Introduction and purpose

A password stored in plain text would be useless as a secret: anyone who could read the file could log in. A hash is a one way transformation of the password, so the system can compare a typed password with the stored value without keeping the original. But even a hash can be attacked offline if an attacker can read it and try many guesses quickly.

Linux solves this by placing hashes in `/etc/shadow`, a file readable only by root. The world readable `/etc/passwd` holds a placeholder instead. This separation is a simple and effective access control: a normal user cannot read the hashes, so they cannot crack them offline from the local machine. See [[etc-passwd]] and [[Identification-and-Authentication]].

> [!warning]+ Root can still read it
>
> The protection depends on root being trustworthy. A process with effective UID 0 can read the file. This is why privilege escalation to root is so serious and why password hashes are also a target in credential theft. See [[Privilege-Escalation-AC]].

## Depth level 1: fundamentals

### The nine fields

Each line has nine colon separated fields.

1. User name, matching an entry in `/etc/passwd`.
2. Password hash, or a special marker such as `!` or `*`.
3. Days since the epoch when the password was last changed.
4. Minimum days before the password may be changed again.
5. Maximum days for which the password is valid.
6. Days of warning before expiry.
7. Days after expiry before the account is disabled.
8. Days since the epoch when the account expires.
9. Reserved field.

A line might look like `alice:$6$salt$hash:19500:0:90:7:14::`. Treat this as an illustration of the format; real hashes and dates differ.

### Hash prefixes

The prefix of the hash reveals the algorithm. `$1$` is MD5 based crypt, `$5$` is SHA-256 crypt, `$6$` is SHA-512 crypt, and `$y$` or `$2y$` indicates bcrypt on some systems. Modern systems should use a slow, salted algorithm. The salt is stored with the hash so that identical passwords produce different stored values. See [[Identification-and-Authentication]].

### Locked accounts

An exclamation mark at the start of the password field effectively locks the password, because the resulting string cannot match a valid hash. An asterisk often marks an account with no password login. A field beginning with `!` may also indicate that the account was locked with `passwd -l`.

## Depth level 2: technical internals

### How verification works

When a user types a password, PAM calls a module that reads the shadow entry for that user. The module extracts the algorithm and salt, computes a hash from the typed password and that salt, and compares the result with the stored hash. If they match, authentication succeeds. The plaintext password is never stored and is discarded after the check. See [[PAM-Architecture]].

### File permissions and access

A typical shadow file is owned by root and has mode 640 or 600. Some systems use a group such as shadow with mode 640 so that specific privileged programs can read it. Programs that need to verify passwords usually run as root or use a privileged helper. A normal user trying to read the file receives a permission denied error, which is the expected and correct result.

```mermaid
flowchart TD
    A["User types a password"] --> B["PAM module reads shadow entry as root"]
    B --> C["Extract algorithm and salt from stored hash"]
    C --> D["Hash the typed password with the same salt"]
    D --> E{"Hashes match"}
    E -->|No| F["Log failure and deny"]
    E -->|Yes| G["Check ageing fields"]
    G --> H{"Account and password valid"}
    H -->|No| F
    H -->|Yes| I["Allow authentication"]
```

The ageing check is part of authentication. An account with an expired password may be forced to change it before use.

### Relationship to passwd and group

The shadow file must have a matching entry in `/etc/passwd`. Group membership is not stored here; it lives in `/etc/group`. A consistent change to an account often touches all three files, which is why dedicated tools are used. See [[etc-group]].

## Depth level 3: security analysis

### Offline cracking

If an attacker copies the shadow file, they can test password guesses without attempting logins. A slow hash increases the cost per guess. A unique salt prevents precomputed tables from applying to many accounts. An weak algorithm such as MD5 crypt is much faster to attack than SHA-512 crypt or bcrypt. Check the prefixes in your lab and plan upgrades for old hashes.

### Exposure through backups

Backups of the shadow file may be stored with weaker permissions than the original. An attacker who finds a backup can crack hashes offline. Protect backups with the same care as the live file and encrypt them.

### Ageing as a control

Password ageing limits the useful lifetime of a stolen password. A maximum age forces periodic change; a minimum age prevents immediate reuse; a warning period gives the user notice. Overly aggressive ageing encourages users to write passwords down, so balance the policy.

### Detection

Audit reads of the shadow file by unexpected processes and any writes to it. Watch for changes to hash prefixes that weaken the algorithm. Alert on locked accounts being unlocked. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Do not attempt to crack any real password.

### Inspecting the file safely

```bash
# Show file mode and owner without reading content
ls -l /etc/shadow

# As root, show ageing fields for a lab user without printing the hash
sudo chage -l alice

# As root, show only the hash prefix for a lab user
sudo awk -F: '$1 == "alice" {print substr($2, 1, 4)}' /etc/shadow
```

- `ls -l` shows owner and mode. A typical result is root owned with mode 640 or 600.
- `chage -l alice` prints the ageing fields in readable form. The `-l` flag means list.
- `awk -F: '$1 == "alice" {print substr($2, 1, 4)}'` prints the first four characters of the hash field, revealing the algorithm prefix without exposing the full hash.

Expected output for `ls -l` shows restricted permissions. A normal user attempting `cat /etc/shadow` should see permission denied. Common errors include forgetting sudo, which produces exactly that denial. See [[etc-passwd]].

### Managing password policy

```bash
# Set password ageing for a lab user
sudo chage -M 90 -m 7 -W 7 alice

# Lock and unlock the account
sudo passwd -l alice
sudo passwd -u alice

# Verify the settings
sudo chage -l alice
```

- `chage -M 90` sets the maximum age to 90 days. `-m 7` sets a minimum of seven days between changes. `-W 7` sets a seven day warning.
- `passwd -l` locks the password by prepending a marker. `passwd -u` unlocks it.
- The final `chage -l` verifies the changes.

Expected output is a set of labelled date and limit lines. These commands change account policy, so keep them in the lab. A common error is locking an account and then being unable to test login; remember to unlock it.

## Depth level 5: advanced topics

### Hash algorithms and cost

Slow hash functions are designed to make each guess expensive. SHA-512 crypt allows a configurable number of rounds. bcrypt and scrypt add memory cost, which makes hardware attacks harder. Argon2 is a modern design that resists both CPU and GPU attacks. The system chooses an algorithm through PAM configuration and the library that implements crypt.

### System accounts and locked passwords

Service accounts often have `!` or `*` in the password field because they should never be logged into with a password. They authenticate through keys, certificates, or a service mechanism. A service account with a usable password is a risk because it may hold broad rights.

### Centralised authentication

In a domain environment, password hashes live on a directory server rather than locally. The local shadow file may hold only a cached credential or a placeholder. Tools such as SSSD handle this. The same design principle applies: the hash store is protected and audited. See `11-Identity-and-Access-Management/` in this vault.

### Secure recovery

If the root password is lost, recovery usually involves booting from external media and editing the shadow file. This is a legitimate administrative procedure but also an attack path if physical access is available. Full disk encryption and Secure Boot protect against offline tampering. See `02-Boot-Security/` in this vault.

## Worked example: auditing password policy

An administrator wants to verify that no local account has a weak or non-expiring password. Use `sudo awk -F: '{print $1, substr($2,1,4), $3, $5}' /etc/shadow` to list user names, hash prefixes, last change days, and maximum age. Look for prefixes indicating fast algorithms, a maximum age of 99999, which effectively disables expiry, and system accounts with usable hashes. For each finding, decide whether to update the hash, set an expiry, or lock the account. Keep the output secure because it reveals policy weaknesses. See [[Identification-and-Authentication]].

## Field reference table

| Field | Meaning | Security relevance |
|---|---|---|
| Name | Account name | Must match passwd |
| Password | Hash or lock marker | Protect from offline cracking |
| Last change | Days since epoch | Tracks password age |
| Minimum | Days before change allowed | Prevents immediate reuse |
| Maximum | Days before change required | Limits stolen password lifetime |
| Warning | Days of warning | User notice |
| Inactive | Days after expiry before lock | Grace period |
| Expiry | Account expiration date | Disables account |
| Reserved | Unused | Usually empty |

## Password policy fields in detail

The ageing fields turn the shadow file into a policy store. The last change field counts days since the epoch, which lets tools compute age without storing a date string. The minimum field prevents a user from cycling passwords repeatedly to return to a favourite value. The maximum field forces periodic change and limits the window in which a stolen password remains useful. The warning field gives notice before expiry. The inactive field disables the account after expiry if the user has not logged in. The expiry field can disable the account on a fixed date regardless of password state.

Interpreting these fields correctly matters. A maximum value of 99999 effectively disables expiry. A last change value of zero means the password must be changed at next login. An empty expiry field means no account expiration. A locked password combined with a future expiry produces an account that cannot be used at all. Use `chage -l` to read the fields in a readable form before drawing conclusions. See [[Identification-and-Authentication]].

## Hash migration

Systems often contain a mix of hash algorithms because entries are upgraded only when a user changes a password. An old fast hash remains an exposure until that happens. Administrators can force a change or rehash from a known password during a controlled process. Migrating to a stronger algorithm should preserve the salt behaviour and be tested in a lab. Never convert a hash by guessing the password in a production environment. See the NIST identity guidelines in the references.

## Protecting the shadow file

File permissions are the first layer. Root ownership and mode 600 or 640 prevent ordinary users from reading hashes. The second layer is filesystem or disk encryption, which protects the file when the machine is off. The third layer is audit monitoring, which records an unexpected read or write. The fourth layer is centralised logging, which preserves evidence if the host is compromised. Together these make offline cracking and silent tampering difficult. See [[Access-Control-Auditing]].



## Scenario review

A protected hash store makes offline guessing expensive and keeps secrets away from ordinary users.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A hash begins with a fast algorithm prefix; describe the risk and the upgrade.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

An account shows a maximum age of 99999; explain the policy effect.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A backup of the file is stored with loose permissions; describe the exposure.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Salt: random value stored with a hash so guesses cannot be precomputed
- Hash prefix: characters that identify the hashing algorithm
- Password ageing: fields that limit the lifetime of a password
- Locked account: an account whose password field begins with a lock marker
- Slow hash: a function designed to make each guess expensive
- Offline cracking: testing password guesses against a stolen hash file

### Review questions

1. What are the nine fields of a shadow line?
2. Which prefixes indicate stronger hash algorithms?
3. How does a salt defeat precomputed tables?
4. What does a maximum age of 99999 mean?
5. Why must backups of this file be protected as carefully as the original?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Expecting `/etc/passwd` to contain the hashes.
- Reading the shadow file as a normal user and treating the denial as a fault.
- Using a fast hash algorithm because it is the default on an old system.
- Forgetting that backups may expose hashes.

## Summary

`/etc/shadow` holds password hashes and ageing fields with root-only access. The hash prefix reveals the algorithm, and a unique salt prevents precomputed attacks. Strong slow hashing, sensible ageing, locked system accounts, and protected backups make the file a solid authentication store.

## References

- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [PAM(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pam.7.html) — Linux man-pages project. Accessed 2026-11-25.
- [NIST SP 800-63B: Digital Identity Guidelines](https://doi.org/10.6028/NIST.SP.800-63b-4) — NIST. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [[etc-passwd]] and [[Identification-and-Authentication]].
