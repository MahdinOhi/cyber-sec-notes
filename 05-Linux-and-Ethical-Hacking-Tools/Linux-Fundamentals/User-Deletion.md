---
title: User Deletion on Linux
aliases:
  - Deleting Linux Users
  - userdel
tags:
  - linux
  - identity
  - administration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User Deletion on Linux

> [!info]+ Key idea
>
> Deleting a Linux user removes the account records but does not automatically remove everything the user owned. Because file ownership is recorded by numeric UID, leftover files, orphaned processes, and reused UIDs can create data leaks and confusion unless cleanup is deliberate.

## Introduction and purpose

When a person leaves an organization or a lab account is no longer needed, the account should be removed. This is not merely housekeeping. An active account is a valid authentication target, and an abandoned one is a common entry point for attackers who discover it through enumeration. Removing it reduces the attack surface and keeps the account inventory accurate.

However, deletion is more subtle than it appears. Linux records file ownership as a numeric UID, not a name. Removing the passwd entry does not change the UID stored on files, so those files become orphaned. If the UID is later assigned to a different user, that new user silently inherits ownership of all the old files. This is a well-known and dangerous bug that can leak data between users who never met.

User deletion is therefore a process: verify what will be affected, remove or reassign owned files, terminate processes, remove the account from groups and scheduled tasks, and finally delete the account records. Understanding each step is what separates a clean offboarding from a lingering security problem. This note connects to [[Users]], [[UID]], [[User-Creation]], [[Account-Locking]], and [[User-Deletion]] concerns covered throughout.

## What userdel actually does

The `userdel` command is the standard tool. Its basic syntax is:

```text
userdel [options] username
```

By default, `userdel` removes the account's entries from `/etc/passwd`, `/etc/shadow`, `/etc/group`, and `/etc/gshadow`, as well as the user's mail spool. It does not remove the home directory or files elsewhere on the filesystem, because those may contain data that needs to be preserved. The `-r` flag removes the home directory and mail spool along with the account. The `-f` flag forces removal even if the user is currently logged in, which is rarely a good idea without prior planning.

The default behaviour is intentionally conservative. Removing a home directory is irreversible, and an administrator may need to retain it for legal, audit, or backup reasons. A common policy is to archive the home directory to secure storage, then delete the account and later remove the original directory after the retention period.

Before deleting, it is wise to check where the user is referenced. Consider:

- Files owned by the user's UID anywhere on the system.
- Processes running as that UID.
- Cron jobs in `/var/spool/cron` or systemd timers.
- SSH authorized keys and any SSH certificates associated with the account.
- Group memberships, especially privileged groups.
- Sudo rules that name the user explicitly.
- Services configured to run as that user.

Each of these can leave a residual access path or a broken dependency after deletion.

## Practical: a careful deletion workflow

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative. All commands require root.

First, confirm the account's identity, especially the UID:

```bash
id alice
getent passwd alice
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo)
alice:x:1000:1000::/home/alice:/bin/bash
```

Note the UID 1000 and the group memberships. The sudo membership means this account was privileged, which may warrant extra care in logging the removal.

Second, find processes owned by the user:

```bash
ps -u alice -o pid,comm,args
```

If any exist, contact the user or terminate them deliberately with `kill` or `pkill -u alice` before deletion. Using `userdel -f` with running processes leaves processes whose UID no longer maps to a name.

Third, find files owned by the UID:

```bash
sudo find / -xdev -uid 1000 -print 2>/dev/null
```

The `-xdev` flag keeps the search on the local filesystem, avoiding mounted network shares and pseudo-filesystems for this pass. Review the list and decide which files to archive, reassign, or delete. To reassign them to another user:

```bash
sudo chown -R bob:bob /home/alice
```

This changes ownership recursively. Because this is destructive to the original ownership metadata, record the prior state first in any formal process.

Fourth, check scheduled tasks:

```bash
sudo crontab -l -u alice
sudo ls -l /etc/cron.d/
```

Remove any jobs owned by the departing user, because a cron job that references a deleted user may fail silently or, worse, run under a different context after reassignment.

Fifth, check SSH access material:

```bash
ls -la /home/alice/.ssh/
```

If public keys were installed in other accounts, they are separate objects and must be removed individually. This is a common oversight when a user had access to shared service accounts.

