---
title: Linux Users and Groups
aliases:
  - Linux Users and Groups
  - Linux Accounts
tags:
  - operating-system-security
  - access-control
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Users and Groups

> [!info]+ Key idea
>
> Linux identifies every account by a numeric user ID and collects accounts into groups by numeric group IDs. File permissions and most access decisions are expressed in terms of these IDs, so understanding users and groups is the foundation of Linux access control.

## Introduction and purpose

When you log in to Linux, you use a name such as alice. The kernel does not use that name. It uses a number called a user ID. Names are for humans; numbers are for the system. Groups work the same way: a group has a name and a numeric group ID. A user has one primary group and may belong to many supplementary groups.

This design is old and simple, but it still drives nearly every access decision. File modes name an owner user ID and an owning group ID. A process carries a user ID and a list of group IDs. The kernel compares the two. If you misunderstand how users and groups are stored, you will misdiagnose permission problems.

> [!note+] Where the data lives
>
> Local account information is stored in `/etc/passwd`, `/etc/shadow`, and `/etc/group`. Networked environments replace or supplement these files with directory services such as LDAP or SSSD. See [[etc-passwd]], [[etc-shadow]], and [[etc-group]].

## Depth level 1: fundamentals

### User types

Linux systems distinguish several kinds of users.

- The root user has user ID 0 and full privileges. It bypasses ordinary permission checks.
- System users are accounts such as daemon, bin, and www-data. They exist to run services and usually have no login shell.
- Regular users are accounts for people, typically with user IDs in a range defined by the distribution, often starting at 1000.
- A service account is an account created for an application, which may be treated as a system user.

User ID 0 is special: any process whose effective user ID is 0 is the superuser. There is nothing magical about the name root; the number is what matters.

### Groups and their purpose

A group is a named collection of users. Its purposes are to simplify permission management and to represent a role. A project directory can be owned by a group so that all members can read it. A device can be made accessible to the group that needs it. A user's primary group is recorded in the account entry and is used for newly created files by default. Supplementary groups come from the group database.

### Membership and effective access

A process's group list is fixed when it starts, based on the user's group memberships at login. Adding a user to a group does not change an already running process. This is a frequent source of confusion. Start a new login session after changing group membership. See [[Process-Credentials-Linux]].

## Depth level 2: technical internals

### The account databases

The file `/etc/passwd` lists every local account with seven colon separated fields: name, password placeholder, user ID, primary group ID, description, home directory, and login shell. The file `/etc/shadow` holds the hashed passwords and ageing fields, readable only by root. The file `/etc/group` lists group names, group IDs, and member names. See the dedicated notes for each file.

Name service switching decides where the system looks for accounts. The configuration file `/etc/nsswitch.conf` lists sources such as files, systemd, ldap, and sss in order. A lookup returns the first match. This lets a machine use local files plus a directory service.

### User and group ID ranges

The kernel itself does not enforce ranges; it treats user IDs as 32 bit numbers. Distributions assign conventions: 0 for root, low numbers for system accounts, and higher numbers for regular users. The `login.defs` file often defines the range for regular users. Knowing these ranges helps you spot an unexpected account.

### How a login builds a process context

```mermaid
flowchart TD
    A["User enters name and password"] --> B["PAM verifies credentials"]
    B --> C["Look up user ID and primary group in account database"]
    C --> D["Look up supplementary groups in group database"]
    D --> E["Session manager starts first process with these IDs"]
    E --> F["Child processes inherit the credential set"]
```

The kernel does not read `/etc/passwd` on every permission check. It reads the account data once at login and stores the resulting IDs in the process credentials. That is why changing the database does not affect running processes.

### Name resolution at check time

When you run `ls -l`, the command prints names by looking up the numeric IDs in the account database. If an ID has no matching entry, it prints the number instead. This is why deleted accounts leave files owned by a number. The kernel enforces permissions using the number, not the name.

## Depth level 3: security analysis

### Account inventory

An attacker who gains a foothold may create a hidden account with a high user ID or a harmless looking name. Regular inventory catches this. Compare the list of accounts with an approved baseline and investigate anything new. Check for accounts with user ID 0 other than root, accounts with a home directory in an unexpected place, and accounts with a login shell that should not have one.

### Weak and stale accounts

Accounts with empty passwords, no expiry, or no recent use are common weaknesses. A service account with a login shell is a risk because it can be used interactively. Disable or lock accounts that are no longer needed. Review accounts with elevated group membership such as sudo, wheel, or adm.

### Group membership risks

Adding a user to a powerful group grants all rights attached to that group. The sudo and wheel groups are obvious examples, but device groups matter too: membership in a group that owns a raw disk device can bypass file permissions. Audit group membership as carefully as account creation. See [[Sudo-Architecture]].

### Detection

Monitor changes to `/etc/passwd`, `/etc/group`, and `/etc/shadow` with the audit subsystem or file integrity tools. Windows has an equivalent concern with local group changes. A new user in an administrative group is a high value alert. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. Creating accounts changes system state, so keep it isolated.

