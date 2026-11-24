---
title: Fedora
aliases:
  - Fedora Linux
  - Fedora Project
tags:
  - linux
  - distribution
  - red-hat
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Fedora

> [!info]+ Key idea
>
> Fedora is a community-driven, fast-moving distribution sponsored by Red Hat. It serves as the upstream for Red Hat Enterprise Linux, introduces new technologies early, and uses the RPM package format and DNF package manager.

## Overview

The Fedora Project began in 2003 when Red Hat shifted its desktop product from the Red Hat Linux line to the commercial Red Hat Enterprise Linux, abbreviated RHEL, and released Fedora as the community edition. Fedora is sponsored by Red Hat but governed by a community that sets priorities openly. Its role is to integrate new kernel versions, filesystems, desktop environments, and security features before they are considered stable enough for RHEL.

For a security learner, Fedora offers a modern kernel and toolchain, which is useful when testing the newest security features. It is also representative of the RHEL family used widely in enterprise servers, so skills transfer to Rocky Linux, AlmaLinux, and RHEL itself.

## Release model and editions

Fedora releases roughly twice a year, with version numbers incremented sequentially. Each release is supported for about thirteen months, so users upgrade regularly. This time-based model contrasts with Debian's multi-year stability and Ubuntu's LTS cycle.

Fedora publishes several editions.

- Fedora Workstation: a graphical desktop focused on developers and general users.
- Fedora Server: a headless server edition with a role-based configuration tool.
- Fedora CoreOS: an immutable, automatically updated, container-oriented system.
- Fedora IoT and spins: specialised variants for edge devices and alternative desktops.

The immutable CoreOS model is especially interesting for security because the operating system is read-only and updated as a whole image, reducing configuration drift.

## Package management with RPM and DNF

Fedora uses the `.rpm` package format and the DNF package manager, the successor to YUM. DNF resolves dependencies and verifies package signatures against Red Hat keys.

```bash
# Confirm release and kernel
cat /etc/os-release
uname -r

# Refresh metadata and install a tool
sudo dnf check-update
sudo dnf install nmap

# Show package information and which repository supplied it
dnf info nmap
dnf repoquery --location nmap 2>/dev/null

# Upgrade the whole system
sudo dnf upgrade
```

`dnf check-update` checks for updates without installing. `dnf install nmap` installs a package. `dnf info` shows version and repository. `dnf repoquery --location` shows the package's download location where available. `dnf upgrade` updates installed packages. On Fedora, `dnf` replaces older `yum` commands; both may be aliased, but write `dnf` in new scripts.

> [!note]+ Family difference
>
> Commands here do not work on Debian family systems. Ubuntu and Kali use `apt` and `.deb`. Do not mix formats; an RPM installed with force on Debian will not integrate with the package database.

## Users, privileges and security defaults

Fedora uses sudo for elevation, with the first user granted administrative rights. The root account may be locked. SELinux is enabled by default in enforcing mode, which is a significant difference from Ubuntu's AppArmor approach. SELinux applies mandatory access control labels to processes and files, confining services even if they run as root. See the SELinux note later in this module.

Fedora ships a firewall framework based on firewalld, which configures nftables underneath, and uses `firewall-cmd` for management. Secure Boot is supported on most hardware.

```bash
# Confirm SELinux mode
getenforce
sestatus 2>/dev/null | head -n 6

# Show firewall state
sudo firewall-cmd --state 2>/dev/null || true

# List listening sockets
sudo ss -tunap
```

`getenforce` prints Enforcing, Permissive, or Disabled. `sestatus` shows more detail. `firewall-cmd --state` reports whether the firewall is running. `ss -tunap` lists sockets with owners. These are read-only checks useful when establishing a baseline.

## Security analysis

Fedora's fast pace means security fixes reach users quickly, but the frequent major upgrades increase the chance of configuration changes. SELinux in enforcing mode is a strong default control that stops many exploit paths, but it can block legitimate lab activity; learn to read denials with `ausearch` and journal messages rather than disabling it outright.

Because Fedora tracks new technology, it is a good lab for exploring containers, systemd features, and kernel hardening. For a server that must be stable for years, RHEL or its community rebuilds are more appropriate. Fedora Server is acceptable for labs where current software matters more than long support.

## Practical lab use

Use Fedora Workstation or Server in a lab when you want to test SELinux behaviour, newer kernel features, or the RHEL-family command set. Use a host-only network, change default credentials, take snapshots, and record versions. When studying privilege escalation, note that SELinux may block techniques that succeed on other distributions, which is itself a teaching point about defence in depth.

## Troubleshooting

Common issues include SELinux denials that block a service, DNF repository errors after a release reaches end of life, and confusion between `dnf` and `apt`. Read SELinux denials and fix labels or booleans rather than switching to permissive mode. Because Fedora releases are supported for a limited time, an old installation may need an upgrade to a currently supported release; upgrading across many releases at once is unreliable, so keep systems current.

