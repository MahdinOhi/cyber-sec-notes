---
title: User ID (UID)
aliases:
  - UID
  - Numeric User ID
tags:
  - linux
  - identity
  - kernel
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User ID (UID)

> [!info]+ Key idea
>
> The User ID (UID) is the numeric value the Linux kernel actually uses to identify a user. User names are a human-friendly layer resolved in user space, but every permission check, file owner, and process credential is expressed as a UID, so understanding UIDs is essential to understanding Linux access control.

## Introduction and purpose

When you see a user name such as `alice` in a terminal prompt, you are looking at a convenience. The kernel does not store or compare that string when deciding whether a process may read a file. It compares integers. The User ID is a 32-bit unsigned integer stored in `/etc/passwd`, in file metadata, and in the credentials attached to every process. Words such as "owner" and "user" in permission discussions really mean "the process whose effective UID equals this number" or "the file whose UID field equals this number."

This design comes from early Unix, where simplicity and small integers mattered. A numeric ID is compact, fast to compare, and easy to store in an inode (the filesystem structure that describes a file). The trade-off is that numbers are not meaningful to humans, so the system needs a translation layer. That layer is the Name Service Switch and functions such as `getpwuid`, which map a UID to a name using `/etc/passwd` and any configured directory service.

UIDs matter in security because ownership is expressed in UIDs. If two accounts share a UID, they are the same identity to the kernel, regardless of their different names. If a file is owned by UID 0, only a process with effective UID 0 gets owner permissions. Many privilege-escalation techniques ultimately try to obtain a process with UID 0, which is why [[Root-User]] and [[Sudo]] are closely tied to this topic.

## Real, effective, and saved UIDs

A process does not have just one UID. The kernel keeps three related values in the process credentials:

- The real UID identifies who actually started the process. It is used mainly for signalling and for determining the owner of certain resources.
- The effective UID is the one used for most permission checks. When the kernel asks "is this process allowed to read this file?", it consults the effective UID.
- The saved set-user-ID is a value that lets a program temporarily switch its effective UID back and forth. It is the mechanism that makes setuid programs work.

Normally all three are equal. Consider a setuid program such as `passwd`, which is owned by root and has the setuid bit set. When alice (UID 1000) runs it, the real UID stays 1000, but the effective UID becomes 0 for the duration of the program. That is how `passwd` can write to `/etc/shadow`, which only root may modify. The saved UID is set to 0 as well, so the program can drop privileges to 1000 for untrusted work and raise them back to 0 when it needs to write the file. This careful raising and lowering is called the principle of least privilege in action.

You can observe the three values with a tiny C program, because shells do not expose them directly:

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("real=%u effective=%u saved=%u\n",
           (unsigned)getuid(),
           (unsigned)geteuid(),
           (unsigned)getresuid(NULL, NULL, (uid_t *)0));
    return 0;
}
```

The call `getresuid` actually requires three pointers. A correct and more useful version is:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/types.h>

int main(void) {
    uid_t r, e, s;
    if (getresuid(&r, &e, &s) == 0) {
        printf("real=%u effective=%u saved=%u\n",
               (unsigned)r, (unsigned)e, (unsigned)s);
    }
    return 0;
}
```

Compile and run it with:

```bash
gcc -o showuid showuid.c
./showuid
```

Illustrative output for a normal user:

```text
real=1000 effective=1000 saved=1000
```

This program is safe and educational. It simply prints kernel-provided values.

## UID ranges and allocation

Linux reserves a range of UIDs for system accounts, although the exact boundary is a distribution convention rather than a kernel rule. On Ubuntu and Debian, UIDs 0 to 999 are system accounts and login accounts begin at 1000. On older Red Hat systems, login accounts began at 500. The kernel itself only treats UID 0 specially, granting it broad privileges.

UID 0 is the superuser. It bypasses nearly all permission checks, which is discussed in [[Root-User]]. It is worth stating precisely what "bypasses" means: when the effective UID is 0, the kernel allows access to files even if the mode bits would deny it, and it permits privileged operations guarded by capabilities such as changing file ownership or binding to low ports. There are a few exceptions, such as certain read-only filesystem mounts and kernel-enforced restrictions under seccomp or mandatory access control.

UID 65534 is conventionally assigned to the `nobody` user. It is an unprivileged catch-all used by services that need to drop rights and by NFS to represent unmapped remote users. On some systems `nobody` has UID 65534 while on others the value is 99, so check locally.

The maximum UID on a typical Linux system is 4294967294, because 4294967295 (0xFFFFFFFF) is reserved as an invalid value representing "no user" in some interfaces. Files with that UID are unusual and may indicate a corrupt filesystem or an intentional anonymization.

