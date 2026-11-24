---
title: Anomaly Detection in Packets
aliases:
  - Packet Anomaly Detection
  - Network Detection Engineering
  - Traffic Anomaly Detection
tags:
  - packet-analysis
  - detection
  - anomaly
  - threat-detection
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Anomaly Detection in Packets

> [!info]+ Key idea
>
> Packet anomaly detection finds traffic that deviates from established patterns or matches known malicious behaviour. It combines signatures, which catch known attacks precisely, with statistical and behavioural rules, which catch the unknown. The hard part is not writing a rule but tuning it so that it finds real attacks without burying analysts in false positives.

## What counts as an anomaly

An anomaly is a packet or flow that differs from what is expected on a network. The difference may be in a single field, such as an impossible TCP flag combination, or in aggregate behaviour, such as a host that suddenly sends ten times its normal volume. Anomalies are not automatically malicious. A new application, a misconfiguration, or a change in user behaviour can produce the same signal.

This is why detection is a process rather than a single rule. An analyst must understand the environment, build a baseline as described in [[Network-Traffic-Baselines]], write a rule, test it against both normal and attack traffic, and tune it until the signal-to-noise ratio is useful. That process is called detection engineering.

> [!note]+ Signature versus anomaly
>
> A signature matches a specific pattern, such as a byte sequence in an exploit or a known malicious domain. It has low false positives but catches only what is already known. An anomaly rule detects deviation from a baseline and can catch new attacks, but produces more false positives. Mature detection stacks use both.

## The detection engineering lifecycle

A practical lifecycle has six stages.

1. Define the behaviour you want to detect, in plain language. For example, "a host scanning many ports in a short time".
2. Map it to evidence that exists in packets, such as SYN packets to many destination ports from one source.
3. Write an initial rule with a threshold and a time window.
4. Test it against a known normal capture and a known attack capture from the lab.
5. Tune thresholds and add exceptions for legitimate systems.
6. Deploy, monitor false positives, and revisit when the network changes.

Each stage should produce a written artefact: a hypothesis, a query or script, test results, and a documented threshold with a rationale. This makes the detection reproducible and reviewable, which is a core requirement of a serious security programme.

```mermaid
flowchart TD
    HYP["Define the malicious behaviour"]
    EVID["Identify packet evidence"]
    RULE["Write a rule with threshold and time window"]
    TEST["Test against normal and attack captures"]
    TUNE["Tune thresholds and add exceptions"]
    DEPLOY["Deploy and monitor false positives"]
    HYP --> EVID
    EVID --> RULE
    RULE --> TEST
    TEST --> TUNE
    TUNE --> DEPLOY
    DEPLOY --> HYP
```

The loop back from deployment to definition is deliberate. Real traffic always reveals cases the original rule did not anticipate, and a rule that is never revisited decays over time.

## Common packet-level anomaly categories

The following categories cover most useful network detections. Each links to the protocol note that explains the underlying fields.

- Scanning and Sweeps: many SYN packets to sequential ports, or ICMP echo requests to many hosts. See [[TCP-Packet]] and [[ICMP-Packet]].
- Floods and denial of service: high rates of SYN, UDP, or ICMP traffic, often with spoofed sources. See [[TCP-Packet]], [[UDP-Packet]], and [[ICMP-Packet]].
- Spoofing and man-in-the-middle: ARP replies that do not match the Ethernet source, or duplicate IP-to-MAC mappings. See [[ARP-Packet]] and [[MAC-Addresses]].
- Malformed packets: invalid header lengths, impossible flags, or bad checksums. These appear in every protocol note.
- Covert channels and tunnelling: DNS queries with long random labels, ICMP with large payloads, or TLS on unexpected ports. See [[DNS-Packet]], [[ICMP-Packet]], and [[TLS-Packet]].
- Beaconing: regular, low-volume connections from many internal hosts to one external destination. This is a behaviour rather than a single packet feature.
- Data exfiltration: unusually large outbound transfers, often encoded in DNS or sent over encrypted channels.
- Credential attacks: repeated failed logins, which appear in application protocols such as HTTP, or suspicious authentication patterns.
- Reconnaissance and enumeration: directory scanning in HTTP, zone transfer attempts in DNS, and ARP sweeps. See [[HTTP-Packet]] and [[DNS-Packet]].

MITRE ATT&CK provides a common vocabulary for these behaviours. Mapping a detection to a technique such as Network Service Discovery or Application Layer Protocol helps teams understand coverage and gaps. ATT&CK is a knowledge base of adversary behaviour, not a rule set, so the mapping is an aid to communication rather than a substitute for a rule.

## Statistical methods in simple terms

Anomaly detection often uses statistics, but the underlying ideas are approachable.

A threshold is a fixed limit, such as more than 100 SYN packets in 10 seconds from one source. Thresholds are easy to understand but brittle, because the right value depends on the network.

