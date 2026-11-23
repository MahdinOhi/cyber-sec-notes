---
title: Covert Channels
aliases:
  - Covert Communication
  - Storage and Timing Channels
tags:
  - network-security
  - advanced-threats
  - evasion
  - detection
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Covert Channels

> [!info]+ Key idea
>
> A covert channel hides the existence of a communication, not just its content. Storage channels write data into fields that are not meant to carry user data; timing channels encode data in the timing or presence of events. Detecting them is inherently difficult because the traffic looks like normal protocol behaviour.

> [!note]+ Prerequisites
>
> Read [[IP]], [[TCP]], [[ICMP]], and [[DNS]] from the completed networking domain, plus `[[Tunneling]]` and `[[Network-Evasion-Techniques]]`. The historical and theoretical background is summarised here; deeper security theory belongs in `13-Security-Research-and-Case-Studies/` (path text; domain empty).

---

## 1. Definition and Historical Background

A covert channel is a communication path that transfers information in a way that violates the system's security policy or that conceals the fact that communication is happening. The concept was formalised by Butler Lampson in 1973 in "A Note on the Confinement Problem", which showed that a program could leak information through side effects such as resource use. Gustavus Simmons developed the idea further in 1984 with "The Prisoners' Problem and the Subliminal Channel", a metaphor for two parties who must communicate in plain sight of a warden who can read every message.

The classic distinction is between two kinds of channel.

- A storage channel writes data into a location that is not intended to carry it, so another process or host can read it later.
- A timing channel encodes data in the timing of events, such as the interval between packets, without changing the apparent content.

In networking, these ideas are applied to protocol fields and packet behaviour. A field that is normally constant or random can be used to carry bits. A pattern of packet timing can encode a message while the packets themselves look ordinary.

---

## 2. Covert Channel Versus Tunnel

These terms are related but not interchangeable.

| Property | Tunnel | Covert channel |
|---|---|---|
| Goal | Carry a protocol across an unsupported network | Hide that communication exists |
| Visibility | Often visible as an unusual flow or session | Intended to look like normal traffic |
| Example | SSH forwarding, IPsec VPN | Data in IP identifier field, timing pattern |
| Detection approach | Protocol and flow inspection | Statistical anomaly detection |
| Bandwidth | Often high | Usually low |

A tunnel changes the carrier but may be obvious in flow records. A covert channel tries to avoid creating any record that looks unusual. In practice the two can be combined: data may be tunnelled inside a protocol and then hidden in the timing of that protocol's packets.

---

## 3. Storage Channels in Network Protocols

A storage channel needs a field that the attacker can set and the receiver can observe. Real protocol fields that have been studied for this purpose include:

| Protocol field | Normal purpose | How it can carry data | Detection difficulty |
|---|---|---|---|
| IPv4 Identification field | Fragment reassembly | Encode bits in the 16-bit value | High, because values are often random anyway |
| IPv4 TTL | Limit packet lifetime | Choose initial values to encode bits | High, because values vary with path length |
| TCP initial sequence number | Reliable delivery | Encode a short value in the starting number | High, because it is normally random |
| TCP options padding | Alignment | Write bytes into unused padding | Medium, if padding is normally zero |
| ICMP echo identifier and sequence | Match request and reply | Carry bytes in these fields | Medium, because echo traffic is common |
| DNS query label | Host name lookup | Encode data in the label, as in `[[DNS-Tunneling]]` | Lower, because labels are observable |
| HTTP header order or case | No semantic effect | Encode bits in ordering or capitalisation | High, because normal variation exists |

None of these fields was designed to carry user data. That is the point: a monitor that only inspects expected fields may never look at them.

A concrete illustration using the IPv4 header:

```text
IPv4 header fields relevant to a storage channel:
  Identification: 16 bits, normally used for fragment reassembly
  Flags and fragment offset: 3 + 13 bits, normally zero for unfragmented packets
  Time to Live: 8 bits, decremented by each router
  Header checksum: 16 bits, recomputed by each router
```

