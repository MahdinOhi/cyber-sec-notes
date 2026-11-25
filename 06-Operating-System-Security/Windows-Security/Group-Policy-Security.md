---
title: Group Policy Security
aliases:
  - Windows Group Policy
tags:
  - operating-system-security
  - windows-security
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Group Policy Security

> [!info]+ Key idea
> Group Policy is the Windows mechanism that applies configuration and security settings to computers and users from a central directory, and it is both a major hardening tool and a powerful attacker target.

## 1. Fundamentals

Group Policy is a framework for managing Windows settings. Administrators create Group Policy Objects, shortened to GPOs, in Active Directory and link them to sites, domains or organizational units. Computers and users retrieve applicable policy during startup, logon and periodic refresh cycles.

Security is one of the largest areas of Group Policy. It can set password and lockout policy, user rights assignment, audit policy, service behaviour, registry values, file permissions, firewall rules and script execution. It can restrict removable media, control User Account Control behaviour and deploy security baselines.

A GPO contains a computer configuration part and a user configuration part. Computer settings apply at startup and affect the machine regardless of who logs on. User settings apply at logon and follow the user. When settings conflict, computer configuration is applied after user configuration for many policy areas.

Policy processing follows an order that administrators abbreviate as LSDOU: local policy, site policy, domain policy, organizational unit policy. Later settings generally overwrite earlier ones unless the setting is configured to merge. Block inheritance and enforced links modify this order.

> [!note]+ Policy versus preference
> Group Policy Preferences can set registry values and local group membership but are not enforced after refresh. Group Policy settings are managed and reapplied. Attackers abuse preferences because old credentials could be stored in related XML files.

## 2. Technical Internals

A GPO has two storage parts. The Group Policy Container in Active Directory holds metadata such as version and links. The Group Policy Template is a folder on domain controllers that holds the actual settings, scripts and registry files.

During processing, the Group Policy client service on a machine reads the list of applicable GPOs in order. It downloads any changed templates and applies the settings through client-side extensions. Each extension handles an area such as security settings, registry, scripts, software installation or folder redirection.

Security settings are applied through a dedicated extension. It writes to local policy stores such as the Security Database, the registry and the audit policy database. Those values are then read by LSASS and other components. This is how a central setting becomes local enforcement.

Group Policy refresh happens every 90 minutes by default with a random offset. Some settings require a reboot or logoff to take effect. Administrators can trigger a refresh with the gpupdate command. The Resultant Set of Policy tool reports which settings actually apply to a computer and user, which is essential when several GPOs overlap.

Security filtering controls which principals receive a GPO. By default Authenticated Users must have read and apply rights. WMI filtering can limit application based on operating system or other facts. Loopback processing changes the order so that user settings from the computer's organizational unit apply, which is useful on shared servers and kiosks.

```mermaid
flowchart TD
    A["Computer starts or user logs on"] --> B["Group Policy client reads GPO list"]
    B --> C["Local policy applied first"]
    C --> D["Site policies applied"]
    D --> E["Domain policies applied"]
    E --> F["Organizational unit policies applied"]
    F --> G["Client-side extensions write local settings"]
    G --> H["LSASS and other services enforce settings"]
    H --> I["Resultant policy reported to administrator"]
```

The ordered chain shows why a setting can be overridden. The last applicable GPO usually wins, unless a link is enforced or inheritance is blocked.

## 3. Security Analysis

Group Policy is a high-value administrative tool and therefore a high-value target. An attacker who can edit a GPO can deploy a script to every machine in its scope. This is one of the fastest ways to achieve large-scale compromise. Restrict who can create and edit GPOs, and monitor changes closely.

Group Policy Preferences contained a well-known weakness. Older preferences for local groups and mapped drives could store credentials in XML files inside the SYSVOL share. Those files were readable by all domain users, and Microsoft published the AES key. Legacy GPOs may still contain them. Search for cpassword entries in SYSVOL and remove them.

A second risk is misapplication. A GPO linked to the wrong organizational unit can remove administrative rights or enable insecure settings across an entire department. Use Resultant Set of Policy to verify before wide rollout.

A third risk is startup and logon scripts. A script stored in SYSVOL that is writable by too many accounts can be replaced with a malicious one. Protect script folders and sign scripts where practical.

> [!warning]+ GPO write access is domain-wide power
> Editing a GPO can execute code on every computer in its scope. Treat GPO permissions with the same care as domain administrator rights.

## 4. Practical Implementation

These commands inspect Group Policy. They are read-only.

```powershell
gpresult /R
```

The gpresult command reports policy results. The R parameter produces a summary of applied GPOs for the current user and computer. Output lists the last application time and the GPO names. No settings are changed.

```powershell
Get-GPResultantSetOfPolicy -ReportType Html -Path 'C:\Temp\gpo-report.html'
```

Get-GPResultantSetOfPolicy generates a detailed report. ReportType selects HTML output and Path names the destination file. This writes a report file but does not change policy. Choose a writable path in a lab and delete the report afterwards.

```powershell
Get-ComputerInfo | Select-Object CsName, Domain, OsName
```

Get-ComputerInfo reads system facts. Select-Object prints computer name, domain and operating system. Domain membership determines whether Group Policy applies from Active Directory.

```powershell
Get-Command gpupdate -Syntax
```

Get-Command prints syntax for gpupdate. The command can trigger a refresh, which is a state change, so learn its parameters before use, for example Force and Wait.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational' -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the Group Policy operational log. MaxEvents limits output. This is a read-only way to see processing errors and timings.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLUA
```

This reads one UAC policy value that may have been set by Group Policy. It confirms that central policy reached the local registry. It is read-only.

> [!important]+ Lab boundary
> Do not edit GPOs in production during study. Changing a GPO can affect many machines. Use a lab domain with a single test organizational unit.

## 5. Advanced Topics

Security baselines are often deployed as GPOs. Microsoft provides baseline packages that can be imported into Active Directory. CIS benchmarks provide similar guidance. [[Security-Baselines-Windows]] explains the sources and the trade-offs.

Group Policy interacts with Local Group Policy on stand-alone machines. The local GPO is processed first and can be overwritten by domain policy. Administrators use local policy on workgroup machines to achieve similar hardening.

Resultant Set of Policy planning mode simulates settings before applying them. This is valuable for change control because it answers what would happen without actually changing anything.

Researchers study GPO abuse for lateral movement. Finding GPOs that reference writable paths, discovering scripts with weak permissions, and enumerating GPOs that apply to high-value servers are common reconnaissance steps. Monitoring directory changes and SYSVOL file changes detects this activity.

For defenders, the key controls are delegation review, regular scans for legacy preference credentials, restricted script folders, and alerting on GPO creation or modification. Event identifiers in the Group Policy and directory service logs support these detections.

## Summary

Group Policy centrally applies configuration and security settings to computers and users. Processing follows a fixed order, and the Resultant Set of Policy shows what actually applies. It is a strong hardening tool but also a high-impact attack target through GPO editing, legacy preference credentials and writable scripts.

## Cross-Links

- [[Security-Baselines-Windows]] uses Group Policy for deployment.
- [[Windows-Hardening]] applies many of these settings.
- [[UAC-Windows]] settings are commonly deployed through policy.
- [[Windows-Security-Config-Audit-PS]] verifies settings locally.

## References

- [Group Policy overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/group-policy) — Microsoft. 2026. Accessed 2026-11-25.
- [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing) — Microsoft. 2026. Accessed 2026-11-25.
- [Resultant Set of Policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft. 2026. Accessed 2026-11-25.
- [Group Policy Preferences cpassword](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/preferences/passwords-in-group-policy-preferences) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
