---
title: File Attributes
aliases:
  - chattr
  - lsattr
  - Extended File Attributes
  - Immutable Flag
tags:
  - linux
  - filesystem
  - permissions
  - hardening
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# File Attributes

> [!info]+ Key idea
>
> File attributes are filesystem-level flags, separate from the usual permission bits, that control behaviours such as immutability and append-only writes. `lsattr` shows them and `chattr` sets them, with the immutable flag offering protection even against root.

## Introduction

Permissions answer who may read, write, or execute a file. They do not answer questions such as "can this file be deleted even by root?" or "can this log be appended but not rewritten?". Linux filesystems, especially the ext family, provide additional flags called file attributes for exactly these cases. The two most important are immutable, which prevents modification and deletion, and append-only, which permits only appending.

The tools for these flags are `lsattr` and `chattr`. They are distinct from the extended attributes used by ACLs and security labels, which are name-value pairs accessed with `getfattr` and `setfattr`. Both ideas are sometimes called "extended attributes", so this note separates them clearly.

File attributes are a hardening tool. Setting a log file append-only can make it tamper-evident, and setting a critical configuration file immutable can prevent both accidental and malicious changes. They are also a forensic consideration, because an attacker who gains root may try to clear flags before modifying protected files.

This note explains the attribute model, the most useful flags, how to set and inspect them, where they work, and their security role. It builds on [[Inodes]] and [[Filesystem-Permissions]] and connects to [[ACLs]] and [[Filesystem-Security]].

> [!warning]+ Attributes can lock you out
>
> Setting the immutable flag on a critical file can prevent legitimate changes, including package upgrades and your own cleanup. Practise only in a lab directory, and remember that removing the flag requires root and the `-i` form of `chattr`.

## Two Meanings of Extended Attributes

The phrase "extended attributes" is used for two related but different features.

- File attributes, also called flags, are bits stored in the inode and manipulated with `chattr` and `lsattr`. Examples are immutable (`i`) and append-only (`a`). These are the subject of this note.
- Extended attributes, often shortened to xattrs, are name-value pairs stored in a separate area and manipulated with `setfattr`, `getfattr`, and library calls. POSIX ACLs and SELinux labels are stored this way, as described in [[ACLs]].

Both are associated with the inode, as described in [[Inodes]], but they use different mechanisms and tools. Confusing them leads to using the wrong command for the job.

## The Attribute Flags

The full set of flags varies by filesystem and kernel version. The following are the most relevant on ext2, ext3, and ext4.

| Flag | Letter | Meaning |
|---|---|---|
| Immutable | `i` | File cannot be modified, deleted, renamed, or linked |
| Append only | `a` | File can only be appended to, not overwritten or deleted |
| No atime | `A` | Do not update the access time |
| Synchronous | `S` | Changes are written synchronously to disk |
| No copy-on-write | `C` | Disable copy-on-write where supported |
| Compressed | `c` | File should be compressed where supported |
| No tail packing | `t` | Do not pack the last partial block with others |
| Undeletable | `u` | Mark for undeletion support, historically used |

The immutable and append-only flags are the ones you will actually use. Not all filesystems support all flags. XFS supports a subset, Btrfs supports some but interprets others differently, and filesystems such as FAT32 do not support them at all. Check support with `findmnt -T` to identify the filesystem, as described in [[Filesystem-Types]].

> [!note]+ Append-only on directories
>
> On a directory, the append-only flag allows adding and removing entries but not other changes. On a file, it restricts writes to appends. The exact behaviour is filesystem-specific, so test in a lab before relying on it.

## Inspecting Attributes with lsattr

Create a lab file and inspect it:

```bash
mkdir -p ~/lab-attrs
cd ~/lab-attrs
touch plain.txt
lsattr plain.txt
```

A file with no flags shows a line of hyphens, such as `----------------------e----`. The exact number of columns depends on the filesystem and kernel version. The letters in the output mark active flags.

Common options of `lsattr` include:

