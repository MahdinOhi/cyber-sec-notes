---
title: OS Detection with Nmap
aliases:
  - OS Detection Nmap
  - Nmap Operating System Fingerprinting
tags:
  - nmap
  - os-detection
  - fingerprinting
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# OS Detection with Nmap

> [!info]+ Key idea
>
> Nmap OS detection infers an operating system from the way a target's TCP/IP stack answers a series of unusual probes. The result is a set of ranked guesses backed by a fingerprint match, not a direct query of the host.

> [!warning]+ Authorized use only
>
> All examples target `192.168.56.10` inside the private lab range. OS detection sends distinctive packets and requires raw privileges. Never scan systems outside a written scope.

## Introduction

Operating systems implement TCP/IP in slightly different ways. Those differences are rarely visible in normal traffic, but they appear when a host is asked to respond to unusual packets. Nmap exploits this by sending a set of probes and comparing the target's behaviour against a database of known fingerprints.

The technique is called TCP/IP stack fingerprinting. It can identify a device type, vendor, operating-system family, and sometimes a release version. It is not perfect: a firewall can alter the responses, and a patched system may resemble a different one. Nmap therefore reports a list of matches with accuracy estimates.

This note explains the probes, the fingerprint components, the requirements, and how to read the results. OS detection is enabled with `-O`.

## Requirements

OS detection has two firm requirements. At least one open port and one closed port must be found, because several probes are sent to each. Raw-packet privileges are required because the probe packets are constructed directly.

```bash
# Verify privilege and run OS detection on a lab host with known ports
sudo nmap -O -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/os-basic.xml
```

If no open port exists, Nmap reports that OS detection could not be performed. If privileges are missing, it reports an error. Both outcomes are explicit rather than silent.

## Fingerprint Components

A fingerprint is a collection of observable behaviours. Nmap records many fields and combines them into a compact string for matching.

| Component | What it measures | Why it distinguishes systems |
| --- | --- | --- |
| TCP sequence generation | Predictability and pattern of initial sequence numbers | Implementations choose numbers differently |
| TCP ISN gcd | Greatest common divisor of sequence number differences | Reflects the sequence generation algorithm |
| IP identification sequence | Pattern of IP ID values | Reflects how the stack assigns identifiers |
| TCP timestamp sequence | Rate of timestamp option increments | Reflects timer implementation |
| TCP options | Options present and their order | Implementations support different sets |
| ICMP responses | Behaviour for echo, timestamp, and error messages | Stack handling of ICMP differs |
| Explicit congestion notification | Support and behaviour for ECE and CWR bits | Depends on stack configuration |
| Initial TTL | Time-to-live of responses | Operating systems use different defaults |
| Window size | Advertised TCP window in responses | Implementation-specific values |

No single field is decisive. Nmap combines many fields and ranks matches by how closely the observed fingerprint fits.

## Probe Flow

```mermaid
flowchart TD
    A["Find one open and one closed port"] --> B["Send TCP SYN with unusual options to open port"]
    B --> C["Send ICMP echo and other ICMP probes"]
    C --> D["Send TCP ACK and other probes to closed port"]
    D --> E["Collect response fields into a fingerprint"]
    E --> F["Compare with nmap-os-db"]
    F --> G["Report ranked matches with accuracy"]
```

The diagram summarises a process that involves many packets. The important point is that each probe contributes different fields to the fingerprint.

## Probe Database

The file `nmap-os-db` contains fingerprint entries grouped by operating system. Each entry records the expected values for the fields described above.

```bash
# Inspect the OS fingerprint database
head -n 40 /usr/share/nmap/nmap-os-db

# Count fingerprint entries
grep -c '^Fingerprint' /usr/share/nmap/nmap-os-db
```

The output shows the format of the database and the number of known fingerprints. A match is only as good as the database. An unusual or recently released system may not be represented.

## Options and Matching Behaviour

Several options change how OS detection reports results.

- `--osscan-limit` restricts detection to hosts with at least one open and one closed port.
- `--osscan-guess` makes Nmap report its closest guesses even when the match is weak.
- `--fuzzy` relaxes matching so that slightly different fingerprints can still be reported.

```bash
# OS detection with guesses enabled in the lab
sudo nmap -O --osscan-guess -T3 -p 22,80 192.168.56.10

# Combined service, version, and OS detection
sudo nmap -sV -O -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/os-combined.xml
```

