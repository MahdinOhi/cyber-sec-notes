---
title: Intrusion Detection System Fundamentals
aliases:
  - IDS
  - Intrusion Detection
  - IDS Fundamentals
tags:
  - network-security
  - detection
  - ids
  - defense
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Intrusion Detection System Fundamentals

> [!info]+ Key idea
>
> An intrusion detection system (IDS) is a device or application that watches network traffic or host activity, compares it against a model of what is suspicious, and produces an alert when something matches. Unlike a firewall, an IDS does not block traffic; it observes and reports so that a human or an automated system can decide what to do.

> [!important]+ Where this note sits
>
> This is the conceptual foundation for the rest of the IDS/IPS section. [[IPS-Fundamentals]] adds the blocking behaviour, [[Network-Based-IDS]] and [[Host-Based-IDS-Network]] cover the two deployment families, and [[Detection-Engineering]] explains how the rules are built and maintained. Read [[IDS-False-Positives]] and [[IDS-False-Negatives]] for the two failure modes that dominate real operations.

---

## 1. What an IDS Is and Why It Exists

A firewall answers the question "is this traffic allowed by policy?" An intrusion detection system answers a different question: "does this traffic or activity look like an attack?" A firewall applies a relatively small set of explicit allow and deny rules. An IDS applies a much larger collection of patterns and behavioural models that describe malicious activity.

The two are complementary. A firewall might allow Hypertext Transfer Protocol (HTTP, the protocol behind web pages) to a web server because the business needs it. An IDS can still notice that one of those allowed HTTP requests contains a Structured Query Language (SQL, a database query language) injection payload, because the request is permitted by policy but malicious in intent.

The need for IDS comes from a basic limitation of prevention. No matter how carefully a network is designed, new vulnerabilities appear, misconfigurations happen, and attackers find paths that policy did not anticipate. Detection provides a second line of defence: even if an attacker gets through the firewall, the IDS can raise an alarm so the attack is noticed, investigated, and stopped before it completes.

> [!note]+ The detective control in the CIA model
>
> Security controls are often grouped as preventive (stop an attack), detective (notice an attack), and corrective (recover from one). An IDS is a classic detective control. In terms of the [[Confidentiality-Integrity-and-Availability]] model, it helps protect all three by revealing attempts to steal data, alter data, or disrupt service.

---

## 2. A Short History

The idea grew out of audit logging in the 1970s and 1980s. Researchers such as James Anderson described how system audit records could be used to spot security violations, and Dorothy Denning published a landmark model in 1987 that proposed statistical profiles of normal behaviour and rules that signalled deviations.

Early commercial systems in the 1990s were mostly host based, examining operating system audit logs. As networks grew, network-based systems emerged that could watch traffic at a single point and protect many machines. Tools such as Snort, released by Martin Roesch in 1998, made signature-based network detection accessible and effectively created the open-source network IDS tradition. Suricata and Zeek (formerly Bro) later extended this with multi-threading, scriptable analysis, and rich connection logs.

NIST captured the accumulated practice in Special Publication 800-94, *Guide to Intrusion Detection and Prevention Systems*, published in 2007. That document remains a standard reference for terminology, deployment, and management even though the products have evolved.

---

## 3. Core Terminology

Precise vocabulary matters because vendors and documents use these words in specific ways.

- Alert or alarm. A message produced when the IDS believes it has seen something suspicious.
- Event. A single observable occurrence, such as one packet, one log entry, or one connection.
- Sensor. The component that collects and inspects data. A network sensor has a network interface; a host sensor has access to local logs and processes.
- Signature. A pattern that describes a known threat. A simple signature might match a specific byte sequence in a packet payload.
- False positive. An alert for activity that is actually benign. See [[IDS-False-Positives]].
- False negative. A real attack that produced no alert. See [[IDS-False-Negatives]].
- True positive. A real attack that correctly produced an alert.
- True negative. Benign activity that correctly produced no alert.
- Sensitivity. How willing the system is to alert. High sensitivity catches more attacks but produces more false positives.
- Specificity. How selective the system is. High specificity produces fewer false positives but can miss novel attacks.

> [!tip]+ Think of a smoke alarm
>
> A sensitive smoke alarm goes off when you burn toast (false positive) but is unlikely to miss a real fire. A specific alarm never goes off for toast but might only trigger with a large, obvious fire. Detection engineering is largely the art of balancing these two, which is the subject of [[Detection-Engineering]].

