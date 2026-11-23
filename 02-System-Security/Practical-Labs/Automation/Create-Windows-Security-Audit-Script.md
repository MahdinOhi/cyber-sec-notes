---
title: Create Windows Security Audit Script
aliases:
  - PowerShell Security Audit Script Lab
  - Windows Audit Automation Lab
tags:
  - system-security
  - automation
  - powershell
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Create Windows Security Audit Script

> [!info]+ Key idea
>
> A PowerShell audit script can turn Windows security settings into a consistent, repeatable report. In this lab you will write a read-only script that checks accounts, password policy, firewall, Defender, auditing, and remote access, prints PASS/WARN/FAIL for each, and includes a self-test and cleanup.

## Lab Title

Create Windows Security Audit Script — writing a read-only PowerShell security audit with explained checks, a dummy-data self-test, and an exit code for automation.

## Objective

By the end of this lab you will be able to:

1. Design a read-only audit script with clear per-check output and an aggregate result.
2. Use PowerShell cmdlets to query local accounts, password policy, firewall profiles, Defender status, and remote access settings.
3. Explain the purpose, flags, privileges, and expected output of each important line.
4. Verify a parsing function with dummy data and confirm the exit-code behaviour.
5. Clean up all artifacts and describe how to extend the script safely.

The automation ideas are in [[System-Hardening-Automation]] and [[Automate-Security-Checks]]; the settings checked come from [[Windows-Security-Configuration]] and [[CIS-Benchmarks]].

## Difficulty Level

Intermediate. You should know basic PowerShell variables, functions, and pipelines.

## Required Knowledge

You should understand:

- That PowerShell cmdlets return objects with properties, so scripts can test properties directly.
- What a local security policy setting is and that elevation is needed to read some of them.
- What Windows Defender Firewall profiles are (Domain, Private, Public).
- What exit codes mean in scripting and automation.

## Required Tools

- A Windows 11 23H2 or Windows Server 2022 evaluation VM.
- PowerShell 5.1 (built in) or PowerShell 7.
- Local administrator rights for full coverage.
- A host-only network adapter and a VM checkpoint taken before the lab.
- A text editor such as Visual Studio Code.

No third-party software is needed; all cmdlets ship with Windows.

## Lab Environment

> [!warning]+ Isolate the lab
>
> Work only in a local evaluation VM you own, on a host-only or internal network. Take a checkpoint first. Use a dummy local administrator such as `labadmin` with `P@ssw0rd-Lab-Only`. The script is read-only, but keep it in the lab and do not publish its output, which describes your host's configuration.

Assumed environment:

- OS: Windows 11 23H2 (commands also work on Windows Server 2022 with minor output differences).
- User: `labadmin`, local administrator.
- Working folder: `C:\Users\labadmin\Documents\AuditScriptLab`.
- Network: `192.168.56.0/24` host-only (illustrative).

## Network and System Architecture

The script is a local reader. It queries Windows management interfaces and prints results; a log file can be saved in the user's Documents folder for comparison over time.

```mermaid
flowchart LR
    A["audit.ps1"] --> B["Local accounts<br/>Get-LocalUser, Get-LocalGroupMember"]
    A --> C["Policy<br/>net accounts, secedit export"]
    A --> D["Defender Firewall + Defender AV"]
    A --> E["Remote access, auditing, time"]
    B --> F["PASS / WARN / FAIL per check"]
    C --> F
    D --> F
    E --> F
    F --> G["Summary + exit code"]
    G --> H["Optional log in Documents"]
```

The left node is the script, the middle nodes are check groups, and the right side is the output contract. Nothing in the diagram writes to system configuration.

## Safety Requirements

- Keep the script read-only: use `Get-*`, `net accounts` (query form), `secedit /export`, and status cmdlets only.
- Use elevation only where needed and close the elevated shell afterwards.
- Do not change firewall, Defender, or remote-access settings during this lab.
- Treat output as sensitive configuration data; keep it in the lab.
- Take a checkpoint before starting and clean up artifacts afterwards.

## Initial System State

Create the working folder and confirm privileges:

```powershell
# Purpose: create the lab folder and confirm administrator rights.
$lab = "$env:USERPROFILE\Documents\AuditScriptLab"
New-Item -ItemType Directory -Force -Path $lab | Out-Null
whoami /groups | Select-String "S-1-5-32-544"
$PSVersionTable.PSVersion
```

