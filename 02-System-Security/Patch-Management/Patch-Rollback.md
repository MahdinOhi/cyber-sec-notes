---
title: Patch Rollback
aliases:
  - Rolling Back a Patch
  - Package Downgrade
  - Patch Reversal
tags:
  - system-security
  - patch-management
  - rollback
  - recovery
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Rollback

> [!info]+ Key idea
>
> Rollback restores the last known-good state when a patch causes harm. It is a rehearsed recovery procedure, not an improvisation, and it always carries a cost: reverting a security patch re-opens the vulnerability it fixed.

## Why rollback must be planned

Every deployment carries the possibility of failure. Testing reduces that possibility but cannot eliminate it, because production differs from test in ways that are hard to reproduce: real traffic, real data volumes, unusual integrations, and timing. A rollback plan is the acknowledgement that the patch might fail and the preparation to recover quickly.

The most important rule is to prepare the rollback before starting the deployment. Taking a snapshot, recording the current version, and confirming the restore procedure all happen during the maintenance window setup, not after something breaks. A team that has to work out how to roll back while a critical service is down will take much longer and make more mistakes.

> [!warning]+ Rolling back a security patch re-opens the vulnerability
>
> When you revert a patch that fixed CVE-2026-99999, that CVE is present again. Rollback must therefore be paired with a compensating control (such as a firewall rule or disabling a feature), a recorded risk acceptance, and a plan to re-attempt the fix. Never silently roll back and walk away.

## When to roll back

Rollback is triggered by the failure criteria defined during testing (see [[Patch-Testing]]). Common triggers include:

- A core service fails to start after the patch.
- Authentication, authorisation, or a critical integration breaks.
- Error rates, response times, or resource usage exceed defined thresholds.
- Data corruption or loss is observed.
- The patch will not install cleanly and leaves the system in a half-configured state.
- Verification shows the patch did not achieve the intended state and cannot be corrected quickly.

The decision should be objective and time-boxed. A long argument about whether "things are probably fine" wastes the window. If a defined criterion is met, roll back.

## Rollback methods

Different platforms and infrastructures offer different mechanisms. The choice depends on what changed and how much state must be restored.

| Method | Scope | Speed | Risk |
|---|---|---|---|
| Install a specific older package version | One or a few packages | Fast | Dependency conflicts; re-opens the flaw |
| Undo a package manager transaction | One transaction and its dependencies | Fast | Undoes unrelated changes in the same transaction |
| Restore a virtual machine or storage snapshot | Whole system | Moderate | Loses all changes since the snapshot |
| Windows restore point | Windows system state | Moderate | May not cover all data or applications |
| Rebuild from a known-good image | Whole system | Slow but reliable | Requires configuration management to restore state |

### Method 1: Debian and Ubuntu package downgrade

APT can install a specific version if that version is still available in the configured repositories or local cache.

```bash
# Ubuntu: list available versions of a package (illustrative)
apt-cache policy libwebcore
# libwebcore:
#   Installed: 3.4.2-1ubuntu1
#   Candidate: 3.4.2-1ubuntu1
#   Version table:
#      3.4.2-1ubuntu1 500
#         500 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
#  *** 3.4.1-6ubuntu1 100
#         100 /var/lib/dpkg/status
```

To install an older version explicitly:

```bash
# Ubuntu: downgrade to a specific prior version (illustrative)
sudo apt install libwebcore=3.4.1-6ubuntu1
# The following packages will be DOWNGRADED:
#   libwebcore
```

Syntax: `sudo apt install <package>=<version>`

Privileges: root, because packages are being changed.

Important points:

- The old version must still be available from a configured repository. If it has been removed from the archives, this method will fail with `E: Version '...' for 'libwebcore' was not found`.
- Downgrading can drag other packages with it, so read the preview carefully. Use `--simulate` first.
- A related command, `sudo apt install --reinstall <package>`, reinstalls the current version. It is useful for repairing a broken installation, not for rolling back to an older version.

Verification: after downgrading, run `dpkg -l libwebcore` or `apt-cache policy libwebcore` and confirm the old version is installed, then re-test service health.

### Method 2: RHEL-family transaction undo

DNF records each transaction and can undo it. This is often cleaner than manually specifying old versions because it also handles dependencies changed by the transaction.

```bash
# Rocky Linux 9: list recent transactions (illustrative)
dnf history list
# ID     | Command line       | Date and time    | Action(s)  | Altered
# 42     | upgrade --security | 2026-11-23 02:15 | Upgrade    | 1
# 41     | install nginx      | 2026-11-20 11:02 | Install    | 3
```

Inspect the transaction before undoing it:

```bash
# Show what transaction 42 changed (illustrative)
dnf history info 42
# Transaction ID: 42
# Action(s): Upgrade
#   libwebcore-3.4.1-3.el9.x86_64 -> 3.4.2-2.el9.x86_64
```

Undo it:

```bash
# Undo transaction 42 (illustrative)
sudo dnf history undo 42
# Reverting:
#   libwebcore  3.4.2-2.el9 -> 3.4.1-3.el9
```

`sudo dnf history undo <ID>` reverses the packages changed in that transaction. `sudo dnf history rollback <ID>` goes further and returns the system to the state after a given transaction, undoing later transactions as well; this is more powerful and more dangerous.

Common errors:

- `Error: History id not found` means the ID is wrong or the transaction history was cleared.
- `No package available for rollback` means the old version is no longer in any repository.

