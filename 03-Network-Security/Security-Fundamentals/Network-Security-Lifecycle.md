---
title: Network Security Lifecycle
aliases:
  - Network Security Life Cycle
  - Plan Design Implement Operate Review
tags:
  - network-security
  - fundamentals
  - lifecycle
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Lifecycle

> [!info]+ Key idea
>
> Network security is a repeating cycle, not a one-time project. Plan, design, implement, operate, monitor, review, and dispose each produce evidence that feeds the next round. A control that is never reviewed decays into a documented fiction.

## Why a lifecycle is needed

Networks change constantly: new devices, new applications, new staff, new sites, new threats, and new regulations. A design that was correct last year can be wrong today because a new path was added. The lifecycle is the process discipline that keeps design, implementation, and operation aligned. The host-side treatment is [[Security-Lifecycle]]; this note adapts it to networks and emphasises the design-implementation split that recurs throughout the module.

## The seven phases

```mermaid
flowchart TD
    Plan["1. Plan<br/>objectives, scope, risk appetite, assets"]
    Design["2. Design<br/>zones, boundaries, controls, threat model"]
    Implement["3. Implement<br/>configure, test, document, rollback"]
    Operate["4. Operate<br/>change control, patches, incidents, backups"]
    Monitor["5. Monitor<br/>telemetry, detection, baselines"]
    Review["6. Review<br/>audit, assess, measure, improve"]
    Dispose["7. Dispose<br/>decommission, wipe, revoke, archive"]

    Plan --> Design --> Implement --> Operate --> Monitor --> Review
    Review -.->|"findings and new risk"| Plan
    Review -.->|"design defects"| Design
    Monitor -.->|"incidents and anomalies"| Operate
    Dispose -->|"lessons and asset removal"| Plan
```

The feedback arrows are the important part. Review does not end the process; it changes the plan and the design. Monitoring feeds operations with anomalies that need corrective action. Disposal removes assets and credentials, and the lessons return to planning.

## 1. Plan

Establish why the network exists and what security must achieve. Deliverables include an asset inventory, a statement of objectives and priorities from [[Network-Security-Objectives]], the threat landscape from [[Network-Threats]], and a risk appetite agreed by management. [[Network-Security-Standards]] helps select the frameworks that apply.

A common planning error is starting with a product. The question is not "which firewall should we buy" but "which flows must be prevented and why". The answer determines the product.

## 2. Design

Produce the architecture: zones, trust boundaries, control placement, identity model, monitoring plan, and failure behaviour. Use [[Network-Security-Architecture]], [[Security-Zones]], [[Network-Trust-Boundaries]], and [[Threat-Modeling-for-Networks]]. The design must state what happens when a control fails and which objectives take priority.

Design is the point where security is cheapest. A decision to separate payment systems costs a few lines in a diagram; the same decision made after deployment requires new VLANs, rules, and testing. [[Perimeter-Based-Security]] and [[Zero-Trust-Architecture]] are two alternative design positions whose trade-offs should be decided here.

## 3. Implement

Configure devices to match the design, test each control, and document the result. This is where design becomes reality: VLANs, ACLs, firewall rules, RADIUS policies, encryption settings, SPAN sessions, and log forwarding. [[Network-Segmentation]], [[Network-Security-Policies]], and [[Network-Access-Control]] describe the mechanisms.

Implementation discipline includes snapshots, staged changes, rollback plans, and verification from the relevant vantage points. A rule that was never tested is an assumption. [[Introduction-to-Network-Security]] contrasts design and implementation with the small office and enterprise examples.

## 4. Operate

Run the network day to day: process changes, apply patches, manage accounts, handle incidents, maintain backups, and keep documentation current. [[Network-Security-Controls]] classifies operational controls, and [[Introduction-to-Patch-Management]] covers patching. Every change should pass through the five-step process in [[Network-Security-Policies]]: request, review, approve, implement, verify.

Operation is where drift begins. An emergency rule becomes permanent; a new server joins the wrong VLAN; a certificate expires. The process exists to catch these before they become incidents.

## 5. Monitor

Collect and analyse telemetry: flows, logs, captures, alerts, and configuration state. [[Network-Monitoring]] covers visibility points and pipelines. Monitoring must test the controls, not just report device health: did the deny rule fire, did the sensor see the sensitive crossing, did the alert reach an analyst?

Baselines are built here and reused in review. A sudden change in east-west volume, DNS destinations, or authentication failures is a signal only if normal is known. [[East-West-Traffic]] and [[Internal-Network-Security]] describe the behaviours worth watching.

## 6. Review

Assess the network against the design and the standards. [[Network-Security-Assessment]] provides the method and reporting format. Review asks two different questions: is the design still appropriate given current threats and assets, and does the implementation still match the design? Findings from either question return to planning or design through the feedback loops in the diagram.

Review also measures the control set: mean time to detect, percentage of zones with visibility, number of orphaned rules, and patch compliance. [[Network-Security-Objectives]] explains how to express these as objective metrics.

## 7. Dispose

Decommission equipment and services safely. Wipe storage, revoke certificates and accounts, remove DNS records and DHCP reservations, withdraw routing advertisements, update the asset inventory, and archive logs according to retention rules. Disposal is a security phase because forgotten devices and credentials remain reachable long after their owner has moved on. A retired management account with valid credentials is a ready-made path back into the network; the SolarWinds recovery guidance in [[Network-Threats]] shows how seriously credential and trust cleanup must be treated.

## Small office lifecycle

A small office can run a light version: an annual plan and threat review; a one-page zone design; implementation with a checklist and snapshots; monthly patch and backup checks; weekly log review; an annual assessment; and a short disposal checklist when a device is replaced. The artefacts are small but explicit. Without them, the office reverts to a flat network with unknown rules.

## Enterprise lifecycle

An enterprise runs the same seven phases at scale. Planning is tied to business projects and regulatory calendars. Design is maintained in a repository with approvals. Implementation is automated through configuration management with peer review. Operations uses ticketing, patch windows, and an incident process. Monitoring is centralised with analysts on shift. Review includes internal audit, external assessment, and continuous compliance checks. Disposal is integrated with asset management so that every decommissioned device has a recorded chain of credential and data removal. [[Network-Security-Standards]] provides the governance language used in reports.

## Design versus implementation across the cycle

The lifecycle separates the two activities structurally: design is phase 2, implementation is phase 3, and review tests both. Confusing them causes the wrong remedy. If review finds that guest traffic can reach the payment zone, the team must determine whether the design allowed it (return to design) or the ACL was wrong (return to implementation). [[Network-Security-Assessment]] records that distinction in every finding.

## References

- "Security Lifecycle" — vault companion series, `02-System-Security/System-Security-Fundamentals/`, 2026. Local note. Accessed 2026-11-23.
- "Cybersecurity Framework 2.0" — NIST, 2024. https://www.nist.gov/cyberframework. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Guide to Conducting Risk Assessments" (SP 800-30 Rev. 1) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-30r1. Accessed 2026-11-23.
- "Incident Handling" (SP 800-61 Rev. 2) — NIST, 2012. https://doi.org/10.6028/NIST.SP.800-61r2. Accessed 2026-11-23.
