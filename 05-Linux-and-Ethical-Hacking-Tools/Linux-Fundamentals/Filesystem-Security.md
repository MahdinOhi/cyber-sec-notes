---
title: Filesystem Security
aliases:
  - Linux Filesystem Hardening
  - File Security
  - Mount Hardening
tags:
  - linux
  - filesystem
  - security
  - hardening
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Filesystem Security

> [!info]+ Key idea
>
> Filesystem security combines permissions, ownership, ACLs, special-bit audits, mount options, immutable flags, encryption, mandatory access controls, and monitoring into layers of defence. No single control is enough, so the practical skill is applying the right combination to each path.

## Introduction

Everything an attacker needs often lives on the filesystem: credentials, configuration, binaries, logs, and data. Filesystem security is the set of controls that decide who can see and change those things, and how we detect when they try. It pulls together nearly every topic in this section: [[Filesystem-Permissions]], [[Ownership]], [[ACLs]], [[Special-Permissions]], [[Sticky-Bit]], [[SUID]], [[SGID]], [[Umask]], [[File-Attributes]], [[Mounting]], and [[Disk-Usage]].

Thinking in layers is the right approach. Discretionary permissions are the first layer. ACLs add precision. Special bits and umask shape defaults and privilege. Mount options limit what can happen on whole filesystems. Immutable flags protect individual files. Encryption protects data at rest. Mandatory access controls such as SELinux and AppArmor add system-wide policy. Auditing and file-integrity monitoring provide detection. Each layer covers weaknesses in the others.

This note provides the integrated view and a practical audit workflow. It is written for a learner who has read the individual notes, so it connects them rather than repeating their full theory. Assume Ubuntu 24.04 or Kali 2025.x unless noted, and practise only in an authorised lab.

> [!warning]+ Authorized environments only
>
> All auditing and hardening examples belong on systems you own or are explicitly authorised to assess: personal virtual machines, private lab ranges such as 192.168.56.0/24, intentionally vulnerable applications, or prepared images. Never scan or modify third-party systems, never use real credentials, and always pair a hardening step with a verification step.

## The Layered Model

The diagram shows how the controls stack. A request to access a file passes through several checks before it reaches the inode and data blocks.

```mermaid
flowchart TD
    REQ["Process requests file access"] --> MOUNT["Mount options: ro noexec nosuid nodev"]
    MOUNT --> PERM["Discretionary permissions and ownership"]
    PERM --> ACL["Access control list if present"]
    ACL --> MAC["Mandatory access control: SELinux or AppArmor"]
    MAC --> ATTR["File attributes: immutable or append only"]
    ATTR --> VFS["VFS resolves inode and data blocks"]
    VFS --> AUDIT["Audit and integrity monitoring record the result"]
```

Reading top to bottom: mount options apply to the whole filesystem, ownership and permissions decide the basic class, an ACL can refine that decision, a mandatory access control can still deny it, file attributes can block modification, and the VFS performs the operation. Auditing observes the outcome. This layering is why troubleshooting requires checking more than one place.

## Layer One: Permissions and Ownership

The foundation is the mode stored in each inode, described in [[Filesystem-Permissions]] and [[Ownership]]. Practical rules include:

- Use the least privilege that works. Prefer `600` for private files, `640` for group-readable data, and `755` for directories that others must traverse.
- Avoid world-writable files. They can be modified by any user, which is dangerous if a privileged process later reads or executes them.
- Give shared directories the sticky bit if everyone can write there, as described in [[Sticky-Bit]]. `/tmp` should be `1777`, never `777`.
- Set correct ownership. Service data should be owned by the service account, not by root or a personal account, as discussed in [[home-directory]] and [[var-directory]].

Quick checks:

```bash
stat -c '%a %A %U %G %n' /etc/shadow /tmp /var/log
find /home -xdev -type f -perm -o=w -printf '%m %p\n' 2>/dev/null
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head
```

## Layer Two: ACLs and Defaults

ACLs, described in [[ACLs]], grant named users and groups access without widening group membership. Use them when a single exception is needed, but remember that they hide access from a plain `ls -l`.

- Check for the plus sign in listings and follow up with `getfacl`.
- Use default ACLs on shared directories to give new files consistent access.
- Verify after `chmod`, because changing group bits changes the ACL mask.

