---
title: Access Control Auditing
aliases:
  - Access Control Auditing
  - Permission Audit
tags:
  - operating-system-security
  - access-control
  - auditing
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Access Control Auditing

> [!info]+ Key idea
>
> Access-control auditing checks whether the configured rules match the intended policy. It inventories accounts, permissions, and privileged paths, compares them with a baseline, and produces a prioritised list of findings to fix.

## Introduction and purpose

An access-control system can be correct in design and wrong in configuration. Accounts accumulate rights, a temporary exception becomes permanent, and new binaries gain privileged bits. Auditing is the disciplined check that finds these drifts before an attacker does. See [[Accounting-and-Auditing]] for the logging side and [[Access-Control-Matrix]] for the model.

An audit is not a single command. It is a repeatable process: define the intended state, collect the actual state, compare, prioritise, fix, and verify. Automation makes it repeatable; human review decides which findings matter. See [[Least-Privilege]].

> [!note+] Audit versus monitor
>
> Auditing is a periodic or on-demand examination of configuration. Monitoring is continuous observation of events. Both are needed. This note focuses on configuration review; [[Accounting-and-Auditing]] covers event logs.

## Depth level 1: fundamentals

### What to audit

A useful audit covers accounts and groups, privileged paths, file and object permissions, policy settings, and special mechanisms such as SUID, capabilities, sudo rules, privileges, and integrity labels. Each area maps to a row or column of the access-control matrix. See [[Linux-Users-and-Groups]] and [[Windows-SIDs]].

### Baseline and drift

A baseline is the approved state. Drift is any difference from it. Without a baseline, an audit produces a list with no standard for judgement. Store the baseline under version control and update it through a change process. See `12-Security-Standards-and-Frameworks/` in this vault.

### Risk prioritisation

Not every finding is urgent. Rank by the power gained and the ease of use. A world writable directory used by a root cron job is urgent. A stale account with no login rights is lower. A simple scale of impact times exposure works well. See [[Privilege-Escalation-AC]].

## Depth level 2: technical internals

### Linux collection

Linux audits gather data from several sources: account files, group files, shadow ageing, sudo rules, SUID and SGID files, file capabilities, POSIX ACLs, mandatory mode and labels, and mount options such as nosuid. Combine commands into a script that outputs structured records. See [[etc-passwd]], [[SUID]], [[POSIX-ACLs]], and [[SELinux-Architecture]].

```mermaid
flowchart TD
    A["Define intended state in baseline"] --> B["Collect actual state from host"]
    B --> C["Normalise into comparable records"]
    C --> D["Diff against baseline"]
    D --> E["Prioritise findings by impact"]
    E --> F["Remediate approved findings"]
    F --> G["Re collect and verify"]
```

The loop matters. An audit without a recheck cannot prove that a fix worked.

### Windows collection

Windows audits gather local and domain group membership, user rights assignment, service accounts and DACLs, file and registry DACLs in SDDL, privileges assigned to accounts, and audit policy settings. PowerShell is the natural collection tool because it returns objects that can be compared. See [[User-Rights-Assignment]] and [[NTFS-Permissions]].

### Comparing snapshots

Store each collection as a file with a date. A diff between two snapshots shows what changed. A diff against the baseline shows what is wrong. Keep snapshots protected because they reveal the security state of the host. See [[Accounting-and-Auditing]].

## Depth level 3: security analysis

### Finding the highest value issues

Focus on paths to high privilege. On Linux, SUID root binaries, sudo rules with wildcards, capabilities on unexpected files, and writable paths in privileged processes. On Windows, members of administrative groups, accounts with SeDebugPrivilege or backup rights, service DACLs that allow reconfiguration, and null DACLs. See [[Privilege-Escalation-AC]].

### False positives and context

A finding is not always a defect. A service may legitimately need a broad right. Record the justification so the next audit does not reopen the same item. Every exception should have an owner and a review date. See [[Least-Privilege]].

### Audit blind spots

Collection scripts can miss directory backed accounts, nested groups, registry ACLs, or objects on other drives. Document the scope of the audit and the sources included. An audit that claims completeness without it is misleading. See [[Windows-SIDs]].

### Detection through auditing

