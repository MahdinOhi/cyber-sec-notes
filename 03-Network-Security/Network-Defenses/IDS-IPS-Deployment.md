---
title: IDS and IPS Deployment
aliases:
  - IDS placement
  - IPS deployment
  - Sensor placement
tags:
  - network-security
  - detection
  - architecture
  - ids
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IDS and IPS Deployment

> [!info]+ Key idea
>
> Where a sensor is placed determines what it can see, and therefore what it can detect. IDS and IPS deployment is the practice of choosing observation and inline points, sizing sensors for the traffic, and designing the network so that detection coverage matches the threat model.

> [!important]+ Where this note sits
>
> [[IDS-Fundamentals]] and [[IPS-Fundamentals]] explain what the systems do. This note covers the physical and logical decisions: tap versus SPAN, edge versus internal placement, inline versus passive, and the performance and failure considerations that follow. [[Secure-Network-Architecture]] covers the broader design context.

---

## 1. Deployment Decisions

Every deployment answers four questions.

1. Where? Which network segments or links will be observed?
2. How? Tap, SPAN port, virtual mirror, or inline insertion?
3. What mode? Passive IDS (alert only) or inline IPS (alert and block)?
4. How big? Can the sensor handle the traffic without dropping packets?

The answers depend on the threat model, the value of the assets, and the cost of false positives and outages.

---

## 2. Capture Methods

The method used to obtain traffic affects reliability.

| Method | How it works | Strength | Weakness |
|---|---|---|---|
| Network TAP | Hardware copies the electrical or optical signal | Sees errors and every packet, including physical-layer issues | Costs hardware and requires a link insertion |
| SPAN / mirror port | Switch copies selected ports or VLANs to a monitor port | Cheap, no new hardware | Can drop copies under congestion; configuration errors are common |
| Virtual switch mirroring | Hypervisor or cloud service copies virtual traffic | Works in virtual and cloud environments | May miss some traffic; depends on platform features |
| Inline | Sensor sits in the forwarding path | Can block traffic (IPS) | Becomes a failure point; adds latency |

> [!warning]+ SPAN pitfalls
>
> A SPAN destination can receive more traffic than its link can carry, causing silent drops. A source port that is itself a trunk or an aggregated link may be partially copied. Always verify with a known test flow that the sensor sees the traffic you expect, and monitor for drop counters.

---

## 3. Placement Options

Different locations give different visibility.

```mermaid
flowchart LR
    INT["Internet"] --> EDGE["Edge router / firewall"]
    EDGE --> DMZ["DMZ<br/>public servers"]
    EDGE --> CORE["Internal core"]
    CORE --> LAN["Internal LAN"]
    CORE --> DC["Data centre / servers"]
    S1["IDS sensor"] -.->|"SPAN / TAP"| EDGE
    S2["IDS sensor"] -.->|"SPAN / TAP"| DMZ
    S3["Inline IPS"] -->|"in path"| CORE
    S4["IDS sensor"] -.->|"SPAN / TAP"| DC
```

The diagram shows a layered approach. A passive IDS at the edge watches all inbound traffic including blocked scans. A sensor in the DMZ watches traffic to public servers. An inline IPS in the core can block lateral movement. A sensor near the data centre watches high-value server traffic. Dotted lines are passive copies; the solid inline device sits in the path.

Placement choices include:

- Internet edge, before the firewall. Sees everything inbound, including reconnaissance and attacks the firewall blocks. Good for situational awareness; exposed to high traffic volume and noise.
- Demilitarized zone (DMZ, a segregated network for public-facing servers). Protects web, mail, and DNS servers, which are the most attacked assets. High value, moderate volume.
- Internal core or distribution layer. Sees east-west traffic between internal hosts, which is where lateral movement and insider activity appear.
- Inside a high-value VLAN. Focused protection of a specific segment such as payment systems or domain controllers.
- Virtual or cloud environments. Requires virtual taps or cloud mirroring; see the visibility discussion in [[Network-Security-Monitoring]].

---

## 4. Passive IDS versus Inline IPS

The choice between passive and inline deployment is a risk decision.

Passive IDS:

- Cannot affect production traffic; safe to deploy.
- Sees a copy, so a sensor failure is invisible to users.
- Cannot block; response depends on humans or other controls.

Inline IPS:

- Can stop attacks in real time.
- Adds latency and becomes part of the path.
- A failure can cause an outage; choose fail-open or fail-closed deliberately ([[IPS-Fundamentals]]).
- False positives become real blocks, so tuning must be mature first.

