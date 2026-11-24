---
title: SUID
aliases:
  - Setuid
  - Set User ID
  - setuid bit
  - chmod u+s
tags:
  - linux
  - filesystem
  - permissions
  - privilege-escalation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SUID

> [!info]+ Key idea
>
> The setuid bit makes an executable run with the effective identity of its owner, usually root, so an ordinary user can perform a specific privileged task. It is powerful and dangerous: the classic example is `/usr/bin/passwd`, and auditing setuid binaries is a standard security task.

## Introduction

An ordinary Linux user cannot write to `/etc/shadow`, the root-owned file that stores password hashes, as described in [[etc-directory]]. Yet any user can change their own password by running `passwd`. How? The `/usr/bin/passwd` program carries the setuid bit, so when a user runs it, the process runs with root's effective user ID and can update the shadow file on the user's behalf.

Setuid, short for set user ID, is a permission bit stored in the file's inode, as described in [[Inodes]]. It changes the identity a program uses while it runs, not the permissions needed to read or execute the file. This distinction matters: setuid does not make a file readable by everyone; it changes what happens after execution starts.

This is one of the most security-relevant features in Linux. A flaw in a setuid root program can turn into full privilege escalation, so attackers enumerate these binaries quickly after gaining a foothold, and defenders audit them regularly. This note explains the identity model, how `passwd` uses setuid, how to find and triage setuid files, the real attack classes, and the defences. It builds on [[Special-Permissions]], [[Ownership]], and [[Filesystem-Permissions]].

> [!warning]+ Authorized lab only
>
> All demonstrations here are for a disposable virtual machine you own. Never create setuid binaries on a shared or production system, never target real accounts or credentials, and always pair an attack explanation with its detection and remediation.

## How Setuid Changes Identity

A process has several user IDs, which can be seen in the `Uid` line of `/proc/<pid>/status` as described in [[proc-directory]]:

- Real user ID: who actually started the process.
- Effective user ID: the identity used for most permission checks.
- Saved set-user ID: a stored copy that lets a privileged program switch between privileges.
- Filesystem user ID: used for filesystem access checks on some systems.

Normally all of these are the same. When a setuid executable is run, the kernel sets the effective user ID to the file owner's ID. The real user ID stays as the caller, which lets the program know who actually launched it. A carefully written program uses the saved set-user ID to drop privileges for most of its work and regain them only for the specific privileged operation.

Inspect the identity fields for your shell:

```bash
id
grep '^Uid' /proc/self/status
```

The four numbers in `Uid` correspond to real, effective, saved set-user, and filesystem user ID.

> [!note]+ Setuid is about execution
>
> The bit affects what identity the process runs under. It does not change who can read the file, and it does not grant the caller root privileges outside that program. Once the program exits, the user's privileges are unchanged.

## The passwd Example

`/usr/bin/passwd` is the canonical setuid program. Its job is to update a user's password, which means writing to the root-owned `/etc/shadow` file. Ordinary users cannot write that file, so the program temporarily runs as root.

Inspect it:

```bash
ls -l /usr/bin/passwd
stat -c '%a %A %U %G %n' /usr/bin/passwd
findmnt -T /usr/bin/passwd
```

On a typical system the mode is `4755` with owner root. The leading `4` is the setuid bit, and the `s` in the user execute position confirms it. The exact mode and path can vary by distribution, so verify locally rather than memorising one value.

The flow looks like this:

```mermaid
flowchart TD
    USER["Ordinary user alice runs passwd"] --> EXEC["Kernel starts executable"]
    EXEC --> CHECK["Inode has setuid bit and root owner"]
    CHECK --> EUID["Process effective UID becomes root"]
    EUID --> VALIDATE["Program validates alice and requests new password"]
    VALIDATE --> WRITE["Program writes updated hash to /etc/shadow"]
    WRITE --> DROP["Program exits and privileges end"]
```

The important point for security analysis is that the program, not the user, is trusted. Everything the user supplies is untrusted input to a privileged program. If the program mishandles that input, the user may be able to make it do something other than change a password.

