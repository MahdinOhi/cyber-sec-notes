---
title: Intrusion Prevention System Fundamentals
aliases:
  - IPS
  - Intrusion Prevention
  - IPS Fundamentals
tags:
  - network-security
  - detection
  - ips
  - defense
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Intrusion Prevention System Fundamentals

> [!info]+ Key idea
>
> An intrusion prevention system (IPS) is an IDS that is placed directly in the path of traffic and can automatically block what it judges to be an attack. Where an IDS is a detective control that raises an alarm, an IPS is a combined detective and preventive control that can drop packets, reset connections, or redirect traffic in real time.

> [!important]+ Where this note sits
>
> [[IDS-Fundamentals]] introduces detection concepts and the shared pipeline; this note focuses on what changes when detection is given the power to act. [[IDS-IPS-Deployment]] covers where sensors are physically installed, and [[Detection-Rules]] and [[Detection-Engineering]] cover the logic that drives both systems.

---

## 1. From Detection to Prevention

An IDS normally receives a copy of traffic through a tap or monitor (SPAN) port. Because it sits off to the side, it cannot stop the original packet; the copy arrives slightly after the real packet has already reached its destination. An IPS is different: it is inline, meaning traffic flows through it. This position gives it the chance to act before the packet continues.

The difference is like a security camera versus a security guard. A camera (IDS) records a theft so you can review it later. A guard standing at the door (IPS) can physically stop the thief. The guard sees the same things the camera sees, but the guard's position allows intervention.

> [!note]+ An IPS is still a detector first
>
> Everything in [[IDS-Fundamentals]] applies to an IPS: collection, pre-processing, detection, and alerting. The IPS simply adds a prevention action after the detection decision. Good detection is therefore still the hard part; giving a bad detector the power to block makes the problem worse, not better. See [[IDS-False-Positives]].

---

## 2. Inline Placement and the Detection Pipeline

```mermaid
flowchart LR
    A["Internet or upstream"] --> B["Inline IPS<br/>inspects every packet"]
    B -->|"benign"| C["Internal network"]
    B -->|"malicious"| D["Drop / reset / redirect"]
    B --> E["Alert to console or SIEM"]
```

Because traffic must pass through the IPS, the device becomes part of the network path. The added stages compared with an IDS are:

1. Decision. After detection, the IPS decides whether the confidence and severity justify an action. Rules often have an action field such as `alert`, `drop`, or `reject`.
2. Enforcement. The IPS drops the offending packet, sends a TCP reset (a packet that tells both sides to tear down the connection), or redirects the flow to a quarantine network.
3. Fail-open versus fail-closed. If the IPS itself fails, a fail-open device lets traffic pass uninspected (availability is preserved, security is reduced); a fail-closed device blocks traffic (security is preserved, availability is lost).

> [!warning]+ Choose fail-open or fail-closed deliberately
>
> A fail-closed IPS on a critical path can turn a power loss or software crash into a network outage. A fail-open IPS can let an attack through during a failure. The right choice depends on whether availability or protection matters more for that segment. Document the decision and test it in the lab.

---

## 3. Prevention Actions

| Action | What happens | Typical use |
|---|---|---|
| Allow or pass | Packet continues normally | Explicitly trusted traffic |
| Alert | Packet continues, an alert is logged | Low-confidence or informational rules |
| Drop | Packet is silently discarded | High-confidence attack signatures |
| Reject | Packet is dropped and a TCP reset or ICMP error is sent | When the sender should know the connection was refused |
| Reset | The TCP connection is terminated | Stopping an ongoing session such as a command-and-control channel |
| Redirect or shunt | Traffic is sent to a quarantine or analysis path | Suspicious but not clearly malicious flows |
| Rate limit | The flow is slowed | Low-volume abuse such as password guessing |

Most deployments run a period in alert-only or "monitor" mode first. Operators observe which rules would fire, tune away false positives, and only then change high-confidence rules to drop. This staged rollout is a core practice in [[Detection-Engineering]].

---

## 4. Detection Methods Inside an IPS

An IPS can use the same methods as an IDS.

- Signature matching looks for known malicious byte sequences. Fast pattern matching, often implemented with engines derived from the Aho-Corasick algorithm (a method for finding many patterns in one pass), makes this efficient at high speed.
- Protocol analysis and stateful inspection check that traffic follows the rules of the protocol, such as requiring a valid TCP handshake before data. See [[Stateful-Protocol-Analysis]].
- Anomaly and behaviour detection compare traffic to baselines. See [[Anomaly-Based-Detection]] and [[Network-Behavior-Based-Detection]].
- Reputation and threat intelligence block traffic to or from addresses known to be malicious.