## Current status

The Fedora Project releases approximately every six months and is actively maintained, with Fedora Linux and Fedora CoreOS used in desktops, servers, and cloud environments. Sponsored by Red Hat but community governed, it continues to act as upstream for RHEL. Check fedoraproject.org for the current release and support schedule.

## Related notes

See [[Linux-Distributions]], [[Linux-Server-Environments]], [[Ubuntu]], [[Debian]], [[Arch-Linux]], and the SELinux and systemd notes later in this module.

## Fedora editions and immutable systems

Fedora's editions reflect different views of what an operating system should be. Workstation provides a full desktop for developers and general users. Server is headless and includes role-based configuration tooling. CoreOS is immutable: the operating system is a read-only image updated as a whole, with applications delivered as containers. This model reduces configuration drift and makes rollbacks straightforward, which is attractive for security-conscious deployments.

An immutable system changes administrative habits. You do not edit files under the operating system image; you layer changes or run workloads in containers. Updates replace the image and take effect on reboot. For a lab, this is a useful contrast with a traditional mutable system: it shows how a design choice can remove entire classes of misconfiguration.

```bash
# Detect an immutable or ostree-based system
cat /etc/os-release | head -n 8
test -d /ostree && echo 'ostree deployment detected' || echo 'traditional filesystem'
findmnt -o TARGET,FSTYPE | grep -i 'ostree\|overlay' | head -n 5
```

The test for `/ostree` and the mount output identify an immutable deployment. Reading `/etc/os-release` confirms the edition. These checks are read-only.

## DNF internals and repository management

DNF resolves dependencies using metadata downloaded from repositories and verifies signatures before installing. It replaced YUM and shares its configuration style. Repositories are defined under `/etc/yum.repos.d/`, and enablement can be controlled per repository. Understanding this matters because an unexpected repository can supply a modified package.

```bash
# List enabled repositories and their sources
dnf repolist -v 2>/dev/null | grep -Ei 'Repo-id|Repo-baseurl|Repo-status' | head -n 15

# Show where a package would come from
dnf info nmap 2>/dev/null | grep -E 'Name|Version|Repository' | head -n 6

# Check for available updates without applying them
dnf check-update 2>/dev/null | head -n 10
```

`dnf repolist -v` shows repository identifiers and URLs. `dnf info` identifies the source of a package. `dnf check-update` reports available updates without changing anything. These are read-only checks suitable for a baseline.

## SELinux in daily work

SELinux is Fedora's most distinctive security feature. It assigns labels to processes and files and enforces policy decisions beyond ordinary permissions. Most lab exercises eventually meet an SELinux denial, usually because a service attempts to read a file with the wrong label. The correct response is to understand the denial, not to disable enforcement.

```bash
# Show enforcement mode and loaded policy
getenforce
sestatus 2>/dev/null | head -n 8

# Inspect recent SELinux denials
sudo ausearch -m avc -ts recent 2>/dev/null | head -n 20 || true

# Show labels on a file and a process
ls -Z /etc/hostname 2>/dev/null
ps -eZ | head -n 5
```

`getenforce` prints Enforcing, Permissive, or Disabled. `ausearch` reads audit events for access vector cache denials. `ls -Z` and `ps -eZ` show security labels. Learning to read these outputs turns a confusing failure into a fixable configuration issue. Switching to permissive mode may make a lab exercise easier, but it removes a control that the exercise is meant to teach.

## Upgrade and lifecycle management

Fedora releases roughly twice a year and supports each release for about thirteen months. Falling behind means running an unsupported release whose repositories may have moved. Upgrading across several releases at once is unreliable, so keep systems current. The upgrade tool is `dnf system-upgrade`, which downloads the new release and applies it at reboot. Take a snapshot first.

```bash
cat /etc/os-release
dnf check-update 2>/dev/null | head -n 5
```

Recording the release and checking for updates are the first steps in lifecycle management. On a lab VM you may choose to pause updates to keep results reproducible, but record that decision.

## Security analysis continued

Fedora's fast pace delivers fixes quickly and exposes new security features early. The short support window and frequent major upgrades are the trade-off. SELinux in enforcing mode is a strong default that blocks many exploit paths, but it requires understanding. For a lab, Fedora is a good platform for studying containers, immutable design, and mandatory access control. For a stable server, RHEL or a community rebuild is more appropriate.

## Current status continued

The Fedora Project releases approximately every six months and is actively maintained. It continues to act as upstream for Red Hat Enterprise Linux and as a proving ground for new kernel and security technology. Check fedoraproject.org for the current release, editions, and support schedule.

## Workstation, Server and IoT considerations

Each Fedora edition targets a different environment and therefore has a different default posture. Workstation emphasises a smooth desktop with development tools, which means more installed components and a larger attack surface. Server omits the desktop by default and provides role-based setup for common services. IoT targets edge devices with atomic updates and a reduced footprint. CoreOS, discussed earlier, is immutable and container oriented.

