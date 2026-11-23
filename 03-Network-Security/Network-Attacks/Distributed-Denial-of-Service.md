---
title: Distributed Denial of Service
aliases:
  - DDoS
  - Botnet DDoS
  - Distributed DoS
tags:
  - network-security
  - denial-of-service
  - botnet
  - command-and-control
type: attack-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Distributed Denial of Service

> [!info]+ Key idea
>
> A distributed denial-of-service (DDoS) attack scales resource exhaustion by controlling many hosts at once. A command-and-control (C2) channel tells the bots when and what to send, and reflection or amplification can multiply the volume so that a small number of bots saturates a large victim.

## 1. From DoS to DDoS

A single-host DoS attack is limited by that host's bandwidth and by how quickly a defender can block one source address. Distribution removes both limits. If an attacker controls 10,000 machines, blocking one address changes little, and the aggregate bandwidth can exceed a large organisation's Internet link.

The machines in a botnet (a network of compromised computers) are often called bots or zombies. Their owners usually do not know they are involved. Bots are recruited through malware, phishing, or exploitation of unpatched services. DDoS-as-a-service markets let a customer rent an existing botnet without building one, which lowers the technical barrier.

This note builds on [[DoS-Fundamentals]]. It focuses on architecture and scale; the individual flood types are covered in [[SYN-Flood]], [[UDP-Flood]], [[ICMP-Flood]], [[DNS-Amplification]], [[NTP-Amplification]], [[HTTP-Flood]], and [[Reflection-Attacks]].

## 2. Botnet architecture

### 2.1 Roles

- Bot ( zombie ): an infected host that runs the attack code and receives instructions.
- Handler or C2 server: the system that issues commands to bots. In older designs a separate handler layer relayed commands; modern botnets often use a single logical C2 infrastructure with many domains or addresses.
- Attacker or operator: the human or group directing the campaign.
- Reflectors or amplifiers: innocent third-party servers that reply to spoofed requests and thereby send traffic to the victim. They are not infected.

### 2.2 Command-and-control models

| Model | How bots find instructions | Strength for attacker | Weakness for attacker |
|---|---|---|---|
| Centralised IRC or HTTP | Connect to a fixed server or website | Simple, low latency | Server can be seized or blocked |
| Domain generation algorithm (DGA) | Compute many possible domains; try them until one resolves | Resilient to takedown | Detectable by DNS monitoring |
| Peer-to-peer (P2P) | Bots exchange commands with neighbours | No single point to remove | Complex, higher overhead |
| Fast-flux DNS | C2 address changes rapidly via short TTL records | Hides the real server | Leaves DNS query patterns |

### 2.3 Architecture diagram

```mermaid
flowchart TB
    OP["Operator / customer"] -->|"instructions"| C2["C2 infrastructure<br/>HTTP, DGA, or P2P"]
    C2 -->|"commands"| B1["Bot 1"]
    C2 -->|"commands"| B2["Bot 2"]
    C2 -->|"commands"| B3["Bot N"]
    B1 -->|"direct flood"| V["Victim network"]
    B2 -->|"spoofed requests, source = victim"| R1["Open DNS resolver"]
    B3 -->|"spoofed requests, source = victim"| R2["Open NTP server"]
    R1 -->|"amplified responses"| V
    R2 -->|"amplified responses"| V
    UP["Upstream ISP filters"] -.->|"should block spoofed source"| B1
    SCR["Scrubbing / Anycast"] -.->|"absorbs and cleans"| V
```

The diagram shows two parallel paths. The direct path sends attack traffic from bots to the victim. The reflected path sends small requests with a forged source address (see [[IP-Spoofing]]) to open servers; those servers reply to the victim. The dotted lines are defensive points: ingress filtering at the bot's ISP should stop spoofed packets, and a scrubbing service can absorb what arrives.

## 3. Packet-level behaviour

DDoS is not one packet format. Each constituent attack uses the header of its own protocol, but the fields used to control and trace the campaign are consistent.

| Layer | Field | Attacker use | Defensive signal |
|---|---|---|---|
| IP | Source address | Forged in reflection; real in direct bot traffic | Mismatch with expected prefix, or many sources in one prefix |
| IP | Destination address | Victim address or a broadcast address in historical attacks | Concentration on one destination |
| IP | Time to Live | May be set uniformly by attack tooling | Unusual TTL clustering across sources |
| UDP | Source port | Often a fixed high port or the service port | Repeated identical source ports |
| TCP | Flags | SYN-only for handshake abuse | SYN without matching ACK |
| DNS | QTYPE and QNAME | ANY or long labels to enlarge responses | Spike in a rarely used record type |

A C2 message itself often uses ordinary HTTPS, which makes it hard to distinguish from normal web browsing. Detection then relies on destination reputation, timing (many bots contacting a new domain at the same moment), and DNS query patterns rather than a unique packet signature.

## 4. Normal versus abnormal flow

A normal service sees many clients with varied request sizes, varied source addresses spread across networks, and a stable ratio of requests to responses. A DDoS campaign shows several abnormalities at once:

- A sharp rise in the number of unique sources, or a sharp rise in traffic from a small number of sources.
- A jump in packets per second with very small packets, or a jump in bits per second from large responses the victim never requested.
- A high response-to-request ratio from external servers, the fingerprint of reflection.
- Repeating packet content — identical TTL, identical options, identical payload length — across many sources, because the same tool generated them.

The abnormal flow is important: a single large file download is high bandwidth but normal. A thousand simultaneous small requests to one endpoint from geographically unrelated addresses is abnormal.

## 5. Mechanism: how amplification multiplies a small botnet

The attacker does not need to control the reflectors. The sequence is:

