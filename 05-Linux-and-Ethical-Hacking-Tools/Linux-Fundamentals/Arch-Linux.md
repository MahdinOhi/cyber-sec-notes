---
title: Arch Linux
aliases:
  - Arch
  - Arch Linux overview
tags:
  - linux
  - distribution
  - rolling-release
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Arch Linux

> [!info]+ Key idea
>
> Arch Linux is a lightweight, do-it-yourself, rolling-release distribution that installs a minimal base and lets the user build the system upward. Its documentation and packaging model teach Linux internals well, but it demands regular maintenance and careful upgrades.

## Overview and philosophy

Arch Linux was founded by Judd Vinet in 2002 and is now maintained by a community of contributors. Its design follows the KISS principle, meaning "keep it simple, stupid," interpreted as simplicity from the user's perspective: minimal defaults, no unnecessary graphical configuration tools, and plain text configuration files. Arch installs a small base and expects the user to choose components. This makes it an excellent teaching distribution because nothing is hidden.

Arch uses its own package manager, pacman, and a rolling release model, so there is no separate version number; a current image plus a full upgrade produces the current system. Packages track upstream closely, so software is fresh. The Arch Wiki is widely regarded as one of the best Linux references, even for users of other distributions.

## Rolling release and partial upgrade risk

A rolling release receives continuous updates instead of periodic full versions. The benefit is current software without reinstalling. The cost is that the system must be updated regularly and consistently. Arch does not support partial upgrades: you must not update some packages while leaving others behind, because libraries and binaries can become incompatible. The standard command `pacman -Syu` synchronises the repository database and upgrades everything at once.

> [!warning]+ Upgrade rule
>
> Always run a full `pacman -Syu` before installing a new package on a system that has not been updated recently. Read the Arch news page before upgrading, because some updates require manual intervention. Skipping this is the most common cause of a broken Arch system.

## Installation and basics

Arch installs from a live ISO using a text-based installer. The user partitions the disk, creates filesystems, mounts them, selects packages, installs a bootloader, and configures the network. This manual process is educational: it forces familiarity with the boot process, filesystems, and package groups that other distributions automate.

```bash
# Confirm there is no fixed version number and show kernel
cat /etc/os-release
uname -r

# Full system upgrade, then install a tool
sudo pacman -Syu
sudo pacman -S nmap

# Query package information and the file list
pacman -Qi nmap | head -n 12
pacman -Ql nmap | head -n 10
```

`pacman -Syu` synchronises and upgrades the whole system. `pacman -S nmap` installs a package and dependencies. `pacman -Qi` shows installed package information and `pacman -Ql` lists files owned by the package. The absence of a distribution version in `/etc/os-release` is typical of a rolling release; the kernel version and package versions are the meaningful numbers.

## The Arch User Repository

The Arch User Repository, abbreviated AUR, is a community collection of build scripts called PKGBUILDs that compile or package software not in the official repositories. It greatly extends available software but is untrusted user content. Building an AUR package means executing a shell script as the user, so review it first.

> [!important]+ AUR safety
>
> Treat AUR packages as untrusted code. Read the PKGBUILD, check the maintainer and votes, and build in a disposable VM. Prefer official repository packages whenever available. In a security lab, never build an AUR package on a machine that holds real data.

## Service management and configuration

Arch uses systemd. Configuration is plain text under `/etc`, and the Arch Wiki documents each file. Networking can be managed by `systemd-networkd` or NetworkManager. This transparency is valuable for learning because you can inspect exactly what the system does.

```bash
# Check failing services
systemctl --failed

# Show enabled services
systemctl list-unit-files --state=enabled | head -n 15

# Read recent journal entries
journalctl -b -n 20 --no-pager
```

`systemctl --failed` lists units that failed. `list-unit-files --state=enabled` shows services configured to start at boot. `journalctl -b -n 20` shows recent entries from the current boot. These are read-only checks useful after an upgrade.

## Security analysis

Arch's minimal base is a security advantage: fewer installed services mean a smaller attack surface. Its rolling model is a mixed picture. Security fixes arrive quickly, but frequent changes can introduce regressions. Because the user assembles the system, security depends heavily on that user's knowledge; there is no default hardened profile to rely on.

For lab work, Arch is useful when you need the newest kernel or tool version, or when you want to understand exactly which components make up a system. It is less convenient as a stable assessment platform than Ubuntu LTS or Kali. When using it, enable a firewall, keep the system updated, use sudo rather than working as root, and audit installed AUR packages.

## Advanced use and derived distributions

Several projects use Arch as a base, including BlackArch for security tooling and Manjaro for a friendlier desktop experience. Containers and minimal Arch images are common because the base is small. This makes Arch a good platform for studying how a distribution is assembled and for building reproducible lab images from a script.

## Troubleshooting

