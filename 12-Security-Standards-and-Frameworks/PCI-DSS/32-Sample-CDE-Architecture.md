---
title: Sample CDE Architecture
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - architecture
  - reference-design
  - cde
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-125B
---

# Sample CDE Architecture

> [!info]+ Key idea
>
> A reference cardholder data environment architecture shows how zones, controls, data flows, and evidence fit together. It is a teaching model, not a design to copy blindly. Adapt it to real business needs and validate every boundary.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult official documents for exact requirements and applicability.

## Introduction

Architecture turns abstract requirements into concrete systems. A sample architecture gives students and practitioners a shared picture to reason about. It shows where card data enters, which zones hold which components, how traffic is controlled, and where evidence comes from.

The design in this note is fictional. It represents a mid-sized merchant with a card-not-present channel and a small number of physical terminals. All host names and addresses are synthetic. The purpose is educational: show the relationships among controls discussed in [[21-Cardholder-Data-Environment]], [[22-Network-Segmentation]], [[23-Data-Flow-Diagrams]], and [[24-TLS-and-Key-Management]].

> [!important]+ Reference designs are starting points
>
> No sample architecture is compliant by itself. Compliance depends on how the environment is implemented, operated, and evidenced. Use the model to learn, then design for the actual business.

## Business scenario

The fictional company sells goods online and in two physical stores. The e-commerce site uses a hosted payment page from a certified provider. The physical stores use point-to-point encryption terminals that encrypt card data at the reader. A decryption service sits in a protected zone and passes tokens to the order system.

The company operates a corporate network for employees, a guest wireless network, a data center with a small server estate, and a cloud account for the e-commerce front end. A managed service provider provides limited support access. The company has an acquiring bank that receives annual validation.

This scenario creates several scope questions. Does the web server that embeds the payment form belong in the CDE? Does the decryption service pull the reporting database into scope? Can the managed service provider reach the CDE? The architecture answers each question.

## High-level architecture

```mermaid
flowchart TD
    A["Internet"] --> B["Edge firewall and DDoS service"]
    B --> C["DMZ web tier"]
    C --> D["Hosted payment provider"]
    C --> E["CDE firewall"]
    E --> F["Decryption service"]
    F --> G["Token service"]
    G --> H["Order database"]
    I["Store terminals with P2PE"] --> J["CDE firewall"]
    J --> F
    K["Corporate users"] --> E
    L["Guest wireless"] --> B
    M["Managed service provider VPN"] --> N["Support gateway"]
    N --> E
    O["Management jump host"] --> P["Management zone"]
    P --> E
    P --> F
    Q["Log collector"] --> E
    R["Backup service"] --> H
```

The diagram shows several distinct zones. Internet traffic reaches a DMZ web tier through an edge firewall. The web tier connects to a hosted payment provider and, through a CDE firewall, to a decryption service. Store terminals reach the same decryption service through the CDE firewall. Corporate users and the support gateway also pass through that firewall. Guest wireless is routed to the internet only. Management access uses a dedicated jump host and management zone. Logs and backups appear as supporting services.

Notice that the order database holds tokens rather than full primary account numbers. That design choice keeps it in a supporting role. It still belongs in scope because it receives tokenized payment data from the CDE and supports processes that handle card data.

## Zone descriptions

- Edge zone. The boundary between the internet and the organization. It hosts the edge firewall, distributed denial of service protection, and the public address space.
- DMZ. A semi-trusted zone for public-facing web servers. No card data is stored here. The web tier can affect the security of the payment page, so it is security-impacting and in scope.
- CDE application zone. Hosts the decryption service and token service. Full card data exists briefly in memory. This is the core of the CDE.
- Data zone. Hosts the order database with tokens and order details. Protected by strict access rules from the application zone only.
- Management zone. Contains the jump host, configuration management, and monitoring tools. Administrators reach CDE devices through this zone.
- Corporate zone. Employee workstations and internal services. It can reach limited CDE services through the CDE firewall.
- Guest zone. Isolated wireless access routed directly to the internet.
- Support zone. A gateway for the managed service provider with multi-factor authentication and session recording.
- Logging and backup zone. Receives logs and encrypted backups from CDE systems.

## Traffic rules

Traffic between zones follows a written matrix. The matrix has five columns: source, destination, service, business reason, and approver. Any flow not listed is denied.

