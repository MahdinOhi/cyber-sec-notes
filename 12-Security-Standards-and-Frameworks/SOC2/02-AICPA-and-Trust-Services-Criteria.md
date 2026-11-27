---
title: AICPA and Trust Services Criteria
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-2
  - aicpa
  - trust-services-criteria
  - common-criteria
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# AICPA and Trust Services Criteria

> [!info]+ Key idea
>
> The AICPA & CIMA publishes the Trust Services Criteria. These criteria define what a SOC 2 examination evaluates. The criteria are organized as Common Criteria plus five categories. An auditor uses them as a benchmark for control design and operation.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. I could not verify a specific Trust Services Criteria revision designation or publication year from primary sources. This note explains the criteria structure in original words. It does not assert a version label as fact.

## Introduction

Every examination needs a benchmark. A benchmark is a reference point used for comparison. In a SOC 2 examination, the benchmark is the Trust Services Criteria (TSC). The TSC state the objectives that a service organization's controls should address. The auditor compares the organization's controls against those objectives.

The TSC are published by the American Institute of Certified Public Accountants (AICPA). The AICPA works with the Chartered Institute of Management Accountants (CIMA) under the AICPA & CIMA name. These bodies develop professional standards for accountants and auditors in the United States and beyond. They also publish guidance for service organization examinations.

The criteria are not a control list. This distinction matters. A criterion states a goal. A control is a specific mechanism that helps reach the goal. For example, a criterion may call for protection against unauthorized access. A related control may require multi-factor authentication for all administrative accounts. The goal stays stable. The mechanism can vary between organizations.

Because the criteria are goals, two companies can pass the same examination with different controls. That flexibility is useful. It also means a reader must look at the system description to understand how a specific provider met the goals.

## Why a Separate Set of Criteria Exists

Financial reporting has its own control criteria. Those criteria serve investors and financial auditors. They emphasize the accuracy of financial statements. They do not fully address a hosted software platform that stores customer records.

Technology service organizations needed a different benchmark. Their customers care about security, uptime, and correct processing. They also care about confidentiality and personal data. The Trust Services Criteria were developed to meet that need. They focus on the properties of a service system rather than on financial statements alone.

The criteria also support reporting to a broad audience. A customer may not understand the provider's architecture. The customer can still understand a report that says, "the controls met the stated criteria." This shared vocabulary reduces friction between providers and customers.

## Structure of the Trust Services Criteria

The TSC have a layered structure. The diagram below shows the layers as an analytical summary.

```mermaid
flowchart TD
  A["Trust Services Criteria"] --> B["Common Criteria"]
  A --> C["Security category"]
  A --> D["Availability category"]
  A --> E["Processing Integrity category"]
  A --> F["Confidentiality category"]
  A --> G["Privacy category"]
  B --> H["Criteria apply to every engagement"]
  C --> I["Selected when promised in contracts"]
  D --> I
  E --> I
  F --> I
  G --> I
```

Read the diagram as a tree. The TSC sit at the top. The Common Criteria branch applies to every SOC 2 engagement. The five category branches are selected according to the services and promises made by the provider. Security is always selected. The other four are chosen only when relevant.

The Common Criteria address governance, risk management, control activities, information and communication, and monitoring. These areas come from a widely used internal control structure. They describe how an organization manages itself. A company that governs controls well is more likely to keep them working.

The category criteria add topic-specific goals. Security addresses unauthorized access and modification. Availability addresses promises about uptime. Processing integrity addresses correct and authorized processing. Confidentiality addresses protected information. Privacy addresses personal information and privacy notices.

> [!note]+ Optional does not mean unimportant
>
> Only security is mandatory. If a provider selects availability, the auditor tests availability criteria too. A reader should never assume a report covers categories that are absent from the scope section.

## Criteria, Points of Focus, and Controls

Three terms are easy to mix up. Separating them improves precision.

A criterion is a statement of an objective. It says what should be achieved. It does not say how. Criteria are the formal benchmark used in the examination.

A point of focus is explanatory guidance attached to a criterion. Points of focus help an auditor interpret the objective. They offer examples of the kinds of activities that might address the criterion. They are guidance, not separate mandatory requirements. A provider should not treat each point of focus as an extra checkbox.

