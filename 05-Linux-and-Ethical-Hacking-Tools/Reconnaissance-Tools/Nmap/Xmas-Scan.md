---
title: TCP Xmas Scan
aliases:
  - Xmas Scan
  - Nmap Xmas Scan
tags:
  - nmap
  - tcp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TCP Xmas Scan

> [!info]+ Key idea
>
> An Xmas scan sends a TCP packet with FIN, URG, and PSH set. The flags light up like a Christmas tree, and a compliant stack replies RST for closed ports while ignoring the probe for open ports.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. An Xmas scan uses an unusual flag combination and requires raw privileges. Never scan systems outside a written scope.

## Introduction

The Xmas scan is named for its flags byte. FIN, URG, and PSH are all set, so the header's flag field has several bits lit at once. Like the FIN and NULL scans, it sends a segment that no legitimate application would use as the first packet of a connection. The target's reaction reveals how its TCP stack handles invalid input.

The expected behaviour comes from RFC 793. A segment arriving for a closed port should produce RST. A segment arriving for an open port with no matching connection should be ignored. Nmap turns that pair of behaviours into a classification: RST means closed, silence means open|filtered, and an ICMP unreachable message means filtered.

The technique has the same limitations as the other flag-based scans. Many stacks send RST to all invalid probes, which makes every port appear closed. Firewalls drop unusual packets, which produces silence. The scan is most useful as part of a comparison set.

## TCP Background

The three flags in the probe have distinct meanings in normal use. FIN indicates the sender has finished sending. URG marks urgent data and makes the urgent pointer meaningful. PSH asks the receiver to pass data to the application immediately. Combining all three in a packet with no established connection is meaningless in normal protocol terms.

That meaningless combination is useful because it forces the target to fall back to its general rule for invalid segments. A strict implementation follows the standard. A defensive implementation may reject everything. Either behaviour is informative.

## Exact Flags Sent

| Header field | Value in the probe |
| --- | --- |
| Flags set | FIN, URG, PSH |
| Flags clear | SYN, RST, ACK |
| Flags byte | `0x29` |
| Urgent pointer | Typically zero |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| IP protocol | 6 (TCP) |

The value `0x29` is the sum of FIN `0x01`, URG `0x20`, and PSH `0x08`. A packet capture should show this value in the flags field.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends flags 0x29"] --> B{"Response?"}
    B -- "no reply on compliant stack" --> C["Port is open or filtered"]
    B -- "RST 0x04" --> D["Port is closed"]
    B -- "ICMP unreachable" --> E["Port is filtered"]
```

The flow is identical to FIN and NULL scans. Only the flags byte differs. Learning one technique therefore gives the pattern for all three.

## Expected Responses by Port State

| Port state | Target response | Flags or ICMP | Nmap classification | Reported reason |
| --- | --- | --- | --- | --- |
| Open | No response | None | open|filtered | `no-response` |
| Closed | RST | `0x04` | closed | `reset` |
| Filtered | ICMP destination unreachable | Type 3 codes 1, 2, 9, 10, 13 | filtered | `icmp-unreach` |
| Filtered | No response | None | open|filtered | `no-response` |
| Non-compliant stack | RST for every port | `0x04` | closed for all ports | `reset` |

As with the other scans in this family, a positive open result is impossible. The best outcome is a distinction between closed and unresolved.

## Required Privileges

An Xmas scan needs raw-packet privileges because the socket interface will not send this combination as an initial packet.

```bash
sudo nmap -sX -T3 -p 22,80,443 192.168.56.10 \
  -oX ~/recon-lab/outputs/xmas-basic.xml