| Source | Destination | Service | Reason |
|---|---|---|---|
| Internet | DMZ web tier | HTTPS | Public storefront |
| DMZ web tier | Hosted payment provider | HTTPS | Payment page integration |
| DMZ web tier | Decryption service | API over TLS | Token request |
| Store terminals | Decryption service | TLS | Encrypted card data |
| Corporate zone | Order database | HTTPS | Order support, read only |
| Management zone | CDE devices | SSH and RDP | Administration |
| Support gateway | Decryption service | HTTPS | Approved support window |
| CDE devices | Log collector | Syslog over TLS | Audit records |

Guest wireless appears nowhere in the matrix. It has no approved path to the CDE.

## Controls by requirement theme

- Network security controls. Edge and CDE firewalls with default deny, documented rules, and annual review. Segmentation testing twice a year confirms the boundary.
- Secure configuration. Hardened build images for each zone, configuration standards, and change control. File integrity monitoring on CDE servers.
- Data protection. Point-to-point encryption at terminals, tokens in the order system, masked display of the last four digits, and managed encryption keys for backups.
- Transmission security. TLS on all external and cross-zone connections with current protocol versions and validated certificates.
- Malware protection. Endpoint protection on servers and workstations with regular updates and alerts forwarded to the log collector.
- Secure development. Hosted payment integration code reviewed through the secure development pipeline. No custom storage of card data.
- Access control. Role-based access, least privilege, multi-factor authentication for CDE and administrative access, and periodic access reviews.
- Physical security. Controlled data center access with badges and visitor logs. Terminals physically secured in stores.
- Logging and monitoring. Central collection, time synchronization, daily review, and defined retention. No sensitive authentication data in logs.
- Testing. Quarterly internal scans, external scans by an authorized vendor, annual penetration testing, and regular segmentation testing.
- Policy. An information security program with annual review, training, and incident response procedures.

## Evidence produced by the architecture

Every control leaves a trace. The edge and CDE firewall exports support the flow matrix. The configuration standards and build images support secure configuration. The key inventory supports encryption. Access review records support least privilege. Scan and test reports support the testing program. The log platform produces review records. These artifacts form the evidence inventory described in [[36-Compliance-Evidence-Inventory]].

## Detailed component inventory

A reference design becomes useful when each component has an entry in the inventory. The following list describes the fictional environment in operational terms.

- Edge firewall. Two devices in a high-availability pair. Enforces the default deny between the internet and the DMZ. Logs every denied connection to the collector.
- DMZ web servers. Three instances behind a load balancer. Serve the storefront and embed the provider's payment form. No card data is stored locally.
- CDE firewall. A dedicated pair separating the DMZ, corporate, store, support, and management zones from the CDE application zone. Rules are reviewed quarterly.
- Decryption service. Two application servers that receive encrypted card data from terminals, decrypt briefly in memory, and request a token. Private keys reside in a hardware security module.
- Token service. Maintains the mapping between tokens and primary account numbers. Access is restricted to the decryption service and a small operations role.
- Order database. Stores tokens, order details, and the last four digits. Encrypted at rest with keys in a managed key service. Backed up nightly.
- Store terminals. Encrypt card data at the reader using point-to-point encryption. No card data is stored on the terminal after transmission.
- Management jump host. The only approved path for administrative sessions into the CDE. Requires multi-factor authentication and records sessions.
- Log collector. Receives events over an encrypted channel from all CDE components. Stores them in an append-only repository.
- Backup service. Copies encrypted database images to a separate store with restricted access and periodic restore testing.

Each entry names an owner and a data classification. Components that store, process, or transmit account data are marked in scope. Components that can affect those systems are marked connected and in scope. Guest wireless and the public web tier are marked security-impacting where appropriate.

## A step-by-step data journey

Follow one online order through the architecture.

1. The customer browses the storefront in the DMZ. No card data is involved.
2. At checkout, the browser loads the hosted payment form directly from the provider. The card data travels from the browser to the provider over TLS and never touches the merchant web server.
3. The provider returns a token and an authorization result to the web server.
4. The web server sends the token to the decryption service through the CDE firewall over TLS.
5. The decryption service verifies the token with the token service and creates an order record.
6. The order database stores the token and the last four digits. The full primary account number is not stored by the merchant.
7. A settlement job sends a reference to the acquirer. No full card data leaves the provider.
8. Application events and administrative actions are written to the log collector.
9. Nightly backups copy the order database in encrypted form.

Now follow a store transaction. The terminal encrypts card data at the reader. The ciphertext crosses the store network and the CDE firewall to the decryption service, which obtains a token. The same downstream steps follow. Notice that the merchant never holds usable card data at rest in either path.

