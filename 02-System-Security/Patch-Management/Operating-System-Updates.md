---
title: Operating System Updates
aliases:
  - OS Updates and Upgrades
  - Minor vs Major Upgrades
  - In-Place Operating System Upgrade
tags:
  - system-security
  - patch-management
  - operating-system
  - upgrades
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Operating System Updates

> [!info]+ Key idea
>
> Operating system updates range from small, frequent package fixes to major version upgrades that change the whole system. Minor updates are routine patching; major upgrades are projects with their own planning, testing, and rollback.

## Two very different kinds of change

The word "update" covers two activities that differ greatly in risk.

- Minor updates (also called point updates, cumulative updates, or patch-level updates) replace individual components with fixed versions while keeping the same operating system release. They are frequent, relatively small, and suitable for the normal patch cycle.
- Major upgrades (also called release upgrades, feature updates, or in-place upgrades) move the system to a new operating system release, such as Ubuntu 22.04 LTS to 24.04 LTS, RHEL 8 to RHEL 9, or Windows 11 22H2 to 24H2. They change many components, can take a long time, and carry significant compatibility risk.

Confusing the two is a common source of trouble. An administrator who runs a routine update command expecting small fixes may accidentally trigger a release upgrade; conversely, an organisation may postpone a major upgrade for so long that it loses security support.

> [!note]+ Version and build
>
> Throughout this note, "version" refers to the operating system release (for example Ubuntu 24.04 or Windows 11 23H2) and "build" to the specific compiled image. A minor update changes packages inside a release; a major upgrade changes the release itself.

## Linux update mechanisms

### Debian and Ubuntu

Debian and Ubuntu use APT with a layered model:

- Security updates fix vulnerabilities and come from a dedicated security repository (`noble-security` on Ubuntu 24.04).
- Updates fix bugs and come from the updates repository (`noble-updates`).
- Backports provide newer versions of selected software from a later release, compiled for the current one.

A routine update refreshes metadata and upgrades installed packages without changing the release:

```bash
# Ubuntu 24.04 LTS: routine update (illustrative)
sudo apt update
sudo apt upgrade -y
```

`apt upgrade` will not add or remove packages. If a fix requires a dependency change, it is held back. `apt full-upgrade` (formerly `dist-upgrade`) allows packages to be added or removed to resolve dependencies; it is more powerful and must be reviewed carefully with `--simulate` before use.

Security updates can be applied narrowly. On Ubuntu, the `unattended-upgrades` package can automatically apply updates from the security pocket; see [[Linux-APT]].

A release upgrade is a different operation, performed with `do-release-upgrade` on Ubuntu or by editing sources and using `apt full-upgrade` on Debian:

```bash
# Ubuntu: start a release upgrade (illustrative; use only in a lab)
sudo do-release-upgrade
```

This tool checks prerequisites, updates repositories to the new release, performs a large upgrade, and may ask about configuration file changes. It can take a long time, requires a reboot, and should be preceded by a full backup. Running it in a production environment without a rehearsal in a lab is a serious mistake.

### RHEL, Rocky Linux, and Fedora

RHEL-family systems use DNF with a similar distinction:

- `dnf upgrade` applies newer packages within the current release.
- `dnf upgrade --security` limits the change to security fixes.
- A major version upgrade, for example RHEL 8 to 9, uses dedicated tooling such as Leapp on RHEL or `dnf system-upgrade` on Fedora.

```bash
# Rocky Linux 9: routine security update (illustrative)
sudo dnf upgrade --security -y
```

Major RHEL upgrades are called in-place upgrades and are performed with the Leapp utility, which checks for known incompatibilities before proceeding. They demand careful planning, application compatibility checks, and a full backup. Fedora, with its shorter lifecycle, uses `dnf system-upgrade download` followed by `dnf system-upgrade reboot`.

> [!warning]+ Check support status before planning
>
> Major upgrades are often forced by end-of-support dates. See [[End-of-Life-Systems]] for how vendor lifecycles drive upgrade timing and what options exist when a system cannot be upgraded.

## Windows update mechanisms

Windows delivers updates through several channels, collectively known as Windows as a service.

- Quality updates: monthly cumulative updates that include security and reliability fixes. They are cumulative, meaning each one includes all previous fixes, so installing the latest also covers older CVEs.
- Feature updates: typically twice-yearly upgrades that add features and move the system to a new version, such as Windows 11 23H2 to 24H2.
- Out-of-band updates: emergency fixes released outside the normal monthly cycle, used for urgent issues (see [[Emergency-Patching]]).
- Driver and firmware updates: optional or vendor-specific updates delivered through Windows Update.
- Definition updates: frequent updates for Microsoft Defender signatures.

On a standalone or lab Windows machine, updates can be triggered through Settings, Windows Update, or the command line. The undocumented `UsoClient` command can prompt scanning and installation:

```powershell
# Windows (undocumented; illustrative)
UsoClient StartScan
UsoClient StartDownload
UsoClient StartInstall
```

Because `UsoClient` is undocumented, it is best used in labs. Enterprises use Windows Update for Business, WSUS, or Intune to control deferrals, rings, and deadlines ([[Windows-Update-for-Business]]).

