---
title: TCP NULL Scan
aliases:
  - NULL Scan
  - Nmap NULL Scan
tags:
  - nmap
  - tcp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP NULL Scan

> [!info]+ Key idea
>
> A NULL scan sends a TCP packet with no control flags set. A compliant stack answers RST for closed ports and ignores the probe for open ports, which lets Nmap classify ports without a handshake.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. A NULL scan sends a packet with an unusual header and requires raw privileges. Never scan systems outside a written scope.

## Introduction

The NULL scan is the most unusual of Nmap's flag-based scans because the probe has no flags at all. Every control bit in the TCP flags byte is zero. The packet still has a valid header with source and destination ports, sequence numbers, and a data offset, but it carries none of the signals that normally drive a connection.

RFC 793 describes how a host should handle a segment arriving for a port with no matching connection: send RST, except for a segment that already has RST set. A packet with no flags is therefore treated like any other invalid segment. If the port is closed, the stack sends RST. If the port is open but no connection exists, the segment is ignored.

As with the FIN and Xmas scans, silence is ambiguous. An open port and a filtered port both produce no reply, so Nmap reports open|filtered. The technique is most useful as part of a set of probes and as a way to study how a stack handles invalid input.

## TCP Background

TCP control flags tell the receiver what the sender intends. SYN starts a connection, ACK acknowledges data, FIN ends a session, RST resets one, PSH asks the receiver to deliver data promptly, and URG marks urgent data. A packet with none of these flags has no valid intent in the normal protocol flow.

That invalidity is the point. The response reveals how strictly the target implements the standard. A stack that follows the rule sends RST only for closed ports. A stack that rejects all invalid segments sends RST for every port, making the scan useless for classification but informative about the implementation.

## Exact Flags Sent

| Header field | Value in the probe |
| --- | --- |
| Flags set | None |
| Flags clear | SYN, FIN, RST, PSH, ACK, URG |
| Flags byte | `0x00` |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| Acknowledgment number | Zero |
| IP protocol | 6 (TCP) |

The flags byte value `0x00` is the defining feature. Some stacks also treat the reserved bits, and a modern implementation may include ECN bits, but the control flags remain clear.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends flags 0x00"] --> B{"Response?"}
    B -- "no reply on compliant stack" --> C["Port is open or filtered"]
    B -- "RST 0x04" --> D["Port is closed"]
    B -- "ICMP unreachable" --> E["Port is filtered"]
```

The flow matches the FIN and Xmas scans. The only difference is the flags byte in the probe. Understanding one of these scans makes the others straightforward.

## Expected Responses by Port State

| Port state | Target response | Flags or ICMP | Nmap classification | Reported reason |
| --- | --- | --- | --- | --- |
| Open | No response | None | open|filtered | `no-response` |
| Closed | RST | `0x04` | closed | `reset` |
| Filtered | ICMP destination unreachable | Type 3 codes 1, 2, 9, 10, 13 | filtered | `icmp-unreach` |
| Filtered | No response | None | open|filtered | `no-response` |
| Non-compliant stack | RST for every port | `0x04` | closed for all ports | `reset` |

A RST response is the only definite result, and it means closed. There is no positive response that proves a port open, which is why the technique is weaker than a SYN scan.

## Required Privileges

A NULL scan needs raw-packet privileges. The operating system's socket interface cannot produce a TCP segment with no control flags as the first packet of a connection.

```bash
sudo nmap -sN -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/null-basic.xml
```

The command writes XML so that the reasons can be examined later. Running it without elevation produces a clear privilege error.

## Timing and Performance

Timing behaves like the FIN scan. One probe is sent per port, and silence forces Nmap to wait and retry before classifying a port as open|filtered. Closed ports return quickly because RST arrives immediately.

The `-T3` template is the default. A slower template increases the wait before declaring silence, which reduces false open|filtered results on a high-latency path. A faster template risks classifying a port before a delayed RST arrives. `--max-retries` sets the number of attempts before giving up.

## Firewall and IDS Interaction

A NULL packet is highly unusual in normal traffic. Stateless firewalls often drop it, producing silence and open|filtered results. Stateful devices may treat it as invalid and reply with RST, making ports appear closed. A network intrusion detection system can detect a NULL scan with a simple rule matching packets where all control flags are zero.

The technique is therefore easy to detect and often ineffective across a firewall. Its value in a lab is pedagogical: it demonstrates how protocol rules become scan techniques and how implementations deviate from those rules.

## Practical Lab Commands

```bash
# NULL scan of a limited lab port set
sudo nmap -sN -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/null-lab.xml

