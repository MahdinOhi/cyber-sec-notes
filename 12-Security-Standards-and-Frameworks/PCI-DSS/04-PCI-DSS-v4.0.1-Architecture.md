---
title: PCI DSS v4.0.1 Architecture
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - v4.0.1
  - architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC document library
  - PCI DSS v4.0.1 standard
  - PCI DSS summary of changes v4.0 to v4.0.1
---

# PCI DSS v4.0.1 Architecture

This note explains how PCI DSS v4.0.1 is built. It covers the version history, the twelve requirements, the six control objectives, the way each requirement is written, and the ideas that changed in version 4. The current release in the PCI Security Standards Council document library is PCI DSS v4.0.1. The note describes the architecture in original words and does not reproduce the standard.

> [!info]+ Key idea
>
> PCI DSS v4.0.1 has twelve requirements grouped under six control objectives. Each requirement pairs an outcome with testing procedures, guidance, and an optional customized approach objective. Version 4 added flexibility and risk-based decision making.

## Version history and current release

The first version of PCI DSS appeared in 2004, after the payment brands decided to replace their separate security programs with a common standard. The Council was created in 2006 to maintain it. Since then the standard has moved through a series of versions. Early revisions tightened firewall and password expectations. Version 2.0 reflected changes in virtualization and cloud. Version 3.0 and its revisions emphasized scoping, segmentation, and migration away from weak cryptography. Version 3.2.1 became a long-standing baseline.

Version 4.0 was published in March 2022. It introduced a new structure for individual requirements, added a customized approach, expanded risk analysis, and included requirements with future effective dates. Version 3.2.1 was retired after a transition period that ended on 31 March 2024. Version 4.0.1 was published in June 2024 as a limited revision. A limited revision clarifies language and corrects inconsistencies without changing the control model. The PCI SSC document library features PCI DSS v4.0.1 together with a summary of changes from v4.0 to v4.0.1. Readers should verify the current release at that library rather than relying on a copied document.

> [!important]+ Version discipline
>
> Always record the version used in an assessment. A finding against one version may not transfer to another. Confirm applicability dates and transition rules with the payment brand or acquirer that manages the compliance program.

Some v4.0 requirements were published with a future effective date. This gave organizations time to implement new controls, particularly in e-commerce and authenticated scanning. By the time those dates arrived, the controls became part of the applicable baseline. A team that reads an older summary may mistakenly treat them as optional. The standard and the program rules decide applicability, not a blog post or an old checklist.

## The six control objectives and twelve requirements

The requirements are grouped into six objectives. The grouping helps a reader remember the logic. The first objective builds a secure foundation. The second protects the data itself. The third manages malicious software and vulnerabilities. The fourth controls who can reach systems and data. The fifth provides detection and testing. The sixth establishes governance.

| Control objective | Requirement number | Requirement theme in original words |
|---|---:|---|
| Build and Maintain a Secure Network and Systems | 1 | Install and maintain network security controls |
| Build and Maintain a Secure Network and Systems | 2 | Apply secure configurations to all system components |
| Protect Account Data | 3 | Protect stored account data |
| Protect Account Data | 4 | Protect cardholder data with strong cryptography during transmission over open, public networks |
| Maintain a Vulnerability Management Program | 5 | Protect all systems and networks from malicious software |
| Maintain a Vulnerability Management Program | 6 | Develop and maintain secure systems and software |
| Implement Strong Access Control Measures | 7 | Restrict access to system components and cardholder data by business need to know |
| Implement Strong Access Control Measures | 8 | Identify users and authenticate access to system components |
| Implement Strong Access Control Measures | 9 | Restrict physical access to cardholder data |
| Regularly Monitor and Test Networks | 10 | Log and monitor all access to system components and cardholder data |
| Regularly Monitor and Test Networks | 11 | Test security of systems and networks regularly |
| Maintain an Information Security Policy | 12 | Support information security with organizational policies and programs |

The exact titles and normative language belong to the official document. The phrases above are summaries used for learning. Notes 09 through 20 of this category explain each requirement in detail.

```mermaid
flowchart TD
  A["Twelve PCI DSS requirements"] --> B["Objective 1 secure network"]
  A --> C["Objective 2 protect account data"]
  A --> D["Objective 3 vulnerability management"]
  A --> E["Objective 4 strong access control"]
  A --> F["Objective 5 monitor and test"]
  A --> G["Objective 6 security policy"]
  B --> H["Requirements 1 and 2"]
  C --> I["Requirements 3 and 4"]
  D --> J["Requirements 5 and 6"]
  E --> K["Requirements 7 8 and 9"]
  F --> L["Requirements 10 and 11"]
  G --> M["Requirement 12"]
```

