---
title: Ubuntu
aliases:
  - Ubuntu Linux
  - Ubuntu overview
tags:
  - linux
  - distribution
  - debian
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Ubuntu

> [!info]+ Key idea
>
> Ubuntu is a Debian-based distribution published by Canonical with a predictable release schedule and long-term support editions. Its wide documentation and large community make it a common choice for lab servers and for learning Linux administration.

## Overview

Ubuntu was first released in 2004 by Canonical, with the goal of producing an easy-to-use, freely available Linux distribution. It is based on Debian's unstable branch and packages software with the `.deb` format and APT. Ubuntu emphasises regular releases, polished installation, hardware support, and commercial support options. It is used on desktops, servers, cloud images, and containers.

For this textbook, Ubuntu 24.04 LTS is one of the assumed base systems. Its commands and file locations are representative of Debian family systems, so skills transfer to Debian and Kali.

## History and release model

Ubuntu releases a new version every six months in April and October, with a version number based on year and month, such as 22.04 or 24.04. Every fourth release is designated Long Term Support, abbreviated LTS, and receives five years of standard security and maintenance updates, extendable further with a paid support offering. Standard releases are supported for nine months.

LTS editions are preferred in labs and servers because they are predictable and well documented. The trade-off is that tool versions are older; a learner who needs the latest package may add a repository or use a container, but should understand the risk of mixing sources.

> [!note]+ Version matters
>
> This textbook assumes Ubuntu 24.04 for command examples. Package versions, default shell prompts, and some configuration paths differ between 20.04, 22.04, and 24.04. Always record `cat /etc/os-release` in a report.

## Editions

| Edition | Purpose |
|---|---|
| Ubuntu Desktop | Graphical workstation with GNOME |
| Ubuntu Server | Headless server without a desktop by default |
| Ubuntu Cloud | Images optimised for cloud platforms |
| Ubuntu Core | Minimal, container-oriented, snap-based system |
| Kubuntu, Xubuntu, and others | Community editions with alternative desktops |

A security lab usually uses Ubuntu Server or a minimal desktop VM, because fewer installed components mean a smaller attack surface and more RAM for tools.

## Installation and basics

Ubuntu installs from an ISO image on physical hardware or in a virtual machine. For labs, use a host-only network adapter. The installer creates a regular user account with sudo privileges; the root account is locked by default, which is a deliberate security choice.

```bash
# Confirm release and kernel
cat /etc/os-release
uname -r

# Refresh packages and install a tool
sudo apt update
sudo apt install nmap

# Show package details and origin
apt-cache show nmap | head -n 12
apt-cache policy nmap
```

`sudo apt update` refreshes the repository index. `sudo apt install nmap` installs a tool and its dependencies. `apt-cache show` prints package metadata including version and maintainer. `apt-cache policy` shows the installed and candidate versions and the source repository, which helps detect unexpected sources.

## Users, sudo, and permissions

Ubuntu locks the root account and grants the first user membership in a group that may use `sudo`. This design means administrative actions are audited under the user's name. Security work often requires elevated commands, so understanding sudo is essential.

```bash
# Show your identity and group memberships
id

# Run a single command with elevated privileges
sudo ss -tunap

# Show which sudo rules apply to you
sudo -l
```

The `id` command prints your user identifier, group identifier, and groups. `sudo ss -tunap` runs the socket-listing tool with enough privilege to see process owners. `sudo -l` lists the commands your account is allowed to run through sudo; it may require your password. These are read-only observations.

## System management with systemd

Modern Ubuntu uses systemd as its init system and service manager. Services are managed with `systemctl`, logs are read with `journalctl`, and scheduled tasks can be defined with timers. See [[systemd]] for the internal model.

```bash
# Check the status of the SSH service
systemctl status ssh 2>/dev/null || true

# List failed units
systemctl --failed

# Read recent boot messages
journalctl -b -n 20 --no-pager
```

`systemctl status ssh` shows whether the SSH service is active. `systemctl --failed` lists units that failed to start, a useful health check. `journalctl -b -n 20` prints the last twenty log entries from the current boot. On systems without SSH installed the first command simply reports that the unit was not found.

## Security features

Ubuntu includes several security mechanisms: AppArmor mandatory access control is enabled by default for many services, the unprivileged user model with sudo limits root use, the firewall tool `ufw` provides a simpler interface to nftables, and the kernel includes standard protections such as ASLR and stack protection. Ubuntu Pro extends patch coverage and adds live patching for the kernel.

```bash
# Show AppArmor status
sudo aa-status 2>/dev/null || true

# Show firewall status
sudo ufw status verbose 2>/dev/null || true

# Show kernel hardening parameters of interest
sysctl kernel.randomize_va_space
```

`aa-status` reports loaded AppArmor profiles and enforcement modes. `ufw status verbose` reports firewall state. Reading `kernel.randomize_va_space` shows whether address-space randomisation is enabled; a value of 2 means full randomisation. These controls are examined in the security-mechanism notes later in this module.

