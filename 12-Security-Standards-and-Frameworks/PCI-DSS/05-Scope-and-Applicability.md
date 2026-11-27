---
title: Scope and Applicability
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - scope
  - cde
  - segmentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC document library
  - PCI DSS v4.0.1
---

# Scope and Applicability

Scope is the set of systems, people, and processes that an assessment covers. Getting scope right is the most important early decision in a PCI DSS program. A scope that is too small leaves risk unexamined. A scope that is too large wastes effort and makes the program hard to maintain. This note explains how scope is determined, what the cardholder data environment includes, and how segmentation changes the boundary.

> [!info]+ Key idea
>
> Scope includes every system that stores, processes, or transmits account data and every system that could affect the security of those systems. Segmentation can reduce scope only when it is real, documented, and tested.

## Who must comply

The official PCI DSS page names the intended audience as entities that store, process, or transmit cardholder data or sensitive authentication data, and entities that could affect the security of the cardholder data environment. Merchants, processors, acquirers, issuers, and service providers are named explicitly. The Council also states that the decision about whether an entity must validate compliance belongs to the organizations that manage compliance programs, such as a payment brand or acquirer.

That distinction matters. PCI SSC publishes the standard. It does not usually tell a specific shop that it must submit a report. The shop's acquirer does. The acquirer acts under payment brand rules. The size of the business and the number of transactions influence which validation path applies, but the thresholds are set by brand programs and should be confirmed with the acquirer. A reader should never guess a merchant level or a due date from memory.

Service providers have a parallel obligation. A service provider is an entity that handles account data on behalf of another entity. A hosting company, a managed service provider, a gateway, a call center, or a managed security vendor can be a service provider. Service providers validate their own compliance and give evidence to customers. The customer still remains responsible for choosing the provider and for the parts of the flow it controls.

## The three scoping questions

A practical scoping method starts with three questions.

First, where does account data exist? This question requires a data inventory. It covers databases, logs, backups, message queues, files, and temporary storage. It also covers data in transit through networks and data displayed on screens. The answer identifies the cardholder data environment.

Second, which systems connect to those locations? A connection may be a network path, a database link, an application programming interface call, a file transfer, or a shared identity system. A system that can reach the environment is a candidate for inclusion.

Third, which systems could affect the security of those locations even without a direct connection? A domain controller that authenticates users in the environment can affect it. A logging server that receives events from it can affect it. A jump host used by administrators can affect it. A monitoring platform with credentials to the environment can affect it. A backup server that stores copies of the database can affect it. These are security-impacting systems.

The third question is the one most often missed. Teams draw a network diagram, see a firewall between the payment network and the corporate network, and declare the corporate network out of scope. If a corporate administrator account can log into a payment server, the corporate network affects the security of that server. If the same credentials are reused, a compromise on the corporate side becomes a compromise of the payment side. The assessor will test that path.

## Defining the cardholder data environment

The cardholder data environment, shortened to CDE, is the set of people, processes, and technology that store, process, or transmit cardholder data or sensitive authentication data. It is not only a subnet. It includes the application that receives a card number, the database that stores a masked value, the server that writes the log, the network equipment that carries the traffic, and the administrators who maintain those systems.

A boundary is drawn around that set. Everything inside is in scope for all applicable requirements. Systems outside may still be in scope for specific requirements if they can affect the environment. The boundary must be documented in a network diagram and a data flow diagram. The diagrams should be current enough to match the production environment. A diagram from three years ago fails its purpose when a new service has been added.

```mermaid
flowchart TD
  subgraph CDE["Cardholder data environment"]
    A["Checkout application"]
    B["Payment database"]
    C["Log collector for payment events"]
    D["Payment network switch"]
  end
  E["Corporate users"] --> F["Firewall"]
  F --> D
  D --> A
  A --> B
  A --> C
  G["Gateway provider"] --> F
  H["Administrator jump host"] --> F
  F --> I["Central identity service"]
  I --> A
```

The diagram shows a CDE with four components. The checkout application writes to the database and the log collector. Network traffic passes through a switch and a firewall. The dashed idea of a boundary is represented by the subgraph. Outside systems still connect. The central identity service authenticates users inside the environment, and the jump host is the path used by administrators. Both affect security and therefore matter to scope even though they sit outside the payment subnet.

## Segmentation

Segmentation is the practice of separating networks so that traffic between zones is controlled. In a well-segmented environment, a system in the corporate network cannot reach a payment database unless a firewall rule explicitly allows it. A breach in the corporate network then does not automatically become a breach of the payment environment.

