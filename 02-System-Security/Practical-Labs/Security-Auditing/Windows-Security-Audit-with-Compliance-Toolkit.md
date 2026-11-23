---
title: Windows Security Audit with Compliance Toolkit
aliases:
  - Security Compliance Toolkit Lab
  - Windows Baseline Audit Lab
tags:
  - system-security
  - security-auditing
  - windows
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Security Audit with Compliance Toolkit

> [!info]+ Key idea
>
> The Microsoft Security Compliance Toolkit (SCT) provides official security baselines and tools for comparing a Windows host against them. In this lab you will back up the local policy, compare it with a Microsoft baseline using Policy Analyzer and LGPO, review the differences, and optionally apply one small setting with a tested rollback.

## Lab Title

Windows Security Audit with the Microsoft Security Compliance Toolkit — comparing a local Windows policy with an official baseline, backing up before change, and verifying the result.

## Objective

By the end of this lab you will be able to:

1. Describe what the Security Compliance Toolkit contains and what a security baseline represents.
2. Download and extract the toolkit and a Windows baseline inside a local VM.
3. Back up local policy with LGPO and export security settings with `secedit` without changing the system.
4. Use Policy Analyzer to compare the local policy with a baseline and interpret differences.
5. Optionally apply one low-risk setting, verify it, and roll back using the backup.

The governance context is in [[CIS-Benchmarks]] and [[Security-Baseline-Validation]]; the audit mindset is in [[Configuration-Compliance]] and [[Windows-Security-Configuration]].

## Difficulty Level

Intermediate. You should be comfortable with Windows administration, Group Policy concepts, and PowerShell.

## Required Knowledge

You should understand:

- That a Group Policy Object (GPO) is a collection of settings applied to computers or users.
- That local policy on a standalone VM can be backed up, compared, and imported.
- What a security baseline is: a documented, recommended set of settings; see [[Security-Configuration-Baselines]].
- That applying a whole baseline to a machine without testing can break services or lock out users.

## Required Tools

- A Windows 11 23H2 or Windows Server 2022 evaluation VM.
- Local administrator rights in that VM.
- Internet access from the VM only to download the toolkit and baseline from official Microsoft pages. No public system is scanned.
- PowerShell 5.1 or 7 and Windows Terminal.
- The Microsoft Security Compliance Toolkit, downloaded from the official Microsoft Download Center page.
- A matching Microsoft security baseline for your Windows version, downloaded from the same official source.
- A VM checkpoint taken before the lab.

## Lab Environment

> [!warning]+ Isolate and back up
>
> Work only in a local evaluation VM you own, on a host-only or internal network. Take a checkpoint before the lab. Use a dummy local administrator such as `labadmin` with `P@ssw0rd-Lab-Only`. Do not run these tools against a production domain or a machine you do not own. Never apply an entire baseline without testing, and always back up local policy before any change.

Assumed environment:

- OS: Windows 11 23H2 (or Windows Server 2022).
- User: `labadmin`, local administrator.
- Working folder: `C:\Users\labadmin\Documents\SCT-Lab`.
- Network: host-only `192.168.56.0/24`; internet only for the official download.

## Network and System Architecture

The toolkit is installed and run locally. Policy Analyzer compares GPO backups and reports differences; LGPO backs up and restores local policy; `secedit` exports security settings to a readable file.

```mermaid
flowchart LR
    A["Official Microsoft download"] --> B["SCT folder<br/>Policy Analyzer + LGPO"]
    C["Microsoft security baseline<br/>GPO backups"] --> B
    B --> D["Policy Analyzer comparison"]
    E["Local policy of the VM"] --> F["LGPO backup + secedit export"]
    F --> D
    D --> G["Difference report"]
    G --> H["Optional: apply one setting"]
    H --> I["Verify with gpresult / secedit"]
    F --> J["Rollback from LGPO backup"]
```

The left side gathers the reference baseline and the tools; the middle compares them with the VM's current policy; the right side shows the change, verification, and rollback paths. Keeping the backup path in the diagram is deliberate: it is the safety net.

## Safety Requirements

