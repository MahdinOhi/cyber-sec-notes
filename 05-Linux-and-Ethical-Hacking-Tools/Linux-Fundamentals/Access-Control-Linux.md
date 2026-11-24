---
title: Access Control on Linux
aliases:
  - Linux Access Control
  - DAC and MAC
tags:
  - linux
  - security
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control on Linux

> [!info]+ Key idea
>
> Linux access control is layered. Discretionary checks based on UIDs, GIDs, and permission bits decide most file access, while access control lists add finer rules and mandatory systems such as SELinux and AppArmor enforce policy that even root cannot override.

## Introduction and purpose

Access control is the set of rules that decides who may use a resource and what they may do with it. On Linux, access control is not one mechanism but a stack of mechanisms applied in sequence. A process requesting to read a file is checked against ownership and mode bits, possibly against an access control list, and, where enabled, against a mandatory access control policy. All layers must permit the action for it to succeed.

Understanding the layers matters because a mistake in one is not compensated by another. A world-writable directory can still be protected by SELinux, but relying on SELinux to compensate for bad permissions is fragile. Conversely, a perfectly configured mode bit cannot save a system if a mandatory policy denies legitimate access and administrators respond by disabling the policy entirely. Good Linux security comes from getting each layer right.

This note provides the connecting view across topics covered individually in [[Users]], [[Groups]], [[UID]], [[GID]], [[Filesystem-Permissions]], [[ACLs]], [[Special-Permissions]], [[SELinux]], [[AppArmor]], and [[Linux-Capabilities]]. It also frames [[Privilege-Escalation-Misconfigurations]] by explaining what a misconfiguration is bypassing.

## Authentication versus authorization revisited

Access control is often discussed alongside authentication, and the two must be kept distinct. Authentication answers "who are you?" It happens through passwords, keys, or other credentials, typically via PAM and sshd, as described in [[PAM]] and [[SSH-Authentication-Linux]]. Authorization answers "may you do this?" It happens through the access-control mechanisms discussed here.

A user can authenticate successfully and still be denied access to a file, because authentication and authorization are separate decisions. Conversely, a process may be authorized to read a file without any authentication happening at that moment, because authorization is based on the credentials the process already carries. A daemon that starts as root and reads a protected file performs no interactive authentication, but its UID authorizes the access. Keeping these concepts separate prevents the common error of treating a login control as a general access control.

## The layers of Linux access control

The main layers, in the order a typical file access encounters them, are:

1. Discretionary access control (DAC). The kernel compares the process's effective UID and group list with the file's owner, group, and mode bits. This is the familiar owner, group, and others model described in [[Filesystem-Permissions]].
2. Access control lists (ACLs). If present, named user and group entries and a mask refine the DAC decision. See [[ACLs]].
3. Capabilities. Privileged operations are gated by capabilities such as CAP_DAC_OVERRIDE, which lets root bypass DAC checks. See [[Linux-Capabilities]].
4. Mandatory access control (MAC). SELinux or AppArmor applies a policy that is not under the control of ordinary users. It can deny an access that DAC would allow and can restrict root.
5. Additional kernel mechanisms. Seccomp restricts available system calls, namespaces isolate views of the system, and control groups limit resources. These do not decide file access directly but constrain what a process can do after access is granted.

A useful mental model is that DAC answers "does the owner allow this?", ACLs answer "is there a specific rule for this user or group?", capabilities answer "does the process hold the needed privilege?", and MAC answers "does security policy permit this regardless of ownership?"

## Discretionary access control in detail

DAC is the default and oldest layer. Every file has an owner UID, an owning GID, and a set of permission bits for owner, group, and others. For a regular file, read permits viewing contents, write permits modification, and execute permits running it. For a directory, read permits listing names, write permits creating and removing entries, and execute permits traversing it to access known names. The directory execute distinction is a frequent source of confusion and is covered in [[Filesystem-Permissions]].

When a process requests access, the kernel picks the class that matches: owner if the effective UID equals the file UID, otherwise group if any of the process's GIDs matches the file GID, otherwise others. It then checks the corresponding bits. Importantly, only one class is used; the kernel does not combine owner and group permissions. If a user owns a file with mode 0750 but is also in a group with more rights, the owner bits apply and the group bits are ignored.

Special bits modify this model. The setuid and setgid bits on executables change the effective UID and GID of the process running them, which is how privileged utilities work. The sticky bit on a directory prevents users from deleting files they do not own, which is why `/tmp` uses it. These mechanisms are described in [[SUID]], [[SGID]], and [[Sticky-Bit]].

The umask removes permission bits from newly created files and directories, shaping the default DAC state. See [[Umask]].