Common problems after an upgrade include a broken graphics driver, a package conflict, or a kernel that does not boot. Because Arch keeps older kernel versions in the boot menu when the linux package is used, you can often boot an older kernel and repair the system. The Arch Wiki and the installation guide are the first sources to consult. Recovering from a failed upgrade is a valuable exercise in understanding dependencies and boot.

## Current status

Arch Linux is actively maintained with continuous package updates and periodic installation images. There is no version number to track; the current image plus `pacman -Syu` defines the system state. Check archlinux.org and the Arch Wiki for current guidance.

## Related notes

See [[Linux-Distributions]], [[Linux-Security-Distributions]], [[Kali-Linux]], [[Debian]], and [[Linux-Boot-Process]] for the boot steps that Arch's manual installer exposes.

## The manual installation as a learning exercise

Arch's text-based installer asks you to partition a disk, create filesystems, mount them, choose packages, install a bootloader, and configure the network. This is deliberately manual, and doing it once in a virtual machine teaches more about boot and storage than many hours of reading. Each question corresponds to a concept from this module: partitioning and filesystems relate to the VFS, mounting builds the single directory tree, bootloader installation relates to the boot sequence, and package selection determines the attack surface.

A typical sequence is to create an EFI system partition and a root partition, format them, mount the root at `/mnt` and the EFI partition at `/mnt/boot`, install a base set of packages, generate an initial RAM filesystem, write the bootloader configuration, and reboot. The Arch Wiki documents every step and explains alternatives. Use a disposable VM and follow the current guide rather than an old tutorial, because commands change.

```bash
# After installation, confirm the layout you created
findmnt -o TARGET,SOURCE,FSTYPE | head -n 15
cat /proc/cmdline
ls /boot | head -n 10
```

`findmnt` shows how filesystems were attached, `/proc/cmdline` shows the boot parameters, and listing `/boot` shows the bootloader files and kernel image. Together they confirm that the manual steps produced a working system.

## pacman internals and database

pacman stores package metadata in a local database under `/var/lib/pacman/local`. Each installed package has a directory containing a description file with version, dependencies, file list, and install scripts. This is why `pacman -Q` can answer questions without contacting a repository, and why manually deleting a file does not update the database.

```bash
# Query the local database
pacman -Q | wc -l
pacman -Qi bash 2>/dev/null | head -n 12
pacman -Ql bash 2>/dev/null | head -n 10

# Check for files not owned by any package in a directory
pacman -Qo /bin/ls 2>/dev/null
```

`pacman -Q` lists installed packages, `-Qi` shows information, `-Ql` lists owned files, and `-Qo` identifies which package owns a path. A file owned by no package may be a local modification or an artefact worth investigating on a hardened system.

## System maintenance routine

A rolling system stays healthy when maintained regularly. A sensible routine is to read the Arch news page, take a snapshot, run a full upgrade, review any manual intervention notes, and verify that tools still work. Skipping the news is the most common cause of breakage, because some updates require configuration changes that the package manager cannot perform automatically.

```bash
sudo pacman -Syu
pacman -Qdt 2>/dev/null | head -n 15
```

`pacman -Qdt` lists orphaned packages that were installed as dependencies but are no longer required. Removing them is optional and should be reviewed rather than automated blindly, because a package you want may appear in the list.

## Security analysis continued

Arch's minimal base reduces attack surface, and its rolling model delivers fixes quickly. The risks are that frequent changes can introduce regressions and that security depends on the user's configuration choices. There is no default hardened profile to rely on. A lab using Arch should still enable a firewall, use sudo rather than working as root, keep the system updated, and audit AUR packages carefully.

For learning, Arch is excellent because it exposes the machinery that other distributions hide. You see which packages provide which services, how the bootloader is configured, and how init is enabled. That transparency is exactly what a security student needs when studying boot, persistence, and privilege boundaries.

## Troubleshooting continued

A failed upgrade can leave a system unbootable. Because Arch keeps the previous kernel in the boot menu when the standard kernel package is used, booting an older kernel and repairing the configuration often works. Package conflicts usually require reading the detailed error and choosing which package to remove, rather than forcing installation. Repository errors after a long pause are resolved by refreshing the database and reading the news for changes. The Arch Wiki is the first source to consult, followed by the package manager's own output.

## Current status continued

Arch Linux is actively maintained with continuous package updates and periodic installation images. There is no fixed version number; the current image plus a full upgrade defines the system. Check archlinux.org and the Arch Wiki for current guidance before installing or upgrading.

## Packages, AUR and the trust boundary

The official Arch repositories are curated by trusted maintainers, while the Arch User Repository contains build scripts submitted by users. The distinction is a trust boundary. An AUR package is not a binary distributed by the project; it is a recipe that executes on your machine when built. A malicious recipe can read your files, install a backdoor, or modify your system with your own privileges. Reviewing a PKGBUILD is therefore a security skill, not an optional nicety.

