---
title: DNS Packet
aliases:
  - DNS Message Format
  - DNS Query and Response
  - RFC 1035
tags:
  - packet-analysis
  - dns
  - application-layer
  - rfc-1035
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# DNS Packet

> [!info]+ Key idea
>
> DNS translates human-readable names into addresses, and its packet format is a compact, repeated structure of questions and resource records. Because DNS is widely allowed through firewalls and its queries often contain unstructured text, attackers use it for cache poisoning, tunnelling, command and control, and amplification. Reading DNS fields carefully reveals both normal resolution and these abuses.

## Standards and purpose

The DNS message format was defined in RFC 1035 in 1987 and has been extended by many later RFCs. DNS usually runs over UDP on port 53, which keeps queries lightweight, and falls back to TCP for large responses or zone transfers. The protocol maps names such as `www.example.com` to IPv4 addresses through A records, IPv6 addresses through AAAA records, and to other data such as mail exchangers through MX records and arbitrary text through TXT records.

A DNS exchange is a query followed by a response. A client, called a resolver, sends a question to a server. The server returns an answer containing zero or more resource records. The response may be authoritative, meaning the server owns the data, or it may be a cached answer from an intermediate resolver. Understanding this distinction matters for security because poisoning a cache affects many users.

The DNS message is carried inside UDP or TCP, which is carried inside IP and Ethernet. The encapsulation chain is shown below.

```mermaid
flowchart TD
    APP["Application asks for a name such as www.example.com"]
    DNS["DNS message with header question answer authority and additional sections"]
    UDP["UDP datagram on port 53 or TCP segment"]
    IP["IPv4 or IPv6 packet with addresses"]
    APP --> DNS
    DNS --> UDP
    UDP --> IP
```

## The DNS header field table

The table below follows RFC 1035. The header is 12 bytes long and is followed by four variable-length sections.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Identification | 2 | A value chosen by the client and copied into the response so queries can be matched |
| Flags | 2 | A bit field containing QR, opcode, AA, TC, RD, RA, Z, AD, CD and RCODE |
| Question count | 2 | Number of entries in the question section, usually 1 |
| Answer count | 2 | Number of resource records in the answer section |
| Authority count | 2 | Number of resource records in the authority section |
| Additional count | 2 | Number of resource records in the additional section |

The flag bits are important enough to list separately. The core bits come from RFC 1035; the AD and CD bits were added later by the DNSSEC specifications, which is why an older reference table may omit them.

| Bit | Name | Meaning |
|---|---|---|
| QR | Query or Response | 0 for a query, 1 for a response |
| Opcode | Operation | 0 for a standard query, 1 for an inverse query, 2 for a server status request |
| AA | Authoritative Answer | Set when the responding server is authoritative for the name |
| TC | Truncated | Set when the message was too large and was truncated, often a signal to retry over TCP |
| RD | Recursion Desired | Set when the client wants the server to resolve the name fully |
| RA | Recursion Available | Set in a response when the server supports recursion |
| Z | Reserved | Reserved bits, normally zero |
| AD | Authentic Data | Used with DNSSEC to indicate validated data |
| CD | Checking Disabled | Used with DNSSEC to disable validation at the resolver |
| RCODE | Response code | 0 for no error, 3 for NXDOMAIN, 2 for server failure, and other defined values |

> [!note]+ Names are encoded in a special format
>
> Domain names in DNS are stored as a sequence of length-prefixed labels ending with a zero byte, for example `3www7example3com0`. To save space, repeated names may use compression pointers, which are two-byte references to an earlier position in the message. An analyser expands these automatically. Writing a parser by hand must handle compression, one of the reasons the exercise in [[Packet-Analysis-Automation]] uses established libraries.

## Resource record structure

Each resource record in the answer, authority, and additional sections has the same structure.

| Field | Size in bytes | Purpose |
|---|---:|---|
| Name | Variable | The domain name the record refers to, possibly compressed |
| Type | 2 | The record type, such as 1 for A, 28 for AAAA, 5 for CNAME, 15 for MX, 16 for TXT and 2 for NS |
| Class | 2 | Normally 1, meaning internet |
| Time to live | 4 | Number of seconds the record may be cached |
| Data length | 2 | Length of the record data in bytes |
| Data | Variable | The record content, such as a four-byte IPv4 address for an A record |

The time-to-live value tells a resolver how long it may reuse the answer. A long TTL reduces traffic but makes cache poisoning more damaging because a false answer persists. A short TTL increases traffic but allows faster recovery.

## Normal versus abnormal behaviour

Normal DNS traffic is highly regular. A client sends a query with RD set, a random identification value, and one question. The server replies with the same identification, QR set, and either answer records or an NXDOMAIN response. The answer count matches the number of records returned, and the names in the answer relate to the question. Most traffic is UDP on port 53; TCP appears for large responses and zone transfers.

Abnormal behaviour includes the following.

