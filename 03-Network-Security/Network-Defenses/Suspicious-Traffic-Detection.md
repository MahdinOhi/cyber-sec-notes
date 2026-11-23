---
title: Suspicious Traffic Detection
aliases:
  - Traffic Triage
  - Network Investigation Workflow
tags:
  - network-security
  - monitoring
  - detection
  - incident-response
type: defense-technique
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Suspicious Traffic Detection

> [!info]+ Key idea
>
> Suspicious traffic detection is the practical skill of combining packet capture, flow records, Zeek logs, and telemetry to decide whether an observed pattern is benign or malicious. It is a structured investigation, not a single filter: scope the evidence, rank the talkers, characterise the pattern, correlate across sources, and document a conclusion with confidence levels.

## 1. The Investigation Mindset

An alert is a question, not an answer. The analyst starts with a hypothesis ("this host may be scanning") and tries to disprove it as hard as trying to prove it. Every conclusion must be traceable to a field value, a timestamp, and a data source. This discipline prevents confirmation bias, where an analyst sees only evidence supporting the first idea.

> [!important]+ Proven versus suspected
>
> A report should separate facts ("source 192.168.56.10 sent 412 SYNs to 390 distinct ports in 60 seconds") from interpretation ("consistent with a TCP SYN scan"). Never present interpretation as measured fact.

## 2. Sources and What Each Contributes

| Source | Contributes | Limitation |
|---|---|---|
| PCAP ([[Packet-Capture]]) | Exact packets, flags, payload | Short retention, volume |
| NetFlow/IPFIX/sFlow ([[Flow-Monitoring]]) | Long-term who-talked-to-whom | No payload, sampling bias |
| Zeek conn.log ([[Connection-Monitoring]]) | Session state and history | Needs both directions |
| Zeek dns.log / http.log | Names and requests | Blind to encrypted DNS |
| Telemetry ([[Network-Telemetry]]) | Device and link health | Not conversation-level |
| Firewall logs ([[Firewall-Logging]]) | Policy decisions | Only what crossed the firewall |

## 3. Step-by-Step Investigation Workflow

1. Scope. Define the suspect host, time window, and the specific behaviour that triggered concern. Verify sensor health and clock accuracy first; a dead sensor explains many "anomalies".
2. Characterise volume. Use [[Bandwidth-Monitoring]] metrics and flow counts to see whether this is a high-volume event.
3. Rank talkers and destinations. Find unique destination counts and top peers from `conn.log` or flow data.
4. Inspect session patterns. Look at `conn_state`, `history`, byte ratios, and timing for scanning, beaconing, or exfiltration.
5. Examine DNS. Check query rate, NXDOMAIN ratio, name entropy, and rare domains with [[DNS-Monitoring]].
6. Confirm at packet level. Use Wireshark display filters and `tshark` to verify flags and payloads.
7. Correlate. Join Zeek `uid`, firewall decisions, and telemetry. Check whether other hosts show the same pattern.
8. Compare with baseline. Use [[Traffic-Baselines]] to decide whether the behaviour is genuinely unusual.
9. Conclude. Write facts, interpretation, confidence, and recommended action. Preserve evidence.

```mermaid
flowchart TD
    A["Alert or hypothesis"] --> B["Verify sensor health and time"]
    B --> C["Rank talkers and destinations"]
    C --> D["Characterise sessions: state, flags, timing"]
    D --> E["Inspect DNS and application logs"]
    E --> F["Confirm with packet capture"]
    F --> G["Correlate with firewall and telemetry"]
    G --> H["Compare with baseline"]
    H --> I["Conclusion: benign, suspicious, or malicious"]
    I --> J["Preserve evidence and report"]
```

## 4. Worked Example: Scanning a Lab Subnet

Scenario: a monitoring rule reports host `192.168.56.10` contacting many addresses on the lab network. All traffic is inside an isolated lab.

Step 1, scope: the window is 10:00–10:02 on 2026-11-23. Sensor `enp0s8` is healthy and NTP-synced.

Step 2, volume: flow data shows 1,200 new flows in two minutes, far above the host's baseline of 20.

Step 3, destinations from Zeek:

```bash
awk -F '\t' '$1 !~ /^#/ && $3=="192.168.56.10" {print $5}' \
  /tmp/zeeklogs/conn.log | sort -u | wc -l
# Illustrative output: 390 distinct destinations.
```

Step 4, session pattern:

```bash
awk -F '\t' '$1 !~ /^#/ && $3=="192.168.56.10" && \
  ($13=="S0" || $13=="REJ" || $13=="RSTOS0") {c[$6]++} END {for (p in c) print c[p], p}' \
  /tmp/zeeklogs/conn.log | sort -rn | head
# Illustrative output:
#   180 22
#    96 445
#    61 80
# Column 6 is id.resp_p; verify with #fields.
```

Step 5, packet confirmation:

```bash
tshark -r /tmp/lab.pcap -Y \
  'ip.src==192.168.56.10 && tcp.flags.syn==1 && tcp.flags.ack==0' \
  -T fields -e ip.dst -e tcp.dstport | sort -u | wc -l
# Illustrative output: 388 unique destination/port pairs.
```

Step 6, conclusion: facts show one source sending SYN packets to hundreds of destination ports with mostly `S0`/`REJ` states and minimal bytes. Interpretation: consistent with a TCP SYN scan ([[Port-Scanning]]). Confidence: high, because three independent sources agree. Action in the lab: identify the tool, capture a sample, and document detection and mitigation. On a real network: isolate the host, check for compromise, and verify the firewall logged the attempts.

