---
title: Secure System Baselines
aliases:
  - Security Baseline
  - Minimum Security Baseline
  - Configuration Baseline
tags:
  - system-security
  - hardening
  - baselines
  - standards
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secure System Baselines

> [!info]+ Key idea
>
> A secure baseline is a documented, versioned set of settings that a host must meet before it is considered acceptable. It turns the vague goal "hardened" into a concrete target that can be applied, audited, and reported. Baselines come from standards bodies and vendors, and must be tailored to the host's role before use.

## What a baseline is

Imagine two Ubuntu servers built by different administrators from the same installation media. One has SSH root login disabled, a firewall blocking unused ports, and audit logging enabled. The other still has the installer defaults. Both are "Ubuntu servers," but only one is in a known security state. A baseline is the written description of that known state.

Formally, a secure system baseline is a minimum set of configuration requirements for a particular platform and role, together with the methods to check and enforce them. It answers:

- Which settings matter (for example, `PermitRootLogin`, password length, a specific firewall default policy).
- What value or state is acceptable for each setting.
- Why the setting matters, so exceptions can be judged intelligently.
- How to verify it, usually as a command whose output is compared with the required value.
- How to fix it when it is wrong.

> [!note+] Baseline versus configuration file
>
> A baseline is a decision record; a configuration file is one way to implement it. This note explains how to select, tailor, version, and check baselines. The line-by-line authoring of configuration files belongs to Module 3, especially [[Security-Configuration-Baselines]], [[SSH-Configuration]], and [[Windows-Security-Configuration]].

Baselines appear at several levels of specificity:

- A minimum security baseline is the small set of controls every host must meet regardless of role (no default passwords, current patches, a host firewall, logging enabled).
- A role-specific baseline adds requirements, such as a web server allowing only ports 80 and 443 inbound.
- A build standard extends the baseline with non-security choices such as partitioning and package sets, so a rebuilt host is consistent.

## Why baselines exist

Baselines solve a coordination problem. Without one, every administrator interprets "secure" differently, and there is no way to answer an auditor, an incident responder, or a manager who asks whether a host is protected. They also solve a scale problem: a baseline can be encoded in Group Policy, Ansible, or PowerShell Desired State Configuration and applied to thousands of machines, which is the subject of [[System-Hardening-Automation]].

Historically, baselines grew out of the checklists mentioned in [[Introduction-to-System-Hardening]]. Standardisation bodies formalised them so that one organisation's "hardened Linux" meant the same thing as another's, and so compliance could be measured consistently. NIST SP 800-53 Rev. 5 gives the control vocabulary, while CIS Benchmarks and DISA STIGs translate many of those controls into specific settings and audit commands.

## Major baseline sources

| Source | Organisation | Scope | How it is used |
|---|---|---|---|
| CIS Benchmarks | Center for Internet Security | Operating systems, middleware, cloud, network devices | Numbered recommendations with audit and remediation steps, split into levels |
| DISA STIGs | US Defense Information Systems Agency | DoD systems and many common platforms | Strict, traceable controls with a security content automation protocol profile |
| NIST SP 800-53 Rev. 5 and SP 800-123 | NIST | General control catalogue and server security guidance | Source of control objectives; organisations derive their own settings |
| Microsoft Security Compliance Toolkit | Microsoft | Windows client and server, Microsoft 365 apps | Recommended GPO baseline packs and Policy Analyzer comparison tools |
| Vendor hardening guides | Red Hat, Canonical, SUSE | Their own distributions | Distribution-specific service names, package lists, and audit commands |
| PCI DSS, ISO/IEC 27001 control sets | PCI SSC, ISO | Payment cards, information security management | Higher-level requirements that are mapped into technical baselines |

> [!note]+ Licensing note for CIS Benchmarks
>
> CIS Benchmarks are published under a licence that permits use, reproduction, and distribution for non-commercial purposes, subject to the CIS terms, and requires written permission for commercial use such as embedding them in a commercial product or using them in paid consulting without authorisation. Always read the current licence on the CIS Benchmarks page before redistributing benchmark text or building a commercial offering from it. Do not copy entire benchmarks into internal documents without checking the terms.