Sixth, remove the account. For a normal user whose home will be archived rather than deleted:

```bash
sudo userdel alice
```

Then move or archive the home directory:

```bash
sudo mv /home/alice /srv/archive/alice-2026-11-24
```

If the data is definitely not needed:

```bash
sudo userdel -r alice
```

Be certain before using `-r`, because it removes the home directory and mail spool permanently.

Finally, verify:

```bash
getent passwd alice
id alice
sudo find / -xdev -uid 1000 -print 2>/dev/null
```

The first two should report that the user does not exist. The third should now return only orphaned files, which can be reassigned or removed. If nothing is returned, the UID is fully cleaned up.

> [!warning]+ Authorized use only
>
> Delete accounts only on a local lab VM or an authorized system. Never remove accounts on systems you do not administer, and preserve evidence before deletion if an incident is suspected. Use dummy accounts for practice.

## Locking versus deleting

Deletion is not always the right choice. In many organizations, offboarding uses a two-stage process: first lock the account and disable its access, then delete it after a retention period. Locking preserves audit trails that reference the user name and avoids the orphaned-UID problem until the data has been archived. See [[Account-Locking]] for the mechanics.

Deletion is appropriate when the account is clearly temporary, when a policy requires it, or when the account was created in error. In regulated environments, deletion may need to be documented with a ticket and an approver, because the action destroys information about who performed past actions.

It is also worth distinguishing deletion from removal of access. Removing a user from `sudo` and locking their password stops them from logging in, which may be sufficient immediately, while the slower cleanup of files can follow. Speed matters in incident response; a compromised account should be disabled first and investigated second.

## The UID reuse problem in detail

The most important technical risk after deletion is UID reuse. Suppose alice has UID 1000 and is deleted without removing her files. Six months later, a new user named bob is created and `useradd` assigns UID 1000 because it is now free. Bob immediately owns all of alice's old files, including any private documents, SSH keys, and application data left behind. Bob did nothing wrong, but the system handed him another person's data because ownership is numeric.

Prevention has three parts. First, always clean up or reassign owned files during deletion. Second, choose UIDs that are not reused, or maintain a registry that records which UIDs have been used. Third, prefer locking and archiving over deletion when the account's data has long-term sensitivity.

The `find -uid` and `find -nouser` commands are the practical tools for this. Running `sudo find / -xdev -nouser` periodically finds files whose UID no longer maps to an account, which is a direct inventory of the problem. [[UID]] explains why ownership follows the number.

## Security analysis

User deletion touches several security concerns:

- A deleted account that still has an SSH key installed in a shared account retains access.
- A cron job or service still configured under the old UID may run with unexpected privileges after reassignment.
- Files left behind may contain credentials, tokens, or personal data.
- A malicious insider may create a second account before deletion to maintain access; comparing account inventories before and after helps detect this.
- Logs that reference a deleted user become harder to interpret, which is why archiving the identity record matters.

Detection after deletion:

```bash
sudo find / -xdev -nouser -print 2>/dev/null
sudo find / -xdev -uid 1000 -print 2>/dev/null
getent group sudo wheel adm docker 2>/dev/null
sudo crontab -l -u alice 2>&1
```

The first finds all orphaned files. The second checks specifically for the deleted UID. The third confirms the user is gone from privileged groups. The fourth should report that no crontab exists for the user.

Remediation for residual access is to remove the user's keys from all authorized_keys files, delete stale cron entries, and revoke any certificates or tokens. If the account was privileged, rotate any shared secrets it could have known. File-integrity monitoring on account files gives detection if someone recreates the account later. [[Privilege-Escalation-Misconfigurations]] discusses persistence techniques that involve account manipulation.

## Advanced: deletion in centralized environments

On a domain-joined machine, most accounts come from a directory service and there is nothing to delete locally. Deprovisioning happens in the directory, and the local machine simply stops seeing the account once caches expire. SSSD caches entries, so the account may appear for a short time after directory deletion; `sss_cache -E` forces a refresh on many systems.

Local break-glass accounts still need management. These accounts should be few, documented, and rotated, because they bypass centralized control. When one is removed, the same orphaned-file problem applies, so the cleanup procedure remains relevant.

