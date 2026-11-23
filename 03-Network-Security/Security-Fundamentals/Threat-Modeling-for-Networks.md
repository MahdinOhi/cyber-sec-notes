---
title: Threat Modeling for Networks
aliases:
  - Network Threat Modeling
  - STRIDE for Networks
tags:
  - network-security
  - fundamentals
  - threat-modeling
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Threat Modeling for Networks

> [!info]+ Key idea
>
> A network threat model is a structured answer to four questions: what are we protecting, who might attack it, where does trust change, and what can go wrong at each change. It turns a general worry about "security" into a prioritised list of specific failure cases.

## Purpose and relationship to other threat models

The system security series introduces the method in [[Threat-Modeling-Fundamentals]], and the application security module applies it in [[Threat-Modeling-for-Applications]]. This note adapts the same habit of thought to networks. The difference is the unit of analysis: instead of a single program and its data flows, the model covers devices, links, protocols, zones, and the paths between them.

A network threat model is not a vulnerability scan. Scanning finds known weaknesses in known hosts. Threat modelling finds design problems before any host exists, such as "guest traffic and payment traffic share a broadcast domain" or "the management server can be reached from every user VLAN". Those problems cannot be patched away later without redesign.

> [!note+] When to model
>
> Model early, when changes are cheap, and model again whenever the architecture changes: a new site, a new vendor connection, a new wireless network, or a new cloud link. A model that is never updated becomes a misleading document. [[Network-Security-Lifecycle]] places it in the review stage.

## Step 1: identify assets

List what must be protected, then say why. Network assets include more than servers:

- Data assets: customer records, payment data, configuration files, credentials, log archives.
- Service assets: DNS, DHCP, authentication, file sharing, web services, management platforms.
- Infrastructure assets: routers, switches, firewalls, access points, links, tunnels, certificates.
- Properties: uptime of a critical service, confidentiality of a flow, integrity of a routing table, ability to attribute an action.

For each asset, record the security objective that matters. A payment flow needs confidentiality and integrity; a DNS resolver needs integrity and availability; a log archive needs integrity and retention. [[Network-Security-Objectives]] provides the vocabulary.

## Step 2: identify adversaries and assumptions

Use the actor taxonomy in [[Network-Threats]]. For each actor, state what access they start with and what they want. Common starting positions:

- Internet client with no credentials.
- Guest Wi-Fi user with internet access only.
- Authenticated employee on the staff VLAN.
- Compromised management agent with broad network visibility.
- Insider with physical access to a switch port.
- Supply-chain component inside a trusted management platform.

Write assumptions explicitly: "we assume the ISP is not on-path", "we assume the cloud provider's virtual network is honest", "we assume administrators use unique accounts". An unstated assumption is where surprises hide. The SolarWinds case in [[Network-Threats]] is a good example of an assumption (trusted management software) that turned out to be false.

## Step 3: draw trust boundaries

Use [[Network-Trust-Boundaries]] for the definition. On a diagram, mark every point where traffic crosses from one trust level to another: internet to DMZ, DMZ to internal, user VLAN to server VLAN, wireless to wired, site A to site B over a tunnel, management network to data network. Each boundary should have an owner, an enforcement point, and a rule set. A boundary with no enforcement point is an implicit trust, not a control.

## Step 4: apply STRIDE

STRIDE is a mnemonic for six categories of threat. Originating in software design, it maps cleanly to networks when the "software" is a protocol or a device behaviour.

| STRIDE category | Network interpretation | Example | Typical mitigation |
|---|---|---|---|
| Spoofing | Pretending to be a peer, server, or device | Forged source IP, rogue DHCP server, stolen certificate | 802.1X, TLS peer validation, IPsec, DHCP snooping |
| Tampering | Changing packets or control information | ARP cache poisoning, DNS record change, route injection | Authentication of protocol data, inspection, configuration integrity |
| Repudiation | Acting without attributable evidence | Attack from a shared admin account, missing flow logs | Unique identities, RADIUS accounting, NTP-synced centralized logs |
| Information disclosure | Reading traffic or metadata | Sniffing on a shared segment, DNS leakage, exposed management page | Encryption, segmentation, egress filtering |
| Denial of service | Consuming link, state, or control-plane capacity | SYN flood, DHCP starvation, routing churn | Rate limits, session limits, redundancy, QoS |
| Elevation of privilege | Gaining greater network authority | VLAN hopping, exploitation of a management interface, abuse of a privileged network agent | Port hardening, patching, least privilege on management paths |

The strength of STRIDE is that it forces consideration of categories that are easy to forget. Designers naturally think about spoofing and disclosure; repudiation and elevation of privilege are often discovered only during an incident.

## Step 5: build attack trees

An attack tree starts with a goal at the root and breaks it into OR and AND branches. The root here is "read payment data from the payment terminal's flow".

