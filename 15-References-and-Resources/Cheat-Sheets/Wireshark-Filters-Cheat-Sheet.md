---
title: Wireshark Filters Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - networking
  - wireshark
  - packet-analysis
url: https://www.wireshark.org/docs/dfref/
related_modules:
  - 01-Networking-Fundamentals/
  - 03-Network-Security/
  - 09-Digital-Forensics/
  - 15-References-and-Resources/
---

# Wireshark Filters Cheat Sheet

> [!info]+ Key idea
>
> Wireshark has two different filter languages. Capture filters decide what gets recorded and use libpcap syntax. Display filters decide what is shown from an already loaded capture and use Wireshark field names.

## 1. Topic and Purpose

A capture filter is applied before packets are written to disk. It uses the Berkeley Packet Filter syntax documented for libpcap. A display filter is applied after a capture is loaded. It can test protocol fields such as `ip.addr`, `tcp.flags`, and `http.request.method`. The two languages are not interchangeable; a display filter entered in the capture box will not work, and the reverse is also true.

The Wireshark Display Filter Reference lists a very large number of fields across thousands of protocols. At the time of verification it reported more than 328000 fields across about 3000 protocols for version 4.6.10. This scale is why a cheat sheet is useful: the learner needs the syntax rules and a small set of high-value filters, not an exhaustive list.

This sheet covers display filter syntax, common field names, comparison and logical operators, tshark equivalents, follow-stream filters, and troubleshooting. Deeper packet analysis workflows belong in `01-Networking-Fundamentals/Practical-Labs/Wireshark/` and `09-Digital-Forensics/Network-Forensics/`.

> [!note]+ Version note
>
> Field names can change between Wireshark releases. The reference page fetched on 2026-11-27 corresponds to version 4.6.10. Check the reference for your installed version.

## 2. Prerequisites

- A capture file from an authorized lab, or permission to capture on an owned interface.
- Wireshark 4.x installed. `tshark` is the command-line companion.
- Familiarity with IP, TCP, UDP, DNS, and HTTP from the other networking sheets.
- Understanding that a display filter changes the view, not the underlying capture file.

## 3. Command Summary

| Tool | Purpose | Basic syntax |
|---|---|---|
| Display filter bar | Show matching packets | `ip.addr == 192.168.56.10` |
| Capture filter box | Record only matching packets | `host 192.168.56.10` |
| `tshark -r` | Read a capture file | `tshark -r lab.pcap` |
| `tshark -Y` | Apply a display filter | `tshark -r lab.pcap -Y "dns"` |
| `tshark -f` | Apply a capture filter while capturing | `tshark -i eth0 -f "port 53"` |
| `tshark -T fields` | Extract selected fields | `tshark -r lab.pcap -T fields -e ip.src` |
| Follow TCP Stream | Reassemble one conversation | Right-click a packet, then Follow, then TCP Stream |

## 4. Syntax and Parameters

### Display filter syntax rules

A display filter is written as `field operator value`. Field names are lowercase and may include dots. String values are usually written without quotes unless they contain special characters. Numeric values use decimal, hexadecimal with `0x`, or dotted decimal for addresses.

| Operator | Meaning | Example |
|---|---|---|
| `==` | Equal | `ip.src == 192.168.56.10` |
| `!=` | Not equal | `tcp.port != 80` |
| `>` | Greater than | `frame.len > 1000` |
| `<` | Less than | `frame.len < 100` |
| `>=`, `<=` | Greater or equal, less or equal | `ip.ttl <= 64` |
| `and` | Both conditions true | `ip.src == 192.168.56.10 and tcp` |
| `or` | Either condition true | `dns or http` |
| `not` | Negation | `not arp` |
| `contains` | Substring match in a string field | `http.user_agent contains "curl"` |
| `matches` | Regular expression match | `http.host matches "example"` |
| `in` | Membership in a set | `tcp.port in {80 443 8080}` |

Parentheses control grouping. A common mistake is to write `ip.addr == A and ip.addr == B`, expecting packets between A and B. Because `ip.addr` matches both source and destination, that expression requires both addresses to appear in both fields and usually returns nothing. Use `ip.src == A and ip.dst == B` or the `ip.addr == A && ip.addr == B` pattern only when direction does not matter.

