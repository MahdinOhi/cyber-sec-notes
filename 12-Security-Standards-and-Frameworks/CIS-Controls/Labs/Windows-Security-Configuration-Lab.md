---
title: Windows Security Configuration Lab
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - lab
  - windows
  - group-policy
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/v8-1
---

# Windows Security Configuration Lab

> [!info]+ Key idea
>
> This lab applies a small synthetic hardening baseline to an isolated Windows virtual machine, then verifies the result with read-only checks and a dated report.

## Lab Title

Windows Security Configuration Lab: baseline, apply, verify, and report.

## Objective

By the end of this lab the learner can:

1. Record the Windows release and role of a lab host.
2. Apply three synthetic hardening settings through local policy or script.
3. Verify the settings with PowerShell.
4. Write a gap report with scope and timestamp.
5. Explain why central policy is safer than local edits.

## Difficulty

Intermediate. The learner needs basic PowerShell skills.

## Estimated Duration

90 minutes.

## Required Knowledge

- PowerShell basics such as `Get-ItemProperty` and `Format-Table`.
- The idea of a configuration baseline from [[27-CIS-Benchmarks-Architecture]].
- The link between Control 4 and hardening from [[12-Control-04-Account-Management]].

## Prerequisites

- An isolated Windows virtual machine with a checkpoint taken before the lab.
- An account with local administrator rights inside the lab.
- No production data on the machine.
- Written authorization to change settings on this lab machine.

> [!warning]+ Authorized lab only
>
> Changes in this lab must stay inside the isolated VM. Do not apply them to a work computer or a domain you do not control.

## Environment Setup

1. Start the lab VM and create a folder named `C:\CisLab`.
2. Open an elevated PowerShell session.
3. Record the system identity.

```powershell
New-Item -ItemType Directory -Path C:\CisLab -Force | Out-Null
Get-CimInstance Win32_OperatingSystem |
  Select-Object Caption, Version, BuildNumber |
  Format-List | Out-File C:\CisLab\system-info.txt
Get-Content C:\CisLab\system-info.txt
```

4. Confirm the machine is not joined to a production domain.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| PowerShell | Verification and scripting | Built in |
| `secedit` | Export local security policy | Built in |
| `Get-LocalUser` | Inspect local accounts | Built in |
| `Get-NetFirewallProfile` | Inspect firewall profiles | Built in |
| Local Group Policy Editor | Optional policy view | Windows feature |

## Dataset or Sample Configuration

The baseline uses synthetic values. It is not official Benchmark text.

```text
# synthetic baseline
minimum_password_length|14
guest_account|disabled
firewall_all_profiles|enabled
```

The learner will apply these three settings in the lab and then verify them.

## Step-by-Step Procedure

1. Read the baseline and describe each rule.
2. Capture the current state before changes.
3. Apply the minimum password length through local security policy.
4. Disable the Guest account.
5. Enable the firewall for all profiles.
6. Capture the state after changes.
7. Run the verification script.
8. Write a short report with the before and after states.
9. Document one exception scenario and the compensating control.
10. Revert the VM to the checkpoint.

Step 2 matters because it shows the effect of the change. Without a before state, the learner cannot tell whether the setting changed.

## Commands and Code

Capture the before state.

```powershell
# Capture synthetic before state in the lab.
$before = @()
$min = (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters' -ErrorAction SilentlyContinue).MinimumPasswordLength
$before += "minimum_password_length|$min"
$guest = Get-LocalUser -Name 'Guest' -ErrorAction SilentlyContinue
$before += "guest_account|$(if ($guest -and $guest.Enabled) { 'enabled' } else { 'disabled' })"
$fw = Get-NetFirewallProfile -ErrorAction SilentlyContinue
$before += "firewall_all_profiles|$(if ($fw -and ($fw.Enabled -notcontains $false)) { 'enabled' } else { 'disabled' })"
$before | Out-File C:\CisLab\before.txt -Encoding utf8
$before
```

Apply the settings.

```powershell
# Apply three synthetic hardening settings in the lab.
secedit /export /cfg C:\CisLab\sec.cfg /quiet
(Get-Content C:\CisLab\sec.cfg) -replace 'MinimumPasswordLength\s*=\s*\d+', 'MinimumPasswordLength = 14' |
  Set-Content C:\CisLab\sec-new.cfg
secedit /configure /db C:\CisLab\sec.sdb /cfg C:\CisLab\sec-new.cfg /quiet

Disable-LocalUser -Name 'Guest' -ErrorAction SilentlyContinue
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True

Write-Output 'applied synthetic settings'
```

Verify the settings.

```powershell
# Verify the synthetic baseline on the lab host.
$results = @()

secedit /export /cfg C:\CisLab\sec-check.cfg /quiet
$cfg = Get-Content C:\CisLab\sec-check.cfg -ErrorAction SilentlyContinue
$min = ($cfg | Select-String 'MinimumPasswordLength\s*=\s*(\d+)').Matches.Groups[1].Value
$results += [pscustomobject]@{
  rule = 'minimum_password_length'
  result = if ([int]$min -ge 14) { 'PASS' } else { 'FAIL' }
  observed = $min
}

$guest = Get-LocalUser -Name 'Guest' -ErrorAction SilentlyContinue
$guestState = if ($guest -and $guest.Enabled) { 'enabled' } else { 'disabled' }
$results += [pscustomobject]@{
  rule = 'guest_account'
  result = if ($guestState -eq 'disabled') { 'PASS' } else { 'FAIL' }
  observed = $guestState
}

$fw = Get-NetFirewallProfile -ErrorAction SilentlyContinue
$fwState = if ($fw -and ($fw.Enabled -notcontains $false)) { 'enabled' } else { 'disabled' }
$results += [pscustomobject]@{
  rule = 'firewall_all_profiles'
  result = if ($fwState -eq 'enabled') { 'PASS' } else { 'FAIL' }
  observed = $fwState
}

$results | Format-Table -AutoSize
$results | Export-Csv C:\CisLab\gap-report.csv -NoTypeInformation -Encoding utf8
```