```bash
getfacl /srv/project 2>/dev/null
find /srv -xdev -printf '%m %p\n' 2>/dev/null | grep '+' | head
```

## Layer Three: Special Bits and Umask

Setuid and setgid binaries run with elevated identities, as described in [[SUID]] and [[SGID]], and are a prime audit target. A umask that is too loose causes generated secrets to be world-readable, as described in [[Umask]].

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
sudo find / -xdev -type f -perm -4000 -perm /022 -printf '%m %p\n' 2>/dev/null
grep -R 'umask' /etc/profile /etc/profile.d /etc/login.defs 2>/dev/null
```

Any setuid file writable by group or other is urgent. Any generated credential file with mode `644` or broader should be tightened and the secret rotated if exposure is plausible.

## Layer Four: Mount Options

Mount options, described in [[Mounting]], apply policy to entire filesystems. The key security options are:

- `ro` for filesystems that should never be written.
- `noexec` to block executing binaries from writable or untrusted mounts.
- `nosuid` to ignore setuid and setgid bits on a mount.
- `nodev` to prevent use of device nodes on a mount.
- `noatime` or `relatime` to reduce writes where appropriate.

Apply them in `/etc/fstab` and verify at runtime:

```bash
findmnt -no TARGET,FSTYPE,OPTIONS
findmnt -no OPTIONS -T /tmp
cat /etc/fstab
```

A hardened entry for a shared data mount might read:

```ini
UUID=1234-ABCD  /mnt/shared  ext4  defaults,nosuid,nodev,noexec  0  2
```

Remember that `noexec` is not a complete defence, because an interpreter stored elsewhere can still run a script from that mount. Combine it with other controls.

## Layer Five: Attributes, Encryption, and MAC

File attributes, described in [[File-Attributes]], protect individual files:

```bash
lsattr /var/log/secure 2>/dev/null
sudo chattr +a /var/log/protected.log
```

An append-only log can only be extended, which improves forensic value. An immutable critical file cannot be changed even by root until the flag is removed. Both must be documented because they interfere with upgrades and rotation.

Encryption at rest protects data if a device is lost. Linux Unified Key Setup, known as LUKS, is the standard full-disk or partition encryption mechanism, covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on LUKS. Encryption does not protect a running system from an attacker who has already gained user privileges.

Mandatory access control adds policy that even root must obey. SELinux and AppArmor are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`. Check which is active:

```bash
sudo aa-status 2>/dev/null
getenforce 2>/dev/null
ls -Z /etc/passwd 2>/dev/null
```

When a permission seems correct but access is still denied, check these layers before changing modes.

## Layer Six: Detection and Integrity

Prevention fails eventually, so detection matters. The main tools are:

- File-integrity monitoring with AIDE or similar, which records checksums and modes and reports changes.
- The Linux audit framework, which records system calls such as `chmod`, `chown`, `setuid`, and file writes.
- Centralised logging, so local log deletion does not destroy evidence, as discussed in [[var-directory]].
- Regular baselines of setuid files, world-writable directories, ACLs, and attributes.

Set up a simple audit watch in a lab:

```bash
sudo auditctl -w /etc/passwd -p wa -k identity_change 2>/dev/null
sudo ausearch -k identity_change 2>/dev/null | head -n 20
```

The audit framework is covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Audit-Framework. If audit tools are unavailable, use file-integrity monitoring and configuration management instead.

## A Practical Audit Workflow

The following sequence gives a broad picture of filesystem security on a system you are authorised to assess. All commands are read-only.

1. Map the filesystems:

   ```bash
   df -hT
   findmnt
   ```

2. Check mount options on writable or untrusted areas:

   ```bash
   findmnt -no TARGET,OPTIONS -T /tmp
   findmnt -no TARGET,OPTIONS -T /home
   ```

3. Check permissions and ownership on sensitive paths:

   ```bash
   stat -c '%a %A %U %G %n' /etc/shadow /etc/sudoers /root /tmp /var/log
   ```

4. Find world-writable and sticky problems:

   ```bash
   sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head -n 30
   ```

5. Audit special bits:

   ```bash
   sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
   ```

6. Check ACLs on sensitive files:

   ```bash
   getfacl /etc/shadow /etc/sudoers 2>/dev/null
   ```

