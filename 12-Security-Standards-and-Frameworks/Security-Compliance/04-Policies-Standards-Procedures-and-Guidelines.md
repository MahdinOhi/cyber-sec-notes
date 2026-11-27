---
title: Policies, Standards, Procedures, and Guidelines
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - policy
  - standard
  - procedure
  - guideline
  - documentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - ISO/IEC 27001 public summary
  - CIS Controls v8.1
---

# Policies, Standards, Procedures, and Guidelines

> [!info]+ Key idea
>
> A policy states mandatory intent, a standard states mandatory specifics, a procedure gives mandatory steps, and a guideline offers advice. Mixing them creates documents that are either too vague to enforce or too rigid to adapt.

## Why document types matter

Security teams write a lot of documents. New practitioners often treat all of them as "policy." This habit causes practical problems. If a step-by-step instruction is called a policy, the board is asked to approve details it should not be reviewing. If a high-level intention is called a procedure, an auditor cannot find the rule they need and a staff member cannot tell whether a deviation is allowed.

A document hierarchy solves this by assigning each type a purpose and a level of authority. The hierarchy also decides who approves each document and how often it is reviewed. Once the types are clear, writing becomes faster because the author knows what belongs where.

The four types described here are the common set. Some organizations add a fifth, such as a "baseline" or a "standard operating procedure." Those are variants of the same idea. The important distinction is whether a document is mandatory and how specific it is.

## The hierarchy

The hierarchy is often drawn as a pyramid. Broad, stable intent sits at the top. Narrow, changeable instructions sit at the bottom. Authority flows down; evidence flows up.

```mermaid
flowchart TD
  P["Policy: mandatory intent approved by leadership"] --> S["Standard: mandatory specific requirement"]
  S --> PR["Procedure: mandatory ordered steps"]
  PR --> G["Guideline: recommended approach with flexibility"]
  P --> E["Evidence and records of compliance"]
  S --> E
  PR --> E
```

Read the diagram as a cascade. The policy explains why the organization cares. The standard fixes a concrete requirement, such as a minimum key length or a required review frequency. The procedure tells an operator how to perform the work. The guideline suggests a good way to do it without making it mandatory. Each level should reference the one above it so a reader can follow the reasoning.

Not every topic needs all four levels. A small organization may have a single document that covers policy and standard for a narrow subject. That is acceptable as long as the authority and the mandatory parts are clear. The hierarchy is a tool, not a requirement to produce four documents for every subject.

## Each type in detail

### Policy

A policy is a mandatory statement of intent approved by the organization's leadership. It is broad, stable, and binding. It usually states purpose, scope, roles, high-level rules, compliance expectations, exceptions, enforcement, and review cycle.

Because a policy expresses intent, it should change rarely. A policy that is rewritten every quarter is really a standard or a procedure wearing the wrong label. Approval normally sits with the board, an executive committee, or a delegated executive. See [[11-Information-Security-Policy-Template]] for a complete structure.

A good policy can be read by someone who is not a specialist. It avoids tool names and configuration details. For example, it says "access to information shall be granted based on business need and role," not "the identity team shall set group membership in the directory every Tuesday."

### Standard

A standard is a mandatory, specific requirement. It turns a policy intention into a measurable rule. Standards answer questions such as how long a password must be, how quickly a critical patch must be applied, or which encryption algorithm is approved.

Standards are approved below policy level, often by the CISO or a technical authority. They change more often than policies because technology changes. Each standard should reference the policy it implements. A standard that cannot point to a policy provision is a rule without a source of authority.

Standards should be testable. If a reviewer cannot look at a system and decide whether the standard is met, the wording needs work. "Strong encryption" is not testable. "Data classified as confidential shall be encrypted at rest with an approved algorithm listed in the cryptography standard" is testable.

### Procedure

A procedure is a mandatory sequence of steps for performing a specific task. Procedures are detailed and changeable. They include prerequisites, steps, decision points, expected outputs, and escalation paths.

Procedures are owned by operational teams and approved by their management. They are the documents people open while doing work. A procedure for access revocation might list the systems to check, the order of steps, the ticket fields to complete, and the person to notify when an account cannot be found.

Procedures should be short and task focused. A procedure that covers ten tasks becomes a manual that nobody reads. Link related procedures instead of merging them.

### Guideline

