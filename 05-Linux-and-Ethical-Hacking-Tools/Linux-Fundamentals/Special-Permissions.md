---
title: Special Permissions
aliases:
  - Special Permission Bits
  - setuid setgid sticky
  - chmod 4000 2000 1000
tags:
  - linux
  - filesystem
  - permissions
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Special Permissions

> [!info]+ Key idea
>
> Beyond read, write, and execute, Linux has three special permission bits: setuid, setgid, and the sticky bit. They change how a program's identity is determined or how a shared directory behaves, and each has a dedicated note in this section.

## Introduction

The basic permission model described in [[Filesystem-Permissions]] answers who can read, write, or execute a file. It does not answer two other important questions: what identity should a running program use, and how do we stop users from deleting each other's files in a shared directory. Linux answers these with three additional bits stored in the inode alongside the ordinary ones.

The three special bits are:

- Setuid, value 4000, which makes an executable run with the privileges of its owner. Covered in [[SUID]].
- Setgid, value 2000, which makes an executable run with its group's privileges and makes new files in a directory inherit that group. Covered in [[SGID]].
- Sticky bit, value 1000, which restricts deletion in a shared directory to the file owner, directory owner, or root. Covered in [[Sticky-Bit]].

Because these bits are powerful, they are a major focus of security auditing. A mistaken setuid bit can hand root privileges to any user who runs the file; a missing sticky bit can let one user destroy another's files. This note gives you the compact overview and the practical syntax, then points to the dedicated notes for depth.

## How the Bits Are Represented

In a long listing, the special bits appear by replacing the execute character in the relevant triad:

- Setuid appears as `s` or `S` in the user execute position. A lowercase `s` means execute is also set; an uppercase `S` means the execute bit is not set, which often makes the special bit ineffective for files.
- Setgid appears as `s` or `S` in the group execute position.
- The sticky bit appears as `t` or `T` in the other execute position.

For example, `-rwsr-xr-x` is a setuid executable, `-rwxr-sr-x` is a setgid executable, and `drwxrwxrwt` is a sticky world-writable directory such as `/tmp`.

In octal notation the bits add a fourth digit in front of the usual three:

- `4755` means setuid plus mode `755`.
- `2755` means setgid plus mode `755`.
- `1777` means sticky plus mode `777`.
- `6777` means setuid and setgid plus mode `777`, a combination that is almost never appropriate.

Inspect the bits with `stat`:

```bash
stat -c '%a %A %n' /usr/bin/passwd /tmp
```

Expected output on a typical system shows `/usr/bin/passwd` with a mode similar to `4755` and `/tmp` with `1777`. The exact mode of `passwd` varies by distribution and version, so treat the example as illustrative. See [[SUID]] for the detailed analysis of why `passwd` needs this bit.

## Setting and Removing the Bits

Both symbolic and octal syntax work.

Symbolic examples:

```bash
chmod u+s program
chmod g+s program
chmod o+t directory
chmod u-s program
chmod g-s directory
chmod o-t directory
```

Octal examples:

```bash
chmod 4755 program
chmod 2755 program
chmod 1777 directory
```

Setting a special bit with octal notation can accidentally change the ordinary bits too. For example, `chmod 4755` sets the whole mode, not just the setuid bit. The symbolic form is safer when you only want to add or remove one bit.

Verify every change:

```bash
stat -c '%a %A %U %G %n' program
```

> [!warning]+ Special bits are powerful
>
> Practise with dummy files in a lab directory. Never add setuid or setgid to a shell script or a file you do not fully trust, and never remove bits from system binaries just to see what happens. Take a snapshot before any experiment on a virtual machine.

## What Each Bit Does in Practice

### Setuid on an executable

When a user runs a setuid executable, the process's effective user ID becomes the file owner's ID rather than the caller's. This allows a carefully written program to perform a privileged operation on behalf of an unprivileged user. The classic example is `/usr/bin/passwd`, which must update the root-owned `/etc/shadow` file so a user can change their own password. See [[SUID]].

### Setgid on an executable

Setgid on an executable changes the effective group ID to the file's group. This is used less often than setuid but can grant group-scoped privileges, such as access to a device or data file owned by that group. See [[SGID]].

### Setgid on a directory

When setgid is set on a directory, new files and subdirectories inherit that directory's group instead of the creator's primary group. This is the standard way to make a shared project directory work, because members of the group can then access each other's files. See [[SGID]].

### Sticky bit on a directory

When the sticky bit is set on a directory, only the owner of a file, the owner of the directory, or root can delete or rename that file. This is why `/tmp` can be world-writable without letting users delete each other's work. See [[Sticky-Bit]].