The diagram shows the grouping only. It does not imply that an objective is assessed separately. Assessors work requirement by requirement, and controls often satisfy more than one goal. Encryption, for example, appears in the stored data requirement, the transmission requirement, and the key management expectations that support both.

## Anatomy of a requirement

Version 4 changed the way each requirement is presented. A requirement normally contains several parts.

The defined approach requirement states the outcome that must be achieved. This is the normative statement. The customized approach objective states the security goal in technology-neutral terms when an entity wants to use a different method. The testing procedures describe what an assessor examines, observes, interviews, or tests to decide whether the requirement is met. Guidance explains intent and gives examples, but is informative rather than normative. Some requirements allow a targeted risk analysis as an alternative or as a supporting artifact. A few requirements carry a future effective date.

```mermaid
flowchart TD
  A["Requirement page"] --> B["Defined approach outcome"]
  A --> C["Customized approach objective"]
  A --> D["Testing procedures"]
  A --> E["Guidance"]
  A --> F["Targeted risk analysis where allowed"]
  B --> G["Evidence and assessment result"]
  C --> G
  D --> G
  E --> H["Understanding only"]
  F --> G
```

The diagram separates normative and informative material. Evidence is judged against the outcome and the testing procedures. Guidance helps an engineer understand intent, but a document that cites guidance alone does not demonstrate compliance. A targeted risk analysis is a structured document that explains how risk is evaluated when the standard permits that flexibility. It is not a general waiver.

## Key themes in version 4

Several themes run through the standard.

The first theme is flexibility. The customized approach lets an entity design its own controls when it can show that they meet the objective. This is useful for unusual environments or for new technology that the written requirement does not describe well. It shifts work to the entity, which must document the design, validate that it works, and maintain evidence. The approach is covered in [[08-Compensating-Controls-and-Customized-Approach]].

The second theme is risk-based decision making. A targeted risk analysis appears where the standard allows an organization to justify frequency or method based on its own risk. The analysis must be documented, repeatable, and reviewed. It cannot be an informal assertion that a control is inconvenient.

The third theme is stronger identity and access expectations. Multi-factor authentication is expected at more entry points than in earlier versions, and the standard discusses resistance to common attacks. Passwords and passphrases are expected to be stronger. Unique identification remains a core idea. Requirement 8 develops this topic.

The fourth theme is the modern web. E-commerce environments receive more attention, including control of scripts that run in a consumer browser. The intent is to reduce the risk of web skimming. The exact requirement language and effective dates belong to the standard.

The fifth theme is authenticated scanning and ongoing testing. The standard encourages vulnerability scans that authenticate to systems, because unauthenticated scans miss many issues. Segmentation testing and penetration testing remain important. Requirement 11 develops these topics.

The sixth theme is clarity around scope and service providers. The standard speaks to entities that can affect the security of the cardholder data environment, not only to those that store the data. This change recognizes that shared infrastructure can create risk.

## A closer look at each control objective

The first objective, secure network and systems, answers the question of where the payment environment sits. An organization cannot defend a boundary it has not drawn. This objective expects documented network architecture, controlled traffic between zones, and secure defaults on the components inside the zone. It is the foundation because every later control assumes a known set of systems.

The second objective, protect account data, answers the question of what happens to the information itself. Controls under this objective reduce the value of stolen storage. A database full of encrypted numbers is much less useful to an attacker than a database full of readable ones. The same objective covers data in transit, because a number intercepted on a network is as exposed as a number read from a disk.

The third objective, vulnerability management, recognizes that software will always contain flaws. The goal is not perfection but a managed process. Systems must be protected from malicious software, flaws must be found and fixed, and new software must be developed with security in mind. This objective links the operational team that patches servers with the development team that writes checkout code.

The fourth objective, strong access control, limits who can reach systems and data. It covers logical access through identity and authentication, and physical access through badges, locks, and device inspection. The common idea is least privilege. A person receives the access needed for the current job, no more, and loses it when the job changes.

The fifth objective, monitor and test, provides feedback. Logging records what happened. Review and alerting turn records into detection. Scanning and penetration testing find weaknesses before an attacker does. Without this objective, an organization cannot tell whether the other controls still work.

The sixth objective, policy and program, supplies governance. It makes security a managed activity rather than a collection of habits. A policy sets direction, a program assigns responsibility, training builds skill, and incident response prepares the organization to act under pressure. Third-party management also sits here, because a service provider can create risk that the organization must govern.

