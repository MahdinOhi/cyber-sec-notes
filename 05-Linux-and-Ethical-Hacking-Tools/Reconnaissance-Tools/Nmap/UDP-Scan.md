---
title: UDP Scan with Nmap
aliases:
  - UDP Scan
  - Nmap UDP Scanning
tags:
  - nmap
  - udp
  - port-scanning
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# UDP Scan with Nmap

> [!info]+ Key idea
>
> A UDP scan sends a datagram to each port and classifies the result from any reply or ICMP error. Because UDP has no handshake, silence is ambiguous, and ports that produce no answer are reported as open|filtered.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. UDP scans are slow and generate ICMP errors on the target. Never scan systems outside a written scope.

## Introduction

The User Datagram Protocol is a connectionless transport. Unlike TCP, it has no handshake, no sequence numbers, and no built-in way to confirm that a service is listening. A client simply sends a datagram and hopes for a reply. This simplicity makes UDP fast for applications but difficult for scanners.

Nmap's UDP scan exploits the few signals that are available. If a service receives a datagram it may reply with a protocol-specific response. If no service is listening, the target's IP stack normally returns an ICMP port unreachable error. If a firewall drops the datagram, nothing comes back. The last case is ambiguous: it could be an open service that chose not to reply, or a filtered port. Nmap reports it as open|filtered.

UDP scanning is much slower than TCP scanning. RFC 1122 limits the rate at which hosts generate ICMP error messages, and Nmap respects that limit to avoid overwhelming the target. A full UDP scan of 65535 ports can take a very long time.

## UDP Background

A UDP datagram has a simple header with a source port, a destination port, a length, and a checksum. There are no flags. The absence of flags is why there is no equivalent of a SYN or FIN probe. Nmap can vary the payload, because some services respond only to a correctly formatted request.

ICMP plays a central role. When an IP datagram arrives for a UDP port with no listener, the receiving stack sends an ICMP destination unreachable message with type 3 and code 3, meaning port unreachable. That error is the primary evidence that a UDP port is closed.

## Exact Datagram Sent

The probe is a UDP datagram addressed to the port under test. For common ports Nmap uses protocol-specific payloads from its service probes; for other ports the datagram is usually empty.

| Header field | Value in the probe |
| --- | --- |
| Protocol | 17 (UDP) |
| Source port | Random or chosen with `-g` |
| Destination port | The port being tested |
| Length | Header plus payload |
| Checksum | Computed by Nmap |
| Payload | Empty or a service-specific probe |

Unlike TCP scans, there is no flags byte. The classification depends entirely on what comes back.

## Scan Flow

```mermaid
flowchart TD
    A["Nmap sends UDP datagram"] --> B{"Response?"}
    B -- "UDP reply from service" --> C["Port is open"]
    B -- "ICMP type 3 code 3" --> D["Port is closed"]
    B -- "ICMP type 3 other codes" --> E["Port is filtered"]
    B -- "no reply after retries" --> F["Port is open|filtered"]
```

The diagram shows why UDP scanning produces an ambiguous state that TCP scans rarely produce. Silence cannot be resolved without a protocol-aware probe.

## Expected Responses by Port State

| Port state | Target response | ICMP type and code | Nmap action | Reported reason |
| --- | --- | --- | --- | --- |
| Open | UDP reply from service | None | Record open | `udp-response` |
| Open | Service-specific error that proves a listener | None | Record open | `udp-response` |
| Closed | ICMP destination unreachable | Type 3 code 3 | Record closed | `port-unreach` |
| Filtered | ICMP destination unreachable | Type 3 codes 1, 2, 9, 10, 13 | Record filtered | `icmp-unreach` |
| Open|filtered | No response after retries | None | Record open|filtered | `no-response` |

Codes 1 and 2 indicate host and network unreachable. Codes 9, 10, and 13 indicate administratively prohibited network, host, and communication. These suggest filtering rather than a simple closed port.

> [!important]+ Open|filtered is not open
>
> A port labelled open|filtered has produced no evidence either way. It should be described as unresolved in a report. Additional probes or application-level checks are needed before treating it as a live service.

## Required Privileges

A UDP scan needs raw-packet privileges on Linux, normally root or `CAP_NET_RAW`. Without them, Nmap cannot send the crafted datagrams and control the timing of the scan.

```bash
# Verify capability and run a narrow UDP scan in the lab
capsh --print | grep -i cap_net_raw
sudo nmap -sU -T3 -p 53,111,161 192.168.56.10 \
  -oX ~/recon-lab/outputs/udp-basic.xml
```

