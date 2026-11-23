---
title: Audit File Permissions
aliases:
  - Linux Permission Audit
  - File Permission Review
  - World Writable File Check
tags:
  - system-security
  - linux-hardening
  - filesystem
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Audit File Permissions

> [!info]+ Key idea
>
> Linux file permissions decide who can read, write, or execute each file, so a single wrong setting can expose secrets or let an attacker run code. This lab teaches you to read permission strings, find world-writable and ownerless files, and check the settings that protect sensitive files such as SSH keys.

## Lab Title

Audit File Permissions and Ownership on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to decode Linux permission strings, distinguish the three permission classes (owner, group, others), find files and directories that are writable by everyone, identify files with no valid owner, check the permission mode of sensitive files such as private keys and configuration files, and interpret the effect of the user mask (`umask`). You will produce a short findings list and apply one safe correction.

## Difficulty Level

Beginner. The commands are read-only until the final correction step, and every flag is explained.

## Required Knowledge

A Linux file has three permission classes: the owner, the group, and everyone else (often called others or world). Each class can have read (`r`), write (`w`), and execute (`x`) permission. Directories use execute permission to allow traversal. A numeric mode such as `644` means owner read/write, group read, others read; `755` adds execute for everyone, which is normal for directories and programs. The `umask` is a value that removes permissions from newly created files; a umask of `022` produces `644` files. Review [[File-Permission-Hardening]] and [[Directory-Permission-Hardening]] before this lab if you want the full theory of why these modes matter.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network with a pre-change snapshot named `pre-permission-audit`.
- A terminal and the standard utilities `ls`, `find`, `stat`, `umask`, `chmod`, and `sudo`.
- The dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Work only inside the isolated Ubuntu VM. The host-only adapter places it on `192.168.56.0/24` with no route to the internet or your real LAN. All paths and files used here are created inside the VM and contain dummy content only. Take the snapshot before starting so a mistaken `chmod` can be undone by restoring the VM.

## Network and System Architecture

The workstation connects to the VM through a private virtual switch. The audit reads metadata from the VM's disk; nothing crosses the network.

```mermaid
flowchart TD
    HOST["Workstation (192.168.56.1)"]
    SWITCH["Host-only switch (192.168.56.0/24)"]
    VM["Ubuntu 24.04 LTS VM (192.168.56.10)"]
    FILES["Files under /home/labuser and /etc"]
    SNAP["Snapshot: pre-permission-audit"]
    HOST --- SWITCH
    SWITCH --- VM
    VM --- FILES
    VM --- SNAP
```

## Safety Requirements

Stay in the isolated VM. Do not run broad `chmod -R` commands across the whole filesystem; changing permissions on system directories can break the OS. The final correction changes one file you create yourself. Never copy real private keys or real secret files into the lab. Because an incorrect recursive permission change can destroy access, use the snapshot as your recovery path and confirm every target path before pressing Enter.

## Initial System State

Sign in as `labuser`, open a terminal, and create a practice file plus a practice directory with deliberately loose permissions so you have a safe finding to fix:

```bash
echo "dummy secret data" > ~/notes.txt
chmod 666 ~/notes.txt
mkdir -p ~/shared
chmod 777 ~/shared
```

Purpose: `echo` writes dummy text to a file, `chmod 666` makes it readable and writable by everyone, and `chmod 777` makes the directory fully open. These values are intentionally insecure and exist only for practice. Verification: `ls -l ~/notes.txt ~/shared` should show the loose modes. `sudo` is not required because you own the files.

## Step-by-Step Procedure

1. Print the current `umask` to see what permissions new files receive by default.
2. List files in your home directory in long format and decode one permission string field by field.
3. Create a new file and confirm its mode matches the `umask` prediction.
4. Search your home directory for world-writable files using `find`.
5. Search for files with no valid owner or group using numeric UID/GID checks.
6. Inspect sensitive files such as SSH private keys and verify their modes are restrictive.
7. Check the `/etc/passwd`, `/etc/shadow`, and `/etc/ssh/sshd_config` modes for reference.
8. Apply one safe correction to the practice file and verify it.
9. Record your findings in a short text file.

## Commands and Scripts

```bash
# Purpose: show the default permission mask and create a test file.
umask
touch ~/umask-test.txt
stat -c '%a %n' ~/umask-test.txt
```

`umask` prints a value such as `0022`. `touch` creates an empty file. `stat -c '%a %n'` reports the numeric mode and name; a result of `644` reflects a `0022` mask (base `666` minus `022`). The `%a` format means numeric access mode.

```bash
# Purpose: decode a long-format listing.
ls -l ~/notes.txt
# Example output on Ubuntu 24.04 (illustrative):
# -rw-rw-rw- 1 labuser labuser 18 Nov 23 10:00 /home/labuser/notes.txt
```

The first character is the file type (`-` for a regular file, `d` for a directory). The next nine characters are three groups of three: owner, group, and others. `rw-` means read and write but not execute. `666` in octal is the same information in numeric form.

```bash
# Purpose: find world-writable files and directories in the home directory.
find ~ -perm -o=w -type f 2>/dev/null
find ~ -perm -o=w -type d 2>/dev/null
```

`-perm -o=w` matches entries where the "others" write bit is set. `-type f` limits to files and `-type d` to directories. `2>/dev/null` hides permission-denied messages from directories you cannot read, keeping the output clean. `sudo` is not needed for your own home directory.

```bash
# Purpose: find files with no valid owner or group (orphaned files).
sudo find /home -nouser -o -nogroup 2>/dev/null
```

