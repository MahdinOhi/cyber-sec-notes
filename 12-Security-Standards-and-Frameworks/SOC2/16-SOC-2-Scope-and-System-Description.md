---
title: SOC 2 Scope and System Description
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - scope
  - system-description
  - boundary
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# SOC 2 Scope and System Description

> [!info]+ Key idea
>
> Scope defines what the examination covers. The system description explains the system inside that scope. An accurate boundary protects the provider and informs the customer. A wrong boundary weakens the whole report.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Scope concepts are explained here in original words.

## Introduction

A SOC 2 report covers one system, not an entire company. The system may be a hosted platform, a processing service, or a support operation. The definition of that system is the scope.

The system description is the written explanation of the system. It appears in the report. The auditor evaluates whether it is fairly presented. The opinion refers to that description. A reader uses it to decide whether the report covers the service they buy.

Scope work happens early. It drives risk assessment, control selection, evidence collection, and testing. A mistake here is expensive to fix later.

This note explains scope and the system description in original words. It does not reproduce official standards.

## Defining the System Boundary

A system boundary is a line that separates what is examined from what is not. Everything inside is in scope. Everything outside is not.

The boundary should follow the service. If customers buy a dashboard, the boundary should include the components that deliver the dashboard. It should include the application, its data store, and the operations team. It should not include an unrelated internal tool.

A boundary may include people, processes, and technology. People include administrators and support staff. Processes include change management and incident response. Technology includes servers, networks, and software.

Boundaries can be narrow or broad. A narrow boundary is easier to manage. A broad boundary may be needed when the service depends on many components.

A boundary that is too narrow creates a false impression. A customer may believe data is covered when it is not. A boundary that is too broad creates controls the organization cannot sustain.

> [!important]+ Follow the data
>
> A practical way to draw the boundary is to follow customer data from entry to exit. Every component that stores, processes, or transmits that data deserves consideration.

## Selecting Categories in Scope

Scope includes the Trust Services Categories. Security is always selected. The other four are chosen based on commitments.

A provider should read its contracts. A promise about uptime supports availability. A promise about accurate calculations supports processing integrity. A promise to protect designated information supports confidentiality. A privacy notice supports privacy.

A provider should also consider customer expectations. A customer may require availability even if the contract is silent. Adding a category increases work. It also increases relevance.

The report should state the selected categories clearly. A reader should never guess. See [[05-SOC-1-SOC-2-and-SOC-3]].

## The Scope Diagram

The diagram below shows the elements of scope. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Service promise"] --> B["System boundary"]
  B --> C["People in scope"]
  B --> D["Processes in scope"]
  B --> E["Technology in scope"]
  A --> F["Selected categories"]
  F --> G["Security mandatory"]
  F --> H["Other categories conditional"]
  B --> I["Subservice organizations"]
  I --> J["Inclusive or carve-out"]
  B --> K["CUECs"]
  C --> L["System description"]
  D --> L
  E --> L
  F --> L
  I --> L
  K --> L