A guideline is advice, not a rule. It describes a recommended approach and leaves room for judgment. Guidelines are useful where conditions vary, such as selecting a secure configuration for a new product or deciding how to structure a threat model.

Because guidelines are not mandatory, they must say so clearly. A reader should never have to guess whether a deviation is allowed. A good guideline explains the reasoning so the reader can decide when a different approach is acceptable. Guidelines are often reviewed by a technical authority but do not need the same approval as a standard.

## Comparison at a glance

| Property | Policy | Standard | Procedure | Guideline |
|---|---|---|---|---|
| Mandatory | Yes | Yes | Yes | No |
| Level of detail | Broad | Specific rule | Ordered steps | Recommended approach |
| Typical approver | Board or executive | CISO or authority | Function manager | Technical lead |
| Change frequency | Low | Medium | High | Medium |
| Testable | By intent | Yes, directly | Yes, by steps | Not enforced |
| Example | "Protect customer data" | "TLS 1.2 or higher for external traffic" | "Renew a certificate in five steps" | "Prefer automated certificate renewal" |

The table shows why each type is needed. A document set that contains only policies has intent but no measurable rules. A set that contains only procedures has lots of activity with no stated purpose. A balanced set lets an auditor trace from intent to evidence and lets a staff member trace from a rule back to its reason.

## Choosing the right type

When asked to write a document, ask two questions. Must people comply, or is the advice optional? How specific must the content be? The answers place the document in one of four quadrants.

The following decision diagram turns those questions into a route.

```mermaid
flowchart TD
  A["New document needed"] --> B["Is compliance optional"]
  B -->|Yes| C["Write a guideline"]
  B -->|No| D["Does it state broad intent"]
  D -->|Yes| E["Write a policy"]
  D -->|No| F["Does it give ordered task steps"]
  F -->|Yes| G["Write a procedure"]
  F -->|No| H["Write a standard"]
```

Notice that guidelines are separated first. This is intentional: the most common mistake is to write advice as if it were mandatory. Once a document is mandatory, the next split is between intent and specifics, then between a rule and a method.

## Document lifecycle

Every document type follows the same lifecycle, with different approval levels. A document is proposed, drafted, reviewed, approved, published, communicated, used, reviewed on schedule, and eventually retired or replaced.

```mermaid
flowchart TD
  A["Request or trigger"] --> B["Assign owner"]
  B --> C["Draft document"]
  C --> D["Technical and legal review"]
  D --> E["Approve at correct level"]
  E --> F["Publish with version number"]
  F --> G["Communicate and train"]
  G --> H["Operate and collect feedback"]
  H --> I["Scheduled review"]
  I --> J["Revise or retire"]
  J --> C
```

Ownership is the first real step. A document without an owner will not be maintained. The owner is accountable for content and review, not necessarily the author. Approval is the gate that gives the document authority. Publication with a version number makes references stable. Communication and training turn a file into known practice; a published policy nobody has read has no operational effect.

Scheduled review prevents decay. A common pattern is annual review for policies, annual or biannual for standards, and review on change for procedures. Guidelines can be reviewed when the underlying technology changes. Every review should record the decision, even when no change is needed: "reviewed 2026-11-27, no change" is useful evidence.

## Ownership, approval, version control, exceptions, and enforcement

These five topics apply to all document types. They appear again in every policy template note, so they are introduced here once.

Ownership means a named role is accountable. In the fictional Northwind Example Ltd, the information security policy is owned by the CISO and approved by the board. The access control standard is owned by the identity manager and approved by the CISO. The account revocation procedure is owned by the service desk lead. Each owner has a backup named in case of absence.

Approval gives authority. Approval should match the document type and be recorded with a date and a name or role. An approval that lives only in an email thread is hard to prove later; store it with the document or in a system with an audit trail.

Version control tracks changes. Use a simple scheme such as major dot minor, where a major change alters intent or mandatory behavior and a minor change fixes wording. Each version records the author, date, and change summary. Superseded versions should be archived, not deleted, because past decisions may need to be reconstructed.

Exceptions are approved deviations with a scope and an expiry. An exception should name the requester, the approver, the reason, the compensating control, and the end date. Open-ended exceptions become permanent workarounds. [[08-Risk-Ownership-and-Appetite]] explains who may accept the risk involved.

Enforcement makes a document real. Enforcement ranges from technical controls that prevent violation, through review and approval workflows, to disciplinary process. The policy should state the enforcement approach at a high level; details belong in procedures. A document with no enforcement statement is a suggestion.

