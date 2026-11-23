---
title: Hardening Methodology
aliases:
  - Hardening Workflow
  - Hardening Process
  - Hardening Lifecycle
tags:
  - system-security
  - hardening
  - process
  - change-management
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Hardening Methodology

> [!info]+ Key idea
>
> Reliable hardening follows a closed loop: know what you have, decide the target state, measure the gap, plan and test the change, deploy it, verify it, monitor it, and handle exceptions with an owner and an expiry date. Skipping any phase turns hardening into a guess that cannot be audited or safely repeated.

## Why a methodology is needed

An administrator who hardens a machine by following memory and habit will produce a result that depends on that person's attention on that day. The machine may end up with a strong firewall but a weak root password, or with services disabled that somebody later re-enables. Worse, there is no record of what was done, so nobody can tell whether the machine is still hardened after an update.

A methodology solves three problems at once. It makes the result repeatable, so two hosts built from the same process end up in the same state. It makes the result verifiable, because each phase produces evidence. And it makes the result safe, because planning, testing, and rollback are built into the process rather than added when something breaks.

The nine phases used in this series are:

1. Inventory
2. Baseline selection
3. Gap assessment
4. Change planning
5. Testing
6. Deployment
7. Verification
8. Monitoring
9. Exception handling

Phases 1 to 3 decide what to do. Phases 4 to 7 do it safely. Phases 8 and 9 keep the result correct over time.

> [!note+] Relationship to other lifecycles
>
> This workflow is a specific application of the general [[Security-Lifecycle]] from Module 1. Patching has its own lifecycle in [[Patch-Lifecycle]] (Module 4), and vulnerability handling has its own in [[Vulnerability-Management-Lifecycle]] (Module 5). Hardening and patching overlap at the deployment step but are not the same process: hardening changes configuration, patching changes code.

## The workflow at a glance

The diagram below shows the full loop, including the two feedback paths that are most often forgotten: a failed verification sends the change back to planning, and an exception sends a known gap into a monitored, time-limited state instead of leaving it invisible.

```mermaid
flowchart TD
    A["1. Inventory<br/>hosts, OS, roles, accounts, services, ports"] --> B["2. Baseline selection<br/>CIS / STIG / vendor / tailored"]
    B --> C["3. Gap assessment<br/>compare current state with target"]
    C --> D{"4. Change planning<br/>risk, owner, rollback, window"}
    D -->|Approved| E["5. Testing<br/>isolated VM, snapshot, canary"]
    E -->|Pass| F["6. Deployment<br/>staged, idempotent, logged"]
    E -->|Fail| D
    F --> G["7. Verification<br/>re-scan, command evidence, sign-off"]
    G -->|Pass| H["8. Monitoring<br/>logs, drift detection, alerting"]
    G -->|Fail| R["Rollback to last known good state"]
    R --> D
    H --> I{"9. Exception handling<br/>gap accepted?"}
    I -->|No| C
    I -->|Yes, time-limited| J["Register exception<br/>owner, rationale, compensating control, expiry"]
    J --> H
    H -. periodic re-assessment .-> C
```

The loop is deliberately closed: monitoring feeds a new gap assessment, so the process repeats as software, threats, and business needs change. The next sections explain each phase and the commands or artefacts it produces.

> [!warning]+ Before you run any command in this workflow
>
> Commands that stop services, change firewall rules, disable accounts, or alter boot settings can cause an outage or lock you out. Work in an isolated lab on `192.168.56.0/24`, take a VM snapshot or restore point first, keep console or out-of-band access available, and have a written rollback for every change. Dummy credentials for the examples are `labuser` / `P@ssw0rd-Lab-Only`.

## Phase 1: Inventory

You cannot harden what you have not identified. Inventory answers four questions: what hosts exist, what role does each play, what software and accounts are present, and what is currently reachable.

On a Linux lab host, a first inventory might look like this:

```bash
# Purpose: collect basic host identity and OS version.
# Privileges: none for most of these; sudo for package and shadow-file views.
hostnamectl
cat /etc/os-release

# Purpose: list installed packages (Debian/Ubuntu).
dpkg -l

# On RHEL-family systems use: rpm -qa

# Purpose: list local users and groups.
cut -d: -f1 /etc/passwd
getent group

# Purpose: list running services and listening sockets (explained in detail later).
systemctl list-units --type=service --state=running
sudo ss -tulpen
```

