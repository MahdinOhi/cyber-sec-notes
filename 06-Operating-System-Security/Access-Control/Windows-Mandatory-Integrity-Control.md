---
title: Windows Mandatory Integrity Control
aliases:
  - Windows Mandatory Integrity Control
  - MIC
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Mandatory Integrity Control

> [!info]+ Key idea
>
> Mandatory integrity control is the Windows implementation of mandatory access control. It compares an integrity level in the subject token with a mandatory label on the object before the discretionary DACL is evaluated, and a lower subject cannot write up.

## Introduction and purpose

Windows discretionary access control lets owners set rules. That works for cooperation but not for isolating untrusted code from trusted data running as the same user. Mandatory integrity control (MIC) adds a mandatory layer. Every process token and securable object carries an integrity level, and the kernel applies a fixed rule that a lower level cannot write to a higher one. See [[MAC]] and [[Windows-Integrity-Levels]].

The effect is visible in everyday use. A browser at low integrity cannot modify a user document at medium integrity. An elevated process at high integrity can write to medium objects but not to system protected objects at system integrity. The owner of the object cannot change this rule through the DACL. See [[DACL-and-ACE]].

> [!note+] MIC versus UAC
>
> UAC controls whether a process gets a full administrator token. MIC controls what a token can write based on its level. They are separate mechanisms that work together: elevation also raises the token integrity level. See [[UAC]].

## Depth level 1: fundamentals

### Subject and object labels

The subject integrity level is stored in the access token as a mandatory label SID. The object integrity label is stored in the security descriptor as a mandatory label access control entry. Common levels are low, medium, high, and system. See [[Windows-SIDs]] and [[Security-Descriptors]].

### The no write up rule

The default policy is often described as no write up. A subject may write to an object at the same or lower level, but not to one at a higher level. Reading up is generally allowed. Some objects also carry a no read up policy in specialised contexts. See [[Windows-Integrity-Levels]].

### Default levels

A standard user token is medium. An elevated token is high. System processes run at system. Internet facing processes are often explicitly started at low. Objects usually inherit medium from their creator unless a label is set. See [[Windows-Access-Tokens]].

## Depth level 2: technical internals

### The access check with MIC

The kernel performs the mandatory check before the discretionary check. It reads the subject level from the token and the object label from the descriptor. For a write operation, it applies the policy flags. If the policy forbids the operation, access is denied immediately. If it allows it, the normal DACL evaluation proceeds. See [[Authorization]].

```mermaid
flowchart TD
    A["Access request"] --> B["Read subject integrity level"]
    B --> C["Read object mandatory label"]
    C --> D{"Mandatory policy permits operation"}
    D -->|No| E["Deny without DACL evaluation"]
    D -->|Yes| F["Evaluate DACL with token SIDs"]
    F --> G{"Rights granted"}
    G -->|No| E
    G -->|Yes| H["Allow"]
```

The ordering is what makes the control mandatory. A DACL grant cannot be reached if the mandatory check fails.

### Mandatory label SIDs and SDDL

A mandatory label is written as a SID such as S-1-16-8192 for medium. In SDDL, a SACL section may show a label entry like `S:(ML;;NW;;;LW)`. The `ML` identifies a mandatory label, `NW` is no write up, and the final value is the level. See [[SACL-and-Auditing]].

### Setting labels

Administrators can set a label on a file or folder with tools that manipulate the mandatory label entry. The `icacls` tool supports a setintegritylevel option on supported systems. A label can be inherited by children. Test in a lab because a high label can make an object hard to manage from a standard shell.

## Depth level 3: security analysis

### Isolation within one account

MIC solves a problem that DACLs cannot: two processes owned by the same user have the same DACL rights, so a DACL cannot distinguish them. Integrity levels provide a second axis. A low integrity process and a medium integrity process have different write power even though their user SID is identical. See [[Subjects-and-Objects]].

### What MIC does not do

MIC does not protect confidentiality against reads, does not validate content, and does not stop a high integrity process from being tricked into acting for a low integrity one. A high integrity component that performs actions requested by a low integrity process without checking is a confused deputy. See [[Privilege-Escalation-AC]].

### Inheritance and misconfiguration

Child processes inherit the parent level. A high integrity process that launches a browser without reducing the level gives the browser high write power. This is a common configuration error. Conversely, setting a high label on a folder that ordinary applications must write breaks those applications. See [[UAC]].