Guessing is useful for forming a hypothesis but should not be reported as fact. A weak match should be labelled as uncertain.

## Privileges and Timing

OS detection requires raw packets for both sending and, in some cases, observing low-level response details. On Linux, root or `CAP_NET_RAW` is needed.

The probes add traffic and time. A scan with `-O` takes longer than a port scan alone. Timing templates apply, and a slower template helps when responses are delayed. Because several probes depend on precise timing values, packet loss can degrade the fingerprint.

## Firewall Interaction

Firewalls and network address translation devices can rewrite header fields. A device that changes TTL values or normalises TCP options will corrupt the fingerprint. A firewall that answers probes on behalf of the target may produce a fingerprint of the firewall itself.

The result may then be a match for the wrong device or no match at all. A test behind a load balancer should not be treated as a direct fingerprint of the origin host. Record the network path and treat a surprising OS result as a lead to investigate.

## Practical Lab Commands

```bash
# OS detection on a confirmed lab host
sudo nmap -O -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/os-lab.xml

# Verbose OS detection to see match reasoning
sudo nmap -v -O -T3 -p 22,80 192.168.56.10
```

Expected output in a prepared lab is one or more matches with an accuracy estimate. If no match is found, Nmap may still report device type and vendor. That is a weaker but still useful result.

## Python: Parsing OS Matches

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "os-lab.xml"
root = ET.parse(path).getroot()

os_element = root.find(".//os")
if os_element is None:
    raise SystemExit("No OS information in scan output")

for match in os_element.findall("osmatch"):
    accuracy = match.get("accuracy", "unknown")
    name = match.get("name", "unknown")
    print(f"{name} accuracy {accuracy}")
    for item in match.findall("osclass"):
        print(
            "  type=" + item.get("type", "unknown"),
            "vendor=" + item.get("vendor", "unknown"),
            "family=" + item.get("osfamily", "unknown"),
        )
```

`ET.parse` loads the XML, and `.//os` selects the operating-system element. Each `osmatch` child carries a name and accuracy. Nested `osclass` elements provide device type, vendor, and family. Expected output is a ranked list of matches with their details.

## Detection and Remediation

OS detection probes are distinctive. A network detection system can recognise the unusual TCP options and ICMP patterns. Firewall logs may show the probes as dropped or rejected packets.

Mitigation includes normalising traffic at the perimeter, filtering unnecessary ports so that the required open and closed pair is unavailable, and monitoring for fingerprinting patterns. Because the technique needs specific conditions, reducing exposed ports can prevent it.

## Limitations

The result is a guess based on comparison. A firewall can change the answer. A system with no open port cannot be fingerprinted this way. A patched or customised system may match a different entry. Accuracy values describe the closeness of the match, not certainty about the host.

## Common Errors

One error is treating the top match as certain. Another is running OS detection when no open port exists. A third is ignoring the possibility that a load balancer produced the responses.

## Historical Context

OS fingerprinting became prominent in the late 1990s as researchers catalogued differences between TCP/IP implementations. Nmap automated the process and made it part of a general scanning tool. The technique is now one input among many in asset identification.

## Advanced Considerations

A lab exercise can compare OS detection results from two different lab hosts and verify them against known installed systems. A disagreement shows how the fingerprint can be misled by configuration or network devices. Record both the guess and the known truth to study the error.

## Extended Discussion: Accuracy Values

An accuracy value of one hundred means the observed fingerprint matched an entry very closely. It does not mean that the host is certainly running that operating system. A default configuration may produce a perfect match, while a customised one may produce a poor match despite being the same system. Treat accuracy as a measure of similarity, not probability.

## Summary

OS detection compares a target's stack behaviour with a fingerprint database. It needs raw privileges and at least one open and one closed port. Results are ranked guesses and should be reported with their accuracy values.

## Historical Context

TCP/IP stack fingerprinting was studied extensively in the late 1990s. Researchers noticed that the way a host answered unusual packets could reveal its operating system. Nmap turned that observation into an automated feature and shipped a database of fingerprints that grew with contributions from users.

The technique was valuable because it worked without authentication and without exploiting anything. A tester could learn the operating system of a lab host simply by observing how it replied to carefully chosen packets. The same idea later influenced version detection, firewall analysis, and detection engineering.

