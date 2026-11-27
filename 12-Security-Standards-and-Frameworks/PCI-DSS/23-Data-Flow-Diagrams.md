---
title: Data Flow Diagrams
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - data-flow
  - scope
  - documentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - OWASP Threat Modeling documentation
---

# Data Flow Diagrams

> [!info]+ Key idea
>
> A data flow diagram shows where cardholder data enters, where it travels, where it is stored, and where it leaves. It turns an abstract cardholder data environment boundary into a traceable picture that assessors and engineers can check.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording and applicability.

## Introduction

An organization cannot protect card data it cannot see. A data flow diagram (DFD) is the primary tool for making that visibility explicit. It maps the movement of account data through people, applications, networks, and storage. It answers four questions: where does the data come from, where does it go, what happens to it along the way, and who or what touches it.

DFDs serve several audiences. Engineers use them to find unnecessary data paths. Security teams use them to place controls. Assessors use them to confirm that the documented cardholder data environment (CDE) boundary matches reality. Incident responders use them to understand blast radius when a system is compromised. One well-maintained diagram can support all four groups.

This note focuses on DFDs for PCI DSS scope. It explains notation, construction, analysis, and maintenance. It connects to [[21-Cardholder-Data-Environment]] for the boundary and [[22-Network-Segmentation]] for the isolation controls. Mermaid syntax rules used throughout the vault apply here: quoted node labels, no semicolons, and an explanation under each diagram.

## Historical background

Data flow diagrams come from structured systems analysis in the 1970s. They were used to model software before object-oriented design became common. The notation is simple enough that non-technical stakeholders can understand it, which is why it survives. Security teams adopted DFDs for threat modeling because an attacker follows data flows. If you can draw the flow, you can ask where an attacker might intercept, modify, or redirect it.

Payment security added a specific need. PCI DSS assessments require an organization to identify where cardholder data is stored, processed, and transmitted. A network diagram alone cannot answer this because card data often moves through application logic that crosses many network segments. A DFD fills the gap. Modern guidance from multiple standards bodies treats data flow mapping as a foundation for both compliance and privacy work.

## Notation and core concepts

A DFD uses a small set of symbols. Keeping the notation small is a feature.

- External entity. A person or system outside the boundary that sends or receives data. Examples: a cardholder, an acquirer, a payment gateway, a shipping system.
- Process. A transformation of data. Examples: checkout, authorization, tokenization, settlement file generation.
- Data store. A place where data rests. Examples: a database, a queue, a log file, a backup tape.
- Data flow. An arrow showing the direction of movement. Label it with the data type and the protection applied.
- Trust boundary. A dashed line separating areas with different trust levels. In PCI DSS work this is usually the CDE boundary.

> [!important]+ Label protection, not just direction
>
> A flow labelled simply "card data" is incomplete. Write "PAN over TLS 1.2 plus" or "truncated PAN in report" so the reader can see where strong cryptography is required and where data has been de-identified.

## A sample payment data flow

The diagram below shows a typical card-not-present flow for a fictional merchant. All names are synthetic.

```mermaid
flowchart TD
    A["Cardholder browser"] -->|"PAN over TLS"| B["Checkout web server"]
    B -->|"PAN in memory"| C["Payment application"]
    C -->|"PAN over TLS"| D["Payment gateway"]
    D -->|"Authorization result"| C
    C -->|"Token and last four digits"| E["Order database"]
    C -->|"Reference number"| F["Settlement process"]
    F -->|"Batch file over SFTP"| G["Acquirer"]
    C -->|"Application events"| H["Log collector"]
    E -->|"Encrypted backup"| I["Backup store"]
    J["Support analyst"] -->|"View order"| E
```

The diagram shows a checkout web server receiving a PAN over Transport Layer Security (TLS). The payment application passes the PAN to a payment gateway and receives an authorization result. Only a token and the last four digits are written to the order database. A settlement process sends a batch file to the acquirer. Logs and backups appear as data stores because they can contain sensitive information. The support analyst is an external actor who reads order data.

Notice that the web server, payment application, order database, log collector, and backup store all touch account data or support systems that do. They sit inside the CDE. The cardholder browser and the acquirer are external entities. The payment gateway is external but connected.

## Building a DFD step by step