The table summarises the dual meanings.

| Bit | Value | On a file | On a directory |
|---|---|---|---|
| Setuid | 4000 | Run as the file owner | Generally ignored on Linux |
| Setgid | 2000 | Run with the file's group | New children inherit the group |
| Sticky | 1000 | Ignored or legacy behaviour | Restrict deletion to owners |

## Auditing Special Bits

The primary audit command finds setuid and setgid files:

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

The `-xdev` option keeps the search on one filesystem at a time, avoiding virtual filesystems and network mounts. The `-perm -4000` test matches files with the setuid bit set, and `-perm -2000` matches setgid. Any result that is not an expected system binary deserves investigation. See [[SUID]] for a longer discussion of how to triage results.

Find sticky directories:

```bash
sudo find / -xdev -type d -perm -1000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

Find world-writable directories that are missing the sticky bit:

```bash
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head -n 30
```

This is a classic hardening check: a world-writable directory without the sticky bit lets any user delete any file in it. See [[Sticky-Bit]] and [[tmp-directory]].

Compare against a known-good baseline. File-integrity tools such as AIDE can record expected modes, and package managers can verify installed files:

```bash
sudo debsums -c 2>/dev/null
sudo rpm -Va 2>/dev/null
```

A setuid bit added after installation is a strong indicator of tampering, because legitimate setuid binaries are installed by packages and recorded in the package database.

> [!warning]+ Audit within scope
>
> Run system-wide audits only on machines you own or are authorised to assess. Redirect permission errors to `/dev/null` to keep output readable, and store results securely because they reveal system layout.

## Security Analysis

Special bits are among the most security-relevant metadata in Linux.

- Privilege escalation. A setuid root binary with a flaw can be exploited to gain root. Attackers enumerate setuid binaries early after gaining access. See [[SUID]].
- Unexpected setuid. A user who can create a setuid binary owned by root gains root when running it. Creating one requires ownership or root privileges, which is why ownership control matters. See [[Ownership]].
- Group privilege. Setgid binaries and setgid directories can grant access to group resources, which is useful but can be abused if group membership is broad. See [[SGID]].
- Deletion attacks. A world-writable directory without the sticky bit enables deletion and replacement attacks, including symlink attacks in shared locations. See [[Sticky-Bit]] and [[Symbolic-Links]].
- Mount options. The `nosuid` mount option causes the kernel to ignore setuid and setgid bits on that filesystem, which is a strong defence for untrusted mounts. See [[Mounting]].
- Capabilities as an alternative. Modern Linux can grant a single capability to a binary instead of full setuid root, reducing the impact of a flaw. See `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Linux-Capabilities.

Detection engineering includes baseline comparisons of special-bit files, alerting on new setuid or setgid files, and monitoring `chmod` calls that set these bits. Remediation includes removing unnecessary bits, fixing vulnerable programs, applying `nosuid` to untrusted mounts, and rotating credentials if a compromise is suspected.

## Advanced Topics

### Uppercase S and T

An uppercase `S` or `T` means the special bit is set but the corresponding execute bit is not. For setuid and setgid files, a missing execute bit usually makes the program unusable. For a sticky directory, execute is needed for traversal, so `T` without `x` is unusual. Spotting uppercase letters in listings is a quick way to find ineffective configurations.

### Setuid on scripts

Linux ignores the setuid bit on interpreted scripts for security reasons. The kernel cannot safely pass elevated privileges to an interpreter based on a script's mode, because the interpreter's behaviour depends on environment and arguments. Attempts to make a shell script setuid therefore do not work as expected. Native compiled programs are the usual setuid case. This is a common misconception worth remembering.

### The nosuid mount option and capabilities

`nosuid` ignores setuid and setgid bits, but it does not necessarily clear file capabilities in all kernels and configurations, so it should not be the only control. Hardened systems combine `nosuid` with `noexec` and `nodev` on untrusted mounts.

### Special bits in containers

Container images often include setuid binaries inherited from the base distribution. Because containers run with a restricted capability set, many of those bits are harmless inside the container, but they become more significant if a privileged container or a bind-mounted host filesystem is involved. Auditing container images for setuid files is a recognised hardening step.

## Common Misconceptions

- "Setuid means anyone can read the file." It means execution uses the owner's identity; read access still depends on permission bits.
- "The sticky bit makes files immutable." It only restricts deletion and renaming within the directory.
- "Setgid always means elevated privileges." On directories it means group inheritance, which is a collaboration feature.
- "chmod 4755 changes only the setuid bit." It sets the entire mode, including all ordinary permission bits.
- "Setuid scripts work like setuid binaries." Linux ignores setuid on interpreted scripts.