### How a CIS benchmark is organised

A benchmark groups controls into sections such as initial setup, services, network configuration, logging and auditing, authentication, and file permissions. Each recommendation has:

- A unique profile identifier and a title.
- A description explaining the risk.
- A rationale explaining why the setting reduces that risk.
- An audit procedure, often a command with an expected result.
- A remediation procedure, sometimes with a script.
- An impact statement describing what might break.
- Default values and references to standards.

CIS divides recommendations into Level 1 and Level 2. Level 1 items are practical, low-impact, and recommended for most systems. Level 2 items are stricter and intended for sensitive environments; they can reduce functionality or require more operational effort. [[CIS-Benchmarks]] explains levels, scoring, and tailoring in detail.

### STIGs and SCAP profiles

A STIG control is more prescriptive than a typical CIS recommendation and includes a discussion, a check procedure, and a fix procedure, plus a severity category (high, medium, low). STIGs are often distributed with Security Content Automation Protocol (SCAP) content, which lets tools such as OpenSCAP evaluate a host automatically. The underlying SCAP specification is NIST SP 800-126 Rev. 3, and [[Security-Baseline-Validation]] describes how evaluations are run and reported.

### Microsoft baselines and Group Policy

Microsoft publishes security baseline packages for Windows 11 and Windows Server that contain recommended Group Policy Objects (GPOs), scripts, and documentation. Administrators import these into Active Directory or apply them locally, then use Policy Analyzer to compare a machine's effective settings against the baseline. Group Policy is the enforcement mechanism; the baseline is the set of decisions. Local Security Policy (`secpol.msc`) is the local equivalent for a standalone machine, and domain-joined hosts receive settings from Group Policy, which overrides local policy.

A Windows baseline typically includes settings for password policy, account lockout, audit policy, User Account Control, Microsoft Defender Antivirus, Windows Defender Firewall, and service startup. Patching level is tracked separately; see [[Windows-Update]] in Module 4 for the lifecycle that keeps the OS current.

## Anatomy of a usable baseline entry

A baseline is only useful if each entry is unambiguous. A good entry looks like this:

```text
ID: SSH-04
Title: Disable SSH root login
Platform: Ubuntu 24.04 LTS, all server roles
Required value: PermitRootLogin no (or prohibit-password where break-glass is required)
Rationale: Direct root login removes accountability and gives an attacker a
           guaranteed username to attack with credentials or keys.
Audit: sudo sshd -T | grep '^permitrootlogin'   -> must return no
Remediation: edit /etc/ssh/sshd_config, then reload sshd (see SSH-Hardening.md)
Impact: Break-glass procedures must use a named account with sudo.
Owner: Platform team
Review date: 2027-05-23
```

Compare this with "disable root SSH," which is ambiguous about the required value, the verification method, and the operational impact. The extra structure is what makes the baseline auditable and safe to hand to another administrator.

Notice that the entry gives the decision and the audit command, but points elsewhere for the full file-editing procedure. That is deliberate: Module 3 owns configuration-file detail, and this module owns the decision.

## Tailoring a baseline

No published baseline fits every host exactly. Tailoring is the documented process of adapting a baseline to a platform, role, and organisation while preserving its security intent.

Tailoring steps:

1. Select the base profile. For CIS, this usually means Level 1 for general servers and Level 2 for sensitive systems.
2. Scope by role. Remove controls that are not applicable, for example a printer-service setting on a host with no printing role, and record why.
3. Add organisation-specific requirements, such as a corporate banner, a particular log-forwarding destination, or an approved VPN client.
4. Adjust values where the environment demands it, documenting the new value and the reason. Password length and lockout thresholds are common examples.
5. Resolve conflicts. A STIG and a vendor guide may disagree about a setting; the organisation must pick one and record the choice.
6. Define compensating controls for any recommendation that cannot be met.
7. Get approval from the system owner and the security function.

> [!warning]+ Tailoring is not an excuse to weaken everything
>
> A profile with most controls removed is not a tailored baseline; it is a different, weaker baseline wearing the original's name. Every deviation needs a rationale, an owner, and an approval, and the total number of deviations is itself a metric that should stay small.