1. Define the scope question. Write one sentence stating what the diagram must answer. For PCI DSS it is usually "where does account data move inside our environment?"
2. List external entities. Identify every sender and receiver: customers, gateways, acquirers, vendors, internal users, and batch partners.
3. List processes. Walk the business transaction from start to finish. Include failure paths such as retries, declines, chargebacks, and refunds.
4. List data stores. Include databases, queues, caches, logs, reports, exports, and backups.
5. Draw flows in order. Start with the primary happy path, then add exception paths.
6. Label each flow with the data type and protection state. Distinguish full PAN, masked PAN, token, and sensitive authentication data.
7. Draw the trust boundary. Mark where controls change, usually at the CDE edge.
8. Check for gaps. Ask where each data store is backed up, who can read each log, and whether any flow bypasses encryption.
9. Validate with interviews. Walk the diagram with application owners and operations staff. Diagrams made in isolation are usually wrong.
10. Version and date the diagram. Record the author, reviewers, and last verification date.

> [!note]+ Keep sensitive authentication data out of the picture
>
> A DFD should never contain a real card number, track data, or verification code. Use synthetic values and describe elements by type only. The diagram is evidence, not a data store.

## Levels of detail

A single diagram that shows every system becomes unreadable. Use levels. A level zero diagram shows the whole payment transaction at a high level with only external entities and major processes. Level one diagrams decompose each major process into its internal steps. Level two diagrams appear only where risk is high, such as the path that handles full primary account numbers.

The level zero diagram for a card-not-present merchant has four external entities: the cardholder, the payment gateway, the acquirer, and the merchant support team. It has four processes: checkout, authorization, order management, and settlement. One data store holds orders and tokens. A boundary line separates merchant-controlled systems from external services.

Each level must be consistent with the one above it. Every flow crossing the level zero boundary must appear in exactly one level one diagram. When the levels disagree, the diagram set is unreliable and assessors will notice. Keep a short narrative with each level that explains what the diagram shows and what it deliberately omits.

> [!note]+ Diagram text conventions
>
> Use the same names for the same entity across all diagrams. If the level zero diagram calls a system "payment application," do not call it "checkout service" at level one without stating that they are the same component. Inconsistent naming is a common source of scope errors.

## Mapping data stores and retention

Data stores deserve special treatment because they hold risk over time. For each store in the diagram, record five attributes: the data types it contains, the protection applied, the retention period, the backup destination, and the set of principals that can read it.

- Data types. State whether the store holds full PAN, masked PAN, tokens, or sensitive authentication data. The last one should never be present.
- Protection. Record encryption at rest, access control, and any key management dependency.
- Retention. Write the business reason for keeping the data and the deletion trigger. A store with no defined retention period will accumulate data indefinitely.
- Backup. Every store has a backup somewhere. The backup inherits the same data classification and usually belongs inside the boundary.
- Readers. List user accounts, service accounts, and applications that can read the store. Include privileged administrators and reporting tools.

A store that fails any of these checks needs remediation. An unencrypted queue or a report with an unlimited retention period is a common finding during data mapping.

## Analysis techniques

A DFD becomes useful when you interrogate it. Several questions produce high-value findings.

- Where is the full PAN present? Every location is a protection requirement. Fewer locations mean less risk and less work.
- Is sensitive authentication data retained anywhere? If yes, find the logging or debugging path that captured it and remove it.
- Which flows cross the trust boundary? Each crossing needs a control: encryption, authentication, and a rule that permits only that flow.
- Are there flows the business no longer needs? Old reporting exports and unused interfaces often move card data for no reason.
- Which external entity has the most access? Third-party support connections deserve closer review.
- Where does the data rest longest? Long retention increases exposure and complicates deletion requests.

Threat modeling adds a structured lens. For each flow, ask whether an attacker could spoof the source, tamper with the content, replay the message, read it in transit, or deny service. Methods such as STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege) provide a checklist. The vault's application security material covers these methods in more depth.

## Tools and a text-based alternative

Diagrams can be drawn with Mermaid, a drawing tool, or a modeling language. Mermaid has an advantage in a Markdown vault: the source stays in version control and can be reviewed as text. Some teams prefer a dedicated modeling tool with a formal notation such as Data Flow Diagram syntax or Unified Modeling Language. Choose the tool the team will maintain.

For automated checks, a machine-readable flow register can supplement the diagram. The example below uses CSV and Python to find flows that cross the boundary without TLS. It is illustrative and NOT_TESTED.

