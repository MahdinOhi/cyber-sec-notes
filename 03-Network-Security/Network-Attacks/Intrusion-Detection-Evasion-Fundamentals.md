---
title: Intrusion Detection Evasion Fundamentals
aliases:
  - IDS Evasion
  - Signature Evasion and Alert Flooding
tags:
  - network-security
  - advanced-threats
  - ids
  - detection-engineering
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Intrusion Detection Evasion Fundamentals

> [!info]+ Key idea
>
> Intrusion detection evasion tries to make an IDS miss an attack or drown the analyst in alerts. The defences are traffic normalisation, correct reassembly, carefully tuned signatures, and enough sensor capacity to see everything. An overloaded or noisy sensor is effectively blind.

> [!note]+ Prerequisites
>
> Read `[[Network-Evasion-Techniques]]`, `[[Firewall-Evasion-Fundamentals]]`, [[TCP]], and [[IP]] from the completed networking domain, plus `[[Network-Signature-Based-Detection]]` in the planned `03-Network-Defenses/` module (path text until written). All tests are performed by replaying lab-generated traffic into a lab sensor.

---

## 1. The Detection Pipeline

Understanding evasion requires understanding where a sensor can fail. A network IDS typically processes traffic in stages.

```text
Capture -> Decode -> Normalise -> Reassemble -> Detect -> Alert -> Store
```

- Capture obtains packets from a tap, span port, or inline interface. If packets are dropped here, nothing downstream can recover them.
- Decode interprets protocols layer by layer.
- Normalise resolves ambiguities, such as overlapping fragments, into a single canonical form.
- Reassemble reconstructs IP datagrams and TCP streams.
- Detect applies signatures, protocol analysis, and anomaly logic.
- Alert produces events, which are stored and reviewed.

Evasion targets each stage. This note follows that order.

---

## 2. Signature Evasion

A signature matches a pattern in traffic. Simple string signatures fail when the attacker changes how the pattern appears.

- Splitting a string across multiple TCP segments so no single packet contains the whole pattern.
- Using encoding, compression, or case variation so the literal bytes differ.
- Adding whitespace or comment syntax that the target application ignores but the signature does not.
- Placing the payload late in a session, beyond the sensor's reassembly depth.
- Using a protocol feature the sensor parses differently from the target application.

The defensive response is to inspect reassembled streams rather than single packets, to decode protocols properly, and to write signatures based on semantic features where possible. Suricata's `depth`, `distance`, and `within` keywords control how rules search within a buffer; Zeek's protocol analysers reconstruct higher-level events instead of matching raw bytes.

---

## 3. Fragmentation and Reassembly

Fragmentation is covered in `[[Network-Evasion-Techniques]]`. For an IDS the critical questions are:

- Does the sensor reassemble fragments before inspection?
- How does it handle overlapping fragments with conflicting data?
- What are its limits on the number of fragments and the size of a reassembled datagram?

If the sensor and the target choose different data for an overlap, the sensor can inspect one version while the target uses another. Normalisation policies such as "first wins" or "last wins" must match between devices. Suricata exposes defragmentation settings in `suricata.yaml`; Zeek performs its own reassembly for protocol analysers.

A practical lab exercise is to send the same payload once unfragmented and once fragmented, then compare which rules fire. That directly demonstrates the value of reassembly.

---

## 4. Encryption

Encryption hides the bytes a signature needs. An IDS cannot match a command string inside TLS unless it has a decryption point.

Defensive options:

- place the sensor where traffic is plaintext, such as inside a managed TLS terminating proxy;
- use endpoint detection, which sees data before encryption;
- detect on metadata, including destination, JA3 or JA4 fingerprint, session duration, and volume;
- accept the blind spot and compensate with egress controls and endpoint visibility.

Encryption is not an attacker advantage by itself; it is a fundamental property of modern networks. The failure is assuming a passive sensor can inspect content it cannot decrypt.

---

## 5. False Positive Flooding and Sensor Overload

A noisy sensor can be defeated without hiding any single attack. Two mechanisms matter.

- Alert flooding: generate many events that match benign rules so that genuine alerts are buried in the queue. Analysts have finite attention, and a high false positive rate leads to alerts being ignored.
- Resource exhaustion: force the sensor to spend CPU and memory on reassembly or logging until it drops packets. A sensor that drops packets at capture time creates a blind spot identical to not having a sensor.

This is a detection-engineering problem as much as an attack technique. A rule set with a high false positive rate is a vulnerability in the monitoring system.

Preventions include:

- tune rules against a real baseline before enabling them in production;
- use thresholds and suppression to reduce repetitive alerts;
- monitor sensor health metrics such as packet drop rate, capture utilization, and queue depth;
- size hardware for peak traffic plus headroom;
- correlate alerts across sources so a flood of low-value events does not hide a high-value pattern;
- review and retire rules that repeatedly produce false positives.

---

## 6. Normal and Abnormal Behaviour

Normal behaviour for a sensor:

- alert volumes follow a predictable daily pattern;
- packet drop counters remain at zero or near zero;
- a small set of rules produces most alerts, and those alerts are understood;
- reassembly and defragmentation counters are consistent with normal traffic.

Abnormal behaviour:

- a sudden increase in alerts from one rule or one source;
- packet drops increasing during a traffic event;
- a high ratio of fragmented packets;
- an unusual number of long-lived encrypted sessions;
- alerts that no one can explain or act on;
- a drop in alert volume that coincides with increased traffic, which can indicate sensor failure rather than improved security.

---

## 7. Detection and Tuning

### 7.1 Wireshark and TShark verification

Before trusting an alert, verify the underlying traffic.

```text
ip.flags.mf == 1 || ip.frag_offset > 0
tcp.analysis.retransmission
tcp.stream eq 0
```

These filters show fragments, retransmissions, and a single reconstructed stream. Use "Follow TCP Stream" in Wireshark to see what the application received.

```bash
# Purpose: list retransmissions in a lab capture that may confuse reassembly.
tshark -r lab-capture.pcapng -Y 'tcp.analysis.retransmission' \
  -T fields -e frame.number -e tcp.stream -e ip.src | head -40
```

Read access to your own capture is sufficient. Many retransmissions may indicate congestion, a hostile pattern, or a capture taken at a point that sees duplicate paths.

### 7.2 Suricata rules and configuration

```suricata
alert tcp any any -> $HOME_NET 445 (msg:"LAB SMB NTLMSSP authenticate"; flow:established,to_server; content:"NTLMSSP|00 03 00 00|"; depth:12; sid:1002201; rev:1;)
```

This rule uses `depth:12` to limit the search to the beginning of the payload, which is efficient and precise for the NTLM signature. Test with `suricata -T -c /etc/suricata/suricata.yaml` and replay a lab PCAP.

Relevant configuration areas are `stream.reassembly.depth`, which controls how much of a reconstructed stream is inspected, and the `defrag` section for fragment handling. Increase reassembly depth only when a rule needs it, because memory use rises.

### 7.3 Zeek

Zeek's strength is semantic logging rather than raw signature matching. `conn.log`, `http.log`, `dns.log`, and `ssl.log` support behavioural analysis that is harder to evade with simple string tricks. Zeek also raises notices for protocol anomalies. Verify the available notices in Zeek 6.x documentation rather than assuming names from older versions.

### 7.4 Tuning workflow

1. Start with a new rule in a monitoring-only mode.
2. Replay representative lab traffic and measure how often it fires.
3. Examine every alert and classify it as true positive, false positive, or noise.
4. Narrow the rule with flow, direction, direction-specific buffers, or thresholds.
5. Re-test and record the before-and-after alert counts.
6. Deploy with a review date so the rule does not become stale.

This workflow is the practical definition of detection engineering and is the subject of `[[Detection-Engineering]]` in the planned `03-Network-Defenses/` module (path text until written).

---

## 8. Prevention and Mitigation

1. Enable normalisation and stream reassembly, and document the policies used.
2. Tune signatures against a baseline; do not deploy untested rules.
3. Use thresholds, suppression, and rate limits to control repetitive alerts.
4. Monitor sensor health and alert on packet drops or queue growth.
5. Size hardware for peak load plus headroom, and test under representative traffic.
6. Combine signature detection with protocol analysis and behavioural detection in Zeek or equivalent.
7. Keep endpoint detection as an independent layer that does not depend on network visibility.
8. Correlate alerts across sources so a flood of low-value events does not hide a genuine chain.
9. Review rules and false positive rates on a schedule.
10. Preserve full packet capture where feasible so alerts can be verified after the fact.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 with Suricata 7.x, Zeek 6.x, TShark 4.x, and Scapy; Windows 11 23H2 client. Network `192.168.56.0/24`.

1. Snapshot the VMs and back up the Suricata and Zeek configuration files.
2. Generate a benign lab payload containing a distinctive test string, and send it unfragmented to a lab host. Capture the traffic.
3. Write a Suricata rule matching that string and confirm an alert. Record the alert count.
4. Send the same payload split across TCP segments and IP fragments. Replay the capture and compare the alert count. Enable or tune reassembly and replay again. Record the difference.
5. Generate a burst of harmless traffic that fires a benign rule repeatedly, and observe how quickly the alert queue fills. Apply a threshold and confirm the reduction.
6. Check Suricata statistics for dropped packets and confirm the sensor kept up. If drops occur, reduce the load or increase resources.
7. Run the TShark command in section 7.1 and verify what the target actually received.
8. Clean up: restore the configuration files, delete rules, captures, and scripts, and restore snapshots.

Only lab-generated traffic is used. No production sensor is modified.

> [!warning+] Configuration changes
>
> Changing reassembly depth or defragmentation limits affects memory use and detection behaviour. Validate with `suricata -T` before restarting, change one setting at a time, and keep the original configuration for rollback.

---

## 10. Limitations

- No signature set can cover every variation of a malicious behaviour.
- Reassembly policies can never perfectly match every possible target application.
- Encrypted traffic remains opaque to passive inspection without a decryption point.
- Aggressive tuning can create false negatives, so every change must be tested against both benign and malicious lab traffic.
- Sensor metrics are necessary but not sufficient; a sensor can be healthy and still miss traffic due to a blind network tap.

---

## References

- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [Suricata User Guide](https://docs.suricata.io/en/latest/) — Suricata, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [Snort documentation](https://docs.snort.org/) — Cisco Talos, current. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, August 2022. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Impair Defenses, T1562](https://attack.mitre.org/techniques/T1562/) — MITRE, current. Accessed 2026-11-23.
