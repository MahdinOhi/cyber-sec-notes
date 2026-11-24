---
title: TCP Window Scan
aliases:
  - Window Scan
  - Nmap Window Scan
tags:
  - nmap
  - tcp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Window Scan

> [!info]+ Key idea
>
> A window scan sends the same ACK probe as an ACK scan but reads the TCP window size in the returned RST. On a few stacks that field differs between open and closed ports, which allows limited port classification.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. A window scan sends unusual packets and requires raw privileges. Never scan systems outside a written scope.

## Introduction

The window scan is a variation on the ACK scan. It sends a TCP packet with only the ACK flag set and examines the RST that comes back. The additional information is the window size field in the TCP header of that RST.

On some operating systems, the window size in a RST for an open port differs from the window size in a RST for a closed port. A value that is nonzero may indicate an open port, while a zero value may indicate a closed port. Nmap uses this difference to classify ports on stacks where the behaviour holds.

The technique is highly stack-dependent. Many modern systems return zero for both cases, which makes the scan produce no useful distinction. It is best understood as a specialised probe for learning how an implementation behaves rather than a general-purpose scanning method.

## TCP Background

The TCP window field advertises how much data a receiver is willing to accept. It is part of normal flow control. When a stack generates a RST, it fills in the window field according to its own implementation. There is no standard requirement that the value differ by port state, but some historical implementations did exactly that.

Because the value is implementation-specific, it can act as a weak fingerprint. The window scan exploits that fingerprint to extract extra information from an ACK probe.

## Exact Flags Sent

| Header field | Value in the probe |
| --- | --- |
| Flags set | ACK |
| Flags clear | SYN, FIN, RST, PSH, URG |
| Flags byte | `0x10` |
| Acknowledgment number | Set by Nmap |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| Field examined in reply | TCP window size in RST |

The probe is identical to the ACK scan. The difference lies entirely in how the response is interpreted.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends ACK 0x10"] --> B{"Response?"}
    B -- "no reply" --> C["Port is filtered"]
    B -- "ICMP unreachable" --> C
    B -- "RST with nonzero window" --> D["Port may be open on some stacks"]
    B -- "RST with zero window" --> E["Port may be closed on some stacks"]
```

The diagram uses cautious wording because the interpretation is conditional on stack behaviour. Nmap reports open or closed only when the observed pattern matches a known implementation characteristic.

## Expected Responses by Port State

| Port state | Target response | Flags byte | Window field in RST | Nmap classification |
| --- | --- | --- | --- | --- |
| Open | RST | `0x04` | Nonzero on some stacks | open |
| Closed | RST | `0x04` | Zero on some stacks | closed |
| Open or closed | RST | `0x04` | Same value for both | unfiltered or ambiguous |
| Filtered | ICMP destination unreachable | Type 3 | Not applicable | filtered |
| Filtered | No response after retries | None | None | filtered |

The third row is what happens on many modern systems. When the window value carries no distinguishing information, the scan degenerates to an ACK scan.

## Required Privileges

A window scan needs raw-packet privileges because it uses the same crafted ACK probe as the ACK scan.

```bash
sudo nmap -sW -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/window-basic.xml
```

Running without elevation produces a privilege error. No fallback to a connect scan occurs.

## Timing and Performance

Timing is the same as for the ACK scan. One probe is sent per port, RST responses arrive quickly, and silence requires retries. The `-T3` template is the default. A slower template helps when a RST is delayed on the path.

Because the scan depends on reading a field in the response, losing packets matters more than usual. A late RST may be ignored, causing a port to be classified as filtered rather than open or closed. Use conservative timing when the result matters.

## Firewall Interaction

Firewalls affect the window scan exactly as they affect the ACK scan. A dropped probe produces silence and a filtered result. A stateful device that generates RST may produce a window value belonging to the firewall rather than the target, which makes the classification meaningless.

Because so many factors can change the window value, the scan is easily misled. In a lab with a simple direct connection, it can be used to demonstrate the concept. Across a firewall or load balancer, its results should not be trusted without corroboration.

## Practical Lab Commands

```bash
# Window scan of an explicit lab port set
sudo nmap -sW -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/window-lab.xml

# ACK scan of the same ports to compare behaviour
sudo nmap -sA -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/window-compare-ack.xml
```

If the window scan reports open and closed ports while the ACK scan reports only unfiltered, the target stack has the distinguishing behaviour. If both scans report the same states, the window field carried no extra information.

## Python: Parsing Window Scan XML

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "window-lab.xml"
root = ET.parse(path).getroot()

for port in root.findall(".//port"):
    state_el = port.find("state")
    if state_el is None:
        continue
    print(
        port.get("portid"),
        state_el.get("state"),
        state_el.get("reason", "not recorded"),
    )
```

`ET.parse` loads the XML file, and the state child supplies the classification. Expected output is a list of ports with states such as open, closed, unfiltered, or filtered. The scan type recorded in the `scaninfo` element should be checked to confirm the technique ran.

## Detection and Remediation

The window scan sends the same ACK signature as an ACK scan, so detection is identical. A rule matching standalone ACK packets reveals it, and a stateful firewall can log the invalid connection reference.

Mitigation includes filtering unused ports and alerting on standalone ACK probes. Because the scan reads a response field, a defender can also normalise RST generation at the perimeter so that no implementation-specific window value leaks.

## Limitations

The scan works only on stacks with the required window behaviour. It cannot be relied on across firewalls or load balancers. It requires raw privileges. It is easily confused with an ACK scan, and its results should always be corroborated with a SYN or connect scan.

## Common Errors

One error is treating a nonzero window as proof of an open port on every system. Another is using the scan across a firewall and attributing the firewall's window value to the target. A third is neglecting to compare with an ACK scan.

