---
title: Patch Management Automation
aliases:
  - Automating Patches with Ansible and PowerShell
  - Patch Scripts and Scheduling
  - Idempotent Patching
tags:
  - system-security
  - patch-management
  - automation
  - scripting
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Management Automation

> [!info]+ Key idea
>
> This note turns the automation architecture from [[Automated-Patch-Management]] into working examples: Ansible playbooks, PowerShell scripts, scheduled jobs, idempotent design, and logging, using only dummy data in isolated labs.

## Scope and safety

All examples here are for authorized lab environments: personal virtual machines on an isolated host-only network, with snapshots taken before anything runs. Use invented hostnames such as `web-prod-01` and private ranges such as `192.168.56.0/24`. Never run destructive or rebooting automation against systems you do not own or have written permission to change.

> [!warning]+ Snapshot before automation
>
> An automation tool can apply a change to many hosts in seconds. Take a snapshot or backup of every lab host first, and test the automation on a single host before pointing it at a group.

## Automation layers

Practical patch automation uses a few common layers:

- Ad hoc scripts: Bash or PowerShell scripts that perform a specific task, useful for labs and one-off jobs.
- Configuration management: tools such as Ansible that express desired state and run commands across many hosts.
- Operating-system schedulers: cron, systemd timers, and Windows Task Scheduler that run jobs at defined times.
- Enterprise update services: WSUS, Configuration Manager (SCCM), and Intune that manage Windows updates at scale.

The architecture that ties them together is described in [[Automated-Patch-Management]]. This note focuses on the implementation details.

## Ansible for Linux patching

Ansible is an agentless automation tool: it connects over SSH and runs tasks on remote hosts. A playbook is a YAML file describing the tasks.

A simple lab playbook that updates APT-based hosts:

```yaml
# patch-lab.yml - illustrative, lab use only
- name: Patch lab web servers
  hosts: web
  become: yes

  tasks:
    - name: Refresh apt metadata
      ansible.builtin.apt:
        update_cache: yes

    - name: Upgrade installed packages
      ansible.builtin.apt:
        upgrade: dist
        autoremove: no
      register: upgrade_result

    - name: Show what changed
      ansible.builtin.debug:
        var: upgrade_result.stdout_lines
      when: upgrade_result.changed
```

Explanation:

- `hosts: web` targets a group defined in the inventory file.
- `become: yes` runs tasks with elevated privileges, equivalent to `sudo`.
- `update_cache: yes` performs the equivalent of `apt update`.
- `upgrade: dist` performs the equivalent of `apt full-upgrade`, so it can add or remove packages. For a narrower change, use `upgrade: safe`, which corresponds to `apt upgrade`.
- `autoremove: no` prevents automatic removal of packages, reducing the chance of an unexpected deletion.
- `register` captures the task result, and `debug` prints it only when something changed.

Privileges: the SSH user needs passwordless sudo or Ansible must be given a password securely. Store credentials in a vault or an SSH agent, never in plain text in the playbook.

Verification: after the playbook runs, check versions directly:

```bash
# Illustrative verification on a target host
dpkg -l libwebcore | tail -n 1
# ii  libwebcore  3.4.2-1ubuntu1  amd64  fictional core library
```

Idempotence note: the `apt` module is idempotent. Running the playbook a second time when everything is current reports no changes, which is the desired behaviour.

An equivalent playbook for RHEL-family hosts uses the `dnf` module:

```yaml
# patch-rhel-lab.yml - illustrative, lab use only
- name: Apply security updates on lab RHEL hosts
  hosts: rhel
  become: yes

  tasks:
    - name: Upgrade security packages only
      ansible.builtin.dnf:
        name: '*'
        state: latest
        security: yes
      register: dnf_result

    - name: Report changes
      ansible.builtin.debug:
        var: dnf_result.changes
      when: dnf_result.changed
```

Here `security: yes` restricts the upgrade to security fixes, matching the `dnf upgrade --security` behaviour described in [[Linux-DNF]].

## Ansible for Windows patching

The `ansible.windows.win_updates` module manages Windows updates.

```yaml
# patch-windows-lab.yml - illustrative, lab use only
- name: Scan and install lab Windows updates
  hosts: windows
  gather_facts: yes

  tasks:
    - name: Search for available updates
      ansible.windows.win_updates:
        category_names: ['SecurityUpdates', 'CriticalUpdates']
        state: searched
      register: scan_result

    - name: Show found updates
      ansible.builtin.debug:
        var: scan_result.updates

    - name: Install found updates without rebooting automatically
      ansible.windows.win_updates:
        category_names: ['SecurityUpdates', 'CriticalUpdates']
        state: installed
      register: install_result

    - name: Report reboot requirement
      ansible.builtin.debug:
        msg: "Reboot required: {{ install_result.reboot_required }}"
```