- Take a VM checkpoint first; this is the ultimate rollback.
- Back up local policy with LGPO before making any change.
- Download tools only from official Microsoft pages; verify file origins before extracting.
- Change at most one low-risk setting in this lab, and verify it.
- Keep an administrative PowerShell session open while testing policy changes in case access is affected.
- Do not import a full baseline into the VM; that is a separate, carefully planned project.
- Keep reports inside the lab; they reveal the host's configuration.

## Initial System State

Create the working folder and confirm the OS and privileges:

```powershell
# Purpose: create the lab folder and confirm OS and administrator rights.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
New-Item -ItemType Directory -Force -Path $lab | Out-Null
[System.Environment]::OSVersion.VersionString
whoami /groups | Select-String "S-1-5-32-544"
```

The SID `S-1-5-32-544` is the built-in Administrators group. Seeing it confirms elevation.

> [!important]+ Manual download step
>
> Open a browser in the VM and download the Microsoft Security Compliance Toolkit from `https://www.microsoft.com/en-us/download/details.aspx?id=55319`. From the same page, download the security baseline matching your OS (for example, Windows 11 23H2). Save both ZIP files into `C:\Users\labadmin\Documents\SCT-Lab`. The download page is interactive, so this step cannot be reduced to a single reliable command. Do not use third-party mirrors.

Extract the archives:

```powershell
# Purpose: extract the toolkit and baseline archives into the lab folder.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
Expand-Archive -Path "$lab\MicrosoftSecurityComplianceToolkit*.zip" -DestinationPath "$lab\SCT" -Force
Expand-Archive -Path "$lab\Windows11*-SecurityBaseline*.zip" -DestinationPath "$lab\Baseline" -Force
Get-ChildItem -Path "$lab\SCT" -Recurse -File | Select-Object -First 20 Name
```

`Expand-Archive` is the built-in PowerShell unzip cmdlet. `-Force` overwrites existing files on a repeat run. The wildcard in the path matches the exact filename Microsoft uses for your version; adjust it to the file you actually downloaded.

## Step-by-Step Procedure

1. Download and extract the toolkit and baseline.
2. Back up the VM's local policy with LGPO.
3. Export security settings with `secedit`.
4. Open Policy Analyzer, add the baseline GPOs and the local policy backup, and run a comparison.
5. Review differences and choose one low-risk setting.
6. Optionally apply that setting and verify it.
7. Restore from the backup and clean up.

## Commands and Scripts

Back up local policy. LGPO is included in the toolkit; locate `LGPO.exe` inside the extracted folder:

```powershell
# Purpose: back up the current local policy before any comparison or change.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
$lgpo = (Get-ChildItem "$lab\SCT" -Recurse -Filter LGPO.exe | Select-Object -First 1).FullName
& $lgpo /b "$lab\PolicyBackup"
Test-Path "$lab\PolicyBackup"
```

`/b <path>` creates a GPO-format backup of the current local policy. This is a read operation with respect to system settings; it only writes backup files. Verify the backup folder exists before proceeding.

Export the security settings to a readable text file:

```powershell
# Purpose: export local security policy settings for manual review.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
secedit /export /cfg "$lab\local-security.cfg" /quiet
Get-Content "$lab\local-security.cfg" | Select-Object -First 25
```

`secedit /export /cfg` writes security policy (password policy, lockout, audit settings, user rights) to an INF-format text file. `/quiet` suppresses progress output. This is read-only regarding configuration.

Generate a resultant policy report for the VM:

```powershell
# Purpose: produce an HTML report of the policy actually applied to this VM.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
gpresult /h "$lab\gpresult.html" /f
Get-Item "$lab\gpresult.html" | Select-Object Name, Length, LastWriteTime
```

`gpresult /h` writes an HTML report of resultant policy; `/f` overwrites an existing file. Open the HTML in a browser to see which settings are applied and by which GPO.

Use Policy Analyzer: launch the tool from the extracted folder (usually `PolicyAnalyzer.exe`), then in the GUI:

1. Add the baseline GPO backup folders from the `Baseline` directory.
2. Add the local policy backup created with LGPO.
3. Run the comparison to list settings where local values differ from the baseline.