- A response whose identification does not match any outstanding query, which may indicate spoofing or a reflection attack.
- An answer that is not for the name that was asked, which is a sign of cache poisoning or a misconfigured resolver.
- A very high rate of NXDOMAIN responses, which may indicate a domain generation algorithm or a misconfigured client.
- Queries for long, random-looking subdomains, which may be DNS tunnelling or data exfiltration.
- Unusually large DNS responses, which may be used for amplification.
- TCP port 53 connections between hosts that are not authorised to perform zone transfers.
- Responses with the AA bit set from a server that is not authoritative for the zone.
- Queries containing encoded data in labels or TXT records, which may be a covert channel.

> [!tip]+ Identification randomness
>
> The identification field is only 16 bits. Historically, resolvers used predictable identifiers, which made cache poisoning practical because an attacker could guess the value and inject a forged reply. Modern resolvers randomise the identifier and often randomise the source port as well, which is a defence described in RFC 5452 and worth checking in a lab capture.

## How attackers abuse DNS

DNS cache poisoning, also called DNS spoofing, inserts a forged response into a resolver's cache so that future lookups return an attacker-chosen address. The classic attack exploited predictable identification numbers and the ability to guess the source port. The Kaminsky attack of 2008 made this far more serious by targeting many names at once. Defences include randomising the identification and source port, validating with DNSSEC, and restricting recursion to authorised clients. An analyst detects poisoning by comparing answers from multiple resolvers and by looking for answers that do not match the question.

DNS tunnelling encodes data in DNS queries and responses, typically in subdomain labels or TXT records. Because DNS is almost always allowed out of a network, it provides a reliable covert channel for command and control and data exfiltration. Detection uses features such as label length, entropy, query volume per domain, and the ratio of unique subdomains to total queries. Machine-learning approaches exist but simple heuristics catch many cases.

Domain generation algorithms, abbreviated DGA, produce many algorithmically generated names so that malware can find its command server even if individual domains are blocked. A host making hundreds of queries for random-looking names in a short time is a strong indicator. Detection combines lexical analysis of names with passive DNS reputation.

DNS amplification is a reflection attack. The attacker sends a query with a forged source address to an open resolver, often requesting a large record such as ANY or a DNSKEY, and the resolver sends a much larger response to the victim. Defences include closing open resolvers, rate limiting, and ingress filtering. This is the same principle as the UDP amplification described in [[UDP-Packet]].

NXDOMAIN flooding and DNS flooding are denial-of-service techniques that exhaust resolver capacity or fill logs. Slow or misconfigured name resolution can also be a symptom of an attack on infrastructure.

> [!warning]+ Authorized lab only
>
> Demonstrate poisoning, tunnelling, and amplification only in an isolated lab with a resolver you control, using a local test domain and private ranges such as 10.0.0.0/24. Never query public resolvers as part of an amplification exercise, never register or attack real domains, and never exfiltrate real data. Use prepared captures where possible. Verify that detection and mitigation work, and remove all test records and configuration during cleanup.

## Detection and remediation

Defence is layered. Use DNSSEC to validate answers where the zone supports it, restrict recursion to authorised clients, disable unnecessary recursion on authoritative servers, randomise query identifiers and source ports, apply response rate limiting, and monitor query patterns for tunnelling and DGA. Keep software patched because resolver implementations have had serious vulnerabilities; a historical example is the Heartbleed-adjacent era of OpenSSL issues, but DNS-specific flaws are regularly published and must be tracked.

The following commands inspect DNS traffic in a prepared capture.

```bash
# List DNS queries and responses with identification and flags
tshark -r lab.pcap -Y dns -T fields -e frame.number -e ip.src -e ip.dst -e dns.id -e dns.flags.response -e dns.qry.name -e dns.a

# Show only responses with the authoritative answer bit set
tshark -r lab.pcap -Y "dns.flags.response == 1 && dns.flags.authoritative == 1" -T fields -e frame.number -e dns.qry.name -e dns.a

# Find DNS queries with unusually long names
tshark -r lab.pcap -Y "dns.qry.name && dns.qry.name contains \"-\"" -T fields -e frame.number -e dns.qry.name
```

The first command prints the identification, response flag, queried name, and answered address, which is enough to spot a response for an unexpected name. The second finds authoritative answers, which should come only from servers that own the zone. The third is a simple heuristic for suspicious names; a more robust approach measures label length and entropy, which is better done in Python. Display filter field names come from the Wireshark reference; syntax is covered in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, IP, UDP, DNS
import math
from collections import Counter

def entropy(text):
    counts = Counter(text)
    n = len(text)
    return -sum((c / n) * math.log2(c / n) for c in counts.values())

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if IP in pkt and UDP in pkt and DNS in pkt and pkt[DNS].qr == 0:
            name = pkt[DNS].qd.qname.decode(errors="ignore") if pkt[DNS].qd else ""
            if len(name) > 40 and entropy(name) > 3.5:
                print(f"suspicious query: {name} entropy={entropy(name):.2f}")
