---
title: Linux Distributions
aliases:
  - Distros
  - Linux distributions explained
tags:
  - linux
  - distributions
  - packaging
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Distributions

> [!info]+ Key idea
>
> A Linux distribution is a complete operating system built from the Linux kernel, GNU tools, and other software, assembled and maintained by a project or company. Distributions differ in package manager, release model, defaults, and support, not in the kernel they share.

## What a distribution actually is

A kernel alone does nothing a person can use. A distribution, often shortened to distro, combines the kernel with a bootloader, system libraries, command-line tools, graphical environment, device firmware, documentation, and a package manager. It also chooses default configurations, security policies, and a release schedule. In short, the distribution is the product a user installs; the kernel is one component inside it.

Because the kernel and most user-space tools are open source, anyone can assemble a distribution. That is why dozens exist, from general-purpose systems to specialist security editions. This note explains how to tell them apart so that you can choose the right one for a lab and understand the differences you will encounter on client systems. Detailed notes on specific distributions follow: [[Ubuntu]], [[Debian]], [[Arch-Linux]], [[Fedora]], [[Kali-Linux]], and [[Parrot-Security-OS]].

## The parts every distribution supplies

A distribution adds several layers around the kernel.

```mermaid
flowchart TD
    K["Linux kernel from kernel.org or a vendor fork"]
    FW["Firmware and device drivers"]
    LIB["C library such as glibc or musl"]
    CORE["Core utilities shell and basic tools"]
    PM["Package manager and repositories"]
    INIT["Init system and service manager"]
    DESK["Optional desktop environment"]
    APPS["Applications including security tools"]

    K --> FW --> LIB --> CORE --> PM --> INIT --> DESK --> APPS
```

The C library is the layer that most programs use to reach system calls. The init system is the first process started after boot and is responsible for launching services. The desktop environment is optional; servers usually omit it to reduce attack surface. These components are examined in [[System-Calls]], [[systemd]], and [[Init-Systems]].

## Two major families: Debian and Red Hat

Most widely used distributions descend from two families, distinguished largely by their package format and manager.

The Debian family uses the `.deb` package format and the dpkg tool, with Advanced Package Tool, known as APT, handling dependencies and repositories. Ubuntu is built on Debian, and so are Linux Mint, Pop! OS, and Kali Linux. Debian itself uses a community governance model with a constitution and elected maintainers.

The Red Hat family uses the `.rpm` package format. Red Hat Enterprise Linux is a commercial distribution with paid support. Fedora is its community-driven upstream, where new technology appears first. CentOS Stream tracks Fedora and feeds into RHEL. Rocky Linux and AlmaLinux are community rebuilds of RHEL after CentOS changed direction in 2020. SUSE Linux Enterprise and openSUSE form another RPM-based family using the Zypper package manager.

Outside these families, Arch Linux uses its own `pacman` package manager and a rolling release model, and Gentoo builds packages from source with Portage. Alpine Linux uses musl and BusyBox and is popular in containers because of its small size.

## Release models

Understanding the release model tells you how fresh the software is and how much testing it has received.

| Model | Meaning | Examples | Security implication |
|---|---|---|---|
| Fixed point release | A version is frozen and receives updates and backports for years | Debian Stable, Ubuntu LTS, RHEL | Predictable, well tested, but older tool versions |
| Rolling release | Packages update continuously without full upgrades | Arch Linux, Gentoo, openSUSE Tumbleweed | Newest software, but more chance of regression |
| Time-based release | A new version on a fixed schedule, supported for a period | Fedora, Ubuntu standard releases | Balanced freshness and stability |
| Security-focused derivative | Built on a parent distribution with specialist tooling | Kali Linux, Parrot Security OS | Tools preinstalled, defaults tuned for labs, not for servers |

Long-term support, abbreviated LTS, means a release receives security updates for an extended period, commonly five years for Ubuntu LTS and longer with optional extensions. For a learning lab, an LTS base or a dedicated security distribution is the usual choice.

## Package management in practice

Package managers install, remove, and update software from signed repositories. They resolve dependencies automatically and verify signatures, which is a key security control: software comes from a trusted source rather than a downloaded file of unknown origin.

```bash
# Debian and Ubuntu family
sudo apt update
sudo apt install nmap
sudo apt list --upgradable

# Fedora and RHEL family
sudo dnf update
sudo dnf install nmap

# Arch family
sudo pacman -Syu
sudo pacman -S nmap

# Verify which family and release you are on
cat /etc/os-release
lsb_release -a 2>/dev/null || true
```

The `apt update` command refreshes the list of available packages without installing anything. `apt install` downloads and installs a package and its dependencies. `apt list --upgradable` shows what could be updated. The `dnf` and `pacman` commands are the equivalents on their families, and `-Syu` on Arch synchronises repositories and upgrades the whole system at once, which is important because partial upgrades are unsupported there. Reading `/etc/os-release` is the reliable cross-distribution way to identify the system.

> [!warning]+ Never mix package managers
>
> Installing a `.deb` with `dpkg`, an `.rpm` with `rpm`, or a package from an unrelated distribution can break dependencies and security updates. Use the distribution's own repositories wherever possible. In a lab, take a snapshot before adding third-party repositories.