A feature update in place is essentially a major upgrade. It can be delivered through Windows Update, an installation media ISO, or an enterprise deployment tool. It takes significant time, requires a reboot, and can surface application incompatibilities. Organisations typically defer feature updates for a period (for example several months) while continuing to receive quality updates, a policy known as deferral.

```mermaid
flowchart TD
    A["Monthly quality update"] --> B["Applies to current Windows version"]
    B --> C["Cumulative: includes earlier fixes"]
    D["Twice-yearly feature update"] --> E["Moves to a new Windows version"]
    E --> F["Usually deferred by policy for compatibility testing"]
    F --> G["Quality updates continue during the deferral"]
    G --> H["Eventually install feature update before support ends"]
```

The diagram shows the two tracks: quality updates arrive monthly on the current version, while feature upgrades move to a new version on a slower, policy-controlled schedule. The tracks run in parallel, which is why a system can be fully patched for security yet still be on an older feature version.

## Comparing minor and major changes

| Aspect | Minor update | Major upgrade |
|---|---|---|
| Frequency | Weekly or monthly | Annually or every few years |
| Scope | Individual packages or cumulative fixes | Whole operating system release |
| Typical duration | Minutes | Tens of minutes to hours |
| Reboot | Sometimes | Almost always |
| Compatibility risk | Low | Moderate to high |
| Rollback | Package downgrade or undo transaction | Snapshot, image, or reinstall |
| Approval | Standard or routine change | Planned project with change board |
| Testing | Smoke and regression tests | Full application compatibility testing |

## Practical planning for a major upgrade

A major upgrade should be treated as a project with the following phases:

1. Check the vendor lifecycle to confirm the target release is supported and the current one is nearing end of support.
2. Inventory applications and check vendor compatibility statements for the target release.
3. Verify hardware or virtual hardware requirements, including disk space and firmware.
4. Build a test environment that mirrors production and rehearse the upgrade end to end.
5. Take full backups and confirm they can be restored.
6. Plan the rollout in waves, with a rollback method for each host.
7. Execute during a maintenance window, monitor closely, and verify versions and services.
8. Update baselines, documentation, and the patch inventory afterwards.

## Verification commands across platforms

After any update or upgrade, confirm the resulting version.

```bash
# Ubuntu / Debian: OS release and kernel
cat /etc/os-release
# PRETTY_NAME="Ubuntu 24.04 LTS"
uname -r
# 6.8.0-45-generic

# RHEL family: OS release
cat /etc/redhat-release
# Rocky Linux release 9.4 (Blue Onyx)
rpm -q kernel | tail -n 1
# kernel-5.14.0-427.el9.x86_64
```

```powershell
# Windows: OS version and build (illustrative)
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
# WindowsProductName    WindowsVersion  OsBuildNumber
# ------------------    --------------  -------------
# Windows 11 Pro        23H2           22631.4460
```

`cat /etc/os-release` is the standard way to identify a Linux distribution. `uname -r` prints the running kernel version, which may differ from the newest installed kernel until reboot. `Get-ComputerInfo` gathers extensive Windows system data; selecting a few fields keeps the output readable.

## Security implications

Delaying minor updates stretches the window of exposure. Delaying major upgrades can be worse: once a release reaches end of support, it may stop receiving security fixes entirely, at which point every newly discovered flaw becomes permanent. This is why [[End-of-Life-Systems]] treats major upgrades as a security requirement, not merely a technology refresh.

The risk on the other side is upgrade failure. A rushed feature update can break line-of-business applications or cause extended downtime. Deferral policies exist to give compatibility testing time, but indefinite deferral is not a strategy because support eventually ends.

## A decision checklist for update type

When an advisory or maintenance task arrives, use these questions to decide which path it belongs to.

1. Does the fix change only packages within the current release? If yes, it is a minor update and follows the routine cycle.
2. Does the fix require moving to a new distribution or feature version? If yes, it is a major upgrade and needs a project plan.
3. Is a reboot required for the fix to take effect? If yes, schedule the reboot and treat the patch as ineffective until it happens. See [[Kernel-Updates]] for kernel-specific cases.
4. Does the current release still receive security support? If no, the decision is about lifecycle, not just patching ([[End-of-Life-Systems]]).
5. Are there third-party drivers or agents that may not support the target release? If yes, confirm compatibility before scheduling.
6. Can the change be reversed? If no, strengthen testing and backups before proceeding.

Answering these questions in order prevents the most common planning error: treating a major upgrade as if it were a monthly patch.

## Summary

Operating system updates come in two forms. Minor updates replace components within a release and belong in the routine patch cycle; APT, DNF, and Windows quality updates handle them. Major upgrades move to a new release, require project-level planning, full backups, compatibility testing, and careful rollback, and are driven by support lifecycles. Windows runs quality and feature update tracks in parallel, with policy controlling when a feature upgrade is accepted. Verification with OS release and kernel or build commands confirms what is actually running.

## References

- [Ubuntu Server Documentation: Software and package management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [Microsoft Learn: Get started with Windows Update](https://learn.microsoft.com/en-us/windows/deployment/update/windows-update-overview) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: How Windows Update works](https://learn.microsoft.com/en-us/windows/deployment/update/how-windows-update-works) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Microsoft Lifecycle Policy](https://learn.microsoft.com/en-us/lifecycle/) — Microsoft, current. Accessed 2026-11-23.
