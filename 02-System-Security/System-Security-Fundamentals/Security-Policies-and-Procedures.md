---
title: Security Policies and Procedures
aliases:
  - Security Policy Hierarchy
  - Standards Baselines Guidelines Procedures
tags:
  - system-security
  - fundamentals
  - governance
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Policies and Procedures

> [!info]+ Key idea
>
> Policy states what must be true and why; procedures describe exactly how to achieve it. Between them sit standards, baselines, and guidelines. Without this hierarchy, controls are decisions made ad hoc, and nobody can say whether they are complete or current.

## Why governance documents matter

A technical control does not appear by itself. Someone decided that SSH should refuse root login, that backups must be encrypted, or that administrators need two accounts. Those decisions need an authoritative source, an owner who maintains them, a way to communicate them, and a method to check compliance. That is what the policy hierarchy provides.

Good governance also solves a practical problem for learners and practitioners: when a control is questioned, you can point to the requirement and its rationale instead of relying on habit. It also makes exceptions visible. A rule with no exception process encourages silent workarounds.

> [!note+] Policy versus law
>
> A law or regulation is external and enforceable by the state. A policy is an internal rule set by an organisation's authority. Standards in a security context may be internal requirements or external documents such as ISO/IEC 27001. Keep the terms distinct.

## The hierarchy

The documents form a pyramid from broad intent to specific actions.

```mermaid
flowchart TD
    P["Policy: high-level intent, scope, and authority"]
    S["Standards: mandatory, specific requirements"]
    B["Baselines: minimum configuration for a system type"]
    G["Guidelines: recommended practice, not mandatory"]
    PR["Procedures: step-by-step actions"]
    R["Records: evidence that procedures were followed"]
    P --> S --> B --> PR --> R
    P --> G
    G -.-> PR
```

### Policy

A policy is a high-level statement of intent, approved by an authority, that defines what the organisation requires and why. It is stable, broadly applicable, and short. It states scope, responsibilities, and consequences.

Examples of policy statements:

- "Access to information systems shall be granted only to authorised individuals and service accounts."
- "All remote administrative access shall use multi-factor authentication."
- "Security events shall be reported promptly to the designated response team."

Policies should avoid specific product names and version numbers, which change faster than the policy review cycle. Those belong in standards.

### Standards

A standard is a mandatory, specific requirement that supports a policy. Where a policy says "remote access shall be secure," a standard says which authentication methods, encryption versions, and timeout values are acceptable. Standards are testable, which is what makes them useful to assessors.

### Baselines

A baseline is the minimum configuration that a class of system must meet before it is put into service. [[Secure-System-Baselines]] and [[CIS-Benchmarks]] cover technical baselines in Module 2. A baseline turns a standard into a concrete starting state: a specific set of services, settings, permissions, and patches for Ubuntu 24.04 or Windows Server 2022.

### Guidelines

A guideline is recommended practice that is not mandatory. It allows flexibility where a standard would be too rigid. Guidelines are useful for advice that depends on context — for example, suggested ways to name service accounts. Because they are optional, they should never be the only defence for a serious risk.

### Procedures

A procedure is a step-by-step description of how to perform a task: provisioning an account, applying a patch, restoring a backup, or responding to a suspected compromise. Procedures are where training and daily work meet. A procedure should name prerequisites, tools, expected results, verification, and rollback. This series' Module 8 labs follow the same shape.

### Records

Records are the evidence that procedures were followed: approval tickets, review sign-offs, change logs, and training attendance. Records turn policy from words into demonstrable practice and feed [[Security-Assessment-Fundamentals]].

## Ownership and roles

Every document needs an owner who approves changes and a review date. Without ownership, documents drift out of date and stop being trusted.

Typical roles:

- Senior management approves policy and accepts residual risk.
- A security function writes and maintains policy, standards, and guidelines.
- System owners are responsible for implementing controls on their systems.
- Security administrators implement technical controls and baselines.
- An independent assessment function checks compliance; see [[Security-Assessment-Fundamentals]].
- Users are responsible for following procedures and reporting problems.

RACI (Responsible, Accountable, Consulted, Informed) is a common way to record these roles for each activity. [[Separation-of-Duties]] matters here: the person who implements a control should not be the sole judge of whether it works.

## Lifecycle

Documents follow a lifecycle similar to [[Security-Lifecycle]]:

1. Identify a need, from regulation, risk assessment, or incident.
2. Draft with input from system owners and affected teams.
3. Review for clarity, consistency, and feasibility.
4. Approve at the appropriate authority level.
5. Publish and communicate, including training where needed.
6. Implement through standards, baselines, and procedures.
7. Monitor compliance and collect exceptions.
8. Review periodically and after significant change; update or retire.

A review interval of annually is common, but events should trigger earlier review: a major incident, a new regulation, a new technology, or a merger. An unreviewed policy is not necessarily wrong, but nobody can demonstrate that it is right.

## Example policy structure

A short, workable policy follows a predictable shape. The example below is fictional and intended as a template for a lab environment.