Illustrative output from `hostnamectl` on a lab VM:

```text
# Example output on Ubuntu 24.04 (illustrative)
   Static hostname: ubuntu-lab-01
         Icon name: computer-vm
           Chassis: vm
    Virtualization: oracle
  Operating System: Ubuntu 24.04 LTS
            Kernel: Linux 6.8.0-31-generic
      Architecture: x86-64
```

On Windows, the equivalent discovery uses PowerShell. `Get-ComputerInfo` reports the OS build, `Get-Service` lists services, `Get-LocalUser` lists accounts, and `Get-NetTCPConnection` shows listening ports:

```powershell
# Purpose: report OS and hardware information. Privileges: none.
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsBuildNumber

# Purpose: list services currently running. Privileges: none.
Get-Service | Where-Object { $_.Status -eq 'Running' }

# Purpose: list local user accounts. Privileges: administrator for full detail.
Get-LocalUser

# Purpose: list listening TCP ports with the owning process ID.
Get-NetTCPConnection -State Listen
```

Possible errors: `Get-LocalUser` requires the `Microsoft.PowerShell.LocalAccounts` module, which is present in Windows 11 and Server 2022 but not in some Nano Server installs. On Linux, `ss` may be missing on very minimal images and must be installed from the `iproute2` package.

Security implication: inventory data itself is sensitive. A list of hosts, versions, and accounts is a targeting guide, so store it in an access-controlled location and do not paste it into public channels. Verification: the inventory is complete when every host in the change scope appears once with an owner and a role.

## Phase 2: Baseline selection

A baseline is the agreed target state: a specific set of settings considered acceptable for a host of a given role. [[Secure-System-Baselines]] explains the sources; for this phase the important decision is to choose a baseline consciously rather than inventing settings ad hoc.

Selection follows three rules:

- Match the platform and version. A CIS Benchmark for Ubuntu 24.04 is not the same as one for 22.04, because service names and default configurations change.
- Match the role. A database server, a web server, and a workstation have different required services, so their tailored baselines differ.
- Record the source and version. "We hardened it" is not auditable; "we applied CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0, Level 1, with three documented exceptions" is.

Where a dedicated platform guide exists, use it. For Windows, the Microsoft Security Compliance Toolkit publishes recommended security baseline packages that align with Group Policy settings. For Linux, CIS Benchmarks and DISA STIGs provide numbered controls with audit commands. [[CIS-Benchmarks]] details how a benchmark is structured and how levels and scoring work.

The output of this phase is a baseline document with, for each setting: an identifier, the required value, the rationale, the audit command, the remediation command, and whether it is mandatory for this role.

## Phase 3: Gap assessment

A gap assessment measures the difference between current state and the selected baseline. This is measurement, not change: nothing is modified in this phase.

Common assessment approaches:

- A scripted audit that runs the benchmark's audit commands and outputs pass or fail per control. [[Security-Baseline-Validation]] shows this in detail.
- The OpenSCAP tool chain, which evaluates SCAP content such as the OVAL-based profiles published for Red Hat and Ubuntu.
- The Microsoft Security Compliance Toolkit and Policy Analyzer for Windows, which compare current policy settings with a recommended baseline.
- A lightweight local audit such as Lynis, useful for discovering issues but not a substitute for the chosen baseline.

A minimal Linux gap check for one CIS-style control, verifying that SSH root login is disabled, looks like this:

```bash
# Purpose: check the effective SSH root-login setting without changing it.
# Privileges: root or sudo, because sshd_config is root-owned.
sudo sshd -T | grep '^permitrootlogin'

# Example output on Ubuntu 24.04 (illustrative):
# permitrootlogin no
```

`sshd -T` prints the effective configuration after all includes are applied, which is more reliable than grepping the file by hand. If the output were `yes`, that line would be a recorded gap, not an immediate edit.

Output should be a gap register: control ID, current value, required value, severity, affected hosts, and a reference to the baseline version. Gaps are grouped so they can be fixed in logical batches.