Purpose. The scripts capture, apply, and verify three synthetic settings. Prerequisites. Windows lab VM, elevated PowerShell. Dependencies. Built-in cmdlets and `secedit`. Installation. None. Explanation. `secedit` exports and imports local security policy. `Disable-LocalUser` changes the Guest account. `Set-NetFirewallProfile` enables all profiles. The final script builds a result table and exports CSV. Execution. Run each block in order in an elevated session. Expected output. A before-state list, an `applied` line, and a table of PASS or FAIL rows. Error handling. Missing users or cmdlets produce FAIL results. Security considerations. The exported policy files contain security settings. Keep them in `C:\CisLab`. Limitations. The lab checks three settings. It does not replace a full Benchmark assessment. Validation. Re-enable the Guest account in the lab and confirm the result changes. Code status: NOT_TESTED.

## Expected Results

The before report should show the default state of the VM. The after report should show three PASS rows. A typical result follows.

```text
rule                     result observed
----                     ------ --------
minimum_password_length  PASS   14
guest_account            PASS   disabled
firewall_all_profiles    PASS   enabled
```

Actual values depend on the lab image. If a row shows FAIL, investigate rather than editing the report.

## Technical Explanation

The lab demonstrates a full configuration cycle. A baseline is defined. State is captured before change. A change is applied. State is verified with the same method. Evidence is stored.

Local edits work in a lab but do not scale. In a managed environment, Group Policy or MDM delivers the setting. Central policy survives user changes and reboots. Mixing scripts and policy creates conflicts.

The password setting shows why verification must read the effective value. The registry path used for capture may not reflect local security policy in every version. The `secedit` export is the more reliable source. The script uses it for verification.

This lab supports Control 4. It also supports Control 8 when the report is stored as evidence.

## Verification

1. Confirm `system-info.txt` names the Windows release.
2. Confirm `before.txt` has three lines.
3. Confirm `gap-report.csv` has three rows.
4. Confirm each reported value matches the current system state.
5. Re-run the verification script without changes. Results should match.

## Troubleshooting

- If `secedit` reports an error, check that the paths are writable and the session is elevated.
- If `Disable-LocalUser` is unavailable, the Guest account may be absent. That counts as compliant.
- If firewall profiles are managed by policy, `Set-NetFirewallProfile` may fail. Record the conflict as a finding.
- If the CSV has no rows, check the export path.
- If results differ on re-run, another process may be changing settings. Investigate before continuing.

## Security Considerations

- Use an isolated VM with a checkpoint.
- Do not apply settings to a production domain controller.
- Keep exported policy files access-controlled.
- Do not store real passwords in any lab file.
- Revert the VM after the exercise.

## Cleanup

1. Restore the VM checkpoint taken before the lab.
2. Delete `C:\CisLab` if it remains after restore.
3. Confirm firewall and account settings returned to the original state.
4. Remove any exported policy files from shared locations.

## Review Questions

1. Why capture state before applying changes?
2. Why is central policy preferred over local edits?
3. What does the exported security policy file contain?
4. How does this lab support Control 4 and Control 8?
5. What is an exception, and what fields should it record?
6. Why is a three-setting check not a full Benchmark assessment?

### Extended practice

### Adding a fourth check

After the core lab, check that the built-in administrator account is disabled.

```powershell
# Check the built-in administrator account in the lab.
$admin = Get-LocalUser -Name 'Administrator' -ErrorAction SilentlyContinue
if ($admin -and $admin.Enabled) {
  Write-Output 'GAP builtin_administrator_enabled'
} else {
  Write-Output 'PASS builtin_administrator_disabled'
}
```

Explain why a built-in account is a special risk. Explain why renaming alone is weaker than disabling.

### Adding a report integrity record

```powershell
# Record a hash for the gap report.
$hash = (Get-FileHash -Path C:\CisLab\gap-report.csv -Algorithm SHA256).Hash
[pscustomobject]@{ file = 'gap-report.csv'; sha256 = $hash; date = (Get-Date).ToUniversalTime() } |
  Export-Csv C:\CisLab\evidence-log.csv -NoTypeInformation -Encoding utf8
```

Explain where to store the evidence log. It should not sit beside the report where one change could alter both.

### Discussion prompts

1. Why export security policy before changing it?
2. What is the difference between a local edit and a Group Policy setting?
3. Which of the three settings has the greatest operational risk?
4. How would you verify the settings on 100 hosts?
5. What would you record as a compensating control for a failed rule?

### Connection to the module

This lab applies one part of Control 4. A full Benchmark assessment uses many more settings and a product-specific profile. The method is identical. The learner should be able to explain the four steps: select, apply, verify, report.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft secedit documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft. Accessed 2026-11-27.
- [Microsoft Set-NetFirewallProfile documentation](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallprofile) — Microsoft. Accessed 2026-11-27.
- [Microsoft Disable-LocalUser documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/disable-localuser) — Microsoft. Accessed 2026-11-27.