Segmentation is meaningful only when three conditions hold. The controls must be in place, they must be documented, and they must be tested. A firewall rule that exists but is not reviewed can drift. A diagram that shows a boundary that the firewall does not enforce is misleading. A test performed once and never repeated does not show that the boundary still works after changes.

The standard expects periodic testing of segmentation controls. The exact frequency and method belong to the official document and the program rules. At a practical level, a team should test from outside the environment toward critical inside addresses, confirm that unexpected paths are blocked, record the result, and repeat after significant network changes. A penetration test that assumes segmentation without testing it is not useful.

```mermaid
flowchart TD
  subgraph Before["Flat network"]
    A["Corporate laptop"] --> B["Payment server"]
    A --> C["Shared file server"]
    C --> B
  end
  subgraph After["Segmented network"]
    D["Corporate laptop"] --> E["Corporate firewall"]
    E --> F["Payment zone firewall"]
    F --> G["Payment server"]
    D --> H["Shared file server"]
    H --> F
  end
```

The first part of the diagram shows a flat network in which any device can reach the payment server. The second part shows two enforcement points. The shared file server no longer has a direct path. The payment zone firewall only allows specific traffic. The trade-off is operational complexity. Applications that used to talk directly now need documented rules and change control.

Segmentation can be implemented with physical separation, virtual local area networks, firewall rules, cloud security groups, software-defined networking, or a combination. Cloud environments often use virtual private clouds, subnets, and route tables. The principle is the same. The team must be able to show which paths are allowed and to test that the intended boundary holds.

## Strategies that reduce scope

Several design choices reduce the amount of data an organization handles.

Point-to-point encryption encrypts card data at the terminal and decrypts it inside a validated provider's environment. The merchant network carries ciphertext. A validated solution may reduce the number of applicable requirements. The merchant still protects the terminals and the encryption path. The differences are explained in [[03-PCI-SSC-and-Related-Standards]].

Tokenization replaces the account number with a token before the merchant stores it. A token service provider holds the mapping. The merchant systems then hold no readable number, which reduces exposure. The token service provider becomes a critical third party.

Hosted payment pages move the collection of account data to a payment service provider. The merchant redirects the customer and receives a confirmation. The merchant's own site can still affect the payment flow, so it may not be fully out of scope. Eligibility for a shorter self-assessment depends on the exact architecture and the program rules. Outsourcing never removes the duty to choose and monitor the provider.

Network segmentation does not remove account data but limits the number of systems that can reach it. This is the most widely applicable strategy. It reduces scope for systems that have no path to the environment and no security influence over it.

## A scoping procedure

1. Name the person responsible for scope and set a review date.
2. Build a data inventory. Record every location that stores, processes, or transmits account data.
3. Draw a network diagram that shows those locations and the paths between them.
4. Draw a data flow diagram that shows how a transaction moves from capture to authorization to storage.
5. Identify connected systems by reviewing firewall rules, database links, application integrations, and shared services.
6. Identify security-impacting systems by reviewing identity services, logging, monitoring, backup, jump hosts, and management tools.
7. Define the boundary and list the systems inside it with owners.
8. Test the boundary from outside and record the result.
9. Review scope after any significant change and at least on the program's review cycle.
10. Keep the diagrams, inventory, and test result as evidence.

The procedure is deliberately simple. Complexity enters during the interviews, because different teams often disagree about what a system does. A shared identity service may be described as corporate by one team and as payment by another. The scope owner resolves such questions by looking at actual configuration and access paths rather than at naming conventions.

## People, processes, and technology in scope

Scope is not only a technical boundary. It includes people whose actions can change the security of the environment. Developers who deploy checkout code are part of the story even if their laptops never hold a card number. They can introduce a script that reads form fields. Database administrators can export a table. Help desk staff can reset a password that grants access to a payment server. Contractors can connect a laptop to a network socket in a server room. Each of these roles needs to be considered when the organization decides which policies, training, and access controls apply.

Processes matter in the same way. A change management procedure that skips security review can weaken a firewall. An incident response process that does not include the payment team may delay a breach notification. A purchasing process that does not assess suppliers can introduce a service provider with weak controls. A backup process that copies data to an unmanaged location creates a new storage site outside the documented boundary. Scope reviews should therefore include process owners, not only network engineers.