An attacker could choose identification values whose low bits spell out a message. A receiver capturing the packets reads those bits. To an observer, the values look like ordinary identification numbers. The cost is low bandwidth and the risk that network devices rewrite the field.

> [!note]+ No invented fields
>
> The fields listed above exist in RFC 791 (IPv4), RFC 9293 (TCP), RFC 792 (ICMP), and RFC 1035 (DNS). Descriptions of how attackers might misuse them are hypotheses about misuse, not protocol features. Always verify a field's normal purpose before designing a detector.

---

## 4. Timing Channels

A timing channel encodes information in when something happens rather than what is sent.

- Inter-packet delay. A short delay represents a binary 0 and a long delay a binary 1. The receiver measures gaps between packets.
- Packet presence. A packet sent in a time slot means 1; no packet means 0.
- Packet ordering. The order of otherwise identical packets carries a code.
- Resource use. A process changes CPU or memory use to signal to another process on the same host.

Timing channels are especially hard to detect because networks naturally introduce jitter. A detector cannot simply measure one gap and declare an anomaly; it needs a statistical model of normal timing for that flow and that path.

Bandwidth is usually low. A channel using 100 ms and 300 ms gaps carries a few bits per second, but that is enough to leak a key or a short instruction.

---

## 5. Normal and Abnormal Behaviour

Normal behaviour:

- IPv4 identification values appear random or sequential depending on the operating system;
- TCP initial sequence numbers are unpredictable;
- ICMP echo traffic appears in normal ping and diagnostic patterns;
- packet timing follows application behaviour and network jitter;
- HTTP header order follows the client implementation.

Abnormal behaviour:

- identification values that encode a repeating pattern or a readable value;
- inter-packet delays that alternate between two distinct clusters with unnatural regularity;
- a flow with very low bandwidth that persists for a long time;
- packets with unusual options or padding values;
- DNS queries with structure that does not match host names;
- a process that modulates CPU or network use in a repeating pattern.

These are leads, not proof. Randomness can look patterned in small samples, and legitimate applications can create regular timing.

---

## 6. Mechanism, Prerequisites, and Impact

Prerequisites are a field or timing property the attacker can control, a receiver that can observe it, and a shared encoding convention. For a network covert channel, the attacker must also be able to generate traffic that blends into the environment.

Root cause is the existence of observable degrees of freedom in a protocol. Any field with unused bits, any timing variation, and any optional behaviour is a potential channel. Eliminating all of them is not practical, which is why covert channels are a persistent research topic.

Impact is primarily confidentiality loss. A covert channel can leak data past a control that inspects content but not metadata. It can also carry command and control signals that look like ordinary traffic. Bandwidth is usually too low for bulk exfiltration; see `[[Data-Exfiltration]]` for high-volume channels.

---

## 7. Detection

Detection is statistical and uncertain. That limitation should be stated honestly.

### 7.1 Wireshark and TShark

```text
ip.id
icmp.ident
tcp.options
dns.qry.name
```

The first filter shows IPv4 identification values. The second shows ICMP identifier fields. The third shows TCP options. The fourth shows DNS names.

```bash
# Purpose: extract IPv4 identification values from a lab capture for analysis.
tshark -r lab-capture.pcapng -Y 'ip' -T fields -e ip.id | sort -u | head -50
```

This requires only read access to your own capture. Look for values that are constant, sequential with an unusual step, or clustered in a way that could encode bits. Note that some operating systems legitimately use sequential identification values, so interpret results against a baseline.

### 7.2 Statistical checks

- Entropy of field values: a channel that uses a small subset of a field may have lower entropy than normal.
- Distribution of inter-arrival times: a timing channel often produces two or more distinct peaks rather than a smooth distribution.
- Repetition: a repeating pattern in a field that is normally random is suspicious.
- Correlation: compare field values with time or with another observable to find an encoding relationship.

Python is a good tool for this because it can read a PCAP with Scapy and compute distributions. A small self-check is appropriate here: generate a known covert pattern in the lab, then verify that your statistical test detects it and does not flag the baseline.