In container images, users are defined inside the image and are usually removed by rebuilding the image rather than by running `userdel` at runtime. A running container's user state is ephemeral, which is one reason containers are safer to deprovision. Volumes that persist data can still carry numeric ownership, so the UID reuse issue reappears on the host side when host directories are bind-mounted.

Automated offboarding workflows should be idempotent and auditable. An Ansible task can assert that a user is absent, that their files have been reassigned, and that their keys are removed from a set of hosts. Keeping the workflow in version control provides the documentation that a manual sequence of shell commands lacks.

## Legal, audit, and retention considerations

In many organizations, account data and home directories are subject to retention policies. Deleting a user too early can destroy records needed for an audit, a legal hold, or an incident investigation. The safe pattern is to disable first, preserve what must be kept, and delete only after the retention period and with the required approvals. Documenting each step in a ticket provides the evidence that the deletion was authorized.

Audit trails that reference a user name become harder to interpret after deletion, because the name no longer resolves to an account. Some organizations keep a minimal record of the deleted identity, such as a line in a deprovisioning register, so historical logs remain meaningful. Centralized logs that include the UID and user name at event time are more robust in this respect.

If the account was compromised, deletion should be the last step, after evidence has been collected. Removing a compromised account too early can destroy information about how the attacker gained access, which is exactly what the investigation needs. The incident-response guidance in [[Account-Locking]] emphasises disabling first and preserving evidence.

## Common userdel errors

`userdel: user 'alice' is currently used by process 1234` means the user has running processes. Terminate them with `pkill -u alice` and retry, or investigate them first if the session is part of an incident.

`userdel: user 'alice' does not exist` means the account is already gone or was provided from a directory source that cannot be deleted locally.

`userdel: cannot remove group 'alice' because it is the primary group of another user` occurs when a user-private group is shared; reassign the other user's primary group first.

`rm: cannot remove '/home/alice': Device or resource busy` during `userdel -r` means a process still has a file open in the home directory. Identify it with `lsof +D /home/alice` and stop it before retrying.

A surprising amount of data can remain after deletion. Run `sudo find / -xdev -uid <old_uid>` and `sudo find / -xdev -nouser` to find leftovers. Remember that files on other mounted filesystems were excluded by `-xdev` and need a separate pass.

## A deletion cleanup checklist

The following checklist turns the workflow into something repeatable. Each item should be recorded as completed for an auditable offboarding.

1. Confirm the account name and UID with `id` and `getent passwd`.
2. Check for running processes with `ps -u username` and terminate them deliberately.
3. List owned files with `find / -xdev -uid <uid>` and decide what to archive, reassign, or delete.
4. Check cron jobs and systemd timers owned by the user.
5. Inventory SSH keys in the user's home and any keys installed in other accounts.
6. Check group memberships and remove the user from privileged groups.
7. Lock and expire the account before final deletion if a staged process is required.
8. Delete with `userdel` or `userdel -r` as appropriate.
9. Verify with `getent passwd`, `id`, and a repeat `find` for the old UID.
10. Review logs and audit records to confirm no unexpected access occurred during the transition.

Following a checklist prevents the most common failures, especially forgotten SSH keys and orphaned files. It also produces evidence that the offboarding was performed correctly.

## Common mistakes and misconceptions

Assuming `userdel` removes the home directory is wrong; that requires `-r`.

Assuming deletion removes all access is wrong; SSH keys and scheduled tasks in other locations may remain.

Deleting an account without cleaning up owned files risks a future UID-reuse data leak.

Using `userdel -f` on a logged-in user leaves processes with an unmapped UID and should be avoided.

Deleting before preserving evidence can destroy the audit trail in an incident, so disable first and investigate before removing.

## Summary

Deleting a user means more than removing an account record. Because ownership is numeric, files, processes, cron jobs, and SSH keys can outlive the account. A careful workflow verifies the UID, terminates processes, archives or reassigns files, removes scheduled tasks and keys, then deletes the account and checks for leftovers. Where data has long-term value, locking and archiving are safer than immediate deletion.

## References

- [userdel(8) — Linux manual page](https://man7.org/linux/man-pages/man8/userdel.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chown(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chown.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [crontab(1) — Linux manual page](https://man7.org/linux/man-pages/man1/crontab.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
- [NIST SP 800-53 — Access Control family](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST, current. Accessed 2026-11-25.
