---
title: Analyzing DNS Traffic
aliases:
  - DNS Analysis Lab
  - DNS Packet Analysis
  - Inspecting DNS Queries
tags:
  - network-security
  - packet-analysis
  - dns
  - wireshark
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing DNS Traffic

> [!info]+ Key idea
>
> DNS (Domain Name System) translates human-readable names into IP addresses. Its query and response messages have a compact binary header defined in RFC 1035, and because DNS is widely allowed through firewalls, defenders pay close attention to it for signs of tunnelling, reconnaissance, or cache manipulation.

## Title

Analyzing DNS Query and Response Messages on an Isolated Network

## Objective

You will generate harmless DNS lookups from a lab VM against a local test resolver, capture the traffic, and decode the DNS header, question, and answer sections. You will then examine a prepared PCAP containing unusual DNS behaviour and explain what a defender sees in normal versus suspicious traffic.

## Difficulty

Intermediate. You should be comfortable with IP, UDP, and basic hexadecimal notation.

## Learning Outcomes

- [ ] Generate and capture DNS queries and responses on the isolated lab network.
- [ ] Identify the DNS header fields defined in RFC 1035 in a captured message.
- [ ] Explain the question and answer sections, including QNAME, QTYPE, TTL, and RDATA.
- [ ] Apply Wireshark display filters that isolate DNS queries, responses, and error codes.
- [ ] Recognise suspicious DNS patterns in a prepared PCAP and describe a defensive response.
- [ ] Complete verification and cleanup steps.

## Prerequisites

- [[DNS]] — the primary theory note for resolution, record types, and caching.
- [[UDP]] — DNS normally uses UDP port 53.
- [[IP]] and [[OSI-Model]] — encapsulation of DNS inside UDP inside IP.
- The Ethernet and ARP labs in this directory for Wireshark basics.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Decode DNS messages | Installed on the analysis VM |
| `tshark` | Extract DNS fields from PCAP | From the `wireshark` package |
| `dig` | Generate controlled DNS queries | From the `dnsutils` package |
| Local test resolver | Answer lab-only queries | e.g. `dnsmasq` on the lab router |

## Lab Environment

Three VMs on a host-only `192.168.56.0/24` network with no upstream link. A local resolver on the lab router answers queries for lab-only names so no public DNS server is contacted. A prepared capture `dns-anomaly.pcapng` contains contrived high-entropy names and repeated NXDOMAIN (non-existent domain) responses for detection practice. Take snapshots and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Query only your own lab resolver with harmless lab names. Never query public DNS servers as part of an attack, never scan public IPs, never intercept third-party traffic, and never bridge the lab to production. The anomaly PCAP is evidence to analyse, never a script to replay.

## Network Topology

```mermaid
flowchart LR
    A["Analysis VM 192.168.56.10<br/>Wireshark + dig"]
    R["Lab router 192.168.56.1<br/>local test resolver on UDP/53"]
    C["Client VM 192.168.56.20"]
    SW["Isolated host-only switch<br/>192.168.56.0/24"]
    P["Prepared PCAP<br/>dns-anomaly.pcapng"]
    A --- SW
    C --- SW
    R --- SW
    P -.->|"offline analysis"| A
```

All DNS traffic stays between the analysis VM and the lab resolver. No packet leaves the host-only segment.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway and local resolver | 192.168.56.1 | 02:00:00:00:00:01 | Runs a test resolver, no uplink |
| Analysis VM | Capture and query source | 192.168.56.10 | 02:00:00:00:00:0A | Runs Wireshark and `dig` |
| Client VM | Optional second query source | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Lab resolver service | UDP/53 listener | 192.168.56.1:53 | — | Answers only lab names |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

## Safety Requirements

- Use only the isolated `192.168.56.0/24` network and the lab resolver.
- Snapshot the VMs before starting; restore them in cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never intercept third-party traffic, never run a real DNS attack, and never bridge the lab to production.
- Analyse prepared PCAPs offline only.

## Initial Configuration

1. Start the analysis VM and lab router, and confirm the analysis VM's resolver setting points to `192.168.56.1` (for example, edit `/etc/resolv.conf` on the lab VM or set the interface's DNS in NetworkManager).
2. On the lab router, start a local test resolver that answers lab names only, for example `sudo dnsmasq --no-daemon --interface=eth0 --address=/lab.local/192.168.56.30`. Confirm UDP port 53 is listening with `sudo ss -lunp | grep ':53'`.
3. On the analysis VM, start a Wireshark capture on the lab interface using the capture filter `udp port 53`.
4. Copy `dns-anomaly.pcapng` into `~/lab-captures/` and verify with `capinfos ~/lab-captures/dns-anomaly.pcapng`.
5. Confirm `dig` is installed: `dig -v`.

## Step-by-Step Procedure

