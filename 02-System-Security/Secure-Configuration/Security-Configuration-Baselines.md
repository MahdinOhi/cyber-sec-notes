---
title: Security Configuration Baselines
aliases:
  - Configuration Baseline
  - Secure Baseline
tags:
  - system-security
  - secure-configuration
  - baselines
  - cis
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Configuration Baselines

> [!info]+ Key idea
>
> A security configuration baseline is a documented, approved set of settings that a system must meet before it is considered safe. It turns general policy into a concrete checklist, gives auditors something to measure, and gives administrators a known-good state to return to after drift.

## What a baseline is

A baseline is a reference point. In configuration security it is the minimum set of settings that every system of a given type must satisfy. A baseline for an Ubuntu 24.04 web server might specify a locked-down SSH daemon, a host firewall with a default-deny policy, no direct root login, specific kernel parameters, and a logging configuration. A baseline for a Windows Server 2022 domain member might specify password and lockout policy, audit categories, Security Options, and a Defender Firewall profile.

The word "minimum" matters. A baseline is not the ideal configuration; it is the floor below which no system should fall. Individual systems can be stricter, but not weaker, unless an exception is approved and recorded.

> [!note]+ Baseline versus standard versus policy
>
> A policy is a high-level statement of intent, such as "all remote access must be authenticated." A standard is a mandatory, organisation-wide requirement, such as "SSH must use key-based authentication." A baseline is the technical implementation of those requirements for a specific platform, such as the exact `sshd_config` values. [[Configuration-Compliance]] explains how these layers map to frameworks.

## Why baselines exist

Baselines solve four practical problems.

- Consistency. Without a baseline, every administrator configures a new machine differently, and no one can say what "secure" means.
- Repeatability. A baseline lets you build the fiftieth server as safely as the first.
- Measurability. Auditors need a fixed list of checks. A baseline converts vague concern into testable assertions.
- Recovery. When configuration drifts, the baseline defines the target state that automation restores.

The need for baselines became obvious as operating systems grew. Early systems shipped with few settings and permissive defaults. Modern systems have thousands of tunable options, and vendors optimise many of them for ease of setup rather than security. CIS Benchmarks, the DISA Security Technical Implementation Guides (STIGs), and vendor guides such as Microsoft's Security Compliance Toolkit were created to give organisations a vetted starting point.

## Types of baselines

Baselines can be grouped by scope.

- Platform baselines cover the operating system: kernel parameters, services, accounts, permissions, and audit settings. CIS Benchmarks for Ubuntu, RHEL, and Windows are examples.
- Application baselines cover a specific service, such as an nginx TLS configuration or a PostgreSQL `pg_hba.conf` rule set.
- Role baselines combine platform and application settings for a purpose, such as "web server" or "database server."
- Minimum-security versus hardened baselines differ in strictness. A minimum baseline fixes obvious problems; a hardened baseline applies defense in depth and may reduce convenience or compatibility.

The choice of baseline is a risk decision. A lab machine and a payment-card system should not share the same baseline because the cost of failure differs.

## The configuration lifecycle

A baseline is not a static document. It moves through a lifecycle that connects policy, implementation, verification, and change. The diagram below shows that loop.

```mermaid
flowchart TD
    A["Policy and risk requirements"] --> B["Select and tailor a baseline"]
    B --> C["Build system to baseline"]
    C --> D["Test and validate settings"]
    D --> E["Approve and deploy"]
    E --> F["Continuous monitoring and audit"]
    F --> G{"Drift detected?"}
    G -->|No| F
    G -->|Yes| H["Assess change and risk"]
    H --> I{"Authorised change?"}
    I -->|Yes| J["Update baseline and redeploy"]
    I -->|No| K["Remediate to baseline"]
    J --> B
    K --> F
```

The important parts of this diagram are the two feedback paths. If drift is an authorised improvement, the baseline itself must change and the loop returns to step B. If drift is unauthorised, the system is remediated back to the existing baseline. Confusing these two cases is a common mistake that leads teams to "fix" legitimate changes or to accept malicious ones. [[Configuration-Management]] and [[Automated-Configuration-Management]] return to this loop in detail.

## Building a baseline: before and after

