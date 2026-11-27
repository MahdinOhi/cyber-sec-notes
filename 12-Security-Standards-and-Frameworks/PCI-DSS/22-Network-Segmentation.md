---
title: Network Segmentation
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Advanced
tags:
  - pci-dss
  - segmentation
  - firewalls
  - scope-reduction
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC Document Library (PCI DSS v4.0.1)
  - NIST SP 800-125B
---

# Network Segmentation

> [!info]+ Key idea
>
> Network segmentation isolates the cardholder data environment from untrusted networks with technical controls. Effective segmentation reduces the number of systems in scope, but only if the isolation can be proven with tests.

> [!warning]+ Copyright and scope note
>
> This note explains PCI DSS concepts in original words. It does not reproduce the standard text. Consult the official PCI DSS v4.0.1 document for exact requirement wording, numbering, and applicability.

## Introduction

A flat network is a network where every device can reach every other device. In a flat network, a compromised workstation in a branch office can connect to a database that stores primary account numbers (PANs). That single fact pulls the entire network into the cardholder data environment (CDE) because each device could affect CDE security. Segmentation breaks that reachability. It divides the network into zones and enforces rules about which zones may communicate.

Segmentation serves two goals. The first is security. It limits the damage of a breach by containing an attacker in one zone. The second is compliance. It reduces assessment scope by demonstrating that out-of-zone systems cannot reach card data. Both goals matter, but they are not identical. A design that satisfies an assessor may still be weak against a skilled attacker, and a design that is strong may be hard to prove. Good segmentation serves both.

This note explains how segmentation works, which technologies implement it, how to design zones, how to test the result, and where designs fail. It connects to [[21-Cardholder-Data-Environment]] for the boundary concept and [[31-Penetration-Testing-and-Segmentation-Testing]] for the test procedures.

## Historical background

Segmentation predates PCI DSS. Firewalls separated internal networks from the internet in the 1990s. Internal segmentation arrived later as organizations realized that an attacker who breached the perimeter could move freely inside. The concept of a demilitarized zone (DMZ) became standard practice. A DMZ is a small network that hosts public-facing services and sits between the internet and the internal network.

PCI DSS adopted these ideas and gave them a compliance purpose. Early guidance treated segmentation as a way to reduce the scope of an assessment. The standard did not require segmentation, but it recognized that a segmented environment could limit which systems needed to be assessed. Over time, assessors began to demand evidence. A claim of segmentation without a test was no longer accepted.

Modern environments complicate the picture. Virtualization, cloud, software-defined networking, and remote work dissolve the physical boundary. A card data application may run in a cloud virtual private cloud (VPC) while users connect through a virtual private network (VPN). Segmentation must now be expressed in security groups, route tables, identity policies, and host firewalls as well as traditional firewall rules.

## Core concepts and terminology

- Zone. A logical or physical network area with a defined trust level and a common security policy.
- Trust boundary. The point where one zone meets another and controls are enforced.
- Ingress. Traffic entering a zone. Egress is traffic leaving a zone.
- Default deny. A rule that blocks all traffic unless a specific rule permits it.
- Least privilege. Granting only the access required for a legitimate task.
- Management plane. The network path used to administer devices. Isolating it is a core segmentation practice.
- Microsegmentation. Fine-grained isolation down to a single workload or application, often enforced by a host agent or hypervisor.
- Bypass path. Any route that lets traffic avoid the intended control point. Bypass paths are the main enemy of segmentation.

> [!important]+ Segmentation is not the CDE
>
> Segmentation does not create or remove the CDE. It restricts reachability. The CDE still contains every component that stores, processes, or transmits card data. Segmentation only helps prove that other components cannot affect it.

## Architecture of a segmented payment network

A layered design places the CDE in the most protected zone and limits connections to what the business needs.

```mermaid
flowchart TD
    A["Internet"] --> B["Edge firewall"]
    B --> C["DMZ with hosted payment page"]
    C --> D["CDE firewall"]
    D --> E["CDE application zone"]
    E --> F["CDE database zone"]
    G["Corporate user zone"] --> D
    H["Admin jump host"] --> I["Management zone"]
    I --> D
    I --> E
    J["Guest wireless"] --> K["Internet only"]
    K --> B
    L["Third-party vendor VPN"] --> D
```

The diagram shows an edge firewall, a DMZ for the public payment page, a dedicated CDE firewall, separate application and database zones, an isolated management zone reached through a jump host, and a guest wireless network that goes straight to the internet. A third-party vendor reaches the CDE through a controlled VPN terminated at the CDE firewall.