A control is the actual policy, process, or technical mechanism put in place by the provider. Access control software, change approval forms, backup jobs, and incident runbooks are controls. Controls are what auditors test.

The relationship is therefore simple. Criteria define the destination. Points of focus clarify the route. Controls are the vehicle the organization actually uses.

Consider a fictional example. Northstar Analytics, LLC selects the security category. A criterion asks the entity to specify objectives and risks. A point of focus may mention risk identification. Northstar's control is a documented risk register reviewed twice a year by its security lead. The auditor examines the register and the review records. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

## The Revision and Publication Year Question

A careful researcher must address version uncertainty openly. During research, official AICPA article paths returned HTTP 404. That means specific pages could not be fetched and confirmed. As a result, this vault does not assert a particular TSC revision label or publication year as a verified fact.

This limitation is not a claim that no revision exists. It is a statement about what could be verified from primary sources at the time of writing. Readers should check the official AICPA & CIMA site for the current criteria. They should record the date of that check. They should also ask the auditor which criteria version the engagement used. The report itself should identify the criteria used.

> [!important]+ How to handle version claims in reports
>
> When reviewing a SOC 2 report, read the criteria statement in the report. If the report names a criteria edition, treat that as the engagement's basis. Do not infer the edition from memory. Confirm with the auditor if the statement is unclear.

This approach follows the vault rule on accuracy. It also respects copyright limits. The official text of the criteria is not reproduced here. The criteria are explained in original words.

## The Common Criteria in Original Words

The Common Criteria describe the management framework around controls. The following descriptions are paraphrases for learning. They are not official text.

The first area is control environment and governance. The organization should show a commitment to integrity and ethical values. It should assign responsibility for security and related objectives. It should define roles and report to those in charge. A board or management team should oversee the work.

The second area is communication and information. The organization should produce information that supports control objectives. It should communicate responsibilities internally and externally. Staff should know how to report problems. Customers should know what the provider promises.

The third area is risk assessment. The organization should set objectives. It should identify risks that could prevent those objectives. It should analyze the risks and decide how to respond. The response might be to reduce, accept, avoid, or share the risk. This step connects directly to [[17-SOC-2-Risk-Assessment-and-Control-Design]].

The fourth area is monitoring. The organization should evaluate whether controls are working. It should communicate deficiencies. It should track remediation. Monitoring turns a one-time design into a living program.

The fifth area covers control activities. The organization should select and develop controls that address risks. It should deploy those controls through policies and procedures. This is where technology controls and manual reviews live.

These areas are not unique to SOC 2. Similar ideas appear in many internal control frameworks. That overlap helps organizations reuse work across frameworks. It does not create automatic equivalence. See [[06-Common-Criteria-Overview]].

## The Five Categories in Original Words

Security is the foundation category. It addresses protection of the system against unauthorized access, use, and modification. It includes logical access, network controls, and detection. It is selected for every SOC 2 engagement. See [[07-Security-Criterion]].

Availability addresses whether the system is available for use as promised or committed. The promise may appear in a service level agreement. The auditor evaluates how the organization monitors uptime, handles capacity, and recovers from failure. See [[08-Availability-Criterion]].

Processing integrity addresses whether system processing is complete, valid, accurate, timely, and authorized. It matters most when the service performs calculations or transactions. A billing platform is a clear example. See [[09-Processing-Integrity-Criterion]].

Confidentiality addresses information designated as confidential. The organization should identify that information and protect it according to promises. Encryption, access restrictions, and secure disposal are typical mechanisms. See [[10-Confidentiality-Criterion]].

Privacy addresses personal information. The organization should manage collection, use, retention, disclosure, and disposal according to its privacy notice and criteria. Consent and data subject requests are common topics. See [[11-Privacy-Criterion]].

## Selecting Categories for an Engagement

Category selection is a scoping decision. The provider chooses which categories the auditor will evaluate. The choice should reflect actual commitments and customer needs.

A provider should start by reading its contracts. If the contract promises 99.9 percent uptime, availability belongs in scope. If the contract promises to keep customer data secret, confidentiality belongs in scope. If the service processes personal data under a privacy notice, privacy belongs in scope. If the service calculates invoices, processing integrity belongs in scope.

The provider should also consider customer requests. A customer may require evidence about availability even if the contract is vague. Adding a category increases work. It also increases the value of the report for that customer.

