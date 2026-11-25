---
title: Attack Surface Reduction
aliases:
  - Windows ASR Rules
tags:
  - operating-system-security
  - windows-security
  - endpoint-security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Attack Surface Reduction

> [!info]+ Key idea
> Attack Surface Reduction rules are targeted Microsoft Defender controls that block specific behaviours commonly used in malware delivery, such as Office launching child processes or scripts running from email attachments.

## 1. Fundamentals

Attack Surface Reduction, shortened to ASR, is a set of rules in Microsoft Defender that block particular actions associated with malware. Instead of trying to identify a malicious file, ASR watches for behaviour that is rarely legitimate.

Examples include blocking Office applications from creating child processes, blocking executables from running in email and webmail folders, blocking JavaScript and VBScript scripts from launching downloaded executables, and blocking processes from injecting code into other processes.

Each rule has a globally unique identifier, shortened to GUID, and three modes: disabled, audit and block. Audit mode records what would have been blocked without preventing the action. Block mode enforces the rule. This staging model lets organizations measure impact before enforcement.

ASR is part of the wider exploit protection and endpoint protection platform. It uses the same management interfaces as Defender, including Group Policy, PowerShell and endpoint management suites. See [[Windows-Defender-Architecture-OS]].

> [!note]+ Behaviour not signature
> A signature asks "is this file known bad". An ASR rule asks "is this action suspicious regardless of the file". This shift makes ASR effective against new malware that uses familiar delivery tricks.

## 2. Technical Internals

ASR rules are enforced by Defender components working with kernel callbacks and user-mode hooks. A rule maps to a specific point in an operation. For example, the rule that blocks Office child processes is triggered when winword.exe or excel.exe attempts to create a process. The Defender user-mode service evaluates context such as the parent process, the child path and the source of the document.

The rule set covers several categories. Office rules target document-based delivery. Script rules target JavaScript, VBScript and PowerShell misuse. Credential rules include the rule that blocks processes other than LSASS from accessing LSASS memory. This overlaps with [[LSASS]] protection and is one of the most valuable rules.

Execution rules block files from launching when they originate in suspicious locations such as temporary internet folders or email attachment directories. Advanced rules cover code injection, persistence through WMI and hijacked shopping carts in browsers.

Because rules operate on behaviour, false positives are possible. A legitimate application may launch a helper process from Office, or an administrative script may access LSASS. Audit mode exists to measure this before enforcement.

ASR events appear in the Microsoft-Windows-Windows Defender operational log and in Microsoft Defender for Endpoint reporting. Each event records the rule identifier, the process involved and the blocked resource.

```mermaid
flowchart TD
    A["Application attempts action"] --> B["Defender sensor observes behaviour"]
    B --> C{"Action matches ASR rule"}
    C --> D["No action"]
    C --> E{"Rule mode"}
    E --> F["Audit records hypothetical block"]
    E --> G["Block prevents action"]
    E --> H["Disabled ignores rule"]
    F --> I["Event written to operational log"]
    G --> I
```

The mode decision is central. A well-managed deployment starts in audit, reviews events, then moves to block.

## 3. Security Analysis

ASR is effective because many attacks reuse the same delivery patterns. Malicious Office documents that spawn PowerShell, scripts downloaded from email that launch executables, and credential dumpers that open LSASS all match rules. Blocking the behaviour stops the attack even when the payload is new.

The main risk is operational impact. Enabling every rule in block mode without testing can break line-of-business applications. Audit mode and staged deployment reduce this risk. Document every exception and keep it narrow.

A second risk is that ASR is not a complete defence. It does not stop an attacker who already has a foothold and uses only built-in administrative tools in expected ways. It also does not replace patching or identity controls. It is one layer in a stack.

A third risk is configuration tampering. An attacker with administrative privilege can change ASR settings. Tamper protection and central management reduce this. Monitor changes to the rule configuration.

> [!warning]+ Audit first
> Moving directly to block mode can stop legitimate workflows. Run audit mode, collect events, resolve conflicts, then enforce in phases.

## 4. Practical Implementation

These commands inspect ASR configuration. They are read-only.

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

Get-MpPreference reads Defender preferences. The property AttackSurfaceReductionRules_Ids contains rule GUIDs. Select-Object with ExpandProperty prints them as a list. This shows which rules are configured. Read only.

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Actions
```

This property holds the action for each configured rule. Values commonly map to disabled, audit and block. Compare the order with the identifiers from the previous command. Read only.

```powershell
Get-MpComputerStatus | Select-Object ASRRuleActive, IsTamperProtected
```

Get-MpComputerStatus reads Defender status. Select-Object prints whether ASR rules are active and whether tamper protection is enabled. Some properties vary by version, so verify names with Get-Member if needed.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Windows Defender/Operational' |
    Where-Object { $_.Message -match 'Attack Surface Reduction' } |
    Select-Object -First 10 TimeCreated, Id, Message
```

