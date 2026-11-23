---
title: Security Controls
aliases:
  - Security Control
  - Control Families
tags:
  - system-security
  - fundamentals
  - controls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Controls

> [!info]+ Key idea
>
> A security control is a specific safeguard — a setting, mechanism, procedure, or rule — chosen to satisfy a security objective and reduce risk. Objectives say what you want; controls are what you actually do.

## Definition and vocabulary

A security control is a measure designed to protect the confidentiality, integrity, or availability of a system, or to support authenticity, accountability, and non-repudiation. Controls can be technical (implemented in software or hardware), administrative (implemented through policy and process), or physical (implemented in the built environment). The three categories have their own note: [[Administrative-Technical-and-Physical-Controls]].

Three related terms deserve separation:

- Control objective: the specific purpose a control serves, such as "prevent unauthorised remote login." Objectives are stated in policy; controls implement them.
- Control baseline: a minimum set of controls selected for a class of system. [[Secure-System-Baselines]] and [[CIS-Benchmarks]] cover these in Module 2.
- Control effectiveness: the degree to which the control actually reduces likelihood or impact. An installed but misconfigured control has low effectiveness.

[[Security-Principles]] gives design guidance; [[Security-Controls]] turns that guidance into identifiable items that can be assigned, implemented, and assessed.

## Control families

Large catalogues group controls into families so that selection is systematic. NIST SP 800-53 Rev. 5 defines twenty families, each with a two-letter identifier. Knowing them gives you a checklist for "what kinds of control exist?"

| Family | Identifier | Concern |
|---|---|---|
| Access Control | AC | Who may use the system and what they may do |
| Awareness and Training | AT | Human understanding of security |
| Audit and Accountability | AU | Recording and attributing actions |
| Assessment, Authorization, and Monitoring | CA | Verifying and authorising operation |
| Configuration Management | CM | Controlling changes and baselines |
| Contingency Planning | CP | Continuity and recovery |
| Identification and Authentication | IA | Proving and managing identities |
| Incident Response | IR | Handling security events |
| Maintenance | MA | Safe repair and upkeep |
| Media Protection | MP | Handling storage media |
| Physical and Environmental Protection | PE | Facilities, power, and environment |
| Planning | PL | Security planning and policy |
| Program Management | PM | Organisation-wide governance |
| Personnel Security | PS | Hiring, screening, and departure |
| PII Processing and Transparency | PT | Personal information handling |
| Risk Assessment | RA | Identifying and treating risk |
| System and Services Acquisition | SA | Security in purchasing and development |
| System and Communications Protection | SC | Boundaries, encryption, and isolation |
| System and Information Integrity | SI | Detecting flaws and tampering |
| Supply Chain Risk Management | SR | Risks in third-party components |

Not every system needs every control. Tailoring selects the applicable controls based on impact, environment, and legal requirements, then justifies exclusions.

NIST SP 800-53 also classifies controls by class: management, operational, and technical. This is a different axis from family. A family such as Access Control contains technical controls (permission bits) and management controls (an approval procedure for access).

## Mapping controls to objectives

A useful exercise is to ask which objective each control primarily serves. Most serve several.

| Control example | Confidentiality | Integrity | Availability | Authenticity | Accountability |
|---|---|---|---|---|---|
| Disk encryption | Primary | Some | Some (recovery risk) | No | No |
| File permissions | Primary | Primary | No | Some | Some |
| Digital signatures | Some | Primary | No | Primary | Primary |
| Multi-factor authentication | Primary | Some | Some | Primary | Primary |
| Redundant servers and failover | No | Some | Primary | No | No |
| Audit logging | Some | Some | Some | Some | Primary |
| Patch management | Primary | Primary | Primary | No | Some |
| Tested backups | Some | Primary | Primary | No | No |
| Host firewall | Primary | Some | Some | Some | Some |

The table shows why singling out one control is risky. Patching supports all three core objectives. Backups protect integrity and availability but do little for confidentiality unless encrypted and isolated.

> [!note]+ Controls can also create risk
>
> A lockout policy protects confidentiality but creates a denial-of-service path ([[Availability]]). Full disk encryption protects data but can cause permanent loss if keys are lost. Always consider side effects when selecting controls.

## Implementing controls on a host

A few commands illustrate how abstract families become concrete settings on Ubuntu 24.04. All are read-only checks.

Access control (AC) — file permissions:

```bash
stat -c '%a %U:%G %n' /etc/shadow
# Example output (illustrative)
# 640 root:shadow /etc/shadow
```

Audit and accountability (AU) — check audit service:

```bash
systemctl is-active auditd
# Example output (illustrative)
# active
```

Identification and authentication (IA) — check password policy in PAM:

```bash
grep -E 'minlen|remember|faillock' /etc/security/pwquality.conf /etc/pam.d/common-auth 2>/dev/null
# Example output (illustrative)
# /etc/security/pwquality.conf:minlen = 14
```

System and communications protection (SC) — firewall state:

```bash
sudo ufw status verbose | head -n 4
# Example output (illustrative)
# Status: active
# Default: deny (incoming), allow (outgoing), disabled (routed)
```

System and information integrity (SI) — pending security updates:

```bash
apt list --upgradable 2>/dev/null | head -n 5
# Example output (illustrative)
# openssl/jammy-updates 3.0.2-0ubuntu1.18 amd64 [upgradable from: 3.0.2-0ubuntu1.15]
```

Windows equivalents use PowerShell: `Get-LocalGroupMember` for access control, `Get-WinEvent` for audit, `Get-LocalUser` for identity, `Get-NetFirewallProfile` for communications protection, and `Get-HotFix` for patch state. Module 2 exercises these in labs.

A control that exists only in documentation is not implemented. The habit of reading the effective state back after configuration is the difference between a control and a claim.

## Control objectives in policy

Policy states objectives; control statements describe how to achieve them. A well-formed control statement includes scope, owner, implementation guidance, and an assessment method.

```text
Control: Remote administrative access
Objective: Ensure all remote administrative sessions are authenticated
  and attributable, and that inactive sessions are terminated.
Scope: All production Linux and Windows hosts.
Owner: Infrastructure Security team.
Implementation: SSH key authentication only; root login disabled;
  MFA for privileged Windows accounts; 15-minute inactivity timeout;
  session records shipped to the central log collector.
Assessment: Quarterly configuration audit plus continuous log review.
```

This format connects policy to [[Security-Policies-and-Procedures]] and gives an assessor something testable. Vague statements such as "the system should be secure" cannot be assessed.

## Selecting controls

A practical selection process:

1. Identify assets and objectives, using [[Threat-Modeling-Fundamentals]].
2. Assess risk, using [[Threat-Vulnerability-Risk-and-Exploit]].
3. Choose controls that address the specific risk, not a generic list.
4. Consider timing categories — preventive, detective, corrective, recovery — described in [[Preventive-Detective-Corrective-and-Recovery-Controls]].
5. Check for conflicts with availability and usability.
6. Assign an owner, a baseline, and an assessment method.
7. Verify implementation and record residual risk.

Frameworks such as NIST SP 800-53, NIST CSF 2.0, and CIS Benchmarks supply catalogues and baselines. They are starting points, not answers: tailoring and verification remain your responsibility.

## Control ownership and assurance

A control without an owner decays. Ownership means a named role is responsible for keeping the control effective, reviewing its configuration after changes, and responding when monitoring shows it failing. In [[Security-Lifecycle]] terms, the owner carries the control through operation rather than handing it over at deployment.

Assurance is the degree of confidence that a control works as intended. It comes from three sources: the design being sound, the implementation matching the design, and evidence from assessment. [[Security-Assessment-Fundamentals]] describes how to gather that evidence. A control with strong design but no assessment is an assumption; a control with plenty of assessment but a weak design is measured failure.

Controls also have dependencies. Full disk encryption depends on key custody, which depends on an administrative procedure and on users locking their screens. A firewall depends on correct rules, on the host's clock for log correlation, and on someone reviewing alerts. When a control fails, look for the dependency that failed before blaming the tool. Mapping these dependencies is part of [[System-Security-Architecture]] and helps explain why a working control can still leave risk.

## Common mistakes

- Confusing a tool with a control. Buying an EDR product is not a control until it is deployed, configured, monitored, and verified.
- Selecting only preventive controls. Detection and recovery are controls too, and they matter when prevention fails.
- Ignoring the human and physical categories; see [[Administrative-Technical-and-Physical-Controls]].
- Assuming more controls mean more security. Poorly maintained controls add complexity and false confidence, as [[Defense-in-Depth]] warns.
- Never assessing effectiveness. [[Security-Assessment-Fundamentals]] covers how.

## Advanced considerations

Controls can be compensating: an alternative measure used when the preferred one is not feasible. For example, if a legacy device cannot support modern authentication, a jump host with strong authentication and strict network segmentation may compensate. Compensating controls must be documented, justified, and assessed; otherwise they become permanent exemptions.

Inheritance is another important idea. A cloud customer inherits some controls from the provider and remains responsible for others. The control catalogue is still relevant, but responsibility is split. [[System-Security-Architecture]] shows how to place controls when some layers are outside your control.

Automation changes control lifecycle. Infrastructure as code lets a control be defined once and deployed consistently, and it makes drift visible. It also means a mistake in the definition propagates everywhere, so review and testing remain essential.

## Summary

Security controls are the concrete safeguards that implement objectives and reduce risk. NIST SP 800-53 organises them into twenty families spanning technical, administrative, and physical concerns. Select them from a risk assessment, state each one so it can be assessed, verify the effective configuration, and remember that every control has side effects and an owner.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, February 2024. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-30 Rev. 1: Guide for Conducting Risk Assessments](https://doi.org/10.6028/NIST.SP.800-30r1) — National Institute of Standards and Technology, September 2012. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