Technology is the easiest part to list. It includes servers, terminals, network devices, databases, applications, storage arrays, cloud services, endpoints, and the management platforms that control them. A useful inventory records for each item the owner, the zone, the data it handles, the way it connects to the environment, and the date it was last reviewed. That inventory becomes the sample frame for an assessment. If an assessor selects systems to examine, the inventory is where the selection starts.

## Boundaries in practice

Three fictional scenarios show how the same ideas work in different settings.

A small shop uses a validated terminal that encrypts card data at the point of read. The terminal connects to a network that also carries point-of-sale traffic. The shop has no on-premises database of card numbers. The boundary focuses on the terminal, its network path, the router, and the people who maintain them. The shop still applies physical controls to the device and confirms that the encryption solution remains valid. The strategy reduces data exposure but does not eliminate every obligation.

A mid-sized online retailer runs its own checkout application. The application receives card data in the browser, sends it to a gateway, and stores a masked value plus a token. The web servers, application servers, database, logging platform, and identity service are all in scope. The corporate email system is out of scope unless it receives payment-related data or can change the environment. A strict boundary at the firewall between the two zones is tested from both sides.

A service provider operates a hosting platform for many merchants. Its data center, management plane, and customer-facing portal are in scope. Each customer's configuration may create additional scope inside the shared platform. The service provider validates its own environment and gives customers an attestation. A customer that enables a feature outside the attested scope must assess that feature itself.

In all three scenarios the boundary follows the data and the ability to affect its security. It does not follow the org chart. A team whose name sounds unrelated can still be in scope if it holds a credential that reaches the environment.

## How assessors review scope

An assessor begins by asking the organization to present its scope. The presentation should include the inventory, diagrams, and a short explanation of how the boundary was derived. The assessor then looks for contradictions. A database in the inventory may not appear on the diagram. A firewall rule may allow a path that the diagram says is blocked. A service named in an interview may be missing from the inventory. Contradictions are resolved by examining configuration rather than by accepting the document.

The assessor also tests. A scan from outside the environment checks whether the boundary holds. A review of administrative access checks whether corporate accounts can reach payment systems. A sample of systems is examined for evidence of the applicable requirements. The size of the sample and the exact procedure belong to the standard and to the assessor's methodology. The practical lesson for an organization is simple. The scope document should match reality, because the assessor will compare them.

A good internal practice is a quarterly scope walkthrough. The scope owner meets with the network team, the application team, and the service provider manager. They review changes since the last meeting and update the inventory and diagrams. A short record of the meeting becomes evidence that scope is maintained rather than rediscovered once a year.

## Questions and trade-offs

Should a system be included when there is doubt? Include it for the current cycle, then investigate. Over-inclusion costs some effort but avoids a miss. Removing a system without evidence is riskier than keeping it temporarily.

Is a firewall enough for segmentation? Only if its rules are correct, documented, reviewed, and tested. A firewall with an allow-all rule at the bottom does not segment anything. A rule that was added for a project and never removed can reopen a path.

Does a cloud provider's boundary count as segmentation? It can, when the customer configures it correctly and can show the rules. The provider's default separation between tenants is not a substitute for the customer's own network controls.

How often should scope be reviewed? Whenever a significant change occurs and on a defined cycle. A major migration, acquisition, or new payment channel should trigger an immediate review.

## Cloud and shared responsibility

Cloud services complicate scope but do not remove it. The provider owns the physical data center and the hypervisor. The customer owns the operating system image, application configuration, identity, network rules, storage permissions, and logging. If a cloud storage bucket contains backups of the payment database, that bucket is in scope even though the provider owns the disks.

Cloud identity creates subtle links. A single identity provider may serve both corporate and payment systems. A group that grants access to both creates a path. A cloud management console with broad permissions can change network rules around the environment. Those systems affect security and should be documented.

Service provider attestations help but do not decide the customer's scope. An attestation may cover the provider's platform and not the customer's configuration. Read the scope statement. If the customer enables a feature that the attestation does not cover, the customer owns that gap.

## Practical example: a synthetic scope classifier

Purpose: demonstrate a first-pass classification of assets from a synthetic inventory. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. The data is invented and contains no real system names.

```python
import csv
import io

ROWS = """asset,zone,handles_account_data,security_impacting
checkout-app,payment,yes,no
payment-db,payment,yes,no
log-collector,payment,yes,no
domain-controller,corporate,no,yes
jump-host,corporate,no,yes
warehouse-pc,corporate,no,no
"""

def classify(rows):
    reader = csv.DictReader(io.StringIO(rows))
    for row in reader:
        if row["handles_account_data"] == "yes":
            result = "in CDE"
        elif row["security_impacting"] == "yes":
            result = "in scope security-impacting"
        else:
            result = "out of scope candidate"
        print(f"{row['asset']:20s} {result}")

if __name__ == "__main__":
    classify(ROWS)
```

