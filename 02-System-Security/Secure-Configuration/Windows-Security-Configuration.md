---
title: Windows Security Configuration
aliases:
  - Windows Host Security Configuration
  - Windows Local Security Policy
tags:
  - system-security
  - secure-configuration
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Security Configuration

> [!info]+ Key idea
>
> Windows stores most host security settings as policy objects and registry values rather than plain text files. This note explains Local Security Policy, Security Options, Group Policy Objects, and registry-based policy, with before-and-after examples and the PowerShell commands that verify the effective result.

## Version assumptions

This note assumes Windows Server 2022 (build 20348) or Windows 11 23H2, with PowerShell 7.4 and the Group Policy Management Console available. Settings and cmdlet parameters differ across builds and editions. Confirm before copying anything:

```powershell
Get-ComputerInfo -Property OsName, OsVersion, OsBuildNumber
$PSVersionTable.PSVersion
```

> [!warning]+ Options differ by version and edition
>
> Some Security Options exist only in certain builds, and some settings are controlled by domain Group Policy rather than local policy on a domain-joined machine. Always confirm the effective value on the target host, and check whether a domain GPO overrides your local change.

## The Windows configuration stores

| Store | Scope | Tool |
|---|---|---|
| Local Security Policy | Single machine | `secpol.msc`, `secedit` |
| Group Policy Objects (GPO) | Site, domain, or OU | Group Policy Management Console, `gpupdate` |
| Registry | Underlying store for most settings | Registry Editor, PowerShell |
| Advanced Audit Policy | Detailed audit categories | `auditpol`, GPO |
| Defender Firewall | Network rules and profiles | Console, `NetFirewall` cmdlets |

The relationship between these stores matters. A GPO writes registry values and security settings on managed machines; Local Security Policy edits the same underlying locations for a standalone machine. On a domain member, a domain GPO normally wins over a local setting.

```mermaid
flowchart TD
    G["Group Policy Object from domain"] --> L["Local configuration store"]
    LP["Local Security Policy (secpol.msc)"] --> L
    L --> R["Registry values and security database"]
    R --> S["Services and subsystems read effective values"]
    A["Advanced Audit Policy (auditpol)"] --> R
    F["Defender Firewall profiles"] --> S
    S --> P["Effective host posture"]
```

The diagram's point is convergence: multiple inputs write a common store, and services read the effective result. This is why verification must read the effective value rather than the place you edited.

## 1. Local Security Policy

Local Security Policy (`secpol.msc`) is the console for a standalone machine's security settings. Its main areas are Account Policies (password and lockout), Local Policies (audit, user rights assignment, security options), and a few product-specific nodes.

> [!note+] Domain-joined machines
>
> On a domain member, Account Policies and many Security Options are normally set by domain GPO and the local settings are ignored. Use `gpresult /h report.html` to see which GPO won. Changing the local policy on a managed machine is usually wasted effort.

INSECURE example, weak password and audit settings:

```text
# Conceptually, in Local Security Policy:
Minimum password length = 0
Password must meet complexity requirements = Disabled
Audit logon events = No auditing
```

SECURE replacement:

```text
Minimum password length = 14
Password must meet complexity requirements = Enabled
Audit logon events = Success, Failure
Audit account management = Success, Failure
```

What changed and why:

- A 14-character minimum and complexity raise the cost of guessing. Current NIST guidance emphasises length over composition rules; [[Password-Policies]] explains the nuance and why many baselines still require both.
- Auditing logon events and account management records both successful and failed activity, which is needed for detection and investigation.

Apply through `secpol.msc`, or export and import with `secedit`. The command-line export gives you a checkable template:

```powershell
# Export current security settings to an INF template
secedit /export /cfg C:\lab\secpol-export.inf /areas SECURITYPOLICY
```

Required privileges: local administrator or higher. Expected result: an INF file containing the current values. Common error: `secedit` requires an elevated prompt; without it, access is denied.

## 2. Security Options

Security Options is a subnode of Local Policies containing dozens of named settings. Important ones include the following.

- "Accounts: Rename administrator account" changes the built-in administrator name, raising the cost of targeted attacks.
- "Accounts: Guest account status" should be Disabled.
- "Interactive logon: Machine inactivity limit" locks the console after a period of inactivity, for example 900 seconds.
- "Network security: LAN Manager authentication level" controls which challenge-response protocols are accepted. The secure value is "Send NTLMv2 response only; refuse LM & NTLM", which corresponds to registry value 5.
- "Microsoft network server: Digitally sign communications (always)" should be Enabled to prevent SMB relay and man-in-the-middle attacks.

INSECURE example, permitting obsolete LAN Manager responses:

```text
Network security: LAN Manager authentication level = Send LM & NTLM responses
Microsoft network server: Digitally sign communications (always) = Disabled
```

SECURE replacement:

```text
Network security: LAN Manager authentication level = Send NTLMv2 response only; refuse LM & NTLM
Microsoft network server: Digitally sign communications (always) = Enabled
```