Notice three design choices. First, corporate users reach the CDE through the CDE firewall, not around it. Second, administrators reach devices through a management zone and a jump host rather than from their normal workstations. Third, guest wireless never touches the CDE. Each choice removes a potential bypass path.

## Technologies that enforce segmentation

Several technologies can implement the same logical boundary. Most environments use a combination.

- Packet-filtering firewalls. Compare each packet to an ordered rule list and permit or deny it based on source, destination, port, and protocol. They operate at the network and transport layers.
- Stateful firewalls. Track connection state and allow return traffic for established sessions. They are the default choice at most boundaries.
- Access control lists on routers and switches. Filter traffic with rules applied to interfaces. Useful for internal enforcement where a dedicated firewall is impractical.
- Virtual local area networks (VLANs). Separate broadcast domains at layer 2. VLANs alone do not enforce segmentation because inter-VLAN routing can be added later. They must be paired with access control.
- Virtual routing and forwarding instances (VRFs). Create separate routing tables on one device. Traffic cannot cross between VRFs unless explicitly leaked.
- Security groups and network access control lists in cloud platforms. Stateful and stateless filters attached to workloads and subnets. They implement segmentation in cloud environments.
- Host firewalls. Software filters on each server. They provide a final layer that survives network misconfiguration.
- Microsegmentation platforms. Policy engines that enforce workload-to-workload rules, often using identity rather than address as the match criterion.
- Network access control. Checks device posture before granting network access, preventing unmanaged devices from joining sensitive zones.

> [!note]+ Technology is not policy
>
> A firewall with thousands of rules is not automatically a good boundary. What matters is the intended policy: which flows are allowed and why. Write the policy first, then implement it with the smallest set of rules that realizes it.

## Design principles

Write a flow matrix before writing rules. The matrix lists each source zone, each destination zone, the allowed service, and the business reason. Any flow not in the matrix is denied by default. This turns an abstract boundary into an auditable list.

Place the CDE database in its own zone. Only the application tier needs to reach it. Administrators should reach database management through a jump host and time-limited accounts. Direct database access from corporate workstations is a common design flaw.

Isolate management traffic. Network device administration, server remote access, backup traffic, and log forwarding should use a dedicated management network or an encrypted tunnel. If management traffic shares the user network, a compromised user device can attack the management interface of a CDE firewall.

Deny unnecessary east-west traffic. East-west traffic moves between systems inside the data center. Attackers use it for lateral movement. A payment application rarely needs to initiate connections to corporate file servers.

Plan for third parties. Vendors need remote support access. Give them a dedicated path that terminates at a controlled gateway, with multi-factor authentication and session recording. Never allow a vendor virtual private network to terminate inside the CDE database zone.

Account for IPv6. If IPv6 is enabled, firewall rules must cover it explicitly. An environment that filters IPv4 but ignores IPv6 has a bypass path.

## Illustrative firewall rule review

Rule review is the most common segmentation check. The goal is to confirm that each permit rule is necessary and that no rule creates a bypass. The example below uses a simplified vendor-neutral format. It is illustrative and NOT_TESTED.

```text
rule 10 permit corporate_users -> cde_app tcp/443 business=checkout
rule 20 permit cde_app -> cde_db tcp/5432 business=order_lookup
rule 30 permit mgmt_jump -> cde_app tcp/3389 business=admin_patch_window
rule 40 permit any -> cde_db tcp/5432 business=legacy_reporting
rule 50 deny any -> cde_zone any business=default_deny
```

Purpose: show how to read a rule set for scope relevance. The first two rules are specific and justified. Rule 30 is acceptable if it is limited by source and time. Rule 40 is a problem: it allows any source to reach the database, which defeats segmentation. Rule 50 is the default deny that should catch everything else.

Review procedure:

1. List every rule whose destination is a CDE zone.
2. Mark each rule as justified, overly broad, or obsolete.
3. Look for rules whose source is `any`, a wide subnet, or a zone outside the flow matrix.
4. Check for shadowed rules, where an earlier rule makes a later rule unreachable.
5. Check for rules that permit management ports from user zones.
6. Verify that the last rule is an explicit deny and that logging is enabled on deny rules.
7. Compare the live rule set to the approved change record.

A full walkthrough appears in [[33-Firewall-Rule-Review]] and the hands-on version in `PCI-DSS/Labs/Firewall-Rule-Review-Lab.md`.

## Design patterns in detail

Three patterns appear repeatedly in payment environments. Each has strengths and costs.

