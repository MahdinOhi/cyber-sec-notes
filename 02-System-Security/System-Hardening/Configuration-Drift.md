---
title: Configuration Drift
aliases:
  - Drift Detection
  - Configuration Drift Management
  - Drift Remediation
tags:
  - system-security
  - hardening
  - configuration
  - automation
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configuration Drift

> [!info]+ Key idea
>
> Configuration drift is the gap that appears when a host's real settings stop matching its approved baseline. It happens through updates, emergency fixes, manual changes, and automation conflicts. Drift is detected by comparing current state with a versioned baseline and is remediated by restoring the desired state, then finding and fixing the cause.

## What drift means and why it matters

A host is hardened at a point in time. Weeks later, a package upgrade rewrites a configuration file, an administrator disables a firewall rule to troubleshoot and forgets to restore it, or a new service appears. The host has drifted from its baseline. It may still be working perfectly, but it is no longer in the state that was assessed and approved.

Drift matters for three reasons:

- It silently removes controls. A single re-enabled service can reopen an attack path that was deliberately closed.
- It invalidates evidence. A compliance report from last month no longer describes the host.
- It creates inconsistency. Two hosts in the same role behave differently, so an incident affects them unpredictably.

Drift is the reason hardening is a loop rather than a one-time project. The monitoring and exception phases of [[Hardening-Methodology]] exist specifically to detect and manage it.

> [!note+] Drift versus an exception
>
> An exception is an approved, recorded deviation with an owner and expiry, described in [[Hardening-Methodology]]. Drift is an unapproved deviation. When a deviation appears, the first question is whether it is a managed exception; if not, it is drift and must be remediated or formally accepted.

## Causes of drift

Drift has many sources, and the fix depends on the cause:

- Package and operating-system updates that replace configuration files or add new services.
- Manual troubleshooting changes that are never reverted.
- Emergency fixes applied under time pressure without a change record.
- Configuration management tools with conflicting definitions, where two systems repeatedly overwrite each other.
- Backup restores that bring back an older configuration state.
- Application installers that open firewall ports or create accounts.
- Human error, such as changing a setting on the wrong host.
- Image rebuilding from an outdated golden image.

Each cause suggests a different prevention: patching procedures that reapply configuration, disciplined change records, a single authoritative configuration source, and regular validation.

## How drift is detected

Detection compares observed state with an expected state. Three approaches are common:

1. Scheduled validation runs the baseline's audit commands or a SCAP evaluation and reports deviations. This is covered in [[Security-Baseline-Validation]].
2. Configuration management check mode asks the management tool what it would change without changing it, for example Ansible's `--check`.
3. Event-driven detection watches the system for changes to critical files, services, accounts, and firewall rules using audit rules, Windows auditing, or endpoint telemetry.

```mermaid
flowchart TD
    A["Approved baseline version N"] --> B["Host runs normally"]
    B --> C["Change occurs: update, manual fix, installer"]
    C --> D{"Validation or check mode"}
    D -->|Matches baseline| B
    D -->|Deviation found| E{"Is it a managed exception?"}
    E -->|Yes| F["Confirm owner and expiry, keep monitoring"]
    E -->|No| G["Open drift incident and assess risk"]
    G --> H["Remediate: restore desired state or update baseline"]
    H --> I["Verify and record evidence"]
    I --> B
```

The decision at the centre matters. Not every deviation is bad: a legitimate business change may mean the baseline itself needs a new version. The mistake to avoid is silently accepting the deviation, because then the baseline no longer describes reality.

## Linux detection in practice

Ansible check mode is a simple way to ask whether a host matches a desired state. The exact playbook syntax is developed in [[System-Hardening-Automation]]; the concept is shown here.

```bash
# Purpose: report what an Ansible playbook would change without changing anything.
# Syntax: ansible-playbook <playbook> --check --diff
# Privileges: depends on the playbook; usually SSH access with sudo on the target.
ansible-playbook -i lab-inventory.ini harden-ssh.yml --check --diff
```

Illustrative output:

```text
# Example output (illustrative)
TASK [Ensure PermitRootLogin is no]
changed: [ubuntu-lab-01]
--- before
+++ after
@@ -1 +1 @@
-permitrootlogin yes
+permitrootlogin no
```

A `changed` result in check mode means the live host differs from the desired state. Running without `--check` would fix it. Possible errors: "UNREACHABLE" means SSH or inventory details are wrong; modules that cannot predict changes may report a false `changed`.

Manual checks complement automation. For example, a drift check for listening ports compares current output with an approved list, and `auditd` rules described in [[Logging-and-Auditing]] can watch configuration files for writes:

```bash
sudo ss -tulpen
sudo auditctl -l
sudo ausearch -k lab-config
```

## Windows detection in practice

PowerShell Desired State Configuration (DSC) expresses the desired state of a Windows node. In its push and pull modes the Local Configuration Manager periodically checks and corrects drift. Concepts are covered in [[System-Hardening-Automation]]; useful inspection commands include:

```powershell
# Purpose: inspect DSC compliance status on a node.
# Privileges: administrator.
Get-DscConfigurationStatus

# Show the current applied configuration:
Get-DscConfiguration
```

