---
title: Network Evasion Techniques
aliases:
  - IDS Evasion over the Network
  - Traffic Obfuscation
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

# Network Evasion Techniques

> [!info]+ Key idea
>
> Network evasion tries to make malicious traffic look ordinary or to present a different view to a sensor than to the target. Fragmentation, encryption, slow timing, and protocol misuse are the main families. The defence is traffic normalisation, correct reassembly, and detection that uses behaviour rather than single packet strings.

> [!note]+ Prerequisites
>
> Read [[IP]], [[TCP]], and [[UDP]] from the completed networking domain, plus `[[Fragmentation-Based-Attacks]]`, `[[Intrusion-Detection-Evasion-Fundamentals]]`, and `[[Firewall-Evasion-Fundamentals]]`. All examples are generated in an isolated lab and analysed with defensive tools.

---

## 1. What Evasion Means

Evasion is the attempt to avoid detection while still delivering traffic to a target. It is different from denial of service: the attacker does not want to break the sensor, only to make the sensor reach a different conclusion than the target does.

This difference is often called the "sensor gap" or "evasion by inconsistency". If an IDS reassembles a TCP stream one way and the destination application reassembles it another way, the attacker can hide a payload from the IDS while the application still sees it.

Four families dominate network evasion.

1. Fragmentation and segmentation, which split a payload across multiple packets.
2. Encryption, which hides payload content from a sensor that cannot decrypt.
3. Timing manipulation, which spreads activity so thresholds are never crossed.
4. Protocol misuse, which uses allowed protocols, ports, or flags in unexpected ways.

---

## 2. Fragmentation and Segmentation

### 2.1 Relevant packet fields

IPv4 fragmentation is defined in RFC 791. The header fields involved are:

| Field | Size | Purpose |
|---|---|---|
| Identification | 16 bits | Groups fragments of one original datagram |
| Flags | 3 bits | Includes Don't Fragment and More Fragments |
| Fragment Offset | 13 bits | Position of this fragment in the original datagram, in 8-byte units |
| Total Length | 16 bits | Length of this fragment including header |
| Header Checksum | 16 bits | Protects the header only |

TCP segmentation serves a similar purpose at the transport layer. Each segment carries a sequence number, and the receiver reassembles the stream using those numbers. RFC 9293 defines the TCP header, including the sequence number, acknowledgement number, flags, and window field.

### 2.2 How fragmentation is used to evade

- A signature that looks for a string in a single packet will not fire if the string is split across two fragments.
- Tiny fragments force the sensor to perform more work and may exceed reassembly limits.
- Overlapping fragments can make the sensor and the target reconstruct different data, if reassembly policies differ.
- Unusual fragment offsets may be accepted by one system and dropped by another.

Modern IDS implementations reassemble IP fragments and TCP streams before inspection, and they apply policies for overlaps. Suricata and Zeek both do this. Evasion by simple fragmentation is therefore much less reliable than it was in early IDS designs, but it remains useful against poorly configured or overloaded sensors.

> [!important+] Normalisation is the defence
>
> Traffic normalisation at the sensor or at a boundary device reassembles fragments, resolves overlaps according to a consistent policy, and presents a single canonical stream to detection. This closes the sensor gap. See `[[Intrusion-Detection-Evasion-Fundamentals]]`.

---

## 3. Encryption

Encryption removes readable content from the sensor's view. A signature that matches a command string in an HTTP request will not fire when the request is inside [[TLS]].

Defenders have three responses:

- inspect at a point that can decrypt, such as a managed TLS terminating proxy;
- use metadata instead of content, such as TLS fingerprints, destination reputation, and session timing;
- inspect on the endpoint before encryption or after decryption.

Each response has limits. TLS inspection has privacy and performance costs and is often blocked by certificate pinning or encryption protocols that do not support interception. Metadata detection is probabilistic. Endpoint inspection requires endpoint presence.

---

## 4. Timing Manipulation

A slow attack spreads actions across a long period so that per-window thresholds are not crossed. Examples include slow port scanning, low-and-slow web requests, and password spraying described in `[[Password-Spraying]]`.

Detection needs long windows and statistical baselines rather than fixed thresholds. A host that connects to 500 destinations over one hour may look normal in any one minute but is clearly anomalous over the full window. The cost is storage and compute: long-window analytics are more expensive than simple threshold rules.

---

## 5. Protocol Misuse

Protocol misuse includes:

- running a service on a port normally reserved for something else, such as SSH on port 443;
- tunnelling one protocol inside another, described in `[[Tunneling]]`;
- using uncommon TCP flag combinations to elicit different responses from different systems;
- using DNS, ICMP, or another broadly permitted protocol as a carrier, described in `[[DNS-Tunneling]]` and `[[Covert-Channels]]`;
- crafting traffic that a parser handles differently from the destination application.

The common theme is exploiting differences in how devices interpret traffic. A firewall, an IDS, a load balancer, and a server may each take a slightly different view of the same packet sequence.

---

## 6. Normal and Abnormal Behaviour

Normal behaviour:

- fragments appear occasionally, mostly from specific applications, and are reassembled without overlap;
- encrypted sessions go to known destinations with expected fingerprints;
- connection rates follow a clear daily pattern;
- services listen on their standard ports.

Abnormal behaviour:

- a high ratio of fragmented packets, or fragments with tiny payloads;
- overlapping fragments with conflicting data;
- a service on a port that does not match its protocol;
- an encrypted session to a destination with no legitimate reason;
- activity that continues at a very low but very regular rate for hours;
- TCP flags that are rarely seen in normal traffic from a host.

---

## 7. Detection

### 7.1 Wireshark display filters

```text
ip.flags.mf == 1 || ip.frag_offset > 0
tcp.flags.syn == 1 && tcp.flags.fin == 1
tcp.len == 0 && tcp.flags == 0x02
```

The first filter finds IP fragments. The second finds an unusual SYN plus FIN combination. The third finds SYN packets with no payload, which is normal for a handshake but notable in aggregate.

### 7.2 TShark

```bash
# Purpose: count fragmented packets by source in a lab capture.
tshark -r lab-capture.pcapng -Y 'ip.flags.mf == 1 || ip.frag_offset > 0' \
  -T fields -e ip.src | sort | uniq -c | sort -rn
```

The command needs only read access to your capture. A host with a very high fragment count compared with the baseline is a lead. Verify field names against your TShark version.

### 7.3 Suricata configuration

Suricata performs defragmentation and TCP stream reassembly before rule evaluation. Relevant settings live in the `stream` and `defrag` sections of `suricata.yaml`.

```yaml
stream:
  reassembly:
    depth: 1mb
defrag:
  max-frags: 8192
  memcap: 64mb
```

`depth` controls how much of each reconstructed stream is inspected; increasing it helps detect payloads placed late in a session but costs memory. `max-frags` and `memcap` bound the defragmentation engine. Validate any configuration change with `suricata -T -c /etc/suricata/suricata.yaml` before restarting.

### 7.4 Zeek

Zeek reassembles TCP streams for its protocol analysers and logs fragments through its `notice.log` when suspicious patterns appear. It also emits connection state in `conn.log`, which supports long-window timing analysis. Verify available notices and fields against Zeek 6.x documentation.

### 7.5 Behavioural detection

- Compare fragment rates per host against a baseline.
- Alert on service-on-wrong-port using protocol detection rather than port numbers.
- Use long-window counts for slow scanning and spraying.
- Correlate endpoint process information with unusual traffic patterns.

---

## 8. Prevention and Mitigation

1. Enable defragmentation and stream reassembly in the IDS, and tune the limits for your traffic.
2. Apply traffic normalisation at network boundaries where supported.
3. Use protocol detection rather than port-based rules in firewalls and IDS.
4. Inspect metadata for encrypted traffic and keep endpoint coverage for content.
5. Use long analysis windows for rate-based detections.
6. Keep signatures updated, but do not rely on signatures alone.
7. Monitor sensor health: an overloaded sensor drops packets and creates its own blind spots.
8. Use defence in depth so that evasion of one control is caught by another.
9. Tune false positives carefully; a noisy sensor gets ignored, which is a form of successful evasion.

---

## 9. Safe Lab Example

Assumed versions: Ubuntu 24.04 with Scapy and Suricata 7.x, Windows 11 23H2 client, Zeek 6.x, Wireshark 4.x. Network `192.168.56.0/24`.

1. Snapshot the VMs and confirm isolation.
2. Generate a baseline capture of a normal file transfer with no fragmentation.
3. Use Scapy to generate a benign lab message split across two IP fragments. Send it only to your lab host.
4. Capture the traffic and run the TShark command in section 7.2. Confirm fragments are present.
5. Write a simple Suricata rule that matches the full message string in a single packet, replay the fragmented capture, and observe whether it fires. Then enable defragmentation and replay again. Record the difference. This is the core learning outcome.
6. Generate a slow sequence of harmless requests over ten minutes and confirm that a short-window threshold does not fire while a long-window analysis does.
7. Clean up: delete the scripts, captures, and temporary rules, restore Suricata configuration, and restore snapshots.

Only lab-generated traffic is used. No target outside the lab receives packets.

> [!warning+] Sensor configuration
>
> Increasing reassembly depth or fragment limits raises memory use and can affect sensor stability. Change one setting at a time, validate with `suricata -T`, and monitor resource use during the test.

---

## 10. Limitations

- Normalisation can be bypassed if the sensor and the target apply different reassembly policies and the attacker knows which one the sensor uses.
- Encrypted traffic cannot be inspected by a passive sensor without a decryption point.
- Long-window analysis needs significant data retention.
- Many evasion ideas are research demonstrations rather than reliable production techniques against modern sensors.
- Overly aggressive normalisation can break legitimate applications that rely on unusual packet structures.

---

## References

- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — IETF, September 1981. Accessed 2026-11-23.
- [RFC 9293: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, August 2022. Accessed 2026-11-23.
- [Suricata User Guide, defragmentation and stream reassembly](https://docs.suricata.io/en/latest/configuration/suricata-yaml.html) — Suricata, current. Accessed 2026-11-23.
- [Zeek Documentation](https://docs.zeek.org/en/master/) — Zeek, current. Accessed 2026-11-23.
- [NIST SP 800-94: Guide to Intrusion Detection and Prevention Systems](https://doi.org/10.6028/NIST.SP.800-94) — NIST, 2007. Accessed 2026-11-23.
- [MITRE ATT&CK, Obfuscated Files or Information, T1027](https://attack.mitre.org/techniques/T1027/) — MITRE, current. Accessed 2026-11-23.
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark, current. Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current. Accessed 2026-11-23.