Related tools also use setuid. `sudo` is setuid root and enforces the rules in `/etc/sudoers`, as discussed in [[etc-directory]]. Some systems use `su` similarly. These are expected and should be on any baseline.

## Finding Setuid Files

The primary audit command is:

```bash
sudo find / -xdev -type f -perm -4000 -printf '%m %u %g %s %TY-%Tm-%Td %p\n' 2>/dev/null | sort -k6
```

Reading the command:

- `-xdev` keeps the search on one filesystem, preventing the scan from wandering into `/proc`, `/sys`, and mounted shares. Run it once per mount point for a full audit.
- `-type f` selects regular files.
- `-perm -4000` matches files with the setuid bit set.
- `-printf` prints mode, owner, group, size, modification date, and path.
- Errors such as permission-denied messages are sent to `/dev/null`.

Compare the result with a known-good baseline. A package manager can verify whether a setuid file came from a trusted package:

```bash
dpkg -S /usr/bin/passwd
sudo debsums /usr/bin/passwd
```

On Red Hat systems use `rpm -qf` and `rpm -V`. A setuid file that is not from any package is a strong candidate for investigation.

Find recently added or changed setuid files:

```bash
sudo find / -xdev -type f -perm -4000 -mtime -7 -printf '%TY-%Tm-%Td %p\n' 2>/dev/null
```

Look for files with unusual owners or group ownership:

```bash
sudo find / -xdev -type f -perm -4000 ! -user root -printf '%m %u %p\n' 2>/dev/null
```

A setuid binary owned by a non-root user runs with that user's privileges, which is less dramatic but can still be abused if that user has access to something sensitive.

> [!warning]+ Do not rely on a single scan
>
> Rootkits can hide files from `find`. A baseline from a clean build, file-integrity monitoring, and package verification together give stronger assurance than any one command.

## Triage: Is a Setuid Binary Safe?

When you find an unfamiliar setuid file, work through these questions:

1. Which package owns it? `dpkg -S` or `rpm -qf` answers this. No package suggests a local file, which needs justification.
2. What does it do? Check its name, man page, and strings. A helper in `/usr/libexec` may be legitimate but complex.
3. Who owns it? Root is expected for privileged tools.
4. Is it writable by others? A setuid file writable by a group or everyone is a critical finding, because any allowed user can replace it.
5. Is it a script? Linux ignores setuid on interpreted scripts, but a setuid script is still a sign of a misunderstanding worth reviewing.
6. Does it need the bit? Many historical setuid tools have been replaced by capabilities or sudo rules.

Check writability across the tree:

```bash
sudo find / -xdev -type f -perm -4000 -perm /022 -printf '%m %u %p\n' 2>/dev/null
```

This combines the setuid test with a check for group or other write bits. Any result is urgent.

## Attack Classes and Real Examples

Setuid vulnerabilities have a long history. Understanding the categories helps you reason about new cases.

### Shell escape

A setuid program that launches a shell or an external command without dropping privileges can let the user keep root access. Historical examples include tools that offered a "help" or "shell" option and failed to reduce privileges first. The defence is to drop effective privileges before any user-controlled execution and to restore them only in small, controlled sections.

### Environment manipulation

A setuid program that trusts environment variables such as `LD_PRELOAD`, `LD_LIBRARY_PATH`, or `IFS` can be tricked into loading attacker-controlled code or interpreting input differently. Modern dynamic loaders ignore such variables for setuid binaries, which is why you cannot simply set `LD_PRELOAD` to override a library in `/usr/bin/passwd`. Older programs and custom setuid tools still need to sanitise their environment. Dynamic linking is covered in the planned Shared-Libraries and Dynamic-Linking notes.

### Path and symlink attacks

A setuid program that writes to a predictable path in a user-writable directory can be redirected with a symbolic link, as described in [[Symbolic-Links]] and [[tmp-directory]]. The fix is atomic creation and descriptor-based operations.

### Race conditions

A time-of-check to time-of-use race lets an attacker swap a file or path between the program's check and its use. Descriptor-based operations and atomic system calls are the defence.

