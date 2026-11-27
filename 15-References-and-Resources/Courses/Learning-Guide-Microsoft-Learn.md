---
title: Learning Guide Microsoft Learn
module: References and Resources
category: Courses
resource_type: learning-guide
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - learning-guide
  - microsoft
  - cloud
  - identity
url: https://learn.microsoft.com/
related_modules:
  - "06-Operating-System-Security/"
  - "11-Identity-and-Access-Management/"
  - "02-System-Security/"
  - "12-Security-Standards-and-Frameworks/"
---

# Learning Guide Microsoft Learn

> [!info]+ Key idea
>
> This guide turns Microsoft Learn modules into a platform and security program. It starts with cloud concepts, moves through identity and Windows security, and finishes with a credential decision. Every stage pairs a free module with vault theory and a written artifact.

---

## 1. Guide purpose and scope

Microsoft Learn is large enough to be disorienting. Documentation, modules, learning paths, credentials, and community questions sit side by side. A learner can read documentation for weeks without building a skill. This guide separates the modes and gives them an order.

The plan has ten stages. It uses only free learning content. Certification exams are paid and appear only in the final stage. The provider page states that training and documentation are free and that credentials are available. Exact exam prices are `not verified`.

Three rules apply.

- Read the vault note before the module.
- Use a dedicated test environment for every exercise.
- Write one configuration note per module with the setting, the reason, and the observed result.

---

## 2. Prerequisites and preparation

Before stage one, prepare the following.

- A browser and a free account if the chosen module requires sign-in.
- A dedicated test tenant or sandbox where available.
- A note file per module with no real credentials.

The vault's `01-Networking-Fundamentals/` provides network vocabulary. `11-Identity-and-Access-Management/` provides identity vocabulary. Read those before the identity modules.

> [!warning+] No production tenant
>
> Never practise on a production directory. Use a dedicated test environment. Use synthetic users, synthetic groups, and sample data. Do not record real tokens, passwords, or recovery codes in a note.

---

## 3. Resources used

| Resource | Role | Access |
|---|---|---|
| Microsoft Learn documentation | Exact reference for services and commands | Free |
| Microsoft Learn modules and learning paths | Guided study | Free |
| `06-Operating-System-Security/` | Windows security theory | Local vault notes |
| `11-Identity-and-Access-Management/` | Identity protocol theory | Local vault notes |
| `02-System-Security/` | Hardening principles | Local vault notes |
| `12-Security-Standards-and-Frameworks/` | Control and framework language | Local vault notes |
| [[Cisco-Networking-Academy]] | Networking base if needed | Mixed access |

---

## 4. Overall flow

```mermaid
flowchart TD
  A["Cloud concepts and shared responsibility"] --> B["Azure fundamentals module"]
  B --> C["Identity fundamentals"]
  C --> D["Windows administration and hardening"]
  D --> E["Security operations modules"]
  E --> F{"Choose a role"}
  F -->|Administrator| G["Role based learning path"]
  F -->|Security engineer| H["Security learning path"]
  G --> I["Applied skills practice"]
  H --> I
  I --> J["Credential decision"]
```

The branch at stage seven reflects the provider's role-based structure. Pick one role and finish it before sampling the other.

---

## 5. Stage-by-stage plan

### Stage 1: Cloud concepts

Goal: understand shared responsibility before using a console.

- Read the shared responsibility material in `12-Security-Standards-and-Frameworks/`.
- Find an introductory cloud concepts page on Microsoft Learn and read it.
- Write a two-column table: provider responsibilities and customer responsibilities.
- Deliverable: the responsibility table.
- Checkpoint: can you explain why configuration mistakes remain the customer's risk?

### Stage 2: Azure fundamentals

Goal: learn the basic resource model.

- Complete a fundamentals learning path or its first modules.
- Record subscription, resource group, region, and role assignment in your own words.
- Make one resource in a test environment and remove it afterwards.
- Deliverable: a resource map with labels.
- Checkpoint: can you explain where a policy applies and what it affects?

### Stage 3: Identity fundamentals

Goal: connect provider identity features to standards.

- Read `11-Identity-and-Access-Management/IAM-Fundamentals/` and `Authentication/`.
- Complete identity modules on users, groups, roles, and conditional access.
- Record one policy and the condition it tests.
- Deliverable: a policy note with condition, decision, and result.
- Checkpoint: can you explain the difference between authentication and authorization?

### Stage 4: Windows administration

Goal: operate Windows from a command interface.

