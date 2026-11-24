---
title: sbin Directory
aliases:
  - /sbin
  - System Binaries Directory
  - Superuser Binaries
tags:
  - linux
  - filesystem
  - fhs
  - administration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# sbin Directory

> [!info]+ Key idea
>
> `/sbin` holds essential system administration commands, the tools used to manage disks, networks, services, and the boot process. On modern distributions it is usually a symbolic link to `/usr/sbin`, and understanding its place in PATH explains why ordinary users often cannot run these tools directly.

## Introduction

If `/bin` contains the commands everyone needs, `/sbin` contains the commands the administrator needs. The Filesystem Hierarchy Standard describes `/sbin` as holding utilities for system administration, typically used by the root user or by other privileged accounts. Classic examples include `fsck` for checking filesystems, `mount` for attaching them, `ifconfig` and `ip` for network configuration, `shutdown` and `reboot` for controlling the machine, and `init` for starting the system.

The distinction is about intent rather than a technical barrier. Most binaries in `/sbin` are ordinary executable programs that run perfectly well as an unprivileged user; they simply fail when they try to perform an operation that requires root privileges. Some are genuinely restricted by their own logic or by permission modes. The directory's separation mostly helps keep the ordinary user's command namespace clean.

On current systems `/sbin` is a symbolic link to `/usr/sbin`, as described in [[usr-directory]]. Check yours with:

```bash
ls -ld /sbin
readlink -f /sbin
ls /sbin | head -n 20
```

## What Belongs in /sbin

The FHS requires a set of commands in `/sbin` including `shutdown`, `reboot`, `fsck`, `mount`, and a few others that are essential to system maintenance. Distributions add many more. The categories are:

- Filesystem tools: `fsck`, `mount`, `umount`, `swapon`, `mkswap`, `tune2fs`.
- Network tools: `ip`, `ifconfig` on older systems, `iptables` or `nft`, `route`.
- System control: `init`, `shutdown`, `reboot`, `halt`, `poweroff`.
- Service and user management: historically `service`, `chkconfig`, and some user administration tools.
- Boot and recovery: `fsck` variants such as `fsck.ext4`, and low-level utilities.

Inspect a few of these:

```bash
ls -l /sbin/mount /sbin/fsck /sbin/init 2>/dev/null
file /sbin/init
```