### Input validation and memory safety

A buffer overflow or format-string bug in a setuid root program can lead directly to root code execution. This is why setuid programs are held to a high coding standard and why reducing their number is a security goal. Memory-protection mechanisms such as stack canaries and ASLR help but do not remove the need for correct code.

### Known historical cases

Many real vulnerabilities have involved setuid tools. Password change utilities, printing tools, and administrative helpers have all had flaws that allowed local privilege escalation. Rather than memorising a list of old CVEs, focus on the pattern: a privileged program with untrusted input is an attack surface. Check current advisories before citing a specific CVE in a report, because the status and affected versions change.

## Detection and Remediation

Detection engineering for setuid abuse includes:

- Baselines of expected setuid files, compared regularly with file-integrity monitoring.
- Alerts on new setuid bits appearing, especially outside standard package paths.
- Monitoring process creation where the effective UID is root but the parent belongs to an ordinary user.
- Auditing failed attempts to run unusual setuid binaries.
- Reviewing package verification output for modified privileged binaries.

Remediation steps after a suspicious finding:

1. Remove the setuid bit if it is not needed: `sudo chmod u-s /path/to/file`.
2. Determine how it appeared and whether the system is compromised.
3. Replace the binary from a trusted package if it was modified.
4. Apply `nosuid` to any filesystem where setuid files should not be honoured, as described in [[Mounting]].
5. Replace setuid with a narrower Linux capability where possible. Capabilities are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.
6. Rotate credentials if a compromise is confirmed.

> [!important]+ Removing setuid can break legitimate functions
>
> Clearing the bit from `passwd` will stop ordinary users changing their passwords. Always test in a lab, understand the function, and use a controlled change process on real systems.

## Practical: Observing Effective Privileges

The following are lab exercises on a disposable VM.

Compare real and effective user IDs while running a setuid binary:

```bash
id
/usr/bin/passwd --help 2>&1 | head -n 5
```

`passwd --help` does not require a password change, so it is a safe way to invoke the program. To observe the effective ID inside a privileged process, you would need instrumentation such as a debugger or audit rule, which is beyond a safe first exercise.

Audit setuid changes with the audit framework, where available:

```bash
sudo auditctl -w /usr/bin/passwd -p x -k passwd_exec 2>/dev/null
sudo ausearch -k passwd_exec 2>/dev/null | head -n 20
```

The `-w` option adds a watch on the file, `-p x` watches execution, and `-k` assigns a key for searching. The audit framework is covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Audit-Framework. If `auditctl` is not installed or permitted, this command simply fails, which is expected in many containers.

Create a harmless local lab file to see the bit:

```bash
mkdir -p ~/lab-suid
cp /bin/echo ~/lab-suid/lab-echo
chmod u+s ~/lab-suid/lab-echo
ls -l ~/lab-suid/lab-echo
stat -c '%a %A %U %n' ~/lab-suid/lab-echo
```

The copy is owned by you, so the setuid bit would make it run with your identity, which is not a privilege gain. It is a safe way to see the mode and listing characters. Remove it with `rm ~/lab-suid/lab-echo` afterwards. Never copy a privileged binary into a writable location on a real system.

## Advanced Topics

### Saved set-user ID and privilege dropping

A well-written setuid program does not run as root for its entire lifetime. It uses the saved set-user ID to switch between the caller's identity and the owner's identity, enabling a pattern called least privilege. It performs parsing and user interaction as the caller, then raises privileges only for the small operation that needs them. Auditors look for programs that fail to do this.

### File capabilities as a replacement

Linux capabilities split root's power into distinct units such as `CAP_CHOWN` or `CAP_NET_BIND_SERVICE`. A program can be granted one capability instead of full setuid root, which reduces the impact of a flaw. Set capabilities with `setcap` and inspect with `getcap`:

```bash
getcap /usr/bin/ping 2>/dev/null
```