Alternatively, DNF has a dedicated downgrade command:

```bash
# Illustrative
sudo dnf downgrade libwebcore
```

Verification: `rpm -q libwebcore` should show the prior version, and `dnf history list` should show the undo transaction.

### Method 3: Virtual machine or storage snapshot rollback

A snapshot captures the state of a virtual machine or storage volume at a point in time. Restoring it can roll back an entire system, including configuration files and data written since the snapshot.

Typical lab workflow with a hypervisor:

1. Shut down or pause the affected VM.
2. Select the snapshot taken before the patch.
3. Restore it, accepting that all changes since that snapshot are lost.
4. Start the VM and verify services and versions.

Snapshot rollback is powerful but blunt. The main risks are data loss (anything written since the snapshot disappears) and state skew (if the VM is part of a cluster, other nodes may have newer state). For storage-level snapshots on LVM, ZFS, or Btrfs, the commands differ by technology and must be rehearsed in a lab. Never assume a snapshot is a backup; a snapshot on the same storage does not protect against storage failure.

> [!warning]+ Do not restore a snapshot across an active application without coordinating it
>
> Restoring a database server to an earlier snapshot while other systems keep writing to it can corrupt data. Quiesce (pause) the application and coordinate with application owners before restoring.

### Method 4: Windows restore points and uninstall

Windows offers several rollback paths:

- System Restore (a restore point) returns system files and settings to an earlier state. It can be opened with `rstrui.exe` or configured through System Protection.
- Uninstall a specific update through Settings, Control Panel, or PowerShell.
- WIM or disk-image based recovery, or rebuilding from a known-good image.

A restore point can be created from PowerShell with the `Checkpoint-Computer` cmdlet:

```powershell
# Windows (illustrative)
Checkpoint-Computer -Description "Before patch CHG-2041" -RestorePointType "MODIFY_SETTINGS"
```

Privileges: administrator, and System Protection must be enabled for the drive. In recent Windows versions, restore point creation is governed by registry settings and may be limited to once per day by default.

To remove a specific update using DISM (Deployment Image Servicing and Management), you need its package identity:

```powershell
# List packages, then remove one (illustrative)
Get-WindowsPackage -Online | Where-Object { $_.PackageName -like "*KB5034121*" }
# PackageName : Package_for_RollupFix~31bf3856ad364e35~amd64~~20348.2234.1.10
dism /Online /Remove-Package /PackageName:Package_for_RollupFix~31bf3856ad364e35~amd64~~20348.2234.1.10
```

`Get-WindowsPackage -Online` lists packages installed in the running image. `dism /Online /Remove-Package` removes one. Removing a cumulative update can also remove other fixes bundled with it, which is why the advisory must be checked. Some cumulative updates cannot be uninstalled once a later update supersedes them.

If PSWindowsUpdate is installed, `Remove-WindowsUpdate` can remove updates, but it is a third-party module, not a built-in.

Verification: `Get-HotFix -Id <KB>` should no longer show the update, or `Get-ComputerInfo` should show the earlier build. Re-check service health afterwards.

## The rollback decision flow

```mermaid
flowchart TD
    A["Patch deployed"] --> B["Monitor and verify"]
    B --> C{"Failure criterion met?"}
    C -->|"No"| D["Continue rollout and close verification"]
    C -->|"Yes"| E["Stop rollout and declare rollback"]
    E --> F["Apply compensating control immediately"]
    F --> G["Choose rollback method: package, snapshot, or image"]
    G --> H["Execute rehearsed rollback"]
    H --> I["Verify prior state and service health"]
    I --> J["Record incident and schedule fixed re-attempt"]
```

Reading the flow: once a failure criterion is met, the first substantive action after stopping the rollout is to apply a compensating control, because rollback re-opens the vulnerability. Only then is the rollback executed and verified, and the story ends with an incident record and a planned re-attempt.

## Risks of rollback

- Security regression: the original vulnerability returns. This is the most important risk and must be compensated.
- Dependency breakage: downgrading one package can break another that expected the newer version.
- Data loss: snapshot or image restore discards changes made since the snapshot.
- Configuration drift: a rollback may undo legitimate configuration changes made alongside the patch.
- Supersession complications: on Windows, removing a cumulative update can remove unrelated fixes.
- False recovery: a rollback may appear successful while a service remains subtly broken.

## After a rollback

A rollback is not the end of the story. The follow-up steps are:

1. Record what failed and the evidence, as an incident or a change failure.
2. Keep the compensating control active and assigned to an owner.
3. Diagnose the root cause in the test environment.
4. Obtain a corrected or replacement patch from the vendor if the patch itself was faulty.
5. Schedule a re-attempt with a new change ticket.
6. Update the test cases so the same failure is caught next time.

## Summary

Rollback restores a known-good state when a patch fails and must be prepared before deployment begins. Methods include installing a specific older package version with `apt install package=version`, reversing a transaction with `dnf history undo`, restoring a snapshot or image, and using Windows restore points, uninstall, or DISM. Every method has risks, and the central one is that reverting a security patch re-opens the vulnerability, so rollback always needs a compensating control, a record, and a plan to try again.

## References

- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Software and package management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [Microsoft Learn: DISM operating system package servicing command-line options](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/dism-operating-system-package-servicing-command-line-options) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Checkpoint-Computer](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/checkpoint-computer) — Microsoft, current. Accessed 2026-11-23.