## A documentation template skeleton

The text block below is a minimal skeleton that can be adapted for a policy or standard. It is a template, not a filled example.

```text
DOCUMENT TYPE: Policy
TITLE: <short descriptive title>
ID: <stable identifier, for example POL-007>
VERSION: <major.minor>
OWNER: <role accountable for content>
APPROVER: <role that grants authority>
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: <months>
NEXT REVIEW: <YYYY-MM-DD>

1. PURPOSE
   <why this document exists, in two or three sentences>

2. SCOPE
   <who and what it applies to, and explicit exclusions>

3. AUTHORITY
   <the higher document or decision that authorizes this one>

4. ROLES AND RESPONSIBILITIES
   <role -> duty pairs>

5. REQUIREMENTS
   <mandatory statements, each numbered and testable>

6. EXCEPTIONS
   <who may approve, required fields, maximum duration>

7. COMPLIANCE AND EVIDENCE
   <what records demonstrate conformance and who keeps them>

8. ENFORCEMENT
   <consequences and escalation>

9. REVISION HISTORY
   <version, date, author, change summary>
```

Fields such as APPROVER and NEXT REVIEW are what make the document auditable. A script can check that they are present and that the next review is not in the past. [[22-Risk-Register-with-Python]] shows a similar validation pattern for risk data.

## A fictional hierarchy in practice

Northwind Example Ltd has a small document set. At the top sits an information security policy approved by the board. Beneath it are an access control standard, a cryptography standard, and a vulnerability management standard, each approved by the CISO. Beneath the access control standard are procedures for joiner-mover-leaver access changes, quarterly access review, and privileged account handling. A guideline describes how to choose a secure configuration for a new SaaS tool.

When an auditor asks how the organization controls privileged access, the team can show the chain. The policy states the intent. The standard states the requirement for unique accounts and a second factor. The procedure shows the steps for creating and reviewing those accounts. Evidence from the ticketing system shows the steps were followed. The guideline helps a new team choose a tool but is not presented as a rule. This chain is the practical value of the hierarchy.

## Common mistakes

- Calling everything a policy. This overloads the approval process and blurs authority.
- Writing mandatory language in a guideline. People cannot tell what is required.
- Writing a standard that cannot be tested. It will be interpreted differently by different teams.
- Putting tool-specific steps in a policy. The policy becomes outdated when the tool changes.
- Publishing without training. The document exists but practice does not change.
- Keeping only the current version. Past decisions become impossible to explain.
- Allowing exceptions with no expiry. They quietly redefine the rule.
- Reviewing on auto-pilot. A signature without reading the document is not a review.

One more mistake is duplication. The same requirement often appears in several documents. Each copy drifts differently. Keep one authoritative statement and reference it from other documents by ID. This is the same principle used in control mapping: one control, many references.

## Limitations of the hierarchy

The four-type model is a simplification that works well for security documentation, but it is not a universal rule. Some organizations use a five-level model that separates work instructions from procedures, and some regulated environments add a formal class for documents approved by a regulator. The names matter less than the properties: whether the text is mandatory, how specific it is, who approved it, and how change is recorded. Always check the local document management standard before introducing a new type. Regulated organizations may need additional categories such as records management policies, privacy notices, or legally binding rules. Some frameworks use different words for the same concepts. A "procedure" in one organization may be a "work instruction" in another. What matters is the underlying properties: mandatory or advisory, broad or specific, who approves, and how change is tracked.

The hierarchy also does not solve enforcement by itself. A perfect document set can coexist with poor practice. Documents work only when leaders reference them in decisions, when auditors test against them, and when staff can find them quickly. Treat documentation as part of the governance loop, not as a substitute for it.

## Writing style for security documents

Clear writing is a control. A document that can be read two ways will be followed two ways. Use short sentences and active voice. Put the actor in the sentence: the service desk lead shall disable the account, rather than the account shall be disabled by someone. State one requirement per numbered item. Avoid lists that mix a rule with an example and a note.

Define terms at first use. A reader who is new to the organization should understand the document without asking a colleague. If a term is defined in a higher document, reference it and give a short reminder. Acronyms are a common source of confusion; write the full term the first time and use the short form afterwards.

