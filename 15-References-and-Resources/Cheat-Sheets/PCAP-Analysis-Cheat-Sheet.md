---
title: PCAP Analysis Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - forensics
  - pcap
  - wireshark
  - tcpdump
url: https://www.wireshark.org/
related_modules:
  - 09-Digital-Forensics/Network-Forensics
  - 09-Digital-Forensics/Forensics-Tools
  - 03-Network-Security/Network-Defenses
---

# PCAP Analysis Cheat Sheet

> [!info]+ Key idea
>
> A packet capture is a recording of network traffic. Analyze it with capture filters when reading from an interface and display filters when reading a saved file.

> [!warning]+ Scope of this note
>
> Commands are illustrative and were not executed in this environment. Capture only on networks you own or are authorized to monitor. Packet captures often contain credentials and personal data.

---

## Topic and Purpose

A packet capture, often called a pcap, stores packets as observed on a network interface. Network forensics uses captures to reconstruct sessions, identify scanning, measure traffic, and find evidence of data transfer.

The purpose of this cheat sheet is to make the common command patterns available in one place. It covers capture, filtering, field extraction, conversation statistics, and reporting. It does not repeat protocol theory, which belongs in `01-Networking-Fundamentals/` and `09-Digital-Forensics/Network-Forensics/`.

Two filter languages cause repeated confusion. A capture filter uses Berkeley Packet Filter syntax, often shortened to BPF. It is applied while capturing. A display filter is applied to packets already in a file. `tcpdump` uses capture filters. `tshark` uses display filters with `-Y` and can also accept BPF with `-f`.

---

## Prerequisites

- Authorization for the network and the time window.
- A lab interface with traffic you control. The documentation ranges 192.0.2.0/24, 198.51.100.0/24, and 203.0.113.0/24 are safe for examples.
- `tcpdump`, `tshark`, and `capinfos` installed in the lab.
- Sufficient storage. A busy link can fill a disk quickly.
- A recording of the capture start and end time in UTC.
- An isolated analysis workstation.

Root or administrator privileges are usually required to put an interface into promiscuous mode. Use the minimum privilege needed and stop the capture when the test is complete.

---

## Workflow

```mermaid
flowchart TD
  A["Define scope and time window"] --> B["Capture with a narrow BPF filter"]
  B --> C["Record capture metadata"]
  C --> D["Read with tcpdump or tshark"]
  D --> E["Apply display filters"]
  E --> F["Extract fields and conversations"]
  F --> G["Report observations with limitations"]
```

The diagram separates capture from analysis. A narrow capture filter reduces noise at the source. Display filters then refine the view without changing the file.

---

## Commands and Syntax

### Capture traffic

```bash
sudo tcpdump -i eth0 -s 0 -w /mnt/work/lab-session.pcap 'host 192.0.2.10'
```

`-i` selects the interface. `-s 0` records the full packet instead of a truncated snapshot. `-w` writes to a file. The quoted expression is a BPF capture filter that matches traffic to or from one address. Press Ctrl-C to stop. Record the start and stop times.

### Read a capture

```bash
tcpdump -nn -r /mnt/work/lab-session.pcap
tcpdump -nn -r /mnt/work/lab-session.pcap 'tcp port 443'
```

`-nn` disables name resolution, which is faster and avoids leaking query traffic. `-r` reads a file. The trailing expression filters the displayed packets using BPF syntax.

### Capture metadata

```bash
capinfos /mnt/work/lab-session.pcap
```

`capinfos` reports packet count, time range, link type, capture length, and file hashes when available. Put this output at the top of the analysis notes.

### Display filters with tshark

```bash
tshark -r /mnt/work/lab-session.pcap -Y 'http.request'
tshark -r /mnt/work/lab-session.pcap -Y 'dns.qry.name contains "lab"'
```

`-Y` applies a display filter. The first command shows HTTP requests. The second finds DNS query names containing a string. Display filter syntax differs from BPF, so do not copy one into the other.

### Extract fields