7. Check attributes:

   ```bash
   lsattr /etc/passwd /var/log 2>/dev/null | head -n 20
   ```

8. Check disk and inode headroom, as described in [[Disk-Usage]]:

   ```bash
   df -h
   df -i
   ```

9. Review services that write to disk and their accounts:

   ```bash
   systemctl list-units --type=service --state=running --no-pager 2>/dev/null | head -n 20
   ```

10. Compare against a known-good baseline or package verification:

    ```bash
    sudo debsums -c 2>/dev/null
    sudo rpm -Va 2>/dev/null
    ```

Interpret findings in context. Some world-writable directories and setuid binaries are legitimate; the question is whether each one is expected and whether its permissions are as tight as they should be.

> [!warning]+ Interpret, do not auto-remediate
>
> Automatically removing every setuid bit or tightening every mode can break password changes, sudo, services, and package management. Investigate each finding, change one thing at a time, and verify after each change.

## Security Analysis

Filesystem attacks map to the layers above.

- Privilege escalation through setuid or setgid flaws, described in [[SUID]] and [[SGID]].
- Symlink and race attacks in writable directories, described in [[Symbolic-Links]] and [[tmp-directory]].
- Persistence through startup files and home directories, described in [[home-directory]].
- Log deletion and tampering, described in [[var-directory]].
- Permission modification by attackers, tracked by MITRE ATT&CK technique T1222.
- Disk or inode exhaustion to cause denial of service, described in [[Disk-Usage]].
- Credential theft from world-readable key files, described in [[etc-directory]] and [[home-directory]].

For each technique, detection and remediation should be planned. Examples include integrity monitoring for permission changes, alerting on new setuid files, centralised logs for tamper resistance, quotas for fill-up attacks, and secret rotation after exposure.

## Advanced Topics

### Immutable infrastructure and verified roots

Some systems make the root filesystem read-only and rebuild images rather than patching in place. Others verify filesystem integrity at boot with measured boot and dm-verity. These approaches remove whole classes of persistence, at the cost of a more complex update process. They connect to [[Root-Directory]] and Secure-Boot-Linux notes in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

### Containers and filesystem boundaries

Containers use mount namespaces and overlay filesystems, as described in [[Mounting]] and [[Filesystem-Types]]. A container's view of permissions and ownership can differ from the host's, especially with user namespaces that map container root to an unprivileged host user. Bind-mounted host directories are a common way that container isolation is weakened, so review them as part of filesystem security.

### File-integrity monitoring design

An effective integrity system records modes, owners, hashes, and extended attributes for critical paths, stores its database off-host, and alerts on unexpected changes. It must handle legitimate changes from package updates through a controlled baseline update. Without that process, teams either ignore alerts or disable monitoring.

### Regulatory context

Standards such as NIST SP 800-53 and CIS Benchmarks include filesystem permissions, audit, and configuration requirements. Mapping technical controls to these frameworks helps document compliance. Cross-domain links to `12-Security-Standards-and-Frameworks/` support that work.

## Common Misconceptions

- "Permissions alone secure a system." Mount options, ACLs, MAC, attributes, and monitoring all matter.
- "`chmod 777` is an acceptable quick fix." It removes protection and should be replaced with a precise change.
- "Mounting read-only is unnecessary on servers." It can block persistence and accidental changes, but needs planning for writable state.
- "Encryption solves filesystem security." It protects data at rest, not against a logged-in attacker.
- "A clean scan means no problem." Rootkits and kernel-level attacks can hide from user-space tools.

## Building a Baseline

A baseline is a recorded picture of a healthy system. For filesystem security it should include modes, owners, ACLs, special bits, and attributes for critical paths. Without a baseline, an audit produces a list of facts but no way to tell which facts are new.

```bash
sudo find / -xdev -printf '%m %u %g %y %p\n' 2>/dev/null | sort -k5 > ~/fs-baseline.txt
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 > ~/special-baseline.txt
getfacl -R -p /etc /srv 2>/dev/null > ~/acl-baseline.txt
```

These commands are read-only. Store the results off-host and protect them, because an attacker with root can edit local baselines. Update the baseline through a reviewed process after legitimate changes, such as package upgrades, and record why each update happened.

Compare regularly:

```bash
sudo find / -xdev -printf '%m %u %g %y %p\n' 2>/dev/null | sort -k5 > ~/fs-now.txt
diff ~/fs-baseline.txt ~/fs-now.txt | head -n 60
```

A diff that shows a mode widening or a new setuid file is more interesting than one that shows a file changing size, which may be routine. Prioritise changes to binaries, configuration, and credential files.

## Worked Example: Responding to a Permission Change

Suppose monitoring reports that `/etc/passwd` has become world-writable. The response should be deliberate.

```bash
stat -c '%a %A %U %G %y %n' /etc/passwd
getfacl -p /etc/passwd
lsattr /etc/passwd
findmnt -no TARGET,OPTIONS -T /etc/passwd
sudo debsums /etc/passwd 2>&1
journalctl --since '1 hour ago' --no-pager | grep -i passwd | head -n 20
```

The first command confirms the mode and change time. The second checks for an ACL that might explain apparent access. The third rules out attributes. The fourth shows mount options, because a read-only mount would prevent the change. The fifth verifies the file against its package. The last looks for related log entries.

If the change was not authorised, the immediate containment step is to restore the correct mode:

```bash
sudo chmod 644 /etc/passwd
stat -c '%a %A %n' /etc/passwd
```

Then investigate how it happened. Check shell history for administrative accounts, audit logs for `chmod` calls, and other files changed at the same time. A single permission change is often accompanied by account modification, as described in [[etc-directory]]. If compromise is confirmed, rotate credentials and rebuild the host from trusted media.

> [!warning]+ Containment before investigation
>
> Restoring a dangerous permission is appropriate containment, but preserve logs and file metadata first. Changing modes and deleting files destroys evidence needed to understand the incident.

## Hardening Checklist by Directory

Different parts of the tree need different treatment. This checklist turns the layered model into specific actions.

For `/etc`, verify that shadow and sudoers are not writable by ordinary users, check drop-in directories for unexpected files, and track changes with version control or integrity monitoring. See [[etc-directory]].

For `/home`, verify that home directories are not group- or world-writable, check SSH key permissions, and review startup files for unexpected commands. See [[home-directory]].

For `/tmp` and `/var/tmp`, confirm mode `1777` with the sticky bit present, apply `noexec,nosuid,nodev` where feasible, and enable kernel symlink protection. See [[tmp-directory]] and [[Sticky-Bit]].

For `/var/log`, ensure logs are not world-writable, enable append-only attributes where rotation supports them, and forward logs off-host. See [[var-directory]] and [[File-Attributes]].

For `/usr` and `/bin`, verify package integrity, ensure binaries are not writable by group or other users, and check for unexpected setuid files. See [[usr-directory]] and [[SUID]].

For `/dev`, confirm that memory and port devices are not readable by ordinary users and review udev rules. See [[dev-directory]].

For `/proc` and `/sys`, apply `hidepid` where appropriate, review writable sysctls, and mask sensitive paths in containers. See [[proc-directory]] and [[sys-directory]].

## Automating Checks

A small script can collect the most important checks into one report. The following is an educational starting point, not a production tool.

```bash
#!/bin/bash
set -u

echo "world-writable dirs without sticky:"
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head -n 20

echo "setuid and setgid files:"
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | head -n 40

echo "sensitive file modes:"
stat -c '%a %U %G %n' /etc/passwd /etc/shadow /etc/sudoers /tmp 2>/dev/null

echo "filesystem capacity:"
df -hT | head -n 15
df -i | head -n 15
```

Run it in a lab, store the output, and compare with previous runs. Add checks for ACLs and attributes on the critical paths you care about. A script like this is useful for learning because it forces you to interpret each result, but a production environment deserves a maintained configuration-management or compliance tool.

> [!important]+ Interpretation is the real skill
>
> Automated checks produce findings, not conclusions. A world-writable directory may be intentional; a setuid binary may be a trusted package component. The value comes from knowing what is expected and investigating deviations.

## Worked Example: Reviewing a New Machine

When you first assess a machine, a short sequence builds a picture before you change anything. All commands are read-only.

```bash
findmnt -no TARGET,FSTYPE,OPTIONS
stat -c '%a %A %U %G %n' / /etc /etc/shadow /tmp /home /var/log /usr/bin
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 | head -n 40
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head -n 30
df -hT
df -i
```