The provider must not select a category it cannot support. The auditor will test the selected criteria. A weak category creates an exception. An exception may be more damaging than simply excluding the category, provided the exclusion is honest and clear. See [[16-SOC-2-Scope-and-System-Description]].

> [!warning]+ Do not overstate scope
>
> A provider must never claim a category is in scope when the report excludes it. A reader should verify the scope section directly. Misrepresentation damages trust and may create contract problems.

## How Auditors Use the Criteria

The auditor uses the criteria to plan tests. For each selected criterion, the auditor identifies relevant controls. The auditor then designs procedures to evaluate those controls.

In a Type 1 engagement, the auditor checks design. The question is whether the controls, if operated, would address the criterion. The auditor also confirms that the controls were placed in operation at a specific date.

In a Type 2 engagement, the auditor checks operation. The auditor selects samples and inspects evidence. A sample is a subset of items chosen for testing. Evidence might include approval records, access reports, or ticket histories. The auditor concludes whether the control operated effectively during the period. See [[14-Type-I-vs-Type-II-Comparison]].

The auditor does not certify the criteria themselves. The auditor reports on the service organization's controls against the criteria. That distinction is subtle but important. The benchmark is stable. The subject of the opinion is the provider's controls.

## Practical Example With Fictional Data

Northstar Analytics, LLC prepares for its first SOC 2 examination. It selects security and availability. It does not select processing integrity because its platform does not perform financial calculations. It does not select privacy because it acts only on customer instructions and makes no independent privacy promises.

The security lead maps each Common Criterion to a named internal control. For the risk criterion, the control is a risk register review. For the monitoring criterion, the control is a monthly control-owner meeting. For availability, the control is uptime monitoring with alerts and a documented incident path.

A fictional auditor, Harbor Assurance Group, LLP, reviews the mapping. The auditor asks for the risk register and the meeting minutes. The auditor selects a sample of months. This shows how criteria become testable work. It also shows why evidence must exist before the audit starts.

## Common Mistakes and Misconceptions

The first mistake is treating criteria as a checklist of tools. Buying a security product does not satisfy a criterion by itself. The product must be configured, operated, and evidenced.

The second mistake is copying another company's control matrix. Controls must fit the system. A control that works for a payment processor may not fit an analytics platform. See [[21-SOC-2-Control-Matrix]].

The third mistake is ignoring points of focus. Points of focus explain intent. Reading them helps the organization design meaningful controls. Ignoring them leads to shallow compliance.

The fourth mistake is confusing criteria with laws. The TSC are professional criteria. They are not a law. A company may still have legal duties under privacy or contract law. Meeting the TSC does not remove those duties.

The fifth mistake is asserting a specific criteria revision without verification. This vault deliberately avoids that claim. Readers should verify the edition from the official source or the report.

## Relationship to Other Frameworks

The Common Criteria resemble the internal control structure used in many governance systems. NIST SP 800-53 Rev. 5 provides a catalog of security and privacy controls. A provider can use that catalog to design controls that later map to TSC objectives. NIST Cybersecurity Framework 2.0 functions can organize the control program. CIS Controls version 8.1 can supply a practical baseline.

These frameworks are tools for building controls. They are not substitutes for the SOC 2 examination. The examination still evaluates the provider's controls against the TSC. Mapping between frameworks is an analytical activity. It should be labeled as interpretation, not as official equivalence.

## How Points of Focus Guide Control Design

Points of focus often confuse new learners. They look like extra requirements. They are better understood as interpretive help. A criterion states a goal in general terms. A point of focus describes the kinds of activity that usually address that goal.

Consider the goal of identifying risk. The criterion asks the organization to set objectives and analyze what could block them. A point of focus may mention internal and external factors. Another may mention the need to consider fraud or technology changes. These hints help a control owner design a workshop agenda. They do not create a separate test for each phrase.

A practical design method follows three steps. First, write the criterion in plain language. Second, read the related points of focus and list the activities they suggest. Third, choose controls that fit the system. Record why each control was chosen. That record helps during the engagement.

The method prevents shallow compliance. A team that treats points of focus as checkboxes may collect documents without addressing the goal. A team that reads them as guidance builds controls with intent.

Auditors use points of focus to calibrate judgment. Two engagements may use different controls for the same criterion. Both can be suitable. The points help explain why.

