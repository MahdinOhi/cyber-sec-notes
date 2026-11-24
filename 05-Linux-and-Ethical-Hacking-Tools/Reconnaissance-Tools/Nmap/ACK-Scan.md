---
title: TCP ACK Scan
aliases:
  - ACK Scan
  - Nmap ACK Scan
tags:
  - nmap
  - tcp
  - firewall
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP ACK Scan

> [!info]+ Key idea
>
> An ACK scan sends a TCP packet with only the ACK flag set. It does not discover open ports; it maps filtering by showing which ports allow a packet to reach a TCP stack and which are blocked.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. An ACK scan sends packets that do not belong to a real connection and requires raw privileges. Never scan systems outside a written scope.

## Introduction

The ACK scan answers a different question from the other TCP scans. Instead of asking whether a service is listening, it asks whether a packet can reach the target's TCP stack at all. That makes it a firewall-mapping tool rather than a port-inventory tool.

The probe is a TCP segment with only the ACK bit set. According to RFC 793, a host receiving an ACK for a connection that does not exist should reply with RST. If that RST arrives, Nmap knows the packet reached a TCP stack and marks the port unfiltered. If nothing arrives, or if an ICMP administrative message arrives, the port is marked filtered.

The technique is valuable because it distinguishes filtering from simple port closure. A SYN scan cannot always tell whether silence means a dropped packet or an overloaded host. An ACK scan provides an independent view of the path.

## TCP Background

The ACK flag indicates that the acknowledgment number field is significant. It is normally set on every packet after the initial SYN of a handshake. A standalone ACK with no preceding SYN does not correspond to any connection state at the receiver.

A compliant stack responds to such a packet with RST, because the connection reference is invalid. The response does not depend on whether a service is listening on the destination port. That is precisely why the scan cannot determine openness: both open and closed ports produce the same RST if the packet gets through.

## Exact Flags Sent

| Header field | Value in the probe |
| --- | --- |
| Flags set | ACK |
| Flags clear | SYN, FIN, RST, PSH, URG |
| Flags byte | `0x10` |
| Acknowledgment number | Set by Nmap |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| IP protocol | 6 (TCP) |

The flags byte `0x10` is the defining feature. The acknowledgment number is included because the ACK bit is set, even though no connection exists.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends ACK 0x10"] --> B{"Response?"}
    B -- "RST 0x04" --> C["Port is unfiltered"]
    B -- "ICMP unreachable" --> D["Port is filtered"]
    B -- "no reply after retries" --> D
```

The diagram shows that there is no open result. The only positive evidence is RST, and it means that the packet reached a stack, not that a service is listening.

## Expected Responses by Port State

| Port state | Target response | Flags or ICMP | Nmap classification | Meaning |
| --- | --- | --- | --- | --- |
| Open | RST | `0x04` | unfiltered | Packet reached the stack |
| Closed | RST | `0x04` | unfiltered | Packet reached the stack |
| Filtered | ICMP destination unreachable | Type 3 codes 1, 2, 9, 10, 13 | filtered | Filter blocked the packet |
| Filtered | No response after retries | None | filtered | Silence assumed to be filtering |
| Open behind stateful firewall | No response or RST from firewall | Varies | filtered or unfiltered | Depends on firewall behaviour |

The first two rows are the key point. An ACK scan gives exactly the same result for an open port and a closed port when no filter is present. It cannot tell them apart by design.

## Required Privileges

An ACK scan needs raw-packet privileges. The operating system will not send a standalone ACK as the first packet of a connection.

```bash
sudo nmap -sA -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/ack-basic.xml
```

Without elevation Nmap reports that raw packets cannot be sent. It does not downgrade to another scan type.

## Timing and Performance

ACK scanning is fast because one probe is sent per port and a reachable stack responds immediately with RST. Filtered ports are slower because Nmap must wait and retry before declaring silence. The `-T3` template is the default.

A slower template increases the wait before classifying silence, which helps on a high-latency path. `--max-retries` controls the number of attempts. Because the scan often runs across many ports, a bounded rate with `--max-rate` keeps traffic predictable.

## Firewall Interaction

This is the scan's primary purpose. A stateless firewall with an access control list may drop ACK packets to certain ports, producing silence and a filtered classification. A stateful firewall may reply with RST for unmatched connections, making ports appear unfiltered even when no service exists. Some devices distinguish ACK packets with particular acknowledgment numbers, which Nmap's probe design takes into account.

Comparing a SYN scan with an ACK scan is the standard analysis. If SYN reports a port filtered but ACK reports it unfiltered, the firewall is blocking new connections while allowing packets that look like parts of established ones. If both report filtered, the filter is broad. If SYN reports closed and ACK reports unfiltered, the port is simply unused and reachable.

> [!important]+ Read unfiltered correctly
>
> Unfiltered does not mean open. It means the probe reached a TCP stack. Use a SYN scan or a connect scan to decide whether a service is listening.

## Practical Lab Commands

```bash
# ACK scan for firewall mapping
sudo nmap -sA -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/ack-lab.xml