```bash
tshark -r /mnt/work/lab-session.pcap -Y 'http.request' -T fields \
  -e frame.number -e ip.src -e ip.dst -e http.request.method -e http.request.uri
```

`-T fields` selects field output. Each `-e` adds a column. The backslash continues the command on the next line in a shell. The result is tab-separated data that can be imported into a spreadsheet.

### Conversation statistics

```bash
tshark -r /mnt/work/lab-session.pcap -q -z conv,tcp
tshark -r /mnt/work/lab-session.pcap -q -z io,phs
```

`-q` suppresses per-packet output. `-z conv,tcp` builds a TCP conversation table. `-z io,phs` builds a protocol hierarchy. These views answer what talked to what and how much traffic each protocol produced.

### DNS and TLS views

```bash
tshark -r /mnt/work/lab-session.pcap -Y 'dns' -T fields -e frame.time_utc -e dns.qry.name
tshark -r /mnt/work/lab-session.pcap -Y 'tls.handshake.type == 1' -T fields -e ip.src -e tls.handshake.extensions_server_name
```

The first command lists DNS queries with UTC times. The second lists TLS Client Hello messages and server name indicators. Encrypted payload content is not available without keys and explicit authorization.

### Split a large capture

```bash
editcap -c 100000 /mnt/work/lab-session.pcap /mnt/work/lab-chunk.pcap
```

`-c` splits the file after a fixed number of packets. This makes large captures easier to search and transfer. Preserve the original file and hash every chunk.

---

## Common Filters

| Goal | Capture filter, BPF | Display filter, Wireshark |
|---|---|---|
| One host | `host 192.0.2.10` | `ip.addr == 192.0.2.10` |
| One port | `tcp port 443` | `tcp.port == 443` |
| One subnet | `net 192.0.2.0/24` | `ip.network == 192.0.2.0/24` |
| HTTP requests | `tcp port 80` | `http.request` |
| DNS | `udp port 53` | `dns` |
| SYN packets | `tcp[tcpflags] & tcp-syn != 0` | `tcp.flags.syn == 1` |

The two columns are not interchangeable. Use the left column with `tcpdump -w` and the right column with `tshark -Y`.

---

## Output Format

A `tcpdump` summary line contains a timestamp, source, destination, protocol, and flags.

```text
09:14:07.221344 IP 192.0.2.10.54122 > 198.51.100.8.443: Flags [S], seq 1000, win 64240
09:14:07.243901 IP 198.51.100.8.443 > 192.0.2.10.54122: Flags [S.], seq 5000, ack 1001
```

These lines are illustrative synthetic data using documentation ranges. Real findings must come from the actual capture.

A field extraction produces a table. A conversation summary produces counts of packets and bytes in each direction. In every report, include the capture file name, hash, time range, link type, filters used, and tool versions.

---

## Common Errors

- Using a display filter as a capture filter, or the reverse. The syntax is different.
- Capturing with a small snap length. Payload analysis becomes impossible.
- Forgetting to record the time zone. Correlating with logs then fails.
- Assuming a capture shows all traffic. A switch port may only see broadcast traffic unless monitoring is configured.
- Treating a TCP retransmission as a separate application action.
- Expecting readable content from TLS. Encryption hides payload unless keys are available.
- Saving captures on the monitored host when the task requires remote collection.

---

## Troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| No packets captured | Wrong interface or no traffic | Check `tcpdump -D` and generate controlled lab traffic |
| Permission denied | Missing privileges | Use the minimum required administrator access in the lab |
| Payload is truncated | Snap length too small | Recapture with `-s 0` |
| Filter returns nothing | Wrong filter language or syntax | Rewrite the expression for the tool in use |
| Packet count differs between tools | Different filter interpretation | Record both counts and compare filter strings |
| Times do not match logs | Clock drift or time zone mismatch | Record offset and avoid exact claims |

---

## Security Considerations

