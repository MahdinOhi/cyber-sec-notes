---
title: System Security Architecture
aliases:
  - Security Architecture
  - Reference Security Architecture
tags:
  - system-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# System Security Architecture

> [!info]+ Key idea
>
> Security architecture is the high-level design that decides where trust is placed, which zones exist, and where controls sit. These decisions are expensive to change later, so they must be made deliberately and recorded before implementation begins.

## What architecture adds

The earlier notes in this module define building blocks: layers, objectives, principles, risk, boundaries, and controls. Architecture is the discipline of arranging those blocks into a coherent whole. It answers questions such as:

- Which components are allowed to talk to each other?
- Where are the trust boundaries, and what is checked at each one?
- Which controls are shared and which are local to a zone?
- What happens when a component in each zone is compromised?
- Where can the system fail without losing everything?

Architecture matters because some properties are emergent. You cannot add strong isolation by editing one configuration file at the end; it must be designed into the structure. Similarly, a single shared administrative credential can undermine an otherwise careful design, because it collapses several zones into one.

> [!note+] Architecture versus design versus configuration
>
> Architecture is the structure and the rules that govern it. Design fills in the components and their interfaces. Configuration sets their parameters. Module 3 is about configuration; this note is about the structure above it.

## Reference architectures

A reference architecture is a reusable, generic pattern that can be adapted to many systems. It is not a finished design; it is a starting structure with known strengths and weaknesses.

Common patterns include:

- Layered architecture: controls are arranged in depths corresponding to the stack in [[What-Is-a-Computer-System]] — hardware, firmware, OS, application, data. Each layer has its own controls, and [[Defense-in-Depth]] applies across them.
- Zonal architecture: the environment is divided into zones with different trust levels, and traffic between zones is controlled. The perimeter/DMZ pattern is a classic example.
- Hub-and-spoke or brokered architecture: all access passes through a central control point, such as an identity provider or API gateway, so that mediation is concentrated and auditable.
- Zero trust architecture: no request is trusted because of its network location; identity, device state, and policy are checked for each access. It applies [[Complete-Mediation]] at organisational scale.
- Three-tier web architecture: presentation, application, and data tiers separated so that a compromise of the front end does not directly expose the database.

Reference architectures from vendors and standards bodies save time, but copying one without understanding its assumptions is dangerous. A pattern designed for a large data centre may be inappropriate for a lab or a small office.

NIST SP 800-160 Vol. 1 provides systems-security-engineering guidance that treats security as part of the overall architecture rather than an add-on. NIST SP 800-53 supplies the control catalogue from which architectural controls are selected.

## Security zones

A zone is a set of components that share a trust level and are subject to the same policy. Zoning limits the spread of compromise: a breach in one zone does not automatically grant access to another.

Typical zones in a system handling web requests:

- Internet: untrusted, outside organisational control.
- Edge or DMZ: systems that must accept external traffic, such as a reverse proxy or public web server. These are expected to be attacked and are hardened accordingly.
- Application zone: business logic and services. No direct internet access; reachable only through the edge.
- Data zone: databases and file stores. Reachable only from the application zone through specific accounts.
- Management zone: identity provider, monitoring, backup control, and jump hosts. Highly privileged and isolated from general user traffic.
- User zone: ordinary workstations, which may be compromised and should not be trusted implicitly.

The zoning principle is simple: put assets with similar value and similar exposure together, and control every crossing. [[Security-Boundaries-and-Trust-Boundaries]] describes the crossings; [[Threat-Modeling-Fundamentals]] shows how to find them.

> [!important]+ A zone is only real if it is enforced
>
> Labelling a subnet "data zone" changes nothing. Segmentation, host firewalls, identity policy, or physical isolation must make unauthorised crossings impossible.

## A full architecture example

The following diagram shows a modest but complete design for a web-based service with administrative access and off-site monitoring. It combines zones, layers, control placement, and trust relationships.

```mermaid
flowchart TB
    subgraph INTERNET["Zone: Internet, untrusted"]
        USER["Staff and external users"]
        ATTACKER["Potential attacker"]
    end
    subgraph EDGE["Zone: Edge / DMZ"]
        WAF["Reverse proxy with TLS and rate limiting"]
        LB["Load balancer with health checks"]
    end
    subgraph APPZ["Zone: Application"]
        APP1["Application server A, narrow service account"]
        APP2["Application server B, narrow service account"]
    end
    subgraph DATAZ["Zone: Data"]
        DBP["Primary database"]
        DBR["Replica database"]
        BAK["Immutable backup store, separate credentials"]
    end
    subgraph MGMT["Zone: Management"]
        IAM["Identity provider with MFA"]
        JUMP["Bastion host for administration"]
        LOG["Log collector and SIEM"]
    end
    USER -->|"TLS and authentication"| WAF
    ATTACKER -->|"same public entry point"| WAF
    WAF --> LB
    LB --> APP1
    LB --> APP2
    APP1 -->|"database account and TLS"| DBP
    APP2 -->|"database account and TLS"| DBP
    DBP -->|"replication"| DBR
    DBP -->|"backup job with distinct credentials"| BAK
    IAM -->|"SSO and MFA decisions"| WAF
    IAM -->|"administrative authentication"| JUMP
    JUMP -->|"audited session"| APP1
    WAF -.->|"telemetry"| LOG
    APP1 -.-> LOG
    APP2 -.-> LOG
    DBP -.-> LOG
    JUMP -.-> LOG
```