Many distributions have converted tools from setuid to capabilities. See `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Linux-Capabilities.

### nosuid and mount namespaces

The `nosuid` mount option causes the kernel to ignore setuid bits on that filesystem, which is a strong defence for removable media and untrusted shares. Mount namespaces can further limit which files a process can even see. Both are described in [[Mounting]] and [[Root-Directory]].

### Setuid in container images

Base images contain setuid binaries because they inherit a normal distribution layout. Inside a container the effective power of these binaries is limited by the container's capability set, but a privileged container or a bind-mounted host path can change that. Scanning images for setuid files is a recognised hardening practice.

## Common Misconceptions

- "Setuid makes the file readable by everyone." It changes execution identity; read access still follows permission bits.
- "Setuid gives the user root permanently." Privileges apply only to that process and end when it exits.
- "Setuid works on scripts." Linux ignores it for interpreted scripts.
- "Only root-owned files can be setuid." Any file can have the bit, but only the owner's identity is assumed.
- "Removing all setuid bits is always safe." It can break password changes, sudo, and other legitimate functions.

## The passwd Flow in Detail

To appreciate why setuid exists, follow a password change more carefully. The user runs `passwd`, which is owned by root and has the setuid bit. The kernel starts the program with an effective user ID of zero while keeping the real user ID as the caller. The program uses the real ID to determine which account's password is being changed.

```bash
ls -l /usr/bin/passwd
stat -c '%a %U %G %n' /usr/bin/passwd
stat -c '%a %U %G %n' /etc/shadow
id
```

The contrast between the modes is the point. The user cannot write `/etc/shadow` directly, but the setuid helper can. A well-designed helper validates the request, prompts for authentication, computes the new hash, and writes only the specific field it is supposed to change. It drops effective privileges for most of its work and raises them only for the write.

Now imagine the same design done badly. If the helper accepted a filename from the user and wrote to it while running as root, the user could pass `/etc/passwd` or another sensitive path. If it launched a shell without dropping privileges, the user would keep root access. If it trusted an environment variable to choose a library, the user could load their own code. Each of these has appeared in real vulnerabilities over the decades.

```bash
sudo find / -xdev -type f -perm -4000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 | head -n 40
```

The audit command reminds you that `passwd` is one of several expected entries. Others include sudo and possibly helper tools. Anything unexpected deserves triage.

## Triaging a Realistic Audit Finding

Suppose a scan reveals a file at `/usr/local/bin/helper` with mode `4755` and owner root, and no package owns it. Work through the evidence.

```bash
dpkg -S /usr/local/bin/helper 2>&1
stat -c '%a %U %G %y %n' /usr/local/bin/helper
file /usr/local/bin/helper
sudo debsums /usr/local/bin/helper 2>&1
strings /usr/local/bin/helper | head -n 30
```

The first command confirms it is not package-managed. The second shows when it appeared or changed. The third tells you whether it is a compiled binary or a script. The fourth will report that it is not in the package database. The last gives a quick hint about what it does, though strings alone are not proof of malice.

Next check whether it is running and what it connects to:

```bash
ps aux | grep -i helper
sudo lsof /usr/local/bin/helper 2>/dev/null
sudo ss -tp 2>/dev/null | head -n 20
```

If the file is unexplained, the safe response is to preserve a copy as evidence, remove the setuid bit with `sudo chmod u-s /usr/local/bin/helper`, and investigate how it appeared. If a compromise is confirmed, rebuild the host from trusted media rather than assuming a single file was the only change. See [[Filesystem-Security]] for the broader response.

> [!warning]+ Preserve evidence first
>
> Copy the file and record metadata before changing it. Removing the bit or deleting the file destroys evidence and may alert an attacker who still has access.

## Writing a Safer Privileged Helper

The safest setuid program is small and does one thing. A simplified C pattern uses the saved set-user ID to drop privileges before handling user input, then raises them only for the privileged operation.

```c
#include <unistd.h>
#include <stdio.h>