## Phase 4: Change planning

Each batch of gaps becomes a change record. A good change record contains:

- A unique change ID and a short description of the intended state.
- The baseline control IDs addressed.
- The exact commands or policy objects to be applied.
- A risk statement: what might break and which users or services are affected.
- A rollback procedure with the exact reverse commands.
- A maintenance window and a named change owner.
- A communication plan, so users know about expected disruption.
- The verification method and the evidence to be retained.

> [!important]+ Plan for the failure case first
>
> Before approving a change, answer: if this disables the wrong service or blocks the management port, how do we get back in? For remote hosts the answer might be a console session, a keyboard-video-mouse over IP device, or a cloud provider's serial console. If there is no answer, the change is not ready.

High-risk changes deserve extra safeguards. Firewall default-deny, SSH authentication changes, account lockouts, disk encryption, and firmware passwords can all cut access. For these, require two-person review and a tested rollback in the lab before production deployment.

## Phase 5: Testing

Testing proves the change works and reveals collateral damage before it affects users. The sequence is:

1. Clone the target host or build an equivalent VM from the same image.
2. Take a snapshot immediately before the change.
3. Apply the change in the lab using the exact commands from the change record.
4. Run the verification commands and the gap-assessment commands again.
5. Exercise normal workloads: log in as a regular user, start the application, connect from an approved client.
6. Deliberately test the rollback once, so the reverse procedure is known to work.
7. Record the results and any unexpected behaviour.

> [!tip]+ Use a canary group for deployment risk
>
> After lab testing, apply the change to a small, low-impact group of real hosts (a canary) and watch it for a defined period before the wider rollout. This catches differences between the lab clone and reality, such as a forgotten service dependency.

## Phase 6: Deployment

Deployment applies the tested change to the target hosts in a controlled way. Three rules keep it safe:

- Stage the rollout. Apply to one host or a small group, verify, then continue. Do not change an entire fleet at once.
- Prefer idempotent methods. An idempotent operation produces the same final state whether it runs once or ten times, which makes retries safe. [[System-Hardening-Automation]] explains how Ansible and Desired State Configuration provide this property.
- Keep a log. Record the change ID, timestamps, hosts affected, the operator, and the command output. This log is the evidence that the change happened as planned.

A simple idempotent Linux example is ensuring a service is stopped and disabled:

```bash
# Purpose: stop a service now and prevent it starting at boot.
# Privileges: root or sudo. WARNING: confirm the service is not required first.
sudo systemctl stop avahi-daemon.service
sudo systemctl disable avahi-daemon.service

# Verify the result:
systemctl is-active avahi-daemon.service
systemctl is-enabled avahi-daemon.service
```

Expected illustrative output after a successful change:

```text
# Example output on Ubuntu 24.04 (illustrative)
inactive
disabled
```

If `is-enabled` returns `masked`, the unit was masked by another policy; if it returns `enabled`, the disable did not take effect, often because a package or another unit re-enables it. Both cases require investigation rather than repetition.

Windows equivalents and the stronger `mask` operation are explained in [[Service-Management]].

## Phase 7: Verification

Verification is the gate that decides whether the change succeeded. It has two parts:

- Functional verification confirms the system still does its job. If hardening SSH broke legitimate logins, the change has failed even if the security setting is correct.
- Security verification confirms the intended control is in effect, by re-running the audit command from the gap assessment and checking that the gap is closed.

Evidence should be captured, not just observed. Save command output with timestamps to a change record or evidence repository. For example:

```bash
# Purpose: capture verifiable evidence for a firewall rule change.
sudo nft list ruleset | tee /var/log/evidence/change-CHG-0142-nft.txt
```

For a Windows baseline change, `Get-WinEvent` can prove that policy was applied, and Policy Analyzer or `gpresult /h` can prove which Group Policy objects are in effect. These commands are detailed in [[Logging-and-Auditing]] and [[System-Hardening-Automation]].

> [!warning]+ A failed verification is not a minor issue
>
> If verification fails, do not mark the change complete and move on. Roll back to the last known good state, record what happened, and return to change planning. An unverified hardening change is worse than no change, because it creates a false belief that the system is protected.