### Detection

Audit events that show integrity levels, and process telemetry that shows a process level. Alert when an untrusted application runs at medium or high integrity. Check object labels on sensitive folders. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. These commands are read-only unless noted.

### Inspecting mandatory labels

```powershell
# Show the integrity SID of the current token
whoami /groups | Select-String -Pattern 'Mandatory Level'

# Show SDDL for a lab object and look for an ML entry
(Get-Acl -Path C:\Lab\demo.txt).GetSecurityDescriptorSddlForm("All")
```

- `whoami /groups` prints the mandatory level SID.
- `GetSecurityDescriptorSddlForm("All")` prints the descriptor. An `S:` section with `ML` shows a mandatory label; its absence means the object uses the default medium level.

Expected output includes an integrity SID and possibly an SDDL label entry. No elevation is needed for objects you can read. See [[Windows-Integrity-Levels]].

### Setting a label in the lab

```powershell
# Set a high integrity label on a test file
icacls C:\Lab\demo.txt /setintegritylevel H

# Show the updated descriptor
(Get-Acl -Path C:\Lab\demo.txt).GetSecurityDescriptorSddlForm("All")

# Restore a medium label when finished
icacls C:\Lab\demo.txt /setintegritylevel M
```

- `/setintegritylevel H` sets the label to high. Other values are L for low, M for medium, and S for system.
- The second command shows the new SDDL with a mandatory label entry.
- The final command restores medium.

Expected result is an SDDL label entry such as `S:(ML;;NW;;;HI)`. From a standard medium integrity shell, writing to the file should then fail despite DACL grants. Keep this strictly in the lab. See [[DACL-and-ACE]].

## Depth level 5: advanced topics

### AppContainer and integrity

AppContainer tokens combine a low integrity level with capability SIDs. A store application receives only the capabilities declared in its manifest, such as internetClient or documentsLibrary. The integrity level prevents writes up, while capabilities grant specific resources. See [[Application-Sandboxing]].

### MIC in domain environments

Group policy can set mandatory labels on sensitive folders through security templates. This gives a central way to protect data from compromised user processes. Test carefully because a high label can block legitimate applications. Document the policy and exceptions.

### Comparison with SELinux type enforcement

| Aspect | MIC | SELinux |
|---|---|---|
| Model | Single ordered level | Types and allow rules |
| Policy source | Fixed Windows rule | Loaded policy module |
| Granularity | Coarse | Fine |
| Owner override | No | No |
| Typical use | Browser and elevation isolation | Broad system confinement |

### Research limits

MIC has been studied as an instance of the Biba integrity model. Research notes that real Windows policy mixes mandatory labels with discretionary rules and that the interaction can be subtle. Analysts should verify behaviour with tests rather than relying only on documentation. See [[MAC]].

## Worked example: protecting a configuration folder

An administrator wants to stop low integrity processes from modifying a configuration folder used by a privileged service. They set a high mandatory label on the folder with `icacls /setintegritylevel H` and confirm the SDDL entry. From a standard medium shell, they attempt to edit a file and see a denial. They confirm the service, running at high integrity, can still write. They add the setting to a security baseline and monitor for label changes. See [[Windows-Integrity-Levels]].

## Common mistakes and misconceptions

- Setting a high label on a folder that ordinary users must write.
- Expecting MIC to prevent reading higher integrity data.
- Assuming a DACL grant overrides a mandatory denial.
- Launching untrusted children from a high integrity parent without reducing the level.

## Summary

Mandatory integrity control is Windows mandatory access control. It compares a token integrity level with an object label before the DACL and blocks writes from lower to higher levels. It isolates untrusted processes within one user account. Set labels carefully, combine with UAC and AppContainer, and monitor changes.




## Applied practice

The best way to make the ideas in Windows Mandatory Integrity Control stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

A high label on the wrong object breaks ordinary applications.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-Integrity-Levels]] covers a related part of the same decision and is worth reading next.
- [[Security-Descriptors]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

The mandatory check runs before the DACL, so a grant cannot rescue a failed level check.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A high label is set on a folder; describe the effect from a standard shell.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A DACL grants write but the integrity check fails; explain the order.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An AppContainer process requests a resource; describe the two restrictions.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainers) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Windows-Integrity-Levels]] and [[MAC]].