The port list uses common UDP services to keep the scan short while learning. A full UDP scan of all ports is appropriate only on a lab host and may take a long time.

## Timing and Performance

UDP scanning is inherently slow. Closed ports produce ICMP errors, and the target limits how quickly it will send them. Nmap measures the response rate and adapts, but it still waits longer than for a TCP scan.

The `-T3` template is the starting point. `--max-retries` controls how many times an unanswered port is probed before it is labelled open|filtered. Reducing retries makes the scan faster but increases uncertainty. `--max-rate` bounds the packets per second and prevents the scanner from exceeding the target's error rate.

Service version detection can be combined with UDP scanning using `-sV`. This sends protocol-specific probes to ports reported open or open|filtered, which can resolve some ambiguous cases. It increases time and traffic but often turns an unresolved port into a named service.

## Firewall and IDS Interaction

Firewalls commonly drop UDP datagrams, which produces silence and therefore open|filtered results. Some firewalls generate ICMP administratively prohibited messages, which Nmap reports as filtered. A stateful device may allow UDP replies only for known flows, so an unsolicited probe may be dropped even when a service is listening.

Intrusion detection systems see a UDP scan as a sequence of datagrams to many ports. Because UDP scanning is slow, rate-based rules may miss it. Correlation over a longer window is more effective. Services that reply to malformed probes may also log the event.

## Practical Lab Commands

```bash
# Narrow UDP scan on the lab host
sudo nmap -sU -T3 -p 53,111,123,161 192.168.56.10 \
  -oX ~/recon-lab/outputs/udp-lab.xml

# UDP scan with version detection to resolve ambiguous ports
sudo nmap -sU -sV -T3 -p 53,111,161 192.168.56.10 \
  -oX ~/recon-lab/outputs/udp-version.xml

# Compare with a TCP scan of the same port numbers
nmap -sT -T3 -p 53,111,161 192.168.56.10
```

The comparison is instructive because a port can be open in UDP and closed in TCP, or the reverse. The two protocols are independent address spaces.

Expected result in a prepared lab depends on which services are configured. If no UDP services run, most ports should be closed or open|filtered. A result where every port is open is usually a configuration problem rather than real exposure.

## Python: Parsing UDP Scan XML

The script below reads UDP scan output and separates open ports from unresolved ones.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "udp-lab.xml"
root = ET.parse(path).getroot()

resolved, unresolved = [], []
for port in root.findall(".//port"):
    if port.get("protocol") != "udp":
        continue
    state_el = port.find("state")
    if state_el is None:
        continue
    record = (port.get("portid"), state_el.get("state"), state_el.get("reason"))
    if record[1] == "open|filtered":
        unresolved.append(record)
    else:
        resolved.append(record)

print("Resolved UDP ports:")
for record in resolved:
    print("  ", record)
print("Unresolved UDP ports:")
for record in unresolved:
    print("  ", record)
```

`ET.parse` loads the XML, and `.//port` selects all port elements. The protocol attribute filters out TCP results. Ports with state `open|filtered` are separated because they need further investigation. Expected output is two lists: one with definite states and one with unresolved ports.

## Detection and Remediation

A defender can detect UDP scanning through firewall logs and ICMP error rates. A host that suddenly generates many port unreachable messages is likely being scanned. Flow monitoring can show the pattern of inbound datagrams to many ports.

Mitigation includes filtering UDP ports that are not needed, rate-limiting ICMP errors where the platform supports it, and monitoring for unusual UDP traffic to high-numbered ports. Keeping only required UDP services exposed reduces both the scan surface and the noise.

## Limitations

UDP scanning cannot prove that a silent port is open. Some services do not reply to empty probes. Some firewalls drop all UDP traffic from untrusted sources. ICMP error generation can be disabled on a host, which turns closed ports into open|filtered ports. Version detection improves the result but cannot resolve every case.

## Common Errors

One error is interpreting open|filtered as open. Another is scanning all 65535 UDP ports without understanding how long it takes. A third is forgetting that TCP and UDP port states are independent and comparing them as if they were the same.

## Historical Context

Early UDP scanners simply sent empty datagrams and waited. Nmap improved this by adding protocol-specific probes and by respecting the ICMP error rate defined in RFC 1122. That decision trades speed for accuracy and politeness, and it remains the reason UDP scans are slow today.

## Advanced Considerations

For a large lab exercise, a two-stage approach works well. First run a UDP scan of common ports with version detection. Then run targeted probes against any open|filtered ports that matter. This avoids the cost of a full scan while still resolving the interesting cases.

NSE scripts can send protocol-specific requests to UDP services and examine the replies. Some scripts can confirm a service that a generic probe cannot. This is described in [[NSE]].