- `-a` lists all files, including hidden ones.
- `-d` lists directories themselves rather than their contents.
- `-R` lists attributes recursively.
- `-v` prints the file's version or generation number.

Inspect a directory itself:

```bash
lsattr -d ~/lab-attrs
```

Compare with `stat`, which does not show these flags:

```bash
stat plain.txt
```

This comparison is a useful reminder that attributes and ordinary metadata are different layers.

## Setting Attributes with chattr

Set the immutable flag on a lab file:

```bash
sudo chattr +i plain.txt
lsattr plain.txt
echo test > plain.txt 2>&1 | head -n 2
stat -c '%a %A %n' plain.txt
```

The write should fail with "Operation not permitted", even if the file's mode would allow it. Root also cannot modify an immutable file until the flag is removed:

```bash
sudo chattr -i plain.txt
echo test > plain.txt
cat plain.txt
```

Set append-only:

```bash
echo 'first line' > log.txt
sudo chattr +a log.txt
echo 'second line' >> log.txt
echo 'overwrite' > log.txt 2>&1 | head -n 2
cat log.txt
sudo chattr -a log.txt
```

Appending succeeds, but overwriting fails. This is the basis of tamper-evident logging: a process can add entries but cannot rewrite or delete them without removing the flag first.

Important options of `chattr` include:

- `+flag` to add a flag.
- `-flag` to remove a flag.
- `=flags` to set exactly the listed flags.
- `-R` to apply changes recursively.
- `-V` to print each change verbosely.

Setting or clearing `i` and `a` requires root privileges on most systems. Other flags may be settable by the file owner, depending on the kernel configuration.

> [!warning]+ Recursive immutable flags are risky
>
> `sudo chattr -R +i /path` can make an entire tree impossible to modify, including by root, until every flag is cleared. Avoid recursive immutable flags on anything you may need to change quickly.

## Practical: Auditing Attributes

The following commands are read-only.

Find immutable files in a lab tree:

```bash
lsattr -Ra /etc 2>/dev/null | grep -- '-i-' | head -n 20
```

Field positions in `lsattr` output vary, so treat this as a rough filter and confirm candidates with a plain `lsattr` on the specific file.

Check a specific sensitive file:

```bash
lsattr /etc/passwd /etc/shadow 2>/dev/null
```

Some distributions ship these files with certain flags by default; others do not. Know your baseline before treating a result as a finding.

Find append-only log files:

```bash
lsattr -a /var/log 2>/dev/null | grep -- '-a-' | head -n 20
```

Check attributes before deleting a stubborn file:

```bash
lsattr stubborn-file
```

If a file cannot be removed despite correct directory permissions, an immutable or append-only flag is a likely cause. This is a common troubleshooting step.

> [!important]+ Include attributes in incident response
>
> An attacker with root may clear immutable flags before modifying a protected file. Check both the current attributes and your baseline or audit logs. A flag that has been removed is itself evidence.

## Security Analysis

File attributes are a useful hardening layer, but they have clear limits.

- Protection against modification. The immutable flag prevents changing or deleting a file even by root, which protects critical configuration and binaries from both mistakes and attackers.
- Tamper-evident logs. The append-only flag lets a service write new log entries but prevents rewriting or deleting existing ones, which strengthens forensic value. Centralised logging remains important because a root attacker can clear the flag.
- Root is not powerless. Root can remove the flag with `chattr -i` and then modify the file. Attributes are a guard against accidents and casual tampering, not a cryptographic or hardware-level guarantee.
- Filesystem dependence. Attributes work only on filesystems that support them. A protection that works on ext4 may be unavailable on XFS, Btrfs, or a network filesystem, so verify the filesystem type with `findmnt -T`.
- Recovery impact. Immutable flags can block package upgrades, log rotation, and cleanup. Document every flag you set and have a documented removal procedure.
- Attack surface. Malware can set the immutable flag on its own components to make removal harder. Incident responders must check attributes and clear them before deleting malicious files.