Explanation: the synthetic CSV contains four columns. An asset that handles account data is placed in the CDE. An asset that does not handle data but can affect security is marked as in scope for that reason. The remaining asset is only a candidate for exclusion, because a human must still confirm that it has no hidden path. The classifier is a reasoning aid, not an assessment tool.

Execution: save as `scope_classifier.py` and run `python scope_classifier.py`. Expected output format: one line per asset with the name padded to twenty characters and a classification phrase. Error handling: a missing column would raise a key error, so a production version should validate headers. Security considerations: the script handles only synthetic names and does not connect to systems. Limitations: real classification depends on configuration, not on a spreadsheet field. Testing method: change one asset to security-impacting and confirm that its classification changes. Code validation status: NOT_TESTED.

## Evidence, findings, and remediation

Useful scope evidence includes the data inventory, network and data flow diagrams, firewall rule exports, a list of in-scope assets with owners, segmentation test results, and minutes of scope review meetings. Evidence should show that scope was derived from the environment and not copied from last year.

Common findings are predictable. A system that stores card data is missing from the inventory. A corporate virtual local area network has unrestricted access to the payment zone. The network diagram omits a cloud service added during the year. Segmentation testing was never performed or was performed only from inside the environment. A service provider is assumed to be out of scope without an attestation. A backup copy of the payment database sits on a general file server.

Remediation begins by adding the missing system to scope and assessing it. Then remove unnecessary paths with firewall changes, disable stale accounts, and re-test. Where a system genuinely does not belong, document why and include it in the next review. Treat scope as a living artifact owned by a named person, not a document produced for an assessment.

## Related notes

- [[01-Payment-Card-Industry-Fundamentals]] for the payment flow that creates the data.
- [[04-PCI-DSS-v4.0.1-Architecture]] for the standard structure.
- [[21-Cardholder-Data-Environment]] and [[22-Network-Segmentation]] for deeper practice.
- [[09-Requirement-1-Network-Security-Controls]] for the controls that enforce the boundary.

## Scope changes and triggers

Scope should be reviewed when something changes. A new payment channel is an obvious trigger. An e-commerce site added to a shop that previously used only terminals changes the data flow and may change the validation path. A new cloud region creates new storage and new paths. An acquisition brings systems that may connect to the environment. A new managed service provider introduces a third party with possible access.

Less obvious triggers matter too. A change to the identity provider can connect a new population of users to payment systems. A new reporting tool can receive a copy of the order database. A network project can replace a firewall and accidentally remove a rule that kept two zones apart. A backup project can move copies to a new platform. Each of these can change scope without changing the payment flow.

A simple control is to add a scope question to the change template. Ask whether the change introduces account data, a new path to the environment, or a new system that affects its security. Most answers will be no. The few positive answers are the ones that need review. This question costs one line on a form and prevents the most common scope drift.

Record the outcome of each trigger review. If the scope did not change, note why. If it did, update the inventory, diagrams, and evidence register in the same work item. A scope decision that is never written down will be re-litigated at the next assessment.

## Maintaining the scope record

A scope record is easier to maintain when it is stored as structured data. A diagram gives the picture, and a table gives the detail. Keep one row per system with columns for owner, zone, data handled, connection path, and review date. Keep a separate list of allowed paths with a business reason for each. When a change request proposes a new connection, add it to the list before it is implemented. When a system is retired, remove it and note where its data went. This habit prevents the most common scope failure, which is a document that slowly stops matching the network.

## Limitations of this note

This note explains scoping concepts in original words. It does not quote the standard or decide which self-assessment form applies to a specific organization. Merchant and service provider validation levels, thresholds, and due dates are program rules set by payment brands and acquirers. The decision about whether a particular system affects the security of the environment is a judgement that depends on configuration and must be made with the assessor and the acquirer.

## References

- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Point-to-Point Encryption](https://www.pcisecuritystandards.org/standards/point-to-point-encryption-p2pe/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Token Service Provider](https://www.pcisecuritystandards.org/standards/token-service-provider-tsp/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC FAQs](https://www.pcisecuritystandards.org/faqs/) — PCI Security Standards Council. Accessed 2026-11-27.
