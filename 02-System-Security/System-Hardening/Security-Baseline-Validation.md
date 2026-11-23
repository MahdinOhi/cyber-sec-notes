---
title: Security Baseline Validation
aliases:
  - Baseline Validation
  - Compliance Scanning
  - OpenSCAP Assessment
tags:
  - system-security
  - hardening
  - validation
  - compliance
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Baseline Validation

> [!info]+ Key idea
>
> Baseline validation is the measurement step that answers whether a host actually meets its approved baseline. It uses audit commands, SCAP evaluations, and scoring tools to produce evidence: a dated report listing each control, its result, and any exceptions. Validation is not proof of security, but without it there is no defensible claim that hardening worked.

## What validation is for

After a baseline is selected and applied, four questions remain: did every setting take effect, did the change break anything, which exceptions exist, and can the result be shown to an auditor or incident responder. Validation answers them in a repeatable way.

In the workflow from [[Hardening-Methodology]], validation appears twice: as gap assessment before changes and as verification afterwards. It then continues periodically to detect [[Configuration-Drift]]. The same tooling serves all three uses, which is why it is worth setting up properly.

> [!note+] Validation versus vulnerability scanning
>
> Baseline validation checks configuration state against a known standard, such as whether root login is disabled. Vulnerability scanning looks for known software defects. They are different disciplines; scanning is covered in Module 5. A host can pass validation and still be vulnerable because a required service has an unpatched flaw.

## Methods of validation

Three methods are used in practice, often together:

- Manual audit commands taken from a benchmark or internal baseline. They are transparent and need no special tooling, but do not scale.
- SCAP (Security Content Automation Protocol) evaluations, where machine-readable content describes checks and expected results. OpenSCAP is the common open-source evaluator.
- Vendor or commercial assessment tools, such as CIS-CAT Pro or the Microsoft Security Compliance Toolkit's Policy Analyzer, which provide scoring and reporting around the same underlying checks.

All three should produce the same core artefact: a result for each control, with evidence that can be reproduced.

## Manual validation with audit commands

A baseline entry normally includes an audit command and an expected value. Checking a few of them by hand is a useful sanity check and is how a lab exercise can begin without extra software.

```bash
# Example CIS-style checks on Ubuntu 24.04; run as root where needed.
# Purpose: verify SSH hardening decisions without changing anything.
sudo sshd -T | grep '^permitrootlogin'     # expect: no
sudo sshd -T | grep '^passwordauthentication'  # expect: no

# Verify permissions on the SSH configuration:
stat -c '%a %U:%G %n' /etc/ssh/sshd_config   # expect: 600 or 644, root:root

# Verify no unexpected world-writable directories:
sudo find / -xdev -type d -perm -0002 ! -perm -1000 -print 2>/dev/null
```

Possible errors: a check that returns nothing may mean the option is not present, in which case the daemon's default applies; use `sshd -T` to see effective values rather than grepping the file. Verification: record each command's output alongside the control ID from the baseline.

```powershell
# Purpose: verify a Windows baseline setting: UAC and a firewall profile.
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA
Get-NetFirewallProfile -Name Domain | Select-Object Enabled, DefaultInboundAction
```

These commands were explained in [[Privilege-Reduction]] and [[Firewall-Configuration]]. Manual checks are useful for learning and for spot checks, but a full benchmark has hundreds of controls, so automation is needed at scale.

## SCAP and OpenSCAP

SCAP is a NIST-standardised family of specifications for expressing security configuration content. Its main components include XCCDF (the checklist and scoring format), OVAL (the check language), and CPE (the platform naming format). NIST SP 800-126 Rev. 3 defines SCAP; the underlying concepts are introduced in [[Secure-System-Baselines]].

OpenSCAP (`oscap`) evaluates SCAP content on a local host.

```bash
# Purpose: install and verify OpenSCAP on Ubuntu. Root required.
sudo apt install openscap-scanner scap-security-guide
oscap --version

# List available profiles in the installed security guide:
oscap info /usr/share/xml/scap/ssg/content/ssg-ubuntu2404-ds.xml

# Evaluate a host against a profile and produce human-readable and machine-readable output:
sudo oscap xccdf eval \
    --profile xccdf_org.ssgproject.content_profile_cis_level1_server \
    --results /var/tmp/scan-results.xml \
    --report /var/tmp/scan-report.html \
    /usr/share/xml/scap/ssg/content/ssg-ubuntu2404-ds.xml
```

Explanation of the command:

- `xccdf eval` selects XCCDF evaluation mode.
- `--profile` chooses the baseline profile inside the content file; the exact identifier varies by distribution and version, so list profiles with `oscap info` first.
- `--results` writes machine-readable results for later comparison.
- `--report` writes an HTML report that is easy to review.
- The final argument is the source data stream file, whose path varies by OS. On RHEL-family systems the SCAP Security Guide installs files under `/usr/share/xml/scap/ssg/content/` with names such as `ssg-rhel9-ds.xml`.

Illustrative report summary:

```text
# Example summary (illustrative, not a real scan result)
Rule                                              Result
Ensure SSH root login is disabled                 pass
Ensure password authentication is disabled        pass
Ensure auditd is installed and enabled            fail
Ensure /tmp is mounted with nodev,nosuid,noexec   fail

Score: 78.4%
```

Possible errors: "File not found" means the SCAP content package is missing or the path is wrong; "Unknown profile" means the identifier must be taken from `oscap info`. A scan run without root can produce misleading failures because audit commands cannot read protected files. Verification: re-run with correct privileges and compare the machine-readable results between scans to see whether drift occurred.