### High-value display fields

| Field | Meaning |
|---|---|
| `frame.len` | Total frame length |
| `frame.time` | Capture timestamp |
| `eth.src`, `eth.dst` | Ethernet MAC addresses |
| `ip.src`, `ip.dst`, `ip.addr` | IPv4 addresses |
| `ip.ttl`, `ip.flags.df`, `ip.frag_offset` | TTL, DF flag, fragment offset |
| `ipv6.src`, `ipv6.dst` | IPv6 addresses |
| `tcp.srcport`, `tcp.dstport`, `tcp.port` | TCP ports |
| `tcp.flags.syn`, `tcp.flags.ack`, `tcp.flags.reset`, `tcp.flags.fin` | TCP control bits |
| `tcp.seq`, `tcp.ack`, `tcp.window_size` | Sequence, acknowledgement, window |
| `udp.srcport`, `udp.dstport` | UDP ports |
| `dns.qry.name`, `dns.a`, `dns.resp.type` | DNS query name and answers |
| `http.request.method`, `http.host`, `http.response.code` | HTTP fields |
| `tls.handshake.type`, `tls.handshake.version` | TLS handshake fields |

### Capture filters

Capture filters use libpcap primitives such as `host`, `src host`, `dst host`, `net`, `port`, `src port`, `dst port`, `ether host`, `icmp`, `tcp`, and `udp`. They combine with `and`, `or`, and `not`. For example, `tcp port 443 and host 192.168.56.10` records only TLS traffic for one lab host.

### `tshark`

`tshark` is the command-line version of Wireshark. `-r` reads a file. `-i` selects an interface for live capture. `-Y` applies a display filter. `-f` applies a capture filter. `-c` limits the number of packets. `-T fields` with `-e` extracts named fields, which is useful for reports. `-w` writes packets to a file.

```bash
tshark -r lab.pcap -Y "dns && dns.qry.name contains \"example\"" -T fields -e frame.number -e dns.qry.name
```

Quoting matters. The outer double quotes protect the filter from the shell; escaped inner quotes protect the string value.

## 5. Practical Examples

### Example 1 — Show traffic for one lab host

```text
ip.addr == 192.168.56.10
```

This shows packets where either source or destination is the lab host. It is the most common starting filter.

### Example 2 — Show the TCP handshake

```text
tcp.flags.syn == 1 and tcp.flags.ack == 0
```

This shows SYN packets without ACK, which are the first packet of each connection attempt. Add `and ip.dst == 192.168.56.10` to limit to attempts toward the lab server.

### Example 3 — Show DNS queries and responses

```text
dns
```

Refine with `dns.qry.name contains "example"` to find queries for a synthetic domain. Use `dns.flags.response == 1` for responses only.

### Example 4 — Show HTTP requests

```text
http.request
```

The field `http.request` is a generated convenience field. For a specific method use `http.request.method == "GET"`. For a specific status code use `http.response.code == 404`.

### Example 5 — Show suspiciously small TTL

```text
ip.ttl < 32
```

On a local lab where hosts normally start with TTL 64 or 128, a very low value may indicate a long path or a manipulated packet. Treat this as an observation, not proof of an attack.

### Example 6 — Follow a TCP conversation

1. Right-click a TCP packet in the packet list.
2. Select Follow, then TCP Stream.
3. Read reassembled request and response text in the new window.
4. Close the stream and return to the filtered packet list. Wireshark applies a filter for that stream automatically.

The resulting filter resembles `tcp.stream eq 3`. The number is local to the capture.

### Example 7 — Export fields with tshark

```bash
tshark -r lab.pcap -Y "http.request" -T fields -e frame.time -e ip.src -e http.host -e http.request.uri
```

This produces tab-separated rows suitable for a lab report. The output is illustrative and was not generated here.

## 6. Output Format

Illustrative `tshark -T fields` output:

```text
Nov 27, 2026 10:01:02.123456  192.168.56.10  lab.example  /index.html
Nov 27, 2026 10:01:03.004321  192.168.56.10  lab.example  /api/items
```

