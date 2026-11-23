---
title: Configuration Compliance
aliases:
  - Compliance Mapping for Configuration
  - Continuous Compliance
tags:
  - system-security
  - secure-configuration
  - compliance
  - governance
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configuration Compliance

> [!info]+ Key idea
>
> Configuration compliance is the practice of showing that host settings satisfy external frameworks and internal policy, continuously rather than once a year. It maps each technical setting to a control, measures the current state, manages exceptions, and produces reports that withstand scrutiny.

## Version assumptions

Assume a mixed estate of Ubuntu 24.04 and Windows Server 2022 hosts, with audit data from OpenSCAP, CIS-CAT, and PowerShell as described in [[Configuration-Auditing]]. Framework versions matter: NIST SP 800-53 Rev. 5, CIS Controls v8, PCI DSS 4.0, and ISO/IEC 27001:2022 are the current versions at the time of writing. Confirm the framework version required by your organisation.

> [!warning]+ Options differ by version and jurisdiction
>
> Control numbering and requirements change between framework versions. A mapping written for PCI DSS 3.2.1 does not automatically satisfy 4.0. Always verify against the exact version your organisation must meet, and involve the compliance owner before claiming compliance.

## What compliance means

Compliance is the state of meeting a set of requirements. For configuration, the requirements are controls drawn from frameworks and policy. A control is a requirement for a safeguard, such as "remote access must use multi-factor authentication" or "audit records must be protected from unauthorised deletion."

Compliance is not the same as security. A system can meet every control and still be compromised through a novel attack. Conversely, a secure system may be technically non-compliant because a control was documented differently. Good practice aims for security that also satisfies compliance, using the framework as a floor rather than a ceiling.

> [!note+] Terminology
>
> A control is a requirement; a control mapping links a technical setting to that requirement; evidence is proof the setting is in place; an attestation is a statement that the evidence was reviewed. [[Security-Configuration-Baselines]] explains how baselines encode controls into settings.

## Mapping configuration to frameworks

The mapping process translates a technical setting into a control and back again. A simple table is often the best tool.

| Framework control | Requirement summary | Technical setting | Evidence source |
|---|---|---|---|
| NIST 800-53 AC-2 | Account management | Approved account list, no UID 0 duplicates | `/etc/passwd` audit result |
| NIST 800-53 IA-5 | Authenticator management | `pam_pwquality` and lockout policy | PAM config and `faillock` output |
| CIS Control 5 | Account management | Disabled guest and legacy accounts | CIS-CAT report |
| PCI DSS 4.0 req. 8 | Identify and authenticate access | MFA for administrative access | SSH config and IAM policy |
| ISO 27001 A.8.15 | Logging | Connection logging enabled | `postgresql.conf` `SHOW` output |

What this table achieves:

- Each control has a concrete setting, so it can be checked.
- Each setting has an evidence source, so compliance can be demonstrated.
- One setting can satisfy multiple frameworks, reducing duplicated effort.

Maintain the mapping as a living document. When a framework updates or a setting changes, update the mapping and re-evaluate.

INSECURE example, an undocumented claim:

```text
# Insecure compliance note
"We are compliant with NIST 800-53." (no mapping, no evidence, no date)
```

SECURE replacement:

```text
# Secure compliance record
Control: NIST SP 800-53 Rev.5 IA-5(1)
Requirement: Password-based authentication uses approved complexity and storage.
Setting: pam_pwquality minlen=14; password_encryption scram-sha-256
Evidence: /var/tmp/audit-results.xml, generated 2026-11-23, OpenSCAP 1.3 + SSG content <version>
Status: Compliant
Owner: Lab security lead
Review date: 2026-11-23
```

## Continuous compliance

Annual audits produce a snapshot that is stale almost immediately. Continuous compliance uses automation to check settings frequently and alert on drift.

The diagram shows the continuous loop and the roles of detection, exception handling, and reporting.

