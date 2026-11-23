---
title: Kernel Updates
aliases:
  - Patching the Operating System Kernel
  - Live Kernel Patching
  - kpatch and kGraft
tags:
  - system-security
  - patch-management
  - kernel
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Kernel Updates

> [!info]+ Key idea
>
> A kernel update fixes the core of the operating system, but most fixes only take effect after a reboot. Live patching can apply some fixes without a reboot, at the cost of complexity and limits on which changes are possible.

## Why kernel updates are special

The kernel is the core program of an operating system. It manages processes, memory, filesystems, networking, and access to hardware. Every application depends on it. A vulnerability in the kernel can allow an attacker to escalate privileges, escape a container, or read memory belonging to other processes, which makes kernel patches high priority.

Kernel updates differ from ordinary package updates in three ways:

1. The code that matters is the code currently running in memory. Installing a new kernel package does not replace the running kernel; it stages a new one for the next boot.
2. Third-party modules and drivers must be compatible with the new kernel. A mismatch can prevent the system from booting or break hardware.
3. The kernel is a single point of failure. A bad update can leave the system unable to start, so rollback planning is essential.

> [!important]+ Installed is not running
>
> After a kernel package upgrade, `rpm -q kernel` or `dpkg -l linux-image-*` may show the new version, but `uname -r` still shows the old one until the system reboots. Verification must check both, and the vulnerability is not fixed on the running system until the reboot happens.

## Kernel packages and how they are installed

On Debian and Ubuntu, kernels are installed as `linux-image-<version>` packages together with headers and sometimes a `linux-modules` package. The package manager keeps several kernels installed so one can be selected at boot if the newest fails.

```bash
# Ubuntu: list installed kernel images (illustrative)
dpkg -l 'linux-image-*' | grep '^ii'
# ii  linux-image-6.8.0-45-generic 6.8.0-45 amd64 Linux kernel image
# ii  linux-image-6.8.0-44-generic 6.8.0-44 amd64 Linux kernel image
```

On RHEL-family systems, kernels are RPM packages and the bootloader can boot an older installed kernel:

```bash
# Rocky Linux 9: list installed kernels (illustrative)
rpm -q kernel
# kernel-5.14.0-427.el9.x86_64
# kernel-5.14.0-284.el9.x86_64
```

The presence of the previous kernel is a built-in rollback mechanism: if the new kernel fails, select the older one in the bootloader menu. This is why administrators should not remove the last known-good kernel immediately after an upgrade; keep it until the new kernel has proven stable.

A routine update installs the new kernel:

```bash
# Ubuntu: upgrade includes a new kernel if available (illustrative)
sudo apt upgrade -y

# RHEL family: security upgrade may include a kernel (illustrative)
sudo dnf upgrade --security -y
```

Afterwards, check `uname -r` and plan a reboot in a maintenance window. Services such as `kdump` and tools such as `grubby` or `update-grub` manage the bootloader entries; normally the package manager updates them automatically.

## Reboot requirements

Most kernel security fixes require a reboot because the vulnerable code is already loaded in memory. A kernel patch that is installed but not active provides no protection. Organisations therefore track pending reboots as part of compliance.

```bash
# Check running kernel versus newest installed (illustrative)
uname -r
# 6.8.0-44-generic
dpkg -l 'linux-image-*' | grep '^ii' | tail -n 1
# ii  linux-image-6.8.0-45-generic 6.8.0-45 amd64 ...
```

The difference between the two versions shows that a reboot is pending. Some distributions provide a helper file, such as `/var/run/reboot-required` on Ubuntu, that package installation creates when a restart is needed.

```bash
# Ubuntu: check for reboot-required marker (illustrative)
test -f /var/run/reboot-required && echo "reboot needed" || echo "no reboot needed"
# reboot needed
```

Reboots affect availability, so they are scheduled. Clustering, load balancing, and live migration can reduce the impact. In a lab, simply reboot and confirm the new kernel is active.

## Live patching

Live patching (also called hotpatching or kernel live patching) applies a fix to a running kernel without a reboot. It is valuable for systems where reboots are expensive, such as large database servers or systems with strict availability requirements.

The basic idea is to replace the affected kernel function with a corrected version while the system keeps running. A live patch module contains the replacement code and metadata describing which function to redirect. When loaded, calls to the old function are redirected to the new one.

```mermaid
flowchart LR
    A["Vendor releases live patch for a CVE"] --> B["Load patch module into running kernel"]
    B --> C["Redirect calls from vulnerable function to fixed function"]
    C --> D["System stays up and remains protected"]
    D --> E["Eventual reboot applies the permanent package fix"]
```

The diagram shows that live patching is a bridge, not a permanent replacement. The underlying package still needs to be updated and the system eventually rebooted so the running kernel matches the installed one.

### kpatch and kGraft

Two well-known implementations come from major Linux vendors.