A baseline-relative rule compares current behaviour with a learned norm, such as three times the host's average outbound bytes. These adapt to the environment but need a reliable baseline from [[Network-Traffic-Baselines]].

A rate or sliding-window calculation counts events over a moving interval rather than a fixed clock boundary, which avoids missing bursts that straddle a boundary.

Entropy measures randomness. High entropy in a DNS label suggests encoding or generation by an algorithm, as used in the DNS script in [[DNS-Packet]].

A Z-score measures how many standard deviations a value is from the mean. It is useful when values follow a roughly normal distribution and misleading when they do not, which is common in network traffic.

> [!important]+ Simple beats clever
>
> A well-tuned threshold on one clear feature usually outperforms a complex model that nobody can explain. Start simple, measure the result, and add complexity only when a specific failure demands it. This is the same principle that favours the smallest working solution in engineering.

## Writing detections with tshark and Python

A detection can be expressed as a query or as a script. Queries are fast to write and useful for hunting; scripts allow state and custom logic and are the basis for automation in [[Packet-Analysis-Automation]].

The following tshark commands illustrate simple detections on a prepared capture.

```bash
# SYN packets per source: a basic scan indicator
tshark -r lab.pcap -Y "tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields -e ip.src | sort | uniq -c | sort -rn | head -n 10

# Duplicate ARP claims: one IP mapped to several MAC addresses
tshark -r lab.pcap -Y "arp.opcode == 2" -T fields -e arp.src.proto_ipv4 -e arp.src.hw_mac | sort -u

# DNS queries with long names: a tunnelling heuristic
tshark -r lab.pcap -Y dns -T fields -e dns.qry.name | awk 'length($0) > 40' | head -n 20
```

The first command counts SYN-only packets by source using standard Unix tools; a host far above the others is a scanning candidate. The second lists unique IP-to-MAC claims from ARP replies, which can be compared manually for conflicts. The third finds long DNS names. These are hunting aids, not finished rules, because they lack time windows and thresholds.

A Scapy script can add a time window and a threshold.

```python
from scapy.all import PcapReader, IP, TCP
from collections import defaultdict

WINDOW = 10.0
THRESHOLD = 20
events = defaultdict(list)

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt and TCP in pkt:
            flags = int(pkt[TCP].flags)
            if flags & 0x02 and not flags & 0x10:
                events[pkt[IP].src].append(float(pkt.time))

for src, times in events.items():
    times.sort()
    for i in range(len(times)):
        j = i
        while j < len(times) and times[j] - times[i] <= WINDOW:
            j += 1
        if j - i >= THRESHOLD:
            print(f"{src}: {j - i} SYN packets in {WINDOW} seconds")
            break
```

The script records the timestamp of each SYN-only packet per source, sorts them, and uses a sliding window to find any interval containing at least twenty packets within ten seconds. `pkt.time` is the capture timestamp, and the SYN and ACK masks are 0x02 and 0x10. Printing once per source keeps the output readable. This is a real detection pattern: count, window, threshold, and alert. Test the values against your own baseline before using them.

> [!warning]+ Test thresholds before trusting them
>
> The numbers above are examples, not universal constants. On a busy lab with a port scanner they are reasonable; on a large network they will fire constantly. Always run a new rule against a known-normal capture first, record the false-positive count, and then adjust. Never deploy an untested threshold into a real detection pipeline.

## From detection to alert: reducing false positives

False positives are the main reason detection programmes fail. Analysts who receive hundreds of meaningless alerts stop reading them. Several techniques reduce noise.

- Scope rules to the right assets. A rule about database traffic should apply only to database servers.
- Add exceptions for known systems, with a documented owner and expiry date.
- Require two independent signals, such as a scan pattern plus an unusual destination.
- Use suppression to avoid repeating the same alert for the same host within a time window.
- Tune with real data, not guesses, and record the false-positive rate in the rule's documentation.
- Provide context in the alert: source, destination, count, time window, and the baseline value that was exceeded.

Every rule should have a runbook describing what the alert means, how to verify it, and what to do if it is true or false. Without a runbook, the same alert will be interpreted differently by different analysts. Runbooks and reporting are in the tool usage templates directory of this module, reached by path as `05-Linux-and-Ethical-Hacking-Tools/Tool-Usage-Templates/`.

## Security analysis of the detector itself

A detection system has its own attack surface and failure modes.

- An attacker can evade a threshold by staying just below it or by slowing down, which is why behaviour-based rules complement volume rules.
- An attacker can deliberately generate false positives to exhaust analysts, a tactic known as alert fatigue or detection saturation.
- A detector that relies on a single field can be bypassed by changing that field, such as using a non-standard port for a protocol.
- Encryption hides payload-based indicators, so detectors must rely on metadata and endpoint telemetry.
- Capture loss, described in [[Packet-Capture-Linux]], means the detector may simply miss the attack. Monitor the detector's own health.