Illustrative output:

```text
# Example output (illustrative)
Status     : Success
Duration   : 00:00:12.3450000
RebootRequested : False
NumberOfResources : 8
```

`Status: Failure` or resources reporting non-compliance indicate drift or a configuration error. Possible errors: the DSC cmdlets may be absent on older PowerShell versions; check the installed version.

Group Policy introduces its own drift picture. Domain-joined hosts refresh policy periodically, so a local change may be overwritten at the next refresh, which is useful for correction but can surprise an administrator troubleshooting a problem. Use `gpresult /r` and Policy Analyzer to see which settings are actually applied, as described in [[Secure-System-Baselines]].

## Puppet and other systems

Puppet uses a declarative model: the administrator describes desired state, and the agent periodically applies it. It reports each resource as changed or in sync, which is a direct drift signal. Chef, Salt, and cloud-native configuration services work similarly. The choice of tool matters less than three properties:

- The desired state is stored in version control, so changes are reviewed.
- The tool runs continuously or on a schedule, not only at build time.
- Its compliance results are collected centrally, so drift on one host is visible.

## Remediation

When drift is confirmed, the response follows a fixed sequence:

1. Assess the deviation. Is it harmless, a managed exception, or a security gap?
2. Preserve evidence if the change might be malicious, saving logs and file copies before correcting anything; see [[Logging-and-Auditing]].
3. Restore the desired state using the configuration management tool or the documented command.
4. Verify with `ansible-playbook --check`, `Get-DscConfigurationStatus`, or the baseline audit command.
5. Update the change record and the drift register with the cause and the fix.
6. Fix the root cause: a patch procedure that rewrites a file, an installer that opens a port, or a second tool that fights the first.

> [!warning]+ Do not blindly auto-remediate everything
>
> Automatic correction is powerful, but a flawed desired state will be enforced everywhere at once. Test baseline changes in a lab, use staged rollout, and keep a rollback. A drift alert may also be the first sign of an intrusion, so preserve evidence before an automated tool overwrites it.

## Common mistakes

- Treating a compliance scan as a point-in-time report and never repeating it.
- Allowing multiple tools to manage the same setting without agreement.
- Ignoring drift because the host "still works."
- Auto-remediating without investigating whether the change was malicious.
- Forgetting that a baseline update is required when a legitimate change is approved; the old baseline then generates permanent false alerts.
- Not recording who made the original change, which prevents the root cause from being fixed.

## Advanced considerations

Drift detection becomes more valuable as the fleet grows. Effective programmes correlate drift data with patching and vulnerability data, so a host that has drifted and is also missing a patch is prioritised. Machine learning is sometimes used to detect unusual configuration changes, but the fundamentals remain a versioned baseline and continuous comparison.

Container and cloud environments have short-lived hosts, so drift is often handled by replacing instances rather than repairing them. The principle is the same: the desired state is defined in code, observed continuously, and anything that differs is restored or replaced.

## Drift metrics and reporting

A drift programme should report more than a count of differences. Useful metrics include:

| Metric | What it tells you |
|---|---|
| Number of hosts off baseline | The scale of the problem at a point in time |
| Age of the oldest open drift item | Whether deviations are being resolved or accumulating |
| Drift by control category | Which area, such as firewall or logging, is least stable |
| Recurring controls | Which settings are repeatedly changed, pointing to a root cause |
| Time to remediate | Whether the process responds fast enough for the risk |
| Managed exceptions versus unmanaged drift | Whether deviations are being governed |

A recurring control is especially informative. If the SSH configuration drifts every week, the cause is probably an update procedure or an installer, and fixing that cause removes the symptom permanently. If drift is spread evenly across many unrelated controls, the likely cause is that the baseline is outdated or automation is not being applied at all.

Reports should be generated on a fixed schedule and shared with the system owners, not only with the security team. Owners are the people who can explain why a change happened and authorise either remediation or a baseline update. [[Security-Baseline-Validation]] describes the evidence format that these reports extend.

## Summary

Configuration drift is any unapproved difference between a host and its baseline. It is a normal condition in any living system rather than an exceptional failure; the measure of a good programme is how quickly it is noticed and corrected, and whether the same cause is allowed to produce the same deviation again. It arises from updates, manual changes, installers, and conflicting automation. Detect it with repeated baseline validation, Ansible check mode, DSC or Puppet reporting, and file auditing. Assess each deviation, preserve evidence where needed, restore the desired state, verify, and fix the cause instead of only the symptom.

## References

- [NIST SP 800-128: Guide for Security-Focused Configuration Management of Information Systems](https://doi.org/10.6028/NIST.SP.800-128) — NIST, 2011. Accessed 2026-11-23.
- [Ansible: Check Mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html) — Red Hat / Ansible, current. Accessed 2026-11-23.
- [PowerShell Desired State Configuration overview](https://learn.microsoft.com/en-us/powershell/scripting/dsc/overview) — Microsoft Learn, current. Accessed 2026-11-23.
- [Puppet documentation: overview](https://puppet.com/docs/puppet/latest/puppet_index.html) — Puppet, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
