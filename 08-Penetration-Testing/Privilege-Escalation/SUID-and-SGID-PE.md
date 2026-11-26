---
title: SUID and SGID Privilege Escalation
aliases:
  - SUID and SGID PE
  - Set User ID and Set Group ID Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - linux
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# SUID and SGID Privilege Escalation

> [!info]+ Key idea
>
> A set-user-ID or set-group-ID program runs with the effective identity of its owner or group. If that program can be influenced to perform a different action than intended, a standard user may exercise the owner's authority.

> [!warning]+ Authorization boundary
>
> Analyze SUID and SGID programs only in an intentionally vulnerable local virtual machine or an authorized lab. Do not exploit these bits on production systems. Do not read real protected files or collect real secrets.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, code, and output shapes are illustrative and were not executed on a live host.

Set-user-ID (SUID) and set-group-ID (SGID) bits exist for legitimate reasons. A password change tool needs to update a root-owned file. A group-owned utility needs access to group-owned devices. The security problem appears when a privileged program accepts input that lets a user redirect its authority. This note explains the mechanism, shows how to enumerate these files with native commands, and gives a safe lab method to demonstrate the transition with a harmless marker. Deep credential transition details are in [[Linux-Privilege-Model]]. Related writable paths appear in [[Writable-Files-and-Directories]] and [[PATH-Hijacking]].

## 1. Fundamentals

### The bits and what they change

A regular executable normally runs with the effective user identifier of the caller. If the set-user-ID bit is set and the file is owned by root, the kernel sets the process effective user identifier to zero at execution time. The real user identifier stays the caller's identifier. Saved identifiers allow the program to switch between them.

The set-group-ID bit has two meanings. On an executable, it sets the effective group identifier to the file's group. On a directory, it causes new entries to inherit the directory group. The sticky bit, seen on `/tmp`, limits deletion within a world-writable directory.

In a long listing, an `s` in the owner execute position marks SUID, an `s` in the group execute position marks SGID, and a `t` in the others execute position marks the sticky bit. An uppercase `S` or `T` means the corresponding execute bit is not set, which is usually a configuration error.

### Why the mechanism exists

A user must be able to change their own password, yet the password database is root-owned. The password utility is therefore SUID root and performs a narrow, checked operation. Similarly, some network utilities need raw socket access and use group ownership or capabilities. The design delegates a specific authority, not general root access. A flaw in the specific checks turns delegation into escalation.

### What makes a SUID program risky

A SUID program becomes a path when it lets a caller do one of the following:

- Start another program or shell through an option or environment variable.
- Read or write an arbitrary file path supplied by the caller.
- Load a library from a directory the caller controls.
- Follow a relative path that the caller can influence through the working directory or `PATH`.
- Pass caller-controlled text to a shell or interpreter.
- Convert a non-privileged file into a privileged output file.

These are descriptions of behavior, not instructions for a specific binary. The tester verifies behavior in the lab. Naming a binary without evidence is not a finding.

### Difference from capabilities

A file capability grants a specific kernel power, such as `CAP_NET_RAW`, without changing the user identifier. A SUID bit changes identity. Both appear in enumeration. [[Linux-Capabilities-PE]] covers the capability case. A system with fine-grained capabilities often needs fewer SUID binaries, which is a hardening goal.

## 2. Core theory

### The credential transition

The kernel decides the new effective identifier when `execve` loads an executable. The rules consider the file owner, the set-user-ID bit, the set-group-ID bit, and capability sets. The real identifier remains the caller's. The saved set-user identifier is set to the new effective identifier so the program can temporarily drop and regain privilege.

A useful mental model is that SUID changes who the process appears to be for permission checks, not who launched it. Process listings may show the real user in one column and the effective user in another. `/proc/<pid>/status` shows `Uid` with four values: real, effective, saved set, and filesystem. The filesystem identifier also matters for file access in some cases.

### Shell escape concept

