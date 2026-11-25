---
title: Windows Hardening
aliases:
  - Windows Security Hardening
tags:
  - operating-system-security
  - windows-security
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Hardening

> [!info]+ Key idea
> Windows hardening is the practice of reducing attack surface and strengthening defaults across accounts, services, permissions, boot, network and endpoint protections in a measured cycle.

## 1. Fundamentals

Hardening means configuring a system so that it is harder to attack. It starts from the idea that default settings favour usability and compatibility, not maximum security. Hardening changes those defaults deliberately.

Windows hardening covers many areas. Accounts and privileges reduce who can do what. Services and features reduce what runs. Permissions protect files and registry keys. Boot and encryption protect data at rest and startup integrity. Firewall and network settings limit exposure. Endpoint protections block common attack techniques. Audit settings provide visibility.

Hardening is not a single setting or product. It is a programme. It begins with a baseline, applies changes in a controlled way, measures the result and corrects drift. See [[Security-Baselines-Windows]].

The principle of least privilege guides much of the work. Accounts, services and processes should have only the rights they need. Removing unnecessary administrators and restricting service accounts often gives a larger security gain than adding a new product.

> [!note]+ Hardening trades usability
> Every restriction may affect an application or workflow. Test changes in a lab and roll them out in phases with a documented exception process.

## 2. Technical Internals

The hardening process can be organised as layers.

- Identity layer. Disable stale accounts, rename or disable the built-in Administrator where practical, use managed local administrator passwords, require strong authentication, and remove unnecessary privileges.
- Configuration layer. Apply CIS or Microsoft baselines through Group Policy, restrict UAC behaviour, configure LSA protection and Credential Guard, and disable legacy protocols such as LM and NTLMv1.
- Attack surface layer. Remove unused roles and features, stop unnecessary services, restrict startup locations, and apply Attack Surface Reduction rules.
- Data layer. Use BitLocker with TPM protection, apply NTFS permissions based on least privilege, and protect sensitive registry keys.
- Network layer. Enable the host firewall with narrow rules, require SMB signing where compatible, and restrict outbound traffic where practical.
- boot layer. Enable Secure Boot, verify TPM state, enable HVCI where compatible, and protect boot configuration.
- Monitoring layer. Enable advanced audit policy, PowerShell logging and Sysmon, then forward events to a central collector.

These layers overlap with components described throughout this chapter. For example, enabling LSA protection affects [[LSASS]], enabling Credential Guard changes [[NTLM]] and [[Kerberos-Windows]] behaviour, and enabling HVCI affects [[Driver-Signing]].

Hardening changes are applied through several mechanisms. Group Policy is preferred for domain machines. Local policy applies to workgroup machines. PowerShell is useful for verification and for one-time lab changes. Endpoint management platforms deploy settings to remote devices.

```mermaid
flowchart TD
    A["Select baseline"] --> B["Assess current state"]
    B --> C["Apply changes in a lab"]
    C --> D["Test application compatibility"]
    D --> E["Deploy in phases"]
    E --> F["Verify with audit scripts"]
    F --> G{"Drift detected"}
    G --> H["Investigate and correct"]
    H --> B
    G --> I["Maintain baseline"]
```

The loop emphasises that hardening is continuous. A one-time change decays as software and people alter configuration.

## 3. Security Analysis

Hardening reduces the number of usable attack paths. Removing local admin rights stops many privilege-escalation techniques. Disabling SMBv1 removes an old protocol with known weaknesses. Enabling logging makes an intrusion visible.

The main risk is operational disruption. A strict change can stop a critical application. The mitigation is staged deployment, a test group and a clear rollback plan.

A second risk is false confidence. A hardened baseline does not stop phishing, application vulnerabilities or stolen credentials used legitimately. Hardening must be combined with patch management, endpoint detection and identity controls.

A third risk is exception sprawl. Each exception adds an unmanaged path. Track exceptions with an owner and a review date. Remove them when the underlying application is updated.

> [!warning+] Document every exception
> An exception without an owner becomes permanent. Record the setting, the reason, the approver and a review date.

## 4. Practical Implementation

These commands assess common hardening settings. They are read-only.

```powershell
Get-LocalGroupMember -Group 'Administrators' | Select-Object Name, PrincipalSource
```

Get-LocalGroupMember lists members of the local Administrators group. Select-Object prints names and sources. Fewer members means a smaller privileged surface. Read only.

```powershell
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' |
    Select-Object LmCompatibilityLevel, RunAsPPL, LsaCfgFlags
```

Get-ItemProperty reads authentication hardening values. Select-Object prints NTLM compatibility, LSA protection and Credential Guard configuration. Read only.

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

Get-NetFirewallProfile reads firewall profiles. Select-Object prints state and default inbound action. All active profiles should be enabled with inbound blocked.

```powershell
Get-Service | Where-Object { $_.StartType -eq 'Automatic' -and $_.Status -eq 'Running' } |
    Select-Object -First 20 Name, DisplayName
```

Get-Service lists services. Where-Object keeps automatic and running ones. Select-Object limits output. This inventories the services that start at boot. Read only.

```powershell
auditpol /get /category:* | Select-String -Pattern 'Logon|Object Access|Detailed Tracking'
```

auditpol displays audit policy. The pipeline filters three important categories. Read only.

```powershell
Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, AntivirusSignatureLastUpdated
```

Get-MpComputerStatus reads Defender health. Select-Object prints protection state and signature age. Read only.

> [!important]+ No changes here
> Do not change accounts, services or policy from this exercise. Use a disposable virtual machine and Group Policy for any hardening experiment.

## 5. Advanced Topics

Application control is a higher level of hardening. Tools such as AppLocker or Windows Defender Application Control decide which binaries may run. This blocks malware that relies on execution from user-writable paths. It requires careful policy design to avoid breaking legitimate software.

Privileged access workstations apply hardening to the machines used by administrators. They separate administrative tasks from email and web browsing, reducing credential exposure. This is an identity architecture topic covered in `11-Identity-and-Access-Management/` by path text.

Hardening for servers differs from workstations. A domain controller focuses on directory security and protected accounts. A file server focuses on share permissions, auditing and ransomware protection. A web server focuses on service accounts and network exposure.

Researchers measure hardening effectiveness through attack simulations. A baseline that stops common techniques is more valuable than a long list of obscure settings. Focus on controls that address observed threats in the environment.

## Summary

Windows hardening reduces attack surface across identity, configuration, data, network, boot and monitoring layers. Apply a tested baseline in phases, verify with audit scripts, and manage exceptions. Hardening is continuous and must be combined with patching and detection.

## Cross-Links

- [[Security-Baselines-Windows]] supplies the settings.
- [[Group-Policy-Security]] deploys them.
- [[Windows-Security-Config-Audit-PS]] verifies them.
- [[Attack-Surface-Reduction]] and [[Credential-Guard]] are specific controls.

## References

- [Windows security baselines](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-baselines) — Microsoft. 2026. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [Windows hardening guidance](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/) — Microsoft. 2026. Accessed 2026-11-25.
- [Privileged access workstations](https://learn.microsoft.com/en-us/security/privileged-access-workstations/) — Microsoft. 2026. Accessed 2026-11-25.
- [Attack surface reduction](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/attack-surface-reduction) — Microsoft. 2026. Accessed 2026-11-25.
