---
title: TCP FIN Scan
aliases:
  - FIN Scan
  - Nmap FIN Scan
tags:
  - nmap
  - tcp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP FIN Scan

> [!info]+ Key idea
>
> A FIN scan sends a TCP packet with only the FIN flag set. On a stack that follows RFC 793, an open port ignores it while a closed port replies with RST, which lets Nmap classify ports without a handshake.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. A FIN scan sends unusual packets and requires raw privileges. Never use it outside a written scope.

## Introduction

The FIN scan is one of several techniques that exploit subtle differences in TCP stack behaviour. It sends a packet whose only control flag is FIN, normally used to signal that a sender has finished transmitting data. Sending FIN as the first packet of a connection is unusual, and RFC 793 specifies how a compliant host should react.

According to the standard, a segment arriving for a closed port should produce RST. A segment arriving for an open port in a state that does not expect FIN should be ignored. That difference gives Nmap a classification signal without completing a connection.

The technique is unreliable against stacks that do not follow the specification. Windows systems historically send RST for FIN probes regardless of port state, which makes every port appear closed. The scan is therefore useful both as a discovery method and as a way to study stack behaviour.

## TCP Background

The FIN flag means the sender has no more data to send. In a normal connection it appears near the end of a session. A host receiving FIN for a connection that does not exist has no matching state entry. RFC 793 requires it to respond with RST if the port is closed, and to ignore the packet if the port is open and no connection exists.

This rule was written for a particular interpretation of TCP state. Modern stacks sometimes differ, which is why the technique produces different results on different operating systems.

## Exact Flags Sent

The probe is a TCP packet with a single flag set.

| Header field | Value in the probe |
| --- | --- |
| Flags set | FIN |
| Flags clear | SYN, RST, PSH, ACK, URG |
| Flags byte | `0x01` |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| Acknowledgment number | Zero, because ACK is not set |
| IP protocol | 6 (TCP) |

The flags byte value `0x01` is the defining feature. A capture of the probe should show exactly this value.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends FIN 0x01"] --> B{"Response?"}
    B -- "no reply on compliant stack" --> C["Port is open or filtered"]
    B -- "RST 0x04" --> D["Port is closed"]
    B -- "ICMP unreachable" --> E["Port is filtered"]
```

The diagram shows the key ambiguity. An open port and a filtered port both produce silence, so Nmap reports open|filtered when no reply arrives. Only a RST gives a definite answer, and it means closed.

## Expected Responses by Port State

| Port state | Target response | Flags or ICMP | Nmap classification | Reported reason |
| --- | --- | --- | --- | --- |
| Open | No response | None | open|filtered | `no-response` |
| Closed | RST | `0x04` | closed | `reset` |
| Filtered | ICMP destination unreachable | Type 3 codes 1, 2, 9, 10, 13 | filtered | `icmp-unreach` |
| Filtered | No response | None | open|filtered | `no-response` |
| Non-compliant stack | RST for every port | `0x04` | closed, including open ports | `reset` |

The last row is the most important limitation. A stack that answers RST to all FIN probes makes the scan useless for distinguishing open from closed ports.

## Required Privileges

A FIN scan needs raw-packet privileges because the operating system's socket interface will not send a bare FIN as the first packet. On Linux, run as root or with `CAP_NET_RAW`.

```bash
sudo nmap -sF -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/fin-basic.xml
```

If privileges are absent, Nmap reports an error. It does not substitute a different scan silently.

## Timing and Performance

FIN scanning is fast because it sends one probe per port and does not wait for a handshake. Silence is the common case for open ports, so Nmap must wait for timeouts and retries before classifying them. This makes ports that are open or filtered slower than ports that are closed.

The `-T3` template is the default. A slower template increases the wait before declaring no response, which reduces false open|filtered results on a slow link. A faster template increases the chance that a delayed RST arrives after Nmap has given up, causing an open port to be misclassified. `--max-retries` controls how many probes are sent before giving up.

## Firewall and IDS Interaction

Many firewalls drop FIN packets because they are unusual and not part of normal traffic. That produces silence and therefore open|filtered results. A stateful firewall may treat a bare FIN as invalid and reply with RST, which makes ports appear closed. Some intrusion detection systems alert specifically on FIN scans because normal applications do not send them.

Compared with a SYN scan, a FIN scan may pass through simple stateless rules that allow only non-SYN traffic. It is therefore useful for mapping how a firewall treats different flag combinations. It is not a way to become invisible.

> [!important]+ Signature visibility
>
> A FIN-only packet is distinctive. Network monitoring can detect it with a simple rule matching packets where FIN is set and SYN and ACK are clear.

## Practical Lab Commands

```bash
# FIN scan of an explicit lab port set
sudo nmap -sF -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/fin-lab.xml