```

If the command is run without elevation, Nmap reports that raw packets cannot be sent. The scan does not run in a degraded form.

## Timing and Performance

The timing model matches the FIN and NULL scans. One probe per port, immediate RST for closed ports, and a wait for silence to classify open|filtered. A slower template increases the wait and reduces false unresolved results on a slow path. A faster template increases the risk of classifying a port before a delayed RST arrives.

`--max-retries` controls how many probes are sent before Nmap gives up. `--scan-delay` inserts a fixed pause between probes, which reduces the rate for a fragile lab service.

## Firewall and IDS Interaction

An Xmas packet is highly distinctive. Stateless firewalls often drop it, producing silence. Stateful devices may reply with RST because the packet does not belong to a known connection. Intrusion detection systems can match the exact flags byte `0x29` with very few false positives.

Because the combination is so unusual, an Xmas scan is easy to detect. It should be used in the lab to study behaviour, not as a general-purpose scanning technique on a production engagement.

> [!important]+ Distinctive signature
>
> A rule matching packets where FIN, URG, and PSH are all set and SYN and ACK are clear will catch an Xmas scan reliably. This is one of the clearest detection signatures in TCP scanning.

## Practical Lab Commands

```bash
# Xmas scan of a limited port set
sudo nmap -sX -T3 -p 1-1024 192.168.56.10 \
  -oX ~/recon-lab/outputs/xmas-lab.xml

# Compare Xmas, FIN, and NULL on the same ports
sudo nmap -sX -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/xmas-only.xml
sudo nmap -sF -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/fin-only.xml
sudo nmap -sN -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/null-only.xml
```

Running all three produces a small behavioural profile of the target. Agreement across them supports the classification. Disagreement suggests filtering or an implementation detail worth investigating.

## Python: Parsing Xmas Scan XML

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "xmas-lab.xml"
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

`ET.parse` loads the XML, `.//port` selects each port, and the state child supplies the classification and reason. Expected output is a list of ports with states of closed or open|filtered. The absence of any port marked simply open is expected for this technique.

## Detection and Remediation

The Xmas flag combination is one of the easiest scan signatures to detect. A single rule matching flags `0x29` with SYN and ACK clear is effective, and a sequence of such packets is conclusive. Firewall logs add another source of evidence.

Mitigation includes filtering unused ports, alerting on invalid flag combinations, and correlating observations over time. Because the scan is noisy, a defender should see it clearly if network telemetry is available.

## Limitations

The scan cannot confirm an open port. It depends on a specific interpretation of RFC 793. It requires raw privileges. It is defeated by stacks that answer RST to all invalid probes and by firewalls that drop the packets.

## Common Errors

One error is treating open|filtered as open. Another is expecting the same results on every operating system. A third is forgetting to verify the flags byte in a packet capture before drawing conclusions about how the scan behaved.

## Historical Context

The Xmas scan was named for the visual appearance of the flags field when viewed in a packet analyser with several bits highlighted. It was part of a family of probes developed to test how strictly different implementations followed TCP rules. Those probes eventually informed OS fingerprinting, as described in [[OS-Detection]].

## Advanced Considerations

A useful lab exercise is to run the Xmas scan against two different systems on the lab network and compare results. A classic UNIX-style stack and a Windows-style stack respond differently, which shows why a scan technique cannot be treated as universally reliable. Record both results with the operating system as part of the evidence.

## Extended Discussion: Evidence Quality

An open|filtered result is an honest statement of uncertainty. It should not be converted into a positive finding in a report. The correct next step is another probe type, such as a SYN scan or a connect scan, that can produce a definite response. Understanding when to stop and change technique is a mark of careful reconnaissance rather than a limitation.

## Summary

An Xmas scan sends flags `0x29`, meaning FIN, URG, and PSH. RST means closed, silence means open|filtered, and ICMP unreachable means filtered. It needs raw privileges and is highly detectable.

## Historical Context

The Xmas scan was named by the Nmap project because the flags field looks brightly lit when viewed in a packet analyser. It belongs to the same family as the FIN and NULL scans and was developed to explore how strictly different TCP stacks followed RFC 793. In the late 1990s and early 2000s, these probes were effective against many systems and were a standard part of a tester's toolkit.

Modern networks are different. Firewalls drop unusual packets, and many stacks reject all invalid segments. The technique is still instructive because it makes the relationship between protocol rules and scan results concrete. It is also a useful detection exercise, since the signature is unusually clean.

## Verification With Packet Capture

A capture confirms the flags byte and the target's response.

