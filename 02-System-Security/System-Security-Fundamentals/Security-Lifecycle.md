---
title: Security Lifecycle
aliases:
  - System Security Lifecycle
  - Security Development Lifecycle
tags:
  - system-security
  - fundamentals
  - governance
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Lifecycle

> [!info]+ Key idea
>
> Security is a continuous lifecycle, not a one-time setup. Requirements, design, implementation, verification, operation, and disposal repeat for every system, and each phase has its own security decisions and evidence.

## Why a lifecycle is needed

Systems change. New features are added, packages are updated, people join and leave, threats evolve, and eventually the system is retired. A security control that was correct at launch can be wrong a year later. The lifecycle is the structure that keeps security decisions current and makes responsibility explicit.

The lifecycle view also corrects a common misconception: that security happens at the end, during testing. Finding a structural flaw at testing is expensive because the design must change. Finding it during requirements costs a sentence. [[Security-Principles]] and [[System-Security-Architecture]] both point to the same conclusion — early decisions dominate later outcomes.

> [!note+] Terminology varies
>
> Different frameworks use different phase names and counts. What matters is the pattern: decide what is needed, design how to meet it, build it, prove it works, run it, and retire it safely.

## The six phases

```mermaid
flowchart TD
    R["1. Requirements: assets, objectives, risk, compliance"] --> D["2. Design: architecture, zones, trust boundaries, controls"]
    D --> I["3. Implementation: build, configure, baseline, harden"]
    I --> V["4. Verification: test, review, assess, authorise"]
    V --> O["5. Operation: monitor, patch, respond, review"]
    O -->|"change or new threat"| R
    O --> X["6. Disposal: sanitise, retire, preserve records"]
```

The arrow from operation back to requirements is the most important one in the diagram. It represents change: a new feature, an incident, or a new regulation restarts the cycle. Skipping it is how systems accumulate unmanaged risk.

### Phase 1: Requirements

Requirements state what security the system must achieve. They come from several sources: laws and regulations, contracts, the organisation's policy hierarchy ([[Security-Policies-and-Procedures]]), risk assessment ([[Threat-Vulnerability-Risk-and-Exploit]]), and threat modeling ([[Threat-Modeling-Fundamentals]]).

Good requirements are specific and testable. "The system shall be secure" is not a requirement; "all administrative sessions shall require two authentication factors and be recorded" is. Each requirement should name an objective from [[Security-Objectives-CIA-Triad]] so its purpose is clear.

A requirements traceability matrix links each requirement to its design decision, implementing control, and verification test. It is a simple but powerful artefact:

```text
REQ-07 | Administrative access requires MFA
Objective: Authenticity, Accountability
Source: Policy SEC-POL-03; risk R-021
Design: Identity provider with MFA; bastion host
Control: IA-2, IA-5, AU-2 in NIST SP 800-53 terms
Verification:Attempt admin login without second factor in lab; must fail
Status: Verified 2026-11-20
```

### Phase 2: Design

Design turns requirements into structure. Here you choose the architecture, zones, trust boundaries, and control placement described in [[System-Security-Architecture]]. Threat modeling is most valuable at this stage, because changes are still cheap.

Design outputs include a component diagram, data-flow diagram, trust-boundary list, control selection with justification, and a list of assumptions. Recording assumptions is important: "we assume the management network is physically controlled" is a statement that can later be challenged.

### Phase 3: Implementation

Implementation builds the design: installing and configuring systems, writing code, applying baselines ([[Secure-System-Baselines]]), and hardening hosts (Module 2). Security quality here depends on following the design and on reviewing changes.

Secure coding practices belong here and are covered in Module 7; [[Secure-Coding]] and [[Code-Review]] are the relevant notes. Infrastructure as code lets configuration be reviewed and versioned like software, which improves consistency. It also means a mistake can spread quickly, so review applies to infrastructure definitions too.

### Phase 4: Verification

Verification answers "did we build it correctly and does the control work?" Methods include unit and integration tests, static and dynamic analysis, configuration audits, vulnerability scanning, penetration testing in authorised labs, and formal assessment. Module 5 covers scanning concepts; Module 7 covers application testing; Module 8 provides procedures.

The rule repeated throughout the series applies here: a change you cannot verify is not a completed change. Verification evidence — command output, test results, configuration exports — should be retained for the authorisation decision and for later comparison. [[Security-Assessment-Fundamentals]] distinguishes the assessment types.

A simple verification pattern on Linux:

```bash
# Verify the effective SSH configuration, not just the file contents.
sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
# Example output on Ubuntu 24.04 (illustrative)
# permitrootlogin no
# passwordauthentication no

# Verify that only expected accounts are privileged.
getent group sudo
# Example output (illustrative)
# sudo:x:27:labuser
```

### Phase 5: Operation

Operation is the longest phase. It includes monitoring, logging, patching, vulnerability management, backup testing, access reviews, incident response, and configuration drift detection. Modules 2, 4, 5, and 6 are largely about this phase.

Operation is where the lifecycle becomes a loop. Patches change the system; new vulnerabilities are discovered; incidents reveal design flaws. Each of these should feed back into requirements or design rather than being handled as isolated tickets. [[Patch-Lifecycle]] and [[Vulnerability-Management-Lifecycle]] are specialised cycles nested inside this phase.