- Read `06-Operating-System-Security/Windows-Security/`.
- Complete modules on Windows administration and PowerShell basics.
- Record commands for users, processes, services, and logs.
- Deliverable: a PowerShell command sheet with purpose and error notes.
- Checkpoint: can you retrieve an event log entry and explain its fields?

### Stage 5: Hardening

Goal: apply security settings deliberately.

- Read `02-System-Security/System-Hardening/`.
- Complete modules on security baselines or endpoint protection.
- Apply one setting in the test environment and record the before and after state.
- Deliverable: a before-and-after configuration table.
- Checkpoint: can you state what the setting prevents and what it does not prevent?

### Stage 6: Security operations

Goal: understand detection and response data sources.

- Read `03-Network-Security/Network-Defenses/` and `09-Digital-Forensics/Log-Analysis/` overview notes.
- Complete modules on monitoring, alerting, or threat protection.
- Record one alert type and the evidence needed to validate it.
- Deliverable: an alert triage note with observation and interpretation separated.
- Checkpoint: can you distinguish a true signal from a noisy indicator?

### Stage 7: Choose a role

Goal: follow a role-based learning path rather than a random list.

- Administrator role: choose a path aligned to administration.
- Security engineer role: choose a path aligned to security operations.
- Write the reason for the choice and the three skills it should build.
- Deliverable: a decision note.
- Checkpoint: can you name the modules in your chosen path and explain why each matters?

### Stage 8: Applied practice

Goal: complete the path's hands-on work.

- Run each module exercise in the test environment.
- Keep a command and result log.
- Repeat one exercise from memory after two days.
- Deliverable: an applied skills log.
- Checkpoint: can you reproduce one task without reading the steps?

### Stage 9: Review against the vault

Goal: reconnect product steps to mechanisms.

- Re-read the vault notes from stages one through six.
- For each module, write one paragraph that explains the underlying standard or principle.
- Mark any claim that could not be verified.
- Deliverable: a mapping document from product features to vault modules.
- Checkpoint: can you explain a setting without using a product name?

### Stage 10: Credential decision

Goal: decide whether to pursue a credential.

- Read the provider's credential descriptions.
- Identify which applied skills or certification matches your completed path.
- Record price, exam format, and renewal rules only if the official page states them.
- Deliverable: a decision note that states what the credential proves.
- Checkpoint: can you explain the difference between a learning path and a certification?

---

## 6. Weekly rhythm

Use two modules per week and one writing session. Documentation reads should be short and goal-driven. Open documentation to answer a specific question, then close it.

If a module requires a subscription that is not available, read the documentation and write the configuration note from the published reference. Label any unexecuted configuration as illustrative.

---

## 7. Lab safety and ethics

- Use a test tenant or sandbox.
- Use synthetic identities and sample data.
- Apply least privilege to every test account.
- Remove resources after each exercise.
- Never place real secrets in notes or scripts.

The vault's `11-Identity-and-Access-Management/` notes repeat the same rule. It is worth repeating because identity data is sensitive.

---

## 8. Deliverables and portfolio

The guide produces ten artifacts: a responsibility table, a resource map, a policy note, a PowerShell command sheet, a before-and-after table, an alert triage note, a decision note, an applied skills log, a mapping document, and a credential decision note.

They are personal study records. They are not certifications. Keep them in a folder outside any production system.

---

## 9. Assessment method

Use three checks per stage.

- Recall: answer the checkpoint without notes.
- Application: reproduce the configuration in the test environment.
- Explanation: write the principle in plain English without product names.

If explanation fails, the learner has memorised a console path. Return to the vault note.

---

## 10. Adaptations

Free-only route: all stages use free content. Skip stage ten or record it as a future decision.

Documentation-first route: replace modules with documentation reading and write a configuration note for each topic. Label all configurations as not executed.

Cloud-only route: stages one, two, three, and ten form a shorter program for learners who do not need Windows administration.

Identity-focused route: stages one, three, six, eight, and nine form a focused identity program using `11-Identity-and-Access-Management/`.

---

## 11. Limitations and verification notes

- The Microsoft Learn URL and free training claims were verified on 2026-11-27.
- Module names, durations, exam prices, and renewal rules are `not verified`.
- Module names change often. Use the live catalog to locate the topic rather than relying on an exact title.
- No paid content is reproduced here.

---

## Common failure modes and fixes