---

## 4. The Detection Pipeline

Every IDS, regardless of product, implements a pipeline: a sequence of stages that turn raw packets or logs into an alert. Understanding the pipeline is the single most useful mental model in this section, because tuning, troubleshooting, and evading an IDS all happen at specific stages.

```mermaid
flowchart LR
    A["1. Collection<br/>capture packets or logs"] --> B["2. Pre-processing<br/>decode, normalize, reassemble"]
    B --> C["3. Detection<br/>match signatures or models"]
    C --> D["4. Correlation<br/>combine related events"]
    D --> E["5. Alerting<br/>store, display, forward"]
    E --> F["6. Response<br/>human triage or automation"]
```

The stages are described below.

1. Collection. A network sensor captures copies of packets, typically through a network tap (a hardware device that copies traffic) or a switch port configured as a monitor or SPAN port (Switched Port Analyzer, a Cisco term for a port that receives copies of traffic from other ports). A host sensor reads local audit logs, process listings, or system call traces. If the sensor never sees the traffic, nothing downstream can help; this is the first cause of false negatives.

2. Pre-processing. Raw packets are decoded from the Ethernet frame up through IP and TCP or User Datagram Protocol (UDP). The sensor normalizes (standardizes) the data, handles IP fragmentation (where a large packet is split into smaller pieces), and performs TCP stream reassembly (reconstructing the ordered byte stream from individual segments). Pre-processors also parse specific protocols such as HTTP, DNS, or Transport Layer Security (TLS, the encryption protocol described in [[TLS]]). Many attacks work by exploiting differences between how the IDS and the target host reassemble traffic, so this stage is a major focus of evasion research.

3. Detection. The normalized data is compared against detection logic. Signature-based detection compares byte patterns and protocol fields. Anomaly-based detection compares behaviour against a learned baseline. Stateful protocol analysis checks whether the traffic obeys the rules of the protocol. These three approaches are covered in [[Network-Signature-Based-Detection]], [[Anomaly-Based-Detection]], and [[Stateful-Protocol-Analysis]].

4. Correlation. Individual events are combined to find patterns that no single event reveals, such as ten failed logins followed by a success. See [[Alert-Correlation]].

5. Alerting. The result is written to a log, shown on a console, or forwarded to a security information and event management (SIEM, a central system that collects and analyses security logs) platform.

6. Response. A person triages the alert, or in the case of an intrusion prevention system ([[IPS-Fundamentals]]), the system may block traffic automatically.

---

## 5. Detection Approaches Compared

| Approach | How it decides | Strength | Weakness | Main note |
|---|---|---|---|---|
| Signature based | Matches known patterns | Precise, few false positives for known attacks | Cannot detect unknown attacks | [[Network-Signature-Based-Detection]] |
| Anomaly based | Compares to a baseline of normal | Can spot novel attacks | More false positives, needs training | [[Anomaly-Based-Detection]] |
| Stateful protocol analysis | Checks protocol rules and state | Catches protocol abuse | Costly, needs deep parsers | [[Stateful-Protocol-Analysis]] |
| Behaviour based | Models sequences and relationships across entities | Detects slow, low-and-slow attacks | Complex, needs context | [[Network-Behavior-Based-Detection]] |

Most practical systems combine several approaches. A typical network IDS uses signatures for speed and precision, protocol parsers for normalization, and correlation for context.

---

## 6. Host-Based vs Network-Based IDS

The two deployment families differ in what they can see.

A network-based IDS ([[Network-Based-IDS]]) sees traffic on a wire. It is easy to deploy one sensor for many hosts, it is largely invisible to attackers, and it can see attacks that never reach a host because they are blocked elsewhere. Its weakness is encrypted traffic: if the payload is encrypted with TLS, the sensor sees only packet headers and lengths. It can also miss attacks that stay entirely inside one host.

A host-based IDS ([[Host-Based-IDS-Network]]) runs on the machine itself. It can see decrypted data, local process activity, file changes, and log entries. Its weaknesses are that it must be installed and maintained on every host, it consumes host resources, and a compromised host may be able to disable it.

