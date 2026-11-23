---
title: Configuration Management
aliases:
  - Configuration Management Process
  - Configuration Governance
tags:
  - system-security
  - secure-configuration
  - change-management
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configuration Management

> [!info]+ Key idea
>
> Configuration management is the discipline of keeping a system's settings known, approved, and consistent throughout its life. It records what a system should look like, controls how changes are made, detects when reality differs, and restores the intended state. Without it, even a perfect baseline decays into an unreliable mix of one-off changes.

## What configuration management means

Configuration management (often shortened to CM) is a formal process with three jobs: identify the configuration items that matter, control changes to them, and verify the current state against the approved state.

A configuration item is any setting whose change could affect security or operation. Examples include an `sshd_config` file, a Windows Security Options value in the registry, a firewall rule set, a systemd unit, and a database authentication file. Not every file needs to be a configuration item; the goal is to track the ones that matter.

The term is sometimes confused with configuration management tools such as Ansible or Puppet. Those tools implement part of the process. [[Automated-Configuration-Management]] covers the tools; this note covers the process they support.

> [!warning]+ Check the version before copying any directive
>
> The example commands assume Ubuntu 24.04 with OpenSSH 9.x and sudo 1.9.15. Confirm installed versions with `ssh -V`, `sudo --version`, and `cat /etc/os-release` before copying any value. Validation flags such as `sshd -t` exist in most versions, but their exact behavior and message text can differ.

> [!note]+ Three related disciplines
>
> Configuration management keeps settings correct. Patch management keeps software versions current (Module 4). Vulnerability management decides which weaknesses to fix first (Module 5). They overlap but are not the same: a fully patched system can still be insecure because of a wrong setting.

## Core activities

Configuration management has five connected activities.

1. Identification: decide which items are controlled, give each a unique name, and record its approved value.
2. Change control: require a request, review, approval, and test before a setting changes.
3. Version control: keep every version of a configuration file with author, date, and reason.
4. State accounting: record the current approved version of each item on each system.
5. Verification and audit: compare actual state to recorded state and report differences.

These activities produce a configuration management database (CMDB) in larger organisations. A CMDB is a store of records describing configuration items, their relationships, and their current versions. A small lab can achieve the same thing with a Git repository and a spreadsheet.

## The change control flow

Changes are the main source of drift and outages, so the process around them matters. The diagram shows a typical authorized change.

```mermaid
flowchart TD
    R["Change request and reason"] --> T["Assess risk and test in lab"]
    T --> A{"Approved by owner?"}
    A -->|No| X["Reject and record reason"]
    A -->|Yes| P["Schedule and back up current config"]
    P --> I["Implement change"]
    I --> V["Run validation and functional tests"]
    V --> S{"Tests pass?"}
    S -->|No| RB["Roll back from backup"]
    S -->|Yes| U["Update baseline, CMDB and version control"]
    U --> M["Monitor for drift"]
```

The step that teams most often skip is updating the baseline and records after a successful change. If the approved state is not updated, the next audit flags the change as drift, and the automation may revert a legitimate improvement. This is the same feedback path shown in [[Security-Configuration-Baselines]].

## Before and after: uncontrolled versus controlled change

INSECURE example, an administrator editing a production SSH file directly with no record:

```bash
# Uncontrolled: no backup, no test, no review, no record
sudo nano /etc/ssh/sshd_config
sudo systemctl restart ssh
```

SECURE replacement, a controlled change with test, backup, and record:

```bash
# Controlled change on Ubuntu 24.04
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak-20261123
sudo visudo -cf /etc/sudoers >/dev/null 2>&1 || echo "sudoers check skipped"
# Edit the file, then validate syntax before restarting
sudo sshd -t -f /etc/ssh/sshd_config
sudo systemctl reload ssh
ssh -o BatchMode=yes labuser@127.0.0.1 'echo verified'
# Commit the approved file to version control with a reason
git -C /etc/ssh add sshd_config && git -C /etc/ssh commit -m "Disable password auth, CR-1042"
```

What changed and why:

- A timestamped backup copy is made first, so rollback is possible without guessing what the file used to contain.
- `sshd -t` validates syntax before the service is reloaded. A syntax error would otherwise stop SSH from restarting and could lock out remote access.
- `systemctl reload` asks the daemon to reread configuration without dropping existing sessions, which is safer than `restart`.
- A live login test confirms the service still accepts the intended authentication path.
- A version-control commit records the change and its change-request number, creating an audit trail.

