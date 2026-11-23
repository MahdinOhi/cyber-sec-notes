---
title: CIS Benchmarks
aliases:
  - Center for Internet Security Benchmarks
  - CIS Controls and Benchmarks
  - CIS Scoring and Levels
tags:
  - system-security
  - hardening
  - standards
  - baselines
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# CIS Benchmarks

> [!info]+ Key idea
>
> CIS Benchmarks are consensus-built, platform-specific configuration standards that turn security guidance into numbered recommendations with audit and remediation steps. They provide levels, profiles, and scoring so an organisation can choose a sensible strictness, measure compliance, and tailor the result to its own systems.

## What CIS Benchmarks are

The Center for Internet Security (CIS) is a non-profit organisation that publishes security standards and tools. Its benchmarks are documents that give detailed, auditable recommendations for securing a specific technology: Ubuntu Linux, RHEL, Windows Server, Docker, Kubernetes, Cisco IOS, and many more.

Each benchmark is developed through a consensus process involving security practitioners, vendors, and subject-matter experts. The result is not a vague policy but a concrete list of settings, for example a required value for a kernel parameter, a permission on a configuration file, or a Windows Security Options policy.

Benchmarks are one of the main sources for the baselines discussed in [[Secure-System-Baselines]]. They are referenced by CIS Controls, an overarching set of actions, and by many regulatory and cyber-insurance expectations. The validation procedures in [[Security-Baseline-Validation]] can evaluate them automatically.

> [!note+] Benchmark versus control set
>
> CIS Controls is a prioritised list of defensive actions at an organisational level. A CIS Benchmark is the detailed configuration guidance for one product. This note is about benchmarks; the governance context belongs in `12-Security-Standards-and-Frameworks/`.

## Structure of a benchmark

Although sections vary by product, most benchmarks follow a similar pattern:

- An introduction covering scope, terminology, and the consensus process.
- A profile or level definition, describing which recommendations belong to Level 1 and Level 2 and which platform versions are covered.
- Numbered sections such as Initial Setup, Services, Network Configuration, Logging and Auditing, Authentication, and File Permissions.
- For each recommendation: a title, a unique number, a description of the risk, a rationale, an impact statement, audit commands, and remediation steps.
- References to standards and a scoring information section.
- Appendices such as a change log and a list of contributors.

The structure matters because it makes each item testable. A recommendation that includes an audit command with an expected result can be turned directly into a validation check.

> [!note]+ Sample controls below are illustrative
>
> Exact numbers, titles, and required values differ between benchmark versions and platform releases. The examples in this note show the shape of a control, not a substitute for reading the current benchmark for your platform and version.

### Illustrative Linux controls

| Area | Example recommendation | Why it matters |
|---|---|---|
| Boot | Ensure a bootloader password is configured where applicable | Prevents unauthorised boot-parameter changes |
| Filesystem | Ensure mounting of uncommon filesystems is disabled where not required | Reduces the kernel attack surface |
| Services | Ensure an unused network service is not enabled | Removes a remote entry point |
| Logging | Ensure `auditd` is installed and enabled | Provides security-relevant records |
| SSH | Ensure `PermitRootLogin` is set to `no` | Removes direct root login |
| Permissions | Ensure permissions on SSH host-key files are restricted | Prevents key theft |

### Illustrative Windows controls

| Area | Example recommendation | Why it matters |
|---|---|---|
| Account policy | Ensure password length and complexity meet the required threshold | Reduces guessable credentials |
| Audit | Ensure audit policy records logon events | Provides accountability |
| Firewall | Ensure the firewall is enabled on all profiles | Blocks unsolicited inbound traffic |
| Services | Ensure unnecessary services such as Print Spooler are disabled where not needed | Removes exposed code |
| Defender | Ensure real-time protection and cloud-delivered protection are enabled | Detects malware earlier |
| UAC | Ensure administrators run in Admin Approval Mode | Limits automatic elevation |

## Levels 1 and 2

CIS defines two configuration levels for most benchmarks:

- Level 1 recommendations are practical and generally low impact. They are intended for most systems and should not significantly reduce functionality. A Level 1 profile is a reasonable starting point for a general server.
- Level 2 recommendations are stricter and intended for high-security environments. They may reduce functionality, add operational cost, or require careful planning. An example is disabling a capability that a legitimate application uses.

Choosing a level is a tailoring decision, not a contest. Applying Level 2 to a host that cannot support it leads to exceptions being ignored or controls being disabled, which is worse than a well-implemented Level 1 baseline. [[Secure-System-Baselines]] explains how tailoring works and how deviations are documented.

Some benchmarks additionally define platform-specific profiles, such as a server profile and a workstation profile, or a government profile aligned to STIG requirements. Check the benchmark's profile section rather than assuming the levels are identical across products.

## Scoring

Scoring converts many individual checks into a single compliance figure. CIS-CAT tools apply the benchmark's scoring rules, which broadly work like this:

- Each recommendation belongs to a level and may be marked as scored or not scored. Not-scored items are still reported but do not affect the number.
- A passing check earns points; a failing check does not.
- The total score is the earned points divided by the possible points for the selected profile and level, expressed as a percentage.

> [!important]+ A score is a summary, not a security verdict
>
> A host can score highly while failing one critical control, such as an exposed administrative service or disabled logging. Always read the control-level results first. A score is useful for tracking change over time and comparing similar hosts, not for deciding that a system is safe.

Scoring also depends on the tool and content version. A report without the benchmark version, profile, and scoring tool version cannot be compared with a later report, so record these fields in the evidence described in [[Security-Baseline-Validation]].

## Tailoring a benchmark

Tailoring adapts a benchmark to a real host while keeping its intent. The recommended approach:

1. Pick the product-specific benchmark that matches the exact OS version.
2. Pick the level or profile appropriate to the host's role and data sensitivity.
3. Mark recommendations that are not applicable, with a reason. For example, a printer-related control on a host with no printing role.
4. Identify controls that cannot be met and assess whether a compensating control is adequate.
5. Document every exception with an owner, rationale, and expiry date, as described in [[Hardening-Methodology]].
6. Translate the chosen recommendations into the organisation's baseline document with audit and remediation commands.
7. Version the result so future scans refer to a specific tailored profile.

A benchmark never fits perfectly. The goal is a documented, reasonable adaptation rather than blind compliance. Overriding many controls should trigger a review: the baseline may be the wrong one for the platform or role.

## Licensing note

CIS Benchmarks are made available under the CIS Benchmark License Agreement. They may generally be used, reproduced, and distributed for non-commercial purposes subject to the terms, but commercial use, including some paid consulting and embedding in commercial products, requires written permission from CIS. The exact terms can change, so read the licence on the official CIS Benchmarks page before copying benchmark text into internal documents, training material, or a product, and before redistributing it. Attribute the source and record the version used.

> [!tip]+ Cite, do not copy wholesale
>
> In a learning vault or internal baseline, summarise the recommendation in your own words, record the benchmark identifier and version, and link to the official source. This respects the licence and keeps your baseline readable.

## Relationship to STIGs and other standards

A STIG, published by DISA, is typically more prescriptive than a CIS Benchmark and includes a severity rating and an exact fix procedure. STIGs are common in US government and defence environments and are often distributed with SCAP content. CIS Benchmarks are more widely used in commercial settings. NIST SP 800-53 provides a control catalogue from which both draw. [[Secure-System-Baselines]] compares these sources.

Many organisations map CIS Benchmark controls to NIST SP 800-53 and to their own policy requirements so one technical check satisfies multiple reporting needs. That mapping is a governance task and is maintained outside these notes.

## Common mistakes

- Using a benchmark for the wrong operating system version.
- Applying Level 2 controls to systems that cannot support them.
- Treating the compliance percentage as the only result.
- Leaving exceptions undocumented or allowing them to become permanent.
- Copying benchmark text without checking the licence.
- Assuming benchmark recommendations never change; they are revised as threats and products evolve.
- Confusing CIS Benchmarks with CIS Controls.

## How benchmarks are developed and maintained

CIS benchmarks are produced through a consensus process rather than by a single author. A team of volunteers and subject-matter experts drafts recommendations, tests them against real systems, and resolves disagreements about values and impact. Drafts are reviewed and voted on before publication. This is why a benchmark usually represents practical, widely achievable guidance rather than theoretical maximum security.

The process has consequences for users:

- Benchmarks are revised. A new version may renumber controls, change required values, or add recommendations after a major software release. Always check the version before comparing results from different dates.
- New platform versions get their own benchmarks. A Windows Server 2022 benchmark is separate from a Windows 11 benchmark, and a Linux benchmark is tied to a distribution and release.
- Not every recommendation applies to every installation. The consensus process assumes a typical deployment, which is why tailoring remains necessary.
- A recommendation may be marked as not scored because it is difficult to test automatically or because it is not applicable to the selected profile. It still appears in the report.

The benchmark document includes a change log and references. Reading the change log is the fastest way to understand what a new version requires from an existing baseline, and it should trigger a review of the organisation's tailored profile and validation content.

## Summary

CIS Benchmarks provide numbered, auditable configuration recommendations for specific products, with Level 1 and Level 2 profiles, rationale, audit commands, and remediation steps. Use them as the raw material for a tailored baseline, score results with the understanding that a percentage is a summary, document every deviation, and respect the licence terms.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [CIS Controls](https://www.cisecurity.org/controls) — Center for Internet Security, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-126 Rev. 3: Security Content Automation Protocol (SCAP) Version 1.3](https://doi.org/10.6028/NIST.SP.800-126r3) — NIST, 2024. Accessed 2026-11-23.
- [DISA Security Technical Implementation Guides](https://www.disa.mil/cybersecurity/rmf/security-technical-implementation-guides) — Defense Information Systems Agency, current. Accessed 2026-11-23.
- [OpenSCAP documentation](https://www.open-scap.org/documentation/) — OpenSCAP project, current. Accessed 2026-11-23.
