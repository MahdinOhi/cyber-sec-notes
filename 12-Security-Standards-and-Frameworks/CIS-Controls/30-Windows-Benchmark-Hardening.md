---
title: Windows Benchmark Hardening
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - windows
  - hardening
  - group-policy
  - cis-benchmarks
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/cis-controls-list
---

# Windows Benchmark Hardening

This note explains Benchmark-style hardening for Windows systems in an authorized lab. It covers scope, setting categories, policy delivery, verification, and common failure modes. It does not reproduce official Benchmark text.

> [!info]+ Key idea
>
> Windows hardening applies a documented baseline through Group Policy, MDM, or scripting, then verifies the result. Central policy beats local edits because it survives reboots and user changes.

## Scope and preparation

Windows Benchmarks are written for specific releases and roles. A server profile differs from a workstation profile. A domain-joined host differs from a standalone host.

Preparation steps follow.

1. Record the Windows release and edition.
2. Choose the matching official Benchmark.
3. Select the appropriate profile.
4. Build a lab that mirrors production.
5. Take a restore point.
6. List business applications to test.

> [!warning]+ Test before broad deployment
>
> A strict policy can block applications or break management agents. Pilot with a small group and collect feedback before expanding.

## Common setting categories

Windows Benchmarks usually cover the following areas.

- Account policies, including password and lockout rules.
- User rights assignment.
- Security options.
- Audit policy and advanced audit settings.
- Windows Firewall rules.
- Services and startup behavior.
- File and registry permissions.
- Update configuration.
- Microsoft Defender and application control settings.

The examples in this note are illustrative. Use official Benchmark documents for exact settings.

### Password and lockout policy example

A synthetic policy summary follows.

```text
# Synthetic lab account policy, not official Benchmark text.
MinimumPasswordLength = 14
PasswordComplexity = Enabled
AccountLockoutThreshold = 5
AccountLockoutDuration = 15 minutes
ResetAccountLockoutCounterAfter = 15 minutes
```

Align these values with current organizational policy and identity guidance. A lockout threshold that is too low enables denial of service against user accounts.

### Audit policy example

Enable a small set of high-value audit categories first.

- Audit logon events.
- Audit account management.
- Audit policy change.
- Audit process creation, where practical.

Send events to the central log store from Control 8. Local logs can be cleared by an attacker with administrative rights.

```mermaid
flowchart TD
  A["Record release and role"] --> B["Select Benchmark profile"]
  B --> C["Define policy in a lab GPO"]
  C --> D["Apply to pilot group"]
  D --> E["Test applications"]
  E --> F{"Tests pass?"}
  F -->|"no"| G["Adjust policy or document exception"]
  F -->|"yes"| H["Expand deployment"]
  H --> I["Verify with assessment tool"]
  G --> C
  I --> J["Monitor compliance"]
```

The diagram shows the policy path. A lab GPO is tested before broad deployment.

## Policy delivery

Three common delivery mechanisms exist.

- Group Policy, abbreviated GPO, is the traditional domain method.
- Mobile device management, abbreviated MDM, suits cloud-managed devices.
- Desired State Configuration or scripting can enforce settings where policy does not reach.

Choose one primary mechanism. Mixing mechanisms causes conflicts. A script that changes a setting every hour will fight a GPO that sets it daily.

## PowerShell verification

The following script verifies a few synthetic settings on a lab host.