From the first command you learn which filesystems exist and whether restrictive options are applied. The second shows modes on sensitive paths. The third lists privileged binaries. The fourth finds shared directories without sticky protection. The last two reveal capacity and inode headroom.

Record the output and compare with expectations for the machine's role. A web server and a desktop have different legitimate special-bit files, so context matters. Then check ACLs and attributes on critical paths:

```bash
getfacl -p /etc/shadow /etc/sudoers 2>/dev/null
lsattr /etc/passwd /etc/shadow 2>/dev/null
```

An unexpected ACL on a credential file is a high-priority finding, as is a missing immutable flag if your standard requires one.

## Bridging Technical Findings to Standards

Filesystem controls map to recognised frameworks. NIST SP 800-53 includes access control, audit, and configuration management families that correspond to permissions, logging, and baselines. CIS Benchmarks include specific checks for world-writable directories, setuid files, and mount options. Mapping findings to these controls helps communicate technical work to auditors and managers.

```text
Finding: /tmp mounted without noexec,nosuid,nodev
Control: least privilege and execution restriction
Framework: CIS Linux benchmark mount settings
Action: add options in /etc/fstab, verify with findmnt
```

Keep the mapping simple and factual. Do not claim compliance from a single technical check; compliance requires policy, process, and evidence. The technical note is one input to that larger effort, and cross-domain links to `12-Security-Standards-and-Frameworks/` support the wider work.

## Limitations of Local Checks

Local filesystem checks have limits. A kernel-level rootkit can hide files from user-space tools. A compromised package repository can deliver a malicious binary with a valid signature. A writable baseline can be edited by an attacker. These limits are why defence in depth matters: combine local checks with centralised logs, remote attestation, immutable images, and network monitoring where the environment justifies it.

When a machine is suspected of compromise, treat local findings as leads rather than proof. Preserve evidence, compare with an external baseline, and rebuild from trusted media when confidence is low. Layered filesystem security reduces risk, but it does not make a compromised host trustworthy again without a clean rebuild.

## Bringing the Layers Together

A final scenario shows how the layers interact in practice. Suppose a web application writes uploads into a directory under `/var/www`. The directory should be owned by the service account, mode `750` or similar, with no execute or write for others. If the application needs to execute helper programs, those helpers should be package-managed binaries in `/usr/bin`, not files in the upload directory. The upload mount should carry `noexec,nosuid,nodev` so that a malicious upload cannot be run directly or gain privileges.

```bash
stat -c '%a %U %G %n' /var/www/uploads 2>/dev/null
findmnt -no OPTIONS -T /var/www/uploads
sudo find /var/www -type f -perm -o=w -printf '%m %p\n' 2>/dev/null | head -n 20
```

If the directory is world-writable, any local user can place files there. If the mount lacks `noexec`, an uploaded binary may be run. If a setuid binary is placed there and the mount lacks `nosuid`, it may grant privileges. Each control covers a different step, which is why the layered model matters. Add append-only attributes to logs and central forwarding for detection, and keep a baseline of modes so that a change is noticed.

## Keeping Knowledge Current

Filesystem security changes slowly, but details matter. Mount option behaviour, kernel sysctls, filesystem feature support, and distribution defaults all vary by version. Before applying a control on a new release, verify it with the commands in this note and consult the official documentation referenced at the end. Treat a checklist as a starting point for investigation, not a substitute for understanding why each check exists.

The goal of this note was to connect the individual filesystem topics into a single mental model. If you can explain which layer denied an operation, which control prevents a given attack, and how to verify that a change took effect, you have the core skill that filesystem security requires.

## Summary

Filesystem security is a layered discipline. Permissions and ownership form the base; ACLs add precision; special bits and umask shape privilege and defaults; mount options constrain whole filesystems; attributes protect individual files; encryption and mandatory access control add stronger guarantees; and auditing and integrity monitoring provide detection. The practical workflow is to map the filesystem, audit each layer with the commands in this note, interpret findings in context, and verify every change.

## References

- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: chattr(1)](https://man7.org/linux/man-pages/man1/chattr.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — credentials](https://docs.kernel.org/security/credentials.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST, 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-25.
- [MITRE ATT&CK — File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/) — MITRE, current. Accessed 2026-11-25.