What changed and why:

- LM and NTLMv1 responses are weak and can be captured and cracked or relayed. Requiring NTLMv2 with refusal of LM and NTLM removes the weak protocols.
- Requiring SMB signing prevents an attacker from modifying SMB traffic in transit and blocks common relay techniques.

Verify the LAN Manager level with PowerShell, which reads the underlying registry value:

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LmCompatibilityLevel
# Expected secure value: 5
```

Common error: setting a high LAN Manager compatibility level before verifying that all clients and servers support NTLMv2; legacy systems may stop authenticating. Test in a lab first. [[Authentication-Configuration]] covers the authentication packages in more depth.

## 3. Group Policy Objects

A Group Policy Object is a collection of settings applied to computers and users in Active Directory. GPOs are linked to sites, domains, or organisational units (OUs) and processed in a defined order, remembered by the acronym LSDOU: local, site, domain, OU. Later settings can override earlier ones.

GPOs are the scalable way to enforce baselines across many machines. The workflow is:

1. Create a GPO in the Group Policy Management Console.
2. Edit the Computer Configuration or User Configuration nodes.
3. Link it to the appropriate OU.
4. Set security filtering or WMI filtering if needed.
5. Run `gpupdate /force` on a client or wait for the background refresh.
6. Verify with `gpresult /h` and the settings' effective-value commands.

```powershell
# Force policy refresh and produce a result report
gpupdate /force
gpresult /h C:\lab\gp-report.html
```

Expected result: an HTML report listing applied GPOs and any rejected settings. Common error: a GPO that does not apply because of security filtering, inheritance blocking, or a conflicting later GPO.

> [!tip+] Prefer GPO over local editing at scale
>
> A setting made through GPO is reapplied at every refresh, so manual tampering is corrected automatically. The same setting made locally on 200 machines must be deployed 200 times and drifts immediately. [[Automated-Configuration-Management]] and [[Configuration-Compliance]] build on this idea.

## 4. Registry policy

The registry is a hierarchical database of settings. Many security options are registry values under `HKEY_LOCAL_MACHINE` (HKLM). Registry policy means managing those values deliberately, with security and auditing.

INSECURE example, User Account Control prompts disabled and Autoplay enabled:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    EnableLUA = 0
    ConsentPromptBehaviorAdmin = 0
```

SECURE replacement:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
    EnableLUA = 1
    ConsentPromptBehaviorAdmin = 5
    PromptOnSecureDesktop = 1
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\Explorer
    NoDriveTypeAutoRun = 255
```

What changed and why:

- `EnableLUA = 1` turns User Account Control on, so administrative actions require consent and malware cannot silently gain full rights.
- `ConsentPromptBehaviorAdmin = 5` prompts for consent for non-Windows binaries; `PromptOnSecureDesktop = 1` shows the prompt on a secure desktop that other processes cannot interact with.
- `NoDriveTypeAutoRun = 255` disables Autoplay on all drive types, a common malware spread vector on removable media.

Apply with PowerShell:

```powershell
$base = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System'
Set-ItemProperty -Path $base -Name EnableLUA -Value 1 -Type DWord
Set-ItemProperty -Path $base -Name ConsentPromptBehaviorAdmin -Value 5 -Type DWord
Set-ItemProperty -Path $base -Name PromptOnSecureDesktop -Value 1 -Type DWord
Get-ItemProperty -Path $base | Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

Required privileges: administrator, and a reboot is required for `EnableLUA` changes to take full effect. Expected result: the three values read back as 1, 5, and 1. Common error: editing the 32-bit registry view on a 64-bit host; use the `Wow6432Node` path only when the setting is genuinely 32-bit. [[Registry-Security]] covers the registry structure, ACLs, and auditing in full.

## 5. Services and audit

Service configuration and audit policy are also part of host configuration. Use `Get-Service` and `Get-CimInstance Win32_Service` to inventory services, and `auditpol /get /category:*` to see effective audit categories. Both are expanded in [[Service-Configuration]] and [[Configuration-Auditing]].

## Verification checklist

```powershell
whoami /groups | Select-String 'S-1-16'        # current integrity level
secedit /export /cfg C:\lab\check.inf /areas SECURITYPOLICY
gpresult /r                                     # applied GPOs
auditpol /get /category:"Logon/Logoff"
Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name LmCompatibilityLevel
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

## Summary

Windows security configuration converges on a common store. Local Security Policy edits standalone settings, GPOs enforce them at scale with automatic reapplication, and the registry is the underlying store for most values. Security Options such as LAN Manager compatibility and SMB signing close specific protocol weaknesses. Verification always reads the effective value, because domain GPOs can override local changes.

## References

- [Microsoft Learn — Local Security Policy](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-and-platform-security/local-security-policy) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Group Policy Objects](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Security Policy Settings (Security Options)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-and-platform-security/security-options) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — secedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Security Compliance Toolkit and Baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/ai-and-machine-learning/security-compliance-toolkit) — Microsoft, current. Accessed 2026-11-23.