Several architectural decisions are visible. First, the application servers use distinct, narrow database accounts, so a compromise of one does not grant administrative rights to the database. Second, backup credentials are separate from production credentials, protecting recovery. Third, all telemetry flows to a collector in the management zone, so a compromised application host cannot erase its own evidence. Fourth, administration enters through a bastion with MFA rather than directly from the internet. Fifth, the edge is the only public entry point, reducing [[Attack-Surface]].

The dashed telemetry lines are deliberately drawn differently: they carry observations, not traffic that the components rely on. If the log collector fails, the application keeps running — an availability choice consistent with [[Availability]]. Monitoring is still essential, but it is not in the critical request path.

## Control placement

Placement is the practical heart of architecture. A good control at the wrong point does little. The table maps boundaries from the diagram to controls.

| Crossing | Trust change | Controls placed there | Category |
|---|---|---|---|
| Internet to edge | Unknown to partially trusted | TLS, rate limiting, WAF rules, DDoS scrubbing | Preventive |
| Edge to application | Public-facing to internal | Load balancer health checks, service accounts, no direct inbound from internet | Preventive and detective |
| Application to database | Application privilege to data privilege | Dedicated DB account, least privilege, query audit | Preventive and detective |
| Database to backup | Production to recovery | Separate credentials, immutable target, write-only path | Preventive and recovery |
| Administrator to management | Human to privilege | MFA, bastion, session recording | Preventive and detective |
| Any host to log collector | Local to independent evidence | Immediate shipping, append-only storage | Detective |

For each crossing, ask two questions: what is checked, and which component enforces it? If the answer to the second question is "the component being attacked," the control is weak. A log stored on the host it describes is a common example.

Control placement also follows [[Fail-Safe-Defaults]]: a boundary device that fails should deny, not allow. [[Principle-of-Least-Privilege]] decides how much access the receiving side gets after the check. [[Complete-Mediation]] requires the check at every crossing, not just at the first one.

## Designing for compromise

A mature architecture assumes breach. For each zone, ask: if everything in this zone is hostile, what can the attacker reach?

- If the edge is compromised, the application zone should still require its own authentication for administrative actions.
- If one application server is compromised, it should not have credentials for the other or for the database administrator account.
- If the database is compromised, backups should remain intact and isolated.
- If an administrator account is stolen, MFA and session monitoring should limit use.
- If the monitoring system is compromised, evidence elsewhere should allow reconstruction.

This is the same reasoning as [[Separation-of-Duties]] and [[Defense-in-Depth]] applied at system scale. [[Threat-Modeling-Fundamentals]] supplies the method for generating the scenarios systematically.

## Verification and documentation

An architecture that exists only in a diagram is a proposal. Verify the structure with read-only checks. For the example above, on a lab host:

```bash
# Which services are reachable and on which interfaces?
ss -tulpn
# Example output (illustrative, abbreviated)
# tcp LISTEN 0.0.0.0:443   nginx
# tcp LISTEN 127.0.0.1:5432 postgres

# Which account runs the application?
systemctl cat app.service | grep -E 'User=|Group='
# Example output (illustrative)
# User=appuser

# Are logs leaving the host?
systemctl is-active filebeat
# Example output (illustrative)
# active
```

Windows equivalents include `Get-NetTCPConnection`, `Get-Service`, and `Get-WinEvent`. Each check should be recorded as evidence; see [[Security-Assessment-Fundamentals]].

Documentation should include: a diagram, a zone definition list, a trust-boundary list with the control at each one, data flow descriptions, the control catalogue with owners, accepted risks, and the date of the last review. Keep it short enough to be read.

## Advanced considerations

Microsegmentation applies zoning at the level of individual workloads, so a compromised host cannot move laterally even within the same subnet. It improves containment but increases policy complexity; [[Security-Principles]] warns about the resulting usability and maintenance costs.

Shared responsibility in cloud environments splits the architecture between provider and customer. The provider owns physical, host, and hypervisor layers; the customer owns identity, configuration, data, and often network controls. The architecture diagram must show both, because an unowned layer is where incidents hide.

Failure domains are another design lens. Group components so that a failure — or an attack — affects one domain rather than all of them. Multiple availability zones, separate credentials per environment, and independent logging paths all increase the number of domains and limit blast radius.

Architecture also constrains incident response. If there is no isolated management path, responders cannot act during an outage. If logs are local only, investigation depends on a host that may be hostile. Design the response path before it is needed.

## Summary

System security architecture decides zones, trust boundaries, control placement, and failure behaviour before implementation. Use reference patterns as starting points, define zones that are actually enforced, place controls at crossings rather than inside trusted areas, design for compromise, and verify the structure with commands and recorded evidence.

## References

- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, February 2024. Accessed 2026-11-23.
- [NIST SP 800-207: Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — National Institute of Standards and Technology, August 2020. Accessed 2026-11-23.
- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