UIDs are allocated by `useradd` using the UID range defined in `/etc/login.defs`, specifically the `UID_MIN` and `UID_MAX` settings. View them with:

```bash
grep -E '^UID_(MIN|MAX)' /etc/login.defs
```

Illustrative output:

```text
UID_MIN			 1000
UID_MAX			60000
```

Choosing UIDs outside the configured range by hand is possible but creates confusion, because tools may not display or sort them as expected.

## Practical: inspecting UIDs

To see your numeric identity:

```bash
id -u
```

Illustrative output:

```text
1000
```

To resolve a name to a UID and a UID to a name:

```bash
id -u alice
getent passwd 1000
```

`getent passwd 1000` prints the whole passwd record for UID 1000, which is useful when you have a numeric owner from `ls -ln` and want the name.

To show numeric owners instead of names in a directory listing:

```bash
ls -ln /home
```

Illustrative output:

```text
drwxr-x--- 3 1000 1000 4096 Nov 24 09:12 alice
drwxr-x--- 3 1001 1001 4096 Nov 24 09:14 bob
```

The `-n` flag suppresses name resolution, showing raw UIDs and GIDs. This is valuable when a file's owner no longer has a matching passwd entry, a situation that produces a number where a name should be.

To find all files owned by a specific UID:

```bash
sudo find / -xdev -uid 1000 -print 2>/dev/null
```

Here `-xdev` keeps the search on one filesystem, `-uid 1000` matches by numeric owner, and errors are suppressed. This is a common forensic and cleanup step after deleting a user. It is also a way to detect files left behind by a compromised account.

To find files owned by a UID that has no account:

```bash
sudo find / -xdev -nouser -print 2>/dev/null
```

The `-nouser` test matches files whose UID has no passwd entry. Such files are a hygiene problem and can become a security problem if the UID is later reassigned.

## Security analysis

UIDs are the currency of privilege. The main attack patterns involving them are:

- Obtaining UID 0, directly or through a setuid binary with a flaw.
- UID collision, where an attacker arranges for two accounts to share a UID and thereby inherit each other's access. This is only possible with root-level configuration access, so it is usually a persistence technique rather than an initial attack.
- SUID abuse, where a program owned by a privileged UID contains a flaw that lets the caller run commands with that UID. Setuid programs are catalogued in [[SUID]].
- Orphaned UID files, where deleting a user leaves files owned by their UID. If that UID is reassigned, the new user silently inherits old data.

Detection focuses on inventory. To list every account with UID 0:

```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
```

Only `root` should appear. To find files with the setuid bit owned by root:

```bash
sudo find / -xdev -perm /4000 -uid 0 -print 2>/dev/null
```

The `-perm /4000` test matches the setuid bit. Comparing the result against a known-good baseline can reveal an attacker-planted backdoor.

Remediation for a suspicious UID 0 account is to lock it, investigate, and remove it with `userdel` after preserving evidence. Remediation for orphaned files is to reassign them with `chown` to a current owner or archive them. Because chown is destructive to ownership metadata, record the original state first in an incident response scenario.

> [!warning]+ Authorized use only
>
> UID manipulation and SUID hunting should be done on a local lab VM or an authorized system. Never modify account UIDs or plant setuid files on systems you do not own or have explicit written permission to test.

## Advanced: UIDs in namespaces and containers

User namespaces add a mapping layer. A namespace can map a range of UIDs inside it to a different range outside. For example, a container may map host UID 100000 to container UID 0. A process that is root inside the container then appears as UID 100000 on the host and has no host privileges. This is a major isolation improvement and is documented in the user namespaces material linked from [[Users]].

The mapping is stored in `/proc/<pid>/uid_map`, which shows lines of the form `inside outside length`. A process with CAP_SETUID can write these maps. This is why unprivileged user namespaces have been both a security feature and a source of vulnerabilities: they let ordinary users create isolated environments, but bugs in the mapping or in kernel interfaces can be exploited to gain privileges on the host.

Another advanced area is the interaction between UIDs and NFS. NFS traditionally identifies users by numeric UID rather than by name, so mismatched UID assignments between client and server cause access errors or, worse, unintended access. This is why centralized identity management matters in enterprise storage.

The kernel also supports filesystem UID mapping for idmapped mounts, which translate UIDs between a mount and the rest of the system. This lets a container image owned by UID 0 be mounted with a different owner without changing the underlying files. It is a relatively recent feature and is useful to be aware of when diagnosing unexpected ownership.

## Worked example: diagnosing an ownership problem

