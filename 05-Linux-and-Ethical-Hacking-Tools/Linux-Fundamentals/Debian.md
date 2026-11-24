---
title: Debian
aliases:
  - Debian GNU/Linux
  - Debian overview
tags:
  - linux
  - distribution
  - debian
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Debian

> [!info]+ Key idea
>
> Debian is a community-governed, stability-focused distribution whose packaging and tools underpin Ubuntu, Kali Linux, and many others. Its rigorous testing and clear policies make it a common base for servers and for derived security distributions.

## Overview

Debian was founded in 1993 by Ian Murdock and is maintained by a worldwide volunteer community under a written constitution and social contract. It is known for a strong emphasis on free software, careful quality control, and an extremely large package archive. Debian does not sell a product or impose a corporate roadmap; priorities are set by the project's policies and elected maintainers.

Debian's importance in this textbook is twofold. It is a realistic server platform for hardening and assessment exercises, and it is the base for Ubuntu, Kali Linux, and Parrot Security OS. Understanding Debian explains the behaviour of all four. See [[Ubuntu]], [[Kali-Linux]], and [[Parrot-Security-OS]].

## Branches and release model

Debian maintains several branches, each serving a different audience.

| Branch | Meaning | Audience |
|---|---|---|
| Stable | The current released version, frozen and heavily tested | Servers and production |
| Testing | Packages that have passed minimum criteria but are not yet stable | Users who want newer software with reasonable safety |
| Unstable (Sid) | The active development branch, changes daily | Developers and experienced testers |
| Experimental | Highly unstable staging area | Package maintainers |

A new stable release typically appears roughly every two years after a freeze in testing. Once released, stable receives security updates and point releases for years, with long-term support provided by the Debian LTS project. The rationale is that stability and security matter more than novelty on servers.

> [!note]+ Derived distributions
>
> Ubuntu historically based itself on Debian unstable and then froze and polished it. Kali Linux and Parrot Security OS also track Debian branches. That shared base is why APT, `/etc/os-release`, and Debian file layouts appear across all of them.

## Installation and package management

Debian installs from network installers or live images. The installer is text based by default and asks precise questions about partitioning, users, and package selection. A minimal server install is a good lab base because it reduces attack surface.

```bash
# Confirm the release and codename
cat /etc/os-release

# Refresh and install a package
sudo apt update
sudo apt install nmap

# Show package version, architecture and source
apt-cache policy nmap
dpkg -s nmap | head -n 12

# Check which security updates are configured
grep -Rh 'security' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

`cat /etc/os-release` shows the version and codename. `apt update` and `apt install` use the Debian package system. `dpkg -s` shows detailed status for an installed package. Grepping the source list confirms that a security repository is configured, which is essential for timely patches.

## The Debian social contract and free software

Debian's Social Contract states that Debian will remain one hundred percent free software, that it will give back to the free-software community, that it will not hide problems, and that it will prioritise its users. The Free Software Guidelines define what counts as free and are the ancestor of the Open Source Definition. These policies explain why Debian sometimes removes non-free firmware from default installers and why it publishes detailed bug reports openly. See [[Open-Source-Software]] and [[GNU-and-Linux]].

## Users, services and security defaults

A Debian install creates a regular user and may lock the root account, depending on installer choices. Services are managed by systemd. Debian's default firewall tools include nftables, and AppArmor can be enabled. Because Debian values user choice, many security features are available but not enabled until configured, which is a responsibility for the administrator.

```bash
# Check for the root account state and sudo availability
passwd -S root 2>/dev/null || true
command -v sudo

# List listening sockets and owners
sudo ss -tunap

