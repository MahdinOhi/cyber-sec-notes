---
title: Zero Trust Architecture
aliases:
  - Zero Trust
  - ZTA
tags:
  - network-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Zero Trust Architecture

> [!info]+ Key idea
>
> Zero trust removes the assumption that a network location grants trust. Every access request is authenticated, authorised, and evaluated in context, and access is granted per session with continuous assessment. NIST SP 800-207 is the primary reference model.

## Definition and motivation

NIST Special Publication 800-207 defines zero trust as a set of security concepts and ideas where trust is never implicit and must be continuously evaluated. The older perimeter model assumed that everything inside the moat was trusted; the zero-trust model assumes that an attacker may already be inside. This is not a product that can be bought, but an architectural approach implemented with existing and new technologies.

The motivation is visible in the incidents discussed in [[Network-Threats]]: a trusted management platform, stolen valid credentials, or an infected laptop behind the firewall all bypass a location-based boundary. If the network position of a request is not evidence of safety, then the decision must be based on identity, device state, and policy. [[Network-Trust-Boundaries]] explains the implicit-trust problem that zero trust attacks directly.

## The tenets of zero trust

NIST SP 800-207 lists tenets that state the goals of a zero-trust architecture. Paraphrased for a learner:

1. All data sources and computing services are treated as resources, including devices, applications, and data stores.
2. All communication is secured regardless of network location; physical or virtual location is not a trust signal.
3. Access to an individual resource is granted per session, not as persistent network-wide access.
4. Access decisions use client identity, the application or service, and requesting device state, subject to policy.
5. Policy is dynamic and derived from as much context as practical, including threat intelligence and observed behaviour.
6. Authentication and authorisation happen before access, and are continuously evaluated during the session.
7. The organisation monitors and measures the integrity and security posture of all assets.
8. The architecture assumes breach: minimise blast radius, segment access, and make lateral movement difficult.
9. Logging, monitoring, and analytics are prioritised; they are the feedback loop that makes continuous evaluation possible.

These tenets are goals, not a checklist of products. An organisation can satisfy them partially, and the architecture should state honestly which are in place.

## Core components

| Component | Role | Example in a lab or enterprise |
|---|---|---|
| Subject | The entity requesting access | A user, a device, or a service account |
| Resource | The thing being accessed | An application, database, or file share |
| Policy Decision Point (PDP) | Decides whether access is allowed | Policy engine with identity and posture inputs |
| Policy Enforcement Point (PEP) | Enforces the decision on the data path | Gateway, proxy, or host agent |
| Policy Administrator | Configures and manages the PEP based on PDP decisions | Control plane service |
| Trust engine / identity system | Supplies identity, device health, and contextual signals | Directory, MFA, endpoint management, threat intelligence |
| Telemetry and logging | Records decisions and behaviour for continuous evaluation | SIEM, flow collector, endpoint logs |

The separation of decision from enforcement is important. The PDP is the brain; the PEP is the gate. A single gateway that makes and enforces its own decisions is simpler but harder to scale consistently. Module 3's [[Zero-Trust-Network-Architecture]] develops the deployment detail; this note stays at the concept level.

## Access flow

```mermaid
flowchart TD
    Subject["Subject: user or device<br/>requests a resource"]
    PEP["PEP: gateway or agent<br/>intercepts request"]
    PDP["PDP: policy engine<br/>evaluates identity, device state, context"]
    Identity["Identity provider<br/>MFA and account state"]
    Posture["Device posture<br/>patch level, disk encryption, certificate"]
    Intel["Threat intelligence<br/>and behaviour baseline"]
    Allow["Grant per-session access<br/>to the specific resource"]
    Deny["Deny or quarantine<br/>with logged reason"]
    Monitor["Continuous monitoring<br/>re-evaluate during session"]

    Subject --> PEP
    PEP --> PDP
    Identity --> PDP
    Posture --> PDP
    Intel --> PDP
    PDP -->|"allowed"| Allow
    PDP -->|"denied"| Deny
    Allow --> Monitor
    Monitor -.->|"context change"| PDP
    Allow -.->|"traffic to resource"| PEP
```