## Security analysis and usage in labs

Ubuntu's default posture is reasonably conservative: no root login, a firewall framework available, mandatory access control present, and updates from signed repositories. That makes it a good base for learning hardening and a good server target. Its large ecosystem also means many packages are installed, so minimizing the image is worthwhile.

In a lab, an Ubuntu Server VM is useful as a target for scanning and privilege-escalation exercises, as a platform for installing security tools manually, and as a representation of a realistic production server. Always use a private network and dummy credentials.

## Troubleshooting

Common problems include a forgotten user password, a network interface that did not receive an address, a stale package index, and GPG errors after adding a repository. Resolve repository errors by checking the source rather than disabling signature verification. When a service fails, use `systemctl status` and `journalctl -u` to see the reason.

## Current status

Canonical continues regular releases with LTS editions on the four-year cycle and standard releases twice a year. Ubuntu remains one of the most widely deployed server and cloud distributions. Check ubuntu.com for the current supported releases and end-of-life dates.

## Related notes

See [[Debian]], [[Linux-Distributions]], [[Linux-Server-Environments]], [[systemd]], [[Linux-vs-Windows]], and [[Linux-in-Cybersecurity]].

## Server installation and minimal footprint

The Ubuntu Server installer can produce a very small system. During installation you choose the base packages and optionally add role-specific packages such as an SSH server or a web stack. A minimal install with only OpenSSH is a good lab base: it reduces the number of listening services and leaves resources for the tools you add deliberately.

```bash
# Show installed packages and listening services on a minimal server
dpkg -l | wc -l
systemctl list-units --type=service --state=running --no-pager | head -n 15
sudo ss -tunap
```

A small package count and a short service list are what a minimal installation looks like. Record both as a baseline. After installing a tool or role, repeat the commands to see exactly what changed. This is the clearest way to learn which packages contribute which services.

## The unattended-upgrades mechanism

Ubuntu can apply security updates automatically through the unattended-upgrades package. This is valuable on real servers and worth understanding in a lab because it demonstrates how patch policy is implemented. The configuration lives under `/etc/apt/apt.conf.d/` and controls which repositories are eligible, whether reboots are allowed, and when updates run.

```bash
# Check whether unattended upgrades are installed and configured
dpkg -s unattended-upgrades 2>/dev/null | grep -E '^Status|^Version' || true
grep -R 'Unattended-Upgrade::Allowed-Origins' /etc/apt/apt.conf.d/ 2>/dev/null | head -n 5
systemctl status unattended-upgrades 2>/dev/null | head -n 8 || true
```

`dpkg -s` reports whether the package is installed. Grepping the apt configuration shows which origins are allowed, which matters because you generally want security updates but not automatic upgrades of every package. Checking the service status shows whether thetimer is active. In a lab, you may disable automatic updates to keep the environment stable; on a real server, leaving security updates enabled is usually correct.

## Networking configuration on modern Ubuntu

Recent Ubuntu Server releases use Netplan, which reads YAML files under `/etc/netplan/` and generates configuration for the renderer, commonly `systemd-networkd` on servers. Understanding where the configuration lives prevents the common mistake of editing old interface files that are no longer read.

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.10/24
```

This example assigns a static address to a host-only interface in a lab. The exact interface name must be discovered with `ip -brief address show` because predictive names vary. Applying Netplan changes requires `sudo netplan apply`, which can interrupt connectivity, so use the VM console and take a snapshot first.

```bash
ip -brief address show
sudo netplan try 2>/dev/null || true
```

`netplan try` applies a configuration temporarily and rolls back if connectivity is lost, which is a safer way to experiment. These commands change network state, so use them only in the lab VM.

## Logs and the journal

Ubuntu keeps traditional logs under `/var/log` and also writes to the systemd journal. Authentication events go to `/var/log/auth.log` on Debian family systems, while the journal provides a distribution-independent query interface.

```bash
# Authentication failures from the traditional log
sudo grep -c 'Failed password' /var/log/auth.log 2>/dev/null || true

# The same information from the journal
journalctl -u ssh --since '1 hour ago' --no-pager 2>/dev/null | tail -n 10

