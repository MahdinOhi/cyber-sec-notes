---
title: Network Traffic Baselines
aliases:
  - Traffic Baseline
  - Network Behavior Baseline
  - Normal Traffic Profile
tags:
  - packet-analysis
  - baseline
  - detection
  - traffic-analysis
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Network Traffic Baselines

> [!info]+ Key idea
>
> A traffic baseline is a measured description of what normal looks like on a specific network. Without one, every unusual packet is a guess and every alert is noise. Building a baseline means measuring protocol mix, conversation patterns, packet sizes, timing, and host behaviour over time, then using those measurements to decide what deserves attention.

## Why baselines come first

Security analysis is fundamentally a comparison. To decide whether a packet is suspicious, you need a reference for ordinary traffic on the same network. A DNS query to a strange domain means little if that network normally generates thousands of queries to many domains. A host sending 50 megabytes per minute may be exfiltrating data, or it may be the backup server. Only a baseline tells you which.

Baselines also reduce false positives. A detection rule that alerts on any ICMP traffic will be useless on a network where monitoring systems continuously ping devices. A rule that alerts on a new MAC address will fail in a virtualised environment where workloads move. By measuring first, you tune rules to the environment instead of to an assumption.

The limits are important. A baseline is a description of the past, not a guarantee about the future. Networks change, applications are updated, and attackers deliberately try to look normal. A baseline must be maintained, versioned, and treated as evidence with a date and a scope, not as a permanent truth.

> [!note]+ Baseline versus signature
>
> A signature describes a specific known pattern, such as a particular exploit's byte sequence. A baseline describes a range of normal behaviour. Signatures catch known attacks precisely; baselines support anomaly detection and help triage the unknown. The two approaches are complementary, and detection engineering combines them, as described in [[Anomaly-Detection-Packets]].

## What to measure

A useful baseline covers several dimensions. Each answers a different question.

- Protocol distribution: which protocols appear and in what proportion. This reveals what the network is used for.
- Conversation matrix: which hosts talk to which, and over which ports. This reveals dependencies and unexpected relationships.
- Volume over time: bytes and packets per hour or day, including daily and weekly cycles. This reveals when activity is expected.
- Packet size distribution: the mix of small control packets and large data packets. This distinguishes chatty protocols from bulk transfer.
- Connection behaviour: connection duration, number of connections per host, and the ratio of successful to failed connections.
- Name resolution behaviour: which DNS servers are queried, query volume per host, and the types of records requested.
- Timing and jitter: the regularity of periodic traffic, which is useful for identifying beaconing later.
- Error signals: TCP retransmissions, ICMP errors, and malformed packets that are normal for this environment.

```mermaid
flowchart TD
    SCOPE["Define scope and time window"]
    COLLECT["Collect representative captures and flow records"]
    SUMMARISE["Summarise protocols conversations and timing"]
    REVIEW["Review with system owners and explain outliers"]
    STORE["Store the baseline with date and scope"]
    MONITOR["Monitor for deviations and update on change"]
    SCOPE --> COLLECT
    COLLECT --> SUMMARISE
    SUMMARISE --> REVIEW
    REVIEW --> STORE
    STORE --> MONITOR
    MONITOR --> SCOPE
```

The diagram shows that baselining is a cycle. Review with system owners is essential because many outliers are legitimate but undocumented. Skipping that step produces a baseline full of false anomalies.

## Choosing the scope and time window

Scope means deciding which segment, hosts, and time periods the baseline covers. A baseline for a server VLAN differs from one for a user VLAN or a guest network. Mixing them produces averages that describe no real system. Record the interface or tap point, the IP ranges, and any filters used, following the capture discipline in [[Packet-Capture-Linux]].

The time window must cover normal variation. A single hour may miss a daily backup or a weekly maintenance job. A week is often a good starting point, and a month is better for a busy environment. Capture full packet data for short, representative windows and use flow records or lightweight statistics for longer periods, because storing weeks of full packets is expensive. NetFlow, IPFIX, and switch statistics complement packet captures for long-term baselining.

> [!important]+ Do not baseline during an incident
>
> If an attack is already underway, a capture taken at that time will encode attacker behaviour as normal. Use a known-clean period, and if none exists, document that the baseline is uncertain. This is a common mistake in incident response and is worth stating explicitly in reports.

## Collecting the data

On a lab network, start with full captures using tcpdump or tshark. The following commands produce statistics rather than raw packets, which is the first step toward a baseline.

```bash
# Show the protocol hierarchy of a capture
tshark -r lab.pcap -q -z io,phs

# Show the busiest conversations
tshark -r lab.pcap -q -z conv,ip

# Show endpoint traffic ranked by bytes
tshark -r lab.pcap -q -z endpoints,ip

# Summarise the capture file including duration and packet sizes
capinfos lab.pcap
```

