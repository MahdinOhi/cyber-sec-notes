---
title: Administrative, Technical, and Physical Controls
aliases:
  - Administrative Controls
  - Technical Controls
  - Physical Controls
tags:
  - system-security
  - fundamentals
  - controls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Administrative, Technical, and Physical Controls

> [!info]+ Key idea
>
> Controls come in three flavours: rules and processes (administrative), mechanisms implemented in technology (technical), and safeguards in the physical world (physical). A system is only as secure as the weakest category, because an attacker will choose the easiest path.

## Three categories, three ways of enforcing

The classification by how a control is enforced is the most intuitive way to organise safeguards.

Administrative controls are directives and processes: policies, standards, procedures, training, access reviews, change approval, and incident response plans. They work by telling people what to do and by creating accountability. Their enforcement depends on management authority and on people following the process.

Technical controls are mechanisms implemented in hardware or software: permissions, encryption, firewalls, intrusion detection, multi-factor authentication, and logging. They work automatically, without needing a person to make a decision at the moment of use. Their enforcement depends on correct configuration and on the underlying system not being compromised.

Physical controls are tangible safeguards that protect the environment and the hardware: locks, badge readers, guards, cameras, fencing, environmental systems, and secure disposal. They work by restricting physical access and detecting intrusion. Their enforcement depends on people and maintenance.

> [!note+] Relationship to NIST terminology
>
> NIST SP 800-53 classifies controls as management, operational, or technical. The three categories here overlap but are not identical: administrative controls include both management and operational ones, while physical controls are often classified as operational. Treat the two schemes as different lenses, not competing definitions.

## Administrative controls

Administrative controls are the governance layer described in [[Security-Policies-and-Procedures]]. In a system-security context they include:

- Security policy and standards that state required behaviour.
- Procedures for Account provisioning and removal, tied to [[Accountability]].
- Access review cycles, where managers confirm that privileges are still appropriate.
- Change management, so that firewall or service changes are reviewed and reversible.
- Security awareness training, including how to recognise phishing — a topic introduced in [[What-Is-a-Computer-System]].
- Incident response plans, including who to call and what to preserve.
- Personnel controls such as screening and exit procedures.
- Vendor and supply-chain requirements.

Their strength is flexibility: a policy can cover situations technology cannot detect. Their weakness is dependence on human behaviour. A rule that nobody enforces is documentation, not a control. The principle of psychological acceptability in [[Security-Principles]] explains why administrative controls that are too burdensome get bypassed.

A concrete example: a policy says privileged accounts must be reviewed quarterly. The review is an administrative control. If it never happens, the technical controls still work, but privilege creep accumulates — the violation described in [[Principle-of-Least-Privilege]].

## Technical controls

Technical controls are the mechanisms most of this series focuses on. On a Linux host they include:

- File permissions and ACLs, checked by the kernel ([[Confidentiality]]).
- sudo delegation and group restrictions ([[Principle-of-Least-Privilege]]).
- Host firewall rules and service bind addresses ([[Attack-Surface]]).
- Disk encryption and TLS ([[Confidentiality]]).
- Secure Boot and package signature verification ([[Integrity]]).
- Audit logging and log shipping ([[Accountability]]).
- Patch management and vulnerability scanning (Module 4 and Module 5).
- EDR and host intrusion detection (Module 6).

A short verification set on Ubuntu 24.04 illustrates several at once:

```bash
stat -c '%a %U:%G %n' /etc/shadow          # access control
sudo ufw status verbose                     # network control
systemctl is-active auditd                  # logging control
apt list --upgradable 2>/dev/null | head    # patch state
```

Windows equivalents:

```powershell
Get-LocalGroupMember -Group "Administrators"   # access control
Get-NetFirewallProfile                          # network control
Get-WinEvent -LogName Security -MaxEvents 5     # audit control
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5  # patch state
```

Technical controls are powerful because they execute every time, but they fail for different reasons: bugs, misconfiguration, stale state, and compromise of the layer they depend on. [[Complete-Mediation]] and [[Security-Boundaries-and-Trust-Boundaries]] explain these failure modes.

## Physical controls

Physical controls are easy to overlook in a software-focused course, yet they determine whether a technical control can be bypassed by someone standing in front of the machine.

- Locks and badge readers restrict entry to server rooms.
- Cameras and guards detect and deter unauthorised presence.
- Cable locks secure laptops in shared spaces.
- Rack locks prevent removal of drives.
- Environmental controls — heating, ventilation, air conditioning, fire suppression, and uninterrupted power — protect availability.
- Secure storage for backup media.
- Controlled disposal, such as shredding or certified wiping, prevents data recovery from discarded devices.

A direct connection to earlier notes: a firmware rootkit requires physical access or a compromised update channel, as described in [[What-Is-a-Computer-System]]. Physical controls address the first route; code signing and Secure Boot address the second. Losing the physical layer makes the firmware layer much easier to attack.