1. From the analysis VM, run `dig @192.168.56.1 www.lab.local A` to query the lab resolver directly.
2. Stop the capture after a few seconds and apply the display filter `dns`.
3. Click the query and expand the Domain Name System section. Record the Transaction ID, Flags, Questions count, and the QNAME, QTYPE, and QCLASS fields.
4. Click the response and record the Answer count, TTL, and RDATA (the returned IP address).
5. Run `dig @192.168.56.1 missing.lab.local A` to produce an NXDOMAIN response and observe the response code in Wireshark.
6. Open `dns-anomaly.pcapng` and filter with `dns`. Look for very long, high-entropy subdomain names and repeated NXDOMAIN replies.
7. Use `dns.flags.rcode == 3` to isolate NXDOMAIN responses and count them.
8. Write a short note describing how the anomaly differs from your clean capture.

## Commands

```bash
# Query the lab resolver directly for a lab-only name
dig @192.168.56.1 www.lab.local A

# Produce an NXDOMAIN response for detection practice
dig @192.168.56.1 missing.lab.local A

# Extract DNS fields from the live capture
tshark -r ~/lab-captures/dns-live.pcap -Y dns -T fields \
  -e frame.number -e dns.id -e dns.flags.response -e dns.qry.name \
  -e dns.qry.type -e dns.resp.ttl -e dns.a

# Count NXDOMAIN responses in the prepared anomaly capture
tshark -r ~/lab-captures/dns-anomaly.pcapng -Y "dns.flags.rcode == 3" | wc -l
```

Purpose and syntax:

- `dig @<server> <name> <type>` sends a DNS query to a specific server. Here the server is the lab resolver `192.168.56.1`, so no public DNS is used.
- `A` requests an IPv4 address record; other common types are `AAAA` (IPv6) and `MX` (mail exchange), defined in [[DNS]].
- `tshark -Y dns` applies the DNS display filter; `-T fields -e <field>` prints selected fields.
- Field names: `dns.id` is the Transaction ID, `dns.flags.response` is 0 for a query and 1 for a reply, `dns.qry.name` is the queried name, `dns.qry.type` is the numeric record type, `dns.resp.ttl` is the time to live, and `dns.a` is the IPv4 address in an A record.
- Privileges: `dig` needs none; live capture needs root or `wireshark` group membership; reading a PCAP needs none.
- Expected errors: `connection timed out; no servers could be reached` means the lab resolver is not running or the address is wrong; `tshark: field "dns.resp.ttl" isn't valid` means use `dns.resp.ttl` from a current Wireshark version.
- Verification: the query and reply should share the same Transaction ID.

```text
# Wireshark display filters for DNS analysis
dns                          # all DNS messages
dns.flags.response == 0      # queries only
dns.flags.response == 1      # responses only
dns.flags.rcode == 3         # NXDOMAIN (name does not exist)
dns.qry.name contains "lab.local"   # queries for lab names
udp.port == 53               # DNS over UDP
tcp.port == 53               # DNS over TCP (zone transfers or large replies)
```

Capture filters use BPF and run before storage; display filters run after capture. For example `udp port 53` as a capture filter discards everything else permanently, while the display filter above can be changed at any time.

## Scripts

This Python script counts queried names in a PCAP using Scapy and flags unusually long names, a simple indicator of possible DNS tunnelling. It reads a file only.

```python
#!/usr/bin/env python3
# Read-only DNS name length check on a prepared capture.
from collections import Counter
from scapy.all import rdpcap, DNS, IP, UDP

names = []
for pkt in rdpcap("dns-anomaly.pcapng"):
    if DNS in pkt and pkt[DNS].qr == 0:
        qname = pkt[DNS].qd.qname.decode(errors="ignore")
        names.append(qname)

counts = Counter(names)
for name, n in counts.most_common():
    length = len(name)
    flag = "LONG" if length > 60 else ""
    print(f"{n:4}  {length:3} chars  {name} {flag}")
```

Explanation: `rdpcap` reads without network access; `DNS` layer field `qr` is 0 for queries; `qd.qname` is the first question name; `Counter` groups identical names. A name longer than 60 characters is flagged `LONG`. Run with `python3 dns_names.py`. If `pkt[DNS].qd` is `None`, skip malformed packets by adding `if pkt[DNS].qd:`.

## Expected Output

A clean lookup produces two frames. Illustrative:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000 | 192.168.56.10 | 192.168.56.1 | DNS | Standard query 0x4b1a A www.lab.local |
| 2 | 0.002 | 192.168.56.1 | 192.168.56.10 | DNS | Standard query response 0x4b1a A www.lab.local A 192.168.56.30 |

In the prepared anomaly PCAP, the script prints many unique names longer than 60 characters with a `LONG` flag, and the NXDOMAIN filter matches many responses. These are contrived indicators, not evidence of a real attack.

## Packet-Level Explanation

RFC 1035 defines the DNS message format. Every DNS message starts with a 12-byte header, followed by question, answer, authority, and additional sections.