- Failure: documentation is read for hours with no practical result. Cause: no question driving the reading. Fix: write one question before opening each documentation page.
- Failure: a configuration works in the lab but cannot be reproduced. Cause: settings were not recorded. Fix: write the setting name, value, and reason before applying it.
- Failure: identity concepts feel circular. Cause: authentication and authorization were not separated early. Fix: reread `11-Identity-and-Access-Management/IAM-Fundamentals/` and write the two definitions from memory.
- Failure: a module assumes a service that is unavailable in the test tenant. Cause: environment mismatch. Fix: read the module prerequisites and document the available tier before starting.
- Failure: the learner collects modules but cannot explain a control. Cause: no vault pairing. Fix: enforce stage nine mapping after every module, not only at the end.

## Example four-week calendar

Week one: stages one and two. Produce the responsibility table and the resource map.

Week two: stage three. Write the policy note and read `11-Identity-and-Access-Management/RBAC-ABAC/`.

Week three: stage four and stage five. Produce the PowerShell command sheet and the before-and-after configuration table.

Week four: stage six. Write the alert triage note and review the responsibility table from memory.

At the end of week four, answer this question in writing: which customer responsibility is hardest to implement correctly? The answer reveals where to focus the role path.

## Detailed checkpoint rubric

Each stage passes at three levels.

- Recall: answer the checkpoint without notes.
- Application: reproduce the configuration in the test environment from the written record.
- Explanation: write the principle in plain English without naming the product.

The third level is a strong test. If a learner cannot explain a control without saying the product name, the knowledge is tied to a console rather than to a concept.

## Adapting for different goals

For an administrator goal, keep stages one through five and stage eight. Reduce time on detection.

For a security engineer goal, keep stages one, three, five, six, eight, and nine. Add extra practice from `03-Network-Security/Network-Defenses/`.

For an identity specialist goal, stages one, three, six, eight, and nine form a focused program. Add the OAuth and SAML notes from `11-Identity-and-Access-Management/`.

For a certification goal, complete the chosen learning path before reading exam details. Record price and renewal rules only from the official credential page.

## Evidence of progress

Use four measures rather than module completion.

- A configuration note that can be reproduced in the test environment.
- A principle explained without using a product name.
- An error log with exact messages and corrections.
- A mapping document that links features to vault modules.

Review these measures every fourth week. A learner who cannot explain a control without naming a product has learned an interface, not a concept.

## A second worked example: a logging module

A learner studies a monitoring module.

1. Read the log analysis notes in `09-Digital-Forensics/Log-Analysis/`.
2. Write the difference between a log and an alert in one sentence.
3. Enable one log source on a synthetic test resource.
4. Generate a harmless event and locate it in the log.
5. Record the fields for time, actor, action, and resource.
6. Predict what an alert rule would match and explain why.
7. Write the mapping document entry for this module.

The field list is the durable artifact. It applies to other platforms and to the vault's log analysis material.

## Recovering from a long break

Return to the last mapping entry and read it. Reproduce one configuration from the test environment note. If it works, continue to the next module. If it fails, check the service version and the test tenant state before assuming the knowledge is gone.

Cloud environments change faster than local labs. A failed reproduction often means a service renamed a setting. Write the new name in the note with a date. That is useful information, not wasted time.

## Verification of provider claims

Documentation and training are stated as free on the provider page. Exam prices and renewal rules were not stated and stay `not verified`. Recheck any credential detail on the official credential page before paying.

Module titles change. Use the live catalog to find a topic by subject rather than by a memorised name. Record the check date beside any module title used in a study plan.

## Final self-check

Before declaring the guide complete, answer five questions without notes.

- What is the difference between documentation and a learning path?
- Which responsibilities belong to the customer under shared responsibility?
- How does a role differ from a permission?
- Why must a practice environment be separate from production?
- What is the difference between a learning path and a certification?

Write two or three sentences for each. A weak answer identifies the stage to revisit. The mapping document from stage nine should be able to answer the third and fifth questions without help.

## Closing portfolio review

Read the ten deliverables in order. Check that each one names an observed result, not only a described step. Replace any sentence that begins with "the module says" with a sentence that begins with "I observed". This small edit changes the record from a summary of a provider into evidence of personal work.

Keep the folder outside any production system. Use synthetic identities throughout. If a credential is pursued later, add its verification note as a new file rather than rewriting the study record.

## Keeping the guide current

Review this guide every six months. Check three things: whether the named learning paths still exist, whether the free and paid boundaries changed, and whether any credential rules were updated. Write the check date in the frontmatter only when the URLs and metadata were actually verified.

When a module is renamed, find it by subject rather than by title. Update the note with both the old and new names so that a reader following an older copy can still locate it. Keep the method sections unchanged. They describe a study habit that does not depend on the provider's catalog.

## References

- [Microsoft Learn](https://learn.microsoft.com/) — Accessed 2026-11-27.