For a stolen laptop, full disk encryption (a technical control) assumes the device was locked when taken — a user behaviour shaped by administrative controls — and that the thief did not have time to capture the device while unlocked, which a physical-location policy might reduce.

## Comparison

| Aspect | Administrative | Technical | Physical |
|---|---|---|---|
| Form | Policy, process, training | Software or hardware mechanism | Tangible barrier or system |
| Enforcement | Management authority | Automated by the system | Physical presence and maintenance |
| Speed of change | Fast to write, slow to embed | Medium, via configuration and deployment | Slow and capital-intensive |
| Failure mode | Not followed, outdated | Misconfigured, bypassed, compromised | Bypassed, neglected, worn out |
| Examples | Access review, change approval, training | Permissions, firewall, MFA, logging | Locks, badges, cameras, power backup |
| Verification | Records and interviews | Commands and configuration audit | Inspection and tests |
| Main strength | Covers human behaviour | Consistent, automatic enforcement | Blocks physical access and environmental harm |
| Main weakness | Depends on people | Depends on correct configuration | Does not stop remote attack |

No category is sufficient alone. [[Defense-in-Depth]] is most meaningful when layers span all three.

## A worked scenario: protecting a lab server

Suppose a small organisation runs a server holding research data. It applies controls in all three categories.

Administrative: a policy defines who may access the data, a quarterly review confirms the list, changes require approval, and an incident-response runbook describes escalation. Staff receive training on handling sensitive files.

Technical: the server runs a host firewall with default deny, SSH keys with multi-factor authentication for administrators, a dedicated account for the research application, full disk encryption, signed updates, off-host audit logging, and nightly backups to an isolated target.

Physical: the server sits in a locked room with a badge reader, a camera, and uninterruptible power. Old drives are wiped and disposed of through a documented process.

Now consider three attacks. A remote attacker hits the technical controls first. A phished employee triggers the administrative controls (training, review) and technical controls (MFA, least privilege). Someone who walks into the room meets the physical controls. Each category covers paths the others cannot.

If the physical control is missing, an attacker with brief access can reboot from external media or extract drives. If the administrative control is missing, legitimate access slowly spreads and nobody notices. If the technical control is missing, a single remote flaw exposes everything.

## Choosing and verifying a mix

Selection should follow risk, not habit. Use [[Threat-Modeling-Fundamentals]] to identify paths, then ask which category can interrupt each path most reliably. Remote network threats are usually best handled technically. Insider and process risks need administrative controls. Physical proximity needs physical controls.

Verification differs by category. Technical controls can be checked with commands, as shown above. Administrative controls are checked by examining records, interviewing staff, and testing whether the process actually works — for example, raising a mock change request. Physical controls are checked by inspection and by testing alarms, locks, and failover of environmental systems.

> [!important]+ A control that cannot be verified is a belief
>
> For each control, name the evidence that would prove it works. For technical controls that is command output; for administrative controls it is completed records; for physical controls it is an inspection or test result.

## Interaction between categories

The three categories rarely act alone. A badge reader is a physical control whose access decisions come from a technical system and whose rules are set by an administrative policy. Full disk encryption is a technical control that depends on an administrative process for key custody and on a physical assumption that the laptop was locked when taken. Likewise, a host firewall is only as useful as the change procedure that governs its rules and the monitoring that watches for modification.

This interdependence explains why a weakness in one category can cancel strength in another. A perfectly configured firewall does not help if an administrator can be socially engineered into opening a port. A strict policy does not help if the physical environment lets anyone walk up to a console. When assessing a system, trace at least one important control through all three categories and look for the category with no answer.

## Advanced considerations

The categories blur in practice. A badge reader is a physical control implemented with software; its audit log is technical evidence of a physical event. A technical control such as full disk encryption depends on an administrative process for key custody. Classifying a control is less important than identifying its failure mode and owner.

Automation shifts the balance: infrastructure as code makes technical controls consistent and self-documenting, and it records changes that would once have been purely administrative. Conversely, technical controls can create administrative burden when they generate alerts nobody triages.

Small environments often lack physical controls entirely, relying on a locked office and a cloud provider's data centre. That can be reasonable, but the assumption should be explicit: if physical access is outsourced, the provider's controls become part of your [[Security-Controls]] catalogue and must be evidenced.

## Summary

Administrative controls are rules and processes, technical controls are automated mechanisms, and physical controls protect the environment and hardware. Each has distinct failure modes and verification methods. Effective system security combines all three so that there is no easy path around the whole set.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 4: Security and Privacy Controls for Federal Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r4) — National Institute of Standards and Technology, April 2013, updated January 2015. Accessed 2026-11-23.
- [ISO/IEC 27001:2022 — Information security management systems](https://www.iso.org/standard/27001) — International Organization for Standardization, 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