| Field | Size (bytes) | Meaning |
|---|---|---|
| Transaction ID | 2 | Matches a response to its query |
| Flags | 2 | QR (query/reply), Opcode, AA, TC, RD, RA, Z, RCODE |
| QDCOUNT | 2 | Number of questions |
| ANCOUNT | 2 | Number of answers |
| NSCOUNT | 2 | Number of authority records |
| ARCOUNT | 2 | Number of additional records |
| QNAME | variable | Name being queried, encoded as length-labelled labels |
| QTYPE | 2 | Record type requested, e.g. 1 = A, 28 = AAAA |
| QCLASS | 2 | Class, normally 1 = IN (Internet) |
| NAME (answer) | variable | Name the record applies to |
| TYPE / CLASS | 2 / 2 | Record type and class |
| TTL | 4 | Seconds the answer may be cached |
| RDLENGTH | 2 | Length of RDATA in bytes |
| RDATA | variable | The answer data, e.g. a 4-byte IPv4 address for an A record |

The normal sequence is a query from the client to the resolver and a matching response. The flags field is where a defender reads the response code: RCODE 0 means success, 3 means NXDOMAIN.

```mermaid
sequenceDiagram
    participant C as Analysis VM 192.168.56.10
    participant R as Lab resolver 192.168.56.1
    C->>R: Query ID=0x4b1a QNAME=www.lab.local QTYPE=A
    R->>C: Response ID=0x4b1a ANCOUNT=1 RDATA=192.168.56.30 TTL=300
```

A defender expects a modest number of short, meaningful names per host, mostly successful, with responses that share IDs with queries. Abnormal patterns include a high volume of long random-looking labels (a possible covert channel, see [[DNS-Tunneling]]), many NXDOMAIN replies (possible reconnaissance or algorithmically generated domains), or responses from a resolver the host was not configured to use (possible spoofing). Detection uses the filters above and a baseline of normal query volume. Mitigation includes restricting outbound DNS to approved resolvers, DNS logging, and DNSSEC validation where supported; none are configured in this observation-only lab.

## Security Analysis

DNS is a high-value observation point because it is almost always allowed through firewalls and it reveals which names a host is trying to reach. Its plaintext nature (without DNS-over-TLS or DNS-over-HTTPS) makes both queries and answers visible in a capture. The limitation is that encryption and caching reduce what a single vantage point sees: a cached answer generates no packet, and encrypted DNS hides the name. Defenders therefore combine passive DNS capture with resolver logs and endpoint telemetry rather than relying on one source.

## Verification

1. Run `dig @192.168.56.1 www.lab.local A` and confirm the response contains `192.168.56.30`.
2. In Wireshark, confirm the query and response share the same Transaction ID and that `dns.flags.response` is 0 then 1.
3. Apply `dns.flags.rcode == 3` to the `missing.lab.local` capture and confirm one NXDOMAIN response.
4. Run the Python script on the prepared PCAP and confirm it flags at least one long name.

## Troubleshooting

- `dig` times out: confirm the lab resolver is listening with `sudo ss -lunp` and that the analysis VM's resolver address is `192.168.56.1`.
- No DNS in the capture: the capture filter may be too narrow, or queries went to a different interface.
- `qd.qname` decode error in Python: some DNS messages have no question section; guard with `if pkt[DNS].qd:`.
- Wireshark shows raw UDP, not DNS: the UDP payload may be on a non-standard port; use `decode as` or filter on `udp.port == 53`.
- The anomaly PCAP seems empty: verify with `capinfos dns-anomaly.pcapng`.

## Cleanup

1. Stop the Wireshark capture and the `dnsmasq` process on the lab router with `sudo pkill dnsmasq` (lab VM only).
2. Remove temporary live captures you no longer need: `rm ~/lab-captures/dns-live.pcap`.
3. Restore the analysis VM's original resolver setting if you changed it.
4. Restore all VMs to the pre-lab snapshot.
5. Confirm no capture or resolver test process is running with `pgrep -a tshark` and `pgrep -a dnsmasq`.

## Questions

1. Why do a query and its response share the same Transaction ID?
2. What does RCODE 3 mean, and which filter isolates it?
3. How does the TTL field affect how often a name must be queried again?
4. Why might a defender treat very long DNS labels as suspicious?
5. What is the limitation of passive DNS capture when clients use DNS-over-HTTPS?

## References

- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — P. Mockapetris, IETF, November 1987, Accessed 2026-11-23.
- [RFC 1034: Domain Names - Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — P. Mockapetris, IETF, November 1987, Accessed 2026-11-23.
- [Wireshark Display Filter Reference: DNS](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark Team, current, Accessed 2026-11-23.
- [dig(1) man page](https://www.linux.die.net/man/1/dig) — ISC BIND documentation, current, Accessed 2026-11-23.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project, current, Accessed 2026-11-23.