# SYN scan of the same ports for comparison
sudo nmap -sS -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/ack-compare-syn.xml
```

The two files should be compared port by port. In a lab with no firewall filtering, the ACK scan should report every scanned port as unfiltered. A filtered result in that situation suggests either a configuration issue or a host firewall.

## Python: Comparing ACK and SYN Results

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"

def load(name):
    root = ET.parse(base / name).getroot()
    result = {}
    for port in root.findall(".//port"):
        state_el = port.find("state")
        if state_el is not None:
            result[port.get("portid")] = state_el.get("state")
    return result

syn = load("ack-compare-syn.xml")
ack = load("ack-lab.xml")

for number in sorted(syn, key=int):
    print(f"port {number}: syn={syn[number]} ack={ack.get(number, 'absent')}")
```

`ET.parse` loads both XML files, and a helper function builds a dictionary of port number to state. The final loop prints the two states side by side. Expected output is a table-like list where every port shows a SYN state and an ACK state of unfiltered or filtered.

## Detection and Remediation

An ACK scan is detectable because standalone ACK packets are unusual. A rule matching packets with ACK set and SYN clear, when no matching connection exists, can identify it. Stateful firewalls already track this condition and often log it.

Mitigation includes filtering unnecessary ports, logging firewall drops, and correlating ACK probes over time. A defender who sees many standalone ACKs from one source can infer that someone is mapping the ruleset.

## Limitations

The scan cannot find open ports. Its results depend heavily on firewall behaviour. A firewall that answers RST to everything makes every port appear unfiltered. A firewall that drops everything makes every port appear filtered. The technique must be paired with another scan type.

## Common Errors

The most common error is reporting unfiltered ports as open. Another is using the ACK scan alone and concluding that no services exist. A third is ignoring ICMP codes that indicate administrative filtering.

## Historical Context

The ACK scan was developed to solve a specific problem: distinguishing a filtered port from an open port when a SYN scan returns silence. Its design follows directly from RFC 793 state rules. It remains one of the most useful scans for understanding firewall behaviour even though it answers no question about services.

## Advanced Considerations

A window scan uses the same probe but reads a different field in the response, as described in [[Window-Scan]]. Combining ACK, SYN, and window results can reveal both filtering behaviour and stack-specific details. The automation pattern for comparing scans is covered in [[Nmap-Automation]].

## Extended Discussion: Mapping a Ruleset

A firewall ruleset can be thought of as a set of decisions about which packets pass. An ACK scan samples those decisions across many ports. The result is not a list of rules, because the scan observes outcomes rather than configuration, but it shows where the boundary lies.

In a lab, you can change a firewall rule between two ACK scans and compare the XML output. A port that changes from unfiltered to filtered shows the effect of the rule directly. This is one of the clearest ways to learn what a firewall does and is a good verification exercise.

## Summary

An ACK scan sends flags `0x10`. RST means unfiltered, silence or ICMP unreachable means filtered. It never identifies open ports. It requires raw privileges and is best used alongside a SYN scan.

