---
title: SACL on Windows
aliases:
  - Windows System Access Control List
  - Windows Object Auditing
tags:
  - operating-system-security
  - windows-security
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SACL on Windows

> [!info]+ Key idea
> The system access control list is the part of a Windows security descriptor that tells the Security Reference Monitor which successful or failed accesses to an object must generate audit events.

## 1. Fundamentals

A system access control list, shortened to SACL, is a list of audit access control entries attached to an object. It does not grant or deny access. It controls monitoring. When an access attempt matches an entry and the relevant audit policy category is enabled, the Security Reference Monitor writes an event to the Security log.

Each audit entry specifies a trustee, a set of rights and whether to record success, failure or both. For example, an entry for the Users group with read rights and failure auditing will produce an event whenever a user fails to read the object.

The SACL is separate from the DACL. A user who can read an object may not be able to read its SACL. Viewing audit settings normally requires the SeSecurityPrivilege. This separation prevents ordinary users from learning exactly what is monitored.

Auditing has two controls. The SACL says what to watch on a specific object. The system audit policy says which categories are enabled globally. Both must be configured. Enabling policy without SACL entries produces no object-access events. Adding SACL entries without policy also produces no events.

> [!note]+ Audit is not prevention
> A SACL records access attempts. It does not block them. Use it for detection, investigation and compliance evidence, not as an access-control mechanism.

## 2. Technical Internals

Audit entries use the same structure as access entries but with type flags for success audit, failure audit and alarm. The access mask identifies which rights trigger the event. A trustee security identifier identifies whose attempts are watched.

Audit policy is divided into categories and subcategories. Categories include Logon/Logoff, Object Access, Privilege Use, Detailed Tracking, Policy Change, Account Management, Directory Service Access, Logon and Account Logon. Advanced Audit Policy in Windows provides many subcategories so that administrators can enable precise settings such as File System or Registry.

The event flow is straightforward. A process opens an object. The Object Manager calls the Security Reference Monitor. The reference monitor evaluates the DACL and also checks the SACL. If an audit entry matches the subject and the attempted rights, and the corresponding subcategory is enabled, an event is written. Success and failure are recorded separately.

Object access events have specific identifiers. Event 4663 records an attempt to access an object with a specific right. Event 4656 records a handle request. Event 4658 records handle closure. Event 4670 records a permission change. These events form a chain that forensic analysts use to reconstruct access.

SACL entries inherit like DACL entries. On NTFS folders, audit entries can propagate to child files and folders. This allows an organization to monitor an entire document tree with one configuration.

```mermaid
flowchart TD
    A["Process attempts object access"] --> B["Security Reference Monitor evaluates DACL"]
    B --> C["Access decision produced"]
    C --> D["SACL entries examined"]
    D --> E{"Entry matches subject and rights"}
    E --> F["No event written"]
    E --> G{"Audit subcategory enabled"}
    G --> F
    G --> H["Write success or failure event"]
    H --> I["Security log receives record"]
```

The diagram shows that auditing happens after the decision but during the same reference-monitor call. This is why audit events are reliable evidence of attempted access.

## 3. Security Analysis

SACLs are valuable for detecting sensitive-data access and privilege abuse. Monitoring a folder that holds privileged credentials or a registry key that controls startup can reveal an attacker early. Failure auditing on sensitive objects can show reconnaissance or brute-force attempts.

The main risk is volume. Enabling success auditing on a frequently used folder produces a large number of events. The Security log fills, older records are overwritten, and meaningful events are lost. Start with failure auditing on high-value objects, then expand carefully. Use event forwarding or a central collector so that logs are not lost locally.

A second risk is privilege. Reading or changing a SACL requires SeSecurityPrivilege, which is granted to administrators by default. An attacker with that privilege can remove audit entries before acting. Protect it by limiting membership in the Administrators group and by monitoring policy changes.

A third risk is misconfiguration. An entry with a trustee that no longer exists produces no events. An entry with a rights mask that does not include the operation of interest also produces nothing. Verify SACLs after migrating accounts or restructuring groups.

> [!warning]+ Audit policy alone is not enough
> Enabling the Object Access subcategory without SACL entries produces no object-access events. Configure both layers and verify with a deliberate test in a lab.

## 4. Practical Implementation

These commands inspect SACLs and audit policy. They are read-only.

```powershell
$acl = Get-Acl -Path 'C:\Windows\System32\drivers\etc\hosts'
$acl.Audit
```

Get-Acl reads the descriptor. The Audit property lists SACL entries. An empty list means no object-level auditing is configured. Viewing SACLs may require SeSecurityPrivilege depending on the object.

```powershell
$acl.GetSecurityDescriptorSddlForm('Audit')
```

This method prints the SACL in SDDL. Audit entries begin with (AU for success or (AF for failure. The output is a compact string suitable for comparison.

```powershell
auditpol /get /category:"Object Access"
```

The auditpol command manages advanced audit policy. The get parameter displays settings. The category parameter limits output to Object Access. This is read-only. It shows whether File System and Registry subcategories are enabled for success or failure.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4663 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, ProviderName
```

Get-WinEvent reads the Security log. Identifier 4663 records an object access attempt. MaxEvents limits output. Auditing must be enabled for records to exist. This is a safe query.

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4670 } -MaxEvents 5 |
    Select-Object TimeCreated, Id, Message
```

Identifier 4670 records a change to object permissions. Monitoring this event helps detect an attacker weakening a descriptor.

```powershell
Get-Command Get-WinEvent -Syntax
```

Get-Command prints syntax for Get-WinEvent so you can confirm FilterHashtable usage before scripting.

> [!important]+ No changes
> Do not add SACL entries or change audit policy in this exercise. Use a disposable virtual machine and enable one narrow subcategory when practising.

## 5. Advanced Topics

Advanced audit policy replaces the older coarse categories. It has many subcategories and separates success from failure. Microsoft recommends configuring it through Group Policy so that settings are consistent across hosts. The command line remains useful for verification.

Auditing domain directory access uses a different mechanism. Directory Service Access events require SACLs on Active Directory objects and the Directory Service Access subcategory. These events can be extremely voluminous because directory reads are frequent.

Sysmon provides more targeted file and registry monitoring than object access auditing. It uses a minifilter and generates events with process context, which object access events often lack. Many organizations use SACLs for compliance evidence and Sysmon for detection. See [[Sysmon-OS]].

Researchers study audit tampering. An attacker with administrative privilege can clear the Security log or disable policy. Forwarding events to a collector that the attacker cannot reach reduces this risk. Windows Event Forwarding can subscribe to specific channels and deliver records to a central server. [[Windows-Event-Logs-OS]] explains the sources.

## Summary

The SACL controls which object access attempts generate audit events. It works together with advanced audit policy, and both must be enabled. Events 4663 and 4670 are key records. Careful scoping avoids log floods, and protected forwarding prevents tampering.

## Cross-Links

- [[Windows-Security-Descriptors]] places the SACL in the descriptor.
- [[Security-Reference-Monitor]] generates the events.
- [[Windows-Security-Auditing]] configures policy.
- [[Windows-Event-Log-Analysis-PS]] queries audit records.

## References

- [System access control list](https://learn.microsoft.com/en-us/windows/win32/secauthz/system-access-control-list) — Microsoft. 2026. Accessed 2026-11-25.
- [Audit access control entries](https://learn.microsoft.com/en-us/windows/win32/secauthz/audit-access-control-entries) — Microsoft. 2026. Accessed 2026-11-25.
- [Advanced audit policy configuration](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-audit-policy-configuration) — Microsoft. 2026. Accessed 2026-11-25.
- [Auditpol command](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
