---
title: Windows Security Auditing
aliases:
  - Windows Audit Policy
tags:
  - operating-system-security
  - windows-security
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Security Auditing

> [!info]+ Key idea
> Windows security auditing is the policy framework that decides which security-relevant actions generate events, and it must be configured together with object SACLs to produce useful evidence.

## 1. Fundamentals

Auditing is the recording of security-relevant events. Windows uses advanced audit policy to control what is recorded. Policy is organised into categories and subcategories, and each can be enabled for success, failure or both.

The main categories are Account Logon, Account Management, Detailed Tracking, Directory Service Access, Logon/Logoff, Object Access, Policy Change, Privilege Use, System and Global Object Access Auditing. Each category contains subcategories that target specific actions.

Advanced audit policy replaces the older coarse audit categories. It is more precise and reduces noise. Administrators configure it through Group Policy or the auditpol command. Reading current settings is the first step in any log review.

Two conditions must be met for object access events. The audit subcategory must be enabled, and the object must have an audit entry in its SACL. Enabling one without the other produces no events. See [[SACL-Windows]].

> [!note]+ Success and failure
> Failure auditing records attempts that were denied. It is useful for detecting guessing and reconnaissance. Success auditing records allowed actions and is useful for reconstruction but produces more volume.

## 2. Technical Internals

Policy settings are stored in a local audit policy database. The Event Log service and the Security Reference Monitor read them when deciding whether to emit an event. Group Policy writes these settings during refresh, so local changes may be overwritten.

Important subcategories include the following. Logon records interactive and network logons with identifiers 4624 and 4625. Special Logon records privileged logons with 4672. Process Creation records 4688 with command line when configured. File System and Registry under Object Access produce 4663 and related events when SACLs exist. Privilege Use records calls to sensitive privileges. Policy Change records changes to audit policy and user rights.

Detailed Tracking includes Process Creation and Process Termination. Enabling Process Creation with command line capture gives visibility into what programs ran. It pairs well with [[PowerShell-Logging]] and [[Sysmon-OS]].

Global Object Access Auditing can apply a SACL to an entire object type, such as the file system or registry, without configuring each object. This is powerful but generates very large event volumes. Use it only in narrow lab scenarios.

The command line for a process is not always present. Windows must be configured to include it in process creation events. Without that setting, event 4688 will show the image path but not the arguments.

```mermaid
flowchart TD
    A["Administrator configures audit policy"] --> B["Settings stored in local audit database"]
    B --> C["Action occurs on system"]
    C --> D{"Matching subcategory enabled"}
    D --> E["No event"]
    D --> F{"Object has matching SACL"}
    F --> E
    F --> G["Security Reference Monitor writes event"]
    G --> H["Security log receives record"]
    H --> I["Forwarding copies record"]
```

The two gates in the diagram explain why auditing often appears not to work. Both policy and object configuration must be correct.

## 3. Security Analysis

Auditing provides the evidence needed for detection and investigation. A well-designed policy captures logons, process creation, privilege use, account changes and access to sensitive objects.

The main risk is volume. Enabling every subcategory for success and failure can fill the Security log and overwhelm analysts. Start with a focused set aligned to the threats that matter for the system's role.

A second risk is drift. An attacker with administrative privilege can disable audit policy. Group Policy restores it at refresh, but the interval leaves a window. Monitor policy change events and forwarding health.

A third risk is misinterpretation. Event 4625 failed logons can be caused by a misconfigured service account rather than an attacker. Analysts need context such as source address, logon type and process.

> [!warning+] Test your auditing
> Generate a deliberate failed logon and a file access in a lab, then confirm the expected events appear. Never assume a policy is working without verification.

## 4. Practical Implementation

These commands read audit configuration and events. They are read-only.

```powershell
auditpol /get /category:*
```

The auditpol command manages audit policy. The get parameter displays settings and the category wildcard selects all categories. Output shows subcategories and success or failure values. Read only.

```powershell
auditpol /get /subcategory:"Logon"
```

The subcategory parameter limits output to one area. This is a focused verification step. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4624 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Get-WinEvent reads the Security log. FilterHashtable selects successful logons. MaxEvents limits output. Select-Object prints time, identifier and message. Read only.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4688 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4688 records process creation. Results depend on Detailed Tracking policy. This is a safe query.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4672 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4672 records a special logon with privileged privileges. This helps identify administrative sessions.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent so you can confirm FilterHashtable usage before scripting.

> [!important]+ No policy changes
> Do not change audit policy in this exercise. Use a disposable virtual machine and Group Policy when testing, and document the settings you changed.

## 5. Advanced Topics

Audit policy can be deployed through Group Policy with fine-grained subcategory settings. This is preferred over local edits because it is consistent and self-healing. [[Group-Policy-Security]] explains deployment.

Object access auditing on Active Directory uses directory service audit subcategories and SACLs on directory objects. It is useful for detecting changes to privileged groups but generates high volume. Filter carefully.

Advanced security auditing can be paired with Windows Event Forwarding. A collector receives only selected channels and stores them centrally. [[Windows-Event-Logs-OS]] explains forwarding architecture.

Researchers study audit bypass. An attacker can clear the log, stop the service or disable policy. Event 1102 records log clearing and event 4719 records an audit policy change. Monitoring these two events is essential because they indicate deliberate tampering.

## Summary

Windows security auditing uses advanced policy categories and subcategories to decide what is recorded. Object access events also require a SACL. Logons, process creation, privilege use and policy changes are core areas. Focus the policy, verify with tests, and forward records centrally.

## Cross-Links

- [[SACL-Windows]] provides object-level audit entries.
- [[Windows-Event-Logs-OS]] stores the records.
- [[Windows-Security-Config-Audit-PS]] checks policy settings.
- [[Windows-Security-Auditing]] pairs with [[Sysmon-OS]] for detail.

## References

- [Advanced audit policy configuration](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-audit-policy-configuration) — Microsoft. 2026. Accessed 2026-11-25.
- [Auditpol command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft. 2026. Accessed 2026-11-25.
- [Security event IDs](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. 2026. Accessed 2026-11-25.
- [Audit policy categories](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy-categories-and-subcategories) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