```mermaid
flowchart TD
    Goal["Goal: read payment data in transit"]
    OR1{"OR"}
    A1["Observe traffic on the local segment"]
    A2["Become an on-path device"]
    A3["Compromise the endpoint"]
    A4["Compromise a trusted management host"]

    AND1{"AND"}
    B1["Join the payment VLAN"]
    B2["Capture frames at the switch or AP"]
    AND2{"AND"}
    C1["Redirect traffic via ARP or routing"]
    C2["Relay traffic to avoid disruption"]
    AND3{"AND"}
    D1["Reach the terminal management interface"]
    D2["Authenticate with default or stolen credentials"]
    AND4{"AND"}
    E1["Compromise the management platform"]
    E2["Use its privileged network position"]

    Goal --> OR1
    OR1 --> A1
    OR1 --> A2
    OR1 --> A3
    OR1 --> A4
    A1 --> AND1
    AND1 --> B1
    AND1 --> B2
    A2 --> AND2
    AND2 --> C1
    AND2 --> C2
    A3 --> AND3
    AND3 --> D1
    AND3 --> D2
    A4 --> AND4
    AND4 --> E1
    AND4 --> E2
```

Each leaf is a candidate control point. Leaf B1 is addressed by 802.1X and port security; B2 by switch hardening and encryption; C1 by Dynamic ARP Inspection; D1 by a management VLAN; D2 by unique credentials and patching; E1 and E2 by supply-chain controls, least privilege, and egress filtering. The tree makes it clear that encrypting the flow does not address D1 or E1: an attacker who owns an endpoint or a trusted management host is inside the encryption boundary.

Attack trees also expose cost. Joining a VLAN may be trivial if a guest port exists, while compromising a management platform may require a supply-chain implant. Risk prioritisation should consider the cheapest viable leaf.

## Worked model: small office with a payment terminal

Scope: a small retail office with a payment terminal, a back-office PC, a NAS, staff Wi-Fi, guest Wi-Fi, one router, and one switch. The terminal talks to a payment processor over the internet; the back-office PC reads reports from the terminal.

Assets and objectives:

| Asset | Objective | Why |
|---|---|---|
| Payment transactions | Confidentiality, integrity | Card data and financial records |
| Terminal management interface | Authenticity, integrity | Remote configuration changes are powerful |
| Guest network separation | Availability, confidentiality | Guests must not reach business systems |
| Router and switch configuration | Integrity, availability | Their failure stops all business |

Adversaries: internet client, guest Wi-Fi user, malicious employee, compromised vendor management account.

Boundaries: internet to router; router to internal VLANs; guest VLAN to staff VLAN; staff VLAN to terminal VLAN; management interface to all devices.

STRIDE findings and decisions:

- Spoofing: a guest claims the terminal's IP. Decision: DHCP snooping and Dynamic ARP Inspection on the access switch; TLS with certificate validation to the processor.
- Tampering: a malicious employee changes the terminal's DNS resolver. Decision: restrict DNS to a controlled resolver and alert on resolver changes.
- Repudiation: changes made with a shared "admin" account. Decision: unique accounts, RADIUS accounting, NTP-synced logs.
- Information disclosure: guest captures broadcast traffic. Decision: separate VLAN, client isolation, encryption for the terminal flow.
- Denial of service: guest traffic saturates the uplink. Decision: rate limit guest VLAN, QoS priority for payment traffic.
- Elevation of privilege: vendor account can manage the router from any host. Decision: management VLAN, source-IP restriction, unique credential, session logging.

Verification: from a guest device, a scan of the terminal VLAN must fail; from the back-office PC, only the report port must be reachable; logs must show which account made each configuration change. These tests are performed in the lab with the documented `192.168.56.0/24` range.

## Enterprise scaling of the same method

An enterprise model repeats the process for each zone pair rather than for the whole network at once. A zone-to-zone matrix (see [[Security-Zones]]) lists source zone, destination zone, allowed services, identity requirement, and logging. The threat model then asks STRIDE questions for each row. A payment zone to database row will have different threats from a guest zone to internet row.

The model must also include implicit trust between sites, cloud workloads, and third parties. A site-to-site VPN extends a trust boundary across a provider network; the model should state whether the far site is equally trusted and what happens if it is compromised. [[Zero-Trust-Architecture]] is the design response to the observation that location-based trust is a weak assumption.

## Model versus implementation

A threat model is a design artefact. It can be internally consistent and still be wrong about the running network. Common gaps include an ACL that does not match the matrix, a device that was added after the model was written, or a management path that was never documented. Treat verification as part of modelling: use `show vlan brief`, `show ip interface brief`, `ip route show`, and authorised scans from each vantage point to confirm that the modelled boundaries exist. [[Network-Security-Assessment]] formalises that evidence gathering.

## References

- "Threat Modeling Fundamentals" and "Threat Modeling for Applications" — vault companion series, `02-System-Security/`, 2026. Local notes. Accessed 2026-11-23.
- "Threat Modeling: Designing for Security" (STRIDE method) — Adam Shostack, Wiley, 2014. https://www.wiley.com/. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Guide to Conducting Risk Assessments" (SP 800-30 Rev. 1) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-30r1. Accessed 2026-11-23.
- "MITRE ATT&CK" — MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