Defenders mitigate these issues with layered rules, rate limits on alerting, encryption-aware designs, and health checks that confirm the sensor is seeing traffic. A sensor that has been silently blind for a day is worse than no sensor, because it creates false assurance.

> [!warning]+ Authorized lab only
>
> Test all detection rules against traffic you generate in a private lab on ranges such as 10.0.0.0/24 or against prepared captures. Never scan or flood a real network to test a rule, never use real credentials in a test, and never assume a rule is safe because it worked once. Document the test traffic and the expected alert so the rule can be validated again after changes.

## Practical lab workflow

1. Build a clean baseline capture following [[Network-Traffic-Baselines]].
2. Generate one lab attack per category, such as a small port scan, a SYN flood, a forged ARP reply, a long DNS query, and a regular beacon.
3. Capture each attack separately and label the files clearly.
4. Write a query or script for each behaviour and run it against the clean capture, recording any false positives.
5. Run it against the attack capture and confirm it fires with the expected fields.
6. Tune the threshold, add an exception if needed, and rerun both tests.
7. Document the rule, its test results, and its limitations, then clean up all generated traffic and files.

## Advanced considerations

Machine learning is often proposed for anomaly detection, but it brings requirements that are easy to overlook. A model needs representative training data, careful feature selection, a defined retraining schedule, and an explanation of why it flagged something. Without those, it becomes an opaque source of alerts. For most learning labs, a well-understood statistical rule is more educational and more reliable than a black-box model.

Stateful detection connects packets across time and conversations. Examples include detecting a TCP connection that never completes a handshake, a DNS response that does not match a query, or a host that changes its behaviour after a period of quiet. Stateful logic is easier in Python than in a stateless display filter and is a key reason automation matters.

Correlation with other data sources improves accuracy. Logs from firewalls, DNS servers, and endpoints can confirm or refute a packet-based alert. A host that scans ports and then produces an authentication failure is more interesting than either event alone. Cross-domain correlation is part of the broader security operations practice described in `03-Network-Security/`.

## Worked example: tuning a scan rule

Assume the hypothesis is that a host scanning many ports will send SYN-only packets to many destination ports in a short time. The first step is to establish what normal looks like using the baseline from [[Network-Traffic-Baselines]]. Suppose the clean lab capture shows at most five SYN-only packets from any one host in a ten-second window, usually to different hosts as part of ordinary browsing.

An initial rule might alert at twenty SYNs in ten seconds. Testing it against the clean capture produces no alerts, which is good. Testing it against the lab scan capture produces an alert from the scanner within two seconds of the scan starting, which is the desired behaviour.

Now introduce a legitimate but unusual event into the clean capture, such as a monitoring system that checks many ports at once. The rule fires, producing a false positive. There are three options. Raise the threshold, which reduces sensitivity. Scope the rule to exclude the monitoring host's address, which is precise but requires maintenance. Or require a second signal, such as the destination ports being sequential, which distinguishes a scanner from a health check. The third option is usually the most robust because it attacks the behaviour rather than the address list.

After tuning, record the final rule with its threshold, window, scope, and the reason for each choice. Record the false-positive count from the clean test. Keep both test captures so that a future change to the rule can be validated against the same inputs. This is the automation equivalent of a regression test and is described further in [[Packet-Analysis-Automation]].

A final consideration is evasion. An attacker who knows the threshold can slow down and stay below it. A rule based only on volume will miss that. Add a complementary behavioural rule that looks for sequential port access regardless of rate, and accept that the two rules together cover more of the space than either alone. This layered approach is the same reasoning used for signature plus anomaly detection at the start of this note.

## Where to go next

Read [[Network-Traffic-Baselines]] for the reference behaviour, [[Network-Forensics-Packets]] for what to do after an alert, [[Packet-Analysis-Automation]] for production scripts, and [[Packet-Filtering-Fundamentals]] for the filters used in queries. Detection frameworks and adversary behaviour are in `03-Network-Security/` and `12-Security-Standards-and-Frameworks/`.

## References

- [NIST Special Publication 800-94: Guide to Intrusion Detection and Prevention Systems](https://csrc.nist.gov/pubs/sp/800/94/final) — NIST, 2007. Accessed 2026-11-25.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Network Service Discovery](https://attack.mitre.org/techniques/T1046/) — MITRE, current. Accessed 2026-11-25.
- [Wireshark User Guide: Statistics](https://www.wireshark.org/docs/wsug_html_chunked/ChStatTables.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [CISA: Detection Engineering](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-25.
- [RFC 4987: TCP SYN Flooding Attacks and Common Mitigations](https://www.rfc-editor.org/rfc/rfc4987) — IETF, 2007. Accessed 2026-11-25.