> [!warning]+ Keep a session open during SSH changes
>
> When changing SSH remotely, keep one authenticated session open and open a second one to test. If the new configuration is wrong, the first session can still be used to restore the backup. Consider a scheduled rollback job for high-risk changes.

## Change categories

Not all changes carry the same risk, and the process can be scaled accordingly.

- Standard changes are pre-approved, low-risk, and repeatable, such as rotating a certificate using a documented runbook. They can proceed without a new review each time.
- Normal changes require assessment, approval, and testing before implementation.
- Emergency changes address an active incident. They are implemented quickly but must be documented and reviewed afterwards. Skipping the record is not acceptable simply because the change was urgent.

## Drift detection

Drift is any difference between the approved state and the actual state. It arises from manual fixes, failed automation, software upgrades that rewrite configuration files, and malicious modification.

Detection methods include configuration scanning with tools such as OpenSCAP or CIS-CAT (see [[Configuration-Auditing]]), file-integrity monitoring that hashes critical files, and automation tools that run in check mode. The following diagram shows a drift-correction loop using an automation tool.

```mermaid
flowchart LR
    D["Desired state in source control"] --> C["Automation tool runs in check mode"]
    C --> L["Host reports actual state"]
    L --> CMP{"Actual equals desired?"}
    CMP -->|Yes| OK["Record compliant"]
    CMP -->|No| DR["Flag drift with details"]
    DR --> REV{"Drift approved?"}
    REV -->|Yes| UPD["Update desired state"]
    REV -->|No| FIX["Apply desired state to correct host"]
    FIX --> C
    UPD --> D
```

The distinction between approved and unapproved drift is the same one from the lifecycle diagram in [[Security-Configuration-Baselines]]. Correction is only correct when the desired state is still right.

## Roles and responsibilities

Clear ownership prevents changes from falling through gaps.

- Configuration owner: accountable for the approved value of an item and for signing deviations.
- Change approver: reviews risk and grants permission for a normal change.
- Implementer: applies the change and performs the test.
- Auditor: independently verifies that actual state matches approved state and that records exist.

Separation of duties matters here. The person who implements a change should not be the only person who approves it or verifies it. Module 1 discusses `Separation-of-Duties` in depth.

## Required privileges and safe practice

Most security changes require root on Linux or administrator rights on Windows. Those rights are powerful, so use them only for the specific command.

- On Linux, prefer `sudo` for a single command over staying in a root shell. Use `visudo` to edit sudoers so syntax is checked before the file is saved.
- On Windows, run an elevated PowerShell session only for the change and close it afterwards. Use `whoami /groups` to confirm the current token.
- Always work on a lab copy first. Take a VM snapshot or a file-level backup.
- Record the rollback command at the same time as the change command.

## Common mistakes

- Treating the CMDB or repository as optional documentation rather than the source of truth.
- Allowing "temporary" changes during incidents to become permanent without review.
- Tracking only the final file and not the process that produced it, so no one can reproduce the build.
- Verifying syntax but not behavior. A valid configuration can still be functionally wrong.

## Summary

Configuration management identifies controlled settings, governs changes, keeps versions, records state, and verifies reality against the approved state. Its change flow ends with updating the baseline so that legitimate changes are not later reported as drift. Drift detection and correction close the loop, with the key judgment being whether a difference is an approved improvement or an unauthorised change.

## References

- [NIST SP 800-53 Rev. 5 — Configuration Management (CM) family](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [ITIL 4 Practice Guide: Configuration Management](https://peoplecert.org/qualifications/itil/itil-4) — PeopleCert / Axelos, 2019. Accessed 2026-11-23.
- [Ansible Documentation — Idempotence and check mode](https://docs.ansible.com/ansible/latest/getting_started/index.html) — Red Hat, current. Accessed 2026-11-23.
- [OpenSCAP Documentation](https://www.open-scap.org/resources/documentation/) — OpenSCAP Project, current. Accessed 2026-11-23.
- [Microsoft Learn — Change management and configuration](https://learn.microsoft.com/en-us/windows-server/identity/) — Microsoft, current. Accessed 2026-11-23.
- [The Linux Documentation Project — Linux Filesystem Hierarchy, /etc](https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/etc.html) — TLDP, current. Accessed 2026-11-23.
