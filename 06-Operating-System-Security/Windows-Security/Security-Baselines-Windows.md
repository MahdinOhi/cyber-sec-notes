---
title: Security Baselines for Windows
aliases:
  - Windows Security Baseline
  - Windows Hardening Baseline
tags:
  - operating-system-security
  - windows-security
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Security Baselines for Windows

> [!info]+ Key idea
> A security baseline is a documented, tested set of Windows settings that establishes a known minimum security posture and gives auditors a stable reference for comparison.

## 1. Fundamentals

A security baseline is a collection of configuration values chosen to reduce risk. It covers areas such as password policy, lockout policy, user rights, audit settings, service configuration, firewall rules and exploit protections. The baseline is not a complete security programme. It is a starting state that can be measured.

Organizations use baselines for three reasons. They establish consistency across many machines. They provide a reference for audits. They give administrators a tested set of settings that avoids guesswork.

Several authoritative sources publish Windows baselines. Microsoft publishes Security Compliance Toolkit packages aligned with each Windows release. The Center for Internet Security publishes CIS Benchmarks with different profiles for different environments. NIST provides control catalogues rather than a single Windows setting list, mainly through SP 800-53 and SP 800-171.

Baselines differ in strictness. A CIS Level 1 profile is intended to be practical with limited operational impact. Level 2 is stricter and may affect usability. Microsoft baselines follow a similar idea of balancing security and functionality. Choose a profile based on the system's role and risk.

> [!note]+ Baseline is not compliance
> Applying a baseline does not make a system compliant with a law or standard. Compliance requires policy, process, evidence and continuous monitoring in addition to settings.

## 2. Technical Internals

A baseline defines settings and their expected values. Each setting maps to a location in Windows: a registry value, a security policy database entry, a service state, a firewall rule or a file permission. Auditing tools read those locations and compare them with the expected values.

Microsoft Security Compliance Toolkit packages include baseline policy objects and documentation. Administrators import the policies into Group Policy or apply them locally. The packages are version-specific because Windows adds and removes settings between releases.

CIS Benchmarks use numbered recommendations and provide scoring tools. Each item states why the setting matters, what risk it reduces and how to configure it. The benchmark distinguishes levels and profiles so that an organization can select an appropriate strictness.

NIST SP 800-53 Rev. 5 provides a control catalogue organized into families such as Access Control, Audit and Accountability, and System and Services Acquisition. A Windows baseline implements many of these controls technically. SP 800-171 applies to protected data in non-federal systems.

Baseline drift is the difference between the intended state and the current state. It happens because users change settings, software installers modify configuration, and updates introduce new options. Continuous auditing detects drift. Group Policy can correct managed settings automatically.

```mermaid
flowchart TD
    A["Select baseline source"] --> B["Map settings to Windows locations"]
    B --> C["Deploy through Group Policy or local policy"]
    C --> D["System applies settings"]
    D --> E["Audit tool reads current state"]
    E --> F{"Matches baseline"}
    F --> G["Record compliant state"]
    F --> H["Record drift and remediate"]
    H --> C
```

The loop shows that a baseline is a cycle, not a one-time task. Deployment, measurement and correction repeat.

## 3. Security Analysis

Baselines reduce risk by eliminating known weak defaults. They also make change visible. When an auditor reports that a setting differs from the baseline, the organization can decide whether the difference is justified.

The main risk is blind application. A strict baseline can break applications that depend on legacy protocols or broad permissions. Test in a lab and use a phased rollout. Document every exception with a reason and an owner.

A second risk is version mismatch. A baseline written for one Windows build may contain settings that do not exist or have changed meaning in another. Verify that the baseline matches the operating system version and update it when the platform changes.

A third risk is that baselines focus on settings, not behaviour. A system can match every baseline item and still be compromised through a phishing attack or an unpatched application vulnerability. Baselines must be combined with patch management, endpoint detection and identity controls.

> [!warning]+ Exceptions need ownership
> An undocumented baseline exception becomes a permanent gap. Record the setting, the reason, the approver and a review date for every deviation.

## 4. Practical Implementation

These commands read settings commonly found in baselines. They are safe.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, OsVersion, OsBuildNumber
```

Get-ComputerInfo reads system facts. Select-Object prints edition, version and build. This determines which baseline version applies.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' |
    Select-Object LmCompatibilityLevel, RunAsPPL, NoLmHash
```

Get-ItemProperty reads authentication hardening values. Select-Object prints NTLM compatibility, LSA protection and LM hash storage. Missing values mean the default applies. This is read-only.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, PromptOnSecureDesktop, FilterAdministratorToken
```

This reads UAC-related baseline settings. Select-Object prints the master switch, secure desktop setting and administrator filtering. Read only.

```powershell
auditpol /get /category:* | Select-String -Pattern 'Logon|Object Access|Privilege Use'
```

The auditpol command displays audit policy. The get parameter displays and the category wildcard selects all categories. The pipeline filters three important categories with Select-String. This is read-only.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

Get-NetFirewallProfile reads firewall profile state. Select-Object prints profile name, enabled state and default inbound action. Check that Domain, Private and Public profiles match the baseline.

```powershell
Get-Service -Name WinDefend | Select-Object Name, Status, StartType
```

Get-Service reads a service. The Name parameter selects Microsoft Defender Antivirus. Select-Object prints status and start type. This is one baseline item that can affect endpoint protection.

> [!important]+ No writes
> Do not change these values directly for this exercise. Deploy changes through Group Policy in a lab and document the result. A wrong firewall or LSA setting can break remote access.

## 5. Advanced Topics

Baseline automation compares many settings and produces a report. [[Windows-Security-Config-Audit-PS]] builds a safe collection script. For enterprise scale, Microsoft provides policy analyzer tools that compare policy objects and identify drift. CIS provides scoring tools that produce a compliance percentage.

Baselines and Group Policy interact. A baseline setting deployed by GPO is reapplied at refresh, so a local change disappears. A baseline value that is not managed locally may drift permanently. Know which settings are enforced and which are advisory.

Security baselines for specialized roles differ. A domain controller has different recommendations from a member server or a workstation. A machine that runs a legacy application may require exceptions. Role-based baselines avoid applying workstation rules to servers where they do not fit.

Researchers study baseline effectiveness. Measurements show that many breaches involve missing basic controls such as disabling LM hashes, enabling logging or restricting local administrators. A well-applied baseline addresses these common gaps. It cannot replace detection and response.

## Summary

A security baseline is a tested set of settings from sources such as Microsoft, CIS and NIST. It provides consistency and an audit reference. Baselines must match the operating system version, be tested before rollout and be checked continuously. Exceptions need documentation and ownership.

## Cross-Links

- [[Group-Policy-Security]] deploys baseline settings.
- [[Windows-Hardening]] develops a practical methodology.
- [[Windows-Security-Config-Audit-PS]] collects evidence.
- NIST SP 800-53 Rev. 5 is maintained in `12-Security-Standards-and-Frameworks/` as path text.

## References

- [Security Compliance Toolkit](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-compliance-toolkit) — Microsoft. 2026. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [NIST SP 800-171 Rev. 2](https://doi.org/10.6028/NIST.SP.800-171r2) — NIST. 2020. Accessed 2026-11-25.
- [Windows security settings](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/) — Microsoft. 2026. Accessed 2026-11-25.
- [Security baseline documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-baselines) — Microsoft. 2026. Accessed 2026-11-25.