## Implementation sequence

Build the environment in an order that reduces risk.

1. Define the scope statement and flow matrix before buying equipment.
2. Build the management zone and jump host first, so all later administration is controlled.
3. Build the CDE firewall with default deny and add only matrix-approved rules.
4. Deploy the token and decryption services with keys in the hardware security module.
5. Deploy the order database and configure encryption at rest.
6. Configure logging and time synchronization on every CDE component.
7. Add the DMZ web tier and the hosted payment integration.
8. Connect store terminals and validate point-to-point encryption.
9. Configure corporate and support access through the firewall.
10. Run segmentation tests and scans before production traffic begins.

## Design decisions and trade-offs

- Hosting the payment page externally reduces scope but introduces a dependency on the provider and requires careful integration review.
- Using point-to-point encryption protects store traffic but places importance on the decryption service and its keys.
- Keeping corporate users out of the CDE reduces scope but requires a reliable support process for order data.
- Isolating management traffic improves security but adds a jump host that must be maintained and monitored.
- Storing tokens instead of primary account numbers reduces the number of protected stores but requires a token service dependency.

## Validation readiness walkthrough

Imagine an assessor arriving at this environment. The first request is the scope statement. The compliance owner presents the boundary and the list of in-scope components. The assessor asks why the order database is in scope even though it stores tokens. The answer is that it receives tokenized payment data from CDE services and supports authorization workflows, so it can affect CDE security.

Next the assessor asks for the data flow diagram and compares it to the observed environment. The web tier embeds a hosted payment form, so the assessor checks that no full primary account number is written locally. The tester samples a server and reviews its configuration baseline. The assessor asks for a firewall export and traces one rule from the flow matrix.

The assessor then requests scan reports, segmentation test results, access review records, and log review records. Each artifact has a date, an owner, and a reference to the requirement it supports. The evidence inventory makes the lookup fast. Finally the assessor interviews an administrator and asks how emergency access is granted. The answer matches the documented jump host process.

This walkthrough shows why architecture and evidence must agree. A beautiful diagram with no matching records is not enough.

## Monitoring and daily operations

The architecture operates with a small set of daily routines. Operations staff review the alert queue each morning. A security analyst checks failed logins, privilege changes, file integrity alerts, and firewall denies. The log platform reports any source that stopped forwarding. Certificate expiry is checked monthly with at least one renewal cycle per year.

Vulnerability scans run quarterly and after changes. The results enter the same register used for penetration test findings. Access reviews occur on a defined cadence for privileged and standard accounts. The token service and key store have their own review with rotation evidence.

Change control governs every modification to the CDE. A change request states the reason, the systems affected, the test plan using synthetic data, the approver, and the rollback. The change record links to the updated diagram or rule where applicable. This habit prevents the architecture from drifting away from its documentation.

## Failure modes

- A firewall rule added for a project and never removed.
- A new cloud account peered into the environment without updating scope.
- A debugging change that writes full card data to application logs.
- A vendor connection that terminates directly in the CDE instead of at the support gateway.
- Backup restoration into a less protected network.
- A guest wireless bridge added for a temporary event.

## Variation: service provider architecture

A service provider differs from a merchant. It may process card data for many customers and need stronger tenant isolation. Add per-customer logical separation, dedicated credentials, and customer-specific reporting. Validation obligations differ; see [[28-SAQ-ROC-and-AOC]] for the artifact distinction. The physical and logical zone model remains useful.

## Assessor questions and answers

An assessor who reviews this architecture will ask pointed questions. Preparing answers in advance improves the engagement.

- Why is the DMZ web tier in scope if it never sees a card number? Because it controls the integration with the payment page and can affect the security of the transaction.
- Why is the order database in scope if it stores tokens? Because it supports authorization workflows and receives data from CDE services, so it can affect CDE security.
- How is the decryption point protected? Keys reside in a hardware security module, access is restricted to the service identity, and administrative access requires the jump host.
- How do you know guest wireless cannot reach the CDE? Segmentation testing from a guest client is performed twice a year and after changes, and firewall logs record denied attempts.
- What happens when a vendor needs emergency access? The vendor connects through the support gateway, uses multi-factor authentication, and the session is recorded and time-limited.

Each answer points to an artifact. The architecture document, the flow matrix, the key inventory, the segmentation test report, and the support gateway logs form the chain.

## Trade-off analysis in depth