```

This Scapy script examines DNS queries, whose `qr` field is zero, extracts the queried name, and flags long names with high Shannon entropy, a measure of randomness. High entropy and long length are common in tunnelling and DGA names but can also appear in legitimate content delivery network names, so the output needs human review. The script uses streaming input and standard-library helpers. A production version would add thresholds derived from a baseline, as described in [[Anomaly-Detection-Packets]].

## Practical lab workflow

1. Use `dig` or `nslookup` against a lab resolver and capture the exchange, identifying each header field and resource record.
2. Inspect an A record, an AAAA record, and an NXDOMAIN response, and compare the answer counts.
3. Force a TCP DNS query by requesting a large response and observe the TCP handshake in the capture, linking to [[TCP-Packet]].
4. In the lab only, generate a tunnelling-like pattern with long random subdomains and verify that the entropy script flags it.
5. Compare answers from two lab resolvers to demonstrate how poisoning could be detected.
6. Apply response rate limiting or restrict recursion and verify the behaviour changes.
7. Remove test records and configuration during cleanup.

## Advanced considerations

DNS over HTTPS and DNS over TLS encrypt queries, which changes what a packet analyst can see. With traditional DNS the names are visible in the payload; with encrypted DNS only the destination address and timing are available at the network level. This improves privacy but complicates security monitoring, and organisations often manage the trade-off by operating their own encrypted resolvers. The TLS layer is described in [[TLS-Packet]] and the HTTP layer in [[HTTP-Packet]].

DNSSEC adds records that carry signatures, including DNSKEY, RRSIG, and NSEC or NSEC3. A validating resolver sets the AD bit. Analysts should not expect every response to include DNSSEC records, because signing is not universal.

Zone transfers use TCP and the AXFR or IXFR query types. An unauthorised zone transfer can disclose the entire contents of a zone, which is why a firewall rule restricting TCP port 53 between authorised servers is a standard control. A capture of a full zone transfer is much larger than an ordinary query and is easy to recognise by the number of records.

## Worked example: a query and its answer

Consider a host at 192.168.56.10 asking the lab resolver at 192.168.56.1 for the address of a name. The values below are illustrative.

The query header contains a random identification value chosen to distinguish it from other concurrent queries. The flags field has QR zero because this is a question, RD set because the client wants a full answer, and the recursion-available bit clear because that bit belongs in responses. The question count is one and the other counts are zero. The question section contains the name in its length-prefixed encoding and the type and class, for example A and IN.

The response copies the same identification value. QR is now one, RA is set because the resolver supports recursion, and AA is typically clear because the resolver is not authoritative for the name. The answer count is one. The answer section repeats the name, gives the type A and class IN, includes a time to live such as 300 seconds, a data length of four, and the four-byte IPv4 address.

An analyst verifies four things. The identification must match a query that was actually sent. The question in the response must match the question that was asked. The answer data length must be consistent with the record type, four bytes for A and sixteen for AAAA. And the time to live should be plausible for the record. A forged answer can break any of these, which is why poisoning detection compares answers from more than one resolver.

If the name does not exist, the response has an answer count of zero and the response code is set to NXDOMAIN. A high rate of NXDOMAIN responses from one host is a useful signal, as described in [[Anomaly-Detection-Packets]], but it can also indicate a misconfigured application.

One subtlety when reading raw bytes is name compression. A response that repeats a name may replace it with a two-byte pointer to an earlier occurrence. A hex view will therefore show values such as c0 0c where a name is expected. Wireshark expands these automatically, but a hand-written parser must follow the pointer, which is one reason the scripts in this module use established libraries.

## Where to go next

Read [[UDP-Packet]] and [[TCP-Packet]] for the transports DNS uses, [[DHCP-Packet]] for how clients learn a resolver address, [[TLS-Packet]] for encrypted DNS, and [[Anomaly-Detection-Packets]] for detection engineering. DNS theory is in `01-Networking-Fundamentals/` and infrastructure defence in `03-Network-Security/`.

## References

- [RFC 1035: Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-25.
- [RFC 5452: Measures for Making DNS More Resilient against Forged Answers](https://www.rfc-editor.org/rfc/rfc5452) — IETF, 2009. Accessed 2026-11-25.
- [RFC 3833: A Threat Analysis of the Domain Name System](https://www.rfc-editor.org/rfc/rfc3833) — IETF, 2004. Accessed 2026-11-25.
- [RFC 8484: DNS Queries over HTTPS](https://www.rfc-editor.org/rfc/rfc8484) — IETF, 2018. Accessed 2026-11-25.
- [Wireshark: DNS Dissector](https://www.wireshark.org/docs/dfref/d/dns.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Application Layer Protocol - DNS](https://attack.mitre.org/techniques/T1071/004/) — MITRE, current. Accessed 2026-11-25.