### Inspecting users and groups

```bash
# Show the current user and group memberships
whoami
id
groups

# List all local users with their user ID and login shell
cut -d: -f1,3,7 /etc/passwd

# List all groups with their group ID
cut -d: -f1,3 /etc/group
```

- `whoami`, `id`, and `groups` read the current process credentials and account database.
- `cut -d: -f1,3,7 /etc/passwd` splits lines on the colon delimiter (`-d:`) and prints fields 1, 3, and 7, which are name, user ID, and shell. See [[etc-passwd]].
- `cut -d: -f1,3 /etc/group` prints group name and group ID. See [[etc-group]].

Expected output is a set of tab separated columns. A common error is attempting to read `/etc/shadow` as a normal user, which is denied. See [[etc-shadow]].

### Creating a lab user and group

```bash
# Create a group and a user that belongs to it
sudo groupadd projectlab
sudo useradd -m -s /bin/bash -G projectlab alice

# Set a password for the new user
sudo passwd alice

# Confirm the result
id alice
```

- `groupadd projectlab` creates a new group.
- `useradd -m -s /bin/bash -G projectlab alice` creates the user. `-m` creates the home directory, `-s` sets the login shell, and `-G` adds the supplementary group.
- `passwd alice` prompts for a password and writes the hash to the shadow file.
- `id alice` verifies the user ID and groups.

Expected output from `id` includes the new user ID and the group name. Common errors include a group that does not exist or a user name already in use. These commands change real accounts; use them only in the lab. See [[etc-passwd]] for the fields that `useradd` fills in.

## Depth level 5: advanced topics

### Directory backed accounts

Large installations do not keep accounts only in local files. LDAP directories and System Security Services Daemon provide account data over the network. A user may exist in the directory but have no local `/etc/passwd` entry. Tools resolve the name through the configured name service source. Caching is used to survive directory outages, which means an account change may take time to propagate.

### User namespaces

User namespaces let an unprivileged user map a range of host user IDs to IDs inside a container. Inside the container, a process may appear to be root, but on the host it is an ordinary unprivileged user. This is a major isolation feature and also a source of subtle bugs. See `03-Linux-Security/` in this vault.

### Effective and real IDs

A process has a real user ID and an effective user ID. The real ID identifies the owner; the effective ID is used for permission checks. Normally they match. A set-user-ID executable changes the effective ID while running. Saved set-user ID supports switching back and forth. See [[SUID]] and [[Process-Credentials-Linux]].

### Audit identity

The audit subsystem records an audit user ID that preserves the original login identity across account switches. This lets an investigator trace who initiated an action even if a program changed effective user ID. See [[Accounting-and-Auditing]].

## Worked example: diagnosing a permission failure

A user reports that they cannot write to a shared file. Start with `id` to list the user's effective user ID and groups. Then use `ls -ln` on the file to see its numeric owner and group. Compare the user's group list with the file's owning group. If the effective user ID does not match the owner and no group matches, the others triple applies. Check `getfacl` in case an access control list adds or removes rights. Check `ls -lZ` in case a mandatory module label blocks the write. This sequence turns a vague complaint into a precise cause. See [[Linux-File-Permissions]] and [[SELinux-Architecture]].

## Comparison of account attributes

| Attribute | Stored in | Purpose | Changed by |
|---|---|---|---|
| User name | `/etc/passwd` or directory | Human readable identity | Administrator |
| User ID | `/etc/passwd` or directory | Kernel identity | Administrator |
| Primary group ID | `/etc/passwd` | Default group for files | Administrator |
| Supplementary groups | `/etc/group` or directory | Extra rights | Administrator |
| Password hash | `/etc/shadow` | Authentication proof | User or administrator |
| Account expiry | `/etc/shadow` | Time limit on account | Administrator |

## Common mistakes and misconceptions

- Assuming the name determines permissions. The numeric ID does.
- Adding a user to a group and expecting an already running process to gain the right.
- Giving a service account a login shell for convenience.
- Ignoring accounts with user ID 0 other than root.

## Summary

Linux accounts are numeric user IDs and groups are numeric group IDs stored in local files or a directory. Login resolves names to IDs and stores them in process credentials. Permissions compare process IDs with file owner and group IDs. Audit accounts and group membership regularly, and remember that changes take effect in new sessions.



## Limits and cross references

### Where this mechanism falls short

Group changes only reach new sessions, which delays the effect of a fix.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[etc-passwd]] covers a related part of the same decision and is worth reading next.
- [[etc-group]] covers a related part of the same decision and is worth reading next.
- [[Linux-UID-and-GID]] covers a related part of the same decision and is worth reading next.
- [[Sudo-Architecture]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Accounts and groups are the raw material from which every Linux permission decision is built.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A user cannot write to a shared file; list the first four checks.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A new service account is created; describe a safe default configuration.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A stale account remains after an employee leaves; describe the review.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: UIDs and GIDs](https://www.kernel.org/doc/html/latest/admin-guide/uids-gids.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-2](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[etc-passwd]] and [[Linux-UID-and-GID]].