```bash
# Capture TCP traffic involving the lab host during an Xmas scan
sudo tcpdump -i any -nn -c 12 'tcp and host 192.168.56.10' \
  -w ~/recon-lab/evidence/xmas.pcap

# Run the scan while the capture is active
sudo nmap -sX -T3 -p 22,80 192.168.56.10
```

An open port on a Linux target should show a packet with flags `0x29` and no reply. A closed port should show the probe followed by RST. If every port produces RST, the target is not following the RFC behaviour the scan assumes.

## Comparison With FIN and NULL

All three scans share the same response logic. NULL sends `0x00`, FIN sends `0x01`, and Xmas sends `0x29`. A lab exercise that runs all three against the same host and compares the XML output is one of the clearest ways to learn flag-based scanning.

```bash
# Three probes against the same lab ports
sudo nmap -sN -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/null-set.xml
sudo nmap -sF -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/fin-set.xml
sudo nmap -sX -T3 -p 1-200 192.168.56.10 -oX ~/recon-lab/outputs/xmas-set.xml
```

Agreement across the three results increases confidence. Disagreement usually means a filtering device is treating one flag combination differently. Record the disagreement as evidence about the network path.

## Security Analysis for Defenders

The Xmas signature is one of the easiest to write. A rule matching packets where FIN, URG, and PSH are set while SYN and ACK are clear will produce very few false positives. A sequence of such packets is conclusive evidence of scanning.

Remediation follows the usual pattern. Filter unused ports, alert on invalid flag combinations, and correlate over longer windows. Because the probe is so distinctive, a defender with basic network telemetry should detect it reliably.

## Extended Discussion: What the Scan Cannot Tell You

Even when it works perfectly, an Xmas scan answers only a narrow question. It can tell you that a port produced RST or silence. It cannot tell you which service is listening, which version is running, or whether the port will still be open tomorrow. Those questions require other scan types and other tools.

This limitation is not a defect. Every technique answers a specific question, and professional reconnaissance consists of choosing the right technique for each question and recording the limits of the answer. A scan that produces open|filtered has given a correct and useful answer: it has told you that more work is needed.

## Detailed Protocol Analysis

A TCP receiver processes an incoming segment by validating its header and then determining which connection state it belongs to. The Xmas probe presents three flags at once, none of which form a valid opening sequence. There is no SYN to start a connection, no ACK to acknowledge data, and no established state to which FIN could apply. The URG flag points to urgent data that is not present, and the urgent pointer is typically zero.

Because the segment does not match a normal transition, the receiver falls back to its general rule for invalid input. A strict implementation consults the port state: RST for a closed port, silence for an open port with no matching connection. A defensive implementation may send RST regardless. A firewall may drop the packet before it reaches the host or generate RST itself.

Each of these paths produces a different observable result, and the tester infers the path from the response. That is why the scan is as much a study of the network as it is a port check. The flags byte `0x29` is a deliberately artificial input designed to make the target reveal its rules.

## Interpreting Mixed Results

In a lab with several systems, an Xmas scan may produce closed results on one host and open|filtered on another. Do not assume one is correct and the other is wrong. They may simply be different implementations. Record the host, its operating system where known, and the results from all three flag-based scans. The pattern across hosts is more informative than any single result.

## Final Considerations

An Xmas scan is best treated as a diagnostic probe rather than a primary inventory method. It answers a narrow question about stack behaviour and filtering. For a reliable port inventory, use a SYN scan or a connect scan and confirm important results with a second technique.

## Final Verification Note

Record the command, timing template, and XML output together. A reader should be able to see that the technique was an Xmas scan and understand why the reported states were limited to closed and open|filtered.

The flag combination is also a reminder that scan names describe packets, not outcomes. Knowing the packet tells you what to expect and what the result can and cannot mean.

## Knowledge Check

- Which three flags are set in an Xmas scan and what is the flags byte?
- What does a RST response mean?
- Why can the scan never produce a definite open result?
- Why is an Xmas scan easy to detect?

## References

- [Nmap Xmas Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
