---
title: Network Security Controls
aliases:
  - Preventive Detective Corrective Network Controls
  - Control Types at the Network Layer
tags:
  - network-security
  - fundamentals
  - controls
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Security Controls

> [!info]+ Key idea
>
> Network controls fall into preventive, detective, and corrective groups. Prevention stops unwanted traffic, detection produces evidence, and correction restores service. A design that relies on only one group is fragile.

## Classification by timing

The system security series classifies controls in [[Preventive-Detective-Corrective-and-Recovery-Controls]] and [[Administrative-Technical-and-Physical-Controls]]. Applied to networks:

| Category | Timing | Purpose | Examples |
|---|---|---|---|
| Preventive | Before harm | Stop an unwanted action | Firewall rules, ACLs, 802.1X, encryption, port security, VLAN isolation |
| Detective | During or after | Reveal an unwanted action | IDS alerts, flow analysis, log correlation, ARP anomaly detection, config audit |
| Corrective | After detection | Limit damage and restore state | Blocking an IP, isolating a port, rollback of a bad change, failover to redundant path |
| Recovery | After impact | Return to normal operation | Restore from configuration backup, rebuild a device, reconstitute identity trust |

Some controls serve more than one role. A firewall that logs denied packets is preventive and detective. A NAC system that quarantines a non-compliant host is preventive (before access) and corrective (after detection). Classification is a thinking tool, not a rigid taxonomy.

## Preventive controls

Preventive controls reduce the chance that an unwanted flow or action occurs at all.

- Filtering: ACLs and firewall rules based on address, port, protocol, and state; see [[Network-Security-Policies]].
- Admission: 802.1X and MAB decide whether a device joins the network; see [[Network-Access-Control]].
- Segmentation: VLANs, VRFs, and zoning force traffic through policy points; see [[Network-Segmentation]] and [[Security-Zones]].
- Cryptography: TLS, IPsec, and WPA3 protect confidentiality and integrity in transit.
- Hardening: disabling unused services, changing default credentials, restricting management interfaces.
- Protocol safeguards: DHCP snooping, Dynamic ARP Inspection, route filtering, DNSSEC.
- Rate limiting and session limits: prevent resource exhaustion.

Preventive controls fail in characteristic ways: a rule is too broad, a control is placed where it cannot see the traffic, an exception outlives its purpose, or the control becomes a single point of failure. Each of these is a design or implementation defect that detective controls should expose.

## Detective controls

Detective controls produce evidence that something happened.

- IDS/IPS signatures and anomaly detection; see Module 3's detection notes and [[Network-Signature-Based-Detection]].
- Flow records (NetFlow, IPFIX, sFlow) and connection logs; see [[Network-Monitoring]].
- Packet capture at taps and SPAN ports, used deliberately and lawfully.
- Firewall and device logs forwarded to a central collector with synchronised time via [[NTP]].
- Configuration auditing against a baseline, which finds drift rather than traffic anomalies.
- Vulnerability assessment, which finds weaknesses before an attacker uses them; see [[Network-Security-Assessment]].

Detection is not the same as response. An alert that nobody reviews has no security value. [[Network-Monitoring]] therefore covers goals and telemetry sources, not only tools.

## Corrective and recovery controls

Corrective controls change state after a problem is detected:

- Apply a temporary block for a source or destination.
- Move a compromised port into a quarantine VLAN.
- Withdraw a bad route or restore a saved routing configuration.
- Fail over to a redundant firewall or link.
- Revoke a certificate or disable an account involved in an incident.

Recovery controls restore the environment: rebuild a device from a known-good image, restore configuration from backup, rotate credentials, and reconstitute identity stores if trust was compromised. The SolarWinds case in [[Network-Threats]] shows why recovery can require rebuilding many systems rather than removing one malicious file.

> [!warning]+ Access-affecting actions
>
> Blocking an address, quarantining a port, or failing over can remove legitimate access. Every corrective action needs an owner, a record, and a rollback. In the lab, practise with snapshots and keep console access. Never apply containment actions to systems outside your authorised environment.

## Control placement across a flow

```mermaid
flowchart LR
    Client["Internal client"]
    Access["Access switch<br/>preventive: 802.1X, port ACL<br/>detective: snooping logs"]
    GW["Layer 3 gateway<br/>preventive: inter-VLAN ACL"]
    FW["Firewall<br/>preventive: stateful policy<br/>detective: deny logs"]
    Sensor["IDS and collector<br/>detective: alerts, flows"]
    Server["Server zone"]

    Client --> Access --> GW --> FW --> Server
    Access -.->|"logs"| Sensor
    GW -.->|"ACL counters"| Sensor
    FW -.->|"copy and logs"| Sensor
    Sensor -.->|"operator action"| FW
```