Explanation:

- `category_names` limits the scan to security and critical updates, avoiding driver and feature updates during a routine patch.
- `state: searched` performs a scan only; `state: installed` installs applicable updates.
- `reboot_required` is a returned value that tells you whether a restart is needed. Handle restarts explicitly in a controlled step rather than letting the module reboot unexpectedly.
- Windows Ansible hosts need WinRM configured, which requires its own setup; use the documented Ansible guidance for a lab.

> [!note]+ Modules are the portable layer
>
> Using Ansible modules rather than raw commands keeps the playbook idempotent and gives structured results such as `changed` and `reboot_required`. Raw `command` tasks run the same steps every time and are harder to reason about.

## PowerShell scripts for patch status

A PowerShell script can gather hotfix information across lab hosts. The following uses only built-in cmdlets and dummy credentials.

```powershell
# get-patch-status.ps1 - illustrative, lab use only
param(
    [string[]]$Computers = @('web-prod-01', 'db-prod-01', 'dc-prod-01'),
    [string]$TargetKb = 'KB5034121'
)

foreach ($computer in $Computers) {
    try {
        $hotfix = Get-HotFix -ComputerName $computer -Id $TargetKb -ErrorAction Stop
        [PSCustomObject]@{
            Computer   = $computer
            HotFixID   = $hotfix.HotFixID
            Installed  = $true
            InstalledOn = $hotfix.InstalledOn
        }
    }
    catch {
        [PSCustomObject]@{
            Computer   = $computer
            HotFixID   = $TargetKb
            Installed  = $false
            InstalledOn = $null
        }
    }
}
```

Explanation:

- `param` defines inputs: a list of computer names and the KB to check. The defaults are fictional lab hosts.
- `Get-HotFix -ComputerName` queries a remote host; `-Id` narrows to one KB. `-ErrorAction Stop` turns a missing KB into a catchable error.
- The `try/catch` block ensures a host that is offline or missing the KB still produces a result row instead of stopping the script.
- `[PSCustomObject]` builds one output row per host, which can be piped to `Export-Csv` for a report.

Privileges: remote WMI-style queries require appropriate rights and firewall access. Use a dedicated lab account with a dummy password such as `P@ssw0rd-Lab-Only`, never a real credential.

Verification: run the script and confirm each row reports the expected state. Compare with a direct `Get-HotFix -Id KB5034121` on one host.

A companion script can check pending reboots:

```powershell
# get-pending-reboot.ps1 - illustrative, lab use only
$indicators = @(
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending',
    'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired'
)
$pending = $indicators | Where-Object { Test-Path $_ }
[PSCustomObject]@{
    Computer = $env:COMPUTERNAME
    RebootPending = [bool]$pending
    Indicators = ($pending -join '; ')
}
```

This checks the two common registry indicators described in [[Windows-Update]] and reports a structured result. `[bool]$pending` converts the collected items into true or false.

## Scheduling jobs

Automation must run at the right time. Each platform has a scheduler.

### Linux cron

```text
# /etc/cron.d/lab-patch-check - illustrative
# Run a patch status check every day at 02:30
30 2 * * * labuser /usr/local/bin/lab-patch-check.sh >> /var/log/lab-patch-check.log 2>&1
```

The five time fields are minute, hour, day of month, month, and day of week. `labuser` is the account to run as. Output and errors are appended to a log file with `>>` and `2>&1`. For an update job, avoid broad schedules: patching every day is usually excessive; a weekly or monthly window with a separate daily metadata refresh is typical.

### Linux systemd timer

A systemd timer is more modern than cron and supports calendars and dependencies.

```ini
# /etc/systemd/system/lab-patch-check.service - illustrative
[Unit]
Description=Lab patch status check

[Service]
Type=oneshot
ExecStart=/usr/local/bin/lab-patch-check.sh
```

