---
title: UAC
aliases:
  - UAC
  - User Account Control
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UAC

> [!info]+ Key idea
>
> User Account Control gives an administrator two access tokens: a standard token for ordinary work and a full administrator token used only after consent. This makes everyday activity run with reduced rights and turns elevation into a visible, logged event.

## Introduction and purpose

Before UAC, a user in the Administrators group ran every program with full administrative rights. Malware launched by that user inherited those rights automatically. UAC changed this. Even when a user is an administrator, most processes run with a filtered standard token. Elevation happens only when a program requests it and the user approves at a secure desktop. See [[Windows-Access-Tokens]] and [[Least-Privilege]].

UAC is not a security boundary in the strict sense: a determined administrator can bypass it. It is a usability and defence mechanism that reduces accidental exposure and gives malware a visible hurdle. Understanding its limits matters as much as understanding its flow.

> [!note+] UAC is not a sandbox
>
> A standard user cannot elevate without credentials. An administrator can consent. Malware running as an administrator can sometimes bypass consent through allowed auto elevate mechanisms. Do not treat UAC as the only control.

## Depth level 1: fundamentals

### Two tokens

At logon, LSA creates a filtered token and a full token. The filtered token has the Administrators group disabled by default, so processes using it cannot perform administrative actions. The full token has the group enabled. When a program requests elevation and the user consents, a new process is created with the full token. See [[Windows-SIDs]].

### The secure desktop

When consent is required, Windows switches to a secure desktop that only the system can draw on. This prevents a malicious program from faking the prompt or reading the input. The user sees a dialog and approves or denies. The default behaviour dims the desktop, which users can recognise as a signal.

### Auto elevation

Some Windows binaries are marked to auto elevate, such as the installer for a signed system component. This avoids constant prompts for legitimate tasks but creates an attack path if a program can influence what an auto elevated binary does. Microsoft added rules to restrict which executables can auto elevate and where they must be located. See [[Privilege-Escalation-AC]].

## Depth level 2: technical internals

### The elevation flow

```mermaid
flowchart TD
    A["Administrator logs on"] --> B["LSA creates filtered and full tokens"]
    B --> C["Shell starts with filtered token"]
    C --> D["Program requests elevation"]
    D --> E["Consent UI appears on secure desktop"]
    E --> F{"User approves"}
    F -->|No| G["Continue with standard token"]
    F -->|Yes| H["Create process with full token"]
    H --> I["Audit event records elevation"]
```

The key detail is that a new process is created with the full token. The original process keeps its filtered token. This prevents a program from silently gaining rights mid run.

### Token splitting and integrity

The filtered token also carries a medium integrity level, while an elevated process carries high integrity. This affects mandatory integrity control: a medium integrity process cannot write to a high integrity object even when the DACL allows it. See [[Windows-Integrity-Levels]].

### Consent modes

UAC has several consent behaviours. The default for administrators prompts for consent. A higher setting prompts for credentials, which requires typing a password. A lower setting elevates without prompting, which is unsafe. The setting is part of local security policy. See [[User-Rights-Assignment]].

## Depth level 3: security analysis

### Reduced accidental exposure

A user who browses the web with a filtered token cannot install a driver or change system settings without a prompt. Malware that starts from a downloaded document also runs with the standard token. This reduces the damage from everyday mistakes and drive by downloads. See [[Privilege-Escalation-AC]].

### Bypass techniques

Attackers look for auto elevated processes with weak behaviour, for COM objects that can perform elevated actions, and for scheduled tasks running as system. These are UAC bypass techniques. Microsoft patches them as they are found. Defences include keeping systems patched, using standard user accounts for daily work, and enabling attack surface reduction rules. See `06-Windows-Security/` in this vault.

### Prompt fatigue

Users who see many prompts may click approve without reading. Reduce prompts by configuring systems properly rather than by disabling UAC. A standard user account with a separate administrator account for changes gives a clear separation and avoids constant prompts for the daily account.

### Detection

UAC elevation events appear in the Security log and in process creation telemetry. Alert on unexpected elevation, especially from unusual parent processes. Sysmon can record the full command line of elevated processes. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Changing UAC settings requires elevation and a reboot in some cases, so keep it isolated.