## How the requirement numbering works

Each of the twelve requirements has a number. Subdivide a requirement into topics, and those topics are identified below the requirement number in the official document. Assessors refer to a specific requirement and its testing procedures when they record a result. This note deliberately uses only the twelve top-level numbers and describes the topics in original words. Readers who need precise sub-requirement references should consult the official standard directly.

The numbering has a practical use beyond assessment. A control register can record which requirement each technical control supports. A change request can note which requirements might be affected. A training plan can group topics by requirement. The danger is treating a number as a complete description. Two engineers may read the same short label and implement different controls. Always read the outcome, the testing procedures, and the guidance together before designing a control.

Another subtlety is that a single requirement can contain several distinct activities. A requirement about logging may cover which events to record, how long to keep them, who reviews them, and how time is synchronized. An implementation that addresses only the first activity is incomplete. A useful planning technique is to split each requirement into a checklist of observable behaviors, then map each behavior to a system owner and an evidence source.

## What a migration from version 3.2.1 involved

An organization moving from version 3.2.1 to version 4 had to do more than rename documents. The new structure required a fresh mapping of controls to requirements. Some familiar topics moved or changed emphasis. Requirements with future dates needed a plan that spanned more than one assessment cycle. The customized approach gave teams a new option, but using it required documentation that did not exist before.

A sensible migration sequence begins with a gap review. Compare the current control set against the new objectives and note where language changed. Next, identify where the organization wants to use flexibility. A customized approach should be chosen only when the team can maintain the evidence, because it creates ongoing work. Third, update policies and procedures so that they refer to the new structure. Fourth, refresh the evidence register with version labels. Finally, brief the systems owners who will be asked for artifacts.

Organizations often discover that their old documentation assumed a flat network. Version 4 continues to emphasize segmentation and the systems that can affect the environment. A migration is therefore a good time to redraw the network diagram and the data flow diagram. Those diagrams then support scope, Requirement 1, and testing. The scoping process is described in [[05-Scope-and-Applicability]].

## Reading a requirement page as an engineer

An engineer who opens the standard to design a control should read in a particular order. Start with the outcome statement. Write down what must be true in plain language. Next, read the customized approach objective if one exists. It often states the goal in a technology-neutral way and clarifies what the requirement is really trying to achieve. Then read the testing procedures and note which artifacts an assessor will ask for. Finally, read the guidance for examples and intent.

This order prevents a common error. Engineers often read the guidance first because it is easier, then design a control that satisfies an example rather than the outcome. The example may not fit the environment. A control designed from the outcome is more likely to work and to survive a version change.

After reading, translate the requirement into a test that the engineering team can run itself. If the requirement expects a configuration to be present, write a script that checks it on every host. If it expects a process to be followed, add a step to the change ticket template. If it expects evidence over time, schedule collection. Internal testing turns annual assessment from a scramble into a review of work already done.

## Normative and supporting documents

The document library contains more than the main standard. Supporting material includes the summary of changes, implementation guidance documents, quick reference guides, program guides, and information supplements on specific topics such as scoping or e-commerce. A summary of changes is valuable during a version migration because it shows which requirements changed and which stayed the same.

A reader should treat the main standard as the source of truth. A guide may explain a concept in a friendly way, but it does not replace the normative text. Program guides describe how a validation program operates, which is a different question from what the controls require. FAQs provide short answers to narrow questions and should be checked against the current version.

## Worked example: a coverage matrix

Purpose: show how to turn the twelve requirement themes into a simple coverage register. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All values are synthetic.

```python
REQUIREMENTS = [
    (1, "Network security controls"),
    (2, "Secure configurations"),
    (3, "Protect stored account data"),
    (4, "Encryption in transit"),
    (5, "Antimalware"),
    (6, "Secure systems and software"),
    (7, "Restrict access"),
    (8, "Identify and authenticate"),
    (9, "Physical access"),
    (10, "Log and monitor"),
    (11, "Test security"),
    (12, "Information security policy")
]

EVIDENCE = {1, 2, 3, 4, 7, 8, 10, 12}

def coverage():
    for number, theme in REQUIREMENTS:
        status = "has evidence" if number in EVIDENCE else "evidence needed"
        print(f"Requirement {number:2d}: {theme:32s} {status}")

if __name__ == "__main__":
    coverage()
```

Explanation: the list holds requirement numbers and short theme labels. The set named evidence represents a synthetic subset of requirements that have artifacts. The function prints a padded line for each requirement. In a real register, the evidence set would be replaced by records that include dates, owners, and links to artifacts.

