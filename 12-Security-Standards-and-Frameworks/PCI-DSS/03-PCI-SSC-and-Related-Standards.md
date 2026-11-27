---
title: PCI SSC and Related Standards
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - pci-ssc
  - p2pe
  - secure-slc
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Standards Overview
  - PCI SSC document library
---

# PCI SSC and Related Standards

PCI DSS is one document in a family of payment security standards. This note explains who writes the standards, how the programs are run, and how PCI DSS differs from point-to-point encryption, secure software lifecycle, and the other standards that a reader may encounter. Understanding the family prevents a common error: assuming that a product validation replaces the obligations of the entity that uses the product.

> [!info]+ Key idea
>
> The PCI Security Standards Council maintains several standards for different audiences. PCI DSS applies to entities that store, process, or transmit account data. Other standards apply to devices, software vendors, encryption solutions, and specific payment technologies.

## The role of the PCI Security Standards Council

The PCI Security Standards Council, usually written as PCI SSC, is an organization created by the major payment brands to develop and maintain payment security standards. It was established in 2006, after the brands had each published separate security programs. A shared standard reduced duplication for merchants and service providers that worked with more than one brand.

The Council performs several functions. It publishes standards and supporting documents in a public document library. It runs qualification programs for assessors and laboratories. It lists validated products and solutions. It gathers industry input through participating organizations, special interest groups, and public requests for comment. It publishes educational material and FAQs.

The Council does not usually certify a merchant as compliant. That point is important. Compliance programs are managed by payment brands, acquirers, and other entities that administer them. Those organizations decide which entities must validate, which validation artifact is required, and when it is due. A merchant normally submits evidence to its acquirer. A service provider may submit evidence to the brands and provide an attestation to its customers. The official PCI SSC pages state this division of responsibility directly.

The Council's governance includes a Board of Advisors with representatives from payment brands and other stakeholder groups. Special interest groups study specific topics such as e-commerce, point of interaction devices, and software security. A standard change usually moves through research, draft review, public comment, and publication. A major version can introduce new structures. A limited revision, such as PCI DSS v4.0.1, clarifies existing material without changing the control model. Readers should always check the date and version of a document before using it.

## The standards family at a glance

The table below lists the main standards a security practitioner encounters. The descriptions are original summaries. Exact scope and version information belongs to the official document library.

| Standard or program | Primary audience | Main purpose | How it relates to PCI DSS |
|---|---|---|---|
| PCI DSS | Merchants, processors, acquirers, issuers, service providers | Baseline controls for account data | The central standard of this module |
| PCI Point-to-Point Encryption, P2PE | Solution providers, component providers, application developers | Encrypt data from capture to a secure decryption point | A validated solution can reduce the merchant's applicable requirements |
| PCI Secure Software Lifecycle, Secure SLC | Software vendors whose products are deployed in payment environments | Security built into design, development, deployment, and maintenance | Addresses the vendor process rather than the merchant environment |
| PCI Secure Software | Software vendors and their products | Security properties of the software product itself | Complements Secure SLC |
| PCI PTS Point of Interaction | Device manufacturers and payment terminals | Security requirements for terminals and devices | Supports safe card-present acceptance |
| PCI PIN Security | Entities that process, transmit, or store PINs | Protection of personal identification numbers | Relevant to automated teller machines andPIN acceptance |
| PCI Card Production and Provisioning | Card manufacturers and personalization bureaus | Logical and physical security during card production | Upstream of the merchant environment |
| PCI 3DS Core and 3DS SDK | Providers of three-domain security components | Secure authentication for card-not-present transactions | Relevant to e-commerce fraud controls |
| MPoC, CPoC, SPoC | Developers and providers of mobile and contactless acceptance | Security for acceptance on commercial off-the-shelf devices | Alternative acceptance architectures |
| PCI Token Service Provider | Token service providers | Security for tokenization services | Supports token-based scope reduction |
| Key Management and Operations | Organizations that operate key management services | Requirements for key management processes | Supports cryptographic controls |
| PA-DSS, retired | Payment application vendors | Former standard for payment applications | Replaced by the Secure Software Framework |

> [!note]+ A retired standard still appears in old documents
>
> The Payment Application Data Security Standard is listed as retired on the official site. Older contracts and notes may still mention it. Treat those references as historical and check the current Secure Software Framework for present-day work.

## PCI DSS in detail

PCI DSS applies to entities that store, process, or transmit cardholder data or sensitive authentication data, and to entities that could affect the security of the cardholder data environment. The official page names merchants, processors, acquirers, issuers, and service providers. That audience is broad. A company that does not handle card numbers directly may still be in scope if it manages a domain controller used by the payment environment or hosts a logging platform that receives payment events.