### 7.3 Zeek

Zeek can log inter-packet timing and header fields through custom scripts. A script that records unusual inter-arrival gaps would use the `new_packet` event and a table keyed by connection. Verify the event signature against your Zeek version before deployment. The logic is to measure gaps and flag a bimodal distribution over a window.

### 7.4 Suricata

Signature-based detection is poorly suited to covert channels because there is no fixed string to match. Suricata can help by logging fields or by matching unusual option combinations, but most detection happens in analytics rather than rules.

```suricata
alert ip any any -> any any (msg:"LAB Unusual IP identification pattern candidate"; sid:1001601; rev:1;)
```

This placeholder is intentionally not a working detector; a real rule would need a detection engine capability that evaluates sequences across packets, which Suricata does not provide in a simple signature. The honest conclusion is that covert-channel detection belongs in flow analytics and statistical monitoring.

---

## 8. Prevention and Mitigation

1. Prefer encrypted channels for legitimate traffic so the content cannot be read even if a channel exists.
2. Normalise traffic at network boundaries: rewrite IP identification values, clear unused options, and standardise header fields where appropriate. This removes many storage channels.
3. Restrict which protocols may cross trust boundaries. Fewer protocols mean fewer fields to abuse.
4. Use rate limiting and jitter introduction to disrupt timing channels, understanding that this affects legitimate real-time traffic.
5. Monitor statistically with baselines rather than relying on signatures.
6. Treat covert channels as a confidentiality risk, not as a perimeter failure. The goal of the attacker is often to leak a small amount of data past a control.
7. Apply data-loss prevention so that even a low-bandwidth leak has less to carry; see `[[Data-Exfiltration]]`.
8. Keep end systems patched and limit local privileges so attackers have fewer places to create channels.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 with Python 3.11+ and Scapy, Wireshark 4.x, TShark 4.x. Network `192.168.56.0/24`, host-only.

1. Snapshot the VMs and confirm isolation.
2. Generate a baseline of normal ICMP echo traffic between two lab hosts and capture it.
3. Write a short Python script using Scapy that sends echo requests whose identifier field encodes a short lab-only string. Keep the payload benign.
4. Capture the traffic and run the TShark command in section 7.1. Confirm the identifier values differ from the baseline.
5. Generate a timing channel by sending packets with two alternating delays, then plot inter-arrival times from the capture. Confirm that the distribution has two peaks.
6. Verify that your statistical check flags the covert captures and does not flag the baseline. This is the self-check for the new logic.
7. Apply a lab firewall rule or traffic normalisation step that rewrites the field, repeat the test, and confirm the channel no longer works. Restore the rule afterwards.
8. Clean up: delete the scripts, captures, and generated data, then restore snapshots.

No real data or external destination is used. The message encoded in the lab is a harmless test string you choose.

---

## 10. Limitations

- Covert channels cannot be completely eliminated in general purpose systems; this is a theoretical result from the confinement problem literature.
- Normalisation can break legitimate protocols that rely on the fields being rewritten.
- Statistical detection has false positives and false negatives; a patient attacker can stay within normal variation.
- Low bandwidth makes covert channels unsuitable for bulk data but ideal for keys, commands, and signals.
- Many published covert-channel techniques are research demonstrations, not production tooling; verify claims against the original sources.

---

## References

- [Butler W. Lampson, A Note on the Confinement Problem](https://dl.acm.org/doi/10.1145/362375.362389) — Communications of the ACM, October 1973. Accessed 2026-11-23.
- [Gustavus J. Simmons, The Prisoners' Problem and the Subliminal Channel](https://link.springer.com/chapter/10.1007/978-1-4684-4735-0_7) — Advances in Cryptology, CRYPTO '83, 1984. Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, August 2022. Accessed 2026-11-23.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, September 1981. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark, current. Accessed 2026-11-23.
- [MITRE ATT&CK, Data Obfuscation, T1562 and T1027](https://attack.mitre.org/techniques/T1027/) — MITRE, current. Accessed 2026-11-23.