- Zone-based design. Group systems by function and trust level. A typical set includes an internet edge, a DMZ, an application zone, a data zone, a management zone, and a corporate user zone. Traffic crosses zones only through a control point. This pattern is easy to explain to an assessor because the flow matrix maps directly to zones. It works less well when applications need many cross-zone calls.
- Enclave design. Place the entire CDE in one protected enclave with a single ingress point. Everything outside is untrusted. This pattern minimizes the number of boundaries to defend and test. Its weakness is that a compromise inside the enclave can spread to all CDE components.
- Microsegmented design. Enforce policy at the workload level using identity and host agents. Movement inside a zone is controlled as strictly as movement between zones. This pattern limits lateral movement but requires a mature automation practice and careful policy management.

Choosing a pattern depends on the organization's scale and operational maturity. A small merchant with one payment application does not need microsegmentation. A large service provider with hundreds of workloads may find it essential. The assessor cares less about the pattern than about whether the boundary is real and testable.

## Cloud segmentation specifics

Cloud environments change the vocabulary but not the principle. A virtual private cloud replaces the physical network. Subnets replace VLANs. Security groups act as stateful firewalls attached to workloads. Network access control lists act as stateless filters at the subnet edge. Route tables decide where traffic can go. An internet gateway or NAT gateway provides external access.

A secure cloud design for payment workloads follows several rules. Place card data stores in private subnets with no route to an internet gateway. Expose only a load balancer in a public subnet. Use security groups that reference other security groups rather than wide address ranges. Restrict peering connections to approved accounts and inspect route tables for unexpected prefixes. Use cloud flow logs to record traffic and feed them to the central collector.

Identity policies are part of the boundary in cloud. An overbroad role that lets a developer read an object store containing card data defeats network segmentation. Review identity and network controls together, because either one can open a path.

> [!important]+ Shadow networks
>
> Cloud accounts are easy to create. A team may spin up a new account, connect it through peering, and never add it to the scope register. Periodic discovery across the organization's cloud accounts is the only reliable defence. Reconcile discovered accounts against the approved inventory at least quarterly.

## Rule lifecycle and change control

Firewall rules accumulate. Without a lifecycle, a rule set grows until nobody understands it. Treat each rule as an asset with an owner, a purpose, a creation date, and a review date.

1. Request. A requester states the source, destination, service, and business reason.
2. Approve. An owner with authority checks the request against the flow matrix.
3. Implement. A change window applies the rule through the approved pipeline.
4. Verify. A test confirms the permitted flow works and no unintended flow was introduced.
5. Review. Every rule is reviewed at least annually. Unused rules are removed.
6. Retire. When a system is decommissioned, its rules are deleted in the same change.

Log every stage. The record becomes evidence that segmentation is managed rather than accidental. Emergency changes follow the same path with an expedited approval and a mandatory follow-up review.

## Verification and evidence

Segmentation evidence includes the flow matrix, network diagrams, firewall configuration exports, rule review records, and segmentation test results. Assessors sample paths. They may pick an out-of-scope workstation and attempt to reach a CDE host. They may review router configurations for unexpected static routes or tunnel interfaces.

Tests must be performed by qualified people and documented with dates, tools, source and target addresses, and results. Testing is covered in detail in [[31-Penetration-Testing-and-Segmentation-Testing]]. The essential point is that a segmentation claim without a passing test is not evidence.

Continuous verification is better than annual testing. Flow logs and firewall telemetry can show attempted connections from out-of-scope zones. An automated check can flag a new rule that permits a forbidden flow. This turns segmentation from a yearly event into an operational control.

## Failure modes and limitations

- Asymmetric routing. Return traffic takes a different path that bypasses the firewall, so stateful inspection fails.
- Temporary rules. An emergency change opens a port and is never removed.
- Cloud peering. A virtual private cloud peer route connects an unexpected account to the CDE.
- Remote access. A VPN client configuration grants a user a route into the CDE even though the firewall would deny the user zone.
- Wireless. A guest network bridged to the corporate network creates a path around the firewall.
- Shadowed denies. An overly broad permit earlier in the rule list makes later deny rules ineffective.
- Appliance management interfaces. A firewall's own management port may sit outside the filtered path.
- Insider access. Segmentation cannot stop an authorized CDE user from copying data to removable media.

Segmentation also has limits. It reduces network reachability but does not protect against stolen credentials used through an allowed path, malicious insiders with legitimate access, or application-level attacks on the payment page. It must be combined with identity controls, encryption, logging, and secure development.

## Trade-offs and operational challenges