Suppose a file in a shared directory shows a numeric owner instead of a name, and users cannot edit it as expected. A methodical UID-based investigation proceeds in steps.

First, inspect the raw numeric metadata:

```bash
stat -c 'owner_uid=%u owner_gid=%g mode=%a name=%n' /srv/project/report.txt
```

Illustrative output:

```text
owner_uid=1042 owner_gid=1002 mode=640 name=/srv/project/report.txt
```

The owner UID is 1042. Next, check whether an account has that UID:

```bash
getent passwd 1042
```

If this prints nothing, the account was deleted. Next, find all files owned by that orphaned UID:

```bash
sudo find /srv -xdev -uid 1042 -print
```

If the files are still needed, reassign them to a current owner:

```bash
sudo chown -R alice:developers /srv/project
```

The `-R` flag applies the change recursively. Because this modifies ownership metadata broadly, it should be done deliberately and ideally after recording the prior state. This workflow is a standard administrative task and a common step after offboarding a user, which is why it is discussed in [[User-Deletion]].

## UIDs and process ownership

Every running process is owned by a UID. This is visible in the process table:

```bash
ps -eo user,uid,pid,comm | head -20
```

Illustrative output:

```text
root         0     1 systemd
root         0   342 sshd
alice     1000  1204 bash
alice     1000  1251 ps
```

The kernel uses the process UID to enforce access to files, signals, and system resources. A process can only signal another process if their UIDs match or if the sender has elevated privileges. This is why an ordinary user cannot kill a root-owned daemon. It also explains why privilege escalation is so valuable to an attacker: with UID 0, a process can signal, read, and modify almost anything.

Daemons often start as root and then drop to a dedicated service UID. The SSH daemon, for example, runs as root to bind to port 22 and then forks a child process running as the authenticating user. Web servers may start as root to bind to port 80 and then spawn workers as `www-data`. This pattern limits the damage of a compromise and is a practical expression of least privilege.

## UIDs in authentication and logging

Authentication systems ultimately produce a UID. When you log in, PAM and the login program determine which account you are, and that account's UID is attached to your session. SSH does the same through the `authorized_keys` and account lookup path. Every subsequent audit record references the UID, which is why logs can attribute actions to accounts.

When a UID has no name, some logs record the number instead, which complicates investigation. This is one more reason to keep the account database consistent and to investigate `-nouser` files promptly. Centralized logging and audit rules that watch `/etc/passwd` and `/etc/shadow` provide detection when an attacker attempts to create a new UID 0 account for persistence.

## Relationship to capabilities and mandatory access control

UID 0 is powerful largely because of capabilities, which are fine-grained privileges that the kernel checks separately from file modes. When a process has effective UID 0, the kernel grants it the full set of capabilities, such as CAP_NET_BIND_SERVICE for binding to low ports and CAP_DAC_OVERRIDE for bypassing file permission checks. This is why root can do things ordinary users cannot. Modern Linux can grant individual capabilities to a process without giving it UID 0, a technique used by systemd services and by tools such as `setcap`. [[Linux-Capabilities]] explains this in depth.

Mandatory access control systems such as SELinux and AppArmor can restrict even a UID 0 process. A root process inside an SELinux-confined domain may still be denied a file access that ordinary discretionary checks would allow. This is an important defence-in-depth property and a reason why obtaining root is not always the end of an attack. These mechanisms are introduced in [[SELinux]] and [[AppArmor]].

## Common mistakes and misconceptions

Thinking that changing a username changes the effective identity is wrong. Ownership follows the UID, so renaming an account leaves all its files owned by the same number and therefore by the same identity.

Assuming UID 1000 is always the first login account is a convention, not a law. Always check `/etc/login.defs` and `/etc/passwd`.

Assuming `nobody` is harmless in every context is too strong. A process running as `nobody` can still read world-readable files and may interact with services that trust that UID.

Confusing real and effective UID leads to misreading setuid behavior. Permission checks use the effective UID.

## Summary

The UID is the kernel's true identity for a user. Names exist for humans, but ownership, permission checks, and process credentials are all numeric. Understanding real, effective, and saved UIDs explains how setuid programs work, and auditing for duplicate or zero UIDs is a core defensive habit.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [setreuid(2) — Linux manual page](https://man7.org/linux/man-pages/man2/setreuid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [user_namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux kernel credentials documentation](https://www.kernel.org/doc/html/latest/security/credentials.html) — The Linux Kernel organization, current. Accessed 2026-11-25.
- [ArchWiki — User ID and system accounts](https://wiki.archlinux.org/title/Users_and_groups) — Arch Linux community, current. Accessed 2026-11-25.