Understanding these differences helps when choosing a lab platform. A Workstation VM is convenient for graphical tools and browsing documentation. A Server VM is better for practising hardening and representing an enterprise target. IoT and CoreOS are useful for studying modern deployment models where the operating system is updated as an image.

```bash
# Identify the edition from installed groups and default target
systemctl get-default 2>/dev/null || true
dnf group list --installed 2>/dev/null | head -n 15
cat /etc/os-release | head -n 6
```

The default target distinguishes a graphical from a headless system, and installed groups reveal the edition's intent. These are read-only checks.

## Security features beyond SELinux

Fedora includes several other mechanisms that are worth practising in a lab. firewalld provides a zone-based interface to nftables, so a rule applies to a network zone rather than a single interface. systemd service units support sandboxing directives such as private temporary directories and restricted address families. The kernel includes standard protections including address-space randomisation and non-executable memory.

```bash
# Show firewalld zones and active rules
sudo firewall-cmd --get-active-zones 2>/dev/null || true
sudo firewall-cmd --list-all 2>/dev/null | head -n 15

# Show kernel hardening parameters
sysctl kernel.randomize_va_space kernel.kptr_restrict 2>/dev/null
```

`firewall-cmd --list-all` prints services and ports allowed in the current zone. The `sysctl` line shows address randomisation and restriction of kernel pointer exposure. Recording these values forms part of a hardening baseline.

## Package signing and repository trust

DNF verifies package signatures using keys stored in the RPM database and trusted by the distribution. Adding a repository with its own key extends that trust to a new maintainer. In a lab, avoid adding third-party repositories unless the exercise requires it, and verify the key fingerprint through an independent source.

```bash
# List imported package signing keys
rpm -qa gpg-pubkey* 2>/dev/null | head -n 10

# Show repository metadata
dnf repolist -v 2>/dev/null | grep -Ei 'Repo-id|Repo-baseurl' | head -n 10
```

`rpm -qa gpg-pubkey*` lists trusted keys. Reviewing them occasionally catches keys you did not intend to add. This is the RPM equivalent of checking apt sources on Debian family systems.

## Practical lab workflow on Fedora

Use a host-only network, take a snapshot, and record the release and kernel. If the exercise studies SELinux, keep enforcement on and learn to interpret denials with `ausearch`. If it studies containers, use Fedora's container tooling to see how namespaces and control groups are assembled. If it studies service hardening, edit a unit with a drop-in file and use `systemd-analyze security` to see the effect. Record each change and verify it with a command.

## Current status continued

Fedora releases approximately every six months, supported for about thirteen months, and is sponsored by Red Hat but community governed. It continues to serve as upstream for Enterprise Linux and as an early adopter of new kernel and security technology. Check fedoraproject.org for the current release and support schedule.

## Summary and study path

Fedora is a community-governed, fast-moving distribution sponsored by Red Hat and serving as upstream for Enterprise Linux. Its RPM and DNF tooling, SELinux enforcement, time-based releases, and immutable CoreOS edition make it a useful platform for studying modern Linux security features. Choose Workstation for desktop work, Server for hardening labs, and CoreOS for container-oriented study. Keep releases current and use SELinux denials as a learning opportunity rather than disabling enforcement.

Continue with [[Linux-Server-Environments]], [[Linux-Distributions]], and the SELinux and systemd notes later in this module.

## Verification checklist

Confirm the edition, the release, the kernel, the package manager, and the security state before using a Fedora lab VM. SELinux mode and firewall state are especially important because they change how exercises behave.

```bash
cat /etc/os-release
uname -r
command -v dnf
getenforce
sudo firewall-cmd --state 2>/dev/null || true
systemctl get-default 2>/dev/null || true
```

A common mistake is treating SELinux denials as errors to disable. Learn to read them with `ausearch` and fix labels or booleans. Another is assuming that commands from Debian family systems work unchanged; use `dnf` and RPM tooling. Because Fedora releases are supported for a limited time, keep the system current or move to a stable RHEL-family distribution for long-lived work.

## Study path

Fedora is a useful platform for studying SELinux, containers, and immutable systems. See [[Linux-Server-Environments]] for administration practice, [[Linux-Distributions]] for the family relationship, and the systemd and security-mechanism notes later in this module.

## References

- [Fedora Project documentation](https://docs.fedoraproject.org/) — Fedora Project, current. Accessed 2026-11-25.
- [Fedora Project wiki](https://fedoraproject.org/wiki/FrontPage) — Fedora Project, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux documentation](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
- [DNF documentation](https://dnf.readthedocs.io/) — DNF team, current. Accessed 2026-11-25.
- [SELinux documentation](https://selinuxproject.org/page/Main_Page) — SELinux community, current. Accessed 2026-11-25.
- [Fedora CoreOS documentation](https://docs.fedoraproject.org/en-US/fedora-coreos/) — Fedora Project, current. Accessed 2026-11-25.