## Historical Context

The window scan was developed when certain operating systems did distinguish open and closed ports in the window field of RST responses. As implementations changed, the technique became less reliable. It remains documented because it illustrates how small implementation details can become reconnaissance signals.

## Advanced Considerations

The window scan is closely related to OS detection. Both techniques extract information from implementation-specific responses. Nmap's OS detection uses a much broader set of probes and statistical matching, described in [[OS-Detection]].

## Extended Discussion: A Narrow but Useful Lesson

Even if the window scan produces no useful classification on your lab host, the exercise is valuable. It teaches that a response field can carry information beyond its intended purpose and that scan techniques are built on assumptions about implementations. Whenever an assumption fails, the failure itself is evidence about the target.

## Summary

A window scan sends flags `0x10` and reads the window field of the RST. It can classify ports only on stacks where that field differs by port state. It needs raw privileges and should be corroborated with other scans.

## Historical Context

The window scan was developed during a period when researchers were systematically exploring how TCP implementations differed. Some stacks of that era set the window field in a RST to a value that depended on whether the destination port was open. Nmap turned that difference into a classification technique. As implementations changed, the behaviour became rare, and the scan became a specialised tool rather than a general one.

Its history is still worth studying because it shows how a small, unintended detail in a protocol response can become a reconnaissance signal. The same principle underlies version detection and OS fingerprinting, both of which rely on implementation-specific behaviour.

## Verification With Packet Capture

A capture confirms the probe and lets you inspect the window field of the response.

```bash
# Capture ACK probes involving the lab host during a window scan
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/window.pcap

# Run the window scan while the capture is active
sudo nmap -sW -T3 -p 22,80 192.168.56.10
```

In a packet analyser, open the captured RST packets and inspect the TCP window field. If the value differs between ports in a way that matches the open and closed set, the stack has the behaviour the scan expects. If all values are identical, the scan cannot distinguish the ports and will report them as unfiltered.

## Detailed Field Analysis

The TCP window field is a sixteen-bit value that advertises the receiver's available buffer space. During normal data transfer it changes as the receiver consumes data. When a stack generates a RST for an invalid segment, it must fill the field with some value. The protocol does not prescribe what that value should be.

Some implementations set it to zero for a closed port and to a nonzero value for an open port. Others set it to zero in both cases. A few set it to a fixed value that carries no state information at all. Nmap maintains knowledge of these patterns and classifies ports only when the observed value matches a known distinction.

Because the value is generated by the stack that sends the RST, a firewall that generates RST on behalf of the target will supply its own value. The scan then describes the firewall rather than the target. This is why the technique is unreliable across filtering devices.

## Extended Practical Comparison

```bash
# Window scan and ACK scan on the same small port set
sudo nmap -sW -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/window-compare.xml
sudo nmap -sA -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/ack-compare.xml
```

The window scan should produce at least as much detail as the ACK scan when the stack supports it. If it produces less, or only unfiltered results, note that in the report. A negative result from this technique is not evidence that the ports are closed.

## Extended Discussion: When a Detail Becomes a Signature

The window scan teaches an important lesson about reconnaissance. Protocol fields exist for a purpose, but implementations fill them in with habits that are not specified by standards. Those habits are stable enough to be recognised and distinctive enough to be useful. A tester who studies raw responses, rather than only the final report, will notice such details.

The same reasoning applies to initial sequence numbers, IP identification fields, TCP options, and ICMP error contents. All of these are used by Nmap's OS detection, which is described in [[OS-Detection]]. The window scan is a small, focused example of the same idea.

## Limitations in Practice

The scan's usefulness depends on a detail that most modern stacks no longer provide. In a lab with a Linux target, it is common for the window scan to report all reachable ports as unfiltered, exactly like an ACK scan. That outcome is not a failed exercise; it is evidence that the target does not expose the distinguishing behaviour.

A tester should therefore treat the window scan as an experiment. If it adds detail beyond the ACK scan, use that carefully and corroborate with a SYN scan. If it does not, record the negative result and move on. Continuing to repeat a scan that produces no new information wastes time and adds traffic.

## Summary of Interpretation

The window scan is an ACK scan with one extra observation. When the RST window value differs by port state, Nmap can report open or closed. When it does not, the result falls back to unfiltered or filtered. Treat a positive result as stack-specific evidence and confirm it with a SYN scan.

## Additional Field Considerations

The window value is only one of several fields in a RST that can carry implementation-specific information. The time-to-live value, the IP identification field, and the presence of TCP options may also differ. Nmap's OS detection uses all of these together, which is why it is more reliable than a single-field technique.

In the lab, saving a packet capture alongside the XML output makes it possible to inspect these fields directly. A comparison between the captured RST values and the reported port states shows exactly how the scan reached its conclusion. This habit turns an opaque result into a traceable one.

## Final Note on Use

Treat the window scan as an experiment about stack behaviour. If it adds useful detail, record it with the ACK baseline. If it does not, note the negative result and rely on a SYN scan for the port inventory.

## Additional Discussion

The window scan is a reminder that protocol fields are written by implementations, not only by standards. A field intended for flow control can become an identifying detail when a stack fills it in a characteristic way. That idea is developed much further in OS detection.

A final practical note is to keep the ACK baseline whenever a window scan is run. Without it, a result of unfiltered cannot be interpreted as a lack of distinguishing behaviour.

## Knowledge Check

- Which flags byte does a window scan send?
- Which response field does it examine?
- Why is the scan unreliable on many modern systems?
- Which scan uses the same probe but does not read the window field?

## References

- [Nmap Window Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap ACK Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