## Phase 8: Monitoring

Monitoring keeps the hardened state visible between formal assessments. Three kinds of signal matter:

- Configuration drift: a setting that changes back, often because a package update rewrote a file or an administrator made an ad-hoc fix. See [[Configuration-Drift]].
- Security events: failed logins, new services, privilege use, and audit records. See [[Logging-and-Auditing]].
- Baseline compliance over time: a periodic re-scan that answers "are we still compliant?" [[Security-Baseline-Validation]] covers the reporting side.

Monitoring needs a baseline of normal behaviour to compare against, which is why logging should be enabled before hardening changes are deployed. It also needs reliable time, or events from different hosts cannot be correlated; see [[Time-Synchronization]].

Alerts should be actionable. An alert that fires on every legitimate service restart will be ignored, so tune thresholds and document the expected response.

## Phase 9: Exception handling

Not every gap can be closed. An application may require a protocol that the baseline forbids, or a legacy device may not support modern authentication. Pretending the gap does not exist is the worst option. A managed exception has five fields:

- The specific control and the host or service it applies to.
- A business rationale written by the system owner.
- A risk assessment describing the exposure and who could exploit it.
- A compensating control, such as network segmentation, extra logging, or a stricter firewall rule.
- An owner, an approval, and an expiry date, after which the exception is reviewed or removed.

Exceptions must be reviewed on a fixed schedule and included in compliance reports. An exception without an expiry date becomes permanent by default. If the compensating control fails, the exception should be suspended until it is restored.

> [!note]+ Exception versus accepted risk
>
> An exception is a time-limited deviation from a baseline with a named owner. Accepted risk is the formal decision to live with a risk that cannot be mitigated immediately. They are related but not identical; both are recorded in the risk register used by [[Vulnerability-Acceptance]] in Module 5.

## Rollback: the safety net across all phases

A rollback plan is not a paragraph that says "undo the change." It is a tested set of exact reverse operations. Examples used in this module include:

```bash
# Rollback for a disabled and stopped service (run only if needed):
sudo systemctl enable --now avahi-daemon.service

# Rollback for an enable/mask operation:
sudo systemctl unmask service-name.service
sudo systemctl enable service-name.service
```

For firewall changes, the reverse command depends on the tool and is shown in [[Firewall-Configuration]]. For disk encryption, rollback means using the saved recovery key, not reformatting. For firmware settings, rollback means re-entering the previous value with physical access. The rule is the same everywhere: write the reverse command before applying the forward command, and test it in the lab.

## Records and responsibilities

A mature hardening programme keeps four records: the inventory, the selected baseline with version, the change and verification log, and the exception register. Each change has an owner, each exception has an owner, and each host has an owner. Roles are separated so that the person who approves a change is not always the person who applies it, which reflects [[Separation-of-Duties]].

These records are also what make automation safe. [[System-Hardening-Automation]] shows how to encode the baseline so that the deployed state can be checked continuously rather than only during a yearly audit.

## Common failure modes

- Starting with tools instead of inventory: automation applied to an unknown fleet spreads mistakes quickly.
- Choosing a baseline without tailoring it to the host role, then disabling required services to reach full compliance.
- Treating a scan score as proof of security rather than as one input to verification.
- Deploying before testing rollback.
- Logging changes but never reviewing logs, so drift goes unnoticed.
- Allowing exceptions to accumulate without review.
- Hardening a machine but not the build image, so every rebuilt machine starts insecure again.

## Summary

Hardening is a closed loop of inventory, baseline selection, gap assessment, change planning, testing, deployment, verification, monitoring, and exception handling. Each phase produces evidence, and each risky change carries a tested rollback. The methodology turns configuration work from a one-off task into a repeatable, auditable process that can be automated and continuously checked.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-128: Guide for Security-Focused Configuration Management of Information Systems](https://doi.org/10.6028/NIST.SP.800-128) — NIST, 2011. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit and Baselines](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft, current. Accessed 2026-11-23.
- [systemd.service manual page](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org, current. Accessed 2026-11-23.
- [Ansible: Check Mode and "Check" Mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
