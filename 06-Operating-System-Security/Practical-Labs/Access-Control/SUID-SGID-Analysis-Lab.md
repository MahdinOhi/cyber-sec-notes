---
title: SUID SGID Analysis Lab
aliases:
  - SUID SGID Analysis Lab
  - Special Permission Bits Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SUID SGID Analysis Lab

> [!info]+ Key idea
>
> Linux has three special permission bits beyond read, write, and execute. This lab shows how set-user-ID and set-group-ID change the identity of a running process, how the sticky bit protects shared directories, and how to audit a system for dangerous uses of these bits.

## Title and Objective

This lab is called SUID SGID Analysis Lab. The objective is to understand the set-user-ID, set-group-ID, and sticky bits. You will build small test programs in an isolated virtual machine, observe how the kernel changes process credentials at execution time, and scan the system for files that carry these bits. You will not exploit any real system.

The theory behind this lab is in [[SUID]], [[SGID]], [[Sticky-Bit]], and [[Process-Credentials-Linux]]. It builds on [[Linux-Permissions-Lab]].

## Difficulty

Intermediate. You need basic C and shell knowledge, and you should understand UID and GID from [[Linux-Users-and-Groups-Lab]].

## Learning Outcomes

After you finish this lab you can:

1. Explain what set-user-ID and set-group-ID do to a process at execution time.
2. Distinguish real, effective, and saved user identifiers.
3. Explain how the sticky bit protects files in a shared directory.
4. Compile a minimal C program that reports its effective UID.
5. Audit a system for SUID and SGID files and judge which are risky.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `suid-vm` with a snapshot named `suid-clean`.
- The GCC compiler and build tools: `sudo apt install build-essential`.
- The concept notes [[SUID]], [[SGID]], and [[Sticky-Bit]].
- Completion of [[Linux-Permissions-Lab]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `suid-vm`.
- GCC, `make`, and the C standard library headers.
- Shell tools: `find`, `ls`, `stat`, `chmod`, `id`, and `whoami`.
- A test user account created in the lab.
- A hypervisor with snapshot support.

## Lab Environment

You work in `~/suid-lab` inside the VM. You create one small C program that prints its real and effective identifiers. You then set the SUID bit on that program and run it as a different user. The VM is isolated and needs no network access. Take the `suid-clean` snapshot first.

The diagram shows what the kernel does when a process executes a file with the SUID bit set.

```mermaid
flowchart TD
    A["Process calls execve on a file"] --> B["Kernel checks file mode bits"]
    B --> C["SUID bit set"]
    B --> D["SGID bit set"]
    C --> E["Effective UID becomes file owner UID"]
    D --> F["Effective GID becomes file group GID"]
    E --> G["Saved UID stores the old effective UID"]
    F --> G
    G --> H["Program runs with elevated effective identity"]
```

The saved identifier matters because a privileged program can temporarily drop and later regain its elevated rights. The diagram explains why a SUID binary is powerful and why it is dangerous.

## Initial Configuration

Create the workspace and install the compiler if needed.

```bash
# Purpose: prepare an isolated workspace and confirm the compiler exists.
mkdir -p ~/suid-lab
cd ~/suid-lab
gcc --version

# Purpose: confirm identity and current SUID count as a baseline.
id
find / -xdev -perm -4000 -type f 2>/dev/null | wc -l
```

`gcc --version` prints the compiler version. `find / -xdev -perm -4000` searches the root filesystem for SUID files without crossing into other mounted filesystems. The `2>/dev/null` part hides permission errors so the list stays readable. These commands need user privileges except for a full system scan, which works better with `sudo`.

If `gcc` is not found, install `build-essential`. If the find command returns a small number such as 20, that is normal for a fresh Ubuntu system.

## Safety Requirements

> [!warning]+ Privileged binary experiment
>
> This lab creates a SUID program that runs with root rights. Keep it inside `~/suid-lab` inside the VM. Never copy it to a shared folder or the host. Never set SUID bits on system binaries or scripts. Remove the SUID test binary during cleanup. Take the `suid-clean` snapshot before compiling.

- Use only the test program and test user created in this lab.
- Do not write code that modifies system files. The test program only prints identifiers.
- Do not leave the SUID binary executable by other users after the lab.
- If you accidentally create a SUID shell, delete it immediately and restore the snapshot.
- Never perform these steps outside the isolated VM.

## Step-by-Step Procedure

1. Create the workspace and verify the compiler as shown above.
2. Write the small C program from Commands and Scripts into `~/suid-lab/showid.c`.
3. Compile it with `gcc -o showid showid.c` and run it as your normal user. Record the output.
4. Set the SUID bit with `sudo chmod u+s showid` and confirm with `ls -l` and `stat`.
5. Run the binary as your normal user again and observe that the effective UID changes.
6. Create a test user with `sudo useradd -m -s /bin/bash labrunner` and a throwaway password.
7. Run the binary as `labrunner` with `su - labrunner -c` and record the difference.
8. Set the SGID bit on a test file and observe the group identifier in the output.
9. Create a shared directory, set the sticky bit with `chmod 1777`, and explain its effect with a two-user test.
10. Scan the system for SUID and SGID files and review a few results with `stat`.
11. Remove the special bits, delete the files and user, and restore the snapshot.

## Commands and Scripts

The C program prints the real and effective identifiers of the process. Save it as `~/suid-lab/showid.c`.

```c
/* Purpose: show real and effective UID and GID of the current process. */
/* Authorized lab use only, inside suid-vm. */
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("real uid     = %u\n", (unsigned)getuid());
    printf("effective uid= %u\n", (unsigned)geteuid());
    printf("real gid     = %u\n", (unsigned)getgid());
    printf("effective gid= %u\n", (unsigned)getegid());
    return 0;
}
```

Compile and run it with the following commands. `gcc -o showid showid.c` writes an executable named `showid`. The `getuid` and `geteuid` calls ask the kernel for the real and effective user identifiers.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `gcc -o showid showid.c` | Compile the test program | `-o` names the output file | User | No output on success; compiler errors if the source is wrong |
| `./showid` | Run the program with your identity | None | User | Four lines of numeric identifiers |
| `sudo chmod u+s showid` | Set the SUID bit | `u+s` sets set-user-ID, `u-s` removes it | `sudo` to set on a file you own you can also use `chmod` as owner | No output; verify with `ls -l` |
| `sudo chmod g+s showid` | Set the SGID bit | `g+s` sets set-group-ID | Owner or `sudo` | No output; verify with `ls -l` |
| `ls -l showid` | View the mode string | `-l` long format | User | A mode string such as `-rwsr-xr-x` |
| `stat -c '%a %A %U %G' showid` | Show mode and owner in detail | `-c` selects the format | User | For example `4755 -rwsr-xr-x root root` |
| `sudo useradd -m -s /bin/bash labrunner` | Create a second test user | `-m` home directory, `-s` shell | `sudo` | No output; `user already exists` if repeated |
| `su - labrunner -c '/home/USERNAME/suid-lab/showid'` | Run the binary as the test user | `-c` runs one command, `-` gives a login shell | User with the password | Four identifier lines showing the elevated effective UID |
| `chmod 1777 shareddir` | Create a shared sticky directory | Leading `1` sets the sticky bit | Owner | No output; mode string ends in `rwt` |
| `find / -xdev -perm -4000 -type f 2>/dev/null` | List SUID files | `-perm -4000` matches the SUID bit, `-xdev` stays on one filesystem | `sudo` for a complete list | A list of paths; empty if none |
| `find / -xdev -perm -2000 -type f 2>/dev/null` | List SGID files | `-perm -2000` matches the SGID bit | `sudo` for a complete list | A list of paths |

Replace `USERNAME` in the `su` command with your own login name so the path is correct. When you set the SUID bit on a file owned by root, the effective UID shown by `labrunner` becomes 0 while the real UID stays as the test user. This is the central observation of the lab.

## Expected Output

Illustrative output before setting the SUID bit, run as your normal user with UID 1000:

```text
real uid     = 1000
effective uid= 1000
real gid     = 1000
effective gid= 1000
```

Illustrative output after `sudo chmod u+s showid` and running as `labrunner` with UID 1002:

```text
real uid     = 1002
effective uid= 0
real gid     = 1002
effective gid= 1002
```

The real UID still identifies who started the program. The effective UID is used for permission checks and has become root because the file owner is root. Illustrative mode listing:

```text
-rwsr-xr-x 1 root root 16800 Nov 25 12:00 showid
```

The `s` in the owner execute position marks the SUID bit. A capital `S` would mean the bit is set but execute is off, which is usually a mistake. Illustrative sticky directory listing:

```text
drwxrwxrwt 2 labadmin labadmin 4096 Nov 25 12:00 shareddir
```

The final `t` marks the sticky bit. All numbers and names here are illustrative and will differ in your VM.

## Technical Explanation

When a process calls `execve` to run a program, the kernel normally keeps the process identifiers unchanged. If the executable file has the SUID bit set, the kernel sets the effective UID to the UID of the file owner. If the SGID bit is set, it sets the effective GID to the file group. The kernel also stores the previous effective identifier in the saved identifier. These three identifiers are called real, effective, and saved.

Permission checks use the effective identifier, not the real one. This is why a SUID program owned by root can open files that only root can read. The setuid system call lets a program switch between real and effective identifiers, which is how a privileged tool can drop rights for most of its work and raise them only for a small protected operation.

A SUID bit is stored in the file's mode as an extra high bit. Octal 4000 is SUID, 2000 is SGID, and 1000 is the sticky bit. Combining them with normal mode bits gives values such as 4755. The `stat` command shows both the octal value and the symbolic string.

The sticky bit has a different meaning on directories. In a sticky directory, every user with write access may create files, but only the file owner or root may delete or rename a file. The kernel enforces this with a check in the unlink and rename paths. This is why `/tmp` is mode 1777 and safe for shared temporary files.

A SUID bit on a shell script is not honoured by the kernel in the same reliable way as on a compiled binary. The interpreter is executed instead, and behaviour varies, so Linux systems generally ignore SUID on scripts. This is a key reason to audit for scripts carrying the bit.

## Security Analysis

SUID is a deliberate privilege elevation mechanism, and it is also a classic escalation path. If a SUID root program can be tricked into running a shell or writing to an attacker-chosen path, the attacker gains root. Historically, vulnerabilities in SUID tools such as `rlogin`, `sendmail`, and various games led to full compromise. The safe design is to validate every input, avoid invoking a shell, drop privileges as early as possible, and operate on fixed paths.

An audit looks for unexpected SUID files, files owned by unusual users, world-writable SUID files, and SUID scripts. The `find / -xdev -perm -4000 -type f` command lists candidates. Compare the list against an approved baseline, because a legitimate Ubuntu system has a small known set. A new entry after a software install or an incident deserves investigation. The command `find / -xdev -perm -6000` finds files with both SUID and SGID, which are especially sensitive.

Detection in production uses file integrity monitoring, because SUID bits are stored in the inode and a change to them is visible as a metadata change. AIDE and auditd can both record this; see [[File-Integrity-Lab]] and [[Audit-Rules-Lab]].

Mitigation follows least privilege. Remove SUID bits that are not needed with `chmod u-s`, replace custom SUID programs with narrowly scoped capabilities where possible, and keep the set small and reviewed. Note that capabilities are a finer-grained alternative covered in [[Linux-Capabilities-Lab]]. A limitation of SUID auditing is that it only finds the flag, not the bug inside the program, so source review and patching remain necessary.

## Verification

- `ls -l showid` shows `s` in the owner execute position after `chmod u+s`.
- Running `./showid` as `labrunner` shows effective UID 0 while real UID is the test user's UID.
- `stat -c '%a' showid` returns 4755 when the SUID bit and mode 755 are both set.
- `chmod 1777 shareddir` produces a mode string ending in `rwt`.
- `find / -xdev -perm -4000 -type f 2>/dev/null` lists the SUID test binary in the workspace.
- Removing the bit with `sudo chmod u-s showid` makes the effective UID equal the real UID again.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| The mode shows capital `S` instead of `s` | Execute bit is off while SUID is on | Add execute with `chmod u+x showid` |
| Effective UID does not change | The binary is not owned by root, or the bit was not set | Check `ls -l` and reset with `sudo chown root:root showid` then `sudo chmod u+s showid` |
| `su` cannot find the binary | The path contains your username and it was replaced incorrectly | Use the absolute path from `pwd` and check with `ls -l` |
| `find` prints many permission errors | Scanning as a normal user | Prefix with `sudo` or keep `2>/dev/null` |
| The sticky bit appears as capital `T` | Execute bit missing on the shared directory | Restore with `chmod 1777 shareddir` |
| Compiler reports missing headers | build-essential not installed | Install with `sudo apt install build-essential` |

## Cleanup

1. Remove the special bits with `sudo chmod u-s g-s showid`.
2. Delete the test binary and source with `rm -f ~/suid-lab/showid ~/suid-lab/showid.c`.
3. Remove the shared directory with `rm -rf ~/suid-lab/shareddir`.
4. Delete the test user with `sudo userdel -r labrunner` after exiting any session as that user.
5. Remove the workspace with `rmdir ~/suid-lab` once it is empty.
6. Shut down `suid-vm` and restore the `suid-clean` snapshot.

## Review Questions

1. Why does a SUID program run with a different effective UID but the same real UID?
2. What is the purpose of the saved identifier?
3. Why is a sticky directory safe for shared temporary files?
4. Name two properties that make a SUID binary dangerous during an audit.
5. Why should you treat SUID on a shell script differently from SUID on a compiled binary?

## References

- [execve(2) — Linux man-pages project](https://man7.org/linux/man-pages/man2/execve.2.html), current. Accessed 2026-11-25.
- [setuid(2) — Linux man-pages project](https://man7.org/linux/man-pages/man2/setuid.2.html), current. Accessed 2026-11-25.
- [credentials(7) — Linux man-pages project](https://man7.org/linux/man-pages/man7/credentials.7.html), current. Accessed 2026-11-25.
- [inode(7) — Linux man-pages project](https://man7.org/linux/man-pages/man7/inode.7.html), current. Accessed 2026-11-25.
- [chmod(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/chmod.1.html), current. Accessed 2026-11-25.
- [find(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/find.1.html), current. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1548.001: Setuid and Setgid](https://attack.mitre.org/techniques/T1548/001/), MITRE, current. Accessed 2026-11-25.
- [CWE-250: Execution with Unnecessary Privileges — MITRE](https://cwe.mitre.org/data/definitions/250.html), current. Accessed 2026-11-25.