- Monitoring networks requires authorization. Passive capture can still reveal credentials and private content.
- Store captures with restricted permissions and encrypt them at rest.
- Analyze on an isolated workstation. Malicious traffic can target tools that parse packets.
- Do not replay captured traffic onto a production network.
- TLS payload is encrypted by design. Do not attempt decryption without keys and explicit permission.
- Use documentation address ranges in training material to avoid accidental exposure of real hosts.

---

## Worked Example

A lab exercise produces a capture named `lab-session.pcap`. The analyst wants to confirm that a client at 192.0.2.10 completed a TCP handshake with a local service at 198.51.100.8 on port 443.

The analyst begins with `capinfos` and records the packet count, time range, and link type. The time range is 2026-11-01T09:14:00Z to 09:16:00Z. Next, a `tcpdump` read with `-nn` shows a SYN from the client, a SYN-ACK from the server, and an ACK from the client. That sequence means the handshake completed. A final FIN exchange shows the session closed normally.

The analyst then uses `tshark` with a display filter for TLS Client Hello messages. The extracted server name is a synthetic lab name. Because the traffic is encrypted, the analyst cannot read the request content. The report states that a TLS session was established and that payload content is unavailable. It does not claim to know what data was transferred.

A conversation summary shows 44 packets and 6,200 bytes in the client-to-server direction. That is a useful fact, but it does not identify an application action. The analyst avoids writing that the client downloaded a file, because the capture does not show that.

Finally, the analyst checks a second source. The lab server log records an HTTPS request at the same second. The two sources agree on time and address. The report notes this agreement and labels the conclusion as high confidence for connection establishment only.

This example shows the habit that matters most. State what the packet data proves, then state what it only suggests.

---

## Reporting Checklist

A packet capture report should contain these items.

- The capture file name, size, and hash.
- The capture start and end time in UTC, plus the time zone of the analyst workstation.
- The interface and link type used during capture.
- The capture filter written exactly as it was entered.
- Every display filter used during analysis.
- Tool names and versions.
- A short description of the lab scenario and the addresses involved.
- Findings separated from interpretations.
- A clear statement when encryption prevents payload review.
- A note about what the capture does not cover, such as traffic on other segments.

Include only documentation address ranges in training reports. That prevents a reader from assuming a real host was involved.

---

## Common Questions

Can a capture show what a user typed on a web page? Only if the traffic is unencrypted and the application puts that text in a request. With HTTPS, the payload is encrypted. Do not claim content you cannot see.

Does a SYN packet prove a connection was established? No. It proves a SYN was sent. You need the SYN-ACK and the final ACK to show completion. A retransmitted SYN often means the server never answered.

Why does one tool show more packets than another? They may apply different filters, include different link-layer metadata, or count generated packets differently. Record the exact filter string and tool version with every count.

Is a capture complete evidence of all traffic? No. It reflects one observation point at one moment. Traffic on other segments, traffic before the capture, and traffic the interface did not see are all absent.

---

## Related Notes

- [[Timeline-Analysis-Cheat-Sheet]] for combining network events with host events.
- [[Evidence-Acquisition-Cheat-Sheet]] for evidence handling rules.
- [[Python-DNS-Lookup-Utility]] for scripted DNS checks in a lab.
- Path text: `09-Digital-Forensics/Network-Forensics/`, `03-Network-Security/Network-Defenses/`, `01-Networking-Fundamentals/`.

---

## References

- Wireshark, official site and user documentation. https://www.wireshark.org/ — Accessed 2026-11-27.
- tcpdump and libpcap, official site and man pages. https://www.tcpdump.org/ — Accessed 2026-11-27.
- RFC 9110, HTTP Semantics, June 2022. https://datatracker.ietf.org/doc/html/rfc9110 — Accessed 2026-11-27.
- RFC 1035, Domain Names - Implementation and Specification, November 1987. https://datatracker.ietf.org/doc/html/rfc1035 — Accessed 2026-11-27.
- NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response. https://csrc.nist.gov/pubs/sp/800/86/final — Accessed 2026-11-27.
