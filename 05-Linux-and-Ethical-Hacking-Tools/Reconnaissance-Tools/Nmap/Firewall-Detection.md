---
title: Firewall Detection and Evasion with Nmap
aliases:
  - Firewall Detection Nmap
  - Nmap Firewall Mapping
tags:
  - nmap
  - firewall
  - evasion
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Firewall Detection and Evasion with Nmap

> [!info]+ Key idea
>
> Nmap does not directly identify a firewall. It infers filtering by comparing how probes behave, then offers options that change the visible packet pattern. Those inferences are evidence about the network path, not proof of a specific device.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.0/24`. Decoy and spoofing options can send traffic that appears to come from other addresses. Never use real third-party addresses as decoys, and never apply these techniques outside a written scope.

## Introduction

A firewall is a device or mechanism that controls traffic between networks. From a scanning position, the tester cannot see the device directly. What can be seen is its effect: packets that are dropped, rejected with ICMP errors, or answered by a device that is not the intended host.

Nmap's approach is therefore comparative. A SYN probe tests new connections. An ACK probe tests a packet that looks like part of an established connection. A fragmented probe tests whether the filter reassembles packets. Differences between the results reveal how the path handles each case.

This note explains those comparisons, the packet-level evidence they produce, and the options that change the visible pattern. It also explains the legal and operational risks of evasion techniques.

## What Can and Cannot Be Inferred

A scan cannot reveal a firewall's make, model, or rule list. It can reveal outcomes: which packets pass, which are dropped, and which generate errors. A tester who claims to have identified a specific firewall product from a port scan alone has overstated the evidence.

The useful conclusions are narrower. A port that returns RST to an ACK is reachable by that packet. A port that returns ICMP administratively prohibited has been deliberately refused. A port that produces silence may be dropped. Each conclusion is about a packet path.

> [!important]+ Inference, not identification
>
> Use language such as "consistent with filtering" rather than "firewall detected". The difference matters in a report.

## Inference Flow

```mermaid
flowchart TD
    A["Send SYN probe"] --> B["Send ACK probe to same port"]
    B --> C{"Compare results"}
    C -- "SYN filtered, ACK unfiltered" --> D["New connections blocked, established-looking packets allowed"]
    C -- "both filtered" --> E["Broad filtering on path"]
    C -- "both open or closed" --> F["No filtering observed on these probes"]
    D --> G["Report as inference with evidence"]
    E --> G
    F --> G
```

The diagram shows that filtering is inferred from differences. A single probe rarely proves anything on its own.

## Packet-Level Comparison

| Observation | SYN result | ACK result | Reasonable inference |
| --- | --- | --- | --- |
| RST to ACK, SYN-ACK to SYN | open | unfiltered | Port reachable and service listening |
| RST to ACK, RST to SYN | closed | unfiltered | Port reachable, no service listening |
| Silence to ACK, RST to SYN | closed | filtered | Filter drops standalone ACK packets |
| RST to ACK, silence to SYN | filtered | unfiltered | Filter blocks new connections |
| ICMP administratively prohibited | filtered | filtered | Explicit rule refusing traffic |
| Silence to both | filtered | filtered | Broad drop or timing problem |

The last row is the least certain. Silence can be caused by a firewall, by packet loss, or by a timeout that is too short. Check timing before concluding that filtering is present.

## Core Techniques

The ACK scan is the primary tool. It is described in detail in [[ACK-Scan]]. Comparing its output with a SYN scan separates filtering from simple port closure.

Fragmentation with `-f` or `--mtu` splits probes across several IP fragments. Some filters inspect only the first fragment, so a fragmented probe may pass where a whole packet is dropped. This behaviour is an observation about the filter, not a guaranteed bypass.

Decoys with `-D` make a scan appear to come from several addresses. The target sees probes from the real source and from the decoy addresses. Because decoy addresses may belong to real people or organisations, this option must be used with addresses you own or with reserved documentation addresses in a lab.

Source port selection with `-g` chooses the probe's source port. Some rules allow traffic from port 53 or 80. Changing the source port can change which rule applies. Source address spoofing with `-S` changes the apparent source and can prevent replies from returning to the scanner.

Additional payload options include `--data-length`, which appends bytes to probes, and `--badsum`, which sends a deliberately invalid checksum. These change how a stack or filter processes the packet.

## Privileges and Timing

All of these techniques require raw-packet privileges. Fragmentation, source spoofing, and MAC spoofing cannot be done through a normal socket. On Linux, root or `CAP_NET_RAW` is required.

Timing matters more in firewall mapping than in a simple inventory. A filter that rate-limits drops can produce different results at different rates. Use a consistent template when comparing scans, and record the template with the evidence.

## Practical Lab Commands

```bash
# ACK scan to map filtering
sudo nmap -sA -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/fw-ack.xml