## Reading Special Bits in Real Listings

A listing is the fastest way to spot special bits, but the characters can be confusing. The following examples show what to look for.

```text
-rwsr-xr-x  root root  /usr/bin/passwd
-rwxr-sr-x  root games  /usr/bin/example-game
drwxrwxrwt  root root  /tmp
-rwsr-Sr-x  root staff  /usr/local/bin/odd-tool
```

The first line is a setuid executable. The second is setgid, with the `s` in the group triad. The third is a sticky directory. The fourth has both setuid and setgid, but the setgid `S` is uppercase because the group execute bit is not set, so the setgid effect is unlikely to work as intended.

In octal form the leading digit is the sum of the bits present: `4` for setuid, `2` for setgid, and `1` for sticky. A mode of `6755` has both setuid and setgid. A mode of `1777` is sticky only. Use `stat` to confirm:

```bash
stat -c '%a %A %U %G %n' /usr/bin/passwd /tmp
```

Memoising the numeric values is less important than being able to verify them with `stat` and `ls -l` when you need to.

## Special Bits and Mount Options

The kernel can be told to ignore special bits on a whole filesystem. The `nosuid` mount option causes setuid and setgid bits on that mount to have no privilege effect, which is a strong defence for removable media and untrusted shares.

```bash
findmnt -no TARGET,OPTIONS -T /mnt/usb
sudo mount -o nosuid,nodev,noexec /dev/sdb1 /mnt/usb
findmnt -no OPTIONS -T /mnt/usb
```

A file copied onto that mount may still show the `s` character in listings, because the bit is stored in the inode, but the kernel ignores it when executing. This is a good illustration of the difference between stored metadata and effective behaviour. See [[Mounting]] and [[SUID]] for the full discussion.

The `noexec` option blocks direct execution, and `nodev` blocks device nodes, so the combination covers the three classic misuse paths on untrusted storage. No single option is complete, but together they are a solid baseline.

## Auditing Special Bits Over Time

A one-time scan is useful, but a baseline over time is more powerful. Save the output of a special-bit audit in a protected location and compare it regularly:

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 > ~/special-baseline.txt
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 > ~/special-now.txt
diff ~/special-baseline.txt ~/special-now.txt
```

A new line indicates that a bit was added or a new file appeared. A removed line may be a legitimate package update or an attacker clearing evidence. Investigate both. Store baselines outside the audited machine where possible, because an attacker who gains root can edit a local baseline.

Package verification complements the baseline by confirming that a file came from a trusted package and was not modified, as described in [[usr-directory]] and [[Filesystem-Security]].

## Special Bits as Attack Surface

Each special bit expands what a file can do, so each one should be justified. Setuid and setgid change identity, which is why a flaw in the program becomes a privilege issue. The sticky bit does not elevate anything but changes deletion rules, which is why a missing bit in a shared directory enables interference between users.

A practical review asks three questions for every special-bit file. Is the bit necessary for the program's function? Is the file from a trusted package or a reviewed local build? Is the file writable by anyone who should not be able to replace it? The third question is the most urgent, because write access to a setuid binary effectively grants its privileges.

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -perm /022 -printf '%m %u %g %p\n' 2>/dev/null
```

Any result deserves immediate investigation. A setuid root binary writable by its group lets that group replace it with arbitrary code. See [[SUID]] and [[SGID]] for the detailed analysis and [[Mounting]] for the `nosuid` defence.

## Special Bits and Filesystem Boundaries

Special bits are stored in the inode, but their effect is modified by the mount. A setuid binary on a `nosuid` mount does not grant privileges, even though its mode still shows `s`. A setgid directory on a network filesystem may behave differently from one on ext4, because group inheritance depends on the server's implementation.

```bash
findmnt -no TARGET,FSTYPE,OPTIONS -T /path/to/file
stat -c '%a %A %U %G %n' /path/to/file
```

When behaviour surprises you, check both the stored metadata and the effective mount options. This distinction between what is recorded and what is honoured appears throughout filesystem security and is a useful habit to build early.

## Summary

The setuid, setgid, and sticky bits extend Linux permissions by controlling execution identity, group inheritance, and deletion rules. They appear as `s` and `t` in listings and as a fourth octal digit. Because they can grant privileges or change shared-directory behaviour, they are a central audit target, and the `nosuid` mount option plus careful baseline comparison are key defences. Each bit has a dedicated note for deeper treatment.

## References

- [man page: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE, current. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-25.
