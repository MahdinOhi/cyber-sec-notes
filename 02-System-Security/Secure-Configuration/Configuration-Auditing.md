---
title: Configuration Auditing
aliases:
  - Configuration Audit Tools
  - Host Configuration Assessment
tags:
  - system-security
  - secure-configuration
  - auditing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configuration Auditing

> [!info]+ Key idea
>
> Configuration auditing systematically checks a host's effective settings against a baseline and produces evidence of the result. Tools such as OpenSCAP, CIS-CAT, and Lynis automate most checks, while custom scripts cover local requirements. An audit is only useful if its evidence is trustworthy and its findings are acted upon.

## Version assumptions

Assume Ubuntu 24.04 LTS with `scap-security-guide` and OpenSCAP 1.3, CIS-CAT Pro, and Lynis 3.x, or Windows Server 2022 with the Microsoft Security Compliance Toolkit. Tool versions and available benchmark content change frequently, so confirm with `oscap --version`, `lynis --version`, and the CIS-CAT release notes.

> [!warning]+ Options differ by version
>
> Benchmark profiles and rule identifiers change between SCAP content releases. Do not interpret a rule ID from one version as identical in another. Always record the content version used for an audit so results can be reproduced. Run audits only on hosts you own or are authorised to assess.

## What an audit produces

A configuration audit compares actual state to expected state and produces:

- a list of pass, fail, and not-applicable checks,
- a score or compliance percentage,
- evidence such as command output, file hashes, and timestamps,
- a remediation recommendation for each failure,
- a record of the tool and content versions used.

The diagram shows the audit workflow and how findings feed remediation.

```mermaid
flowchart TD
    B["Baseline and audit content"] --> S["Select profile for host role"]
    S --> R["Run audit tool in read-only mode"]
    R --> E["Collect evidence and results"]
    E --> A{"Finding is a true failure?"}
    A -->|No, not applicable| N["Record rationale and exclude"]
    A -->|Yes| P["Prioritise by risk"]
    P --> C["Remediate through change control"]
    C --> V["Re-audit to confirm fix"]
    V --> E
```

The important detail is the re-audit loop. A finding is not closed until a fresh audit confirms the fix. Auditing once and assuming success is a common mistake.

## OpenSCAP

OpenSCAP is an open-source implementation of the Security Content Automation Protocol (SCAP). It reads SCAP content such as XCCDF benchmarks and checks the host against a selected profile. On Ubuntu, the `scap-security-guide` package provides content for OS baselines.

INSECURE example, running an audit with no profile selection and no report, producing an unusable result:

```bash
# Insecure practice: no profile, no saved evidence
oscap xccdf eval
```

SECURE replacement:

```bash
# Secure audit practice on Ubuntu 24.04
sudo apt install scap-security-guide openscap-scanner
PROFILE=$(oscap info /usr/share/xml/scap/ssg/content/ssg-ubuntu2404-ds.xml | grep -o 'xccdf_org.ssgproject.content_profile_[a-z0-9_]*' | head -n1)
echo "Selected profile: $PROFILE"
sudo oscap xccdf eval \
  --profile "$PROFILE" \
  --results /var/tmp/audit-results.xml \
  --report /var/tmp/audit-report.html \
  /usr/share/xml/scap/ssg/content/ssg-ubuntu2404-ds.xml
```

What changed and why:

- A named profile is selected so the audit matches the host's role rather than using an arbitrary default.
- `--results` saves machine-readable data; `--report` saves a human-readable HTML report. Both are evidence.
- The exact content file path must match the installed version; list `/usr/share/xml/scap/ssg/content/` to find it.

Required privileges: root for most checks. Expected result: an HTML report with pass and fail rows. Common errors: a profile not present in the installed content, or a rule that is not applicable to the host; record not-applicable decisions rather than silently ignoring them.

> [!note+] Check mode
>
> OpenSCAP evaluation is read-only; it reports findings but does not change the system. Some SCAP content can also generate remediation scripts, but run those only after review and in a lab.

## CIS-CAT

CIS-CAT is a tool from the Center for Internet Security that evaluates hosts against CIS Benchmarks. It produces a score and a detailed report with remediation steps. It requires a free license agreement for the Pro version and supports Linux, Windows, and other platforms.

Typical use is to select the benchmark matching the operating system version, run the assessment with an account that can read all settings, and export the report. The key discipline is version matching: a benchmark for Ubuntu 22.04 is not valid for 24.04. Reports should include the benchmark version and the assessment date. See [[Security-Configuration-Baselines]] for how to choose and tailor a benchmark.