Baselines have a before-and-after dimension too. The "before" state is a fresh installation with vendor defaults; the "after" state is the tailored baseline.

INSECURE example, a fresh Ubuntu 24.04 host with default SSH and permissive home directory permissions:

```text
# Default sshd_config fragment (convenient, not secure)
#PermitRootLogin prohibit-password
#PasswordAuthentication yes
HomeDirectory mode 0755
```

SECURE replacement, the baseline values:

```text
# Hardened baseline values
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
# /home/labuser mode 0750 or stronger
```

What changed and why:

- Root login is disabled so every administrative action is attributable to a named account.
- Password authentication is disabled so online guessing and reused passwords cannot work over SSH.
- Home directory permissions are tightened so other local users cannot read user files.

These values are illustrative baseline entries, not a complete profile. A real baseline lists hundreds of settings with the exact check command for each, such as `sshd -T | grep permitrootlogin` and `stat -c '%a' /home/labuser`.

## What a good baseline contains

A usable baseline entry has five fields.

1. Setting identifier: the exact directive, registry value, or policy name.
2. Secure value: the required value, with an allowed range where relevant.
3. Rationale: why the value is safer, including the threat it addresses.
4. Check command: how to verify the current value on a live system.
5. Remediation command or procedure: how to correct a non-compliant value.

Optional but valuable fields include the CIS control number or NIST control mapping, the owner responsible for exceptions, and the version of the baseline.

> [!note]+ Scoring and profiles
>
> CIS Benchmarks provide Level 1 and Level 2 profiles. Level 1 reduces obvious attack surface with little usability impact; Level 2 is stricter and may break functionality. A benchmark tool produces a score, but a perfect score is not the goal if it prevents the system from doing its job. Tailor deliberately and document deviations.

## Selecting and tailoring a baseline

The process of adopting a baseline follows a repeatable sequence.

1. Identify the platform and version exactly, for example Ubuntu 24.04 LTS or Windows Server 2022. Benchmarks are version-specific.
2. Choose an authoritative source, such as a CIS Benchmark for that version or a vendor security guide.
3. Classify the system by role and data sensitivity. A public web server needs a different profile from an internal build agent.
4. Review each recommendation for compatibility with required software. Document every deviation with a reason and an approver.
5. Apply the baseline in a lab first, run functional tests, then deploy.
6. Capture evidence of compliance and store it where an auditor can find it.
7. Schedule periodic review, because new versions of software and benchmarks appear.

> [!warning]+ Check the version before copying settings
>
> A directive that exists in one version may be renamed or removed in another. For example, OpenSSH removed the `Protocol` directive in 7.6, and PAM removed `pam_tally2` in favour of `pam_faillock` in newer releases. Always confirm the version with `ssh -V`, `nginx -v`, `psql --version`, or the Windows build number before applying any baseline value.

## Common mistakes

- Applying a benchmark mechanically without testing functionality. This causes outages and erodes trust in the security team.
- Treating the baseline as a secret. Auditors and administrators need the same documented target.
- Forgetting application owners. A baseline that breaks an application will be reverted the moment it reaches production.
- Ignoring drift. A baseline that is checked only once at build time decays quickly.
- Confusing a scanner score with compliance. A tool reports what it can observe; some settings require manual verification.

## Verification and evidence

A baseline is only real if compliance can be demonstrated. Evidence includes command output, configuration files with timestamps, scanner reports, and change records. [[Configuration-Auditing]] covers tools such as OpenSCAP, CIS-CAT, and Lynis that produce this evidence automatically. [[Configuration-Compliance]] explains how to map the results to a framework and report them.

## Summary

A security configuration baseline is the documented minimum set of safe settings for a platform. It converts policy into testable values, provides consistency and recovery, and follows a lifecycle of selection, tailoring, deployment, monitoring, and change. A good entry names the setting, the secure value, the rationale, a check command, and a remediation procedure. Baselines must be version-specific and tailored to the role of the system.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [The CIS Controls v8](https://www.cisecurity.org/controls) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit and Baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/ai-and-machine-learning/security-compliance-toolkit) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation — Security](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [DISA Security Technical Implementation Guides (STIGs)](https://www.disa.mil/cybersecurity/rmf/stigs) — Defense Information Systems Agency, current. Accessed 2026-11-23.