Many trusted programs offer a feature that runs another command: a pager, an editor, a help viewer, a backup option, or a scripting mode. If the program is SUID root and the feature does not drop privilege, the spawned command inherits root. The general pattern is called shell escape. A tester identifies it by examining documented features and confirming in a lab. This note does not provide command lists targeting specific production binaries.

### Argument and environment injection

A SUID program may read environment variables such as `PATH`, `LD_PRELOAD`, or an application-specific configuration variable. If the program accepts a relative command name and the caller can prepend a writable directory to `PATH`, the program may execute a different binary with elevated identity. That is [[PATH-Hijacking]]. If it loads a library by name and respects a user-controlled path, that is [[DLL-Search-Order-Issues]] on the Linux side. Environment handling is a frequent source of mistakes.

### File operations under elevated identity

A SUID program that writes to a caller-specified path performs the write as the file owner. If the caller controls the path, the program can create or overwrite files that the caller cannot normally touch. The smallest safe proof is a marker file in a protected lab directory. Do not test against real configuration or account files.

### Mount and filesystem constraints

A filesystem mounted with `nosuid` ignores set-user-ID and set-group-ID bits. A mount with `noexec` prevents direct execution. A container overlay may present bits differently from the host. Always read `mount` or `/proc/mounts` before concluding that a discovered bit has effect. A file on a `nosuid` mount is a false positive for escalation.

### Distribution differences

SUID binaries differ across distributions and versions. Some distributions ship fewer by default. Some set-group-ID programs are required for multimedia or printing. Record the distribution and version. A result from one lab image does not transfer to another.

## 3. Technical internals

### Enumerating SUID and SGID files

Illustrative lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
find / -xdev -perm -4000 -type f 2>/dev/null
find / -xdev -perm -2000 -type f 2>/dev/null
find / -xdev -perm -6000 -type f 2>/dev/null
ls -l /usr/bin/passwd
```

`-perm -4000` matches the set-user-ID bit. `-perm -2000` matches set-group-ID. `-perm -6000` matches both. `-xdev` avoids pseudo file systems. `2>/dev/null` hides permission-denied lines; record that suppression. Expected output is a list of paths with mode bits visible through `ls -l`.

Interpretation requires a baseline. Compare the list with a clean installation of the same distribution. Unexpected entries deserve attention. A SUID copy of a shell, an interpreter, or a general-purpose utility in a nonstandard directory is suspicious. A standard password utility in `/usr/bin` is expected. The tester examines behavior before writing a finding.

### Reading the credential state

```bash
# Illustrative commands. NOT_TESTED on a live host.
id
cat /proc/self/status | grep -E '^(Uid|Gid|Groups):'
ps -eo user,effective_user,group,comm
```

`id` shows real and effective identifiers. `/proc/self/status` shows the four identifier values. `ps` may show both real and effective users depending on flags and version. Expected output is a short table. After running a SUID test program in the lab, the effective identifier should change while the real identifier stays the same. That observation is the core proof of the mechanism.

### Safe lab demonstration program

The following C program is deliberately harmless. It writes an empty marker file to a fixed lab path and prints identifiers. It is compiled and owned by root in the lab, with the set-user-ID bit set. A standard user runs it and observes the effective identifier change. The program does not start a shell, read secrets, or accept a caller-supplied path.

```c
/* Illustrative lab-only program. NOT_TESTED. Compile in a disposable VM. */
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>