The reference design makes deliberate choices. Each choice has a cost that an organization must accept knowingly.

- Outsourced payment page. It reduces the amount of card data handled locally. The cost is dependence on provider availability and the need to review integration code carefully.
- Point-to-point encryption. It protects data from the terminal to the decryption service. The cost is the decryption service and its key management, which become critical components.
- Tokenization. It keeps full primary account numbers out of the order system. The cost is a dependency on the token service and careful handling of token API credentials.
- Dedicated management zone. It improves control over administrative access. The cost is an extra hop and a jump host that must be patched and monitored.
- Strict corporate isolation. It reduces scope. The cost is a support process that must route order questions through a controlled interface.

## Common mistakes

- Copying a reference design without validating it.
- Forgetting that the decrypting system stays in scope.
- Treating a hosted payment page as eliminating all scope.
- Omitting management, logging, and backup systems.
- Allowing broad corporate access to the CDE for convenience.
- Failing to document why each out-of-scope system is outside.

## Teaching notes

Use this reference design to practice four skills. First, identify the CDE boundary and explain why each component is inside or outside. Second, reconcile the flow matrix with the diagram and find any missing rule. Third, trace one transaction and list every system that touches payment data. Fourth, predict which evidence artifact supports each control.

A useful exercise is to break the design deliberately. Add a temporary vendor connection directly to the database zone, then ask what changes in scope and which test would detect it. Or remove the jump host and ask how administrative access would be controlled. These variations teach that architecture is a set of decisions with consequences.

## Common mistakes in detail

- Placing the decryption service in the DMZ to save a firewall.
- Allowing corporate users direct database access for reporting.
- Forgetting that backups of CDE data are CDE data.
- Terminating vendor virtual private networks inside the CDE.
- Omitting the management zone from the scope statement.
- Reusing the same key across environments.
- Treating the reference design as a compliance claim.

## Case: a change that moves the boundary

A fictional merchant adds a second e-commerce front end in a new cloud region. The team deploys it quickly and connects it to the token service through a peering link. Nobody updates the architecture document or the flow matrix.

During the next segmentation test, the tester discovers that the new cloud account can reach the CDE application zone through the peering link. The review finds that the account is in scope because it handles payment tokens and can affect CDE security. The team updates the diagram, adds the account to the asset inventory, restricts the peering routes, and documents the new flow. This case shows how a small change can move a boundary and why change control must trigger documentation updates.

## Glossary for the reference design

A zone is a network area with a common trust level. A boundary is the point where controls are enforced. A flow is a movement of data between components. A control is a safeguard that reduces risk. An artifact is a record that proves a control operates. A dependency is an external service the design relies on. A decision is a deliberate choice with a cost. Use these terms when you adapt the design so that the resulting document stays readable.

## Review questions with model answers

Why is the decryption service in scope? It decrypts card data and holds the keys. It processes account data even if only briefly.

Why is the web tier security-impacting? It controls the integration with the payment page and can affect the transaction.

Why isolate management traffic? A compromised user device could otherwise attack management interfaces of CDE devices.

Why store tokens instead of full numbers? It reduces the number of systems that hold protected data and narrows the boundary.

## A machine-readable flow example

A flow matrix can be stored as YAML so it can be validated by a script. The following synthetic entry shows the structure.

```yaml
flow_id: F-010
source: dmz_web
destination: cde_app
service: tcp/443
data_type: token
reason: token request after hosted checkout
approver: application-lead
review_date: 2026-11-27
```

Purpose: give each approved flow a stable record with an owner and a review date. Prerequisites: a YAML parser if you validate it. Dependencies: none. Installation: none. Execution: load the file with a YAML tool or script. Expected output: a parsed mapping with the eight fields. Error handling: an invalid indentation causes a parse error. Security considerations: the record describes architecture and should be access-controlled. Limitations: YAML stores intent, not evidence that the rule exists on a device. Testing method: add a second flow with a different approver and confirm both parse.

## Study checklist

Confirm that you can name the zones, trace one online order and one store transaction, and explain why the order database stays in scope. Identify one dependency introduced by each scope-reduction choice.

## Summary

A sample architecture makes the relationships among zones, controls, data, and evidence visible. Adapt it to the real business, keep the flow matrix authoritative, isolate management traffic, minimize stored card data, and prove the boundary with tests.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-125B, Secure Virtual Network Configuration](https://csrc.nist.gov/pubs/sp/800/125/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC information supplements](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [RFC 1918, Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — Internet Engineering Task Force. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