```python
import csv
from pathlib import Path

# Synthetic flow register checker.
# Columns: id,source,destination,data_type,in_cde,encrypted
REGISTER = Path("flow_register.csv")

with REGISTER.open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

for row in rows:
    crossing = row["in_cde"].strip().lower() != row["destination_in_cde"].strip().lower()
    full_pan = row["data_type"].strip().lower() == "full_pan"
    if crossing and full_pan and row["encrypted"].strip().lower() != "yes":
        print(f"REVIEW {row['id']}: full PAN crosses boundary without TLS")
```

Purpose: flag unencrypted PAN flows across the boundary. Prerequisites: Python 3.9 or newer. Dependencies: none. Installation: none. Note that the CSV must include a `destination_in_cde` column even though it is not shown in the header comment; correct the header comment when adapting this helper. Execution: `python check_flows.py` with the CSV in the same directory. Expected output: one `REVIEW` line per unsafe flow, or no output when all flows are safe. Error handling: missing columns raise `KeyError`; add explicit validation in a production tool. Security considerations: the register describes the architecture and should be access-controlled. Limitations: the script checks labels, not packets; it cannot prove encryption is actually configured. Testing method: create synthetic rows covering safe and unsafe flows and confirm only unsafe rows print.

## Relationship to scope and validation

A DFD is one of the strongest scope artifacts. Assessors compare it to the asset inventory and to sampled system configurations. If the diagram shows a database receiving PANs but the database is not treated as in scope, the assessor will question the boundary. If the diagram omits a backup path that actually exists, the assessor may expand scope.

Validation method depends on entity role and applicable requirements, and the DFD helps determine those requirements. A service provider whose diagram shows it stores PANs for merchants needs a different validation path from a merchant whose diagram shows all card handling delegated to a hosted payment page. See [[28-SAQ-ROC-and-AOC]] for the artifact details and [[29-QSA-and-ASV]] for the assessor roles.

## Using the diagram for threat modeling

A DFD and a threat model reinforce each other. For each data flow, ask six questions drawn from the STRIDE categories.

- Spoofing. Can an attacker pretend to be the source or destination? This leads to mutual authentication requirements.
- Tampering. Can the content be changed in transit? This leads to integrity checks and TLS.
- Repudiation. Can an actor deny performing an action? This leads to logging and non-repudiation controls.
- Information disclosure. Can an unauthorized party read the flow? This leads to encryption and access control.
- Denial of service. Can the flow be flooded? This leads to rate limiting and capacity planning.
- Elevation of privilege. Can a low-privilege actor use this flow to gain more access? This leads to authorization checks.

Work through the payment flow in the earlier diagram. The browser-to-web-server flow uses TLS, which addresses tampering and disclosure. Authentication and logging address spoofing and repudiation. Rate limiting at the edge addresses denial of service. Authorization in the payment application addresses elevation of privilege. Each control now has a reason tied to a specific flow, which makes gaps easier to see.

Record the threat model findings in a register with a owner, a mitigation, and a status. Link each finding to the requirement it supports. This register becomes evidence that the design was reviewed, not merely drawn.

## Worked example: finding hidden scope

A merchant draws a level zero diagram showing card data moving from the browser to a gateway and never touching internal systems. The scope statement says the web server is outside the CDE because it only embeds a payment iframe. During validation, an interviewer mentions that the checkout application writes a transaction log containing the full primary account number for troubleshooting. The log is shipped to a central platform and archived to a backup store.

The diagram was wrong. The log and backup store process and store account data, so they enter the CDE. The team updates the diagram, adds the log platform and backup store to the inventory, applies access control and retention rules, and resubmits the scope statement. The lesson is that flow discovery must include operational byproducts such as logs, traces, and exports, not just the designed application path.

## Failure modes and maintenance

DFDs decay. Common causes include new integrations, unmanaged shadow IT, application changes that add a card field, and cloud migrations that move a data store. Countermeasures include a named owner, a change trigger in the development process, and a scheduled review tied to the assessment cycle.

Another failure mode is diagram sprawl. A single diagram that shows every system becomes unreadable. Use levels: a context diagram at level 0, a few decomposition diagrams at level 1 for major processes, and detailed diagrams only where risk is high. Explain each level in surrounding text.

A third failure mode is false precision. A diagram that claims exact protection states without evidence is misleading. Verify encryption and masking by reading configuration and sampling data, not by trusting the diagram.

## Review checklist

Use a fixed checklist when reviewing a diagram set. Consistency matters more than artistic quality.