## Choosing a distribution for security work

Different tasks favour different bases.

- A general learning VM: Ubuntu LTS or Debian Stable, because documentation is abundant and updates are predictable.
- An offensive-security lab: Kali Linux or Parrot Security OS, because hundreds of tools are preinstalled and configured. These are discussed in [[Kali-Linux]] and [[Parrot-Security-OS]].
- A server hardening exercise: Debian, Ubuntu Server, Rocky Linux, or Fedora Server, because they represent real deployment targets.
- A minimal or container target: Alpine Linux, because its small size makes each component easy to inspect.
- A cutting-edge test bed: Arch Linux or Fedora, when you need the newest kernel or tool version.

> [!important]+ Security distributions are not general-purpose servers
>
> Security-focused distributions often ship with default credentials, permissive services, and tools intended for testing. They are excellent for authorized labs and unsafe as internet-facing servers. Use a standard distribution for anything that must be exposed.

## Current project status

Distribution status changes, so verify before relying on a claim. As of late 2026, Debian, Ubuntu, Fedora, Arch Linux, and their derivatives are actively maintained with regular releases. Kali Linux and Parrot Security OS publish frequent rolling updates. The CentOS Linux project ended its traditional stable releases in 2021, replaced by CentOS Stream; Rocky Linux and AlmaLinux continue as RHEL-compatible rebuilds. Any note that names a version should state it, because command syntax and default tools shift between releases. This textbook assumes Ubuntu 24.04 and Kali 2025.x where a specific version matters.

## Security analysis of the distribution choice

The distribution determines the default security posture: which firewall is active, how mandatory access control is configured, how quickly patches arrive, and which compilers and interpreters are present. A general-purpose desktop with a browser, compiler, and scripting languages has a larger attack surface than a minimal server. Conversely, a security distribution's preinstalled tools can be turned against it if it is exposed. When assessing a system, record the distribution and version first, because that fact shapes every later decision about hardening and exploit selection.

## Practical verification and troubleshooting

```bash
# Identify distribution and version reliably
cat /etc/os-release

# Show package manager and installed package count
command -v apt || command -v dnf || command -v pacman

# Verify a package's origin and signature policy
apt-cache policy nmap 2>/dev/null

# Check for updates without applying them
apt-get -s upgrade 2>/dev/null | tail -n 5
```

The `command -v` checks locate whichever package manager exists. `apt-cache policy` shows the candidate version and the repository it comes from, which helps detect untrusted third-party sources. `apt-get -s upgrade` simulates an upgrade and prints what would happen; the `-s` flag means simulate and makes the command read-only. Common errors include stale repository lists, which `apt update` fixes, and GPG key failures, which indicate a repository signing problem that should be investigated rather than bypassed.

## Related notes

See [[Linux-Kernel]] for the shared core, [[Open-Source-Software]] for licensing, [[Linux-Security-Distributions]] for the specialist category, and the individual distribution notes listed above. Cross-domain hardening guidance belongs in `02-System-Security/`.

## How a distribution is assembled

Understanding the build process makes the differences between distributions much clearer. A distribution project does not usually write the kernel, the compiler, or the shell from scratch. It selects versions of upstream components, patches them, packages them, signs the packages, writes installer and configuration defaults, and publishes repositories that deliver updates.

The pipeline looks roughly like this. Upstream projects release source code. Distribution packagers create recipes describing how to build and install each piece, list dependencies, and define service units and default configuration. Build infrastructure compiles everything for each supported architecture. Packages are signed and placed in repositories. An installer combines a kernel, an initial RAM filesystem, and a base set of packages into an image. After installation, the package manager keeps the system current from the repositories.

This explains why two distributions can run the same kernel and the same tools yet behave differently. They may choose different defaults, different init configurations, different compiler flags, and different patch sets. It also explains why security advisories name both an upstream component and a distribution: the upstream fix must be integrated and shipped by each distribution.

## Repository structure and trust

Repositories are more than download directories. They contain signed metadata listing packages, versions, dependencies, and checksums. The package manager verifies signatures before installing, which prevents a compromised mirror from delivering modified software. Debian family systems separate main, contrib, and non-free components according to free-software policy; Fedora and RHEL family systems use base and update repositories; security updates are delivered through dedicated channels.

```bash
# Show configured repositories on a Debian family system
grep -Rh '^deb ' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null | head -n 10

# Show configured repositories on a Fedora family system
dnf repolist 2>/dev/null | head -n 10

# Show package architecture and origin
dpkg --print-architecture
apt-cache policy bash 2>/dev/null | head -n 8
```

`grep` reads the source list on Debian family systems, while `dnf repolist` does the equivalent on Fedora family systems. `dpkg --print-architecture` shows which binary format the system expects. `apt-cache policy` shows the candidate version and repository. Checking these before installing a tool tells you whether it comes from a trusted source.

> [!warning]+ Third-party repositories
>
> Adding an unofficial repository gives its maintainer control over software installed as root. Investigate the source, verify signing keys through an independent channel, and avoid enabling such repositories on a machine that holds real data.