# Compare NULL with FIN on the same ports
sudo nmap -sF -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/null-compare-fin.xml
```

A Linux target often gives the same results for NULL and FIN. A difference indicates that the target treats the two flag combinations differently, which may reveal a firewall rule or a stack quirk.

## Python: Parsing NULL Scan XML

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "null-lab.xml"
root = ET.parse(path).getroot()

open_filtered = []
closed = []
for port in root.findall(".//port"):
    state_el = port.find("state")
    if state_el is None:
        continue
    state = state_el.get("state", "unknown")
    entry = (port.get("portid"), state_el.get("reason", "not recorded"))
    if state == "open|filtered":
        open_filtered.append(entry)
    elif state == "closed":
        closed.append(entry)

print("open|filtered ports:", len(open_filtered))
print("closed ports:", len(closed))
```

`ET.parse` loads the file, and each port's state child provides the classification. The script counts the two states that a NULL scan normally produces. Expected output is two counts matching the lab configuration.

## Detection and Remediation

A defender can detect NULL scans by matching TCP packets with all control flags clear. Such packets are rare in legitimate traffic, so the rule has a low false-positive rate. A sequence to many ports is stronger evidence still.

Mitigation includes filtering unused ports, alerting on invalid flag combinations, and correlating over longer periods to catch slow scans. Because the technique often fails against a firewall, a defender may see only the dropped packets, which is still enough for detection.

## Limitations

The scan cannot prove that a port is open. It depends on RFC 793 behaviour that many stacks do not follow. It needs raw privileges. It is conspicuous. And it can be defeated by a device that answers RST to all probes.

## Common Errors

A common error is reporting open|filtered as open. Another is assuming results from a Linux lab host will match a Windows host. A third is using a fast timing template on a slow path and misreading late responses.

## Historical Context

The NULL scan was documented alongside FIN and Xmas scans as part of early research into stack behaviour. These techniques showed that a scanner could learn about a host by sending packets that no legitimate application would send. That insight underpins modern OS detection and many firewall-mapping techniques.

## Advanced Considerations

Combining NULL, FIN, and Xmas results produces a small behavioural fingerprint. A stack that ignores all three on open ports and sends RST on closed ports behaves like a classic UNIX implementation. A stack that sends RST for everything behaves differently. Nmap's OS detection formalises this idea with many more probes, as described in [[OS-Detection]].

## Extended Discussion: Reporting Ambiguity

A professional report should describe an open|filtered result as unresolved. It should name the technique that produced it and state that another probe is needed. This is not a weakness in the report; it is accurate representation of the evidence. A reader who sees open|filtered and understands the packet rules will know exactly why the tester could not decide.

## Summary

A NULL scan sends flags `0x00`. RST means closed, silence means open|filtered, and ICMP unreachable means filtered. It needs raw privileges, is fast but inconclusive for open ports, and is easily detected.

## Historical Context

The NULL scan was one of the original flag-based probes documented by the Nmap project. It was created during a period when security researchers were systematically testing how different TCP implementations responded to packets that violated normal protocol expectations. The observation that a closed port answers RST while an open port stays silent became the basis for several scan types.