The dotted paths are as important as the solid ones. Detective controls feed an operator, who may apply a corrective control (the return arrow to the firewall). Preventive controls at the access, gateway, and firewall layers each see different attributes, so removing one layer leaves the others partially effective. This redundancy is the practical meaning of [[Defense-in-Depth-Networks]].

## Control interactions and failure modes

Controls can interfere with each other:

- Encryption hides payloads from an IDS, reducing detection. The response is metadata analysis or controlled decryption points, not abandoning encryption.
- Aggressive rate limiting can drop legitimate traffic during an incident, harming availability.
- A quarantine VLAN that lacks DNS or update access can prevent remediation.
- An IPS in inline mode that fails open may allow an attack during a fault; one that fails closed may cause an outage. The choice must be explicit.
- Overlapping controls with different owners can produce contradictory rules. [[Network-Security-Policies]] addresses ownership and change control.

A control should have a documented failure mode: what happens when it runs out of memory, loses its identity provider, or is bypassed. Fail-closed protects confidentiality and integrity at the cost of availability; fail-open does the reverse. The right answer depends on the objective priority recorded in [[Network-Security-Objectives]].

## Evidence and verification

Read-only commands help verify that controls are active:

```cisco
show ip access-lists
show port-security interface GigabitEthernet0/2
show logging | include DENY
```

These show ACL entries with hit counts, port security status on a lab interface, and recent deny log messages. Output is illustrative and version-dependent. A control with zero hits may be unused because traffic is absent, or because it is applied to the wrong interface; investigate before assuming success.

On Windows, the host firewall state can be inspected with:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

This reports each profile and its default inbound action. Expected output is a small table; a `Block` default supports the preventive posture. No state is changed. Full details are in the Microsoft NetSecurity documentation.

On Linux, active nftables rules can be reviewed with:

```bash
sudo nft list ruleset
```

Privileges: root or CAP_NET_ADMIN. Expected output is the full ruleset; a common error is reading a different table family and concluding a rule is absent. This is read-only. Treat any printed ruleset as illustrative and version-specific; nftables 1.0.x syntax is assumed.

## Small office and enterprise control sets

Small office: preventive controls are the router ACL, guest VLAN isolation, WPA2/WPA3, patched devices, and strong unique passwords. Detective controls are router logs, a simple IDS on the uplink, and periodic scans from a lab host. Corrective controls are a saved router configuration, a quarantine VLAN for an infected laptop, and a documented rebuild procedure.

Enterprise: preventive controls include redundant firewalls, 802.1X with certificates, VRF separation, egress filtering, DNSSEC, and automated hardening. Detective controls include distributed sensors, flow analytics, configuration drift detection, and a 24-hour operations centre. Corrective controls are automated blocks, orchestrated quarantine, and tested failover. Both sets implement the same categories; only scale and automation differ. [[Network-Security-Lifecycle]] explains how controls are reviewed so they do not decay.

## Design versus implementation

A design lists which control types are needed at each boundary and why. The implementation decides the exact device, rule, sensor, and threshold. A design can call for detective coverage of the payment zone while the implementation sends SPAN traffic to a collector nobody monitors. A design can call for fail-closed management access while the implementation leaves the firewall in monitor mode. Verification must therefore cover both the existence of controls and their effective behaviour. [[Network-Security-Assessment]] is the method.

## References

- "Preventive, Detective, Corrective and Recovery Controls" and "Security Controls" — vault companion series, `02-System-Security/System-Security-Fundamentals/`, 2026. Local notes. Accessed 2026-11-23.
- "Security and Privacy Controls for Information Systems and Organizations" (SP 800-53 Rev. 5) — NIST, 2020. https://doi.org/10.6028/NIST.SP.800-53r5. Accessed 2026-11-23.
- "Guide to Intrusion Detection and Prevention Systems" (SP 800-94) — NIST, 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- "Guidelines on Firewalls and Firewall Policy" (SP 800-41 Rev. 1) — NIST, 2009. https://doi.org/10.6028/NIST.SP.800-41r1. Accessed 2026-11-23.
- "Get-NetFirewallProfile (NetSecurity)" — Microsoft, PowerShell reference, current. https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile. Accessed 2026-11-23.
- "nft(8) — Linux manual page" — man-pages project, current. https://man7.org/linux/man-pages/man8/nft.8.html. Accessed 2026-11-23.