The standard provides a baseline of technical and operational requirements. It is organized as twelve requirements under six control objectives. Validation happens through self-assessment or an independent assessment, depending on the entity and the program rules. The details are covered in [[04-PCI-DSS-v4.0.1-Architecture]], [[06-Requirements-and-Testing-Procedures]], and [[07-Compliance-Validation]].

## Point-to-Point Encryption

Point-to-point encryption, shortened to P2PE, solves a specific problem. In a card-present purchase, the card number is read by a terminal and usually travels through the merchant's network to a payment application. If the number is encrypted at the terminal and decrypted only inside the solution provider's secure environment, the merchant's systems never hold a readable number. A stolen database or a compromised server then contains ciphertext rather than account data.

The PCI P2PE standard states requirements and test procedures for P2PE solutions, components, and applications. The intended audience is the provider, not the typical merchant. A P2PE assessor evaluates the solution against the standard, and a validated solution appears in the PCI SSC listings. Merchants are encouraged to use listed solutions when selecting a provider.

The relationship to PCI DSS is often misunderstood. A merchant that uses a validated P2PE solution correctly may have fewer applicable PCI DSS requirements, because the encrypted data never enters the merchant environment. The merchant still has obligations. The terminal must be protected, the encryption path must not be tampered with, the decryption must remain with the provider, and the merchant must still manage any account data that does exist, such as masked values or tokens. A merchant cannot declare itself out of scope simply because a vendor uses the words point-to-point encryption. The solution must be validated and implemented as designed.

```mermaid
flowchart TD
  A["Card presented at terminal"] --> B["Encryption at point of capture"]
  B --> C["Merchant network carries ciphertext"]
  C --> D["Solution provider secure decryption"]
  D --> E["Authorization through network"]
  E --> F["Merchant receives approval and masked receipt"]
```

The diagram shows the boundary that matters. The merchant controls everything up to the point where ciphertext leaves its network. The solution provider controls decryption. The value of the control depends on both sides keeping that boundary intact.

## Secure Software Lifecycle and Secure Software

The Secure Software Lifecycle standard, shortened to Secure SLC, addresses software vendors. Its intended audience is vendors that develop software commonly deployed in payment environments. The standard expects security to be integrated across design, development, deployment, and maintenance so that software is secure by design and can withstand attack. A Secure SLC assessor evaluates the vendor's lifecycle processes, and qualified vendors appear in a listing.

The PCI Secure Software Standard addresses the product itself. Together the two documents form the Software Security Framework. Secure SLC looks at how the vendor works. Secure Software looks at what the vendor produces. This distinction matters when a merchant evaluates a supplier. A vendor with a strong lifecycle is more likely to produce a safe product, but the merchant still needs the product to meet the security expectations that apply to its use.

PCI DSS does not certify software vendors. A merchant that buys payment software may still need to configure it securely, patch it, restrict access to it, and include it in its inventory. A Secure SLC qualification is evidence about the vendor, not a transfer of the merchant's obligations. Requirement 6 in PCI DSS addresses secure systems and software from the merchant's side and is covered in [[14-Requirement-6-Secure-Systems-and-Software]].

## Device, PIN, and authentication standards

Several standards focus on hardware or on a narrow part of the transaction.

The PTS Point of Interaction standards cover payment terminals and other point-of-interaction devices. They address physical and logical protections such as tamper detection, key management, and secure design. A merchant that buys a validated device gains assurance that the device is built to resist attack, but the merchant must still install, configure, and maintain it correctly.

PIN Security standards address the handling of personal identification numbers. PINs are used at automated teller machines and in chip transactions. The standards cover the equipment and processes that protect the PIN from capture. A merchant operating aPIN-enabled environment should understand which party owns each part of that chain.

The PCI 3DS Core and 3DS SDK standards address three-domain security components used in card-not-present authentication. The SDK standard applies to software development kits used on consumer devices. A merchant that enables 3DS usually consumes a service from a provider that has implemented those standards.

MPoC, CPoC, and SPoC address acceptance on commercial off-the-shelf devices. MPoC covers mobile payments, CPoC covers contactless payments, and SPoC covers software-based PIN entry. Each reduces the need for dedicated hardware but moves security into software and into the device ecosystem. The standards define how that risk is managed.

## Tokenization and key management standards

