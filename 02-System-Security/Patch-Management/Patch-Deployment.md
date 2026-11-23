---
title: Patch Deployment
aliases:
  - Deploying Patches
  - Staged Patch Rollout
  - Patch Change Control
tags:
  - system-security
  - patch-management
  - deployment
  - change-control
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Deployment

> [!info]+ Key idea
>
> Deployment is the controlled installation of a tested patch onto real systems: in stages, inside agreed maintenance windows, under change control, with a rollback plan ready and automation doing the repetitive work.

## From decision to action

Deployment is where the earlier stages pay off. Discovery told you which hosts exist, identification told you the exact target version, prioritisation told you the order, and testing told you the patch is safe. Deployment puts that plan into effect.

The guiding principle is control. An uncontrolled deployment, such as manually logging into every server and applying an update ad hoc, produces inconsistency: some hosts get the patch, some do not, and nobody is sure which. A controlled deployment is repeatable, staged, authorised, and recorded.

```mermaid
flowchart TD
    A["Approved change ticket and tested procedure"] --> B["Announce maintenance window to stakeholders"]
    B --> C["Take snapshots or backups of target systems"]
    C --> D["Deploy to pilot or canary group"]
    D --> E["Verify pilot and monitor"]
    E --> F{"Pilot healthy?"}
    F -->|"No"| G["Roll back pilot, halt rollout, investigate"]
    F -->|"Yes"| H["Wave 1: low-risk systems"]
    H --> I["Wave 2: standard systems"]
    I --> J["Wave 3: critical systems"]
    J --> K["Final verification and close change ticket"]
```

The diagram shows deployment as a funnel: a small pilot first, then progressively broader waves, with a health gate after the pilot and a rollback branch if it fails. Critical systems come last because they have the most to lose and benefit most from observing earlier waves.

## Staged rollout

A staged rollout divides the target population into waves. Common wave definitions include:

- Wave 0: the test environment (already done in [[Patch-Testing]]).
- Wave 1: the pilot or canary group, typically one or two low-risk systems.
- Wave 2: standard production systems with redundancy, where a failure is tolerable.
- Wave 3: critical systems, domain controllers, databases, and anything without easy rollback.

Between waves there is an observation period, which may be minutes, hours, or a day. The longer and riskier the patch, the longer the observation. This limits the blast radius: if the patch has a problem, it affects only the early, low-risk wave.

Grouping should consider redundancy. If three web servers sit behind a load balancer, patch them one at a time so the service stays available. If there is only one database server, its wave needs a longer window and a tested backup.

## Maintenance windows

A maintenance window is an agreed period when changes are allowed and downtime is acceptable. It is negotiated with the business, not chosen unilaterally by the technical team.

Key elements of a maintenance window:

- Start and end time, with a defined retry or abort point.
- Scope: which systems and which changes.
- Expected impact: whether services will be unavailable and for how long.
- Stakeholder notification: who is told, and when.
- Freeze periods: times when changes are forbidden, such as end-of-quarter financial closing.
- Active hours: on Windows, periods defined as active for users, during which automatic restarts are avoided.

> [!warning]+ Have a rollback ready before the window starts
>
> A maintenance window is not long enough to discover that you need to undo the change and then work out how. Take snapshots or backups first, rehearse the rollback, and confirm the tools are available. See [[Patch-Rollback]].

## Change control

Change control is the formal process that authorises and records changes. It exists so that changes are deliberate, reviewed, and traceable.

A typical patch change record contains:

- Change ID, for example `CHG-2041`.
- The CVE or advisory being addressed.
- Affected hosts and applications.
- The tested procedure and the target version.
- The requester, implementer, and approver.
- The maintenance window.
- The rollback plan.
- The verification method.
- The outcome and any deviations.

For routine, low-risk patches, organisations use a standard or pre-approved change: the procedure is approved once and reused many times. For high-risk or emergency changes, a change advisory board (a group of stakeholders who review changes) may meet to approve. [[Emergency-Patching]] covers the accelerated path used when waiting is not acceptable.

Separation of duties (Module 1) matters here. The person who requests a change should not be the only person who approves it, and the person who implements it should not be the only person who verifies it. This reduces the chance that a mistake or malicious action goes unnoticed.

## Doing the deployment: Linux examples

The exact command depends on the platform. On Ubuntu and Debian, `apt upgrade` upgrades installed packages while keeping the current major release. On RHEL-family systems, `dnf upgrade` does the equivalent.

```bash
# Ubuntu 24.04 LTS: refresh metadata, then upgrade (illustrative)
sudo apt update
sudo apt upgrade -y
# Reading package lists... Done
# The following packages will be upgraded:
#   libwebcore
# 1 upgraded, 0 newly installed, 0 to remove and 2 not upgraded.
# Setting up libwebcore (3.4.2-1ubuntu1) ...
```

Purpose and flags:

- `sudo` runs the command with administrator privileges, which are required to change packages.
- `apt update` refreshes the list of available packages from configured repositories. It does not install anything.
- `apt upgrade -y` installs newer versions of installed packages; `-y` assumes yes to prompts, which is useful in automation but removes the chance to review the list.
- `apt full-upgrade` goes further and may add or remove packages to resolve dependencies. It is more powerful and more dangerous; use it when a simple upgrade cannot complete.