# Show disk use of logs
sudo du -sh /var/log 2>/dev/null
```

Counting failed passwords is a simple brute-force indicator. The journal query works across distributions. Checking log disk use matters because a full disk can stop services. Forwarding logs to another machine protects evidence if the host is compromised.

## Security analysis continued

Ubuntu's defaults are conservative but not hardened for every role. The locked root account and sudo model provide accountability, AppArmor confines selected services, and signed repositories protect software supply. What remains is the administrator's responsibility: remove unneeded packages, configure the firewall, restrict SSH, and apply updates. Ubuntu Pro extends kernel patching and compliance tooling, but the basics matter more than any add-on.

In a lab, an Ubuntu Server VM is a realistic target for scanning and privilege-escalation exercises. Use a host-only network, a dedicated non-root user, and dummy credentials. Record a baseline and compare after each exercise to see what a scan or exploit changed.

## Current status continued

Canonical publishes standard releases every six months and LTS releases on a four-year cycle, with five years of standard support for LTS and optional extension. Check the official release-cycle page for current supported versions and dates before deploying anything long-lived.

## Users, home directories and sudo policy

Ubuntu's first account is a member of a group that may use sudo, and the root account is normally locked. This design has two practical consequences. Administrative actions are attributed to a named user, which supports auditing, and a compromise of that user's session can lead to root, which makes the account high value. Hardening therefore focuses on protecting that account with a strong passphrase or SSH key and limiting what sudo allows.

```bash
# Show the current user's administrative membership and sudo rights
id
sudo -l 2>/dev/null | head -n 15

# Show password and account ageing policy
sudo chage -l "$(whoami)" 2>/dev/null | head -n 10
```

`sudo -l` lists the commands the account may run with elevation. `chage -l` shows password ageing, including expiry and inactivity settings. On a lab VM these are usually defaults; on a server, tightening them is routine.

## Kernel and hardware enablement

Ubuntu publishes two related kernel concepts. The generic kernel targets broad hardware compatibility, while hardware enablement stacks bring newer kernel and graphics support to an LTS release. This means the kernel version reported by `uname -r` can differ from the upstream version in a way that reflects Ubuntu's packaging. Security fixes are backported, so an older-looking version is not necessarily vulnerable.

```bash
# Identify the running kernel and its package
uname -r
dpkg-query -W -f='${binary:Package} ${Version}\n' "linux-image-$(uname -r)" 2>/dev/null || true

# Show whether a hardware enablement stack is present
dpkg -l | awk '/^ii/ {print $2}' | grep -i 'linux-generic-hwe\|xserver-xorg-hwe' | head -n 5
```

Recording both the kernel release string and the package version is the correct way to document exposure. Advisories from Canonical map to package versions, not only to upstream numbers.

## Containers and snaps

Ubuntu uses both traditional packages and snap packages, which are self-contained bundles with confinement. Snaps update independently and can be stricter about filesystem access. This matters for security because a confined snap has a narrower attack surface than an unconfined package, but it may also behave differently when a lab tool expects to read arbitrary paths.

```bash
# List installed snaps and their confinement
snap list 2>/dev/null | head -n 10 || true

# Show interfaces connected to a snap
snap connections core 2>/dev/null | head -n 10 || true
```

`snap list` shows installed snaps, and `snap connections` shows which interfaces are connected. Interface connections are the snap equivalent of permissions; understanding them explains why an application can or cannot access a directory.

## Preparing Ubuntu for security labs

Before installing tools, take a snapshot and record a baseline. Add only the packages the exercise requires. If the lab uses a vulnerable application, run it on a separate VM on the same host-only network rather than on the analyst machine. Keep generated hashes, captures, and credentials in a dedicated folder and delete them when the exercise ends.

```bash
mkdir -p ~/lab_notes
{
  echo "kernel: $(uname -r)"
  echo "release: $(. /etc/os-release; echo $PRETTY_NAME)"
  echo "addresses:"; ip -brief address show
  echo "listeners:"; sudo ss -tunap
} > ~/lab_notes/baseline.txt 2>&1
wc -l ~/lab_notes/baseline.txt
```

The baseline is a compact evidence record. Repeating the same commands after an exercise and diffing the files shows what changed.

## Current status continued

Canonical supports standard releases for nine months and LTS releases for five years by default, with optional extension. Ubuntu Server remains one of the most widely deployed server systems, especially in cloud environments. Check the official release-cycle page for current supported versions and end-of-life dates.

## Summary and study path

Ubuntu is a Debian-based distribution with a predictable six-month release cycle, long-term support editions, and broad documentation. Its defaults favour safety: a locked root account, sudo for administration, AppArmor confinement, signed repositories, and optional automatic security updates. For labs, Ubuntu 24.04 LTS is a stable base and a realistic server target. Record the exact release, kernel package version, and enabled services before starting any exercise.

Continue with [[Debian]] for the shared foundation, [[Linux-Server-Environments]] for administration practice, and [[systemd]] for service management.

## References

- [Ubuntu documentation](https://documentation.ubuntu.com/) — Canonical, current. Accessed 2026-11-25.
- [Ubuntu release cycle and LTS](https://ubuntu.com/about/release-cycle) — Canonical, current. Accessed 2026-11-25.
- [Ubuntu Server guide](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
- [Ubuntu security documentation](https://ubuntu.com/security) — Canonical, current. Accessed 2026-11-25.
- [Debian documentation](https://www.debian.org/doc/) — Debian Project, current. Accessed 2026-11-25.
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/) — systemd project, current. Accessed 2026-11-25.