# Fragmented SYN scan using reserved lab addresses as decoys
sudo nmap -sS -f -D 192.168.56.201,192.168.56.202 -T3 \
  -p 22,80 192.168.56.10 -oX ~/recon-lab/outputs/fw-fragment.xml

# Probe with an unusual source port in the lab
sudo nmap -sS -g 53 -T3 -p 80 192.168.56.10
```

The decoy addresses in the example are inside the private lab range and should be unused addresses within your own network. Never substitute real public addresses. The fragmented scan is used to compare how the target reacts when the probe is split.

Expected result in a simple lab with no filtering is that fragmentation and source port changes do not alter the port states. A change indicates that some device is treating the packets differently.

## Python: Comparing Filtering Evidence

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"

def states(filename):
    root = ET.parse(base / filename).getroot()
    result = {}
    for port in root.findall(".//port"):
        state = port.find("state")
        if state is not None:
            result[port.get("portid")] = state.get("state")
    return result

syn = states("ack-compare-syn.xml")
ack = states("fw-ack.xml")

for number in sorted(syn, key=int):
    pair = f"syn={syn[number]} ack={ack.get(number, 'absent')}"
    if syn[number] != ack.get(number):
        print(f"DIFFERENT port {number}: {pair}")
```

`ET.parse` loads both scan files, and a helper returns a dictionary of port states. The loop prints only ports where the two scans disagree. Expected output in an unfiltered lab is no differences. Differences are the evidence that filtering affects one probe type.

## Detection and Remediation

Evasion techniques are visible. Fragmentation produces fragments that a detection system can reassemble. Decoys produce multiple sources that can be correlated. Source port manipulation is visible in the port field. None of these techniques removes traffic.

Defenders can filter fragments, alert on unusual source ports, and correlate scan patterns over time. Rate limiting reduces the effectiveness of fast probes. A well-monitored network detects the comparisons themselves because they occur close together.

## Legal and Operational Risks

Decoy and spoofing options carry real risk. A decoy address that belongs to someone else makes it appear that the third party scanned the target. That can trigger an incident response against an innocent party and may be unlawful. Use only addresses you own or reserved documentation ranges inside your lab.

Source spoofing can also break the scan, because replies return to the spoofed address rather than to you. Fragmentation can confuse network devices and services. Use these options only in a controlled lab.

## Limitations

Nmap cannot identify a firewall product from scan results. It cannot see rules that affect traffic it never probes. A result that appears unfiltered may simply mean the probe matched an allowed path. All conclusions are conditional on the probes used.

## Common Errors

One error is claiming to have detected a specific firewall. Another is using public addresses as decoys. A third is changing several options at once and attributing the resulting difference to one of them.

## Historical Context

Firewall mapping scans were developed when simple packet filters were common and behaved differently for SYN and ACK packets. Modern stateful devices are more complex, but the comparative method remains useful because it reveals how a path treats different packet types.

## Advanced Considerations

A careful lab experiment changes one variable at a time. Run a baseline ACK scan, then a fragmented one, then one with a changed source port. Compare each with the baseline. This isolates the effect of each option and produces clean evidence.

## Extended Discussion: Reporting Inference

A report should state the probes, the observed responses, and the inference. It should not state that a firewall was identified unless independent evidence exists, such as a configuration file you are authorized to read. The phrase "filtering behaviour consistent with a rule blocking new connections" is accurate and defensible.

## Summary

Filtering is inferred from differences between probe types. The ACK scan is the main tool. Fragmentation, decoys, and source port changes alter the visible pattern but do not remove traffic. All conclusions are inferences about a path.

## Historical Context

Firewall mapping scans were developed when network filters were mostly stateless. A stateless filter makes decisions per packet, so a SYN packet and an ACK packet to the same port can be treated differently. That difference made comparative scanning effective. Modern stateful devices track connections and can answer in more complex ways, but the comparative principle still reveals something useful about the path.