## Summary

A UDP scan sends a datagram, treats a UDP reply as open, ICMP type 3 code 3 as closed, other ICMP errors as filtered, and silence as open|filtered. It requires raw privileges, is slow, and often ends with ambiguous results that need a second probe.

## Verification With Packet Capture

A capture shows why UDP scanning is slow and why results are ambiguous.

```bash
# Capture UDP and ICMP traffic involving the lab host
sudo tcpdump -i any -nn -c 20 'host 192.168.56.10 and (udp or icmp)' \
  -w ~/recon-lab/evidence/udp.pcap

# Run the UDP scan while the capture is active
sudo nmap -sU -T3 -p 53,111 192.168.56.10
```

For a closed port the capture should show a UDP datagram from the scanner followed by an ICMP port unreachable message from the target. For an open port with a silent service, the capture should show the datagram with no reply. Seeing the absence of a reply in the capture makes the open|filtered classification concrete.

## Comparison With TCP Scans

TCP and UDP are independent transport protocols. A host can have a service on UDP port 53 and no listener on TCP port 53. A scan of one protocol says nothing about the other. Nmap requires an explicit `-sU` to scan UDP; a normal scan covers TCP only.

```bash
# TCP scan of the same port numbers
nmap -sT -T3 -p 53,111 192.168.56.10

# UDP scan of the same port numbers
sudo nmap -sU -T3 -p 53,111 192.168.56.10
```

Comparing the two results is a good lab exercise. It reinforces the idea that port states belong to a protocol and a number, not to the number alone.

## Security Analysis for Defenders

A defender can detect UDP scanning by watching for inbound datagrams to many ports from one source and for an unusual rate of outbound ICMP port unreachable messages. The second signal is particularly useful because a scanner normally generates many of them.

Mitigation includes filtering unused UDP ports, limiting ICMP error generation where supported, and alerting on sequences of datagrams to high-numbered ports. Because legitimate services also generate ICMP errors for malformed requests, tune alerts against a baseline.

## Additional Practical Examples

```bash
# UDP scan with a slower template for a fragile lab service
sudo nmap -sU -T2 -p 53,111,161 192.168.56.10

# UDP scan with a bounded packet rate
sudo nmap -sU --max-rate 100 -p 53,111,161 192.168.56.10
```

The slower template and the rate bound both reduce load. Use them when the lab host is small or when a service is known to be sensitive to traffic bursts.

## Extended Discussion: Interpreting ICMP Errors

ICMP is the main source of negative evidence in a UDP scan, and not every unreachable message means the same thing. Type 3 code 3 means the port is unreachable, which normally indicates that no service is listening. Codes 1 and 2 indicate that the host or network is unreachable, which usually points to a routing or filtering decision. Codes 9, 10, and 13 indicate that network, host, or communication is administratively prohibited, which is a strong sign of a firewall rule.

Nmap maps these codes to different conclusions. A port that produces code 3 is closed. A port that produces one of the administrative codes is filtered. A port that produces no error is open|filtered because the tester cannot tell whether a service replied silently or a filter dropped the datagram.

A defender can use the same information. A host that emits a steady stream of port unreachable messages is probably being scanned. A firewall that emits administrative replies is announcing its own presence. Both are observable signals, and both can be reduced by filtering traffic before it reaches the host.

## Extended Discussion: Planning a UDP Scan

Because UDP scanning is slow, plan the port set carefully. Start with the ports that matter for the exercise. A DNS resolver, a DHCP server, a simple network management agent, and an NTP service are common lab targets. Scanning those few ports with version detection gives useful information in a reasonable time.

If a full scan is required, run it on a lab host with plenty of time available and record the start and end times. Do not increase the rate blindly. The target's ICMP error rate is a real limit, and exceeding it produces misleading results. The `--max-rate` option provides a safe bound.

## Knowledge Check

- Why does a UDP scan produce an open|filtered state?
- Which ICMP type and code indicates a closed UDP port?
- Why are UDP scans slower than TCP scans?
- What does version detection add to a UDP scan?

## References

- [Nmap UDP Scan](https://nmap.org/book/man-port-scanning-techniques.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 768: User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768) — IETF, 1980. Accessed 2026-11-25.
- [RFC 1122: Requirements for Internet Hosts](https://www.rfc-editor.org/rfc/rfc1122) — IETF, 1989. Accessed 2026-11-25.
- [RFC 792: Internet Control Message Protocol](https://www.rfc-editor.org/rfc/rfc792) — IETF, 1981. Accessed 2026-11-25.
- [Nmap Timing and Performance](https://nmap.org/book/man-performance.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