Tokenization replaces an account number with a value that has no value outside its domain. The PCI Token Service Provider standard addresses organizations that provide tokenization services. A merchant that stores tokens instead of card numbers can reduce its exposure, but the token service becomes a critical dependency. The merchant must understand which tokens can be used, where, and by whom.

Key management is a recurring theme across the family. A recently published Key Management and Operations standard addresses organizations that operate key management services. Encryption, point-to-point encryption, and stored data protection all depend on keys. A product that encrypts data is only as strong as the processes that generate, distribute, rotate, and retire its keys. The practical side is developed in [[24-TLS-and-Key-Management]].

## How validation programs differ

Each standard has its own validation model. Confusing the models leads to bad evidence.

For PCI DSS, a merchant or service provider either completes a self-assessment questionnaire or undergoes an assessment led by a Qualified Security Assessor. The result is accompanied by an Attestation of Compliance. External vulnerability scans may be required from an Approved Scanning Vendor. QSAs and ASVs are qualified by the PCI SSC, but the decision about which artifact an entity must submit belongs to the payment brand or acquirer.

For P2PE, solution providers are assessed by P2PE assessors against the P2PE standard, and validated solutions appear in a listing. The merchant does not perform a P2PE assessment. The merchant checks the listing and confirms that the deployment matches the validated solution.

For Secure SLC and Secure Software, vendors are assessed by software security framework assessors. Qualified vendors and validated products appear in separate listings. The customer reads the listing rather than performing the vendor's assessment.

The Council also qualifies Internal Security Assessors, who can perform assessments within their own organization under program rules, and PCI Forensic Investigators, who investigate suspected payment card breaches. Qualified Integrators and Resellers install and configure payment systems. Recognized laboratories test devices. Each role exists because a different kind of assurance is needed.

## Worked example: a synthetic standards inventory

Purpose: demonstrate how to keep a small inventory of standards and filter it by audience. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library only. The data below is invented for learning and contains no customer information.

```python
STANDARDS = [
    {"name": "PCI DSS", "audience": "merchant-service-provider", "focus": "account data controls"},
    {"name": "PCI P2PE", "audience": "solution-provider", "focus": "encrypt at capture"},
    {"name": "PCI Secure SLC", "audience": "software-vendor", "focus": "development lifecycle"},
    {"name": "PCI PTS POI", "audience": "device-manufacturer", "focus": "terminal security"}
]

def for_audience(audience):
    return [item["name"] for item in STANDARDS if item["audience"] == audience]

if __name__ == "__main__":
    for label in ("merchant-service-provider", "solution-provider", "software-vendor"):
        print(label, "->", ", ".join(for_audience(label)))
```

Explanation: the inventory is a list of dictionaries. The filter returns only the names relevant to one audience. In a real program, the same pattern could read a JSON or YAML file and produce a report that maps each supplier to the standard that applies to it.

Execution: save as `standards_inventory.py` and run `python standards_inventory.py`. Expected output format: one line per audience, with an arrow and a comma-separated list of names. Error handling: an audience with no matches produces an empty list and an empty string. Security considerations: the example contains no secrets and performs no I/O beyond printing. Limitations: the inventory is deliberately tiny, and a real inventory needs version fields, evidence links, and review dates. Testing method: add a synthetic entry with a new audience and confirm that the filter returns it. Code validation status: NOT_TESTED.

## Choosing the right standard for a project

A practical question is which standard governs a new initiative. A simple decision method works well. Start by naming the entity and the data. If the entity stores, processes, or transmits account data, or can affect the security of the environment that does, PCI DSS applies to that entity. If the entity builds a product that encrypts card data from the point of capture, the P2PE standard applies to the solution. If the entity sells software that is commonly deployed in payment environments, the software security framework applies to the vendor and the product. If the entity manufactures a terminal, the point-of-interaction standards apply. If the entity provides a tokenization service, the token service provider standard applies.

Several standards may apply at once, and they apply to different parties. A terminal manufacturer, a P2PE solution provider, a software vendor, and a merchant can all be involved in one card-present purchase. Each has a different obligation. The merchant should not try to absorb the vendor's obligations, and the vendor should not assume that the merchant's assessment covers its product. Contracts should state who provides which evidence and who is responsible for each control boundary.

A second question is what evidence to request from a supplier. Ask for the current attestation or listing, the exact product name and version covered, the date of validation, and the scope statement. A listing for one product does not cover a different product from the same vendor. A validation from several years ago may no longer be current. An attestation that covers a service provider's corporate office may not cover the data center that handles the merchant's data. Reading the scope statement is as important as reading the title.

