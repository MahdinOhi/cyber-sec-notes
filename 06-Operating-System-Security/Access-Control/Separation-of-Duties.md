---
title: Separation of Duties
aliases:
  - Separation of Duties
  - SoD
tags:
  - operating-system-security
  - access-control
  - principles
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Separation of Duties

> [!info]+ Key idea
>
> Separation of duties splits a powerful task across two or more people so that no single subject can complete it alone. It prevents both accidental errors and deliberate abuse by requiring independent agreement.

## Introduction and purpose

Some actions are too dangerous to entrust to one person. Creating a new payment recipient and approving a payment are different jobs. Developing code and approving it for production are different jobs. If one person can do both, a single mistake or a single compromised account can cause serious harm. Separation of duties (SoD) is the control that splits these actions.

In access control, SoD is implemented as a constraint on roles or permissions. A user may hold one of two conflicting roles but not both. Or a user may hold both but cannot activate them in the same session. The first form is static separation; the second is dynamic separation. Both appear in role based systems and in operating system administration practices.

> [!note]+ Related to least privilege
>
> Least privilege limits how much one subject can do. Separation of duties limits what one subject can do alone. They reinforce each other. See [[Least-Privilege]] and [[RBAC]].

## Depth level 1: fundamentals

### Static separation

Static separation forbids a user from holding conflicting roles at all. A person who creates purchase orders may never approve them. This is simple to enforce by checking role assignments when they are made. The drawback is rigidity: in a small team there may not be enough people to cover every role.

### Dynamic separation

Dynamic separation allows a user to hold conflicting roles but not to activate them together. A developer may also be an approver, but must sign out of the developer role before approving a change. This is more flexible and still prevents one session from performing both halves of a sensitive task.

### Dual control and two person rules

A related idea is dual control, where two people must act together to complete an action. A safe deposit box may require two keys held by different people. In computing, this appears as two administrators approving a key operation. It is stronger than simple separation because it requires simultaneous cooperation.

## Depth level 2: technical internals

### Role constraints

The NIST RBAC model defines constraints that forbid certain combinations of roles. A static constraint is checked at assignment time. A dynamic constraint is checked when a session activates roles. An enforcement engine must know the full set of constraints and evaluate them before granting a role or a permission. See [[RBAC]].

### Operating system examples

Operating systems do not usually have a built in SoD engine, but administrators approximate it. On Linux, sudo rules can allow a user to manage user accounts but not to edit the sudoers file. Another user may hold the reverse right. Together they can change privileges, but neither can do it alone. See [[Sudo-Architecture]].

On Windows, built in groups split administrative work. Backup Operators can back up files but cannot change security policy. Account Operators can manage accounts but have limits on administrative groups. A domain can delegate control of an organisational unit to a specific user without giving domain wide rights. See [[User-Rights-Assignment]].

```mermaid
flowchart TD
    A["Request to perform sensitive task"] --> B["Identify required roles"]
    B --> C["Check user holds first role"]
    C --> D["Check conflicting role is not active"]
    D --> E{"Separation constraint satisfied"}
    E -->|No| F["Deny and log violation"]
    E -->|Yes| G["Allow first half of task"]
    G --> H["Require second person for approval"]
    H --> I{"Approver independent"}
    I -->|No| F
    I -->|Yes| J["Complete task and audit both actions"]
```

The diagram captures both halves: the constraint check and the independent approver. Auditing both actions is essential, or you cannot prove that duties were separated.

## Depth level 3: security analysis

### Collusion

SoD assumes that two people will not cooperate to misuse the system. Collusion defeats it. Controls such as rotating roles, mandatory vacations, and audit review reduce the chance of long running collusion. No technical control fully prevents two people from agreeing to break a rule.

### Constraint gaps

A policy may separate two roles but forget a third path to the same outcome. For example, an administrator who can reset a password may effectively approve access even without the approver role. Effective SoD requires analysing the final outcome, not only the named roles. Map every path to the sensitive result and check that each requires two independent subjects.

### Small teams

In a small team, strict SoD can be impossible. The common compromise is compensating controls: detailed logging, management review, and periodic audits. Document the exception and the compensating control rather than silently ignoring the rule.

### Detection

Log role activations and sensitive operations with the identity of both the performer and the approver. Alert when the same account appears in both roles for one transaction. Review exceptions to SoD rules regularly. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable lab. The examples show how to split a privileged task across two accounts.

### Linux sudo split

```bash
# Assume two lab groups: ops and approvers
sudo visudo -f /etc/sudoers.d/sod-demo
```