Effective operation depends on ownership: every control needs an owner who watches it, and every alert needs a response path. [[Accountability]] and [[Security-Policies-and-Procedures]] supply the structure.

### Phase 6: Disposal

Disposal retires a system safely. Security tasks include sanitising or destroying storage media, revoking credentials and certificates, removing accounts and DNS entries, transferring or archiving data according to retention rules, preserving logs needed for investigations, and updating the asset inventory.

Poor disposal creates real risk. A decommissioned server with an unencrypted disk can leak years of data. A service account left active can be used long after the system is gone. [[Confidentiality]] and [[Integrity]] both have a disposal dimension; media handling is a control family in NIST SP 800-53 (MP).

## Relationship to other lifecycles

Three specialised lifecycles fit inside this general model. Understanding the relationship prevents duplication and confusion.

### Secure SDLC

The secure software development lifecycle applies the same phases to software, with more detail on coding and testing: security requirements, secure design and threat modeling, secure coding, code review, SAST/DAST/SCA, security testing, secure deployment, and maintenance. Module 7 covers it in [[Secure-Software-Development-Lifecycle]]. The general lifecycle in this note is the parent; the secure SDLC is the software-specific instance.

### Patch lifecycle

Patching is the operational loop of identifying, prioritising, testing, deploying, verifying, and rolling back fixes. See [[Patch-Lifecycle]] and [[Introduction-to-Patch-Management]]. It corresponds mainly to phase 5, but a patch that introduces a new feature can trigger phase 1 again.

### Vulnerability lifecycle

Vulnerability management discovers, validates, scores, prioritises, remediates, and reports weaknesses. See [[Vulnerability-Management-Lifecycle]] and [[Introduction-to-Vulnerability-Management]]. Its findings feed verification and operation, and recurring findings may indicate a requirements or design problem.

> [!important]+ One vocabulary, three scales
>
> The system lifecycle spans years, the patch cycle spans days or weeks, and the vulnerability cycle runs continuously. Use the same risk language across all three, as defined in [[Threat-Vulnerability-Risk-and-Exploit]].

## Security gates and authorisation

A gate is a decision point where a system may not proceed until conditions are met. Common gates include design review before implementation, security testing before deployment, and annual authorisation to operate.

Gates work when criteria are explicit and evidence is required. They fail when they become paperwork. The criteria should come from requirements and the baseline, and the evidence should be the verification results described above. [[Security-Assessment-Fundamentals]] covers the independence and reporting aspects.

## Practical example: adding a service to a lab host

Walk the phases for a small change — adding an SSH service to a lab VM.

1. Requirements: remote administration is needed; it must use keys, prevent root login, and be logged. Objectives: authenticity, accountability.
2. Design: bind SSH to the management network only; use a dedicated group for administrators; ship logs off-host.
3. Implementation: install the package, apply the configuration, restrict the firewall, create accounts.
4. Verification: check effective settings with `sshd -T`, confirm the firewall rule, test key login and password rejection, confirm log arrival.
5. Operation: monitor for failed logins, patch OpenSSH, review the admin group quarterly, test the backup of host keys.
6. Disposal: when the VM is retired, remove its host keys from known_hosts files, revoke its certificates, and wipe its disk.

This small example contains the same structure as a large programme. The difference is scale and formality, not the pattern.

## Common mistakes

- Treating security as a final test rather than a lifecycle activity.
- Requirements that cannot be tested.
- Design decisions made in code and never documented.
- Verification performed only once, at deployment.
- Operation without feedback into requirements, so the same weaknesses recur.
- No disposal plan, leaving credentials and data behind.
- Separate, disconnected processes for patching and vulnerability management that contradict each other.

## Advanced considerations

DevOps and continuous delivery compress the lifecycle: requirements, implementation, verification, and operation can repeat many times a day. This only works when security checks are automated and version-controlled; manual gates become bottlenecks that teams bypass. The same principles apply, but the evidence must be produced continuously.

NIST SP 800-37 Rev. 2 describes the Risk Management Framework as a six-step process — Prepare, Categorize, Select, Implement, Assess, Authorize, and Monitor — that maps closely onto this lifecycle. NIST SP 800-160 Vol. 1 frames the same activities as systems security engineering. Frameworks differ in vocabulary, not in underlying logic.

Metrics close the loop. Useful measures include time to patch, percentage of assets with current baselines, number of exceptions past expiry, and recurring findings. These turn the lifecycle from a sequence of tasks into a managed process with evidence of improvement.

## Summary

Security spans requirements, design, implementation, verification, operation, and disposal, with a feedback loop from operation back to the start. Each phase produces specific artefacts and evidence. The secure SDLC, patch lifecycle, and vulnerability lifecycle are specialised instances that must share the same risk vocabulary. Build in security early, verify at gates, monitor continuously, and retire systems cleanly.

## References

- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [NIST SP 800-37 Rev. 2: Risk Management Framework for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-37r2) — National Institute of Standards and Technology, December 2018. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-64 Rev. 2: Security Considerations in the System Development Life Cycle](https://doi.org/10.6028/NIST.SP.800-64r2) — National Institute of Standards and Technology, October 2008. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, February 2024. Accessed 2026-11-23.
- [Microsoft Learn: Security Development Lifecycle](https://learn.microsoft.com/en-us/securityengineering/sdl/) — Microsoft, current. Accessed 2026-11-23.