```

Read the diagram as inputs to one output. The service promise drives the boundary and the categories. The boundary contains people, processes, and technology. Subservice organizations and CUECs sit at the edge. All of these feed the system description. The description is the final written artifact.

## What the System Description Contains

A system description usually includes the following topics. The list is a practical summary, not official wording.

The system overview names the service and its purpose. It explains who uses it.

The boundary statement defines what is included and excluded. It should be specific.

The infrastructure section describes hosting, networks, and physical or cloud environments.

The software section names the main applications and components.

The people section describes roles that operate the system. It may describe governance and oversight.

The processes section describes key procedures such as change management, access management, and incident response.

The categories section states which categories are in scope and why.

The period or as-of date is stated clearly.

The subservice organization section describes vendors and the treatment method.

The CUEC section lists duties expected of customers.

The description should be readable. It is not a marketing document. It should not hide uncomfortable facts.

## Data Flow Diagrams in Scope Work

A data flow diagram (DFD) shows how data moves. DFDs help draw the boundary and explain the system.

A simple DFD uses a few symbols. An external entity is a person or system outside the boundary. A process transforms data. A data store holds data. A data flow is the path between them.

The reviewer should ask where customer data enters. The reviewer should ask where it rests. The reviewer should ask where it leaves. Each answer belongs in the description.

A DFD also reveals vendors. If data leaves for a payment processor, that processor may be a subservice organization.

> [!note]+ Diagrams are evidence
>
> A current architecture diagram and DFD support the system description. They also help the auditor plan tests. See [[06-Common-Criteria-Overview]] for communication and information.

## Subservice Organizations in Scope

A vendor may deliver part of the service. The provider must decide how to treat it.

The inclusive method treats vendor controls as part of the system. The description includes them. The auditor may test them.

The carve-out method excludes vendor controls. The description lists CSOCs instead. The reader must seek separate assurance.

The choice should be documented in the description. A reader should not have to guess whether a vendor is inside the boundary. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## CUECs in Scope

Complementary User Entity Controls appear in the description. They describe what customers must do.

A CUEC should be specific. It should name an action and a frequency. A vague CUEC is hard to assign.

The provider should derive CUECs from risk. If a risk depends on customer behavior, the response belongs with the customer. The provider should still control what it can.

The reader should treat CUECs as conditions of reliance. See [[03-Service-Organizations-and-User-Entities]].

## Scope Changes Between Periods

Systems change. A provider may migrate platforms, add features, or change vendors. A scope change affects the report.

A change should be recorded with a date and a reason. The new system description should reflect it. A reader comparing two reports should notice the change.

A bridge letter may cover the gap between periods. A bridge letter is a short statement from the auditor about control status after the report period. It is not a full report.

A provider should avoid quietly shifting scope. A silent change makes reports hard to compare.

## How the Auditor Uses Scope

The auditor uses scope to plan. The system description defines the population of controls and evidence.

If the description omits a component, the auditor may not test it. The opinion then does not cover it. This is why accuracy matters.

The auditor checks that the description matches observed reality. A mismatch may lead to a modified opinion. The auditor also checks that CUECs are appropriate.

The auditor does not redesign the system. The provider owns scope and design. The auditor evaluates them.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It sells a hosted sales dashboard to retailers.

Northstar defines its system boundary. The boundary includes the dashboard application, the customer database, the portal, the monitoring stack, and the operations team. It excludes the corporate payroll system and a public marketing site.

Northstar selects security and availability. The contract with Riverbend Retail promises 99.9 percent uptime. It also promises to protect customer sales data. It makes no processing integrity promise because the dashboard displays totals but does not calculate invoices.

A fictional data flow diagram shows customer sales files entering through the portal. The files land in the customer database. The dashboard reads from the database. Logs flow to a monitoring tool. No customer data leaves for the fictional billing vendor.

CloudPeak Hosting is a fictional cloud provider. It hosts the servers. Northstar carves it out and lists CSOCs.

Northstar lists four CUECs. Customers review access lists quarterly. Customers enable multi-factor authentication. Customers validate uploaded files. Customers report departures within one business day.

Harbor Assurance Group, LLP is the fictional auditor. It reads the description and the DFD. It confirms that the boundary matches the service. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is defining scope as the whole company. The report then becomes unmanageable and misleading.

The second mistake is excluding a component that handles customer data. The customer will notice the gap.

The third mistake is selecting categories that do not match promises. The report will not support the sales claim.

The fourth mistake is vague CUECs. They cannot be assigned or tested.

The fifth mistake is ignoring vendor treatment. A carved-out vendor still matters.

The sixth mistake is failing to disclose scope changes. Comparability suffers.

## Relationship to Other Concepts

Scope drives risk assessment. Risks are specific to the system and categories in scope. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

Scope drives the control matrix. Controls exist for in-scope criteria. See [[21-SOC-2-Control-Matrix]].

Scope drives evidence. Evidence must cover the in-scope period. See [[22-SOC-2-Evidence-Register]].

## Limitations

This note explains scope in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies. Readers should confirm scope decisions with their auditor.

## Summary

Scope defines the system and categories under examination. The system description explains the boundary, components, people, processes, CUECs, and vendors. Follow customer data to draw the boundary. Select categories from real commitments. Disclose changes between periods. An accurate description protects both provider and reader.

## Boundary Decision Scenarios

Drawing a boundary involves judgment. Several fictional scenarios show the pattern.

A provider runs a dashboard and a public marketing site. The site does not process customer data. The boundary excludes it. The description says so.

A provider uses a hosted email service to send notifications. The emails contain account links but no customer records. The service is a dependency. It may be treated as a subservice organization or described as a minor component.

A provider uses a cloud platform for servers. The platform controls physical access and hypervisor isolation. The provider carves it out and lists CSOCs.

A provider keeps customer files in an archive store. The store is rarely accessed but holds data. It belongs in the boundary.

A provider has a corporate payroll system. It does not affect the service. It is excluded.

A customer should compare these decisions with its own data flows. A component that holds customer data should not be silently excluded.

## System Description Review Checklist

A reviewer should check the following items in a draft description.

The service name matches what customers buy. The boundary names included and excluded components. The infrastructure section names hosting and networks. The software section names main applications. The people section names operating roles. The process section names key procedures. The categories section states what is in scope. The date or period is stated. Vendor treatment is clear. CUECs are listed.

A missing item should be corrected before fieldwork. The auditor uses the description to plan tests.

A customer should read the same list. It helps them decide whether the report covers the service they use.

## Data Flow Diagrams in the Report

A data flow diagram is a useful support. It shows where data enters, rests, and leaves.

A simple diagram uses four symbols. An external entity is outside the boundary. A process transforms data. A data store holds data. A flow connects them.

The diagram should match the description. A mismatch suggests the description is stale.

A reviewer should follow customer data through the diagram. Each component on the path should be inside the boundary or disclosed.

The diagram should be dated. A version history helps.

## Extended Boundary Examples

A boundary should follow the service. The following fictional examples show the reasoning.

A provider sells a dashboard. The dashboard reads from a database. A nightly job prepares the data. The boundary includes the dashboard, the database, and the job. It excludes the corporate website.

A provider sells a processing service. Customers upload files. A validation tool checks them. A reporting engine produces results. The boundary includes all three components. The billing system is excluded.

A provider sells support services. The system is a ticket platform. The boundary includes the platform and the support team's procedures. It excludes the product the tickets are about.

A customer should check the boundary against its own use. A service that stores data outside the boundary is not covered. Ask why.

## Writing the Description

A clear description uses plain language. It avoids marketing terms. It names things precisely.

Start with the service. What does it do? Who uses it?

Name the boundary. What is inside? What is outside?

Name the infrastructure. Where does it run? Who provides the hosting?

Name the software. Which applications matter?

Name the people. Which roles operate the system?

Name the processes. Which procedures matter?

Name the categories. Which are in scope and why?

Name the date or period.

Name the vendors and the treatment method.

Name the CUECs.

A description written this way is easy to audit. A description full of adjectives is not.

## Scope Changes

A provider should record every scope change. The record should name the date, the change, and the reason.

A component added to the boundary brings new controls. A component removed may affect promises. A customer should be told.

A change in categories is more serious. Adding a category means new tests. Removing one may affect a customer's decision.

A bridge letter may cover a short gap. It is not a new report.

## Questions Readers Ask

Does the report cover our data? Follow the data flow.

Does it cover the vendor we worry about? Check the treatment method.

Does it cover a category we need? Check the scope section.

Is the description current? Check the date.

Are CUECs assigned? Check your own register.

Is a component missing? Ask the provider.

Does the report assert a criteria edition from memory? No. Read the basis.

## Subservice Disclosure in the Description

A carved-out vendor appears as CSOCs. The description should name the vendor and the functions it performs.

A reader should ask whether the vendor's own report is available. A current report supports the arrangement. A stale report leaves a gap.

An inclusive vendor is described as part of the system. Its controls may be tested. The description should make this clear.

A provider should not hide a vendor behind generic wording. "A cloud provider is used" is weaker than naming the provider and the functions.

## CUEC Quality

A good CUEC names an action and a frequency. It names a role. It does not assume the customer can read minds.

A poor CUEC is vague. It creates no assignable duty.

A provider should test CUECs with customers. A duty no customer can perform is a design flaw.

## A Longer System Description Example

The following fictional text shows the style. It is an illustration, not a template.

Northstar Analytics, LLC operates a hosted sales dashboard. Retail customers upload sales files through a web portal. The platform validates the files, stores them in a customer database, and produces dashboard views. The operations team monitors the service and responds to incidents.

The system boundary includes the portal, the validation service, the customer database, the reporting engine, the monitoring tools, and the operations procedures. It excludes the company payroll system and the public marketing website.

The service runs on infrastructure provided by CloudPeak Hosting, a fictional cloud vendor. Physical access and hypervisor isolation are performed by that vendor. Northstar uses the carve-out method. The report lists complementary subservice organization controls.

Customers must review their user lists each quarter. Customers must enable multi-factor authentication for their own administrators. Customers must validate uploaded files. Customers must report departures within one business day.

The engagement covers security and availability. Security is selected because the system stores customer records. Availability is selected because the customer contract promises uptime.

This style is clear and testable. A marketing style would obscure the facts.

## Scope and Evidence

Scope sets the population for evidence. A control outside the boundary is not tested. Evidence for it is not needed for this engagement.

A component inside the boundary needs evidence. A provider should list evidence sources for each in-scope component.

A category in scope needs evidence for its criteria. A category out of scope does not.

A reader should compare the evidence discussion with the scope. A mismatch is a question.

## Scope Decisions and Contracts

A contract can pull a component into scope. If the provider promises to protect data in a particular store, that store matters to the report.

A contract can also narrow a promise. If the provider states that a feature is not covered, the customer should notice. The statement should appear in the description.

A provider should review contracts before finalizing scope. A sales promise made last year may still bind the company.

A customer should review the report before signing a renewal. A scope change since the last report may need attention.

## Data Flow Questions

Where does data enter? Where does it rest? Where does it leave? Who can reach it? What transforms it? What logs the activity?

Each question should have an answer in the description. A diagram can help. A diagram that contradicts the text is harmful.

## Summary Revisited

Scope defines the system and categories under examination. The description explains the boundary, components, people, processes, CUECs, and vendors. Follow customer data to draw the boundary. Select categories from real commitments. Disclose changes. An accurate description protects both provider and reader.

## Questions About Scope Changes

Does a new feature change scope? It may. Assess the data and promises involved.

Does a vendor change require a disclosure update? Usually yes.

Should the customer be told? Yes, when the change affects their data or commitments.

Does a bridge letter cover a major change? No. It is limited.

## More Scope Questions

Does the boundary follow customer data? Trace it.

Are categories supported by promises? Check contracts.

Are vendors disclosed? Check the treatment.

Are CUECs clear? Check the actions.

Is a change since the period recorded? Check the log.

## Summary Revisited

Scope defines the system and categories under examination. The system description explains the boundary, components, people, processes, CUECs, and vendors. Follow customer data to draw the boundary. Select categories from real commitments. Disclose changes between periods.

## Extended FAQ

Does scope include the whole company? No. It includes one system.

Who chooses categories? The provider, based on promises.

Can a customer request a category? Yes. The provider should consider it.

What is a carve-out? A method that excludes vendor controls and lists CSOCs.

What is a CUEC? A duty of the customer.

Does the description need to be exact? Yes. The opinion refers to it.

Does the report assert a criteria edition? No. Read the basis.

## More on Exclusions

An exclusion should be stated clearly. A customer should not discover it by accident.

A component that handles customer data should not be excluded silently. Either include it or explain why it is outside.

An exclusion may be acceptable when the component does not affect the service. The description should say so.

## More on CUECs

A CUEC is a condition of reliance. A customer that ignores it weakens the report's value.

A provider should keep CUECs short. Each should name one action. Long CUECs are hard to assign.

A customer should keep a register. Each CUEC needs an owner and evidence.

## More on Vendors

A vendor may be inside or outside the boundary. The report should say which.

A carved-out vendor's controls appear as CSOCs. The reader should seek separate assurance.

A vendor change should trigger review. The description should follow.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