## Practical: inspecting and reasoning about access

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Inspect effective DAC settings:

```bash
stat -c '%A %a %U %G %n' /srv/project/report.txt
```

Illustrative output:

```text
-rw-r----- 640 alice developers /srv/project/report.txt
```

This tells you that alice owns the file, the group is developers, the owner can read and write, the group can read, and others have no access.

See numeric IDs when names may be misleading:

```bash
stat -c '%u %g %n' /srv/project/report.txt
```

Check for ACLs, which `ls -l` only hints at with a plus sign:

```bash
getfacl /srv/project/report.txt
```

Illustrative output:

```text
# file: srv/project/report.txt
# owner: alice
# group: developers
user::rw-
group::r--
mask::r--
other::---
```

If a named user or group entry appears, an ACL is adding access beyond the mode bits. The mask limits the maximum permission granted by named entries and the owning group.

Check security context when SELinux is active:

```bash
getenforce
ls -Z /srv/project/report.txt
```

Illustrative output:

```text
Enforcing
unconfined_u:object_r:httpd_sys_content_t:s0 /srv/project/report.txt
```

A process can pass DAC checks and still be denied because its domain is not allowed to access the file's type. This is why "chmod 777" often fails to fix access problems on SELinux systems.

Check AppArmor status:

```bash
sudo aa-status
```

This lists loaded profiles and the processes they confine. On Ubuntu, AppArmor is enabled by default and confines services such as cups and mysqld.

Inspect capabilities on a file and a process:

```bash
getcap /usr/bin/ping
getpcaps $$
```

Illustrative output might show `cap_net_raw+ep` on ping, which allows it to send raw ICMP packets without being setuid root.

To see all effective access-control settings for a process, `/proc/<pid>/status` contains fields such as `Uid`, `Gid`, `CapEff`, and `Seccomp`. View your own:

```bash
grep -E '^(Uid|Gid|CapEff|Seccomp|NoNewPrivs)' /proc/self/status
```

This gives a compact snapshot of the identity and restrictions the kernel sees.

## Authorization failures and how to diagnose them

When access is denied, a methodical approach identifies which layer is responsible.

First, check DAC with `stat` and confirm the process's UID and GIDs with `id`. A surprising UID often means the process is running under a different account than expected, for example a service running as `www-data` rather than root.

Second, check for ACLs with `getfacl`. A restrictive mask can deny access even when the group bits look permissive.

Third, check mandatory access control. On SELinux systems, denied operations are recorded in the audit log. The command:

```bash
sudo ausearch -m AVC -ts recent
```

shows recent access vector cache denials. On AppArmor systems, check `dmesg` or `/var/log/syslog` for " apparmor=DENIED" entries. These logs give the exact process, profile, and target involved.

Fourth, check capabilities and seccomp. A process may lack the capability needed for a privileged operation, such as changing the system time, even if its UID is not zero. Seccomp can block a system call entirely, producing a permission-like failure.

This layered diagnosis is important because the intuitive fix, changing permissions, may be ineffective or harmful. Widening DAC to work around an SELinux denial weakens security without solving the real problem. The correct response is to adjust the SELinux policy or context, or to fix the process that is behaving unexpectedly.

## Security analysis

Access-control weaknesses are the root cause of many vulnerabilities:

- Overly permissive DAC, such as world-writable directories without the sticky bit, lets users modify each other's files.
- Unexpected setuid or setgid binaries grant privileges to any user who can run them.
- Broad ACLs can grant access that is invisible in a normal `ls -l` listing.
- Disabled or permissive MAC removes a layer that could contain a compromised privileged process.
- Excess capabilities on binaries or containers expand what a compromise can do.
- Shared accounts defeat the attribution that makes access decisions auditable.

Detection commands:

```bash
sudo find / -xdev -perm /4000 -print 2>/dev/null
sudo find / -xdev -perm /2000 -print 2>/dev/null
sudo find / -xdev -perm -0002 ! -perm -1000 -print 2>/dev/null
getenforce
sudo aa-status
```

The first two list setuid and setgid files, which should match an expected inventory. The third finds world-writable files that lack the sticky bit, a classic misconfiguration. The last two report MAC status. Comparing these outputs against a known-good baseline makes changes visible. [[Privilege-Escalation-Misconfigurations]] relies on these checks to find exploitable conditions.

Remediation is layer-specific. Fix DAC with `chmod` and `chown`, remove unnecessary ACLs with `setfacl -x`, clear unneeded special bits with `chmod u-s` or `g-s`, correct SELinux contexts with `restorecon`, adjust policy with `audit2allow` only after understanding the denial, and reduce capabilities with `setcap` or systemd settings. Each remediation should be verified by repeating the access test.