```powershell
# Verify synthetic Windows hardening settings on a lab host.
$results = @()

$securityPolicy = & secedit /export /cfg "$env:TEMP\sec.cfg" /quiet 2>$null
$cfg = Get-Content "$env:TEMP\sec.cfg" -ErrorAction SilentlyContinue
$minLen = ($cfg | Select-String 'MinimumPasswordLength\s*=\s*(\d+)').Matches.Groups[1].Value
$results += [pscustomobject]@{ rule = 'min_password_length_14'; result = if ([int]$minLen -ge 14) { 'PASS' } else { 'FAIL' } }

$guest = Get-LocalUser -Name 'Guest' -ErrorAction SilentlyContinue
$results += [pscustomobject]@{ rule = 'guest_disabled'; result = if (-not $guest -or -not $guest.Enabled) { 'PASS' } else { 'FAIL' } }

$fw = Get-NetFirewallProfile -ErrorAction SilentlyContinue
$results += [pscustomobject]@{ rule = 'firewall_enabled_all_profiles'; result = if ($fw -and ($fw.Enabled -notcontains $false)) { 'PASS' } else { 'FAIL' } }

$results | Format-Table -AutoSize
```

Purpose. The script reads local state and reports pass or fail for three synthetic rules. Prerequisites. Windows lab host with PowerShell. Dependencies. Built-in cmdlets and `secedit`. Installation. None. Explanation. `secedit` exports security policy to a temporary file. The script extracts the minimum password length. It then checks the Guest account and firewall profiles. Execution. Run in an elevated PowerShell session in the lab. Expected output. A table of rules and results. Error handling. Missing data yields FAIL. Security considerations. The temporary policy file contains security settings. Delete it after use. Limitations. The script checks three rules only. It does not replace CIS-CAT. Validation. Change one lab setting and confirm the result changes. Code status: NOT_TESTED.

## Assessment tooling

CIS-CAT Lite or Pro Assessor can evaluate supported Windows Benchmarks. The tool produces a score and a gap list. Store reports with the product version and the date.

A score should be read with scope. A host excluded from assessment is not compliant by default. List the population and the assessed subset.

## Common mistakes

- Applying a server profile to a workstation.
- Using local edits that central policy later overwrites.
- Enabling audit policy without forwarding logs.
- Locking out administrators with aggressive password rules.
- Ignoring domain-level policy inheritance.

## Limitations

Some settings require a reboot. Others need a domain restart to replicate. Plan maintenance windows. Strict application control may break line-of-business applications and needs a careful exception process.

## Related notes

Read [[27-CIS-Benchmarks-Architecture]], [[28-Level-1-and-Level-2-Recommendations]], [[33-Configuration-Drift-and-Exceptions]], and [[12-Control-04-Account-Management]]. For practice see `CIS-Controls/Labs/Windows-Security-Configuration-Lab.md`.

## Windows hardening operations in detail

### Policy precedence

Windows settings can arrive from several sources. Local policy, domain policy, and MDM may all write the same value. The effective value depends on precedence. A team that reads only the local policy will misreport state.

Use tools that report the effective result. `secedit` exports local security policy. Group Policy results reports show inherited settings. MDM diagnostics show delivered policies.

### Building a pilot group

A pilot group should include representative systems. Include at least one of each role and version. Avoid a pilot made only of lab machines with no business applications.

A pilot lasts long enough to reveal problems. A week is usually too short for settings that affect monthly processes. Two weeks is a reasonable minimum.

### Application compatibility

Strict settings can break applications. Common problems include blocking legacy protocols, restricting file paths, and disabling accounts used by services. Test these areas specifically.

A synthetic compatibility checklist follows.

```text
application: synthetic-reporting-tool
checks:
  - starts_after_policy
  - connects_to_database
  - writes_to_expected_folder
  - scheduled_job_runs
  - logs_are_generated
```

Use real applications and checks for production work.

### Reboot and replication planning

Some settings take effect only after a reboot. Group Policy changes may need replication time. Plan change windows and confirm that the setting applied before closing the change record.

### Evidence storage

Store the export, the verification output, and the change record together. Include the hostname and date. A screenshot of a policy page is supporting evidence, not primary evidence.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Group Policy documentation](https://learn.microsoft.com/en-us/windows/client-management/group-policy-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft secedit documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft. Accessed 2026-11-27.
- [Microsoft Defender for Endpoint documentation](https://learn.microsoft.com/en-us/defender-endpoint/) — Microsoft. Accessed 2026-11-27.