# Check AppArmor module presence
test -d /sys/kernel/security/apparmor && echo 'AppArmor interface present' || echo 'AppArmor interface absent'
```

`passwd -S root` reports the account status; an `L` means locked. `command -v sudo` shows whether sudo is installed. `ss -tunap` lists sockets with owning processes. The final line tests for the AppArmor security filesystem interface, a read-only check that reports whether the kernel support is present.

> [!warning]+ Illustrative output
>
> Account states and service lists depend on how the VM was installed. Record your own results. Do not assume a default root password; modern installers generally lock it or require you to set one.

## Security analysis

Debian's conservative release policy is a security strength: packages receive extensive testing and stable releases get security backports. Its weakness is that software can be older, so a learner may encounter tools that differ from current documentation. Security updates are published through the Debian Security Tracker and delivered via the security repository. Administrators must keep that repository enabled and apply updates promptly.

Debian is a common target in server-hardening exercises because its default configurations are well documented. Typical hardening tasks include removing unused packages, disabling unnecessary services, configuring the firewall, enabling mandatory access control, restricting SSH, and auditing for world-writable files and SUID binaries. These tasks connect directly to the security-mechanism notes later in this module.

## Practical lab use

Use Debian Stable or Debian Testing in a lab when you want a clean base that resembles a production server. Install the tools you need rather than a full security bundle, so you learn each tool's dependencies. Use a host-only network, take snapshots, and record package versions. When studying privilege escalation, Debian's separation of root and the regular user provides a realistic model.

## Troubleshooting

Common issues include a missing non-free firmware blob for a wireless card, a stale package index, and confusion between stable and testing package versions. Adding testing or unstable repositories to a stable system, known as mixing, can break dependency chains and is discouraged except in carefully managed cases. Prefer backports or containers when you need a newer tool.

## Current status

Debian continues its regular release cycle with an active stable branch, a continuously updated testing branch, and an LTS programme extending support for older releases. The project remains community governed. Check debian.org for the current stable codename and support timeline rather than relying on a remembered version.

## Related notes

See [[Ubuntu]], [[Kali-Linux]], [[Parrot-Security-OS]], [[Linux-Distributions]], [[Debian]] context in [[Linux-Server-Environments]], and [[Open-Source-Software]].

## The Debian archive and package lifecycle

Debian's archive is organised into components and suites. The main component contains free software that meets the project's guidelines, while contrib and non-free hold packages with different licensing conditions. A package moves from unstable to testing and eventually into stable after meeting migration criteria. Security updates for stable are published through a separate channel and applied with the package manager.

Understanding this lifecycle explains why a package may be available in testing but not in stable, and why a security fix can appear as an update to an old version rather than a new upstream release. Backporting is the practice of applying a fix to the older version, preserving stability while closing a vulnerability.

```bash
# Identify the installed release and the configured suites
cat /etc/os-release
cat /etc/debian_version 2>/dev/null || true
grep -Rh '^deb ' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null | head -n 10

# Show which suite a package version came from
apt-cache policy bash 2>/dev/null | head -n 10
```

The source lines show whether the machine tracks stable, security, backports, or testing. An unexpected suite is worth investigating because it changes how current and how tested the software is.

## Installing a minimal Debian server

A minimal Debian install is a good base for learning administration and hardening. During installation, deselect unnecessary tasks and add only the SSH server if remote access is needed. The result is a small system with few listening services, which makes a baseline easy to interpret.

```bash
# Baseline a fresh minimal install
dpkg -l | wc -l
systemctl list-units --type=service --state=running --no-pager | head -n 15
sudo ss -tunap
find /usr/bin -perm -4000 -type f 2>/dev/null | sort | head -n 20
```

The commands count packages, list running services, list sockets, and enumerate SUID programs. Saving the output gives a reference for later comparison. Each of these four views is used in privilege-escalation assessment and in host hardening.

## Debian security tracking and advisories

The Debian Security Tracker records the status of vulnerabilities across packages and releases. An administrator consults it to determine whether an installed version is affected. Because Debian backports fixes, comparing an installed version against an upstream advisory can be misleading; the distribution's own advisory is authoritative.

```bash
# Record exact package versions before consulting an advisory
dpkg-query -W -f='${binary:Package} ${Version}\n' 'bash' 'openssh-server' 'nmap' 2>/dev/null

# Verify installed files against package records
dpkg -V 2>/dev/null | head -n 20
```

`dpkg-query` prints installed versions in a compact form. `dpkg -V` reports files that differ from the package record. Both are useful when assessing exposure and integrity.

## Files and configuration conventions

Debian follows the Filesystem Hierarchy Standard closely, so skills transfer to Ubuntu and many other distributions. Package-installed configuration lives under `/etc`, service units under `/lib/systemd/system`, and documentation under `/usr/share/doc`. Local administrator changes should go into drop-in directories rather than editing package files directly, because package upgrades can overwrite edited files.

For systemd services, the correct pattern is to create a directory such as `/etc/systemd/system/servicename.service.d/` with a small override file. This preserves the package's original unit while applying your settings.

```bash
# List drop-in directories that override package defaults
find /etc/systemd/system -maxdepth 2 -type d -name '*.d' 2>/dev/null | head -n 10