```mermaid
flowchart TD
    P["Policy and control mapping"] --> B["Desired state in automation"]
    B --> D["Deploy and operate hosts"]
    D --> M["Continuous audit and drift detection"]
    M --> F{"Compliant?"}
    F -->|Yes| R["Record evidence and update dashboard"]
    F -->|No| T{"Exception approved and still valid?"}
    T -->|Yes| E["Log exception with expiry and owner"]
    T -->|No| C["Raise finding and remediate"]
    C --> D
    E --> R
    R --> P
```

The important detail is the exception branch. Not every non-compliant state is a failure: a documented, time-limited exception with an owner is acceptable. An undocumented exception is simply drift.

Tools for continuous compliance include the scanners in [[Configuration-Auditing]], configuration management tools running in check mode ([[Automated-Configuration-Management]]), and cloud posture services that evaluate resource configuration against rules. Choose a cadence that matches the risk: daily for internet-facing hosts, weekly for internal systems, and immediate checks after changes.

## Exceptions

An exception is an approved deviation from the baseline. It must be handled deliberately.

An exception record contains:

- the control and setting affected,
- the host or scope,
- the reason for the deviation,
- the compensating control that reduces the risk,
- the approver and approval date,
- an expiry date,
- the review owner.

INSECURE example, an undocumented deviation:

```text
# Insecure: a permanently disabled control with no record
# SSH password authentication left on "temporarily" for a vendor
```

SECURE replacement:

```text
# Secure exception record
Exception ID: EX-2026-014
Control: IA-5(1) / SSH PasswordAuthentication
Scope: host lab-app-02, vendor maintenance window
Reason: Vendor tool lacks key support; replacement planned.
Compensating control: source IP restricted to 192.168.56.0/24, 24x7 log alerting.
Approver: Lab security lead, 2026-11-23
Expiry: 2026-12-23 (30 days)
Owner: Application owner
```

What changed and why: the deviation is visible, time-limited, and paired with a compensating control and an owner. It cannot silently become permanent. Expired exceptions should fail the compliance check until renewed or resolved.

## Reporting and attestation

A compliance report presents the current state to stakeholders. A useful report includes:

- the scope: which hosts and which framework version,
- the method: which tools and content versions were used,
- the result: counts of compliant, non-compliant, and not-applicable controls,
- the trend: change since the previous period,
- the exceptions: active, expiring soon, and expired,
- the remediation plan: owners and target dates for open findings.

> [!warning]+ Do not overstate results
>
> A report should distinguish "verified by automated check" from "assumed" or "manually attested." Claiming compliance for controls that were not tested is misleading and can have legal consequences. State limitations plainly.

## Required privileges and evidence handling

Audits often need elevated read access, but the audit account should be read-only wherever the tools allow it. Store evidence with restricted permissions, record timestamps, and preserve raw output. A chain of custody matters if the evidence may be reviewed externally. [[Configuration-Auditing]] covers evidence quality in detail.

## Common mistakes

- Treating a scanner score as proof of compliance without reviewing the findings.
- Mapping a setting to the wrong control version.
- Allowing exceptions without expiry dates.
- Reporting only the percentage and hiding the failing controls.
- Failing to re-check after remediation, so the dashboard never reflects reality.

## Summary

Configuration compliance maps settings to framework controls, measures the current state continuously, manages deviations through time-limited exceptions, and reports evidence honestly. A good mapping names the control, the setting, and the evidence source. Continuous checks plus an exception workflow keep the posture accurate between formal audits. Compliance is a floor for security, not a substitute for it.

## References

- [NIST SP 800-53 Rev. 5 — Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST, 2024. Accessed 2026-11-23.
- [CIS Controls v8](https://www.cisecurity.org/controls) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [PCI DSS v4.0](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council, 2022. Accessed 2026-11-23.
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) — International Organization for Standardization, 2022. Accessed 2026-11-23.
- [OpenSCAP Documentation](https://www.open-scap.org/resources/documentation/) — OpenSCAP Project, current. Accessed 2026-11-23.