Separate mandatory language from advice. Words such as "shall" and "must" signal a requirement. Words such as "should" and "may" signal advice. A guideline should not contain "shall" unless it is quoting a rule from elsewhere. A standard should not soften a requirement with "where possible," because that phrase makes the rule untestable. If flexibility is needed, write the condition explicitly.

Each numbered requirement should be testable. Ask how an assessor could decide whether it is met. If the answer requires an opinion, rewrite it. "Access is appropriate" is an opinion. "Each privileged account has a named owner recorded in the identity system" is a fact that can be checked.

## Linking documents to frameworks

A document set should reference the frameworks and obligations it supports, but it should not try to quote them. Frameworks change, and quoted text goes stale. The better pattern is a mapping table in the obligation register or a control matrix that connects internal document IDs to external requirement IDs.

For example, a fictional access control standard might carry a note that it implements control identifiers from CIS Controls v8.1 and supports part of a customer contract. The mapping is recorded in a separate structure, not repeated in the standard. When the framework changes, the mapping is updated without rewriting the document. [[23-Risk-Matrix-and-Scoring]] and the mapping notes in this domain show how structured references support analysis.

This separation also avoids copyright problems. Full standard text is not reproduced in this vault. Requirements are explained in original words, and official public summaries are cited. Where a full standard is not publicly accessible, the note says so and points to the official source.

## Tools for document management

Small teams often keep documents in a shared folder with a naming convention. That can work if the convention includes an ID, a title, a version, and a status. A file named `POL-007_Access-Control_v1.2_Approved.pdf` carries useful information in its name. A file named `policy-final-final2.docx` does not.

Larger teams use a repository with review workflows. The benefits are a change history, approval records, and stable links. A Markdown repository works well with the rest of this vault because documents can be linked by identifier and validated by scripts. Whatever the tool, three capabilities matter: history, access control, and search. Without history, decisions cannot be reconstructed. Without access control, drafts can be confused with approved versions. Without search, staff cannot find the authoritative document.

> [!warning]+ Drafts and approved versions must not mix
>
> Keep drafts in a separate location or mark them clearly in the metadata. An auditor who receives a draft as evidence will question every other document provided.

## A review checklist you can run

Reviewing a document is work, not a signature. The checklist below can be used for any of the four types.

1. Confirm the document type matches the content. If it mixes intent and steps, split it.
2. Check the owner, approver, version, effective date, and next review date.
3. Read every mandatory statement and mark whether it is testable.
4. Verify that each requirement references or points to a higher document.
5. Check that mandatory and advisory language are consistent.
6. Look for tool names or versions that will age quickly; move them to procedures.
7. Confirm the exception path names an approver and a maximum duration.
8. Check that evidence and retention expectations are stated.
9. Verify that related documents link to this one by ID rather than duplicating text.
10. Record the review decision, date, and reviewer, even when nothing changed.

This checklist produces evidence of the review itself. File the completed checklist with the document version. Over time it shows that governance is active rather than ceremonial.

## One topic across four document types

A single subject shows how the four types divide work. Take password handling as an example. The information security policy says that access to systems shall be protected by authentication appropriate to the risk of the information. That is intent, stable and approved at the top.

The password standard states the rules: minimum length, reuse limits, storage requirements, and where a second factor is mandatory. It is testable and approved by the security authority. The password reset procedure gives the service desk the exact steps to verify a requester, reset the credential, and record the ticket. It is operational and changes when the ticketing tool changes. A guideline describes how to choose a memorable passphrase and how to store credentials in a password manager. It helps users but does not dictate a single method.

When an auditor asks about password control, all four documents have a role. The policy supplies authority, the standard supplies criteria, the procedure plus tickets supply evidence, and the guideline shows that users were supported. A team that had only one long "password policy" would struggle to show the same chain. This example is the practical reason the hierarchy exists. [[13-Password-Policy-Template]] develops one of these documents in full.

## Summary

Policies state mandatory intent. Standards state mandatory specifics. Procedures give mandatory steps. Guidelines give optional advice. The hierarchy assigns approvers, review cycles, and testability. Ownership, approval, version control, exceptions, and enforcement apply to every type. Keep one authoritative version of each requirement and reference it elsewhere by ID.

> [!success]+ Key takeaways
>
> Choose the document type by authority and specificity. Route approval by type. Make standards testable and procedures task focused. Record versions, exceptions with expiry, and review decisions. Link documents by stable identifiers.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
