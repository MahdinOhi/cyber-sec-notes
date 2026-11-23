---
title: Perimeter-Based Security
aliases:
  - Castle and Moat Security
  - Perimeter Defence Model
tags:
  - network-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Perimeter-Based Security

> [!info]+ Key idea
>
> The perimeter model defends a clear boundary between an untrusted outside and a trusted inside. It is simple and still useful against unsolicited external traffic, but it fails when the attacker is already inside or when the boundary has become too porous to define.

## The castle-and-moat model

For much of the early internet era, security thinking followed a military analogy: the organisation's systems were a castle, the network perimeter was the moat, and the firewall was the drawbridge. Everything inside the moat was assumed friendly; everything outside was hostile. The firewall's job was to keep unsolicited inbound traffic out while allowing internal users to reach the internet.

The model suited the technology of the time. Applications were hosted internally, users were physically in the building, and there were few remote access paths. A single choke point was cheap to implement, easy to explain to management, and effective against the most common threat: a random external host probing for open services. NAT (see [[NAT]]) reinforced the impression of a boundary, although hiding addresses is not an access control.

## Strengths

- Simplicity: one boundary, one device family, one rule set to reason about.
- Cost: a single firewall protects many hosts without configuring each one.
- Clear ownership: the network team owns the perimeter and can report on it.
- Effective against unsolicited scanning and simple exploitation from the internet.
- Natural place for NAT, published services (DMZ), and coarse rate limiting.
- Easy to map to early compliance language about "the network boundary".

These strengths explain why the model persists. [[North-South-Traffic]] describes the perimeter controls that remain valid today.

## Failure modes

The same properties that make the model simple create its weaknesses.

```mermaid
flowchart TD
    Internet["Untrusted internet"]
    FW["Perimeter firewall<br/>the moat"]
    Inside["Trusted inside<br/>flat internal network"]
    Laptop["Infected laptop<br/>arrived via email"]
    Guest["Guest Wi-Fi<br/>bridged into internal VLAN"]
    Vendor["Vendor or management connection<br/>assumed trustworthy"]
    Cloud["Cloud and SaaS<br/>outside the moat"]
    VPN["VPN client<br/>extends inside to homes"]
    Asset["Critical server and data"]

    Internet --> FW
    FW --> Inside
    FW --> Asset
    Laptop --> Inside
    Guest --> Inside
    Vendor --> Inside
    Cloud --> Asset
    VPN --> Inside
    Inside --> Asset
```

The diagram shows six paths that do not pass the firewall in a useful way. An infected laptop is already inside. A guest SSID bridged into the internal VLAN gives an attacker an internal position. A vendor connection is trusted by policy. Cloud services hold data outside the moat. A VPN extends the inside to arbitrary home networks. Once any of these positions exists, the flat internal network lets the attacker reach the critical asset directly. [[East-West-Traffic]] and [[Internal-Network-Security]] develop the consequences.

### Specific weaknesses

- Insider threat: a legitimate user already has access; the perimeter sees no violation.
- Lateral movement: after one host falls, others are reachable because internal zoning is absent.
- Encrypted traffic: deep inspection of TLS requires special handling and can be bypassed or disabled for performance.
- Supply chain: a trusted management platform can be compromised, as in the SolarWinds case described in [[Network-Threats]].
- Cloud and SaaS: important data sits outside the organisation's physical perimeter.
- Egress neglect: many designs filter inbound carefully but allow all outbound traffic, enabling command and control and exfiltration.
- Credential reuse: a password stolen elsewhere grants legitimate remote access.
- Overloaded choke point: everything passes through one device, creating a performance and availability bottleneck.

> [!important]+ NAT is not a security control
>
> Private addressing and NAT reduce routability from the internet, but a firewall rule that permits inbound traffic still lets packets in, and an internal attacker is unaffected. Treat NAT as an addressing function with a side effect, not as a boundary enforcement mechanism.

## Modern relevance

The perimeter model is not obsolete; it is incomplete. Every modern architecture still needs a controlled internet edge with inbound filtering, egress policy, DMZ publication, and rate limiting. What has changed is the assumption that crossing the perimeter is the only security decision that matters. [[Zero-Trust-Architecture]] reframes the perimeter as one enforcement point among many, and [[Defense-in-Depth-Networks]] places it as one layer.

A useful way to update the model is to add internal boundaries and identity checks until the statement "anything on the inside is trusted" is no longer true. That is a design change, not a product purchase.

## Small office example

A small office with one router and one flat LAN is a pure perimeter design. It works reasonably against internet scanning: the router's ACL blocks unsolicited inbound traffic and NAT hides internal addresses. It fails if a staff laptop is infected, because that laptop can reach the NAS and every other workstation. It also fails if a guest is given the Wi-Fi password, because guest traffic enters the same LAN.

Improvement without rebuilding the office: introduce a guest VLAN, move NAS management to a separate interface, apply a default-deny inter-VLAN ACL, restrict router administration to one workstation, and add host firewalls. The perimeter remains, but it is no longer the only control. [[Security-Zones]] gives the zone design.

## Enterprise example

An enterprise perimeter typically has redundant edge routers, two firewalls, a DMZ, VPN gateways, and DDoS protection. This is a mature perimeter, but the enterprise also has remote users, cloud workloads, third-party connections, and many internal zones. The threat model in [[Threat-Modeling-for-Networks]] will list paths that start inside.

The modern design keeps the edge devices for north-south traffic while adding segmentation between user, server, management, and payment zones; identity-based admission with 802.1X; egress filtering from server zones; and visibility sensors at internal crossings. The perimeter is the first layer, not the only one. [[Network-Security-Architecture]] shows the combined reference layout.

## Design versus implementation

A perimeter design states which traffic may cross the boundary and which services may be published. Implementation realizes it with rules, NAT statements, and monitoring. Common gaps include an "any" rule added for a temporary project, a management interface reachable from the internet, a DMZ host with an unrestricted path to the database, and egress rules that were never written. The design may be sound; only verification reveals the implementation gap. [[Network-Security-Policies]] and [[Network-Security-Assessment]] cover those checks.

## Verification commands

Read-only checks on a lab router:

```cisco
show ip access-lists
show ip nat translations
show ip interface brief
```

These show the perimeter rules, active NAT mappings, and interface status. Output is illustrative and version-dependent. Finding: an ACL permit from any source to a management port, or a NAT translation exposing an internal host unexpectedly.

On Linux, confirm which services are reachable from outside the lab segment:

```bash
ss -tulpen
```

A listener on `0.0.0.0` is reachable from any routed network unless filtered. No state is changed. Authorised scans from within your own lab can confirm the effective exposure; see [[Network-Attack-Surfaces]] for the procedure and warnings.

> [!warning+] Authorised verification only
>
> Test only against hosts and networks you own. Scanning public addresses or third-party systems is out of scope. Take snapshots before changing perimeter rules and keep rollback commands ready, since a wrong rule can cut all remote access.

## References

- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Zero Trust Architecture" (SP 800-207) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-207. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "The Protection of Information in Computer Systems" — Jerome H. Saltzer and Michael D. Schroeder, Proceedings of the IEEE, 63(9), 1975. https://doi.org/10.1109/PROC.1975.9939. Accessed 2026-11-23.
- "ip-route(8) and ss(8) Linux manual pages" — man-pages project, current. https://man7.org/linux/man-pages/man8/ss.8.html. Accessed 2026-11-23.