Fields appear in the order given by `-e`, separated by tabs. Empty fields produce empty columns. All addresses and names are synthetic.

An illustrative Wireshark display filter status is a green background for a valid filter and a red background for an invalid one. The status bar explains the parse error.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| Red filter bar | Syntax error or unknown field | Check the field name in the Display Filter Reference |
| Filter returns no packets | Field not present in the capture | First filter on the protocol, for example `dns` |
| `ip.addr == A and ip.addr == B` returns nothing | Both addresses required in both fields | Use `ip.src` and `ip.dst` |
| Capture filter does not work in display box | Two different filter languages | Enter capture filters in the capture dialog |
| `tcp.flags.syn` shows false positives | Retransmissions also set SYN | Add `tcp.flags.ack == 0` and inspect sequence numbers |
| `tshark` prints nothing | Wrong `-Y` filter or empty capture | Run `tshark -r lab.pcap` first |
| Quoting error in shell | Nested quotes not escaped | Use single quotes around the whole filter |
| Field name missing | Version difference | Check the reference for the installed version |

## 8. Troubleshooting

1. Start with a broad protocol filter such as `tcp`, `udp`, `dns`, or `http`.
2. Add address constraints with `ip.addr` or `ip.src` and `ip.dst`.
3. Add port constraints with `tcp.port` or `udp.port`.
4. Add field-level constraints only after the broader filters show packets.
5. Use parentheses when combining `and` and `or`.
6. Check the filter background colour in the graphical interface.
7. In `tshark`, test the same filter with `-Y` on a small capture.
8. Right-click a field in the packet details pane and choose Prepare as Filter to let Wireshark write the correct field name.
9. Save the final filter with the capture notes for repeatability.

## 9. Security Considerations

- Capture only on networks you own or are authorized to monitor. Passive capture can still expose credentials in plaintext protocols.
- Wireshark can reassemble streams and display cleartext content. Store captures securely and delete them when the lab ends.
- Do not publish captures containing real addresses, cookies, tokens, or personal data.
- A filter that shows no results is not evidence that traffic did not occur; it may be a wrong filter or a capture issue.
- Follow_stream output is data from the capture, not a trustworthy transcript of identity.
- Encryption hides application fields, so `http` filters will not match HTTPS payloads. Use `tls` field names instead.
- Preserve evidence integrity with hashes and chain-of-custody notes when a capture may be used formally.

## 10. Related Notes

- [[tcpdump-Cheat-Sheet]] — command-line capture with libpcap filters.
- [[TCP-IP-Cheat-Sheet]] — header fields visible in captures.
- [[DNS-Cheat-Sheet]] — DNS record types.
- [[HTTP-HTTPS-Cheat-Sheet]] — request and response structure.
- [[TLS-Cheat-Sheet]] — TLS handshake fields.

## 11. Capture and Display Workflow

A good analysis session follows a fixed order. First decide what question the capture must answer. Second, choose a capture filter that records enough data without overwhelming the disk. Third, capture with a packet limit or a time limit in a lab. Fourth, apply broad display filters and narrow gradually. Fifth, save the final filter and the conclusions together.

A capture filter that is too narrow removes the evidence needed to answer the question. A capture filter that is too broad creates a large file and may expose unrelated traffic. On a personal lab network, a filter such as `host 192.168.56.10` is a reasonable starting point. On a shared network, capture only with authorization and prefer a small, explicit scope.

Display filters are non-destructive. A wrong display filter changes only the view. Use this to experiment freely. Left-click a field in the packet details pane and choose Apply as Column to add it to the packet list; choose Prepare as Filter to generate a correct expression automatically. These graphical actions reduce typographical errors.

`tshark` is useful when the same analysis must be repeated. Save the working filters in a small script or a note, and record the Wireshark version. A field name that works in one release may be renamed in another, so a filter note without a version is only partly reproducible.

## References

- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Fetched 2026-11-27. Confirmed the field-based syntax and the scale of the field list.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [tshark manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [pcap-filter manual page](https://man7.org/linux/man-pages/man7/pcap-filter.7.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [tcpdump(8) manual page](https://man7.org/linux/man-pages/man8/tcpdump.8.html) — Linux man-pages project. Fetched 2026-11-27.
