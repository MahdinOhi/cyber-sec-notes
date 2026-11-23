---
title: Introduction to Patch Management
aliases:
  - Patch Management Fundamentals
  - Introduction to Patching
  - Software Update Management
tags:
  - system-security
  - patch-management
  - operations
  - lifecycle
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to Patch Management

> [!info]+ Key idea
>
> Patch management is the disciplined, repeatable process of finding out that a fix exists, deciding whether and when to apply it, testing it, deploying it, verifying it worked, and being able to undo it if it breaks something. It turns the chaotic act of "installing updates" into a controlled business process with evidence and accountability.

## Why this note exists

Every piece of software has bugs (mistakes in its design or code). Some bugs are only annoyances: a button that is misaligned, a report that sorts incorrectly. Some bugs are security vulnerabilities (weaknesses that an attacker can use to break confidentiality, integrity, or availability). A patch (also called an update, fix, or hotfix) is a small piece of replacement code or configuration released by a vendor to correct a specific bug or vulnerability.

Patch management is not the same as simply clicking "update." On a single home computer, clicking update is usually fine. In an organisation with hundreds or thousands of systems, clicking update everywhere at once is dangerous: a bad patch can crash critical services, break applications, or lock users out. Patch management is the set of rules and steps that let an organisation move fast enough to fix real danger while moving carefully enough not to cause its own outage.

The learning plan for this series states the recurring theme of this module directly: speed without testing creates outages, and delay without justification creates breaches. Almost everything in this module is an elaboration of that one idea.

> [!important]+ The central trade-off
>
> Apply a security patch too slowly and attackers can exploit the known weakness. Apply it too quickly without testing and the patch itself can cause an outage. Patch management is the practice of balancing those two risks with evidence rather than guesswork.

## Fundamental vocabulary

Before going deeper, it helps to fix the meaning of the words used throughout this module.

- Vulnerability: a weakness in software, hardware, or configuration that could be abused. For a deeper treatment of the word, see the fundamentals material in Module 1 (`Threat-Vulnerability-Risk-and-Exploit`).
- Exploit: code or a technique that takes advantage of a vulnerability.
- Patch / update / hotfix: vendor-supplied code that corrects a flaw. A hotfix is usually a narrow, urgent fix; a cumulative update bundles many fixes.
- CVE (Common Vulnerabilities and Exposures): a public identifier in the form `CVE-2024-12345` that gives a vulnerability one stable name across vendors and tools.
- Advisory: a vendor notice that describes a vulnerability, which products are affected, and what fix exists.
- Version / build: the specific release identifier of a package or system, for example `openssl 3.0.2-0ubuntu1.15`. The trailing suffix often carries the security fix level.
- Baseline: the known-good, approved state of a system, including which versions are installed. Patch management moves systems from one approved baseline to the next.
- Change control: the formal process of proposing, approving, recording, and reviewing changes so that changes are deliberate and reversible.

## The eight stages at a glance

A complete patch management programme has eight connected stages. Each has its own dedicated note in this module.

1. Discovery: find the assets you own and the software versions on them. You cannot patch what you do not know exists.
2. Identification: match a known vulnerability or advisory to the exact package or build that fixes it.
3. Prioritisation: decide which patches are urgent and which can wait, based on severity, exploitation, exposure, and asset importance.
4. Testing: prove the patch does not break the things the system does, ideally in an environment that mirrors production.
5. Deployment: install the patch in a controlled, staged way with approvals and a maintenance window.
6. Verification: confirm the patch is actually installed and the system is healthy afterwards.
7. Rollback: restore the previous state if the patch causes harm, using a rehearsed procedure.
8. Reporting: record what was done, measure compliance, and feed the results back into the next cycle.

These stages are not a one-time project. They form a continuous loop because vendors release new fixes every week and attackers never stop looking for weaknesses.

```mermaid
flowchart LR
    D["Discovery"] --> I["Identification"]
    I --> P["Prioritisation"]
    P --> T["Testing"]
    T --> DP["Deployment"]
    DP --> V["Verification"]
    V -->|"Success: close the change"| R["Reporting"]
    V -->|"Failure: revert"| RB["Rollback"]
    RB --> R
    R -->|"New advisories arrive"| D
```

The diagram shows the normal path from discovery around to reporting and back to discovery, with a branch to rollback when verification fails. Rollback is not a dead end: it also produces a report and a lesson learned.

## Where patching fits among other controls

Patching is one control (a measure that reduces risk) among many. It is important to understand what it can and cannot do.