1. The bot sends a request to an open service, but writes the victim's address in the IP source field instead of its own.
2. The open service replies to the source address it sees — the victim.
3. If the reply is larger than the request, the attacker gains an amplification factor.

```mermaid
sequenceDiagram
    participant B as Bot
    participant R as Open reflector
    participant V as Victim
    B->>R: UDP query, spoofed source = V (60 bytes)
    Note over R: Resolver processes query normally
    R->>V: Response (3000 bytes)
    Note over V: Victim receives unsolicited response
    B->>R: Second query (60 bytes)
    R->>V: Second response (3000 bytes)
```

Illustrative calculation using lab numbers:

```text
Request size = 60 bytes; response size = 3000 bytes
Amplification ratio = 3000 / 60 = 50x
One bot at 2 Mbps of requests -> 50 x 2 = 100 Mbps arriving at victim
20 bots -> 2000 Mbps = 2 Gbps at the victim
Victim link = 1 Gbps -> link saturated; legitimate traffic dropped
```

The same arithmetic applies to [[DNS-Amplification]] and [[NTP-Amplification]]. The defence that breaks this chain is anti-spoofing: if the bot's Internet provider drops packets whose source address is not in its own address space, the forged request never reaches the reflector (RFC 2827).

## 6. Weaknesses exploited

- Trust in the source address. IP originally did not verify that a packet's source address belongs to the sender.
- Open services. DNS resolvers and time servers that answer anyone become reflectors.
- Finite state. Firewalls, load balancers, and servers keep per-connection state that can be exhausted ([[Resource-Exhaustion]], [[Connection-Exhaustion]]).
- Always-on connectivity. Bots are online for long periods and can be activated simultaneously.

## 7. Impact

- Complete or partial loss of service during the attack, and sometimes after it if devices remain in a degraded state.
- Collateral damage to shared infrastructure: a scrubbing provider or upstream link can itself become congested.
- Operational cost: emergency engineering, provider fees, and forensic investigation.
- Strategic use as diversion, where the DDoS distracts defenders while another intrusion occurs.

## 8. Detection

Detection combines network telemetry and threat intelligence. [[DDoS-Detection]] explains the full pipeline; the DDoS-specific signals are:

- Botnet intelligence: known C2 domains, known bot IP ranges, and malware signatures.
- Correlation: many endpoints contacting the same new domain within a short window.
- Volume: bps and pps above baseline, often measured per destination prefix.
- Reflection fingerprint: response traffic from many servers that the victim did not query.
- Application signals: per-endpoint request rate and repetitive user-agent strings.

Example Suricata rule concept for repeated small UDP requests to port 53 from one source, which could indicate an amplification attempt. This is an alert, not a block.

```text
alert udp any any -> any 53 (msg:"LAB Possible DNS amplification request"; threshold: type both, track by_src, count 50, seconds 1; sid:900010; rev:1;)
```

Purpose: alert when a single source sends more than 50 DNS queries per second. Arguments: `track by_src` groups by source IP; `count 50, seconds 1` sets the rate. Privileges: read access to the monitored interface. Expected output: an alert with source and destination addresses. Common error: legitimate resolvers and caching servers can also exceed this rate; tune with a whitelist. Verify against a prepared lab capture, never against a public address.

## 9. Prevention, mitigation, and limitations

- Reduce bot recruitment: patching, endpoint protection, and strong credentials stop hosts becoming bots in the first place.
- Deny spoofed packets at the network edge and ask providers to do the same (RFC 2827).
- Close open resolvers and time servers so they cannot act as reflectors.
- Absorb large floods with Anycast and content delivery networks; see [[DDoS-Mitigation]].
- Protect state with SYN cookies, connection limits, and firewall session limits.
- Keep a provider contact and a response runbook; speed of reaction limits damage.

Limitations: a well-distributed application-layer attack may stay below volumetric thresholds, and any static blocklist will miss new bots. No single control stops every DDoS; layered defence is required.

## 10. Engineering and current practice

Large providers operate scrubbing centres that advertise the victim's prefix via Anycast, divert traffic, clean it, and return only legitimate flows. Detection-to-mitigation time is often measured in seconds and driven by automation that announces a more specific route or BGP Flowspec rule. The trade-off is that a diversion can cause a brief routing change and must be coordinated to avoid breaking legitimate paths. At the enterprise level, the practical pattern is: rely on the provider for volumetric attacks, keep local controls for state and application attacks, and rehearse the escalation path.

## 11. Related notes

- [[DoS-Fundamentals]] — the resource model and attack classes.
- [[Amplification-Attacks]], [[Reflection-Attacks]] — the multiplying mechanisms.
- [[Command-and-Control-Traffic]] — C2 detection in more depth.
- [[Network-Security-Monitoring]] — the telemetry that reveals a campaign.
- [[IP-Spoofing]] — the prerequisite for reflection.
- [[DDoS-Mitigation]] — defence architecture.

## References

- [RFC 2827: Network Ingress Filtering: Defeating Denial of Service Attacks which employ IP Source Address Spoofing](https://www.rfc-editor.org/rfc/rfc2827) — IETF, 2000. Accessed 2026-11-23.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-23.
- [MITRE ATT&CK: Network Denial of Service, T1498](https://attack.mitre.org/techniques/T1498/) — MITRE, current. Accessed 2026-11-23.
- [MITRE ATT&CK: Application Layer Protocol, T1071](https://attack.mitre.org/techniques/T1071/) — MITRE, current. Accessed 2026-11-23.
- [NIST SP 800-41 Rev. 1: Guidelines on Firewalls and Firewall Policy](https://doi.org/10.6028/NIST.SP.800-41r1) — NIST, 2009. Accessed 2026-11-23.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — CISA, current. Accessed 2026-11-23.