On systemd systems `/sbin/init` is a symbolic link to `systemd`, which is the first userspace process after the kernel finishes booting. The boot sequence is covered in the planned Linux-Boot-Process and systemd notes in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`.

> [!note]+ Some tools moved
>
> Over time, tools such as `ip` have moved to `/usr/sbin` or even `/usr/bin` as the distinction blurred. If a classic `/sbin` command is missing, search with `find /usr/bin /usr/sbin -name 'toolname'` and check your distribution's documentation.

## PATH and Why Users Cannot Run These Commands

The shell's `PATH` variable determines which directories are searched for commands. On many distributions, ordinary users have a `PATH` that includes `/usr/bin` and `/bin` but not `/usr/sbin` or `/sbin`. The root user's `PATH` usually does include them. Check both:

```bash
echo "$PATH"
sudo echo "$PATH"
sudo -i bash -c 'echo "$PATH"'
```

The result explains a common surprise: typing `ifconfig` or `mount` as an ordinary user may produce "command not found" even though the program exists and is executable. The file is present but not in that user's search path. An administrator can still run it with an absolute path such as `/usr/sbin/mount`, but the operation it attempts will usually fail without privileges.

Inspect the relevant modes:

```bash
stat -c '%a %U %G %n' /usr/sbin/mount /usr/sbin/fsck 2>/dev/null
```

Most are mode `755` and owned by root. They are not magic; they rely on the kernel's permission checks when they try to open devices or modify system state. See [[Filesystem-Permissions]] and [[Ownership]] for how those checks work.

Call one safely to observe the failure:

```bash
/usr/sbin/mount 2>&1 | head -n 5
```

As an ordinary user, `mount` without arguments prints the mount table on many systems, which is allowed. Attempting an actual mount without privileges produces a permission error. See [[Mounting]] for the full command.

## Privileged Tools and setuid

A small number of administrative tools carry the setuid bit, meaning they run with the privileges of their owner, usually root, even when launched by an ordinary user. The classic example is `/usr/bin/passwd`, covered in [[SUID]]. Some `/sbin` tools have used setuid historically, but modern systems prefer granular capabilities instead because setuid binaries have a large attack surface.

Inspect setuid and setgid files in the administrative directories:

```bash
find /usr/sbin /sbin -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null
```

The `-perm -4000` test matches files with the setuid bit and `-perm -2000` matches setgid. The result is often empty on a hardened system, which is the desired state. The audit technique is explained fully in [[SUID]] and [[SGID]].

> [!warning]+ Do not add setuid to administrative tools
>
> Making a management binary setuid to make life easier is a serious security mistake. Any flaw in that program becomes root-level code execution. Use sudo with a narrow rule instead, or a Linux capability where one exists. Sudo configuration is covered in the planned Sudo and sudoers-File notes.

## Practical: Working with /sbin

The following commands are read-only unless noted.

List administrative commands and count them:

```bash
ls /usr/sbin | wc -l
```

Find a specific tool:

```bash
command -v ip
ls -l /usr/sbin/ip 2>/dev/null
```

Show your effective identity and whether a tool can run:

```bash
id
sudo -n true && echo 'passwordless sudo available'
```

Inspect filesystem tools available for a given filesystem:

```bash
ls /usr/sbin | grep '^fsck'
```

This reveals `fsck.ext4`, `fsck.xfs`, and similar helpers. Running `fsck` on a mounted filesystem can cause damage, so never experiment with it on a live system. Use a lab disk image instead.

Check what a service management command resolves to:

```bash
readlink -f /sbin/init
type -a poweroff
```

> [!important]+ Safety with administrative commands
>
> Commands in `/sbin` can change or destroy system state. Run them only inside a disposable virtual machine, take a snapshot first, and verify the target device or service before acting. All commands in this section are inspection only, except the harmless read checks shown.

## Security Analysis

`/sbin` and `/usr/sbin` matter for security for several reasons.

- Privilege boundary. These tools perform powerful operations, so an attacker who can trick a privileged process into calling one, or who can replace one, gains leverage.
- PATH exposure. If an administrative script has a `PATH` that includes a user-writable directory, a fake tool can be substituted for a real one. This is the same PATH hijacking risk described in [[bin-directory]] but with more powerful consequences.
- setuid concentration. Any setuid binary in these directories deserves review. Attackers routinely enumerate them after gaining a foothold. See [[SUID]] for the audit command and risk analysis.
- Capability-based alternatives. Modern Linux can grant a single capability, such as `CAP_NET_ADMIN`, to a binary instead of full root through setuid. This reduces the impact of a flaw. Linux capabilities are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes.
- Configuration abuse. Tools such as `mount` can be misused with options such as `noexec` bypass or bind mounts if an attacker gains the needed privileges. See [[Mounting]].

Detection engineering includes alerting on writes to `/usr/sbin`, monitoring execution of administrative tools by unexpected users, and auditing setuid changes with file-integrity monitoring. Remediation includes restoring package-managed files, removing unnecessary setuid bits, and tightening sudo rules.

## Advanced Topics

### sbin and the boot path

During early boot, before the real root filesystem is mounted, administrative tools are provided by the initramfs rather than by `/sbin` on disk. Once `pivot_root` happens, `/sbin/init` becomes process 1 and starts the rest of the system. If `/sbin` is missing or damaged, the system may boot into a kernel panic because init cannot be started. Recovery uses a live USB and a chroot into the broken installation, as described in [[Root-Directory]].

### Distribution differences

Red Hat-based systems place more networking tools in `/sbin`, while Debian-based systems have moved many into `/usr/bin` over time. Scripts that hardcode `/sbin` paths should be checked on the target distribution. Use `command -v` to discover the real location rather than assuming.

### /sbin in containers

Minimal container images often omit `/sbin` entirely because they do not manage hardware or boot themselves. A process inside such a container may have `ip` or `mount` unavailable, which affects troubleshooting and also limits what an attacker can do after a compromise. This is an example of reducing attack surface by removing tools.

## Common Misconceptions

- "`/sbin` programs can only be run by root." Most are ordinary binaries; ordinary users often lack them in PATH and lack the privileges for the operations they perform.
- "`/sbin` is always a real directory." On merged systems it links to `/usr/sbin`.
- "Everything in `/sbin` is dangerous." Many are harmless inspection tools; the danger lies in the operations they can perform with privileges.
- "Removing `/sbin` improves security without cost." It can break boot and recovery, so it is not a general recommendation.

## Where Administrative Tools Went

The set of commands considered administrative has changed substantially. In early Unix, `/sbin` held a small group of binaries needed to bring the system up and repair it, such as `init`, `mount`, and `fsck`. As Linux matured, more tools were added, including networking utilities, service managers, and filesystem helpers. At the same time, many distributions moved tools between `/sbin` and `/usr/bin` as the distinction lost significance.

This movement explains why documentation from different eras disagrees. A guide may tell you to run `ifconfig`, while a current system provides `ip` from the iproute2 package. Both may exist, with `ifconfig` kept as a compatibility package. The same applies to `route` versus `ip route`, and to `service` versus `systemctl`. When following an older guide, check what the command resolves to on your system with `command -v` and prefer the maintained replacement.

```bash
command -v ifconfig ip route iptables nft 2>/dev/null
```

Tools that are no longer maintained may have known limitations. For example, the classic net-tools suite does not handle some modern networking features, while iproute2 does. Using the current tool is both a compatibility and a security choice.

## Worked Example: Inspecting the Boot Path

The administrative directory is central to boot. This lab exercise shows the chain without changing anything.

```bash
readlink -f /sbin/init
file "$(readlink -f /sbin/init)"
systemctl get-default
ls -l /boot | head -n 10
cat /proc/cmdline
```

The first command resolves the first userspace process. The second identifies it as a binary, typically systemd. `systemctl get-default` reports the default target, which determines what starts during boot. Listing `/boot` shows the kernel and initramfs images, and `/proc/cmdline` shows the parameters passed to the kernel.

If the machine fails to boot into the correct target, check the default with `systemctl set-default multi-user.target` in a lab. This changes the symlink `/etc/systemd/system/default.target`, which lives under the configuration directory described in [[etc-directory]]. Verify with `systemctl get-default` before rebooting.

## Troubleshooting Administrative Commands

When an administrative command is not found, determine whether the problem is PATH or installation:

```bash
type -a ip
ls -l /usr/sbin/ip /sbin/ip 2>/dev/null
dpkg -S /usr/sbin/ip 2>/dev/null
```

If the file exists but is not in PATH, use its absolute path or adjust PATH in the relevant configuration, not globally for all users.

When a command exists but reports insufficient privileges, check your identity with `id`. Many administrative tools need root or a specific capability. Use sudo with a narrow rule rather than making the binary setuid, as explained in [[SUID]].

When a tool fails with a device-related error, check that the device exists and is accessible under `/dev`, as described in [[dev-directory]]. A missing device node often means a driver is not loaded or udev has not created the node.

Finally, be careful with commands that accept a device name. `fsck`, `mkfs`, and `mount` can destroy data if given the wrong target. Always confirm with `lsblk -f` and `findmnt` before running them, and practise on a loop-mounted image file as shown in [[Filesystem-Types]].

## A Short History of Administrative Tools

The meaning of the `s` in `/sbin` has been described as both system and superuser. In practice it meant tools used for system administration, typically by the superuser. Early Unix kept these commands separate because they were dangerous or because they dealt with hardware and boot. The distinction was never enforced by the kernel; it was a convention reinforced by PATH.

That convention shaped how distributions packaged tools for decades. A command that changed disk partitions or network interfaces went into `/sbin`, while a text editor went into `/bin`. When the merged layout arrived, the two sets were placed in `/usr/sbin` and `/usr/bin`, with top-level symbolic links for compatibility.

Some tools crossed the boundary over time. `ip` is now found in `/usr/sbin` on some systems and `/usr/bin` on others, depending on distribution packaging. `mount` moved from a pure administrative command into a utility that ordinary users can run to list mounts. The practical lesson is to discover locations with `command -v` rather than memorising them.

## Worked Example: Checking a Service's Runtime Directory

Administrative commands often create state under `/run`, and checking it teaches both directory roles at once.

```bash
systemctl show -p ExecStart ssh.service 2>/dev/null
systemctl show -p UMask ssh.service 2>/dev/null
findmnt -T /run/sshd 2>/dev/null
sudo ls -ld /run/sshd 2>/dev/null
```

The first command shows the executable path used by the service, which may be in `/usr/sbin`. The second shows the umask that governs files it creates. The third and fourth reveal whether the service has a runtime directory and who owns it. Together they show how administrative binaries, configuration, and runtime state connect.

Change nothing on a production system. In a lab you can create a drop-in under `/etc/systemd/system/service.d/` to adjust settings, then verify with `systemctl cat` as described in [[etc-directory]].

## Troubleshooting Missing Administrative Commands

A minimal container or a stripped-down rescue environment may lack administrative tools entirely. This is often intentional: removing tools reduces attack surface and image size. Before concluding that a package is broken, check whether you are inside a container:

```bash
cat /proc/1/comm
[ -f /.dockerenv ] && echo 'container detected'
ls /usr/sbin | wc -l
```

If you are in a container, the host may provide the tool you need, or you may need to install it into the container image. Do not assume that a missing `ip` or `mount` indicates a broken installation.

On a full system, a missing command usually means its package is not installed. Use `apt-file search` or `dnf provides` to identify the package, and install from the official repository. Avoid copying binaries from another machine, because library versions may differ and you lose security updates.

Finally, remember that some administrative operations require a specific capability rather than full root. A process with `CAP_NET_ADMIN` can change network settings without being root, which is how many service units are configured. Capabilities are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes and are a safer alternative to setuid.

## Summary

`/sbin` contains the essential administrative commands used to manage filesystems, networks, services, and the boot process. It is typically linked to `/usr/sbin` on modern distributions and is usually absent from ordinary users' PATH, though most binaries are not technically restricted. The real security concerns are PATH hijacking, setuid binaries, and the power of the operations these tools perform.

## References

- [Filesystem Hierarchy Standard 3.0 — /sbin](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s17.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [man page: hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: mount(8)](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: setuid(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [systemd Documentation — systemd](https://www.freedesktop.org/software/systemd/man/latest/systemd.html) — freedesktop.org, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/) — MITRE, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation — Network configuration](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