Get-WinEvent reads the Defender operational log. Where-Object filters messages mentioning Attack Surface Reduction. Select-Object limits output. This reveals audit and block events. It is read-only.

```powershell
Get-Command Set-MpPreference -Syntax
```

Get-Command prints syntax for Set-MpPreference, which is the cmdlet used to configure rules. Learn the parameters before using it in a lab. Do not change production settings here.

```powershell
Get-MpPreference | Get-Member -MemberType NoteProperty | Select-Object -First 15 Name
```

The pipeline lists preference properties. Get-Member with MemberType selects properties and Select-Object prints names. This helps discover the exact property names on the installed version.

> [!important]+ Lab boundary
> Configuring ASR rules changes behaviour. Use a disposable virtual machine. Begin with audit mode for one rule, observe the log, and restore the snapshot afterwards.

## 5. Advanced Topics

Rule identifiers are stable GUIDs. Microsoft publishes the list with descriptions and recommended modes. Scripts that configure ASR should reference these identifiers from documentation rather than hard-coded assumptions, because new rules are added over time.

ASR interacts with SmartScreen and reputation. A file that has low reputation may be blocked earlier in the chain. ASR handles behaviour that reaches execution. Together they cover both delivery and action.

Researchers evaluate bypass techniques. An attacker may use a benign parent process that is not covered by an Office rule, or move execution into a signed binary that performs the action indirectly. Defenders respond with additional rules and with behavioural detection in EDR products.

For detection engineering, ASR audit events are useful even before enforcement. A spike in audit events for a particular rule can reveal an active campaign. Correlate the blocked process with its parent and with network events. [[Windows-Security-Monitoring]] covers correlation.

## 6. Rule Deployment Worked Example

An organisation wants to reduce document-based malware without breaking legitimate workflows. It starts by enabling one rule in audit mode: the rule that blocks Office applications from creating child processes. For one week it collects events from the Defender operational log. Most events involve a legitimate reporting tool that launches a helper from Excel. The team adds a narrow exclusion for that specific process path and parent.

Next it enables the rule that blocks executables from running in email attachment directories. Audit events show no legitimate use, so the rule moves to block mode. The team then tests a benign sample in a lab that mimics a malicious document and confirms the block occurs.

The LSASS access rule is enabled next. In audit mode it records any process requesting read access to LSASS. The security team compares the list with approved monitoring agents and adds only those to the exclusion list. Moving this rule to block mode stops common credential dumping tools that rely on a process handle.

Finally the team reviews the full rule list and enables remaining rules in audit mode. Each rule that produces no false positives in a month is promoted to block. Rules that produce noise are tuned with exclusions that name exact paths rather than whole directories.

This phased approach matters because a rule that blocks a legitimate action will be disabled entirely if it causes an outage. A narrow exclusion preserves most of the protection. A broad exclusion is worse than no rule because it creates a false sense of safety.

## 7. Troubleshooting Rules

When a rule blocks a legitimate action, read the event carefully. The rule identifier, process path and target resource are recorded. Identify the exact field that needs an exception rather than disabling the rule.

When a rule does not appear to fire, confirm three things. The rule must be configured, its mode must be audit or block, and the platform must support it. Some rules require specific Windows versions. Use Get-MpPreference to check identifiers and actions, and compare the lists by index.

> [!warning]+ Audit is not enforcement
> A rule in audit mode records but does not stop the action. Verify the action value before assuming protection is active.

## Summary

Attack Surface Reduction rules block specific behaviours linked to malware delivery and credential theft. Rules operate in disabled, audit or block mode. Audit first, then enforce in phases, and maintain narrow exceptions. ASR is a behavioural layer that complements signatures and exploit protections.

## Cross-Links

- [[Windows-Defender-Architecture-OS]] hosts the rules.
- [[Exploit-Protection]] covers process-level mitigations.
- [[LSASS]] is protected by the LSASS access rule.
- [[Windows-Security-Monitoring]] correlates ASR events.

## References

- [Attack surface reduction rules](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/attack-surface-reduction-rules-reference) — Microsoft. 2026. Accessed 2026-11-25.
- [Enable ASR rules](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/enable-attack-surface-reduction) — Microsoft. 2026. Accessed 2026-11-25.
- [Set-MpPreference cmdlet](https://learn.microsoft.com/en-us/powershell/module/defender/set-mppreference) — Microsoft. 2026. Accessed 2026-11-25.
- [Microsoft Defender operational events](https://learn.microsoft.com/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-antivirus-event-ids) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