Seeing SID `S-1-5-32-544` (the Administrators group) confirms elevation. Note the PowerShell version for output notes.

## Step-by-Step Procedure

1. Write the audit script with a result helper and eight checks.
2. Run it in an elevated shell and save a log.
3. Investigate one WARN or FAIL.
4. Verify a parsing function with dummy data.
5. Confirm the exit-code behaviour.
6. Clean up.

## Commands and Scripts

Save the complete script as `C:\Users\labadmin\Documents\AuditScriptLab\audit.ps1`:

```powershell
# audit.ps1 — read-only Windows security audit for an authorized lab VM.
# Purpose: gather facts and report PASS/WARN/FAIL. Changes no system setting.

# Line 1: counters for the summary.
$script:Pass = 0; $script:Warn = 0; $script:Fail = 0

# Line 2: result helper. Writes a labelled line and increments a counter.
function Report-Check {
    param(
        [ValidateSet("PASS", "WARN", "FAIL")][string] $Status,
        [string] $Message
    )
    "{0,-6} {1}" -f $Status, $Message
    switch ($Status) {
        "PASS" { $script:Pass++ }
        "WARN" { $script:Warn++ }
        "FAIL" { $script:Fail++ }
    }
}

# Line 3: check 1 - the built-in Guest account must be disabled.
$guest = Get-LocalUser -Name "Guest" -ErrorAction SilentlyContinue
if ($null -eq $guest) {
    Report-Check "PASS" "Guest account absent"
} elseif ($guest.Enabled -eq $false) {
    Report-Check "PASS" "Guest account disabled"
} else {
    Report-Check "FAIL" "Guest account is enabled"
}

# Line 4: check 2 - only expected accounts in the Administrators group.
# $env:USERNAME is the current lab user; a small allowlist keeps the check simple.
$admins = Get-LocalGroupMember -Group "Administrators" -ErrorAction SilentlyContinue |
          Select-Object -ExpandProperty Name
$unexpected = $admins | Where-Object { $_ -notmatch "(labadmin|Administrator)$" }
if ($unexpected) {
    Report-Check "WARN" "Unexpected administrators: $($unexpected -join ', ')"
} else {
    Report-Check "PASS" "Administrators group contains only expected accounts"
}

# Line 5: check 3 - password length from the local security policy.
# `net accounts` is a read-only query; Select-String extracts the value.
$accountPolicy = net accounts 2>$null | Select-String "Minimum password length"
if ($accountPolicy -match "(\d+)") {
    $minLen = [int]$Matches[1]
    if ($minLen -ge 12) { Report-Check "PASS" "Minimum password length is $minLen" }
    else { Report-Check "WARN" "Minimum password length is only $minLen" }
} else {
    Report-Check "WARN" "Password policy could not be read (try elevation)"
}

# Line 6: check 4 - all three firewall profiles should be enabled.
$profiles = Get-NetFirewallProfile -ErrorAction SilentlyContinue
foreach ($p in $profiles) {
    if ($p.Enabled) {
        Report-Check "PASS" "Firewall profile $($p.Name) enabled"
    } else {
        Report-Check "WARN" "Firewall profile $($p.Name) disabled"
    }
}

# Line 7: check 5 - Microsoft Defender real-time protection.
$mp = Get-MpComputerStatus -ErrorAction SilentlyContinue
if ($null -eq $mp) {
    Report-Check "WARN" "Defender status unavailable on this edition"
} elseif ($mp.RealTimeProtectionEnabled) {
    Report-Check "PASS" "Defender real-time protection enabled"
} else {
    Report-Check "WARN" "Defender real-time protection disabled"
}

# Line 8: check 6 - Remote Desktop should be disabled in this lab.
$rdp = (Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" `
        -Name fDenyTSConnections -ErrorAction SilentlyContinue).fDenyTSConnections
if ($rdp -eq 1) {
    Report-Check "PASS" "Remote Desktop connections denied"
} else {
    Report-Check "WARN" "Remote Desktop not explicitly denied; verify requirement"
}

# Line 9: check 7 - security auditing should record logons.
$audit = auditpol /get /subcategory:"Logon" 2>$null | Select-String "Success"
if ($audit) {
    Report-Check "PASS" "Logon success auditing configured"
} else {
    Report-Check "WARN" "Logon success auditing not confirmed"
}