This note does not list official points of focus. That text belongs to the official material. It also avoids version claims that could not be verified. The practical method above works regardless of edition.

## Building a Criteria Map for a Small System

A small provider can build a criteria map in one afternoon. The exercise reveals gaps early. It also gives the auditor a clear starting point.

Start with a blank table. In the first column, write the Common Criteria areas. In the second column, write the categories in scope. Security always appears. Add availability, processing integrity, confidentiality, and privacy only when commitments support them.

In the third column, write the control that addresses each row. In the fourth column, write the owner. In the fifth column, write the evidence. A blank cell is a gap.

A provider often discovers that a category was selected without controls. The right response is to add controls or remove the category. Removing a category is honest when the service makes no such promise. Keeping an unsupported category creates an exception.

The map should stay short. A small system may need twenty controls. A large system may need more. The goal is coverage, not volume.

Review the map with the people who perform the controls. A control that looks good on paper may be impractical. The performer can explain what record they actually create. That record should become the evidence named in the map.

The map is not the control matrix. The criteria map works at a high level. The control matrix adds risks, identifiers, and test methods. Both are useful. See [[21-SOC-2-Control-Matrix]].

## Limitations

This note explains structure and intent. It does not reproduce official criteria text. It does not assert an unverified revision label. It does not provide legal advice. It uses fictional organizations. Readers should consult the official AICPA & CIMA material and their auditor for engagement-specific questions. See [[20-SOC-2-Limitations]].

## Summary

The AICPA & CIMA publishes the Trust Services Criteria. The TSC are the benchmark for SOC 2 examinations. They consist of Common Criteria plus five categories. Security is mandatory. Availability, processing integrity, confidentiality, and privacy are selected when relevant. Criteria are goals. Points of focus are guidance. Controls are the mechanisms an organization uses. Official article paths returned 404 during research, so revision and year claims are not asserted. The criteria are explained here in original words.

## Common Criteria Areas in More Depth

The five Common Criteria areas deserve closer study. Each area produces evidence that the auditor may sample. Understanding the evidence helps a provider prepare.

The control environment produces governance records. Examples include an approved control matrix, named control owners, a code of conduct, and leadership review minutes. The auditor may ask who owns the security program. A clear answer with supporting records shows a functioning environment.

Communication and information produces policy and training records. Examples include published policies, acknowledgement records, and a concern reporting channel. The auditor may ask how staff learn about a new rule. A training record with a date is a direct answer.

Risk assessment produces the risk register and review minutes. The auditor may trace one risk from identification to response. A register with dated reviews is stronger than a static list. The register should reflect the system in the report.

Control activities produce procedure documents and operation records. Examples include access approvals, change tickets, and reconciliation logs. The auditor samples operation records in a Type 2 engagement.

Monitoring produces meeting minutes, dashboards, and deficiency records. The auditor may ask how a deficiency was found and closed. Evidence of verification matters most.

These areas are not separate departments. A small provider may have one person performing several roles. The audit does not require organizational size. It requires clear duties and reliable records.

The areas also interact. Risk assessment identifies a gap. Control activities address it. Monitoring finds that the control slipped. The finding feeds back into risk assessment. This loop is the practical meaning of a management system. See [[06-Common-Criteria-Overview]].

## Criteria Version Control in Practice

Version uncertainty deserves a practical response. A provider should not guess which criteria edition applies. The engagement agreement and the report should state the basis. The reviewer should read that statement directly.

A provider can keep a simple version register. The register records the criteria basis used for each examination, the report period, and the source of the statement. It also records the date the provider checked the official site. This habit prevents later confusion.

A customer should do the same. When a report arrives, record the criteria statement in the review memo. If the statement is unclear, ask the provider. Ask the auditor only if the provider cannot answer. A clear answer protects both sides.

Comparing reports across years requires care. A change in criteria basis may explain a change in control descriptions. The change is not automatically a weakness. It may reflect an updated benchmark. A reviewer should note the change and seek an explanation.

This vault deliberately avoids naming a revision or year as verified. That choice is not a claim that no edition exists. It is a record of what could be confirmed from primary sources. Readers should repeat the check at the time of use.

Copyright limits also shape this note. The official criteria text is not reproduced. Explanations are written in original words. A learner can understand the structure without copying protected material. That approach keeps the vault accurate and lawful.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