## Verification With Packet Capture

A capture shows the packets that produce each inference.

```bash
# Capture ACK probes during firewall mapping
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/fw-ack.pcap

# Run the ACK scan while the capture is active
sudo nmap -sA -T3 -p 22,80 192.168.56.10
```

The capture should show ACK packets with flags `0x10` and, for reachable ports, RST replies with flags `0x04`. Seeing the packets confirms that the conclusion is based on an actual response rather than on a scan summary.

## Detailed Interpretation of Silence

Silence is the most over-interpreted result in firewall mapping. A packet can be silent because a filter dropped it, because the target is overloaded, because a reply was delayed beyond the timeout, or because the protocol simply does not respond. The scan cannot distinguish these cases without additional evidence.

The practical response is to change one variable. Increase the timeout and retry count. Try a different probe type. Try the same probe from a different source port. If the result changes, the original silence was probably caused by timing or by a rule that depends on packet details.

## Security Analysis for Defenders

A defender sees all of these probes. Fragmentation produces fragments that must be reassembled. Decoys produce multiple apparent sources. Source port changes are visible in packet headers. A detection system that correlates these signals over time can identify a mapping exercise.

Mitigation includes filtering fragments where practical, alerting on unusual source ports, rate limiting, and correlating probe sequences. The goal is not to hide the network but to make reconnaissance observable.

## Extended Discussion: One Variable at a Time

A good mapping experiment changes one thing between runs. Start with a baseline SYN and ACK pair. Then run a fragmented ACK and compare only with the baseline ACK. Then change the source port and compare again. This discipline isolates the effect of each option.

Changing several options at once produces a result that cannot be attributed. If the port state changes after fragmentation, source port change, and decoys are all enabled, the tester cannot tell which caused it. Clean experiments produce defensible evidence.

## Summary of Evidence Rules

A conclusion about filtering must name the probes and the observed responses. It should use cautious language and avoid naming a product. It should record the timing settings, because silence can be a timing artifact.

## Additional Practical Notes

A firewall mapping exercise should start with the simplest probes. A SYN scan and an ACK scan on the same port set usually reveal most of the useful information. Fragmentation and decoys are specialized tools that answer narrower questions. Adding them before the baseline is understood makes the result harder to interpret.

```bash
# Simple baseline pair on the lab host
sudo nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/fw-baseline-syn.xml
sudo nmap -sA -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/fw-baseline-ack.xml
```

The two files form a reference. Any later change to the packet pattern can be compared against them.

## Final Note on Scope

All evasion options change the traffic a defender sees. They should be named in the written scope of an engagement. In a lab they are safe teaching tools; elsewhere they require explicit authorization.

## Extended Example: A Three-Stage Mapping Exercise

A complete lab mapping exercise uses three stages. First, establish a baseline with SYN and ACK scans on a small port set. Second, repeat the ACK scan with fragmentation. Third, repeat with a changed source port. Compare each stage against the baseline.

```bash
# Stage one: baseline pair
sudo nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/map-baseline-syn.xml
sudo nmap -sA -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/map-baseline-ack.xml

# Stage two: fragmented ACK
sudo nmap -sA -f -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/map-fragmented.xml

# Stage three: changed source port
sudo nmap -sA -g 53 -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/map-sourceport.xml
```

Each file can be parsed into a dictionary of port states and compared. An expected lab outcome is no difference between the stages, because a simple lab network does not filter differently by packet shape. Any difference is a strong signal worth investigating.

## Additional Discussion

A filtering inference should always name the two scans that produced it. A single ACK result is not enough to claim that a firewall is present, because silence can come from packet loss. A single SYN result is not enough either. The comparison is the evidence.

In the lab, a useful exercise is to place a simple host firewall on the target, run the baseline pair, add a rule, and run the pair again. The XML files from before and after show the rule's effect directly. This is one of the clearest demonstrations of how active reconnaissance observes a network.

## Knowledge Check

- Why cannot Nmap identify a firewall product from scan results?
- What does an RST response to an ACK probe indicate?
- Why must decoy addresses be owned or reserved lab addresses?
- Which scan is compared with ACK to reveal filtering of new connections?

## References

- [Nmap Firewall and IDS Evasion](https://nmap.org/book/man-bypass-firewalls-ids.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap ACK Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