A common tailoring decision is Level 1 versus Level 2. Level 2 controls often have real operational costs: removing packet forwarding, disabling IPv6, or restricting cron and at to authorised users can break legitimate workloads. Choose the level based on the data the host handles, not on a desire for the highest score.

## Versioning baselines

Baselines change because operating systems change, standards are revised, and new threats appear. Versioning keeps that change controlled.

What to version:

- The source document and its version, for example "CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0."
- The organisation's tailored profile, with its own version number and change history.
- The enforcement artefact: the GPO backup, Ansible role, or DSC configuration that implements the profile.
- The audit content, such as the SCAP or OVAL definitions used to check compliance.

Rules that make versioning work:

- Never edit a baseline in place. Create a new version so old hosts can still be compared with the baseline they were built against.
- Record the OS version a baseline applies to. A change from Ubuntu 22.04 to 24.04 requires a baseline review even if the controls look similar.
- Link each change to a change record and a date.
- Keep previous versions available for audit and for rebuilding older hosts.
- Review on a fixed cadence, typically at least annually and whenever the source standard or OS version changes.

The same discipline applies in Module 3's [[Configuration-Management]]; this note covers why the baseline must be versioned, not the mechanics of a particular repository.

## Applying a baseline

A baseline becomes real through one of three mechanisms:

- Group Policy for domain-joined Windows hosts. Import Microsoft's baseline GPOs, link them to the correct organisational units, and confirm with `gpresult /h report.html` that they apply. Local Security Policy handles standalone machines.
- Configuration management for Linux, such as Ansible roles or Puppet classes. These express the desired state and can run in check mode before changing anything; see [[System-Hardening-Automation]].
- Image-based deployment, where the hardened state is baked into a golden image. This is efficient but makes drift more dangerous, because every new host inherits the image's flaws.

Whichever mechanism is used, the first application should be a gap assessment, not a blind enforcement. Applying a strict baseline to an existing production host without measuring the gap is a common cause of outages.

> [!note+] Baselines and patching are different controls
>
> A baseline describes configuration state at a point in time; patching keeps the software current over time. A host can be perfectly baseline-compliant and still vulnerable because a required service has an unpatched defect. The two programmes share evidence and change records but have different owners and lifecycles; see [[Patch-Lifecycle]].

## Verification and evidence

Verification asks whether the deployed state matches the selected baseline version. Methods include running the audit commands attached to each control, evaluating SCAP content with OpenSCAP, using Policy Analyzer on Windows, or running an Ansible check. The result is a compliance report listing passing controls, failing controls, and exceptions. [[Security-Baseline-Validation]] covers the procedure and report format.

Evidence should record: the baseline identifier and version, the host identity, the audit timestamp, the tool and version used, the raw results, and the name of the person or system that ran the check. Without these fields a report cannot be compared with a later one, and drift becomes invisible.

## Common mistakes

- Copying a benchmark verbatim into a policy without tailoring it to the host role.
- Using the wrong platform or version of a benchmark.
- Treating the highest compliance score as the goal instead of an appropriate, documented state.
- Forgetting to version the baseline, so nobody knows which version a report refers to.
- Allowing the enforcement tool to become the baseline, so the settings are whatever the script happens to do.
- Never reviewing the baseline after an OS upgrade.
- Ignoring licensing terms when distributing benchmark-derived material.

## Summary

A secure baseline is a versioned, documented target state with a rationale, an audit method, and a remediation method for every setting. CIS Benchmarks, DISA STIGs, NIST guidance, and Microsoft baselines provide the starting material; tailoring adapts it to a host's role; versioning keeps changes controlled; and Group Policy or configuration management applies it. The baseline is the decision, not the configuration file, and Module 3 owns the file-level detail.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit and Baselines](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft, current. Accessed 2026-11-23.
- [Security Content Automation Protocol (SCAP) — NIST SP 800-126 Rev. 3](https://doi.org/10.6028/NIST.SP.800-126r3) — NIST, 2024. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9 Security Hardening documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/index) — Red Hat, current. Accessed 2026-11-23.