Detection engineering includes baseline checks of attributes on critical files and alerting on `chattr` invocations that set or clear `i` and `a`. Remediation includes restoring expected flags and investigating why a change occurred.

## Advanced Topics

### How flags are stored

On ext filesystems, attribute flags are stored as a bitmask in the inode, as described in [[Inodes]]. `lsattr` reads that bitmask and prints one character per known flag. Because it is inode metadata, attributes survive renaming and hard links: all hard links to a file see the same flags, as explained in [[Hard-Links]].

### Append-only and log rotation

Log rotation tools typically rename or truncate log files. An append-only log can interfere with rotation because renaming or truncating may be blocked. Design the logging pipeline so that rotation creates a new file rather than modifying the protected one, or clear the flag during a controlled rotation step. See [[var-directory]] for log management.

### Immutable files and package managers

A package manager that tries to upgrade an immutable file will fail. This can leave a system in a partially upgraded state. Before making system files immutable, check how your package manager handles them and whether updates require a maintenance mode that clears flags first.

### Attributes versus mandatory access control

SELinux and AppArmor, covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`, can deny access even to root processes, subject to policy. This makes them stronger than file attributes in many scenarios. Attributes are simpler and filesystem-local, while mandatory access control is system-wide and policy-driven. The two layers complement each other.

### Extended xattrs and setfattr

For name-value metadata such as custom labels, use the xattr tools:

```bash
setfattr -n user.description -v 'lab file' plain.txt
getfattr -d plain.txt
```

These values are distinct from `chattr` flags and may be preserved by backup tools that support xattrs. ACLs and SELinux labels use system xattrs, described in [[ACLs]].

## Common Misconceptions

- "Immutable means nobody can read the file." It restricts modification and deletion, not reading.
- "Root can always modify any file." Root cannot modify an immutable file until the flag is removed.
- "chattr and chmod do the same thing." `chmod` changes permission bits; `chattr` changes filesystem flags.
- "File attributes work on every filesystem." Support varies, and some flags are ignored or unavailable.
- "Extended attributes only mean ACLs." ACLs are one use; SELinux labels and custom xattrs are others.

## Worked Example: Protecting a Log and a Configuration File

A common hardening task is to make a log append-only and a configuration file immutable. Do this in a lab and verify each step.

```bash
mkdir -p ~/lab-attrs
cd ~/lab-attrs
echo 'first entry' > protected.log
sudo chattr +a protected.log
echo 'second entry' >> protected.log
echo 'overwrite attempt' > protected.log 2>&1 | head -n 2
lsattr protected.log
sudo chattr -a protected.log
```

Appending succeeds, overwriting fails, and `lsattr` shows the `a` flag. Now make a configuration file immutable:

```bash
echo 'setting=1' > config.conf
sudo chattr +i config.conf
echo 'setting=2' > config.conf 2>&1 | head -n 2
sudo rm config.conf 2>&1 | head -n 2
lsattr config.conf
sudo chattr -i config.conf
```

Both the write and the removal fail. This is a useful protection against accidental deletion and against an attacker who has not thought to check attributes. It is not a defence against a determined root attacker, who can simply clear the flag.

> [!warning]+ Clear flags before cleanup
>
> An immutable file cannot be deleted until the flag is removed. If you set one in a lab, clear it before removing the directory or you will be unable to clean up.

## Attributes and Incident Response

Attackers use immutable flags to make their files harder to remove. During response, check attributes on suspicious files before attempting deletion:

```bash
lsattr suspicious-file
sudo chattr -i suspicious-file 2>/dev/null
sudo rm -f suspicious-file
```

Record the attribute state first because clearing it changes evidence. If a malicious file has the append-only flag, an attacker may be using it to protect a persistence mechanism. If a legitimate log has lost its append-only flag, that may indicate tampering.

Baselines help. Record `lsattr` output for critical files when the system is known-good, and compare later. Store the baseline off-host. Combine with file-integrity monitoring, which can detect changes to flags along with content and mode, as described in [[Filesystem-Security]].

## Extended Attributes Beyond ACLs

The xattr interface stores name-value pairs used by several subsystems. POSIX ACLs use `system.posix_acl_access`, SELinux uses a security label, and users can store their own values in the `user.` namespace.

```bash
touch xattr-demo.txt
setfattr -n user.description -v 'lab demonstration' xattr-demo.txt
getfattr -d xattr-demo.txt
getfattr -d -m - xattr-demo.txt
```

The `-m -` option shows all attributes including system ones, but it may reveal values that are not meaningful to interpret directly. Use `getfacl` for ACLs and security tools for labels rather than parsing raw xattrs by hand.

Backup tools must be told to preserve xattrs. `tar` with `--xattrs` and `rsync` with `-X` do so where supported. A backup that drops labels can leave restored files unlabelled and inaccessible under SELinux, which is a common migration problem.

## Limitations by Filesystem

Attribute support is uneven. Ext filesystems support the full common set. XFS supports a subset, and Btrfs implements some flags with different semantics. FAT32 and many network filesystems do not support them at all.

```bash
findmnt -no FSTYPE -T path
lsattr path 2>&1 | head -n 2
```

If `lsattr` reports an unsupported operation, the filesystem does not provide the feature. Do not design a security control that depends on immutable flags for a filesystem that cannot store them. Use mount options, permissions, or mandatory access controls instead, as described in [[Filesystem-Security]].

## Attributes and Backup Workflows

Immutable and append-only flags affect backups. A backup tool reading an immutable file can copy it normally, but a restore that tries to create the file with its original attributes must set those attributes after writing the content. Some tools do not preserve flags by default.

```bash
lsattr -R ~/lab-attrs 2>/dev/null
tar --xattrs -czf attrs-backup.tgz -C ~/lab-attrs . 2>/dev/null
```

GNU tar preserves extended attributes with `--xattrs` where supported, but the `chattr` flags are inode flags rather than xattrs, so verify what your tool actually restores. Test in a lab by clearing a flag, restoring, and checking with `lsattr`.

For append-only logs, plan rotation carefully. A rotation that renames the current file and creates a new one may be blocked if the flag prevents renaming. Many teams clear the flag during rotation in a controlled script, then reapply it to the new file. Document the procedure and ensure that the brief window without protection is acceptable.

## Attribute-Based Hardening Examples

A few files benefit from immutable flags in restricted environments: a critical configuration file, a trusted binary, or a boot-related file. Apply them only after confirming that package updates and maintenance procedures can handle them.

```bash
sudo chattr +i /path/to/lab-critical.conf
lsattr /path/to/lab-critical.conf
sudo chattr -i /path/to/lab-critical.conf
```

Use a lab file, not a real system file, for the first experiment. In production, an immutable flag should be part of a documented hardening standard with a clear removal process. Otherwise an upgrade will fail at an inconvenient moment and an administrator may not know why.

An append-only flag on a log improves forensic value but does not make logs trustworthy if the attacker can clear the flag. Combine it with centralised logging, as described in [[var-directory]] and [[Filesystem-Security]].

## Summary

File attributes are inode flags manipulated with `chattr` and shown by `lsattr`. The immutable flag prevents modification and deletion even by root, and the append-only flag permits only appends, which supports tamper-evident logs. They are filesystem-dependent and should be treated as a hardening layer alongside permissions, ACLs, and mandatory access control, with careful documentation because they can block legitimate maintenance.

## References

- [man page: chattr(1)](https://man7.org/linux/man-pages/man1/chattr.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: lsattr(1)](https://man7.org/linux/man-pages/man1/lsattr.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — ext4 attributes](https://docs.kernel.org/filesystems/ext4/) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: xattr(7)](https://man7.org/linux/man-pages/man7/xattr.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: getfattr(1)](https://man7.org/linux/man-pages/man1/getfattr.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/) — MITRE, current. Accessed 2026-11-25.
