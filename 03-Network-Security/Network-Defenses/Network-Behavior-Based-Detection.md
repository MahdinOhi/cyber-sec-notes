---
title: Network Behavior-Based Detection
aliases:
  - Behavior-based detection
  - Network behavior analytics
  - NBA
tags:
  - network-security
  - detection
  - behavior
  - threat-hunting
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Network Behavior-Based Detection

> [!info]+ Key idea
>
> Network behavior-based detection models how entities such as users, hosts, and services normally interact, then looks for sequences and relationships that indicate malicious intent. Where anomaly detection asks "is this value unusual?", behaviour detection asks "does this pattern of actions make sense for this entity in this context?"

> [!important]+ Where this note sits
>
> [[Anomaly-Based-Detection]] covers statistical deviation from a baseline. This note covers the richer, context-aware analysis of sequences and relationships. [[Alert-Correlation]] is the operational mechanism that many behaviour systems use, and [[Network-Behavior-Based-Detection]]'s close relative [[Network-Anomaly-Detection]] approaches the problem from the monitoring side.

---

## 1. Beyond Single Events

Most attacks are not one packet or one event; they are a story told across many events and often across long periods. A single failed login is ordinary. Ten failed logins followed by a success is suspicious. A host talking to an unusual address is normal if it is a software update. The same host talking to that address every five minutes for a week, just after each backup job, is a command-and-control pattern.

Behaviour-based detection looks for these stories. It adds three dimensions that simple anomaly scoring lacks:

- Sequence. The order of events matters. Failed logins then success is different from success then failed logins.
- Relationship. Two entities that never communicate suddenly exchanging large amounts of data is significant even if each is individually normal.
- Context. The same action can be benign or malicious depending on the time, the user role, and what happened before.

This is why behaviour detection is closely tied to [[Alert-Correlation]] and to the richer logs produced by tools such as Zeek ([[Network-Based-IDS]]).

---

## 2. Entities, Relationships, and Graphs

Behaviour systems naturally model a network as a graph.

- Nodes (entities): hosts, users, IP addresses, domains, certificates, processes.
- Edges (relationships): "host A connected to host B", "user U logged into host H", "certificate C was seen on server S".

Attacks leave traces in the graph. Lateral movement (covered in Module 2) appears as a host suddenly connecting to many internal hosts it never touched before. A compromised account appears as a user authenticating to machines outside their normal set. A command-and-control channel appears as a recurring, low-volume connection to a rare external destination.

```mermaid
flowchart LR
    U["User account"] -->|"logs into"| H1["Workstation A"]
    H1 -->|"new: connects to"| H2["Server B"]
    H1 -->|"new: connects to"| H3["Server C"]
    H1 -->|"periodic, low volume"| EXT["Rare external host"]
    EXT -.->|"identified as"| C2["Command-and-control"]
```

The diagram shows a graph fragment. The solid labelled edges are observed relationships; the dotted edge is the analyst's interpretation. The system's job is to surface the two "new" edges and the periodic external connection as a coherent story rather than three unrelated alerts.

---

## 3. Behavioural Techniques

Several concrete techniques fall under this label.

- Sequence rules. Explicit patterns such as "N failed authentications followed by a success within T minutes, from one source". These are transparent and easy to tune.
- Stateful session analysis. Tracking the state of a connection across many packets to detect protocol misuse; see [[Stateful-Protocol-Analysis]].
- Peer-group analysis. Comparing an entity to others in the same role, rather than to a global average.
- Graph analytics. Measuring centrality, new connections, or unusual paths through the network graph.
- Machine learning. Models such as clustering or recurrent neural networks can learn complex patterns, but they trade explainability for power.
- Threat-intelligence enrichment. Marking entities known to be malicious so that any relationship to them raises the severity.

> [!note]+ Behaviour versus anomaly, again
>
> The two overlap heavily in commercial products. A useful mental split: anomaly detection is feature-centric (one measurement far from a norm), while behaviour detection is entity- and sequence-centric (a pattern of actions across time and relationships). Both usually rely on a learned or explicitly defined notion of normal.

---

## 4. Worked Example: Detecting Lateral Movement

Lateral movement is when an attacker, having compromised one machine, moves to others. A behaviour rule might combine several Zeek logs.

Signals to correlate:

1. A successful SSH ([[SSH]]) login to workstation A from an unusual source.
2. Within ten minutes, workstation A initiates SSH connections to several internal servers it has never contacted.
3. Those connections are successful and short.
4. One of the target servers then starts an outbound connection to a rare external address.

A simplified pseudo-rule expressed as a logic statement:

```text
IF host H has no prior SSH history with set S
AND H connects to 3 or more distinct hosts in S within 600 seconds
AND at least one target in S later contacts a low-reputation external IP
THEN raise "possible lateral movement" with severity HIGH
```

This is shown as a logic statement, not executable code, because real implementations depend on the SIEM or analytics platform. Zeek provides `conn.log` and `ssh.log` data; the SIEM performs the correlation described in [[Alert-Correlation]].

```bash
# Illustrative: list SSH connections from a lab host in a Zeek log
awk -F '\t' '$1 !~ /^#/ && $3=="192.168.56.10" && $6==22 {print $3, $5, $9}' conn.log
```

Explanation: `awk` filters tab-separated `conn.log` rows to those where the originating host (`$3`) is the lab host and the responding port (`$6`) is 22 (SSH), then prints the source, destination, and connection state. Field positions must be checked against the log header for your Zeek version. Only run this on captures from your own lab.

---

## 5. Worked Example: Detecting Command-and-Control Beacons

Command-and-control (C2) traffic is often designed to look harmless: small, regular connections to an external host. Behaviour detection looks for the regularity itself.

Features:

- Inter-arrival time between connections (is it suspiciously constant, e.g. every 60 seconds plus small jitter?).
- Destination reputation and first-seen date.
- Data volume (small and consistent).
- Symmetry (a small request followed by a small response).

A system might compute a "beacon score" combining regularity and destination rarity, then alert when it crosses a threshold. This is a behaviour pattern, not a signature of any particular malware family, so it can detect new malware that reuses the same communication pattern.

> [!warning]+ Regularity is not proof
>
> Monitoring agents, NTP (Network Time Protocol), and software updaters all create regular traffic. Peer-group analysis and known-good inventories are essential to avoid flooding analysts with false positives. This is the same tuning discipline described in [[IDS-False-Positives]].

---

## 6. Detecting Low-and-Slow Attacks

Low-and-slow attacks deliberately stay below per-event thresholds: password guessing one attempt per hour, data exfiltration a few kilobytes at a time, scanning one port per day. Signature and simple anomaly methods struggle because each individual event is normal.

Behaviour detection handles this by aggregating over long windows and looking at cumulative deviation and sequence. For example, tracking "failed logins per user per day" over a 30-day baseline can reveal a slow brute-force campaign that a five-minute window misses. This requires retaining metadata for weeks or months, which has storage and privacy implications.

---

## 7. Strengths and Limitations

Strengths:

- Detects novel attacks and tactics that have no signature.
- Captures intent through sequences and relationships, reducing some false positives compared with raw anomaly scoring.
- Works on metadata, so it survives encryption better than payload signatures.
- Maps naturally to attacker tactics such as those in the MITRE ATT&CK framework.

Limitations:

- Requires rich, well-correlated telemetry and accurate time synchronization.
- Complex to build and tune; misconfigured peer groups or baselines create noise.
- Machine-learning variants can be opaque, making alerts hard to explain and defend.
- Attackers can blend in by mimicking normal behaviour or operating slowly.
- Privacy concerns arise when monitoring user behaviour in detail.

---

## 8. Operational Guidance

1. Define the entities and relationships that matter in your environment before choosing tools.
2. Ensure comprehensive, time-synchronized telemetry from network sensors ([[Network-Based-IDS]]) and host sensors ([[Host-Based-IDS-Network]]).
3. Start with transparent sequence rules; add machine learning only where rules are insufficient.
4. Enrich with asset criticality so that behaviour involving high-value systems is prioritized.
5. Tune against known-good behaviour and maintain an inventory of legitimate automation.
6. Retain metadata long enough to see slow patterns, subject to policy.
7. Measure success by incidents found, not alerts generated.

> [!warning]+ Authorized use only
>
> Behaviour monitoring must operate within organizational policy and law. Use lab data and prepared captures for learning. Do not monitor third parties or collect data you are not authorized to collect.

---

## References

- Scarfone, K. and Mell, P. *NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST, February 2007. https://doi.org/10.6028/NIST.SP.800-94. Accessed 2026-11-23.
- MITRE. *MITRE ATT&CK Framework*. MITRE, current. https://attack.mitre.org/. Accessed 2026-11-23.
- Zeek Project. *Zeek Documentation*. Zeek, current. https://docs.zeek.org/en/master/. Accessed 2026-11-23.
- Cisco Systems. *Cisco Secure Network Analytics documentation*. Cisco, current. https://www.cisco.com/c/en/us/products/security/stealthwatch/index.html. Accessed 2026-11-23.
- Microsoft. *Microsoft Defender for Identity documentation*. Microsoft Learn, current. https://learn.microsoft.com/en-us/defender-for-identity/. Accessed 2026-11-23.