```bash
# Inspect the fields of a PKGBUILD before building anything
# Example fields: pkgname, pkgver, source, sha256sums, build, package
grep -E '^(pkgname|pkgver|source|sha256sums|build|package)' ./PKGBUILD 2>/dev/null | head -n 20

# Show what a package would install without installing it
pacman -Ql bash 2>/dev/null | head -n 10
```

Read the `source` array to see where files come from and the checksums to see how they are verified. Read the `build` and `package` functions to see what commands run. Build in a disposable VM and avoid using AUR packages on a machine that holds real data.

## Networking and service configuration

Arch uses systemd and, by default, systemd-networkd or NetworkManager depending on the installation. Configuration is plain text under `/etc/systemd/network` or through NetworkManager profiles. Because there is no proprietary configuration tool hiding the details, learning Arch networking teaches how names, addresses, routes, and DNS fit together.

```bash
ip -brief address show
ip route
resolvectl status 2>/dev/null | head -n 15 || true
systemctl list-unit-files --state=enabled --no-pager | head -n 15
```

`ip` shows addresses and routes, `resolvectl` shows DNS configuration, and the unit list shows enabled services. A host-only lab interface should have a private address and no default route through it. These checks are read-only.

## Rolling upgrades and incident recovery

The discipline of a rolling release is regular, complete upgrades. A partial upgrade, where some packages are updated and others are left behind, is unsupported because libraries and binaries can become incompatible. If an upgrade fails, the recovery path is usually to boot an older kernel, read the upgrade notes, and complete the missing steps. Because Arch exposes the whole process, a failed upgrade is a good lesson in dependencies.

```bash
# Before upgrading, capture the current state
pacman -Q > ~/arch_package_baseline.txt
uname -r > ~/arch_kernel_baseline.txt
wc -l ~/arch_package_baseline.txt
```

Saving a package list before an upgrade lets you see what changed. In a lab, take a VM snapshot as well; a snapshot is faster to restore than a package-level repair.

## Security analysis continued

Arch's minimal base is an advantage, but the project expects an informed user. There is no default hardened profile, no enabled firewall to rely on, and no automatic security policy beyond what you configure. A lab VM should still get a firewall, key-based SSH, a non-root administrative user, and regular upgrades. Because AUR is untrusted code, restrict it to disposable environments.

For studying operating systems, Arch is unusually instructive. The manual installer shows the boot chain, pacman shows package ownership and dependencies, and plain-text configuration shows exactly which settings take effect. Those insights transfer to every other distribution even if you never run Arch in production.

## Current status continued

Arch Linux is actively maintained with continuous package updates and periodic installation images. It has no version number to track; the current image plus a full upgrade defines the system. Check archlinux.org and the Arch Wiki for current installation and upgrade guidance.

## Summary and study path

Arch Linux is a minimal, rolling, do-it-yourself distribution. Its manual installation and plain-text configuration expose the boot chain, package management, and service setup that other distributions automate. The KISS philosophy produces a transparent system, but it places responsibility on the user: perform full upgrades, read the news, review AUR packages, and configure your own firewall and hardening. For a security student, that transparency is a teaching advantage.

Continue with [[Linux-Boot-Process]] to understand the steps the installer exposes, and [[Linux-Distributions]] to compare release models.

## Verification checklist

Before you rely on an Arch system for any exercise, verify the essentials. Confirm the release model by noting that `/etc/os-release` has no version number. Confirm the kernel release, the architecture, the package manager, the enabled services, and the network address. Record these values so a later change is visible.

```bash
cat /etc/os-release
uname -a
command -v pacman
systemctl list-unit-files --state=enabled --no-pager | head -n 10
ip -brief address show
```

A common mistake is assuming that an Arch system behaves like Ubuntu because both run systemd and use similar desktop tools. Paths, defaults, and package availability differ. Another is skipping the Arch news before an upgrade, which is the fastest way to break a rolling system. Use a snapshot, perform full upgrades, and keep AUR activity in a disposable VM.

## Study path

The transparency of Arch makes it a useful companion to the internals notes in this module. See [[Linux-Boot-Process]] for the stages its installer asks you to configure, [[Linux-Distributions]] for release models, and [[systemd]] for the service layer.

## References

- [Arch Linux official site](https://archlinux.org/) — Arch Linux team, current. Accessed 2026-11-25.
- [Arch Wiki: Installation guide](https://wiki.archlinux.org/title/Installation_guide) — Arch Linux community, current. Accessed 2026-11-25.
- [Arch Wiki: pacman](https://wiki.archlinux.org/title/Pacman) — Arch Linux community, current. Accessed 2026-11-25.
- [Arch User Repository](https://aur.archlinux.org/) — Arch Linux community, current. Accessed 2026-11-25.
- [systemd documentation](https://www.freedesktop.org/software/systemd/man/) — systemd project, current. Accessed 2026-11-25.
- [BlackArch Linux](https://blackarch.org/) — BlackArch team, current. Accessed 2026-11-25.