# Show a service's effective configuration including overrides
systemctl cat ssh 2>/dev/null | head -n 20
```

`systemctl cat` prints the unit file and any overrides in the order systemd reads them, which is the authoritative view of a service's configuration.

## Security analysis continued

Debian's stability model is a strength because changes are reviewed and security fixes are backported, but it means tool versions can lag behind current documentation. A learner should record versions and expect small differences from tutorials written for rolling distributions. The default posture is reasonably conservative: no root login by default on recent installers, signed repositories, and optional AppArmor.

Hardening work starts with removing unneeded packages, disabling services, configuring the firewall, enabling mandatory access control, restricting SSH, and auditing SUID files and writable paths. Each step is verifiable with a command, and the baseline approach makes the effect visible.

## Current status continued

Debian continues its regular release cycle with an active stable branch, a continuously updated testing branch, and long-term support for older releases. The project remains community governed under its constitution and social contract. Check debian.org for the current stable codename, security support status, and release timeline rather than relying on remembered versions.

## Debian policy and predictable behaviour

Debian's policy manual defines how packages should behave: where files go, how services are managed, and how configuration is handled. This is why a Debian system feels predictable and why skills transfer to Ubuntu, Kali, and Parrot. A package that follows policy installs documentation under `/usr/share/doc`, starts services through the init system, and keeps configuration under `/etc`. When a tool behaves unexpectedly, checking whether it is packaged according to policy is often the first clue.

Debian's social contract also explains some choices that surprise newcomers, such as the separation of non-free firmware. Firmware that does not meet the free-software guidelines may be published in a separate component, so a wireless card may need an extra repository to work. This is a policy decision, not a technical limitation.

## Users and authentication files

Debian uses the same core account files as other Linux systems. `/etc/passwd` holds account definitions, `/etc/shadow` holds password hashes and ageing information, `/etc/group` defines groups, and `/etc/gshadow` holds group secrets where applicable. Pluggable Authentication Modules under `/etc/pam.d` define authentication policy for services.

```bash
# Inspect account definitions without exposing hashes
getent passwd "$(whoami)"
sudo passwd -S "$(whoami)" 2>/dev/null

# Show group membership and the PAM stack for login
id
sudo grep -v '^#' /etc/pam.d/common-auth 2>/dev/null | head -n 10
```

`getent passwd` reads account data through the system naming service, which works whether accounts are local or supplied by a directory. `passwd -S` shows account status. The PAM file shows which modules participate in authentication. Knowing these locations is essential for both administration and privilege analysis.

## Service management and boot configuration

Debian uses systemd by default, but it retains compatibility with SysV scripts. Service units installed by packages live under `/lib/systemd/system`, while administrator overrides belong under `/etc/systemd/system`. GRUB configuration is assembled from files in `/etc/default/grub` and `/etc/grub.d`, producing `/boot/grub/grub.cfg`.

```bash
# Show effective service configuration and boot parameters
systemctl cat ssh 2>/dev/null | head -n 15
cat /proc/cmdline
ls -l /boot/grub/grub.cfg 2>/dev/null
```

`systemctl cat` includes drop-in overrides, `/proc/cmdline` shows the parameters that shaped the boot, and listing the GRUB configuration confirms its location. These are read-only checks useful when documenting a system.

## Building a hardening baseline

A practical hardening baseline for a lab Debian server can be verified with a short set of commands.

- Confirm no unnecessary services are listening with `ss -tunap`.
- Confirm the firewall state with `nft list ruleset` or `ufw status`.
- Confirm mandatory access control with `aa-status` if AppArmor is installed.
- Confirm SUID files with `find /usr/bin -perm -4000`.
- Confirm password policy with `chage -l` and PAM settings.
- Confirm package integrity with `dpkg -V`.

```bash
sudo ss -tunap | head -n 10
sudo nft list ruleset 2>/dev/null | head -n 15 || sudo ufw status 2>/dev/null || true
find /usr/bin -perm -4000 -type f 2>/dev/null | sort | head -n 10
```

Each check produces evidence that can be saved and compared after a change. Hardening is not a single switch; it is a set of small, verifiable settings.

## Current status continued

Debian's stable branch is the current released version, testing is the future stable, unstable is the development branch, and experimental is a staging area. Security updates and long-term support extend the life of stable releases. The project remains community governed. Check debian.org for the current codename and support timeline.

## Summary and study path

Debian is a community-governed distribution built on clear policies and a rigorous testing process. Its stable branch prioritises reliability, security fixes are backported, and the same packaging model underpins Ubuntu, Kali, and Parrot. Understanding Debian's archive structure, policy manual, account files, and service conventions gives you skills that transfer across much of the Linux world. For labs, a minimal Debian server is an excellent base for learning hardening and representing a production target.

Continue with [[Ubuntu]], [[Linux-Server-Environments]], and [[systemd]] for practical administration.

## References

- [Debian official site](https://www.debian.org/) — Debian Project, current. Accessed 2026-11-25.
- [Debian Social Contract](https://www.debian.org/social_contract) — Debian Project, current. Accessed 2026-11-25.
- [Debian Security Tracker](https://security-tracker.debian.org/) — Debian Security Team, current. Accessed 2026-11-25.
- [Debian Administrator's Handbook](https://debian-handbook.info/) — Raphaël Hertzog and Roland Mas, current. Accessed 2026-11-25.
- [APT user guide](https://www.debian.org/doc/manuals/apt-guide/) — Debian Project, current. Accessed 2026-11-25.
- [Ubuntu documentation](https://documentation.ubuntu.com/) — Canonical, current. Accessed 2026-11-25.