Common errors include `Could not get lock /var/lib/dpkg/lock-frontend`, which means another package operation is running, and unmet dependencies, which may require `apt full-upgrade`. Never delete a lock file while a package operation is genuinely running; check with `ps` first.

Security implications: using `-y` blindly means you may accept removal of packages you wanted. Always dry-run with `--simulate` first in a new scenario (see [[Patch-Testing]]), and prefer signed repositories from the distribution.

Verification: after the upgrade, run `apt-cache policy libwebcore` and `dpkg -l libwebcore` to confirm the target version, then check service health.

On RHEL-family systems:

```bash
# Rocky Linux 9: apply security updates only (illustrative)
sudo dnf upgrade --security -y
# Upgrading:
#  libwebcore  3.4.1-3.el9  -> 3.4.2-2.el9
# Transaction Summary: Upgrade 1 package
```

`--security` restricts the upgrade to packages that fix security issues, which reduces the chance of unrelated changes. `dnf` records every transaction so it can be reviewed or undone later with `dnf history` (see [[Patch-Rollback]]).

## Doing the deployment: Windows examples

Windows updates can be triggered through settings, Group Policy, Windows Update for Business, WSUS, or PowerShell. On a standalone lab machine, the undocumented `UsoClient` command can prompt the Update Session Orchestrator to scan, download, and install:

```powershell
# Windows 11 / Server (undocumented command; illustrative)
UsoClient StartScan
UsoClient StartDownload
UsoClient StartInstall
```

`UsoClient` is not officially documented by Microsoft, so its behaviour can change between versions. It is useful in a lab but should not be the backbone of an enterprise process. For enterprise deployment, use WSUS, Windows Update for Business, or Intune ([[Windows-Update-for-Business]]).

Where the third-party PSWindowsUpdate module is installed, deployment can be scripted:

```powershell
# Requires PSWindowsUpdate module (illustrative)
Install-WindowsUpdate -AcceptAll -AutoReboot
```

`-AcceptAll` approves all applicable updates and `-AutoReboot` allows a restart if needed. Both increase automation but reduce human control, so they belong in a controlled, monitored process. Because the module is third-party, verify its source and signature before installing it on managed systems.

Reboot handling deserves special attention. Many Windows security updates require a restart to take effect. Organisations use active hours, deadline policies, and maintenance windows to control when restarts happen. A patch is not effective against some exploits until after the reboot, so verification must account for pending restarts. See [[Windows-Update]].

## Automation in deployment

Automation makes deployment repeatable and consistent. Common approaches include:

- Package manager automation on Linux, using Ansible, Puppet, Chef, or Salt to run the same commands on many hosts.
- `unattended-upgrades` on Debian/Ubuntu and `dnf-automatic` on RHEL-family systems for automatic security updates on suitable hosts.
- WSUS, Intune, and Configuration Manager for Windows fleets.
- Scheduled tasks and systemd timers to run update jobs at defined times.

The key properties of good deployment automation are:

- Idempotence: running the same operation twice leaves the same result. Package managers are largely idempotent; a package already at the target version is not reinstalled.
- Approval gates: automation can stage and verify, but a human approves risky waves.
- Logging: every run records what it did, so the change ticket can be evidenced.
- Error handling: a failed host is reported and retried, not silently skipped.

These ideas are developed in [[Automated-Patch-Management]] and [[Patch-Management-Automation]].

## Communication

Technical success is not enough if stakeholders are surprised. Communication happens at three points:

- Before: announce the window, the expected impact, and the rollback plan.
- During: report progress between waves, especially if a problem is found.
- After: confirm completion, note any deviations, and close the change.

A short, factual status update is more useful than a long one. The fictional status report in [[Patch-Lifecycle]] shows the format: host, priority, status, version, verification, and notes.

## Sample deployment status summary

The following fictional table illustrates the kind of record produced during a staged rollout.

| Wave | Systems (fictional) | Window | Outcome | Notes |
|---|---|---|---|---|
| Pilot | patch-test-01, web-prod-01 | 02:00-04:00 UTC | Success | Verified version and service health |
| Wave 1 | web-prod-02, build-lab-01 | 02:00-04:00 UTC | Success | Load balancer kept service available |
| Wave 2 | app-int-02 | 03:00-05:00 UTC | Reboot required | Service healthy after restart |
| Wave 3 | db-prod-01, dc-prod-01 | 04:00-06:00 UTC | Deferred | Awaiting longer approval; compensating rule active |

Recording waves and outcomes makes it clear exactly where the rollout stands and which systems still carry risk.

## Summary

Deployment installs tested patches in a controlled way: staged waves, maintenance windows, change control, communication, and a rollback ready before the first change. Linux uses `apt` and `dnf`, Windows uses update management tools and, in a lab, `UsoClient` or PSWindowsUpdate. Automation provides consistency and speed, but human approval gates and logging keep it accountable. The goal is a rollout that is fast enough to close the window of exposure but controlled enough to avoid an outage.

## References

- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — National Institute of Standards and Technology, July 2013. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Software and package management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [Microsoft Learn: Get started with Windows Update](https://learn.microsoft.com/en-us/windows/deployment/update/windows-update-overview) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Microsoft Intune documentation](https://learn.microsoft.com/en-us/intune/) — Microsoft, current. Accessed 2026-11-23.