Inside the editor, add rules like the following using your lab group names.

```text
%ops ALL=(root) /usr/bin/systemctl restart nginx
%approvers ALL=(root) /usr/bin/cat /etc/nginx/nginx.conf
```

Explanation:

- `visudo -f` edits a sudoers file with syntax checking, which prevents a broken rule from locking you out.
- `%ops` names a group. The rule lets that group restart one service as root and nothing else.
- `%approvers` lets its members read the configuration file as root but not restart the service.
- Neither group can both change configuration and restart the service alone. A second person must verify the change.

Expected result: a member of ops can restart the service but cannot read the protected configuration through sudo. A member of approvers can read it but cannot restart. Test with two lab accounts. A common error is a wildcard in the command list, which can allow extra actions. See [[Sudo-Architecture]].

### Windows group split

```powershell
# Show members of two role-like groups used to split a task
Get-LocalGroupMember -Group ' LabOperators' -ErrorAction SilentlyContinue
Get-LocalGroupMember -Group 'LabApprovers' -ErrorAction SilentlyContinue
```

- `Get-LocalGroupMember` lists members of a local group.
- `-ErrorAction SilentlyContinue` suppresses an error if the group does not exist, which is useful in a fresh lab.

Expected output is a table of members for each group, or nothing if the groups are absent. Creating the groups and assigning rights requires elevation and should be done only in the lab. The design principle is that operators can perform the action while approvers can review it, and no account holds both sets of rights. See [[Windows-Privileges]].

## Depth level 5: advanced topics

### Workflow engines

Modern SoD is often enforced by workflow software rather than the operating system. A request moves through states, and each state has an assigned role. The engine will not advance the request if the same identity performed a conflicting step. Operating system rights then limit what the workflow service itself can do. Layering the two gives a strong control.

### Maker checker and four eyes

Banking uses the term maker checker: one person makes a change and another checks it. The military term two person rule is similar. These are applications of SoD to high risk actions such as launching a missile or transferring a large sum. Computing systems model them as workflow constraints with independent identities.

### SoD in role hierarchies

Hierarchies complicate SoD. A senior role may inherit permissions from a junior role, unintentionally giving a user both halves of a sensitive task. Constraint checking must expand the hierarchy before deciding. Tools that show only explicit permissions will miss the conflict.

### Limitations

SoD cannot stop a single compromised account from performing the actions assigned to its own role. It limits the scope of that compromise. It also depends on honest approvers and on complete logs. Treat it as one layer among least privilege, auditing, and technical enforcement.

## Worked example: deploying a certificate

A certificate authority is critical infrastructure. A careless design lets one administrator issue and revoke certificates. A separated design defines three roles: a requester who submits a request, an issuer who approves and signs it, and an auditor who reviews the action. No account holds two roles. Each action is logged with the actor's identity. If the requester account is compromised, the attacker can only submit requests; issuance requires the separate issuer account. This is separation of duties applied to a concrete security task.

## Comparison of SoD forms

| Form | When checked | Flexibility | Strength |
|---|---|---|---|
| Static role exclusion | At role assignment | Low | High |
| Dynamic role exclusion | At session activation | Medium | High |
| Workflow dual control | At transaction time | High | High |
| Compensating audit review | After the fact | High | Lower |

## Common mistakes and misconceptions

- Assigning conflicting roles to one person for convenience and relying on trust.
- Separating the named roles but leaving a third path to the same outcome.
- Forgetting that role inheritance can recreate a conflict.
- Logging only the final action and not the two independent steps.

## Summary

Separation of duties splits sensitive tasks so that no single subject can complete them alone. Static constraints prevent conflicting role assignments; dynamic constraints prevent conflicting roles in one session. Linux sudo rules and Windows built in groups can approximate it, while workflow engines enforce it in applications. Combine it with least privilege and auditing.




## Applied practice

The best way to make the ideas in Separation of Duties stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

Collusion between two authorised people defeats a split of duties.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[RBAC]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[Sudo-Architecture]] covers a related part of the same decision and is worth reading next.
- [[User-Rights-Assignment]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

Splitting a powerful action across people removes the single point of failure.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

One account can create a payment and approve it; describe the fix.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A role hierarchy recreates a conflict; explain how to detect it.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A small team cannot separate duties; list compensating controls.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [NIST SP 800-192: RBAC](https://doi.org/10.6028/NIST.SP.800-192) — NIST. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Security groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[RBAC]] and [[Least-Privilege]].