- kpatch, from Red Hat, uses a loadable kernel module to replace functions. It builds a patch from a source diff and applies it to a running kernel.
- kGraft, from SUSE, takes a similar approach with its own consistency model for switching functions safely.
- Canonical Livepatch service provides live kernel patches for Ubuntu, using the upstream livepatch infrastructure.

```bash
# Ubuntu: check Canonical Livepatch status (illustrative)
sudo canonical-livepatch status
# client version: 9.8.5
# fully supported kernel: 6.8.0-45-generic
# patch status: Applied
```

This command requires the `canonical-livepatch` daemon to be installed and attached with a token. It reports whether the running kernel is supported and whether patches are applied. Do not invent or reuse tokens; obtain them through the official service.

On RHEL, live patching is offered through Red Hat's kernel live patching support for eligible subscriptions. The general workflow is to enable the service, install the patch module for the relevant CVE, and confirm it is loaded.

### Limits of live patching

Live patching is powerful but cannot fix everything.

- Not every kernel change is patchable. Changes to data structures, scheduling, or core memory management may be too complex to apply safely.
- The running kernel must be exactly the supported build for which the patch was produced.
- Live patches are cumulative and must be managed; an inconsistent set can cause problems.
- A reboot is still needed eventually to align the running kernel with the installed package.
- Live patching adds a component that itself must be monitored and updated.

> [!note]+ Live patching does not replace the reboot plan
>
> Treat it as a way to extend the time until the next convenient reboot, not as a way to avoid reboots forever. Systems that are never rebooted accumulate other problems: stale modules, deferred userspace updates, and unverified recovery paths.

## ABI concerns

ABI stands for Application Binary Interface, the low-level contract between compiled programs and the kernel or libraries they use. Kernel updates can affect the ABI in two areas.

- Kernel modules: a third-party driver compiled for one kernel version may not load on another because internal kernel interfaces change. This is why proprietary drivers, such as some graphics or storage drivers, can break after a kernel update.
- Userspace interfaces: the kernel's stable system call interface rarely changes in incompatible ways, but some subsystems expose evolving interfaces that tooling depends on.

Distribution kernels usually keep a stable ABI for the life of a release by backporting fixes without changing interfaces. RHEL, for example, emphasises ABI stability for kernel updates within a major release, which is why its kernel version strings contain many update suffixes. This stability is a major reason enterprises prefer distribution kernels over mainline kernels.

Practical implications:

- Test third-party drivers and kernel modules in the test environment before a kernel update.
- Rebuild out-of-tree modules (modules not shipped with the kernel) for the new kernel headers.
- Check that security tools that hook the kernel, such as some EDR agents (Module 6), support the new kernel version before deployment.
- On systems using DKMS (Dynamic Kernel Module Support), confirm that modules rebuild successfully after the new kernel is installed.

```bash
# Check DKMS module status after a kernel update (illustrative)
dkms status
# examplemodule, 1.2, 6.8.0-45-generic, x86_64: installed
```

`dkms status` shows whether third-party modules were rebuilt for each installed kernel. A module that is not installed for the new kernel is a warning sign.

## Verification and rollback

Verification has three parts: the new package is installed, the new kernel is running after reboot, and services and drivers are healthy.

```bash
# Illustrative: confirm installed and running kernel agree
rpm -q kernel | sort -V | tail -n 1
# kernel-5.14.0-427.el9.x86_64
uname -r
# 5.14.0-427.el9.x86_64
```

Rollback options include selecting the previous kernel in the bootloader, removing the new kernel package, or restoring a snapshot. Because a kernel that fails to boot can make the system inaccessible, the boot menu and any recovery entry should be verified before the update, especially on remote machines where physical console access is difficult.

> [!warning]+ Test the boot path on remote systems
>
> A kernel update on a remote server can leave it unbootable with no easy console access. Use out-of-band management, confirm bootloader entries, and keep a known-good kernel available.

## Summary

Kernel updates fix the core of the operating system and are high priority, but they take effect only after a reboot. Package managers install a new kernel alongside the old one, which provides a rollback path through the bootloader. Live patching with tools such as kpatch, kGraft, or Canonical Livepatch can apply some fixes without a reboot, but only for supported kernel builds and only as a temporary bridge. ABI and third-party module compatibility must be tested, and verification must confirm both the installed and the running kernel versions.

## References

- [Linux Kernel Live Patching documentation](https://www.kernel.org/doc/html/latest/livepatch/) — The Linux Kernel documentation, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Kernel live patching](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/index) — Red Hat, current. Accessed 2026-11-23.
- [Canonical Livepatch Service](https://ubuntu.com/security/livepatch) — Canonical, current. Accessed 2026-11-23.
- [Debian Kernel Handbook](https://kernel-team.pages.debian.net/kernel-handbook/) — Debian Kernel Team, current. Accessed 2026-11-23.