1. Every external entity has a named owner or vendor relationship.
2. Every process has an owner and a technology implementation.
3. Every data store lists its data types, protection, retention, and backup destination.
4. Every flow names the data type and the protection state.
5. Every flow crosses a boundary only where a control exists.
6. Sensitive authentication data appears nowhere as a stored value.
7. The boundary matches the network and identity controls seen in configuration.
8. Exception and failure paths are present, including declines and retries.
9. All three levels agree on names and crossings.
10. The diagram has a version, a date, an author, and reviewers.

Print the checklist and use it in the review meeting. A checklist turns an unstructured discussion into a repeatable quality gate.

## Integration with the asset inventory

A DFD describes movement. An asset inventory describes static components. Reconciling the two produces a complete scope statement. For each component in the diagram, confirm an inventory entry exists with an owner and a classification. For each inventory entry classified as in scope, confirm the component appears in at least one diagram. Differences reveal either a missing diagram or an unnecessary scope claim.

Automate the reconciliation where possible. A machine-readable flow register can be joined to the asset register by a common identifier. The join produces three sets: systems in both, systems only in the inventory, and systems only in the diagram. Each of the last two sets needs an explanation. This technique scales better than manual comparison when the environment changes frequently.

Keep the identifiers stable. Use asset identifiers from the configuration management system rather than free-text names. Free-text names drift and break automated joins.

## Common mistakes

- Drawing only the happy path and ignoring refunds and chargebacks.
- Labelling flows without stating the data type or protection.
- Omitting logs, backups, caches, and message queues.
- Treating tokenization as if it removed the tokenization service from scope.
- Showing a boundary that does not match firewall reality.
- Including real card data as sample values.
- Never updating the diagram after a system change.

## Diagram governance and tooling

Treat diagrams as controlled documents. Store them in a version-controlled repository or a document system with review history. Require approval from both the application owner and the security owner before a change is published. Record a short change note that explains what moved and why. This history helps an assessor understand how the scope evolved.

Tool choice affects maintenance. Mermaid keeps the source in Markdown and renders inside the vault, which makes review straightforward. Dedicated modeling tools offer formal validation and role-based views but add a separate platform. Drawing tools are easy to start with but produce binary files that cannot be diffed. For a compliance program with recurring review, text-based source has a clear advantage.

Whichever tool is chosen, keep a text companion file that lists entities, processes, stores, and flows in a table. The companion is easier to search and to reconcile with the asset inventory. It also survives a tool migration.

## Handling third parties and outsourced flows

Outsourcing payment processing changes the diagram but does not erase the flows. When a merchant uses a hosted payment page, the cardholder sends data directly to the provider. The merchant's web server may still influence the page through scripts and redirects, so it remains a security-impacting component. The diagram must show that relationship explicitly rather than treating the provider as a black box.

For each third party, record what data it receives, the protection on the connection, the contract that governs the relationship, and the evidence that the provider meets its obligations. Service providers may need to supply their own compliance documentation. The merchant should keep that documentation with the diagram because assessors ask for it.

Shared responsibility is a common source of gaps. A provider may protect its platform while the merchant remains responsible for configuration, access management, and the integration code. The diagram should mark where each party's responsibility begins. A written responsibility matrix next to the diagram removes ambiguity.

## Quarterly diagram review procedure

Schedule a short review each quarter and after any material payment change. Start by comparing the diagram to the asset inventory and the flow register. Walk one real transaction from entry to settlement with the application owner and note every system it touches. Check that each data store still has the recorded protection and retention. Review the exception and failure paths, which are the most often omitted.

Record the review date, participants, differences found, and updates made. If no changes were needed, say so explicitly. A review record with no findings demonstrates that the diagram was checked rather than forgotten. Attach the record to the compliance evidence inventory so an assessor can see the maintenance history.

## Summary

A data flow diagram maps account data from entry to exit. Build it from external entities, processes, stores, and labelled flows. Use it to find unprotected paths, confirm the CDE boundary, and support validation. Keep it synthetic, versioned, and connected to change management.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC guidance documents](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [OWASP Threat Modeling](https://owasp.org/www-project-threat-dragon/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST SP 800-64 Rev. 2, Security Considerations in the System Development Life Cycle](https://csrc.nist.gov/pubs/sp/800/64/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft STRIDE threat model documentation](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) — Microsoft. Accessed 2026-11-27.
- [RFC 8446, The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — Internet Engineering Task Force. Accessed 2026-11-27.