### Checking UAC configuration

```powershell
# Read UAC related registry settings
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

- `Get-ItemProperty` reads registry values. The path is the UAC policy location.
- `Select-Object` prints three settings. `EnableLUA` is 1 when UAC is on. `ConsentPromptBehaviorAdmin` controls the administrator prompt behaviour. `PromptOnSecureDesktop` is 1 when the secure desktop is used.

Expected output is a small table of numeric values. Reading the registry needs no elevation. See the Microsoft reference for the meaning of each value.

### Observing token state

```powershell
# Check whether the current shell is elevated
$identity = [System.Security.Principal.WindowsIdentity]::GetCurrent()
$principal = New-Object System.Security.Principal.WindowsPrincipal($identity)
$principal.IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)

# Show the integrity level of the token
whoami /groups | Select-String -Pattern 'Mandatory Level'
```

- `WindowsIdentity.GetCurrent()` returns the current identity.
- `WindowsPrincipal` wraps it, and `IsInRole` with the Administrator role returns True or False.
- `whoami /groups` shows the integrity SID. High integrity indicates an elevated token.

Expected output is True or False plus an integrity line. In a standard shell this returns False and a medium integrity SID. After running an elevated shell, it returns True and high integrity. Keep elevation tests in the lab. See [[Windows-Access-Tokens]].

## Depth level 5: advanced topics

### Standard user versus administrator

The strongest design uses a standard account for daily work and a separate administrator account for changes. UAC then prompts for credentials rather than consent, and malware in the daily account cannot elevate silently. This is a practical application of least privilege and separation of duties. See [[Separation-of-Duties]].

### UAC and remote administration

Remote management tools behave differently under UAC. Some operations fail remotely because the token is filtered even for an administrator. administrators use dedicated management accounts or specific remote tools that request elevation properly. Understand the behaviour before deploying management scripts.

### Comparison with sudo

| Aspect | UAC | sudo |
|---|---|---|
| Trigger | Program requests elevation | User runs sudo command |
| Approval | Consent or credentials on secure desktop | Password in terminal |
| Result | New process with full token | Command with elevated identity |
| Scope | Whole process session | Single command |
| Default rights | Filtered standard token | Normal user token |

### UAC as a layer

UAC reduces the chance that a malicious action gets administrative rights, but it is not a complete defence. Combine it with patching, endpoint protection, application control, and least privilege. See `06-Windows-Security/` in this vault.

## Worked example: everyday work with a filtered token

An administrator signs in with an account in the Administrators group and opens a browser. The browser process carries the filtered token with the Administrators group disabled and medium integrity. A malicious page tries to install a system wide driver. The write to the driver store is denied by the DACL and by the integrity check. A consent prompt appears only if the page manages to launch an elevation capable program and the user approves. This is how UAC limits routine exposure. Verify token state with the PowerShell commands above. See [[Windows-Integrity-Levels]].

## Common mistakes and misconceptions

- Disabling UAC to stop prompts, which removes a useful layer.
- Treating UAC as a hard security boundary against an administrator.
- Using the administrator account for daily browsing and email.
- Ignoring auto elevation as an attack path.

## Summary

UAC gives administrators a filtered standard token for daily work and a full token after consent on a secure desktop. Elevation creates a new process and is logged. Keep UAC enabled, prefer a standard daily account, patch auto elevation flaws, and monitor elevation events.




## Applied practice

The best way to make the ideas in UAC stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

UAC is a layer and not a hard boundary against an administrator.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.
- [[Windows-Integrity-Levels]] covers a related part of the same decision and is worth reading next.
- [[Windows-Privileges]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Two tokens let one account work with reduced rights most of the time.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

An administrator browses the web; describe which token the browser uses.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A standard user tries to elevate; describe the prompt.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A high integrity parent starts a child; explain the inherited level.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: UAC settings](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/settings-and-configuration) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: Bypass User Account Control](https://attack.mitre.org/techniques/T1548/002/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Windows-Access-Tokens]] and [[Windows-Integrity-Levels]].