# Compare FIN with SYN on the same ports
sudo nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/fin-compare-syn.xml
```

The comparison is useful. On a Linux target, both scans often agree on open ports. On a target whose stack answers RST to FIN, the FIN scan will report everything closed while the SYN scan reports open ports correctly.

Expected result in a prepared Linux lab is open|filtered for listening ports and closed for the rest. Any other pattern should be investigated rather than assumed.

## Python: Parsing FIN Scan XML

The script below reads FIN scan output and groups ports by state.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "fin-lab.xml"
root = ET.parse(path).getroot()

groups = {}
for port in root.findall(".//port"):
    state_el = port.find("state")
    if state_el is None:
        continue
    state = state_el.get("state", "unknown")
    groups.setdefault(state, []).append(
        (port.get("portid"), state_el.get("reason", "not recorded"))
    )

for state in sorted(groups):
    print(f"{state}: {len(groups[state])} ports")
    for number, reason in groups[state][:10]:
        print(f"  {number} {reason}")
```

`ET.parse` loads the XML, and each port's state child supplies the classification and reason. The script groups ports by state and prints the first ten entries of each group to keep the output readable. Expected output is groups for closed and open|filtered ports, matching the packet-level rules.

## Detection and Remediation

Defenders can detect FIN scans with a rule that matches TCP packets where FIN is set and SYN and ACK are clear. A sequence of such packets to many ports is a strong indicator. Firewall logs often record the drops.

Mitigation includes filtering unused ports, alerting on unusual flag combinations, and correlating over time to catch slow scans. Because a FIN scan is often used to probe how a firewall behaves, monitoring both allowed and dropped traffic is useful.

## Limitations

The technique depends on RFC 793 behaviour that many stacks do not follow. It cannot distinguish open from filtered ports. It requires raw privileges. It is conspicuous to modern detection systems. It can be defeated by a firewall that answers RST to all probes.

## Common Errors

One error is treating open|filtered as open. Another is applying results from a Linux target to a Windows target without retesting. A third is using a fast timing template on a slow link and misreading late RST responses.

## Historical Context

FIN scanning was developed as part of a broader exploration of how TCP stacks handle invalid flag combinations. FIN, NULL, Xmas, and Maimon scans were all documented as ways to probe stack compliance. Their value today is as much educational as practical, because they reveal how implementations differ from the standard.

## Advanced Considerations

Combining FIN, NULL, and Xmas results can help identify an operating system. A stack that ignores all three on open ports and sends RST on closed ports behaves like a classic UNIX implementation. A stack that sends RST for everything behaves like a Windows implementation. Nmap's OS detection uses a more formal version of this idea, described in [[OS-Detection]].

## Summary

A FIN scan sends flags `0x01`. A RST means closed, silence means open|filtered, and an ICMP unreachable means filtered. It needs raw privileges, is fast, and is unreliable against stacks that answer RST to all FIN probes.

## Verification With Packet Capture

A capture confirms the exact flags byte and the response pattern.

```bash
# Capture FIN probe traffic on the lab network
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/fin.pcap

# Run the FIN scan while the capture is active
sudo nmap -sF -T3 -p 22,80 192.168.56.10
```

In the saved capture, an open port on a Linux target should show a packet with flags `0x01` from the scanner and no reply. A closed port should show the same probe followed by a RST with flags `0x04` from the target. If every port produces RST, the target stack is not following the RFC behaviour that the scan expects.