> [!tip]+ A common pattern
>
> Many organizations run sensors passively first, tune them for weeks, and only then enable inline blocking for a small set of high-confidence rules. Broad inline blocking is usually reserved for well-understood threats such as known malicious destinations.

---

## 5. Sizing and Performance

A sensor must process traffic faster than it arrives. Key factors include:

- Link speed and utilization. A saturated 10 Gbps link needs a sensor rated above that rate.
- Number of enabled rules. More rules, especially those with regular expressions, cost CPU.
- Inspection depth. Deep protocol analysis is more expensive than header-only matching.
- State table size. Tracking many connections consumes memory; resource-exhaustion attacks target this.
- Capture method efficiency. Tuned drivers such as AF_PACKET or PF_RING reduce packet loss on Linux.

Practical checks on a Linux sensor:

```bash
suricata --build-info | grep -i "packet capture"
cat /proc/net/dev
stat -c '%n %s' /var/log/suricata/eve.json
```

Explanation:

- `suricata --build-info` lists compiled capture support; grepping for packet capture shows which high-speed methods are available.
- `/proc/net/dev` reports per-interface counters including dropped packets and errors; rising drops indicate the sensor or monitor link is overloaded.
- `stat` shows the event file size; a file that stops growing suggests the detection engine has stalled or no traffic is arriving.

If drops occur, options include enabling faster capture methods, disabling expensive rules, adding sensors to split the load, or moving from full packet inspection to flow-based monitoring for that link.

---

## 6. Failure Scenarios and Resilience

Good design anticipates failure.

- Sensor crash. Passive sensors fail silently; monitor their health so a crash raises an alert. Inline sensors must fail-open or fail-closed by design.
- Loss of visibility. ASPAN configuration change or a replaced switch can silently stop copies. Periodic validation with known test traffic catches this.
- Performance overload. Traffic spikes can cause drops. Capacity planning and traffic shaping help.
- False-positive blocks. Inline rules that block legitimate traffic need a rapid rollback path and out-of-band management access.
- Power or network loss. Redundant power and management interfaces keep sensors reachable.

> [!warning]+ Keep out-of-band access
>
> If an inline IPS blocks your management traffic, you need another way in: a separate management network, a console connection, or physical access. Never place the only path to a critical device behind a sensor you are still tuning.

---

## 7. A Worked Placement Plan for a Small Lab

Consider an isolated lab with the ranges `192.168.56.0/24` (workstations) and `10.0.0.0/24` (servers), plus a simulated internet edge.

1. Place a passive Suricata and Zeek sensor on a SPAN port of the switch carrying the server VLAN `10.0.0.0/24`. This watches all traffic to the lab servers.
2. Place a second sensor, or a separate SPAN session, on the workstation VLAN `192.168.56.0/24` to see east-west traffic between lab machines.
3. Configure `$HOME_NET` in the Suricata configuration to include both lab ranges.
4. Validate by generating a known DNS query from a workstation and confirming it appears in Zeek's `dns.log`.
5. Run in alert-only mode while tuning rules ([[Detection-Rules]], [[IDS-False-Positives]]).
6. After a clean tuning period, consider promoting a small number of high-confidence rules to drop mode for specific lab tests, with a snapshot taken first.

This plan demonstrates the principles without touching any real network.

---

## 8. Relationship to Architecture

Sensor placement is one part of a secure network design. Segmentation ([[Internal-Network-Segmentation]]) creates the zones worth monitoring, and [[Secure-Network-Architecture]] explains how zones, trust boundaries, and controls fit together. A well-segmented network makes detection easier because traffic is funnelled through a smaller number of observable choke points. A flat network makes comprehensive monitoring much harder.

> [!warning]+ Authorized deployment only
>
> Configure taps, SPAN ports, and inline sensors only on equipment you own or are authorized to administer. Changes to switch port configuration can disrupt connectivity; take a configuration backup and have a rollback plan before making changes.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Cisco Systems. *SPAN and RSPAN Configuration Guide*. Cisco, current. https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750/software/release/12-2_55_se/configuration/guide/sc3750/swspan.html. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide: Installation and High Performance Configuration*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/install/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation: Cluster Architecture*. Zeek, current. https://docs.zeek.org/en/master/cluster/. Accessed 2026-11-23.
- Security Onion Solutions. *Security Onion Documentation: Deployment and Sensor Placement*. Security Onion, current. https://docs.securityonion.net/. Accessed 2026-11-23.