> [!warning]+ Encryption changes what an IDS can see
>
> As HTTPS and encrypted DNS become universal, a purely network-based IDS loses visibility into payloads. Modern deployments compensate with metadata analysis (flow records, TLS fingerprints, DNS query names where visible), host sensors, and inspection at points where traffic is decrypted. This is a central design challenge described in [[Network-Security-Monitoring]].

---

## 7. What a Detection Looks Like

To make this concrete, consider a simple rule written in the Snort or Suricata rule language. This rule detects Domain Name System (DNS, the system that translates names to addresses) queries to a suspiciously long domain name, a common sign of DNS tunneling (hiding data in DNS queries).

```text
alert udp any any -> any 53 (msg:"Suspicious long DNS query"; \
    content:"|01 00|"; depth:2; \
    pcre:"/(?:[a-z0-9-]{40,}\.){2,}[a-z]{2,}$/i"; \
    sid:1000001; rev:1;)
```

Field by field:

- `alert` is the action; a matching packet produces an alert.
- `udp` is the protocol.
- `any any` is the source address and port (any source).
- `->` is the direction operator, from source to destination.
- `any 53` is the destination address and port, here the standard DNS port.
- `msg` is the human-readable alert text.
- `content:"|01 00|"; depth:2;` looks for the raw bytes of a DNS transaction ID pattern near the start of the payload.
- `pcre` applies a regular expression (a pattern-description language) to find two or more very long labels, a typical tunneling signature.
- `sid` is the signature identifier; `rev` is the rule revision number.

The rule is stored in a local rules file and loaded by the sensor. Suricata can validate the file before starting with `suricata -T -c`, a syntax-check mode explained in [[Detection-Rules]].

An alert produced by this rule would normally include a timestamp, the rule message, the source and destination IP addresses and ports, the protocol, the signature identifier, and a reference to the packet or flow. This is the raw material that an analyst triages.

---

## 8. Strengths and Limitations

An IDS provides broad visibility into network and host activity, preserves evidence in the form of alerts and logs, and can detect attacks that prevention missed. It is essential for compliance, incident response, and threat hunting (proactively searching for signs of compromise).

Its limitations are equally important.

- It reports, it does not stop. Unless paired with an IPS, an alert may arrive after damage is done.
- It depends on placement. Traffic that never crosses the sensor is invisible.
- Encryption hides payloads from network sensors.
- Signatures lag behind new attacks; anomaly systems produce noise.
- Alerts need people. An unmonitored IDS is little more than an expensive log generator.

These limits explain why detection is one layer in defence in depth ([[Network-Defense-in-Depth]]) rather than a complete solution.

---

## 9. Management and Lifecycle

Operating an IDS is a continuous cycle rather than a one-time installation.

1. Define scope. Decide which assets and traffic matter most.
2. Choose placement. Select tap or SPAN points that cover the paths of interest.
3. Tune. Disable irrelevant rules, suppress known-good noise, and adjust thresholds. This is the subject of [[IDS-False-Positives]].
4. Monitor. Watch the sensor health as well as its alerts; a crashed sensor produces no alerts.
5. Validate. Periodically run safe test traffic in the lab to confirm that expected rules fire, which guards against false negatives.
6. Update. Keep signatures and software current as new threats appear.
7. Review. Measure metrics such as alert volume, true-positive rate, and mean time to detect.

> [!warning]+ Authorized use only
>
> Generate test traffic only in an isolated lab you control: local virtual machines, containers, or prepared packet captures. Never probe public systems or capture third-party traffic. The examples in this section use private ranges such as `192.168.56.0/24` and assume a lab sensor.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- Roesch, M. *Snort: Lightweight Intrusion Detection for Networks*. USENIX LISA, 1999. https://www.usenix.org/legacy/events/lisa99/roesch.html. Accessed 2026-11-23.
- Suricata Documentation Team. *Suricata User Guide*. Open Information Security Foundation, current. https://docs.suricata.io/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- Denning, D. E. *An Intrusion-Detection Model*. IEEE Transactions on Software Engineering, 13(2), 1987. https://doi.org/10.1109/TSE.1987.232894. Accessed 2026-11-23.
- Cisco Systems. *SPAN and RSPAN Configuration Guide*. Cisco, current. https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3750/software/release/12-2_55_se/configuration/guide/sc3750/swspan.html. Accessed 2026-11-23.