A third question is how to handle a supplier that has no validation. The absence of a listing does not automatically mean the supplier is unsafe, but it means the organization has no independent evidence. Compensating diligence may include a security questionnaire, a review of the supplier's policies, a penetration test report, a contractual right to audit, and closer monitoring. The governance side of this decision is covered in Requirement 12 and in [[20-Requirement-12-Information-Security-Policy]].

## A short case study

Consider a fictional retailer that sells goods online and in two shops. The shops use validated point-of-interaction terminals connected to a P2PE solution. The online checkout is hosted by the retailer's own web platform, which sends card data to a gateway. The retailer also uses a customer service platform run by a service provider.

The retailer maps the standards as follows. The shops rely on the validated terminals and P2PE solution, so the readable card number never reaches the retailer's servers. The retailer still protects the terminals, controls physical tampering, and confirms that the solution remains listed. The online platform receives card data and is firmly in PCI DSS scope. It needs secure configuration, encryption in transit, protected logging, access control, and regular testing. The gateway is a service provider, so the retailer requests its attestation and reviews the scope statement. The customer service platform may be in scope if agents can view or speak account numbers, and the contract should state how that data is handled.

This example shows why a single label such as we use a validated provider is not enough. Different parts of the same business have different boundaries. The scope exercise in [[05-Scope-and-Applicability]] is the tool that sorts them out.

## How to read a PCI SSC document

A PCI SSC document usually begins with an introduction, an audience statement, and a scope statement. Those opening sections are as important as the requirements. They say who must apply the document and which parts of a solution are covered. A reader who skips them may apply the wrong controls.

Next come normative sections, which state what must be done, and informative sections, which explain why or how. Guidance is helpful but is not itself a requirement. Test procedures describe how an assessor checks a requirement. A requirement and its testing procedure should be read together, because the requirement states the outcome and the procedure shows what evidence will be examined.

Supporting documents include summaries of changes, implementation guidance, quick reference guides, and program guides. A summary of changes is useful when moving between versions because it explains what was added, removed, or clarified. A program guide explains how a validation program operates. FAQs answer narrow questions but should not be treated as a replacement for the standard.

Readers should record the document title, version, publication date, and retrieval date in their notes. Payment security changes, and a note written against an older version can mislead. The frontmatter of this note records the retrieval date, and every reference records the same access date.

## Common misconceptions

The first misconception is that using a payment service provider removes PCI DSS obligations. Outsourcing a function does not outsource responsibility for the data or for the security of the environment. The merchant still needs to select the provider carefully, monitor it, and manage the parts of the flow it controls.

The second misconception is that a validated P2PE solution means zero scope. A validated solution reduces the data a merchant handles, but the terminals, the encryption path, and the approval flow remain part of the environment. Merchants should read the solution documentation and confirm eligibility with their acquirer.

The third misconception is that a Secure SLC listing means a software product is PCI DSS compliant. The two statements describe different things. A vendor process can be qualified while a merchant environment using the product still fails an assessment because of weak configuration or access control.

The fourth misconception is that PA-DSS is still current. The official site marks it as retired. Modern work uses the Secure Software Framework.

## Related notes

- [[01-Payment-Card-Industry-Fundamentals]] for the transaction flow and ecosystem roles.
- [[04-PCI-DSS-v4.0.1-Architecture]] for the structure of the standard.
- [[07-Compliance-Validation]] for SAQ, ROC, AOC, QSA, and ASV.
- [[08-Compensating-Controls-and-Customized-Approach]] for assessment flexibility.

## Limitations of this note

The table is a learning summary. It does not quote normative text, and it does not assert a version number for standards other than PCI DSS v4.0.1, which is verified in the PCI SSC document library on the date stated in the frontmatter. Program rules and applicability decisions belong to the payment brands and acquirers. A supplier should always confirm the current version of its own validation directly with the Council listings.

## References

- [PCI SSC Standards Overview](https://www.pcisecuritystandards.org/standards/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Point-to-Point Encryption](https://www.pcisecuritystandards.org/standards/point-to-point-encryption-p2pe/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Secure Software Lifecycle](https://www.pcisecuritystandards.org/standards/secure-software-lifecycle-secure-slc/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Secure Software](https://www.pcisecuritystandards.org/standards/secure-software/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PTS Point of Interaction](https://www.pcisecuritystandards.org/standards/pts-point-of-interaction-poi/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI 3DS Core](https://www.pcisecuritystandards.org/standards/pci-3ds-core/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Token Service Provider](https://www.pcisecuritystandards.org/standards/token-service-provider-tsp/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PA-DSS Retired](https://www.pcisecuritystandards.org/standards/pa-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