At the time, many systems followed RFC 793 closely enough that these techniques worked well. Since then, stacks have become more defensive, and firewalls have become more common. A modern host may reject every invalid segment, which removes the distinction the scan depends on. The technique is still worth learning because it demonstrates how protocol rules can be used as an information source and because it remains useful in controlled labs.

## Verification With Packet Capture

The most direct way to confirm the probe is to capture it.

```bash
# Capture traffic involving the lab host during a NULL scan
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/null.pcap

# Run the scan while the capture is active
sudo nmap -sN -T3 -p 22,80 192.168.56.10
```

In the capture, an open port on a Linux target should show a packet with flags `0x00` from the scanner and no response. A closed port should show the same probe followed by RST from the target. Seeing the empty flags field in the packet bytes makes the name of the scan immediately clear.

## Comparison With Other Flag Scans

NULL, FIN, and Xmas scans all rely on the same response rule. They differ only in the flags byte of the probe: `0x00`, `0x01`, and `0x29`. Running all three against the same lab host is a useful experiment because it shows whether the target treats each invalid combination the same way.

```bash
# NULL scan
sudo nmap -sN -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/null-compare.xml
# FIN scan
sudo nmap -sF -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/fin-compare.xml
# Xmas scan
sudo nmap -sX -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/xmas-compare.xml
```

A Linux target usually gives the same answers to all three. A different pattern indicates that a firewall or stack is treating one combination differently. That difference is a finding about the path, not a failure of the technique.

## Security Analysis for Defenders

A defender can detect a NULL scan by matching TCP packets in which every control flag is clear. Such packets are rare in legitimate traffic, so the signature is precise. A sequence of them to many ports is conclusive. Firewall logs record the drops, and flow data shows the pattern even when full packets are not stored.

Remediation includes filtering unused ports, alerting on invalid flag combinations, and correlating observations over longer windows to catch slow scans. Because the technique often fails across a firewall, the defender may see only dropped packets. That is still enough for detection.

## Extended Discussion: Why Silence Is Honest

It is tempting to treat open|filtered as a weak form of open, but the two statements are logically different. An open port has produced positive evidence. An open|filtered port has produced none. A report that conflates them overstates what the scan showed and can lead to wasted effort later.

The correct response to unresolved results is a second probe, not a stronger interpretation. A SYN scan can often distinguish an open port from a filtered one because it produces SYN-ACK for open ports. A connect scan can confirm reachability through a full handshake. Changing the question is more productive than reinterpreting the answer.

## Detailed Protocol Analysis

To understand why the NULL scan works, it helps to follow the target's processing steps. When a TCP segment arrives, the stack first validates the header. It checks source and destination ports, sequence numbers, the checksum, and the data offset. The flags byte is then examined to decide which state machine transition applies. A packet with no flags does not match any normal transition for a new connection.

The stack then looks for an existing connection matching the address and port pair. If none exists and the destination port has no listening application, the standard response is RST. If a service is listening but no connection exists, the response depends on implementation. A strict implementation ignores the segment, while a defensive one sends RST. That branch is exactly what the scan measures.

Firewalls introduce another branch. A stateless filter may drop the packet based on an access control list, producing no reply. A stateful filter may treat a flagless segment as invalid and generate RST on behalf of the target. Both cases change the result, and both provide evidence about the network path rather than the host.

The practical consequence is that a NULL scan result should never be read in isolation. The same silence can mean an open port on a compliant stack or a dropped packet at a firewall. The same RST can mean a closed port or a defensive stack. Cross-checking with a SYN scan resolves most of these cases because the SYN probe follows a normal path that firewalls are designed to handle.

## Recording the Result

An XML record from a NULL scan should be stored with the command line and the timing template. The reason attribute is the most important field because it states whether the classification came from a reset, an ICMP message, or a timeout. A report that lists only the state loses that information.

## Knowledge Check

- What flags byte does a NULL scan send?
- What is the only definite response in a NULL scan and what does it mean?
- Why is silence reported as open|filtered?
- Why is a NULL scan easy to detect?

## References

- [Nmap NULL Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