Key parts of the diagram: the PEP does not decide on its own; it asks the PDP. The PDP combines identity, device posture, and context rather than looking only at a source IP. Access is per session and can be revoked if monitoring detects a change. The dashed feedback arrows are what make the model "continuous" rather than a one-time login.

## Identity-centric access

In zero trust, identity replaces location as the primary subject of policy. This requires strong identity proofing and multifactor authentication, unique accounts (no shared admin credentials), device certificates, and reliable lifecycle management when people leave or roles change. The IAM-related vault domain is still empty and is referenced here as the path `11-Identity-and-Access-Management/` rather than as links; the host-side foundation is in [[Authentication-Security]].

A practical rule: a policy should be expressible as "this authenticated identity, on a device meeting these conditions, may access this resource for this session". If it can only be expressed as "anything from this subnet", the design is still perimeter-based.

## Microsegmentation and continuous verification

Microsegmentation reduces the blast radius by applying policy per workload or application tier. Instead of allowing a user VLAN to reach a server VLAN, the policy allows a specific service account on a specific host to reach a specific database port. Module 3's [[Microsegmentation]] covers the implementation. [[Network-Segmentation]] in this module provides the prerequisite structural controls.

Continuous verification means the decision is revisited during a session: device posture changes, a certificate expires, behaviour deviates from a baseline, or threat intelligence flags an address. The session can be terminated or re-authenticated. This is a significant operational change from "log in once, roam freely" and depends on reliable telemetry from [[Network-Monitoring]].

## Comparison with perimeter security

| Question | Perimeter model | Zero-trust model |
|---|---|---|
| Where is trust decided? | At the network boundary | At every resource access |
| What is trusted? | Anything inside the perimeter | Nothing implicitly |
| Scope of access | Often broad after admission | Per resource, per session |
| Lateral movement | Easy inside the zone | Constrained by policy and segmentation |
| Dependency | Firewall strength | Identity, posture, policy engine, telemetry |
| Failure mode | Perimeter bypass compromises everything | Identity or policy-plane failure can cause wide denial |

[[Perimeter-Based-Security]] describes the older model in detail. Zero trust does not remove the perimeter; it stops treating the perimeter as sufficient. Firewalls and segmentation remain necessary as enforcement points.

## Small office example

A small office cannot deploy a full PDP/PEP fabric. A pragmatic zero-trust-inspired design uses unique accounts with MFA, device certificates for Wi-Fi via 802.1X, separate VLANs with default-deny inter-VLAN rules, HTTPS-only management, and a designated admin workstation. Access to the NAS is granted to specific accounts, not to an entire subnet, and remote access requires MFA. Logs from the router and NAS are reviewed. This is not full zero trust because there is no continuous per-session re-evaluation, but it applies the key idea that identity and device state matter more than cable location.

## Enterprise example

An enterprise implements a policy engine fed by identity, MDM posture, and threat intelligence. Internal applications sit behind gateways that act as PEPs; service-to-service traffic uses mTLS with short-lived certificates; management access goes through a jump host with per-session authorisation; the payment environment is microsegmented; and behavioural analytics can revoke sessions. The design assumes any single endpoint may be compromised and ensures that compromise yields access to one resource, not the network.

The trade-offs are real: legacy protocols that cannot authenticate, applications that expect flat network access, dependence on the identity provider for availability, and significant logging volume. A migration is therefore incremental, starting with the most sensitive resources. [[Network-Security-Lifecycle]] describes how such a programme is planned and reviewed.

## Design versus implementation

A design can state "no implicit trust based on network location" while the implementation still allows any device on the staff VLAN to reach all internal applications, because the gateways were deployed only for external access. Conversely, an implementation can have excellent per-application gateways while the design grants every authenticated user access to every resource, making the technology pointless. Both sides must be checked against the tenets and against observed traffic. [[Threat-Modeling-for-Networks]] is the method for finding the design gap; [[Network-Security-Assessment]] for finding the implementation gap.

## References

- "Zero Trust Architecture" (SP 800-207) — NIST, August 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Zero Trust Architecture" concepts in the NIST Cybersecurity Framework 2.0 — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
- "Advanced Persistent Threat Compromise of Government Agencies, Critical Infrastructure, and Private Sector Organizations" (AA20-352A) — CISA, December 2020, revised April 2021. https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
