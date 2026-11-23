---
title: Network Security Standards and Frameworks
aliases:
  - Security Standards for Networks
  - NIST ISO CIS PCI for Networks
tags:
  - network-security
  - fundamentals
  - standards
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Standards and Frameworks

> [!info]+ Key idea
>
> Standards and frameworks supply a shared language for objectives and controls. They do not configure a network. Use them to decide what must be achieved, map the answer to specific controls, and then verify the implementation with evidence.

## Why standards matter to a network designer

A network design has to satisfy more than technical preferences. It may need to satisfy a regulator, a customer contract, an insurer, or an internal risk appetite. Standards provide three useful things: a vocabulary, a minimum baseline, and a way to communicate assurance to others. They also prevent the common mistake of treating a favourite tool as the definition of security.

Four kinds of documents appear in practice:

- Frameworks describe outcomes and management processes, such as NIST CSF and ISO/IEC 27001.
- Catalogues of controls list specific safeguards, such as NIST SP 800-53 and CIS Controls.
- Prescriptive standards define required controls for a domain, such as PCI DSS.
- RFCs and IEEE standards define the protocols themselves, such as RFC 791 for IP or IEEE 802.1Q for VLAN tagging.

A network note should cite the document that actually supports the claim. Do not claim that a protocol behaves a certain way because a compliance framework says so; cite the RFC.

## NIST Cybersecurity Framework 2.0

NIST CSF 2.0 (published 2024) organises cybersecurity outcomes into six functions:

| Function | Meaning | Network examples |
|---|---|---|
| Govern | Establish risk management direction and policy | Zone policy ownership, change control, risk appetite |
| Identify | Understand assets, risks, and context | Asset inventory, attack surface measurement, threat model |
| Protect | Implement safeguards | Segmentation, firewall rules, 802.1X, encryption in transit |
| Detect | Discover events | IDS alerts, flow anomalies, configuration drift |
| Respond | Act on detections | Quarantine, rule changes, incident investigation |
| Recover | Restore after impact | Configuration restore, failover, credential rotation |

Govern was added in version 2.0, reflecting that security is a management responsibility. CSF also defines tiers (maturity levels) and profiles (target state versus current state). A network team can build a profile that maps each function to the notes in this module: Identify to [[Network-Attack-Surfaces]] and [[Threat-Modeling-for-Networks]], Protect to [[Network-Security-Controls]], Detect to [[Network-Monitoring]], and so on.

> [!note+] CSF is outcome-based
>
> CSF does not say "use a firewall from vendor X". It says an organisation should protect network boundaries. The design decision about which control achieves that outcome remains yours, and must be justified with the threat model.

## Key NIST special publications

| Publication | Title and date | Network relevance |
|---|---|---|
| SP 800-41 Rev. 1 | Guidelines on Firewalls and Firewall Policy, 2009 | Firewall roles, rule policy, placement, management |
| SP 800-94 | Guide to Intrusion Detection and Prevention Systems, 2007 | IDS/IPS roles, deployment, alerts, tuning |
| SP 800-207 | Zero Trust Architecture, 2020 | No implicit trust, per-session access, PDP/PEP model |
| SP 800-53 Rev. 5 | Security and Privacy Controls, 2020 | Control catalogue including access control, audit, boundary protection |
| SP 800-30 Rev. 1 | Guide to Conducting Risk Assessments, 2012 | Risk assessment method used by threat modelling |
| SP 800-61 Rev. 2 | Computer Security Incident Handling Guide, 2012 | Response and recovery phases |

[[Zero-Trust-Architecture]] is based directly on SP 800-207. [[Network-Security-Controls]] and [[Network-Security-Policies]] reflect SP 800-41 and SP 800-53. [[Network-Monitoring]] reflects SP 800-94. Dates matter: older publications remain informative but should be checked against current NIST updates before being cited as current guidance.

## ISO/IEC 27001:2022

ISO/IEC 27001:2022 is the international standard for information security management systems (ISMS), published as edition 3 in October 2022 with Amendment 1 in 2024. It specifies requirements for establishing, implementing, maintaining, and improving an ISMS using a risk-based approach. Certification to the standard is performed by accredited bodies; implementing the standard does not require certification.

For network security, ISO/IEC 27001 contributes governance rather than device configuration: risk assessment, treatment plans, defined roles, documented procedures, internal audit, and management review. The Annex A controls include topics such as network security, access control, and logging, which a network team implements through the mechanisms in this module. A useful mapping exercise is to take one Annex A control, such as security of network services, and write down the exact zone policy, device setting, and evidence that satisfy it.

## CIS Controls version 8.1

The CIS Critical Security Controls are a prioritised set of safeguards developed by the Center for Internet Security. Version 8.1 emphasises hybrid and cloud environments and supply chain management. Implementation Groups (IG1, IG2, IG3) let smaller organisations start with a feasible baseline.

Network-relevant safeguards include:

- Inventory of authorised and unauthorised devices and software, which supports [[Network-Attack-Surfaces]].
- Management of user and service accounts, supporting [[Network-Access-Control]].
- Use of multifactor authentication and unique credentials.
- Centralised logging and protection of log data, supporting [[Network-Monitoring]].
- Network monitoring and boundary defense, supporting [[Perimeter-Based-Security]] and [[Internal-Network-Security]].
- Data protection and secure configuration of devices.
- Incident response management, supporting [[Network-Security-Lifecycle]].

The Controls are maps, not implementations. Selecting "network monitoring" as a safeguard does not tell you where to place a tap; that decision comes from the architecture notes.

## PCI DSS scope

PCI DSS version 4.0.1 from the PCI Security Standards Council defines requirements for protecting cardholder data. Its scope is the cardholder data environment (CDE): systems that store, process, or transmit cardholder data, plus systems connected to them. Requirement 1 concerns network security controls, including installation and maintenance of firewalls, and restriction of traffic between untrusted networks and the CDE. Requirement 2 concerns secure configurations.

Segmentation is central to PCI scope: if payment systems are isolated from the rest of the network, the assessment scope can be reduced. But segmentation must be validated, not merely documented. A flat network where any workstation can reach the payment terminal puts that workstation in scope. [[Security-Zones]] and [[Network-Segmentation]] provide the design and implementation; [[Network-Security-Assessment]] provides the validation evidence. This is a strong practical example of the design-implementation distinction: a diagram showing a "payment zone" does not reduce scope unless traffic tests prove the boundary.

## RFCs and protocol specifications

Protocol claims are verified against the specification, not a security framework. Frequently used references in this series:

| RFC | Subject | Used for |
|---|---|---|
| RFC 791 | Internet Protocol | Addressing, TTL, fragmentation |
| RFC 793 | Transmission Control Protocol | Handshake, states, flags |
| RFC 826 | ARP | Address resolution behaviour |
| RFC 1034 / 1035 | Domain Name System | Name resolution, record types |
| RFC 1918 | Private IPv4 addresses | Lab ranges and NAT design |
| RFC 2131 | DHCP | Lease process and options |
| RFC 2865 | RADIUS | Authentication and accounting |
| RFC 3748 | EAP | Extensible authentication framework |
| RFC 4271 | BGP | Routing between autonomous systems |
| RFC 4301 | IPsec architecture | Network-layer security services |
| RFC 4949 | Internet Security Glossary | Terminology |
| RFC 7011 | IPFIX | Flow export |
| RFC 8446 | TLS 1.3 | Transport security |

IEEE 802.1Q defines VLAN tagging and IEEE 802.1X defines port-based network access control; these are standards documents rather than RFCs. Module 4 cites IEEE 802.11 for wireless.

## Using standards without cargo-culting

A practical sequence:

1. Select the applicable documents. A small office may need only a lightweight baseline; a payment processor has contractual obligations.
2. Translate each requirement into a control statement in your own words.
3. Map the statement to a design artefact and a device setting.
4. Collect evidence that the setting is active.
5. Record gaps and accept or remediate them explicitly.

Claiming compliance requires evidence for every applicable requirement. A single `show` command never proves compliance; it proves one fact about one device at one time. [[Network-Security-Assessment]] explains how to build a defensible evidence set.

## Small office and enterprise adoption

Small office: use CIS IG1-style basics as a checklist: inventory, unique accounts, MFA, patching, backups, and a firewall with default-deny inbound. Keep the mapping short and review it annually. Full ISO certification is usually disproportionate.

Enterprise: maintain a control library mapped across NIST CSF, SP 800-53, ISO/IEC 27001 Annex A, CIS Controls, and any contractual standard such as PCI DSS. Automate evidence collection where possible, perform internal audits, and prepare for external assessment. The risk is "control sprawl", where several frameworks produce overlapping requirements that nobody reconciles. A single internal control catalogue with mappings to external frameworks avoids duplication.

## Design versus implementation

Standards describe desired outcomes (design-level) and sometimes specific controls (implementation-level). Confusing the two produces two errors: writing a design that cites a framework without deciding what the network will do, and implementing a control without knowing which requirement it satisfies. [[Network-Security-Architecture]] handles the first; [[Network-Security-Policies]] handles the second. [[Network-Security-Lifecycle]] ensures both are reviewed.

## References

- "Cybersecurity Framework 2.0" — NIST, February 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements" — ISO/IEC, edition 3, 2022. https://www.iso.org/standard/82875.html. Accessed 2026-11-23.
- "CIS Critical Security Controls Version 8.1" — Center for Internet Security, current. https://www.cisecurity.org/controls/v8. Accessed 2026-11-23.
- "PCI DSS v4.0.1" — PCI Security Standards Council, current. https://www.pcisecuritystandards.org/document_library/. Accessed 2026-11-23.
- "RFC Editor" — IETF / RFC Editor, individual RFC documents listed in the table. https://www.rfc-editor.org/. Accessed 2026-11-23.
