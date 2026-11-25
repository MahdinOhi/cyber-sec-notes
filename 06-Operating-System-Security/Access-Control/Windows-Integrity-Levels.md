---
title: Windows Integrity Levels
aliases:
  - Windows Integrity Levels
  - Integrity Levels
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Integrity Levels

> [!info]+ Key idea
>
> Windows integrity levels are mandatory trust ratings attached to processes and securable objects. A lower integrity process cannot write to a higher integrity object even when the DACL allows it, which limits what untrusted code can change.

## Introduction and purpose

Discretionary access control lets an owner decide who may write to an object. That is not enough against malicious code running as the same user. A browser process and a document editor may run under the same account, but the browser is far more exposed to untrusted input. Windows integrity levels add a mandatory boundary inside one user account. See [[MAC]] and [[DACL-and-ACE]].

An integrity level is a value in the access token and in the object's security descriptor. The kernel compares them before evaluating the DACL. A process at medium integrity cannot write to an object at high integrity. This is why a browser at low integrity cannot modify system settings even though its user is an administrator. See [[Windows-Mandatory-Integrity-Control]].

> [!note]+ Write down protection
>
> The main rule stops writing from lower to higher integrity. Reading from lower to higher is generally allowed, so a low integrity process can read higher integrity data it is otherwise permitted to see. The model focuses on integrity of data, not confidentiality.

## Depth level 1: fundamentals

### The common levels

Windows defines several levels. Low is used for processes handling untrusted content, such as a protected mode browser. Medium is the default for standard user processes. High is used for elevated administrator processes. System is used for system services and the secure desktop. There are also untrusted and protected levels at the extremes. See the Microsoft reference for exact values.

### SID representation

Integrity levels are represented as mandatory label SIDs. Medium integrity has the SID S-1-16-8192, high is S-1-16-12288, system is S-1-16-16384, and low is S-1-16-4096. These appear in `whoami /groups` and in security descriptor definition language. See [[Windows-SIDs]].

### How levels are assigned

A process inherits the integrity level of its parent token, subject to rules. An elevated process runs at high integrity because its token was created through UAC elevation. A browser may start child processes at low integrity deliberately. Objects receive a level from their creator or from policy. See [[UAC]].

## Depth level 2: technical internals

### The mandatory check

During an access check, the kernel compares the subject integrity level with the object integrity label. For write access, the subject level must be at least the object level. If not, the operation is denied before the DACL is fully evaluated. This is mandatory because the object owner cannot override it with a DACL entry. See [[Windows-Mandatory-Integrity-Control]].

```mermaid
flowchart TD
    A["Thread requests write access"] --> B["Read subject integrity level from token"]
    B --> C["Read object integrity label from descriptor"]
    C --> D{"Subject level at least object level"}
    D -->|No| E["Deny write"]
    D -->|Yes| F["Evaluate DACL normally"]
    F --> G{"DACL allows"}
    G -->|No| E
    G -->|Yes| H["Allow"]
```

The mandatory check runs first. A DACL grant cannot rescue a failed integrity check. This is the practical meaning of mandatory access control in Windows.

### Mandatory policy flags

A label carries policy flags such as no write up, no read up, and no execute up. Windows commonly uses no write up. Other flags are used in specific scenarios. The flags determine which operations are restricted by the level comparison.

### Object labels

A securable object carries a mandatory label in its security descriptor. Many objects have no explicit label and are treated as medium by default. Files downloaded from the internet may carry a low label through alternate data streams in some configurations, which reinforces browser isolation. See [[Security-Descriptors]].

## Depth level 3: security analysis

### Containing untrusted code

A browser running at low integrity cannot write to user documents or system locations at medium or high integrity. If an exploit compromises the browser, the attacker is trapped at low integrity until they find a separate elevation flaw. This significantly reduces the impact of common browser exploits. See [[Application-Sandboxing]].

### Limits of the model

Integrity levels focus on writes, not reads. A low integrity process may still read data that its DACL permits, so the model does not protect confidentiality against a compromised process. It also does not stop a high integrity process from making mistakes. See [[MAC]] for a broader model.

### Inheritance and escalation

A process inherits its level from its parent. A high integrity process that launches a child normally creates a high integrity child. To run a child at medium integrity, the parent must create a token with a reduced level. Failure to do this can give untrusted code more rights than intended. See [[Windows-Access-Tokens]].

### Detection