# Line 10: check 8 - time synchronisation for reliable timestamps in logs.
$time = Get-Date
$sync = w32tm /query /status 2>$null | Select-String "Source"
if ($sync) {
    Report-Check "PASS" "Time source configured ($time)"
} else {
    Report-Check "WARN" "No time source reported"
}

# Line 11: summary and exit code. A FAIL makes the whole audit fail.
"--- Summary: PASS=$script:Pass WARN=$script:Warn FAIL=$script:Fail ---"
if ($script:Fail -gt 0) { exit 1 } else { exit 0 }
```

Explanation of the important lines:

- `$script:Pass` uses the script scope so the helper function can update the same counters. Without the scope prefix, changes inside the function would be local.
- `Report-Check` uses `[ValidateSet(...)]` so a typo in a status value fails immediately rather than silently miscounting.
- `Get-LocalUser` and `Get-LocalGroupMember` read local account data. Privileged group membership is checked against a small allowlist of lab names.
- `net accounts` is used in its query form only; it prints password and lockout policy. `Select-String "(\d+)"` captures the first number with a regular expression, stored in `$Matches[1]`.
- `Get-NetFirewallProfile` returns one object per profile; the loop checks each. All three should be enabled on a hardened host.
- `Get-MpComputerStatus` can be unavailable on some editions or without elevation, hence the fallback WARN.
- The registry read uses `Get-ItemProperty` with `fDenyTSConnections`; value `1` means Remote Desktop is denied.
- The final `if` sets the exit code, which automation can read.

Run it elevated and save a log:

```powershell
# Purpose: set a session-only execution policy, then run the read-only audit.
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
& "$env:USERPROFILE\Documents\AuditScriptLab\audit.ps1" |
    Tee-Object -FilePath "$env:USERPROFILE\Documents\AuditScriptLab\audit-results.txt"
"audit exit=$LASTEXITCODE"
```

`Set-ExecutionPolicy -Scope Process` affects only this shell. `Tee-Object` writes to the screen and a file at once. `$LASTEXITCODE` holds the script's exit status.

## Expected Output

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
PASS   Guest account disabled
PASS   Administrators group contains only expected accounts
WARN   Minimum password length is only 8
PASS   Firewall profile Domain enabled
PASS   Firewall profile Private enabled
PASS   Firewall profile Public enabled
PASS   Defender real-time protection enabled
WARN   Remote Desktop not explicitly denied; verify requirement
PASS   Logon success auditing configured
PASS   Time source configured (11/23/2026 09:15:00)
--- Summary: PASS=7 WARN=3 FAIL=0 ---
audit exit=0
```

Warnings on a fresh VM are normal; they identify items to investigate, not necessarily faults.

## Technical Explanation

A PowerShell audit script is valuable because it turns many manual checks into one consistent operation. Consistency matters for the same reason it does in the Linux version of this lab: manual checks drift, while a script always asks the same question in the same way. The output becomes evidence that can be compared over time to detect drift, which is the subject of [[Security-Baseline-Validation]].

The checks reflect common baseline guidance. Disabling Guest and limiting administrators reduce the number of usable accounts. Password length and lockout settings resist guessing. Firewall profiles control network exposure. Defender real-time protection is a core endpoint control discussed in [[Microsoft-Defender-Antivirus]]. Remote Desktop, auditing, and time synchronisation cover remote attack surface, detection, and the reliability of log timestamps; the log side is developed in [[Windows-Event-Logs]].

The script is read-only by design. It uses query cmdlets and a `secedit`-style export mindset but never calls a setter. That separation of measurement from change is a safety property: you can run the audit repeatedly without risking the host. When remediation is needed it should be a distinct, reviewed action with a rollback, as described in [[Patch-Rollback]].

Limitations are real. Text output from `net accounts` and `auditpol` is locale-dependent, so parsing by regular expression can break on a non-English system; a more robust approach uses the corresponding PowerShell APIs or exported policy files. The allowlist of administrator names is intentionally simple for teaching and would need to reflect your real directory groups in practice. And a PASS means "the configured value looks right", not "the control is effective against an attacker".

## Verification Procedure

Verify the parsing helper with dummy data, independent of the host:

```powershell
# Purpose: self-test the Report-Check counter logic with invented results.
$script:Pass = 0; $script:Warn = 0; $script:Fail = 0
function Report-Check {
    param([ValidateSet("PASS","WARN","FAIL")][string]$Status,[string]$Message)
    "{0,-6} {1}" -f $Status, $Message
    switch ($Status) {
        "PASS" { $script:Pass++ }
        "WARN" { $script:Warn++ }
        "FAIL" { $script:Fail++ }
    }
}
Report-Check "PASS" "dummy one"
Report-Check "WARN" "dummy two"
Report-Check "FAIL" "dummy three"
"counters: $script:Pass/$script:Warn/$script:Fail"
```

Expected: `counters: 1/1/1`. This proves the counter logic works without touching the VM's configuration.

Verify the exit-code contract:

```powershell
# Purpose: confirm a clean audit exits zero.
& "$env:USERPROFILE\Documents\AuditScriptLab\audit.ps1" > $null
"exit=$LASTEXITCODE"
```

A run with no FAIL lines should exit 0. To test the failure path safely, copy the script to a test file and change the Guest check to report FAIL unconditionally; run the copy and confirm it exits 1. Delete the copy immediately. Finally, open `audit-results.txt` and confirm it contains the same lines you saw on screen.

## Common Errors

- "cannot be loaded because running scripts is disabled": rerun the `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` line in the same shell.
- All checks return WARN: the shell is not elevated. Reopen PowerShell as administrator.
- `Get-MpComputerStatus` returns nothing: normal on some Windows editions or without elevation; the script handles it with a WARN.
- Password length shows a warning even though complexity is configured: the script checks length only; this is expected and illustrates why a single metric is incomplete.
- Locale-related parse failure: if `net accounts` output is not English, the regex may not match. Use the PowerShell policy APIs instead of text parsing in that case.

## Troubleshooting

Execute one check at a time at the prompt. For example, run `Get-LocalGroupMember -Group "Administrators"` alone and inspect the `Name` property to see why the allowlist did not match. Use `$ErrorActionPreference = "Continue"` while debugging so errors are visible; the script uses `SilentlyContinue` on optional queries to keep output clean. If a command needs a module that is not loaded, import it explicitly with `Import-Module` before the query.

## Security Observations

Automated auditing is the practical expression of continuous monitoring on a host. It makes drift visible: a setting that was correct last week and is wrong today will show up as a changed result, which is the essence of [[Configuration-Drift]] detection. Over time, a library of such scripts becomes a lightweight compliance programme, as discussed in [[Configuration-Compliance]].

Protect the script itself. If an attacker can edit it, they can make every check report PASS, so store scripts in a protected location and review changes. This is the same supply-chain concern raised in [[Supply-Chain-Security]]. Also remember that a PASS result is evidence about configuration, not about behaviour: a disabled Guest account is good, but it does not prove there is no other weakness.

## Cleanup Procedure

```powershell
# Purpose: remove the audit script and all generated logs from the VM.
$lab = "$env:USERPROFILE\Documents\AuditScriptLab"
Remove-Item "$lab\audit.ps1", "$lab\audit-results.txt" -Force -ErrorAction SilentlyContinue
Remove-Item $lab -Recurse -Force -ErrorAction SilentlyContinue
```

Confirm cleanup:

```powershell
# Purpose: verify the lab folder is gone.
Test-Path "$env:USERPROFILE\Documents\AuditScriptLab"
```

Expected: `False`. No system configuration was changed, so no rollback is needed. If you took a checkpoint and want the exact original state, revert to it. Close any elevated shell you opened.

## Questions

1. Why does the helper function use `$script:Pass` instead of a plain `$Pass` variable?
2. Explain what `[ValidateSet("PASS","WARN","FAIL")]` adds to the script.
3. Why is `net accounts` used only in query form, and what would be risky about a modifying form?
4. Give one reason a text-parsing check might fail on a non-English Windows installation.
5. Why must the audit script itself be protected from unauthorised changes?

## References

- [Get-LocalUser](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) — Microsoft, Defender documentation, current. Accessed 2026-11-23.
- [about_Execution_Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) — Microsoft, PowerShell documentation, current. Accessed 2026-11-23.
- [net accounts](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-accounts) — Microsoft, Windows Commands documentation, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