Strict segmentation improves security and reduces scope but can slow business change. Every new integration requires a rule change and a review. Teams that value speed may bypass the process. The answer is not to abandon segmentation but to make the process predictable: a standard request format, a named approver, a target response time, and a recurring cleanup of unused rules.

Another trade-off is complexity. More zones mean more firewalls, more rules, and more places to misconfigure. A design with four well-understood zones is usually better than a design with forty zones nobody can explain. Match the design to the organization's ability to operate it.

## Worked example: a retailer reduces scope

Consider a fictional retailer with 200 corporate workstations, 40 store terminals, one payment application, and one database. Initially the payment application and database sit on the corporate network. Every workstation can reach both. The CDE therefore includes the entire corporate network because each workstation could affect card data security.

The team adopts a hosted payment page for e-commerce and point-to-point encryption at the terminals. The payment application now handles tokens and the last four digits only. It no longer stores full primary account numbers. The database holds order data without card data. The CDE shrinks to the terminals, the encryption decryption point, and the systems that manage them.

The team then builds a dedicated zone for the decryption point. Corporate workstations reach it only through a jump host in a management zone. Guest wireless is isolated and routed directly to the internet. A vendor support path terminates at a gateway with multi-factor authentication and session recording.

Segmentation testing from a sample of corporate workstations fails to reach the payment zone. Testing from the guest network also fails. A vendor test confirms the vendor can reach only the approved application port. The team records the results, updates the flow matrix, and submits the artifacts with the assessment.

This example shows the sequence: change the data handling first, then isolate what remains, then prove it. Attempting segmentation before removing full PANs leaves a large CDE that still needs many controls. Attempting scope reduction without testing produces a claim an assessor will reject.

## Common mistakes

- Allowing any source to a CDE destination for convenience.
- Assuming VLAN separation is enforcement.
- Forgetting cloud security groups and route tables.
- Ignoring management network isolation.
- Testing only from the corporate zone and not from guest, vendor, and wireless networks.
- Writing rules without a flow matrix or business justification.
- Failing to remove temporary rules after an incident.
- Claiming scope reduction before the test passes.

## Monitoring the boundary over time

A boundary that is tested once a year has eleven months of unobserved drift. Operational monitoring closes that gap. Flow logs from firewalls and cloud platforms show actual traffic between zones. A scheduled comparison against the flow matrix highlights connections that were never approved. Alert rules can flag a new allow rule whose destination is a CDE asset, a route change that introduces a new path, or a VPN configuration that advertises a CDE subnet to an untrusted group.

Review these alerts on a defined cadence and record the outcome. A denied connection from an unexpected source may be a misconfiguration or may be reconnaissance. Either way it is useful information. Keep the monitoring data with the same retention discipline as security logs, because it becomes evidence of continuous enforcement.

Change detection tools can also compare configuration exports over time. A daily diff of firewall rules emailed to a distribution list is a simple but effective control. The key is that someone reads the diff and acts on it. Automation that generates reports nobody reviews adds cost without reducing risk.

Monitor the management path with particular care. A new account with administrative rights to a CDE firewall is a boundary change even though no rule changed. Include identity events in the monitoring scope.

## Physical and logical boundaries

Segmentation controls exist at several layers, and confusing the layers creates gaps. Physical separation uses dedicated switches, cabling, and appliances. It is strong but expensive and inflexible. Logical separation uses VLANs, VRFs, and firewall rules on shared infrastructure. It is flexible but depends on correct configuration.

Most environments use both. A data center may have dedicated firewalls for the CDE while sharing core switches with the corporate network. The risk is that a shared device becomes the bypass path. A compromised management account on the core switch can change a VLAN assignment and place a corporate port into a CDE VLAN. Protect management access to shared infrastructure with the same care given to the CDE itself.

Document each boundary by layer. State which device enforces it, what configuration implements it, and how a change is detected. When an assessor asks how a boundary is enforced, a precise answer with device names and control types is far stronger than a general claim.

## Summary

Segmentation isolates CDE components from networks that do not need access. Design it from a written flow matrix, enforce it with layered controls, isolate management traffic, and prove it with documented tests. Remember that segmentation reduces reachability, not the existence of the CDE, and that it cannot replace identity, encryption, and logging controls.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-125B, Secure Virtual Network Configuration](https://csrc.nist.gov/pubs/sp/800/125/b/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-41 Rev. 1, Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [PCI SSC Information Supplement on PCI DSS Scope and Segmentation](https://www.pcisecuritystandards.org/documents/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CISA Network Segmentation and Isolation Guidance](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [RFC 1918, Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918) — Internet Engineering Task Force. Accessed 2026-11-27.