Because an IPS blocks in real time, speed is critical. A sensor that cannot keep up either drops legitimate traffic or, worse, fails to inspect some packets. Performance is therefore a first-order design concern, discussed in [[IDS-IPS-Deployment]].

---

## 5. A Concrete Inline Rule

Suricata can act as an IDS or an IPS; the action keyword in the rule decides. The following rule drops Simple Network Management Protocol (SNMP, a protocol for managing network devices) traffic from a lab host that is not allowed to talk to the management network.

```text
drop udp 192.168.56.0/24 any -> 10.0.0.0/24 161 \
    (msg:"LAB Unauthorized SNMP query"; \
     sid:1000020; rev:1;)
```

Field by field:

- `drop` is the action. In inline mode Suricata discards matching packets. In IDS mode the same rule would only alert.
- `udp` is the transport protocol.
- `192.168.56.0/24 any` restricts the source to the lab subnet and any port.
- `-> 10.0.0.0/24 161` targets the management subnet on UDP port 161, the standard SNMP port.
- `msg` is the alert text; `sid` and `rev` identify and version the rule.

Before loading rules into a production sensor, validate them with:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

Purpose: test configuration and rule syntax without capturing live traffic. `-T` is test mode, `-c` selects the configuration file, and `-v` increases verbosity. Run as root because Suricata expects to configure capture interfaces. Expected output ends with a line confirming the configuration was loaded successfully; syntax errors are printed with the offending rule and line number. This is explained further in [[Detection-Rules]].

> [!warning]+ Blocking can break access
>
> A `drop` rule that matches your own management traffic can lock you out of a device. Always include explicit `pass` rules for management addresses, test in a lab, and keep out-of-band access available. This warning applies equally to firewall rules described in the firewall section of this module.

---

## 6. Advantages and Disadvantages

Advantages of an IPS:

- It can stop an attack in progress, before the exploit reaches the target.
- It provides a single enforcement point for many protected hosts.
- It can reset command-and-control sessions and block known malicious infrastructure quickly.

Disadvantages:

- False positives become outages: blocking legitimate traffic is worse than a spurious alert.
- It adds latency and becomes a single point of failure.
- Encrypted traffic limits what it can inspect, the same as an IDS.
- Skilled attackers can sometimes evade it by fragmenting packets or exploiting normalization differences, which is one reason detection must be layered.
- Throughput limits can force operators to disable expensive inspection during traffic spikes.

---

## 7. IPS Versus Firewall

It is easy to confuse the two because both can drop packets. The difference is the basis of the decision.

| Question | Firewall | IPS |
|---|---|---|
| What does it evaluate? | Addresses, ports, protocol, connection state | Patterns, protocol anomalies, behaviour, signatures |
| Where does policy come from? | Explicit allow and deny rules defined by admins | Detection rules and models describing attacks |
| Typical decision | Is this traffic permitted? | Is this traffic malicious? |
| Response to unknown threats | None unless policy is updated | Possible with anomaly or behaviour detection |

In practice the functions overlap in next-generation firewalls, which bundle an IPS engine with access control. The conceptual distinction still matters: a firewall implements policy, an IPS implements threat detection with enforcement.

---

## 8. Operational Best Practices

1. Start in monitor mode. Observe what would be blocked before enabling drops.
2. Whitelist deliberately. Add explicit pass rules for management and critical flows.
3. Prioritize rules by confidence. Only the highest-confidence rules should drop; the rest should alert.
4. Monitor sensor health. Track packet loss, CPU load, and interface errors.
5. Plan for failure. Decide fail-open or fail-closed per segment and test it.
6. Keep rules current but reviewed. Automated feeds are useful but should be validated against your environment.
7. Measure outcomes. Track blocked attacks, false blocks, and the mean time to tune after a new rule set.

> [!warning]+ Authorized use only
>
> All configuration examples assume an isolated lab using `192.168.56.0/24` or `10.0.0.0/24`. Do not enable inline blocking on a network you do not own, and take a snapshot or have rollback access before changing a sensor from alert to drop mode.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide: Setting up IPS inline for Linux*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/install/ips.html. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata Rule Actions*. Open Information Security Foundation, current. https://docs.suricata.io/en/latest/rules/rules.html#rule-action. Accessed 2026-11-23.
- Cisco Systems. *Cisco IPS and NGIPS Configuration Guides*. Cisco, current. https://www.cisco.com/c/en/us/support/security/ips-sensor-software/products-installation-and-configuration-guides-list.html. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
