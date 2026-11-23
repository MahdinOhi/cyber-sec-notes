---
title: Analyzing DNS
aliases:
  - DNS Lab
  - Observing DNS in Wireshark
  - DNS Query and Response Analysis
tags:
  - networking
  - wireshark
  - lab
  - dns
  - application-layer
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Analyzing DNS

> [!info]+ Key idea
>
> DNS translates a human-readable name into an IP address, usually with one small UDP query and one small UDP response. Wireshark shows the transaction ID, flags, question, and answer records, so you can watch the translation happen field by field.

## Objective

By the end of this lab you will capture a DNS lookup, identify the query and response, and read the question and answer sections. You will explain how the transaction ID and flags tie a response to its request.

## Prerequisites

Read these theory notes first:

- [[DNS]] — the full protocol explanation, including record types and message format.
- [[DNS-Services]] — how DNS is deployed as a network service.
- [[Application-Layer]] — why DNS is an application-layer protocol.
- [[UDP]] — DNS normally uses UDP on port 53.
- [[TCP]] — DNS also uses TCP for large responses and zone transfers.

You should also be able to start a capture from [[Capturing-Network-Traffic]].

## Lab Environment

Use your own computer or a personal VM on your own network. The lab performs only a normal name lookup, which is harmless.

> [!warning]+ Authorized use only
>
> Capture only on networks you own or are authorized to monitor. Other people's browsing can generate DNS queries on a shared network, so keep the capture short and use your own isolated network where possible.

## Step-by-Step Procedure

1. Open a terminal. On Windows the `nslookup` command is built in. On Linux or macOS use `dig` if installed, otherwise `nslookup`.
2. In Wireshark, open Capture → Options, set the capture filter to `port 53`, and click Start. Using `port 53` instead of `udp port 53` also catches the less common TCP-based DNS traffic.
3. Run a lookup in the terminal, for example `nslookup example.com` or `dig example.com`. Press Enter and wait for the answer.
4. Stop the capture.
5. In the display filter bar type `dns` and press Enter. Confirm that the rows you see are the query and response from your lookup, plus possibly a few from background services.
6. Select the query. In the packet details pane expand "Domain Name System (query)".
7. Expand "Flags". Find the transaction ID, and confirm that the QR bit is 0 (query) and the RD bit (recursion desired) is 1.
8. Expand "Queries". Read the name, for example `example.com`, the type `A`, and the class `IN` (internet).
9. Select the response. Confirm the same transaction ID, then find the answer section with its name, type, time to live, and address.
10. Compare the UDP source and destination ports in the two frames. The query goes from a random high port to port 53; the response goes from port 53 back to that high port.
11. Save the capture as `dns-lab.pcapng`.

The query and response flow is shown below.

```mermaid
sequenceDiagram
    participant C as Your machine
    participant R as DNS resolver (192.168.1.1)
    C->>R: Query, UDP src=high port, dst=53<br/>ID=0x4d3a, RD=1, Q=example.com A
    Note over R: Resolver finds or forwards the answer
    R->>C: Response, UDP src=53, dst=high port<br/>ID=0x4d3a, QR=1, RA=1, Answer=A record
    Note over C: Cache the answer for the TTL
```

The matching transaction ID is what lets your machine accept the correct response even if several lookups are in flight at once.

## Commands and Filters

Commands to generate a lookup in the lab:

```bash
# Windows, Linux, and macOS
nslookup example.com

# Linux or macOS with dig installed: shorter, clearer output
dig example.com
```

`nslookup` is available almost everywhere. `dig` prints the question, answer, and authority sections in a format that is easy to compare with Wireshark.

Capture filters in BPF syntax:

```text
port 53                               # record traffic where source or destination port is 53
udp port 53                           # record only UDP DNS traffic
tcp port 53                           # record only TCP DNS traffic, such as zone transfers
host 192.168.1.1 and port 53          # record DNS traffic to or from your resolver
```

Display filters in Wireshark syntax:

```text
dns                                   # show all DNS packets
dns.flags.response == 0               # show only queries
dns.flags.response == 1               # show only responses
dns.qry.name == "example.com"         # show lookups for one name
dns.qry.type == 1                     # show A record queries
dns.qry.type == 28                    # show AAAA record queries
```

Common query type numbers are 1 for A (IPv4 address), 28 for AAAA (IPv6 address), 5 for CNAME (canonical name), 15 for MX (mail exchanger), and 2 for NS (name server). These are defined by IANA and documented in the DNS RFCs.

## Expected Observations

A typical pair of rows looks like this:

| No. | Time | Source | Destination | Protocol | Info |
|---|---|---|---|---|---|
| 1 | 0.000000 | 192.168.1.10 | 192.168.1.1 | DNS | Standard query 0x4d3a A example.com |
| 2 | 0.023114 | 192.168.1.1 | 192.168.1.10 | DNS | Standard query response 0x4d3a A example.com A 93.184.216.34 |

The exact address returned depends on the name and current DNS data, but the structure is always the same. In the query details pane you should see:

- Transaction ID such as `0x4d3a`, a random number chosen by the client.
- Flags showing `Standard query`, with `Recursion desired` set.
- Queries containing `example.com`, type `A`, class `IN`.

In the response details pane you should see the same transaction ID, `Response` in the flags, `Recursion available` set, and an answer record with a time to live in seconds and an IPv4 address. If the name is an alias you may also see a CNAME record followed by the final A record.

In the UDP section of each frame, the length field is small, often 50 to 90 bytes, and the destination port of the query is 53 while the source port is an ephemeral (temporary, randomly chosen) port such as 54321.

## Explanation of Results

The two frames are the classic DNS exchange described in [[DNS]]. Your operating system does not know the IP address for a name, so it sends a query to the resolver configured on your machine. The resolver either knows the answer from cache or asks other servers on your behalf, which is what the recursion desired and recursion available flags signal.

The transaction ID is a 16-bit value that appears in both frames. It is the reason your computer can match a response to the right outstanding question. The QR flag distinguishes queries from responses, and the response code field reports success or an error such as "no such name".

DNS normally uses UDP, as explained in [[UDP]], because a single query and response are small and a connection setup would add unnecessary delay. When a response is larger than the practical UDP limit, or when a DNS server transfers an entire zone, DNS switches to TCP on the same port 53. This is why the capture filter in this lab uses `port 53` rather than only `udp port 53`.

> [!note]+ Modern variants
>
> DNS over TLS (RFC 7858) and DNS over HTTPS (RFC 8484) encrypt DNS messages. If your machine uses them, a plain `port 53` capture may show nothing, and the encrypted queries appear as ordinary TLS or HTTPS traffic instead. The analysis in this lab assumes traditional plaintext DNS on port 53, which is still widely used on local networks.

## Learning Outcomes

- [ ] Captured a DNS query and response on an authorized network.
- [ ] Identified the transaction ID, QR and RD flags, question, and answer.
- [ ] Explained why DNS usually uses UDP port 53 and sometimes TCP.
- [ ] Used display filters to isolate queries, responses, and a specific name.
- [ ] Recognised common DNS record type numbers.

## References

- [RFC 1034: Domain Names — Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034) — the DNS architecture and resolution model.
- [RFC 1035: Domain Names — Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — message format, flags, and record types.
- [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484) — the modern encrypted variant mentioned above.
- [Wireshark Wiki: DNS](https://wiki.wireshark.org/DNS) — DNS display filters and example captures.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — capture filters and protocol inspection.