`-nouser` matches files whose UID does not map to an account, and `-nogroup` does the same for GID. `sudo` is needed to traverse protected directories. On a clean VM this should return nothing; any result is a finding because an orphaned file cannot be reliably attributed.

```bash
# Purpose: check modes of sensitive system files.
stat -c '%a %U %n' /etc/passwd /etc/shadow /etc/ssh/sshd_config
ls -l ~/.ssh 2>/dev/null
```

`%a` prints the mode and `%U` the owner name. Typical hardened values are `644` for `/etc/passwd` and `600` or `640` for `/etc/shadow`. If `~/.ssh` exists, private keys inside it should be `600`; a private key readable by others is a serious finding because it can be copied and used for impersonation.

```bash
# Purpose: apply one safe correction and verify it.
chmod 600 ~/notes.txt
stat -c '%a %n' ~/notes.txt
```

`chmod 600` grants read and write to the owner only, removing access from group and others. Because you own the file, no `sudo` is required. The second command verifies the new mode. This is the only modification step in the lab.

## Expected Output

The `umask` command should print `0022` on a default Ubuntu setup, and `~/umask-test.txt` should appear with mode `644`. The `find` commands should list `~/notes.txt` and `~/shared` as world-writable, because you deliberately set those modes. The orphaned-file search should produce no output on a clean VM. The sensitive-file check should show `/etc/passwd` as `644` and `/etc/shadow` as `640` or `600`. After the correction, `~/notes.txt` should report `600`. Treat any numbers you record as observations from your own VM; illustrative lines above are examples, not guaranteed captures.

## Technical Explanation

Permission bits are stored as a numeric mode in the file's metadata (inode). Each of the three classes has three bits: read has value 4, write 2, and execute 1, so a class can total 0 through 7. The mode `644` is owner `4+2=6`, group `4`, others `4`. Directory execute permission means the ability to enter the directory and access file names, so removing it from `others` on a directory blocks traversal even if the directory is readable. This is why `777` on a directory is dangerous: anyone can create, delete, and rename files inside it.

The `umask` works by masking bits, not by adding them. New regular files start from `666` and new directories from `777`, then the umask bits are subtracted. A `0022` mask removes write permission from group and others, producing `644` files and `755` directories. A stricter `0077` mask produces `600` files and `700` directories, which is appropriate for directories holding private data. This is a default that affects all future files, so it is a baseline setting rather than a one-off fix.

World-writable files are risky because any local user can modify them. If such a file is executed or is read by a privileged process, an attacker can substitute malicious content, a pattern known as a permission-based privilege escalation. Orphaned files are risky for a different reason: ownership is the basis of accountability, and a file with a UID that maps to nobody cannot be tied to a responsible account. Sensitive files such as SSH private keys must be `600` because SSH itself refuses to use a key that is group- or world-readable; the tool is enforcing the security rule for you.

## Verification Procedure

Verify both the correction and the absence of accidental changes:

```bash
stat -c '%a %n' ~/notes.txt
find ~ -perm -o=w -type f 2>/dev/null
umask
```

The first command must report `600`. The second should no longer list `notes.txt` (it may still list the `~/shared` directory because you did not change that in the correction step; note this as a remaining finding). The third should still show `0022`, confirming you did not alter the mask. If the mode did not change, check that you own the file and that no filesystem-level restriction is in place.

## Common Errors

- Reading permission strings as free text instead of three-bit groups; decode owner, group, then others in order.
- Forgetting that `find -perm -o=w` needs the leading dash to mean "this bit is set" rather than an exact match.
- Running an orphaned-file search without `sudo` and misreading the permission-denied lines as findings.
- Assuming `644` is always safe; it is fine for public configuration but wrong for a private key.

## Troubleshooting

If `stat` reports a different mode than expected, another process or a directory default may have applied; re-read the variable with `stat -c '%a %n'`. If `find` returns too much noise, narrow the path to `~/` rather than `/`. If a permission-denied line appears, add `sudo` for system paths only. If the correction fails with "Operation not permitted", confirm you are signed in as `labuser` and own the file, then use `sudo chown labuser:labuser ~/notes.txt` before retrying.

## Security Observations

Permissions implement least privilege at the filesystem level: each subject gets only the access it needs. A world-writable home directory or a loosely permissioned private key collapses that boundary and makes lateral movement easy. Regular audits should focus on exceptions rather than the majority of files, because the interesting findings are the few files that deviate from the baseline. This lab connects to [[File-Permission-Hardening]] for the design principles and to [[Security-Baseline-Validation]] for automating the comparison. In an enterprise, the same checks would be scripted and alerted on, a theme developed in [[System-Hardening-Automation]].

## Cleanup Procedure

Remove the practice artifacts and restore the snapshot:

```bash
rm -f ~/notes.txt ~/umask-test.txt ~/permission-findings.txt
rmdir ~/shared
```

Verify with `ls -l ~/notes.txt ~/shared`; both should report that the file or directory does not exist. Then use your hypervisor menu to shut down the VM and restore the `pre-permission-audit` snapshot. This rolls back any permission change you made, including the `chmod 600` correction, and returns the VM to its starting state. Do not leave loose-permission practice files behind.

## Questions

1. What does the mode `640` allow for owner, group, and others?
2. Why does a umask of `0022` produce `644` files rather than `666` files?
3. What is the security difference between a world-writable file and a world-writable directory?
4. Why should an SSH private key never be group-readable?
5. How would an orphaned file undermine accountability during an investigation?

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-23.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-23.
- [umask(2) — Linux manual page](https://man7.org/linux/man-pages/man2/umask.2.html) — Linux man-pages project. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