`tshark -q -z` opens a statistics window without printing every packet. The protocol hierarchy gives the percentage of each protocol, the conversation table shows which hosts talk to each other, and the endpoint table ranks hosts by traffic. `capinfos` prints metadata including the capture duration, number of packets, and average packet size, which is needed to normalise counts into rates. Exact output depends on the file and the tshark version; treat any sample output as illustrative.

For longer periods, use tools that produce flow records or rolling statistics on a monitoring host, and keep the raw captures for a subset of interesting periods. The storage and privacy implications of long-term capture must be reviewed with the network owner, because packet data may contain credentials and personal information. See [[Network-Forensics-Packets]] for handling evidence.

## Building the profile

Once data is collected, organise it into a profile that can be compared against future traffic. A good profile is specific and numeric.

- For each protocol, record the typical share of packets and bytes, with a range rather than a single value.
- For each important host, record its usual peers, ports, and bandwidth range.
- For each regular job, record the time of day, the destination, and the approximate volume.
- For DNS, record the expected resolvers and the normal query rate per host.
- For TCP, record the typical ratio of SYN packets to established traffic and the normal retransmission rate.
- For ICMP, record which types are expected and from which devices.

Store the profile in a versioned document with the date, the capture window, the tools and versions used, and the names of the people who reviewed it. This turns a informal observation into evidence that can support a detection rule or an incident report.

> [!tip]+ Use ranges, not points
>
> Real traffic varies. Write "DNS is 5 to 12 percent of packets during business hours" rather than "DNS is 8 percent". A range captures normal variation and reduces false alarms. Percentiles such as the 95th percentile are more robust than averages when a few large transfers skew the mean.

## Python for baseline statistics

Python is useful because it can compute custom metrics that a statistics window does not provide. The two libraries used in this module are Scapy and dpkt, compared in [[PCAP-Analysis]]. The following Scapy example computes protocol shares and average packet size.

```python
from scapy.all import PcapReader, IP, TCP, UDP, ICMP, ARP
from collections import Counter

proto_counts = Counter()
total = 0
total_len = 0

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        total += 1
        total_len += len(pkt)
        if TCP in pkt:
            proto_counts["TCP"] += 1
        elif UDP in pkt:
            proto_counts["UDP"] += 1
        elif ICMP in pkt:
            proto_counts["ICMP"] += 1
        elif ARP in pkt:
            proto_counts["ARP"] += 1
        else:
            proto_counts["other"] += 1

for proto, count in proto_counts.most_common():
    print(f"{proto}: {count} packets, {count / total * 100:.1f} percent")
print(f"average frame length: {total_len / total:.1f} bytes")
```

`PcapReader` streams the file, so memory use stays low even for large captures. The `Counter` accumulates per-protocol counts. `len(pkt)` returns the frame length in bytes. The output gives a simple protocol distribution and average frame size, two core baseline metrics. The script classifies packets by the presence of layers, so a packet with both IP and TCP is counted as TCP only, which is the intended behaviour.

The equivalent with dpkt is faster on large files and forces explicit layer parsing.

```python
import dpkt
from collections import Counter

counts = Counter()
with open("lab.pcap", "rb") as fh:
    for ts, buf in dpkt.pcap.Reader(fh):
        eth = dpkt.ethernet.Ethernet(buf)
        if isinstance(eth.data, dpkt.ip.IP):
            proto = eth.data.p
            counts[dpkt.ip.IP_PROTO_TCP if proto == 6 else
                   dpkt.ip.IP_PROTO_UDP if proto == 17 else proto] += 1
        else:
            counts["non-ip"] += 1

for proto, n in counts.most_common():
    print(proto, n)
```

`dpkt.pcap.Reader` yields timestamp and buffer pairs, and `dpkt.ethernet.Ethernet` parses the frame. The IP protocol number is read from `eth.data.p`. Mapping numbers to names explicitly makes the output readable. These scripts are starting points; production baselining adds time bucketing, per-host grouping, and output to a structured format, which is covered in [[Packet-Analysis-Automation]].

## Normal patterns by network type

Different environments have characteristic baselines. Recognising the type helps you set expectations.

- A user access VLAN is dominated by HTTPS, DNS, and some print and discovery traffic, with many short conversations to external services.
- A server VLAN shows fewer hosts but larger and more sustained conversations, with database and backup traffic that may be scheduled.
- A management VLAN is quiet, with SSH, SNMP, syslog, and NTP, and very little user traffic.
- A guest network has high client churn, many DNS queries, and little internal communication.
- An industrial or operational network has long-lived connections, specialized protocols, and highly regular timing.

> [!note]+ Updates and patching change the baseline
>
> Patch Tuesday, software rollouts, and backup windows create predictable spikes. Include them in the baseline with an explanation. An alert that fires every month and is always explained by patching is a rule that needs an exception, not an incident.

## Security analysis of baselines

A baseline is also a defensive control and has its own weaknesses.