```text
Title: Remote Access and Privileged Account Policy
Version: 1.2   Effective: 2026-11-23   Owner: Security Lead
Review date: 2027-11-23   Approved by: Lab Operations Board

1. Purpose
   Define minimum requirements for remote and privileged access to
   lab systems.

2. Scope
   All Linux and Windows hosts in the 192.168.56.0/24 lab network,
   and all accounts with administrative rights on those hosts.

3. Requirements
   3.1 Remote administrative access shall require multi-factor
       authentication.
   3.2 Root login over SSH is prohibited.
   3.3 Each administrator shall use a named account; shared
       administrative accounts are prohibited.
   3.4 Privileged sessions shall be logged to the central collector.
   3.5 Access shall be reviewed quarterly.

4. Responsibilities
   System owners implement; the security team monitors; users report
   suspected credential compromise immediately.

5. Exceptions
   Exceptions require written approval from the Security Lead, a
   stated expiry date, and a compensating control.

6. Compliance
   Compliance is assessed quarterly by configuration audit. Failures
   are tracked to closure through the change process.

7. References
   NIST SP 800-53 Rev. 5; CIS Benchmarks; internal standard SEC-STD-04.
```

Notice that it states authority, scope, measurable requirements, responsibilities, an exception path, and how compliance is checked. It does not prescribe a specific firewall product or version, which keeps it stable.

From this policy, a standard might specify SSH settings, a baseline might list the exact `/etc/ssh/sshd_config` values, and a procedure might describe how to rotate keys. Module 3 covers those settings in [[SSH-Configuration]] and [[User-and-Group-Configuration]].

## Exceptions and risk acceptance

Exceptions are inevitable. A legacy device may not support modern authentication; a research tool may need an unusual port. An exception process should require: a named requester, a business reason, the specific requirement being waived, a compensating control, an expiry date, and an approver.

An exception without an expiry becomes a permanent hole. Track exceptions in a register and review them with the same discipline as risks in [[Threat-Vulnerability-Risk-and-Exploit]]. [[Fail-Safe-Defaults]] explains why broad standing exceptions are dangerous.

## Communication and change control

A policy that nobody has read cannot guide behaviour. Publication is therefore part of the lifecycle: distribute the document, brief the people it affects, and require acknowledgement where the requirement is critical. Training translates a written rule into a habit; [[Authenticity]] shows why user behaviour is part of the security mechanism, not an afterthought.

Changes to policy should follow the same discipline as technical changes. Propose, review, approve, communicate, and record. An emergency change is possible, but it still needs a retroactive review and an expiry, otherwise the emergency process becomes a permanent bypass. Keeping a version history matters when an incident is investigated years later: the question of what the rule was at the time needs an answer.

Metrics make the hierarchy actionable. Useful measures include the percentage of systems meeting the current baseline, the number of exceptions past their expiry date, and the time between a policy change and the corresponding configuration change. These measures connect governance to the technical verification described in [[Security-Assessment-Fundamentals]] and prevent documents from becoming divorced from systems.

## Common mistakes

- Policies that are too long and detailed, so nobody reads them.
- Standards that name specific products or versions and go stale immediately.
- Guidelines written as if mandatory, or mandatory standards written as vague advice.
- Procedures that describe the ideal rather than what operators actually do.
- No owner, no review date, and no evidence of communication.
- Policies copied from the internet without adapting scope and authority.
- No link between policy and risk; rules accumulate without addressing real threats.

## Verification in a lab

You can practise the hierarchy with a small exercise. Take one policy requirement, such as "root login over SSH is prohibited," and trace it down:

1. Policy: the statement above.
2. Standard: SSH must use key authentication; `PermitRootLogin no`.
3. Baseline: the exact configuration file for Ubuntu 24.04.
4. Procedure: steps to edit the file, reload the service, and verify.
5. Record: a change ticket and the output of the verification command.

Check the effective setting with:

```bash
sshd -T | grep -i permitrootlogin
# Example output on Ubuntu 24.04 (illustrative)
# permitrootlogin no
```

`sshd -T` prints the effective configuration after all includes and defaults are applied, which is far more reliable than grepping the file by eye. This is the practical link between a written rule and verifiable state.

## Advanced considerations

Large organisations maintain a policy hierarchy mapped to frameworks: an information security policy aligned with ISO/IEC 27001, control statements aligned with NIST SP 800-53, and technical baselines from CIS. Mapping once avoids maintaining three separate sets of rules.

Policy as code is an emerging practice: requirements are expressed in a language that automated compliance tools can evaluate. This makes drift visible immediately, but it only works for requirements that can be measured mechanically. Human responsibilities still need documents and training.

The relationship to [[Security-Principles]] is worth noting. Psychological acceptability applies to policy too: a rule that people cannot follow in practice will be bypassed. Governance should make the secure path the easy path.

## Summary

Policy sets intent and authority; standards make it mandatory and testable; baselines define minimum configurations; guidelines offer optional advice; procedures give step-by-step actions; records provide evidence. Every document needs an owner, a review cycle, and an exception process. Trace each policy statement down to a verifiable setting so that governance connects to reality.

## References

- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-100: Information Security Handbook: A Guide for Managers](https://doi.org/10.6028/NIST.SP.800-100) — National Institute of Standards and Technology, October 2006. Accessed 2026-11-23.
- [ISO/IEC 27001:2022 — Information security management systems](https://www.iso.org/standard/27001) — International Organization for Standardization, 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