## Advanced: mandatory access control models

SELinux and AppArmor implement different approaches to mandatory access control. SELinux uses typed enforcement: every process has a domain, every object has a type, and policy rules specify which domains may perform which operations on which types. It is fine-grained and can confine nearly every process on the system, but it is complex to administer. See [[SELinux]].

AppArmor uses path-based profiles. A profile attached to an executable, usually by name, declares which files that program may read or write and which capabilities it may use. It is simpler to understand and is the default on Ubuntu and Debian. See [[AppArmor]].

Both systems can restrict root. A root process running in a confined domain may be denied actions that its UID would normally permit. This is defence in depth: even if an attacker obtains UID 0 through a setuid flaw, MAC can prevent them from reading sensitive files, loading kernel modules, or writing to system directories. This containment is one of the strongest reasons to keep MAC enabled in enforcing mode.

Other kernel mechanisms complement MAC. Seccomp filters restrict which system calls a process may make, which is widely used in browsers and containers. Namespaces isolate process views of users, filesystems, network, and other resources. Control groups limit resource consumption. Together these form the foundation of container isolation and modern sandboxing, documented in [[Seccomp]], [[Linux-Namespaces]], and [[Control-Groups]].

A practical advanced task is to write a minimal AppArmor profile for a lab script or use `audit2allow` to understand an SELinux denial. This forces a concrete understanding of how policy is expressed and why least privilege matters. Such exercises belong in an authorized lab, since a broken policy can deny legitimate access.

## Access control in containers

Containers rely heavily on the layers described here. A container process usually runs as root inside its own user namespace, which maps to an unprivileged UID on the host. It has its own filesystem view, its own mount namespace, and often a seccomp filter that blocks dangerous system calls. DAC applies inside the container exactly as on a host, but ownership numbers may be shifted by the mapping, which is why bind-mounted host directories sometimes appear owned by unexpected users.

Capabilities are the other key piece. Container runtimes drop most capabilities by default, retaining only those needed for common operations. A container that needs to bind to a low port might be given CAP_NET_BIND_SERVICE rather than full root. When a container is run with `--privileged`, most of these protections are removed, and a process that escapes the container has near-root access to the host. This is why privileged containers should be rare and carefully justified.

Mandatory access control still applies on the host. A confined container process that escapes may find itself blocked by SELinux or AppArmor, which is an important defence-in-depth property. The interaction among namespaces, capabilities, seccomp, and MAC is documented in [[Linux-Namespaces]], [[Seccomp]], and [[Linux-Capabilities]].

## Common access-denial scenarios

Several recurring scenarios illustrate the layered model. A web server process cannot write to a directory it owns: check DAC first, then ACLs, then AppArmor or SELinux denials, because a confined service may be denied writes even to its own files. A user can list a directory but cannot open a file: check the directory and file execute and read bits separately, since traversal and reading are distinct. A script works interactively but fails under cron: check the environment, because cron provides a minimal PATH and no login shell, which affects which programs and credentials are available.

A command works as a normal user but fails under sudo: check sudoers `secure_path` and environment reset, because the elevated context may not see the same directories or variables. A process cannot bind to port 80: check capabilities, since low ports require CAP_NET_BIND_SERVICE unless the system permits unprivileged binds. Each scenario is resolved by identifying which layer is actually denying the action instead of guessing.

## Common mistakes and misconceptions

Treating chmod as the universal fix for access problems is wrong; ACLs, capabilities, and MAC may be the real cause.

Assuming root can always access everything is wrong; MAC and read-only mounts can deny root.

Ignoring ACLs because `ls -l` shows normal permissions misses named entries and masks.

Disabling SELinux or AppArmor to fix a denial removes a security layer; correct the context or policy instead.

Confusing authentication with authorization leads to misplaced controls, such as strengthening passwords to fix a file-permission problem.

## Summary

Linux access control is a stack: discretionary ownership and mode bits, optional ACLs, capabilities for privileged operations, mandatory policies that can even restrict root, and additional kernel restrictions. Diagnosing a denial means checking each layer in order rather than assuming permissions are the cause. Getting the layers right, and auditing them against a baseline, is central to Linux security.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [SELinux documentation — Fedora Project](https://docs.fedoraproject.org/en-US/fedora/latest/security/selinux/) — Fedora Project, current. Accessed 2026-11-25.
- [AppArmor documentation](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation) — AppArmor project, current. Accessed 2026-11-25.
- [NIST SP 800-53 — Access Control family](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST, current. Accessed 2026-11-25.