## 5. Other Common Patterns and Their Signatures

### 5.1 Beaconing

Regular intervals, small consistent byte counts, one external destination. Test with the coefficient of variation of inter-arrival times (low variance is suspicious). Correlate with [[Command-and-Control-Traffic]] concepts.

### 5.2 Data exfiltration

Large outbound bytes to a rare destination, often over DNS or TLS. Indicators: high `orig_bytes`/`resp_bytes` ratio, long connections, unusual destinations. See [[Data-Exfiltration]].

### 5.3 DNS tunneling

High query rate to one domain, long labels, unusual record types. See [[DNS-Monitoring]].

### 5.4 DDoS

Sudden bps and pps surge from many sources, high retransmission rate and RTT, possibly many small flows. See [[Bandwidth-Monitoring]], [[Latency-Monitoring]], and [[DDoS-Detection]].

### 5.5 Lateral movement

A host suddenly contacting many internal hosts, especially on administrative ports. See [[Lateral-Movement]].

## 6. Metrics Quick Reference

| Metric | Tool | Suspicious pattern |
|---|---|---|
| Unique destinations | Zeek, flows | Sudden large increase |
| flows/sec | NetFlow/IPFIX | Spike from one source |
| Retransmission rate | PCAP | Rising loss during flood |
| RTT | ping, PCAP | Sharp increase, route change |
| DNS query rate | Zeek dns.log | Abnormally high per client |
| Destination entropy | Flows, Zeek | Rise (scan) or fall (beacon) |
| conn_state mix | Zeek conn.log | Many S0/REJ |
| orig_bytes/resp_bytes | Zeek conn.log | Heavily outbound-skewed |

## 7. False Positives and Safety

Legitimate activity mimics attacks: vulnerability scanners, monitoring probes, backup jobs, and new deployments. Always check change records and allow-lists before escalating.

> [!warning]+ Lab-only rule
>
> Generate suspicious traffic only inside your isolated lab against hosts you own, using private ranges `192.168.56.0/24`, `10.0.0.0/24`, or `172.16.0.0/16`. Never scan public IPs, never capture third-party traffic, and never collect real credentials. Every detection exercise should include a mitigation step, as described in [[Network-Defense-in-Depth]] and [[Firewall-Rules]].

Preserve evidence before cleanup: save the relevant PCAP slice, Zeek log lines, and command outputs with timestamps. Cleanup of lab tools does not include deleting evidence you intend to study.

## 8. Limitations

- No single source is complete; correlated conclusions are stronger.
- Sampled flow data can miss low-volume events.
- Encrypted traffic hides content, so metadata carries more of the burden.
- Sensor placement determines what can be seen at all.
- Analyst skill and documented procedure are as important as tooling.

## 8. Evidence Handling and Reporting

An investigation is only as good as the evidence trail it leaves. From the first alert, record the time you started, the tools and versions used, the exact commands or filters, and the files examined with their hashes. This allows another analyst to repeat your steps and reach the same conclusion.

> [!important]+ Facts, inferences, and confidence
>
> Structure the report in three layers. Facts are measured values with a source and timestamp. Inferences are interpretations of those facts. Confidence states how certain the interpretation is. Mixing these layers is the most common weakness in investigation reports.

A concise report template:

```text
Incident ID: LAB-2026-1123-01
Window (UTC): 2026-11-23 10:00 - 10:02
Sources: Zeek conn.log, Zeek dns.log, PCAP lab.pcap, firewall log
Facts:
  - 192.168.56.10 sent 412 SYNs to 390 distinct ports (Zeek conn.log, uid set ...)
  - 63 connections had state S0 (Zeek conn.log)
Inference: pattern is consistent with a TCP SYN scan
Confidence: high (three independent sources agree)
Action: isolate lab host, preserve evidence, review firewall logging
```

Evidence preservation means making a read-only copy before analysis tools modify anything. Compute a hash with `sha256sum` on Linux or `Get-FileHash` in PowerShell, record it, and work on the copy. Keep the original PCAP and logs untouched.

## 9. Common Mistakes in Triage

- Starting with payload inspection before establishing scope; this wastes time on irrelevant packets.
- Assuming the first suspicious host is the only one; check peers for the same pattern.
- Ignoring sensor health and time synchronisation, which can manufacture false anomalies.
- Acting before documenting; remediation can destroy the evidence you needed.
- Reporting a tool's label as fact, such as writing "this was an attack" when the data only shows "SYN packets to many ports".
- Forgetting the benign explanations: scanners, monitoring probes, and new deployments.

## 10. Practising the Workflow Safely

Build a small lab with two VMs and an internal network. On the first VM, run Zeek and a capture. On the second, generate one pattern at a time: a ping sweep, a TCP SYN probe against a few ports, a high rate of DNS queries to a lab resolver, and a large file transfer. For each pattern, run the nine-step workflow and write a short report. Then deliberately introduce a false positive by configuring a monitoring tool to poll regularly, and practise recognising it.

This exercise teaches the most important lesson in suspicious traffic detection: the same observable pattern can have benign and malicious causes, and the analyst's job is to gather enough context to tell them apart. It also satisfies the requirement that every detection exercise include a verification step and a mitigation step.

## References

- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — NIST, 2013. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [RFC 3954: NetFlow v9](https://www.rfc-editor.org/rfc/rfc3954) — IETF, 2004. Accessed 2026-11-23.