## Lynis

Lynis is a host-based auditing tool for Unix-like systems. It runs many small tests and produces a report with a hardening index and suggestions.

INSECURE example, running as a normal user so privileged checks are skipped:

```bash
# Insecure practice: incomplete audit due to missing privileges
lynis audit system
```

SECURE replacement:

```bash
# Secure: run with privileges so all tests execute
sudo lynis audit system --quick
sudo lynis show details 2>/dev/null | head -n 20
```

What changed and why:

- Running with `sudo` allows Lynis to read protected files and settings, so the audit covers more checks.
- `--quick` reduces runtime for routine checks; a full audit can be run on a schedule.
- The output includes warnings and suggestions, plus the hardening index. Store the report file, usually under `/var/log/lynis/`.

Expected result: a report listing tests, warnings, and suggestions. Common errors: tests skipped because of missing privileges, and suggestions that do not apply to the host's role. Review rather than apply blindly.

## Custom audit scripts

Tools cannot cover local requirements, so small read-only scripts are useful. A script should check a value and exit with a status that automation can interpret.

INSECURE example, a script that changes settings while pretending to audit:

```bash
#!/usr/bin/env bash
# Insecure: an "audit" that silently modifies the system
sed -i 's/PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
```

SECURE replacement, a read-only check:

```bash
#!/usr/bin/env bash
# check-ssh-hardening.sh - read-only check, lab use
set -euo pipefail
fail=0
check() {
  local value="$1"
  if [ "$value" = "no" ]; then
    echo "PASS: $2"
  else
    echo "FAIL: $2 (found '$value')"
    fail=1
  fi
}
check "$(sshd -T 2>/dev/null | awk '/^permitrootlogin/{print $2}')" "PermitRootLogin is no"
check "$(sshd -T 2>/dev/null | awk '/^passwordauthentication/{print $2}')" "PasswordAuthentication is no"
exit "$fail"
```

What changed and why:

- The script only reads effective values with `sshd -T`; it never edits files.
- `set -euo pipefail` makes the script fail on unexpected conditions.
- Each check prints PASS or FAIL and a final exit status, so it can be used by automation.
- It checks effective values rather than raw file text, which is more reliable.

Required privileges: root or a user permitted to run `sshd -T`. Expected result: two PASS lines on a hardened host and exit status 0. Common error: `sshd -T` failing because of a syntax error in the config, which the script reports as FAIL; investigate the root cause.

## Evidence quality

Evidence should be reproducible and tamper-evident.

- Record the tool and content versions, the host identity, the profile used, and the exact date and time.
- Preserve raw output, not only a summary.
- Store reports in a location separate from the audited host where possible.
- Hash critical files and record the hashes so later changes are detectable.
- Distinguish an automated check from a manual verification; some settings require human review.

[[Configuration-Compliance]] explains how to turn this evidence into a compliance report, and [[Configuration-Management]] explains the correction loop that closes findings.

## Common mistakes

- Running an audit with insufficient privileges and treating skipped checks as passes.
- Choosing the wrong profile or benchmark version.
- auditing once and never rechecking after remediation.
- Treating a score as a substitute for understanding the findings.
- Applying remediation commands from a report without testing them in a lab.

## Summary

Configuration auditing checks effective host settings against a baseline and produces evidence. OpenSCAP, CIS-CAT, and Lynis automate most checks; custom scripts cover local requirements and must be read-only. Always select the correct profile and content version, run with sufficient privileges, preserve raw evidence, and re-audit after remediation. A finding is closed only when a fresh audit confirms the fix.

## References

- [OpenSCAP Documentation](https://www.open-scap.org/resources/documentation/) — OpenSCAP Project, current. Accessed 2026-11-23.
- [SCAP Security Guide project](https://github.com/ComplianceAsCode/content) — ComplianceAsCode community, current. Accessed 2026-11-23.
- [CIS-CAT assessment tool](https://www.cisecurity.org/cybersecurity-tools/cis-cat-pro) — Center for Internet Security, current. Accessed 2026-11-23.
- [Lynis Documentation](https://cisofy.com/documentation/lynis/) — CISOfy, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — Assessment and Authorization (CA) family](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit](https://learn.microsoft.com/en-us/windows/security/operating-system-security/ai-and-machine-learning/security-compliance-toolkit) — Microsoft, current. Accessed 2026-11-23.