## Verification With Packet Capture

A capture shows the unusual probes that OS detection sends.

```bash
# Capture OS detection probes involving the lab host
sudo tcpdump -i any -nn -c 30 'host 192.168.56.10' \
  -w ~/recon-lab/evidence/os-probes.pcap

# Run OS detection while the capture is active
sudo nmap -O -T3 -p 22,80 192.168.56.10
```

The capture contains TCP packets with unusual option combinations and ICMP requests. A packet analyser shows the option order and TTL values that become part of the fingerprint. Seeing these packets makes it clear why the technique is detectable and why a firewall can change the result.

## Detailed Analysis of Sequence Fingerprints

Sequence generation is one of the strongest fingerprint components. Operating systems choose initial TCP sequence numbers in characteristic ways. Some use random values across the full range. Some add a fixed increment between connections. Some use a pattern based on time.

Nmap samples several sequence numbers and computes properties such as the greatest common divisor of the differences. It also examines the IP identification field sequence and the rate of TCP timestamp increments. These properties are difficult for an application to hide because they are generated by the kernel.

The TCP options field adds another layer. Different systems support different options and list them in different orders. A response to a SYN with a rich set of options reveals which options the stack honours and how it arranges its reply.

## Security Analysis for Defenders

OS detection probes are distinctive. An intrusion detection system can match the unusual option sets and ICMP patterns. A firewall log may record the probes as dropped packets. A defender who sees these patterns has evidence of active reconnaissance.

Mitigation includes normalising traffic at the perimeter, filtering unused ports so the open and closed pair is not available, and alerting on fingerprinting patterns. A network address translation device that rewrites TTL values will degrade the fingerprint, though it should not be relied on as a security control.

## Extended Discussion: Device Type Versus Operating System

Nmap often identifies a device type even when it cannot name an exact operating system. A result such as router, printer, or general-purpose host comes from the same fingerprint components. This is useful because the device type constrains what the tester expects to find.

A weak match should be reported as a hypothesis. A strong match still requires corroboration when the finding matters. An authorized tester can verify the operating system through local configuration on a lab host, which turns the exercise into a direct comparison between inference and truth.

## Additional Practical Notes

OS detection adds time to a scan. On a lab network it is cheap; on a large range it can be significant. Use it on a small set of confirmed hosts rather than across an entire network. Combine it with version detection, which often provides stronger evidence about the application layer.

## Summary of Evidence Quality

An OS match is a statement about stack behaviour. Its accuracy value describes similarity to a database entry. A firewall, load balancer, or custom configuration can change that behaviour. Treat the result as one signal among several.

## Common Errors in Practice

A frequent mistake is running OS detection on a host with no open ports and then reporting that the operating system is unknown. The correct interpretation is that the required conditions were not met. Another mistake is applying a result from one interface to another host behind the same load balancer. A third is treating a weak guess as fact.

## Final Note on Scope

OS detection probes are active and distinctive. They should be included in the written scope of an engagement. In a lab they are safe and instructive; elsewhere they require authorization.

## Final Note on Verification

An OS guess should be corroborated when it matters. In a lab you can check the installed system directly. In an authorized engagement, a second signal such as a service banner or a TLS certificate may support or contradict the guess.

## Additional Discussion

A fingerprint is a behavioural description, not a label read from the host. Two systems with the same operating system can produce different fingerprints if configuration changes. Two systems with different operating systems can resemble each other if a network device normalises their traffic. Treat the output as a similarity result.

A final practical note is to store the full fingerprint with the scan output when a report matters. The XML file already contains it, but a verbose text copy is easier to inspect when comparing a result with a known lab system.

A guess reported with its accuracy is useful evidence. A guess reported as fact is a mistake that can misdirect later work.

## Knowledge Check

- What two conditions must hold before OS detection can work?
- Which database holds the fingerprints?
- What does an accuracy value measure?
- How can a firewall mislead OS detection?

## References

- [Nmap OS Detection](https://nmap.org/book/man-os-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap OS Detection Details](https://nmap.org/book/osdetect.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — IETF, 1981. Accessed 2026-11-25.
- [MITRE ATT&CK: Gather Victim Host Information T1592](https://attack.mitre.org/techniques/T1592/) — MITRE, current. Accessed 2026-11-25.