int main(void) {
    int fd = open("/var/tmp/lab-privesc-marker", O_CREAT | O_WRONLY, 0644);
    if (fd < 0) {
        perror("open");
        return 1;
    }
    close(fd);
    printf("real uid: %ld effective uid: %ld\n",
           (long)getuid(), (long)geteuid());
    return 0;
}
```

Objective: show that a SUID binary executes with the owner's effective identity. Dependencies: a C compiler and a lab virtual machine. Build and set the bit as root in the lab:

```bash
# Illustrative lab-only commands. NOT_TESTED.
gcc -o /usr/local/bin/lab-marker lab-marker.c
chown root:root /usr/local/bin/lab-marker
chmod 4755 /usr/local/bin/lab-marker
ls -l /usr/local/bin/lab-marker
```

`chmod 4755` sets the set-user-ID bit and the normal execute bits. Expected output of `ls -l` shows an `s` in the owner execute position. A standard user then runs `/usr/local/bin/lab-marker`. Expected output prints a non-zero real user identifier and effective identifier zero. The marker file appears in `/var/tmp` with root ownership. Interpretation: the kernel changed effective identity at execution, and the file operation used that identity. Common errors include a compiler not installed, a directory mounted with `nosuid`, or a permissions error creating the marker. Limitations include hardened kernels and mandatory access control that may deny the file write even with effective root.

### SGID on directories

A directory with the set-group-ID bit gives newly created files the directory's group. This is usually intentional for collaboration. It becomes interesting when the group owns a privileged resource and a user can create files in the directory. The check is `ls -ld` and `getfacl`. Interpretation focuses on whether the resulting group ownership grants access the user should not have.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine. Confirm that the file system holding `/usr/local/bin` is not mounted with `nosuid`. Create one standard lab account. Take a snapshot. Define that the only allowed change is the creation of the harmless marker program and file.

### Step-by-step workflow

1. Confirm identity with `id`.
2. Confirm mount options with `mount | grep ' / '`.
3. Enumerate SUID and SGID files with `find`.
4. Compare against a clean baseline for the distribution if one is available.
5. For each unexpected file, record owner, group, mode, path, and size.
6. Read documentation for the program in the lab, using `man` or the vendor page.
7. Form a hypothesis about which feature could redirect authority.
8. Validate with the harmless marker program, not with a real payload.
9. Capture identity before and after, plus marker ownership.
10. Restore the snapshot.

### Expected output and interpretation

Expected output after the demonstration is a printed real identifier, a printed effective identifier of zero, and a root-owned marker file. That proves the SUID mechanism in the lab. It does not prove that any production SUID program is vulnerable. For each real program, the finding must describe the specific feature that redirects authority and the observed effect.

### Common errors

- A `nosuid` mount prevents the bit from taking effect. Record this and move on.
- The compiler or `gcc` is absent. Use an equivalent lab tool or skip the demonstration.
- The marker path already exists. Use a fresh lab path and record it.
- A mandatory access control policy blocks the write. Record the denial as an environment constraint.
- The output shows effective identifier zero but the marker is owned by the real user. That may indicate a filesystem identifier difference or a policy; investigate before concluding.

## 5. Advanced practice

### Baseline comparison

Create a baseline of expected SUID files from a clean installation of the same distribution and patch level. Compare the lab list against it. A new entry after a software install points to the responsible package. This is a practical root cause technique and belongs in the finding.

### Combining with writable paths

A SUID program that reads configuration from a writable directory is effectively a [[Permission-Misconfigurations]] case with elevated identity. The chain is two links: writable configuration plus privileged consumer. Remediation can fix either. Prefer fixing the permission, because it also protects against other consumers.

### Interaction with sudo

SUID and sudo solve similar problems in different ways. sudo delegates specific commands with policy and logging. A SUID bit delegates all behavior of a program. Well-hardened systems reduce SUID usage in favor of sudo or capabilities. [[Sudo-Misconfigurations]] covers the delegated case.

### Automation with enumeration scripts

LinPEAS and Linux Smart Enumeration list SUID and SGID files and highlight unusual entries. [[LinPEAS-and-Linux-Smart-Enumeration]] explains how to interpret the colors. The scripts use known heuristics, so a legitimate but uncommon binary can be highlighted. Verify manually.

### Remediation trade-offs

Removing a SUID bit can break password changes, mount helpers, or privileged diagnostics. Before recommending removal, confirm what breaks. Prefer replacing broad SUID delegation with a capability, a sudo rule with logging, or a redesigned helper that validates input. Test in the lab.

## Detection

Useful signals include the creation of a new SUID or SGID file, a change to the mode bits of an existing privileged binary, execution of an unusual SUID binary by a standard user, and a privileged process spawned by a SUID parent. `auditd` can watch the `chmod` and `fchmodat` system calls and changes under trusted directories. File integrity monitoring can detect mode changes on protected paths. Central collection prevents local log alteration. Baseline the expected SUID set so alerts are meaningful. [[Privilege-Escalation-Detection]] develops the rule process.

## Hardening

Maintain an approved SUID and SGID inventory. Remove bits that are not required. Replace broad SUID programs with capabilities or well-scoped sudo rules. Keep SUID binaries owned by root and stored in protected directories. Mount untrusted directories with `nosuid` and `noexec`. Patch programs with known privilege handling flaws. Use a mandatory access control policy on high-value hosts. Include SUID review in deployment checks so new packages do not reintroduce broad bits. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Remove the lab marker program and marker file. Restore original ownership and modes from the snapshot. Confirm that no new SUID files remain. Remove compiler artifacts from shared paths. Keep only approved evidence. Report any change that could not be reverted.

## Summary

SUID and SGID bits change effective identity at execution. They are legitimate tools that become escalation paths when a caller can redirect the privileged behavior. Enumerate with `find`, inspect with `ls` and `getfacl`, check mount options with `mount`, and validate only with harmless lab markers. Record real and effective identifiers as evidence.

## Interpreting a real SUID listing

A listing of set-user-ID files is a list of questions, not answers. A practical interpretation method uses four columns: path, owner, purpose, and exposure. The path tells you whether the file is in a standard location. The owner tells you which identity is delegated. The purpose comes from documentation or package metadata in the lab. The exposure describes what a caller can influence: arguments, environment, configuration, libraries, or the working directory.

A standard password utility in `/usr/bin`, owned by root, with a narrow documented purpose, has low exposure and is expected. A custom helper in `/opt/lab/bin`, owned by root, with an option that accepts a file path, has higher exposure because the caller chooses the path. A general-purpose interpreter with the bit set is almost always suspicious because interpreters can execute arbitrary code by design. A script with the bit set is also suspicious, because most kernels ignore the set-user-ID bit on interpreted scripts; the bit is then a configuration error rather than a working path. Record the distinction.

## Common false positives

- A SUID binary on a `nosuid` mount. The bit is ignored. Check `mount` before reporting.
- A set-user-ID bit on a shell script. Many kernels ignore it for interpreters. Verify the observed effective identifier.
- A file with uppercase `S` or `T` in the mode string. The execute bit is missing, which changes behavior.
- A helper that drops privilege before doing its work. Reading documentation and observing the process may show this.
- A mandatory access control policy that denies the operation even with effective root. Record the denial.
- A file that is part of a container image layer and has no effect in the running namespace.

A tester who rejects a candidate with a clear reason produces better evidence than one who reports every flagged path. Include rejected candidates in the lab worksheet with the reason.

## Practice questions for the lab

1. Run `find / -xdev -perm -4000 -type f` in the lab and count the results. Compare with a clean image if one is available.
2. Explain the difference between real, effective, saved set, and filesystem user identifiers using the output of the demonstration program.
3. A file shows `rwsr-xr-x`. Explain each character in the mode string.
4. Show that a set-user-ID bit on a mount with `nosuid` does not change effective identity in the lab.
5. Explain why a set-user-ID shell script is usually not a working path on modern kernels.
6. Describe how you would verify that removing a bit did not break legitimate functionality.

## Validation limits

The harmless marker demonstration proves the credential transition. It does not prove that a particular production SUID program is unsafe. To claim that, the tester must show a specific feature that redirects authority and the resulting effect. This note deliberately avoids a catalog of commands against named production utilities, because such a catalog would be easy to misuse and would age quickly. The method of reading behavior from documentation and confirming in a lab is both safer and more durable.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [execve(2) — Linux manual page](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project. Accessed 2026-11-26.
- [chmod(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