The GUI produces a Results pane with columns for the setting, the baseline value, and the local value. Differences are not automatically problems: a baseline may disable a service your lab needs, or your VM may have a stricter setting. Interpret each in context.

A small PowerShell helper to summarise the exported security settings, saved as `Summarize-Policy.ps1`:

```powershell
# Summarize-Policy.ps1 — read-only summary of an exported security policy file.
param(
    [Parameter(Mandatory = $true)][string] $ConfigPath
)
# Read the exported INF file and select key password and lockout settings.
if (-not (Test-Path $ConfigPath)) { throw "File not found: $ConfigPath" }
$keys = @("MinimumPasswordLength", "PasswordComplexity", "LockoutThreshold", "LockoutDuration")
$lines = Get-Content $ConfigPath
foreach ($key in $keys) {
    $match = $lines | Where-Object { $_ -match "^$key\s*=" }
    if ($match) {
        # Split on '=' to separate the setting name from its value.
        Write-Output ("{0} = {1}" -f $key, ($match -split '=', 2)[1].Trim())
    } else {
        Write-Output "$key = not set in export"
    }
}
```

```powershell
# Purpose: run the read-only policy summariser on the exported file.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
& "$lab\Summarize-Policy.ps1" -ConfigPath "$lab\local-security.cfg"
```

Each loop iteration searches the exported text for a setting name and prints its value. `Where-Object { $_ -match "^$key\s*=" }` matches lines beginning with the key; the `-split '=', 2` separates name from value without touching an equals sign inside the value.

Optional low-risk change. Choose a single setting that cannot lock you out, such as enabling a specific audit subcategory. Reversible example using `auditpol`:

```powershell
# Purpose: enable one audit subcategory as a demonstrable, low-risk change.
# Rollback: auditpol /set /subcategory:"Logon" /success:disable
auditpol /set /subcategory:"Logon" /success:enable
auditpol /get /subcategory:"Logon"
```

`auditpol /set` changes one auditing subcategory; `/get` reads it back. This affects logging only, not access, so it is safe for a lab. Avoid changing password or lockout policy in this exercise because a mistake can deny access to the VM.

## Expected Output

Illustrative LGPO backup check:

```text
# Example output (illustrative)
True
```

Illustrative summariser output:

```text
# Example output (illustrative)
MinimumPasswordLength = 8
PasswordComplexity = 1
LockoutThreshold = 0
LockoutDuration = 30
```

`PasswordComplexity = 1` means enabled; `LockoutThreshold = 0` means no lockout, which a baseline will often flag. Illustrative `auditpol` output:

```text
# Example output (illustrative)
Logon                                   Success  Failure
  Logon                                  Enable   Disable
```

Exact values depend on the VM image and baseline version. Record what you actually see.

## Technical Explanation

A security baseline is a curated set of configuration settings that represents a reasonable security starting point for a product. Microsoft publishes baselines for Windows versions and Office, expressed as GPO backups that can be imported or compared. They are a practical form of the baselines described in [[Secure-System-Baselines]] and a common reference for [[Configuration-Compliance]]. A baseline is guidance, not law: every organisation adjusts it to its own risk and operational needs.

The toolkit's components serve distinct roles. LGPO reads and writes local Group Policy on a standalone machine without a domain, so it can back up and restore the VM's policy. Policy Analyzer compares sets of policy settings and highlights where they differ, which is exactly what an audit needs. `secedit` exports security policy to a text file, and `gpresult` reports the policy actually in effect. Using more than one source avoids a single tool's blind spots; this is the same principle applied in the Linux audit with Lynis in [[Linux-Security-Audit-with-Lynis]].

Working from a backup is essential. Local policy is part of the system's security state; importing a baseline carelessly can remove rights, disable services, or change logon behaviour. The checkpoint plus the LGPO backup gives two independent rollback paths. [[Patch-Rollback]] describes the same discipline for patches.

Limitations deserve attention. A baseline comparison reports differences, not exploits: it cannot tell you whether a differing setting is being abused. Policy Analyzer compares configuration, not running behaviour, and domain-joined machines add layers of policy that this standalone lab does not model. The exercise teaches the audit method, not a complete enterprise compliance programme.

## Verification Procedure

Confirm the backup and reports are usable:

```powershell
# Purpose: verify all artefacts were created and are non-empty.
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
Get-ChildItem "$lab\PolicyBackup" -Recurse -File | Measure-Object | Select-Object Count
Get-Item "$lab\local-security.cfg", "$lab\gpresult.html" | Select-Object Name, Length
```

The backup should contain multiple files (GPO backups include a manifest and settings files). Both reports should have a non-zero length. Verify the optional change with `auditpol /get /subcategory:"Logon"` and confirm it matches what you intended. Confirm the VM remains reachable and you can still sign in; a policy audit that locks you out has failed its primary safety requirement.

Finally, open the HTML report in a browser and locate one setting that differs from the baseline. Record the setting name and both values in your notes as the audit finding.

## Common Errors

- `Expand-Archive` fails with a wildcard path: the downloaded filename does not match the pattern. List the folder with `Get-ChildItem` and use the exact name.
- `LGPO.exe` not found: the toolkit extracts into nested folders; the recursive `Get-ChildItem` in the command should find it. If not, check the extracted directory manually.
- `secedit /export` returns access denied: run the shell as administrator.
- Policy Analyzer shows no differences: you may have added the wrong baseline folder or compared the baseline with itself. Re-check the added sources.
- The VM cannot reach the download page: confirm the network adapter and proxy settings; do not substitute an unofficial mirror.

## Troubleshooting

If `gpresult /h` produces a small or empty report, check that the user has rights to generate it and that the HTML file is not blocked by security policy. If `auditpol` reports "The parameter is incorrect", check the exact subcategory name with `auditpol /list /subcategory:*` and copy it verbatim. When reading a baseline, consult the accompanying documentation in the download for the supported OS version; using a baseline for a different Windows release produces misleading differences.

## Security Observations

Baseline auditing turns a vague question — "is this machine configured securely?" — into a structured comparison. That is the practical value of [[Configuration-Compliance]] and the reason frameworks such as CIS publish equivalent baselines; see [[CIS-Benchmarks]]. The tool output is evidence, but interpretation is human: decide whether each difference is justified, document the decision, and re-audit after changes.

Be mindful of scope. This lab audits one standalone VM. Enterprise compliance also covers domain policy, endpoint agents, patch state, and exception handling, which are outside this exercise. Antivirus and EDR settings in a baseline are only part of endpoint defence; see [[Endpoint-Protection-Architecture]] for the wider picture.

## Cleanup Procedure

```powershell
# Purpose: roll back the optional change and remove all lab artefacts.
auditpol /set /subcategory:"Logon" /success:disable 2>$null
$lab = "$env:USERPROFILE\Documents\SCT-Lab"
if (Test-Path "$lab\PolicyBackup") {
    $lgpo = (Get-ChildItem "$lab\SCT" -Recurse -Filter LGPO.exe | Select-Object -First 1).FullName
    & $lgpo /g "$lab\PolicyBackup" | Out-Null
}
Remove-Item $lab -Recurse -Force
```

If the baseline was accidentally imported at any point, restore the VM to the checkpoint you took before the lab; that is the most reliable rollback. Verify cleanup:

```powershell
# Purpose: confirm the lab folder is gone and auditing change was reversed.
Test-Path "$env:USERPROFILE\Documents\SCT-Lab"
auditpol /get /subcategory:"Logon"
```

The first command should print `False`. The audit subcategory should show `Disable` for success if you applied the illustrative change.

## Questions

1. What is a security baseline and why is it guidance rather than an absolute rule?
2. Explain the roles of LGPO, Policy Analyzer, `secedit`, and `gpresult` in this lab.
3. Why must local policy be backed up before any baseline is imported?
4. Give one reason a difference from the baseline might be acceptable on a particular host.
5. What are two limitations of a configuration-only audit?

## References

- [Microsoft Security Compliance Toolkit download page](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft security documentation: Windows security](https://learn.microsoft.com/en-us/windows/security/) — Microsoft, current. Accessed 2026-11-23.
- [LGPO.exe and Policy Analyzer are documented in the toolkit download](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft, current. Accessed 2026-11-23.
- [auditpol command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft, current. Accessed 2026-11-23.
- [secedit export syntax](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