- An attacker who moves slowly can stay within the baseline. This is the problem of low-and-slow attacks, and it is why baselines are combined with threat intelligence and signatures.
- A baseline can be poisoned if an attacker influences the training period, a problem known in machine learning as data poisoning.
- A baseline built at too high a level of aggregation hides individual malicious hosts behind network-wide averages.
- A baseline that is never updated will flag legitimate changes as anomalies and train analysts to ignore alerts.

Defenders mitigate these weaknesses by combining multiple dimensions, by keeping per-host as well as network-wide profiles, by versioning the baseline, and by reviewing it after every significant change. Detection engineering turns the baseline into tuned rules with documented thresholds, which is the work of [[Anomaly-Detection-Packets]].

> [!warning]+ Authorized use only
>
> Build baselines only from networks you are authorized to monitor, using lab ranges such as 192.168.56.0/24 or prepared captures for practice. Never collect real user traffic without approval, and never publish a baseline that reveals sensitive internal structure. Store the data with the same care as other security evidence.

## Practical lab workflow

1. Generate a representative lab capture over a defined window, including web, DNS, ICMP, and ARP traffic from at least two hosts.
2. Use `capinfos` and the tshark statistics windows to collect aggregate metrics.
3. Run the Scapy and dpkt scripts above and compare their protocol shares with the tshark hierarchy.
4. Write a baseline document with ranges, a scope statement, and a date.
5. Generate an unusual event in the lab, such as a burst of traffic to a new port, and confirm that it falls outside the recorded range.
6. Refine one metric into a simple detection threshold and record the expected false-positive risk.
7. Archive the capture and the baseline document, and clean up generated files during cleanup.

## Advanced considerations

Flow data and packet data answer different baseline questions. Flows are compact and good for long-term volume and conversation analysis; packets are detailed and needed for protocol and payload behaviour. Mature programmes keep both. A baseline that relies only on flows cannot describe DNS query names or TLS extensions, while one that relies only on short packet captures cannot describe seasonal changes.

Statistical rigour improves a baseline. Use medians and percentiles, separate workdays from weekends, and keep enough samples to distinguish a trend from noise. Change-point detection can identify when a metric shifts, which is useful both for detecting attacks and for noticing legitimate changes that require a baseline update.

Privacy and legal constraints shape what may be measured. In many jurisdictions, recording full packet payloads is more restricted than recording flow metadata. Coarse metrics such as packet size and timing may be enough for a baseline while reducing exposure. Document the data classification of every artefact you keep.

## Common mistakes and misconceptions

The first mistake is baselining a single hour and treating it as representative. Networks have daily and weekly rhythms, and a capture taken at midday looks nothing like one taken at 03:00. A baseline built from too short a window will flag ordinary evening backups as anomalies. Include enough time to cover the cycles that matter and state the window in the baseline document.

A second mistake is averaging everything into one number. A network-wide average can hide a single host that behaves very differently from its peers. Keep per-host and per-segment profiles alongside the aggregate, and separate user, server, and management networks. A baseline that describes no real system is worse than no baseline.

A third mistake is skipping the review with system owners. Many outliers are legitimate but undocumented jobs, and many apparently normal patterns are misconfigurations that should be fixed rather than learned. Reviewing the measurements with the people who run the systems turns a set of numbers into an understanding of the environment.

A fourth mistake is treating the baseline as permanent. Applications change, new services are deployed, and the network grows. A baseline that is never updated becomes a source of false alerts, and analysts learn to ignore it. Schedule a review after every significant change and record a version and date for each profile.

A fifth mistake is baselining during an incident. If attacker traffic is present in the training window, the baseline encodes it as normal, and the detector will stop noticing it. Use a known-clean period and document any uncertainty if one is not available.

Finally, a baseline is not a detector by itself. It becomes useful only when it is turned into a rule with a threshold, a time window, and a documented rationale, which is the work of [[Anomaly-Detection-Packets]]. A baseline that sits in a document and is never referenced by a rule has no operational value.

## Where to go next

Read [[Anomaly-Detection-Packets]] to turn the baseline into detections, [[Network-Forensics-Packets]] for evidence handling, [[Packet-Analysis-Automation]] for larger scripts, and [[Packet-Filtering-Fundamentals]] for the filters used to collect samples. Deeper statistical background is in `03-Network-Security/` and reporting templates are in the tool usage templates directory of this module.

## References

- [NIST Special Publication 800-61 Rev. 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST, 2012. Accessed 2026-11-25.
- [NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems](https://csrc.nist.gov/pubs/sp/800/94/final) — NIST, 2007. Accessed 2026-11-25.
- [Wireshark User Guide: Statistics](https://www.wireshark.org/docs/wsug_html_chunked/ChStatTables.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [capinfos man page](https://www.wireshark.org/docs/man-pages/capinfos.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [dpkt documentation](https://dpkt.readthedocs.io/en/latest/) — dpkt contributors, current. Accessed 2026-11-25.