Audit events and process telemetry can show the integrity level of a process. Alert when a process handling untrusted content runs at medium or high integrity unexpectedly. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. These commands are read-only.

### Viewing integrity levels

```powershell
# Show the integrity SID in the current token
whoami /groups | Select-String -Pattern 'Mandatory Level'

# Show the mandatory label on a lab object in SDDL
(Get-Acl -Path C:\Lab).GetSecurityDescriptorSddlForm("All")
```

- `whoami /groups` lists groups including the mandatory level SID. `Select-String` filters it.
- `Get-Acl` reads a descriptor and `GetSecurityDescriptorSddlForm("All")` prints all sections. A mandatory label appears as `S:(ML;;NW;;;LW)` in SDDL.

Expected output includes a line with `S-1-16-8192` for a standard shell or `S-1-16-12288` for an elevated one. No elevation is needed to read your own token. See [[Security-Descriptors]].

### Comparing standard and elevated shells

```powershell
# In a standard shell, check the level
whoami /groups | Select-String -Pattern 'Mandatory Level'

# Start an elevated shell from the lab, then run the same command there
# Start-Process powershell -Verb RunAs
```

- The first command shows medium integrity for a standard shell.
- `Start-Process powershell -Verb RunAs` requests elevation and opens a new elevated PowerShell window. The `RunAs` verb triggers UAC consent.
- Running the first command in the elevated window shows high integrity.

This is a lab demonstration of UAC and integrity together. Do not approve elevation prompts on a host you are not testing. See [[UAC]].

## Depth level 5: advanced topics

### Protected Internet Explorer and Edge modes

Browsers have used low integrity processes for years. A low integrity tab process cannot write to most of the file system or registry. It communicates with a higher integrity broker process through a restricted interface. This is a practical sandbox built on integrity levels. See [[Application-Sandboxing]].

### AppContainers and capabilities

Modern Windows adds AppContainer tokens with capability SIDs. A store application can access only resources granted by its declared capabilities, such as internet access or a specific folder. AppContainer builds on integrity and token restrictions. See [[Application-Sandboxing]].

### Comparison with SELinux

| Aspect | Windows integrity levels | SELinux type enforcement |
|---|---|---|
| Basis | Single numeric level | Types and rules |
| Granularity | Coarse | Fine |
| Main protection | Write up | Broad flow control |
| Owner override | No | No |
| Configuration | Token and object labels | Policy module |

### Research and limitations

Researchers have shown that integrity levels can be bypassed when a high integrity component performs actions for a low integrity one without checking. This is the confused deputy problem again. The model works best when combined with least privilege, careful interface design, and auditing. See [[Subjects-and-Objects]].

## Worked example: a low integrity browser

A user opens a browser that runs its content processes at low integrity. A malicious page exploits a bug and gains code execution in the tab process. The attacker tries to write a startup entry to the user's profile. The profile object is at medium integrity, so the write is denied by the mandatory check before the DACL is considered. The attacker tries to read a document; the DACL allows reading and the integrity rule permits it, so that succeeds. The model contains the damage to reading rather than changing. See [[Application-Sandboxing]].

## Common mistakes and misconceptions

- Expecting integrity levels to prevent reads. They mainly prevent writes up.
- Assuming a DACL grant can override an integrity denial.
- Launching untrusted child processes from a high integrity parent without reducing the level.
- Ignoring AppContainer capabilities in modern applications.

## Summary

Windows integrity levels are mandatory trust ratings in tokens and object descriptors. A lower integrity subject cannot write to a higher integrity object, regardless of the DACL. They contain untrusted code such as browser processes. Combine them with UAC, AppContainer, least privilege, and auditing.




## Applied practice

The best way to make the ideas in Windows Integrity Levels stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

The model mainly protects integrity and does not stop higher level reads.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-Mandatory-Integrity-Control]] covers a related part of the same decision and is worth reading next.
- [[Application-Sandboxing]] covers a related part of the same decision and is worth reading next.
- [[MAC]] covers a related part of the same decision and is worth reading next.
- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A mandatory level inside one account limits what untrusted code can change.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A low integrity browser tries to write a document; predict the result.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A high integrity parent starts a child; explain the level.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A medium token cannot write a high object despite a DACL grant; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Mandatory integrity control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Windows integrity mechanism design](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/legacy/bb625957(v=vs.85)) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainers) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-3](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Windows-Mandatory-Integrity-Control]] and [[MAC]].