Repeated findings of the same type indicate a process problem. For example, new SUID files appearing after each deployment means the build process adds them. Fixing the process removes a whole class of findings. See [[Accounting-and-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab and a Windows evaluation virtual machine. These scripts are read-only and produce reports.

### Linux audit script

```bash
#!/usr/bin/env bash
# Collect access-control facts into a report for review.
report="/tmp/ac-audit-$(date +%F).txt"

{
  echo "=== Accounts with UID 0 ==="
  awk -F: '$3 == 0 {print $1}' /etc/passwd

  echo "=== SUID root files ==="
  find / -perm -4000 -user root -type f 2>/dev/null

  echo "=== World writable directories without sticky bit ==="
  find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null

  echo "=== File capabilities ==="
  getcap -r / 2>/dev/null
} > "$report"

echo "Report written to $report"
```

- `awk -F: '$3 == 0'` prints UID 0 accounts.
- `find -perm -4000 -user root` lists root owned SUID files.
- `find -perm -0002 ! -perm -1000` lists world writable directories lacking the sticky bit.
- `getcap -r /` lists file capabilities.
- The braces group output into one file. `$(date +%F)` adds the date to the name.

Expected output is a text file with sections. Review each section rather than assuming everything listed is wrong. No special rights are needed for most checks, though some results will be hidden. See [[SUID]].

### Windows audit script

```powershell
# Collect access-control facts for review in a lab
$report = "C:\Lab\ac-audit-$(Get-Date -Format yyyy-MM-dd).txt"
$lines = @()

$lines += "=== Local administrators ==="
$lines += (Get-LocalGroupMember -Group 'Administrators' | Select-Object -ExpandProperty Name)

$lines += "=== Privileges in current token ==="
$lines += (whoami /priv)

$lines += "=== Key user rights ==="
secedit /export /cfg C:\Lab\policy.inf /areas SECURITYPOLICY | Out-Null
$lines += (Select-String -Path C:\Lab\policy.inf -Pattern 'SeDebugPrivilege|SeLoadDriverPrivilege|SeBackupPrivilege')

$lines | Set-Content -Path $report
"Report written to $report"
```

- `Get-LocalGroupMember` lists administrators.
- `whoami /priv` prints token privileges.
- `secedit /export` exports policy, and `Select-String` extracts key rights.
- `$lines` accumulates strings, and `Set-Content` writes the report.

Expected output is a text file with sections. Some collection steps need administrator rights. Keep the report in the lab because it reveals privileged assignments. See [[Windows-Privileges]].

## Depth level 5: advanced topics

### Continuous compliance

Instead of periodic manual audits, many organisations run automated checks on a schedule and alert on drift. Configuration management tools can both detect and remediate. Guardrails prevent a change from being applied if it would violate policy. This turns auditing from a report into a control. See `12-Security-Standards-and-Frameworks/` in this vault.

### Scoring and trending

A simple scoring model counts findings by severity and tracks the trend over time. A rising count indicates drift; a falling count shows remediation working. Avoid optimising the score by suppressing findings without fixing them. See [[Accounting-and-Auditing]].

### Auditing container hosts

Container hosts need extra checks: privileged containers, mounted host paths, capabilities granted to containers, and mandatory profiles. A container escape often starts with a configuration that an audit could have caught. See `03-Linux-Security/` in this vault.

### Reporting to stakeholders

Technical findings must be translated into business risk. Report the number of accounts with excessive rights, the number of privileged binaries outside the baseline, and the trend. Include an owner and a due date for each action. See [[Accounting-and-Auditing]].

## Worked example: a quarterly access review

An administrator runs the Linux script on a schedule and diffs the report against the approved baseline. The diff shows a new SUID binary in a user home directory and a user added to the sudo group. They verify both against change records. The SUID file is removed after confirming it is a leftover from a test. The sudo membership is revoked because the project ended. They rerun the script and confirm both items are gone. This is a complete audit loop. See [[Privilege-Escalation-AC]].

## Audit checklist

| Area | Linux source | Windows source |
|---|---|---|
| Accounts | passwd, group, shadow | Local users and groups, directory |
| Privileged identities | UID 0, sudo group | Administrators, privileged rights |
| Privileged binaries | SUID, SGID, file capabilities | Services, scheduled tasks |
| Object rules | Modes, ACLs, labels | DACLs, SDDL, integrity labels |
| Policy | sudoers, PAM, LSM mode | Group policy, audit policy |

## Audit reporting and follow up

A report that lists findings without context is hard to act on. Each finding should state the object or account, the configured value, the expected value, the source of the evidence, and a risk rating. Include an owner and a due date. Group repeated findings by cause so that a single process fix removes many items. A report that shows fifty unexpected SUID files may really be one deployment practice that needs changing.

Track remediation over time. A finding that reappears after being closed indicates that the underlying process was not fixed. A finding that stays open past its due date needs escalation. Simple metrics help: the number of high risk findings, the age of the oldest finding, and the percentage of findings resolved on time. Avoid optimising the numbers by suppressing findings without changing the configuration. See [[Accounting-and-Auditing]].

## Automating safely

Automation makes audits repeatable, but a script that changes state while claiming to audit is dangerous. Keep collection scripts strictly read only. Use separate scripts for remediation and require review before running them. Store credentials used by collection in a protected store and give the collection account only the rights it needs to read configuration. A read only audit account is a good application of least privilege. See [[Least-Privilege]].

Test a collection script in a lab before trusting its output. A script that silently skips directories because of permission errors produces an incomplete picture that looks complete. Capture errors and report coverage. If the script cannot read a directory, say so in the report rather than omitting it. An audit that claims completeness without evidence of coverage is misleading. See [[Access-Control-Matrix]].

## Auditing privileged helpers

Privileged helpers deserve dedicated review. On Linux, examine set-user-ID and set-group-ID binaries, sudo rules, and files with capabilities. Confirm that each one needs its privilege and that it validates untrusted input. On Windows, examine services and scheduled tasks that run under privileged accounts, along with their DACLs. A helper with a broad right and a small input validation gap is a direct escalation path. See [[Privilege-Escalation-AC]].

Document the review with the binary or service name, the owner, the privilege, the justification, and the date. Recheck after each software update, because a new version may add behaviour that the old review did not cover. Keep the review in the change record so that an auditor can trace it. See [[Sudo-Architecture]] and [[Windows-Privileges]].





## Applied practice

The best way to make the ideas in Access Control Auditing stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

An audit is a point in time and can miss changes that are later reversed.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Access-Control-Matrix]] covers a related part of the same decision and is worth reading next.
- [[Accounting-and-Auditing]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[Privilege-Escalation-AC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

An audit turns a large set of configuration facts into a small set of decisions about risk.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A snapshot shows a new privileged group member; trace the change record and decide whether it is approved.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

Two audits in a row show the same missing permission; explain what process fix is needed.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A collection script cannot read a directory; describe how the report should represent that gap.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## Review questions and key terms

### Key terms

- Baseline: approved configuration used as the comparison point for an audit
- Drift: any difference between the current configuration and the baseline
- Audit scope: the set of systems and configuration sources included in a review
- Privileged path: a binary, service, or rule that can grant elevated rights
- Remediation: the action that corrects a finding and restores the intended state
- Recertification: periodic confirmation that an existing right is still needed

### Review questions

1. Why must an audit define an intended state before collecting data?
2. Which Linux commands collect account, SUID, and capability facts?
3. Which PowerShell commands collect group and user-right facts?
4. How should findings be prioritised by impact and exposure?
5. Why is a recheck after remediation part of a complete audit loop?

Answering these questions without looking back is a good test of understanding. If an answer is uncertain, revisit the corresponding section before moving to the next note.

## Common mistakes and misconceptions

- Auditing without a baseline and then calling everything a finding.
- Ignoring exceptions that need documentation rather than removal.
- Collecting data but never fixing or verifying.
- Claiming complete coverage when directory or registry sources were skipped.

## Summary

Access-control auditing compares the actual configuration with an intended baseline and prioritises the differences. Cover accounts, privileged paths, object rules, and policy settings on both Linux and Windows. Automate collection, keep protected snapshots, document exceptions, and recheck after remediation.

## References

- [NIST SP 800-53 Rev. 5, AC-2 and AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. Accessed 2026-11-25.
- [Microsoft Learn: Audit policy](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [[Accounting-and-Auditing]] and [[Access-Control-Matrix]].