```ini
# /etc/systemd/system/lab-patch-check.timer - illustrative
[Unit]
Description=Run lab patch check weekly

[Timer]
OnCalendar=Sun *-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

`OnCalendar` defines a weekly Sunday schedule. `Persistent=true` runs the job if the system was off at the scheduled time. Enable with `sudo systemctl enable --now lab-patch-check.timer` and verify with `systemctl list-timers`.

### Windows Task Scheduler

```powershell
# Register a scheduled task (illustrative, lab only)
$action = New-ScheduledTaskAction -Execute 'powershell.exe' `
    -Argument '-File C:\Lab\get-patch-status.ps1'
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Sunday -At 2am
Register-ScheduledTask -TaskName 'LabPatchStatus' `
    -Action $action -Trigger $trigger -User 'LABVM\labuser'
```

`New-ScheduledTaskAction` defines what runs, `New-ScheduledTaskTrigger` defines when, and `Register-ScheduledTask` creates the task. Use a dedicated lab account and store its password securely; do not embed a real password in the command. Verify in Task Scheduler or with `Get-ScheduledTask -TaskName 'LabPatchStatus'`.

## Idempotence in practice

Idempotence means a job can run repeatedly without causing extra changes. Why it matters:

- Scheduled jobs run whether or not a patch is needed.
- Retries after a failure run the same steps again.
- Convergence means a host that drifted is corrected, while a compliant host is left alone.

Practical rules:

- Use package manager desired-state tools (Ansible modules, `apt`, `dnf`) rather than unconditional scripts.
- Check before changing: for example, only install a package if `dpkg -s` reports a different version.
- Make scripts safe to rerun after a partial failure.
- Record the observed state so a second run can detect that nothing is needed.

A simple idempotent Bash pattern:

```bash
#!/usr/bin/env bash
# ensure-version.sh - illustrative, lab only
TARGET="3.4.2-1ubuntu1"
CURRENT=$(dpkg-query -W -f='${Version}' libwebcore 2>/dev/null || true)

if [ "$CURRENT" = "$TARGET" ]; then
    echo "Already at $TARGET; nothing to do"
    exit 0
fi

echo "Current $CURRENT, installing $TARGET"
sudo apt install -y "libwebcore=$TARGET"
```

Explanation: `dpkg-query -W -f='${Version}'` prints just the installed version. The script exits early if the target is already installed, so repeated runs make no change. `|| true` prevents a missing package from aborting the script under `set -e`. The `${Version}` format placeholder is a dpkg-query field, not a shell variable.

## Logging

Automation without logs is hard to trust. Good logs record:

- When a job started and ended.
- Which hosts were in scope.
- What changed on each host.
- Errors and their context.
- The result of verification.

For Ansible, the console output plus the `register` variables provide a record; redirect playbook output to a timestamped file. For PowerShell, use `Start-Transcript` or pipe output to a log file:

```powershell
# Illustrative: log a script run with a timestamp
$log = "C:\Lab\Logs\patch-$(Get-Date -Format yyyyMMdd-HHmmss).log"
Start-Transcript -Path $log
& C:\Lab\get-patch-status.ps1
Stop-Transcript
```

`Start-Transcript` records the session to a file. The timestamp in the filename prevents overwriting previous runs. Store logs where they cannot be altered by the hosts being patched, and retain them according to policy because they are evidence for [[Patch-Compliance]].

## Enterprise tools: WSUS, Configuration Manager, Intune

- WSUS (Windows Server Update Services) approves and distributes updates from an on-premises server. Automation comes from approval rules and scheduled synchronisations.
- Configuration Manager (SCCM) is a broader endpoint management platform that can deploy software updates with maintenance windows, collections, and reporting.
- Intune is the cloud-based equivalent, using update rings and policies as described in [[Windows-Update-for-Business]].

Automation in these tools means defining groups, maintenance windows, and automatic deployment rules once, then letting the platform execute and report. The same principles apply: stage rollouts, keep approval gates, verify results, and log everything.

## Summary

Patch automation is implemented with ad hoc Bash and PowerShell scripts, configuration management such as Ansible, operating-system schedulers, and enterprise update services. Ansible modules provide idempotent desired-state patching for Linux and Windows; PowerShell scripts gather hotfix and reboot status; cron, systemd timers, and Task Scheduler run jobs at defined times. Idempotence makes repeated runs safe, and detailed logging turns automation into evidence for compliance. The architecture these examples implement is explained in [[Automated-Patch-Management]].

## References

- [Ansible documentation: Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
- [Ansible collection: ansible.windows.win_updates module](https://docs.ansible.com/ansible/latest/collections/ansible/windows/win_updates_module.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-HotFix](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-hotfix) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Start-Transcript](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.host/start-transcript) — Microsoft, current. Accessed 2026-11-23.
- [systemd.timer man page](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) — freedesktop.org, current. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