int main(void) {
    uid_t real = getuid();
    if (seteuid(real) != 0) { return 1; }
    /* Handle untrusted input here with caller privileges. */
    if (seteuid(0) != 0) { return 1; }
    /* Perform the single privileged operation here. */
    if (seteuid(real) != 0) { return 1; }
    return 0;
}
```

This is an educational sketch, not production code. It omits error handling, input validation, and secure library use, all of which a real privileged program needs. Never deploy a setuid binary built from a sketch. The point is the shape: minimise the privileged section, validate everything, and restore the caller's identity before exiting.

Modern alternatives are usually better. A Linux capability can grant just the permission needed, such as binding a privileged port, without granting full root. Sudo can authorise a specific command for a specific user. Both reduce the blast radius of a flaw, as discussed in [[SUID]] and in the planned Linux-Capabilities note.

## Setuid in Automated Compliance Checks

Compliance baselines routinely include a check for unexpected setuid files. A simple script can report new entries against a stored list:

```bash
sudo find / -xdev -type f -perm -4000 -printf '%m %u %p\n' 2>/dev/null | sort > /tmp/suid-now.txt
comm -13 /tmp/suid-baseline.txt /tmp/suid-now.txt
```

`comm -13` prints lines present only in the second file, which are the new entries. Store the baseline off-host and update it only through a reviewed change process. Combine this with package verification, because a modified existing binary is as dangerous as a new one.

## SUID and the Saved Set-User ID

The saved set-user ID is what makes controlled privilege use possible. When a setuid root program starts, the kernel sets both the effective and saved set-user IDs to root while the real ID remains the caller. The program can switch its effective ID between the real and saved values using `seteuid`. This lets it perform user-facing work without privileges and then raise them only for the specific operation that requires root.

```bash
grep '^Uid' /proc/self/status
```

The four values are real, effective, saved set-user, and filesystem user ID. A program that never drops privileges is holding root while parsing untrusted input, which increases risk. A program that drops at the right moments reduces the chance that a parsing bug leads to privilege escalation.

Attackers study this too. If a program raises privileges and then calls an external command while still root, the attacker may keep those privileges through that command. This is one reason shell escapes have appeared in setuid tools historically. See [[SUID]] for the attack categories and [[proc-directory]] for the procfs view of process identity.

## Reviewing a Setuid Baseline Entry

A baseline entry is only useful if someone has reviewed it. For each setuid file, record a short justification: what it does, why it needs root, which package owns it, and who reviewed it. Revisit the entry when the package is upgraded.

```bash
dpkg -S /usr/bin/sudo
stat -c '%a %U %G %y %n' /usr/bin/sudo
sudo debsums /usr/bin/sudo 2>/dev/null
```

A file that is no longer part of the package, or whose mode differs from the package default, should be investigated. Some packages ship setuid binaries with modes that differ by distribution, so compare with a known-good installation of the same release rather than a generic value.

## Training and Safe Demonstration

If you teach setuid concepts, use a compiled program you own that prints its real and effective IDs. Because the file is owned by you, the effective ID will be yours and no privilege is gained.

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    printf("real uid=%d effective uid=%d\n", (int)getuid(), (int)geteuid());
    return 0;
}
```

```bash
gcc -o idshow idshow.c
chmod u+s idshow
ls -l idshow
./idshow
```

This demonstrates the mechanism without creating a privilege. Do not copy a system binary into a writable directory to experiment, because that can create a genuine risk if the copy becomes writable by others. Clean up the lab binary after use.

## Summary

The setuid bit makes an executable run with its owner's effective identity, enabling tools such as `/usr/bin/passwd` to modify root-owned data on behalf of ordinary users. The same power makes setuid binaries a prime privilege-escalation target, with shell escape, environment, path, race, and memory-safety attack classes. Auditing with `find -perm -4000`, verifying package ownership, combining with `nosuid` mounts, and replacing setuid with capabilities where possible form the core defence.

## References

- [man page: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: setuid(2)](https://man7.org/linux/man-pages/man2/setuid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — capabilities](https://docs.kernel.org/security/credentials.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE, current. Accessed 2026-11-25.
- [OWASP — Privilege Escalation](https://owasp.org/www-community/attacks/Privilege_Escalation) — OWASP, current. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-25.