Execution: save as `coverage_matrix.py` and run `python coverage_matrix.py`. Expected output format: twelve lines, each with a requirement number, a theme, and a status phrase. Error handling: a missing evidence entry is reported as evidence needed rather than causing a failure. Security considerations: the script prints only labels and status values. Limitations: a single status flag is too simple for a real assessment, where partial implementation and compensating controls matter. Testing method: remove one number from the evidence set and confirm that its line changes status. Code validation status: NOT_TESTED.

## Architecture limits and trade-offs

The architecture is deliberate but not perfect. Grouping requirements under objectives aids memory, yet controls do not map cleanly to one objective. A firewall rule supports network security, but it also supports access control and monitoring. Teams that assign each requirement to a different owner often create gaps at the boundaries. A better approach is to assign a control owner for each system and a requirement coordinator for the assessment.

The requirement structure also creates a risk of checkbox thinking. A team may collect one artifact per requirement and declare success. Assessors test samples over a period and may ask how a control operates between assessments. A design that only works on the day of the audit is not effective. Evidence should show routine operation.

Version changes add another challenge. An organization that migrated early may still find old references in vendor documents and internal checklists. Those references can lead to testing the wrong thing. A document register with version and date fields helps keep the program current. The same register can record which version applies to each assessment period.

## Questions readers often ask

Does every requirement have a customized approach objective? No. The standard offers that flexibility where it is appropriate. A reader should check the current document rather than assume that every outcome can be met with a custom design.

Are future-dated requirements optional? No. They were published with a later effective date to allow implementation time. Once the date passed, they became part of the applicable baseline for the versions and programs that use them. The managing payment brand can confirm how a date applies to a specific entity.

Does the control objective itself get assessed? The assessment is organized around requirements. The objectives explain the logic and help a team understand why related controls belong together. An assessor records results against requirements and their testing procedures.

Can an organization follow only the requirements that apply to its data type? Scope decides applicability. An entity that does not store cardholder data may still have requirements that apply because it can affect the security of the environment. Determining scope is a separate exercise and comes before a control review.

## Common mistakes when reading the standard

A first mistake is treating the table of contents as a checklist of artifacts. The requirements describe outcomes. An artifact is useful only when it shows that an outcome is achieved. A team that creates one document per requirement without asking what the document proves will produce a large binder and little assurance.

A second mistake is reading a version summary instead of the standard. A summary of changes tells a reader what moved between versions. It does not contain the normative language needed for a decision. During a migration, read both. Use the summary to find the relevant topics and the standard to decide what applies.

A third mistake is assuming that the structure of the document mirrors the structure of the organization. It does not. A single control can serve several requirements, and one requirement can involve several teams. Assigning requirements to departments by number creates gaps at the boundaries. Assign systems to owners and outcomes to coordinators instead.

A fourth mistake is using an old copy. Copies circulate in email attachments and shared folders. A note written against a retired version can mislead an entire program. Keep one controlled copy of the standard and record its retrieval date. Remove older copies from working folders.

## Related notes

- [[06-Requirements-and-Testing-Procedures]] for defined and customized approaches in practice.
- [[08-Compensating-Controls-and-Customized-Approach]] for assessment flexibility.
- [[09-Requirement-1-Network-Security-Controls]] through [[20-Requirement-12-Information-Security-Policy]] for each requirement.
- [[02-Security-vs-Compliance]] in the Security Compliance category for the difference between a baseline and an outcome.

## Limitations of this note

This note paraphrases the architecture and does not reproduce copyrighted requirement text or testing procedure numbers. The table of objectives is a learning aid. Applicability dates, future-dated requirements, and transition rules should be confirmed in the current standard and with the managing payment brand. The current release was verified in the PCI SSC document library on the access date in the frontmatter.

The requirement themes in the table are short summaries. They are not the official titles and must not be quoted as such. For exam preparation or an assessment, use the official document and record the version. For learning and design, the summaries in this note are sufficient to find the right topic.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI DSS v4.0.1 Standard](https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Standard/PCI-DSS-v4_0_1.pdf) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI DSS Summary of Changes v4.0 to v4.0.1](https://docs-prv.pcisecuritystandards.org/PCI%20DSS/Standard/PCI-DSS-v4-0-to-v4-0-1-Summary-of-Changes-r1.pdf) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [At a Glance: PCI DSS v4.0](https://blog.pcisecuritystandards.org/at-a-glance-pci-dss-v4-0) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI DSS v4.x Resource Hub](https://blog.pcisecuritystandards.org/pci-dss-v4-0-resource-hub) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