> [!warning]+ Validation can be noisy on a live system
>
> Scans read many files and may briefly increase CPU and disk use. A few checks attempt to verify runtime state and can produce different results depending on load. Schedule scans in a maintenance window, and never apply remediations automatically from a scan without reviewing them first.

## CIS-CAT and vendor tools

CIS provides CIS-CAT Lite and Pro tools that evaluate a host against CIS Benchmarks and produce scored reports. They follow the benchmark's own scoring rules, which are described in [[CIS-Benchmarks]]. On Windows, the Microsoft Security Compliance Toolkit includes Policy Analyzer and recommended baseline GPOs so effective policy can be compared with a known baseline. Group Policy results from `gpresult /h` provide additional evidence of which settings were applied.

These tools are useful because they encode expert-written checks and produce consistent reports. Their limitation is that a score is a summary: a host with a high score can still have one critical failing control, so reports must be read control by control.

## Audit scripts

A small internal audit script is sometimes the most practical option for a specific baseline. A Bash script can run a list of checks and print a pass or fail line per control; PowerShell can do the same on Windows. The key requirements are:

- Each check has a stable identifier that matches the baseline.
- Output includes the observed value, expected value, and result.
- The script exits with a status code so automation can detect failure.
- It is version-controlled and reviewed like any other code; see [[System-Hardening-Automation]].

Audit scripts are easy to write badly: they may check a file rather than the effective setting, or assume a path that differs between versions. Always test them against a known-good and a known-bad lab host.

## Evidence and reporting

A useful validation report contains:

- Host identity: hostname, IP address, operating system and version.
- Baseline identity: source, profile, and version, such as "CIS Ubuntu Linux 24.04 LTS Benchmark, Level 1."
- Tool identity: name and version, content file version, and scan timestamp.
- Results per control: identifier, title, expected value, observed value, and pass or fail.
- Exception references for failing controls that are formally accepted.
- An overall summary with counts, while making clear that the score is not a security guarantee.
- The name of the operator or system that ran the validation, and the location of raw output files.

## Sample report structure

```text
# Baseline validation report (illustrative)
Host: ubuntu-lab-01 (192.168.56.10)
OS: Ubuntu 24.04 LTS
Baseline: Internal Linux Server Baseline v2.1 (derived from CIS Level 1)
Tool: OpenSCAP 1.3.x, SSG content version 2026-11
Scan date: 2026-11-23 10:15 UTC
Operator: labuser

Control ID   Title                          Expected   Observed   Result
SSH-04       Disable root SSH login         no         no         PASS
SSH-05       Disable password auth          no         no         PASS
AUD-02       auditd enabled                 enabled    inactive   FAIL
NET-03       /tmp mount options             nosuid     default    FAIL

Passed: 46   Failed: 2   Exceptions: 0/2
Raw results: /var/tmp/scan-results.xml
Reviewer: (signature)
```

The report distinguishes raw results from interpretation. A reviewer can reproduce the scan and verify any line, which is what makes the artefact trustworthy.

## Common mistakes

- Running a scan with insufficient privileges and treating the failures as real.
- Using a profile that does not match the operating system version.
- Reporting only the percentage score and ignoring the failed critical controls.
- Not recording the content or baseline version, so results cannot be compared over time.
- Treating a passing scan as proof that no further work is needed.
- Ignoring exceptions in the report or allowing them to expire unnoticed.
- Never re-scanning after remediation, so drift remains invisible.

## Advanced considerations

Enterprise programmes feed scan results into a dashboard that trends compliance over time and correlates it with patch and vulnerability data. The same results can drive automated tickets for remediation. Care is needed: automated ticket creation from raw scan output can generate noise, so results should be validated first, following the discipline in Module 5's [[Vulnerability-Validation]].

Scanners can have false results when an environment uses an unusual configuration that satisfies the security intent by another means. In that case the correct action is to document a tailored control or an exception, not to disable the check.

## Scheduling continuous validation

Validation is most useful when it is routine rather than event-driven. A practical schedule has three tiers:

- After every change: run only the checks affected by the change, immediately, as the verification step of [[Hardening-Methodology]].
- Daily or weekly: run the full baseline scan on all hosts in scope and compare results with the previous run, so new drift is visible quickly.
- Monthly or quarterly: produce a formal compliance report with evidence, exceptions, and sign-off for management and audit.

Automation makes this affordable. A playbook or scheduled task can run checks, store the raw output with a timestamp, and raise a ticket only when a result changes from pass to fail. Constant failing results are less useful than a clear signal that something new went wrong.

Remember that validation reads the state at one moment. A host that passes a daily scan may have drifted and been corrected before the next one, so continuous monitoring through file auditing and configuration management, described in [[Configuration-Drift]], complements scheduled scans.

## Summary

Baseline validation produces reproducible evidence that a host matches its approved configuration. Use manual audit commands for learning and spot checks, OpenSCAP or CIS-CAT for full benchmarks, and audit scripts for internal baselines. Record host, baseline, tool, results, and exceptions in a dated report, and repeat the validation to detect drift. A score summarises results but never replaces reading the individual controls.

## References

- [NIST SP 800-126 Rev. 3: Security Content Automation Protocol (SCAP) Version 1.3](https://doi.org/10.6028/NIST.SP.800-126r3) — NIST, 2024. Accessed 2026-11-23.
- [OpenSCAP documentation](https://www.open-scap.org/documentation/) — OpenSCAP project, current. Accessed 2026-11-23.
- [SCAP Security Guide project](https://github.com/ComplianceAsCode/content) — ComplianceAsCode community, current. Accessed 2026-11-23.
- [CIS Benchmarks and CIS-CAT](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