## Comparison With NULL and Xmas Scans

FIN, NULL, and Xmas scans share the same response logic but differ in the flags they send. A NULL scan sends no flags at all, with a flags byte of `0x00`. An Xmas scan sends FIN, URG, and PSH, with a flags byte of `0x29`. All three expect silence from an open port and RST from a closed port on a compliant stack.

Running all three against the same lab host is a useful experiment. When they agree, confidence is high. When they disagree, a firewall is probably treating one flag combination differently. The differences are more informative than any single result.

## Security Analysis for Defenders

A rule that matches packets with FIN set and SYN and ACK clear will detect a FIN scan with very few false positives, because normal applications do not open connections this way. A sequence of such packets to many ports is even clearer. Firewall logs record dropped probes, and network flow data shows the pattern even when packets are not stored.

Remediation is straightforward. Filter ports that do not need to be exposed, alert on unusual flag combinations, and correlate alerts over a longer window to catch slower scans. A host that sends RST to all FIN probes is less informative to an attacker, but that behaviour should be a deliberate configuration choice rather than an accident.

## Additional Practical Examples

```bash
# FIN scan with explicit source port in the lab
sudo nmap -sF -g 53 -T3 -p 80,443 192.168.56.10

# FIN scan with verbose output to see timing decisions
sudo nmap -v -sF -T3 -p 80 192.168.56.10
```

The source port option changes what a stateless firewall sees. It does not make the scan invisible and may produce misleading results when state matters. Verbose output is useful for understanding why certain ports take longer to classify.

## Extended Discussion: Why Invalid Probes Work

The FIN scan is an example of a broader technique called protocol mapping. Instead of asking whether a service is present, the tester asks how the target reacts to something that should not happen. A compliant stack follows the rule book; a non-compliant stack reveals its identity by breaking it. That is why these scans are useful for both port classification and operating-system inference.

It is important to understand what the rule book actually says. RFC 793 describes how TCP handles segments in each connection state. For a segment arriving at a port with no matching connection, the rule is to send RST, with an exception for RST segments themselves to avoid loops. For a FIN arriving at a listening port with no connection, the expected behaviour is to ignore it. Nmap turns that pair of behaviours into a classifier.

Real implementations have reasons to deviate. A stack may send RST for all invalid segments as a defensive measure. A firewall may generate RST on behalf of the target. A load balancer may terminate the probe before it reaches the host. Each deviation changes the scan result, and each is evidence about the path rather than a failure of the technique.

This is why a FIN scan should rarely be used alone. A SYN scan gives a baseline classification using a normal connection attempt. A FIN scan then tests whether the target treats unusual segments differently. Agreement supports the baseline; disagreement points to filtering, a non-compliant stack, or an intermediary. Recording both results is more valuable than choosing one.

## Extended Discussion: Evidence and Reporting

When reporting a FIN scan, state the technique and the observed reason for each port. A closed port with reason `reset` is direct evidence. An open|filtered port with reason `no-response` is not evidence of a service. A reader who understands this distinction will not mistake an unresolved result for a confirmed finding.

The command line, the Nmap version, and the timing template should be recorded alongside the XML output. A different version may change retry behaviour, which changes how quickly a port is declared silent. Keeping that metadata makes the evidence reproducible.

## Final Note on Confidence

A FIN scan result is only as strong as the stack behaviour it assumes. Record the target operating system when it is known, and repeat the scan with another flag-based technique before treating a surprising result as fact. The goal is a defensible conclusion, not a clever packet.

Every scan in this family should be interpreted together with a normal SYN or connect scan. The baseline gives the definite answers; the unusual probes reveal how the target and any filtering devices behave. This pairing is the most reliable way to use them.

## Knowledge Check

- What flags byte does a FIN scan send?
- What does a RST response mean in a FIN scan?
- Why is silence reported as open|filtered?
- Which operating systems historically made FIN scans ineffective?

## References

- [Nmap FIN Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
