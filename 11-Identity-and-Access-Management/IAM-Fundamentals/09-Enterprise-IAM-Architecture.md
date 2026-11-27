---
title: Enterprise IAM Architecture
module: Identity and Access Management
category: IAM Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - iam-architecture
  - enterprise
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
  - https://www.iso.org/standard/72132.html
---

# Enterprise IAM Architecture

> [!info]+ Key idea
>
> Enterprise IAM architecture is the set of services, repositories, and flows that create identities, authenticate them, authorize access, and audit the results across an entire organization. It connects people, applications, and infrastructure through a small number of shared identity services.

## Introduction

A large organization cannot manage identity application by application. It needs a shared architecture. Enterprise IAM architecture describes the services that create identities, store them, authenticate entities, issue tokens, make access decisions, and record what happened. These services are reused by every application.

This note gives the big picture. It introduces the major components and shows how they connect. Later notes in this section examine each component: [[10-Identity-Providers-and-Service-Providers]], [[11-Directory-Services-and-Identity-Stores]], [[12-Authentication-and-Authorization-Services]], [[13-PDP-PEP-PIP-PAP]], [[14-Provisioning-and-Federation-Services]], [[15-Token-and-Session-Services]], and [[16-Audit-and-Monitoring-Systems]]. The lifecycle is described in [[17-Joiner-Mover-Leaver]] and governance in [[24-Identity-Governance-and-Administration]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials, tokens, or personal data in notes or scripts.

## Goals of an Enterprise IAM Architecture

A good architecture pursues several goals.

- Single source of truth. Identity data has one authoritative origin.
- Consistent authentication. Applications use shared identity providers rather than building their own.
- Centralized policy. Access decisions follow common rules.
- Least privilege. Entities receive only the access they need.
- Auditability. Every decision and change is recorded.
- Scalability. The architecture supports growth in users, applications, and machine identities.
- Interoperability. Standards such as SAML, OpenID Connect, OAuth 2.0, and LDAP let systems work together.

## The Enterprise IAM Architecture Diagram

The following diagram shows the major components and their relationships.

```mermaid
flowchart TD
    SRC["Authoritative sources HR and device management"] --> IG["Identity governance and provisioning"]
    IG --> DIR["Directory and identity stores"]
    IG --> IDP["Identity provider"]
    DIR --> IDP
    USER["User or workload"] --> IDP
    IDP --> TOK["Token and session services"]
    TOK --> APP["Application service provider"]
    PEP["Policy enforcement point"] --> PDP["Policy decision point"]
    PDP --> PIP["Policy information point"]
    PDP --> PAP["Policy administration point"]
    APP --> PEP
    PEP --> RES["Protected resource"]
    IDP --> AUDIT["Audit and monitoring"]
    PEP --> AUDIT
    IG --> AUDIT
```

The diagram has four layers.

- The source layer contains authoritative systems such as human resources and device management.
- The identity layer contains governance, directories, and identity providers that create and store identities.
- The access layer contains tokens, policy components, and applications that make and enforce decisions.
- The assurance layer contains audit and monitoring that records all activity.

Data flows from sources into identity stores, then into tokens, then into access decisions. Audit captures events at every layer. The policy decision point consults a policy information point for attributes and a policy administration point for rules. These components are described in [[13-PDP-PEP-PIP-PAP]].

## Component Descriptions

### Authoritative Sources

The human resources system is authoritative for employee data. Device management is authoritative for device compliance. A certificate authority is authoritative for certificates. Provisioning reads from these sources and pushes changes downstream.

### Identity Governance and Provisioning

Governance defines who may have access and approves changes. Provisioning creates, updates, and removes accounts in target systems. Together they implement the joiner, mover, and leaver process, described in [[17-Joiner-Mover-Leaver]] and [[19-Provisioning-and-Role-Assignment]].

### Directory and Identity Stores

Directories and databases hold identity records and attributes. They answer queries from identity providers and policy engines. See [[11-Directory-Services-and-Identity-Stores]].

### Identity Provider

The identity provider authenticates entities and issues assertions or tokens. It is the central authentication service. It may federate with external providers. See [[10-Identity-Providers-and-Service-Providers]].

### Token and Session Services

These services issue, validate, refresh, and revoke tokens and manage sessions. They implement standards such as OAuth 2.0 and OpenID Connect. See [[15-Token-and-Session-Services]].

### Policy Components

The policy decision point evaluates rules. The policy enforcement point applies the decision at the resource. The policy information point supplies attributes. The policy administration point manages rules. See [[13-PDP-PEP-PIP-PAP]].

### Audit and Monitoring

Audit systems collect events from all layers. Monitoring detects anomalies and supports incident response. See [[16-Audit-and-Monitoring-Systems]] and [[29-Identity-Audit-Trails]].

## Identity Flows

Two flows dominate the architecture.

The identity data flow moves attributes from authoritative sources through provisioning into stores and tokens. This flow answers "what do we know about the entity."

The access flow moves an authentication result from the identity provider through a token to an application, which asks a policy decision point for a verdict. This flow answers "what may the entity do."

Keeping these flows separate is useful. A change to an attribute travels through the data flow. A sign-in travels through the access flow. Confusing them leads to designs where applications read identity data directly instead of consuming validated tokens.

## Security Analysis

### Assets

Assets include identity stores, tokens, policy rules, and audit logs.

### Threats

- Compromise of the identity provider, which can issue false assertions.
- Theft of tokens that grant access without re-authentication.
- Policy misconfiguration that grants excessive access.
- Gaps in audit coverage that hide attacker activity.
- Synchronization failures that spread stale data.

### Trust Boundaries

Trust boundaries exist between each layer. The application must validate tokens from the identity provider. The policy decision point must trust the attributes it receives. Audit data must be protected from tampering.

### Mitigations

- Use short-lived, sender-constrained tokens where possible.
- Validate all tokens and assertions before use.
- Apply least privilege in policy design.
- Protect audit logs with append-only storage.
- Monitor the identity provider as a critical asset.
- Adopt Zero Trust principles, described in [[35-Zero-Trust-Identity-Principles]].

### Residual Risk

A centralized architecture concentrates risk. An identity provider outage can block all sign-ins. Designs should include redundancy and carefully managed break-glass access.

## Practical Example: Listing Architecture Components in Python

This example builds a synthetic component inventory and reports which component owns each responsibility.

### Purpose

To make the architecture concrete and support documentation checks.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Component:
    name: str
    responsibility: str
    trust_level: str

components = [
    Component("identity-provider", "authenticate and issue tokens", "critical"),
    Component("directory", "store identity attributes", "critical"),
    Component("provisioning", "synchronize accounts", "high"),
    Component("policy-decision-point", "evaluate access policy", "critical"),
    Component("audit", "record events", "high"),
]

for component in components:
    if component.trust_level == "critical":
        print(component.name)
```

### Explanation

The dataclass records a component, its responsibility, and its trust level. The loop prints the most critical components. This supports planning monitoring coverage.

### Execution and Expected Output Format

Run with `python arch.py`. Illustrative output:

```text
identity-provider
directory
policy-decision-point
```

### Error Handling

Validate that each responsibility is unique to avoid ambiguous ownership.

### Security Considerations

This inventory contains no secrets. Keep it in a documentation repository with normal access control.

### Limitations

The example lists only five components. A real inventory is larger.

### Testing

Assert that the identity provider is reported as critical.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Letting each application build its own authentication.
- Treating the directory as the only identity source.
- Skipping audit collection at the policy layer.
- Granting the provisioning engine more access than needed.
- Ignoring machine identities in architecture design.

## Deployment Patterns

The architecture described above can be deployed in several patterns. Each pattern changes where identity data lives and which system is authoritative. Choosing a pattern is one of the most consequential design decisions an organization makes.

### Directory-Centric Pattern

In the directory-centric pattern, the directory is the authoritative store for users and groups. Applications query the directory through LDAP and authenticate through directory bind operations or a Kerberos-based mechanism. Identity governance writes changes to the directory, and downstream systems receive copies.

This pattern is common in organizations with a long history of on-premises systems. Its strength is that one store serves many applications. Its weakness is that cloud services often cannot consume directory data directly. Federation and provisioning bridge the gap. Active Directory is the best-known implementation, and its architecture is examined in the Active Directory module.

### Identity-Provider-Centric Pattern

In the identity-provider-centric pattern, the cloud identity provider is authoritative. Applications use OpenID Connect or SAML for authentication. The directory may be reduced to a source for synchronization or removed entirely. Provisioning feeds applications through standard protocols such as SCIM.

This pattern suits organizations whose applications are mostly cloud-based or web-based. Its strength is standards-based integration and built-in federation. Its weakness is dependence on a single provider that becomes a critical availability point.

### Hybrid Pattern

Most large organizations operate a hybrid pattern. An on-premises directory remains authoritative for some attributes, a cloud identity provider is authoritative for authentication, and several application databases hold local accounts. A governance layer reconciles all of them.

Hybrid environments are the hardest to secure because authority is split. The essential rule is that each attribute has exactly one authoritative owner. When two systems claim ownership, drift is inevitable. Reconciliation detects the drift, as described in [[22-Reconciliation-and-Orphaned-Accounts]]. The inventory built in [[Identity-Inventory-Lab]] makes the full set of repositories visible.

### Decentralized Pattern

Some organizations use multiple identity providers, one per business unit or region. A central governance layer defines policy, but authentication happens locally. This pattern supports autonomy and residency requirements. It requires strong federation agreements so that a user from one unit can access resources in another. Assurance levels must travel with the identity, as described in [[06-Identity-Proofing-and-Assurance]].

## Failure Modes and Resilience

An enterprise IAM architecture is a critical dependency. If it fails, users cannot authenticate and applications cannot authorize. Designing for failure is as important as designing for normal operation.

### Identity Provider Outage

If the identity provider is unavailable, new sign-ins fail. Existing sessions may continue until tokens expire. Mitigations include redundant provider deployments, multiple regions, and cached validation keys with careful rotation planning. Break-glass accounts should exist for emergencies but must be tightly controlled and monitored, as described in the Privileged Access Management module.

### Policy Engine Latency

If the policy decision point is slow, every access request slows. Architects often place the enforcement point close to the resource and cache decisions for a short period. Caching must respect revocation requirements. A cached allow after a privilege removal is a security failure. Continuous evaluation, described in [[36-Continuous-and-Context-Aware-Access]], addresses this by rechecking when risk changes.

### Synchronization Failure

If provisioning stops, accounts become stale. New hires cannot work and leavers retain access. Monitor connector health and treat a failed synchronization run as an alert, not a background error. Schedule reconciliation to catch changes missed during an outage.

### Audit Pipeline Failure

If the audit pipeline stops, visibility disappears. An attacker who notices this can act without recording. Monitor the log pipeline itself, use append-only storage, and keep an independent copy of critical identity events, as described in [[29-Identity-Audit-Trails]].

### Compromise of the Governance Layer

An attacker who controls the governance layer can create accounts and grant entitlements legitimately. This is why the governance plane needs the same protection as the authentication plane. Changes to policy and connectors must require independent approval and be logged. Separation of duties, described in [[26-Separation-of-Duties-and-Least-Privilege]], applies to governance administrators as well as to business users.

## Capacity and Scale Considerations

Identity architectures must scale in three dimensions.

- Population size. Human identities grow slowly, while machine identities may grow and shrink rapidly.
- Request volume. Authentication and policy decisions occur on every request in some designs.
- Repository count. Every added application tends to add a target for provisioning.

To scale, keep the policy decision point stateless where possible, use short-lived tokens that resource servers can validate locally, and automate repository inventory. Manual processes do not scale beyond a small number of systems.

A common mistake is to put all authorization decisions through a single synchronous service without caching or redundancy. This creates a bottleneck and a single point of failure. A better design places enforcement near the resource and uses a shared decision service for complex policy.

## Measuring Architecture Health

Organizations should track a small set of indicators.

- Percentage of applications using the shared identity provider.
- Percentage of accounts with an identified owner.
- Time from departure event to confirmed deprovisioning.
- Number of orphaned accounts found by reconciliation.
- Percentage of privileged access protected by phishing-resistant authentication.
- Coverage of authentication and authorization events in the audit trail.

These indicators turn architecture from a diagram into a managed capability. They are the practical link between the design described here and the governance processes in [[24-Identity-Governance-and-Administration]].

## Summary

Enterprise IAM architecture organizes identity into sources, stores, authentication, policy, and audit layers. Shared identity services replace duplicated application logic. The architecture supports consistent authentication, centralized policy, least privilege, and auditability. Understanding the whole picture makes each component easier to design and secure.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