- Patching removes the root cause of a known software flaw. This is powerful because it fixes the problem for everyone using that software.
- Hardening (Module 2) reduces attack surface by turning off unnecessary features and permissions. A hardened system may be less exposed to a flaw, making the patch less urgent, but hardening is not a substitute for the fix.
- Secure configuration (Module 3) makes sure the software is set up safely.
- Endpoint security (Module 6) such as antivirus and EDR may detect or block exploitation even before a patch is available.
- Network controls such as firewalls and segmentation can limit who can reach a vulnerable service.

Defense in depth (Module 1) means using several of these layers together. If a patch is late, other controls may reduce the chance of exploitation; if an attacker bypasses a network control, a patched system may stop the exploit. The key point is that patching addresses known flaws directly, while other controls reduce exposure or detect abuse. None of them make the others unnecessary.

## A first look at the practical work

The rest of this module uses three main platform families, and it is worth seeing the shape of the commands now so the vocabulary is familiar later.

On Debian and Ubuntu systems, the high-level tool is `apt` and the lower-level package database is queried with `dpkg`. A typical first check is:

```bash
# Ubuntu 24.04 LTS (illustrative)
apt list --upgradable
```

This lists installed packages that have a newer candidate version in the configured repositories. It does not install anything.

On RHEL-family systems such as Rocky Linux 9, the tool is `dnf` and packages are inspected with `rpm`:

```bash
# Rocky Linux 9 (illustrative)
dnf check-update
```

This checks the repositories for newer versions. On Windows, the built-in PowerShell cmdlet `Get-HotFix` reports installed updates:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative)
Get-HotFix | Select-Object HotFixID, InstalledOn, Description
```

Each of these commands is explained in full in the platform notes: [[Linux-APT]], [[Linux-DNF]], and [[Windows-Update]]. The point here is only that every platform exposes version and update information through a command-line interface, and that this information is the raw material of patch management.

## Delayed patching and why it matters

History provides many examples of known vulnerabilities being exploited long after a fix was available. When a vulnerability is published, attackers can build scanning and exploitation tools quickly. Organisations that delay create a window of exposure (the time between the fix becoming available and the fix being installed) during which a known flaw is still present. Several large ransomware and data-theft incidents have been traced to vulnerabilities for which patches existed but had not been applied.

> [!warning]+ A patch that is not installed protects nobody
>
> The existence of a fix is not the same as being fixed. Until verification proves the new version is running on the asset, the organisation still carries the risk. This is why [[Patch-Verification]] is a mandatory stage, not an optional nicety.

The danger of delay must be balanced against the danger of haste. A patch that is pushed to every production server without testing can corrupt data, break a payment system, or cause a widespread outage. That is why [[Patch-Testing]] exists. The mature position is neither "patch instantly everywhere" nor "wait until we are completely sure"; it is "test quickly, deploy in stages, and have a rollback plan."

## Who owns patch management

Patch management is a shared responsibility, and confusion about ownership is a common cause of failure.

- Asset owners know what a system does and when it can be taken offline.
- System administrators perform the installation and verification.
- Security teams identify vulnerabilities, set priorities, and measure compliance.
- Change advisory boards (a group that reviews and approves changes) authorise risky or urgent changes.
- Application owners validate that the patch has not broken their software.
- Vendors supply the patch, the advisory, and support when a patch causes problems.

Clear ownership means every patch has a named owner and every stage has a record. Without this, patches stall in an ambiguous gap where everyone assumes someone else is handling them.

## How this module is organised

The module starts with the why ([[Why-Security-Patches-Matter]]) and the overall process ([[Patch-Lifecycle]]). It then walks through discovery and identification ([[Vulnerability-Discovery]], [[Patch-Identification]]), decision making ([[Patch-Prioritization]]), and the hands-on stages of testing, deployment, verification, and rollback. It covers emergency change, the different update mechanisms for operating systems, applications, firmware, kernels, and dependencies, and then the platform tool notes. It finishes with compliance, unsupported and end-of-life systems, and automation.

A complete worked example of the whole workflow, with a sample inventory and a sample status report, appears in [[Patch-Lifecycle]] and [[Patch-Compliance]]. Those artifacts are deliberately fictional so they can be studied and copied without touching real systems.

> [!note]+ Keep your own lab records
>
> As you read, use the patch management labs in `08-Practical-Labs/`. Take a virtual machine snapshot before applying anything, use only isolated lab networks, and record each command and its output. A change you cannot verify is not a completed change.

## Summary

Patch management is the controlled, evidence-based process of moving systems from a vulnerable state to a patched and verified state. It exists because known flaws are actively attacked, but because patches themselves can cause outages, the process includes testing, staging, verification, and rollback. It is a continuous loop of eight stages, shared across several roles, and supported by the platform commands introduced throughout this module.

## References

- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — National Institute of Standards and Technology, July 2013. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Microsoft Learn: Configure update settings (Windows Update policy CSP)](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