## Fixed release versus rolling release in practice

The choice between release models shows up in daily work. On a fixed release, a security fix may be backported: the maintainer applies the fix to an older version rather than upgrading to the latest upstream release. Version strings therefore stay old while the code is patched. On a rolling release, the new upstream version arrives directly, which is faster but can change behaviour.

For a lab, a fixed release is predictable; commands in a textbook keep working. For testing the newest feature, a rolling release is better. Mixing the two models on one system by adding repositories from a different release usually breaks dependencies and is a common cause of failed upgrades.

## Choosing a base for different lab roles

The table extends the earlier guidance with concrete scenarios.

| Lab role | Suggested base | Reason |
|---|---|---|
| First Linux course | Ubuntu 24.04 LTS | Abundant documentation, predictable behaviour |
| Reproducing production servers | Debian Stable or Rocky Linux | Matches common real deployments |
| Offensive tool practice | Kali Linux 2025.x | Tools preinstalled and organised |
| Minimal container target | Alpine Linux | Small surface, easy to inspect |
| Kernel feature testing | Fedora or Arch Linux | New kernel and toolchain |
| Security monitoring platform | Security Onion | Purpose-built for detection |

Whatever the base, isolate it on a host-only network, take a snapshot, and record the distribution and version before starting.

## Verification and integrity checks

Package managers can verify installed files against the metadata recorded at install time. This detects accidental corruption and many tampering attempts.

```bash
# Verify all Debian family packages and show changed files
dpkg -V 2>/dev/null | head -n 20

# Verify a single RPM family package
rpm -V bash 2>/dev/null | head -n 20

# List files owned by a package for comparison
dpkg -L bash 2>/dev/null | head -n 10
```

`dpkg -V` and `rpm -V` report files whose size, checksum, permissions, or other attributes differ from the package record. Output means the file changed; you must decide whether that change is legitimate. In a lab, run this on a clean VM and save the result, then compare after an exercise. This is a simple but effective integrity check.

## Troubleshooting distribution problems

Common failures include stale repository lists, expired signing keys, broken dependencies after mixing sources, and end-of-life releases whose repositories have moved. Each has a characteristic message. A stale list is fixed with `apt update` or `dnf check-update`. An expired key requires obtaining the new key from the vendor through a trusted channel, not disabling verification. Broken dependencies require removing the conflicting source. An end-of-life release must be upgraded or its archives reconfigured.

When diagnosing, first identify the distribution and version with `cat /etc/os-release`, then identify the package manager and its repositories. Guessing commands from another family wastes time and can make the problem worse.

## Related notes continued

See [[Ubuntu]], [[Debian]], [[Arch-Linux]], [[Fedora]], [[Kali-Linux]], and [[Parrot-Security-OS]] for individual distributions, and [[Linux-Security-Distributions]] for the specialist category.

## Packaging formats in more detail

The choice of package format shapes daily administration. A `.deb` package is an archive containing data files and control metadata, handled by `dpkg` with APT resolving dependencies. An `.rpm` package carries its own header and payload, handled by `rpm` with DNF resolving dependencies. Both formats support pre-install and post-install scripts, which run with root privileges during package operations. Those scripts are a security consideration because a compromised package can execute code at install time.

Package metadata records the version, architecture, licence, maintainer, dependencies, and a checksum for each file. This is what enables integrity verification and dependency resolution. When you install a tool, the package manager checks signatures, unpacks files to their recorded paths, runs scripts, and updates the database. Understanding this sequence explains why a manual copy of a binary into `/usr/bin` is not the same as installing a package: the system has no record of it, cannot update it, and cannot verify it.


## Distribution lifecycle and end of life

Every distribution has a lifecycle. A release is published, receives updates and security fixes for a defined period, then reaches end of life when updates stop. Continuing to run an end-of-life release means known vulnerabilities will never be patched by the vendor. Checking support dates is therefore a security task, not merely administrative housekeeping.

```bash
# Ubuntu releases and end-of-life dates are published by Canonical
# Record the local release so you can compare against the vendor calendar
cat /etc/os-release

# Debian release information
cat /etc/debian_version 2>/dev/null || true
```

Compare the local release with the vendor's published schedule. For an LTS release, note both the standard support date and the extended support option. Plan upgrades well before the deadline, and test them in a snapshot first.

## References

- [Debian: About Debian](https://www.debian.org/intro/about) — Debian Project, current. Accessed 2026-11-25.
- [Ubuntu documentation](https://help.ubuntu.com/) — Canonical, current. Accessed 2026-11-25.
- [Fedora Project documentation](https://docs.fedoraproject.org/) — Fedora Project, current. Accessed 2026-11-25.
- [Arch Wiki: Arch Linux](https://wiki.archlinux.org/title/Arch_Linux) — Arch Linux community, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux documentation](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
- [DistroWatch](https://distrowatch.com/) — Ladislav Bodnar and contributors, current. Accessed 2026-11-25.
- [Linux Foundation: About Linux](https://www.linuxfoundation.org/) — Linux Foundation, current. Accessed 2026-11-25.