## Historical Context

The ACK scan was created to answer a question that SYN scanning could not. When a SYN probe produces no response, the tester cannot tell whether the port is filtered by a firewall or whether the packet was simply lost. The ACK probe follows a different path through most filtering devices because it looks like traffic belonging to an established connection. Comparing the two responses reveals where filtering occurs.

The technique was documented in the early Nmap literature and became a standard part of firewall assessment. Its design follows directly from RFC 793, which requires a host to send RST when it receives an acknowledgment for a connection that does not exist. That rule makes the probe a reliable test of reachability to the TCP stack.

Modern networks are more complex. Stateful firewalls track connection state and may generate their own responses, and load balancers may terminate packets before they reach the intended host. The scan still works, but its results describe the path as much as the endpoint.

## Verification With Packet Capture

A capture shows the probe and the response clearly.

```bash
# Capture ACK probe traffic involving the lab host
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/ack.pcap

# Run the ACK scan while the capture is active
sudo nmap -sA -T3 -p 22,80 192.168.56.10
```

In the capture, each probe should show flags `0x10` from the scanner. For an unfiltered port, the target should reply with flags `0x04`. There should be no SYN packet and no handshake. Seeing this pattern confirms that the classification of unfiltered is based solely on the RST response.

## Detailed State-Machine Analysis

When a TCP segment arrives at a host, the stack looks for a connection matching the address and port pair. An ACK segment with no matching connection is invalid. RFC 793 directs the stack to send RST, because the acknowledgment cannot be associated with any sequence space. The response is generated by the transport layer, not by an application, so it occurs regardless of whether a service is listening.

That behavior explains the scan's central limitation. Both an open port and a closed port produce the same RST. The scan measures reachability to the stack, not the presence of a service. The state unfiltered is therefore a statement about the network path.

A firewall can intervene at two points. A stateless rule may drop the ACK based on port number alone, which produces silence. A stateful device may notice that no matching connection exists and generate its own RST or drop the packet. In the first case the port appears filtered; in the second it may appear unfiltered even though the packet never reached the target.

The practical remedy is comparison. A SYN scan tests new connections, which most firewalls handle differently from standalone ACKs. A connect scan tests a full handshake. Using all three gives a picture of how the path treats different packet types.

## Extended Discussion: Evidence and Scope

An ACK scan result should be reported as a mapping of filtering behaviour, not as a list of services. State the ports that produced RST and those that produced no response, and record the ICMP codes when present. Pair the result with a SYN scan so that a reader can see which ports are reachable and which are actually open.

In a lab, you can deliberately change a firewall rule between two runs and compare the XML files. A port that changes from unfiltered to filtered demonstrates the rule's effect. This is a good way to learn both the scan and the firewall.

## Additional Notes on Interpretation

An unfiltered result is a statement about the network, not about the host's services. It tells you that a standalone ACK reached a TCP stack. It does not tell you whether a service is listening, whether the host is the intended target, or whether the same result would occur at a different time. Each of those questions requires a separate check.

An ICMP administratively prohibited reply is particularly informative. It indicates that a device along the path is deliberately refusing the packet and identifies filtering behaviour directly. An ICMP port unreachable reply in response to an ACK is less common and may indicate a nonstandard stack or a device acting on behalf of the target. Record the exact code rather than a generic filtered label.

## Summary of Use

Use an ACK scan when the question is about filtering rather than services. Pair it with a SYN scan to separate blocked ports from unused ones. Report unfiltered as reachability to a stack, never as an open service.

## Final Considerations

The ACK scan is a specialist tool. It answers a question about reachability and filtering that no other scan answers as directly, but it says nothing about services. Keep it paired with a SYN scan in any report.

## Knowledge Check

- What flags byte does an ACK scan send?
- What does an unfiltered result mean?
- Why can an ACK scan not distinguish open from closed ports?
- Which scan should be paired with ACK to identify open ports?

## References

- [Nmap ACK Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Firewall and IDS Evasion](https://nmap.org/book/man-bypass-firewalls-ids.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
