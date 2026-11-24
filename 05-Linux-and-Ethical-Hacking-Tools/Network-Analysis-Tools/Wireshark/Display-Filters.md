---
title: Display Filters
aliases:
  - Wireshark Display Filters
  - Display Filter Syntax
  - Wireshark Filter Expressions
tags:
  - wireshark
  - tools
  - filters
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Display Filters

> [!info]+ Key idea
>
> A display filter is an expression evaluated against the decoded protocol fields of each packet, after capture. It hides rows without changing the file, it can be edited endlessly, and it can test thousands of named fields such as `dns.qry.name` or `http.request.method` that a kernel capture filter cannot see.

## Introduction

Display filters are the main way you navigate a capture. They use a language owned by Wireshark and shared by every front end, including TShark. A valid filter turns the filter bar green and reduces the packet list to matching rows. An invalid filter turns it red and leaves the previous result in place.

The language has grown with Wireshark since the Ethereal days. It now covers more than three hundred thousand fields across thousands of protocols, as the online Display Filter Reference reports. You do not need to memorise them. You need to understand the grammar, know how to discover field names, and practise explaining why a packet matched.

> [!warning]+ Authorized use only
>
> Apply display filters to prepared captures or to traffic generated in your own lab. Filtering never alters packets on the network or in the file, but the content you reveal can still be sensitive, so handle capture files carefully.

## Capture Filters versus Display Filters

This distinction appears in every Wireshark note because it is foundational.

| Question | Capture filter | Display filter |
|---|---|---|
| Which syntax | libpcap or BPF | Wireshark display filter language |
| Where it runs | Kernel, before recording | Wireshark, after recording |
| Typical option | `-f` | `-Y` |
| Can select `dns.qry.name` | No | Yes |
| Can be undone | No | Yes |
| Effect on file size | Reduces it | None |
| Example | `tcp port 53` | `dns.qry.name contains "lab"` |

A capture filter asks "should I record this frame". A display filter asks "should I show this already-recorded packet". See [[Capture-Filters]] for the first language.

```mermaid
flowchart TD
    A["Prepared capture file"] --> B["Type expression in filter bar"]
    B --> C{"Syntax valid?"}
    C -->|No| D["Bar turns red, list unchanged"]
    C -->|Yes| E["Evaluate each packet against decoded fields"]
    E --> F["Matching rows shown"]
    F --> G["Expression can be cleared or changed"]
```

## The Grammar in Five Parts

A display filter expression combines field names, values, comparison operators, logical operators, and functions.

Field names are the abbreviations shown in the protocol tree, such as `ip.src`, `tcp.flags.syn`, `dns.response_in`, or `frame.len`. The definitive list is available through the Display Filter Reference website, inside the GUI expression editor, and from `tshark -G fields`.

Comparison operators can be written in C-like or word form: `==` or `eq`, `!=` or `ne`, `>` or `gt`, `<` or `lt`, `>=` or `ge`, `<=` or `le`. Strings are written in double quotes, and byte arrays use colon-separated hexadecimal such as `ff:ff:ff:ff:ff:ff`.

Logical operators are `and` or `&&`, `or` or `||`, `not` or `!`, and `xor` or `^^`. Parentheses control grouping, and explicit parentheses are strongly recommended.

```text
ip.addr == 192.168.56.10
tcp.flags.syn == 1 and tcp.flags.ack == 0
dns.qry.name contains "lab"
http.response.code >= 400
not arp
tcp.port in {80, 443, 8080}
frame contains "GET"
dns.qry.name matches "(?i).*example\\.lab$"
```

Two search operators deserve special mention. `contains` tests whether a string or byte sequence includes a value. `matches` applies a case-insensitive Perl-compatible regular expression by default; use `(?-i)` to force case sensitivity. Both are powerful but slower than exact comparisons.

The membership operator `in` tests a field against a set, which is clearer than a chain of `or` expressions. Functions include `upper`, `lower`, `len`, `string`, and `count`. The bitwise operator `&` tests flag masks, so `tcp.flags & 0x02` matches segments with the SYN bit set.

## The Existence Rule and the `ip.addr` Surprise

Every reference to a field carries an implicit existence test. The filter `ip.addr == 192.168.56.10` means "the packet has an `ip.addr` field and one of its values equals that address".

This explains the most famous beginner surprise. The field `ip.addr` appears twice in an IP packet, once as source and once as destination. A comparison with `==` succeeds if any occurrence matches. Therefore `ip.addr == 192.168.56.10` shows traffic in both directions. If you only want packets sent by that host, use `ip.src == 192.168.56.10`. If you only want packets sent to it, use `ip.dst == 192.168.56.10`.

The same rule applies to `tcp.port`, which also appears twice. The filter `tcp.port == 8000` matches packets with either source or destination port 8000. Be explicit with `tcp.srcport` or `tcp.dstport` when direction matters.

There are strict and loose equality operators for fields with multiple occurrences. `==` means any occurrence matches, while `===` means all occurrences must match. Similarly `!=` means all occurrences differ, while `!==` means at least one differs. These are rarely needed in beginner work but explain why `ip.addr != 192.168.56.10` does not behave like "exclude that host": it requires every address field in the packet to differ, which is true for most packets that do not involve it, and false for packets where either side is that host.

> [!tip]+ Discover field names from the packet itself
>
> Right-click any field in the Packet Details pane and choose Prepare as Filter, then Selected. Wireshark inserts the exact field name and value into the filter bar. This is the fastest way to avoid typos and to learn the real abbreviations.

## Realistic Examples and Why They Match

The examples below are drawn from prepared lab captures. For each one, the reason for the match is stated so you can predict results.

`tcp` matches any packet that contains the TCP protocol. It does not require a particular port.

`tcp.flags.syn == 1 and tcp.flags.ack == 0` matches the first packet of a TCP connection, the SYN. The second clause removes SYN-ACK replies, which also have the SYN bit set. This is the standard handshake filter.

`tcp.flags.reset == 1` matches connection resets. It is useful when investigating why a lab connection failed.

`tcp.analysis.retransmission` matches segments that Wireshark's TCP analysis has marked as retransmissions. This field is added by the analyser rather than read directly from the header, and is covered in [[TCP-Retransmissions-Wireshark]].

`udp.port == 53` matches UDP packets with source or destination port 53. Because both DNS queries and responses use this port on one side, the filter captures both. To see only queries, add `dns.flags.response == 0`.

`dns.flags.response == 0` matches DNS queries. The `dns.flags.response` field is zero for a query and one for a response. It is decoded from the flags section of the DNS header.

`dns.qry.name contains "lab"` matches DNS queries whose name includes the text `lab`. The field is decoded from the question section of the DNS message, so it works even when name resolution in Wireshark is switched off.

`dns.resp.name == "www.lab.internal"` matches a response record with that exact name. Note that DNS names are case-insensitive in the protocol but stored as sent; use `lower()` if you need to normalise.

`http.request.method == "GET"` matches HTTP requests using GET. The field comes from the request line, which is only decoded when the TCP port is recognised as HTTP or Decode As has been applied.

`http.response.code >= 400` matches HTTP error responses. Codes 400 to 499 indicate client errors and 500 to 599 indicate server errors, so this selects all common failures.

`http contains "password"` searches the decoded HTTP protocol bytes for the text. It is broader than a named field and can find a value inside a form body. Be careful with sensitive data in captures.

`tls.handshake.type == 1` matches TLS Client Hello messages. The handshake type is a single byte in the TLS handshake header, and value 1 denotes Client Hello. See [[TLS-Analysis-Wireshark]] for the other types.

`arp.opcode == 1` matches ARP requests, while `arp.opcode == 2` matches ARP replies. The opcode is a field in the ARP header. Address resolution is covered in [[ARP-Analysis-Wireshark]].

`dhcp.option.dhcp == 5` matches DHCP ACK messages by their message-type option. The four-step exchange is described in [[DHCP-Analysis-Wireshark]].

`icmp.type == 8` matches ICMP echo requests, the packets sent by `ping`. Replies have type 0. See [[ICMP-Analysis-Wireshark]].

`ip.ttl < 64` matches IP packets with a low time to live. In a lab this can reveal traffic that crossed many routers or a host using an unusual default.

`frame.len > 1200` matches large frames. Combined with a protocol filter it can isolate large transfers.

`frame contains "GET"` searches raw frame bytes for the ASCII text. Unlike `http contains`, it does not require HTTP to be decoded, but it can match the text anywhere in the packet.

`eth.addr == 00:11:22:33:44:55` matches frames where either Ethernet address equals the given MAC. Use `eth.src` or `eth.dst` for direction.

`tcp.stream eq 0` matches all packets of the first TCP conversation in the file. Stream numbers are assigned by Wireshark, starting at zero, and are the basis of Follow TCP Stream in [[Follow-TCP-Stream]].

`ip.addr == 192.168.56.10 and not tcp.port == 22` selects traffic involving one lab host except Secure Shell. Because of the existence rule, the negation behaves as expected here only because `tcp.port` exists in the packets being excluded; non-TCP packets are removed by the first clause anyway.

```bash
# Apply several of these filters from the command line on a prepared file
tshark -r lab-mixed.pcapng -Y "tcp.flags.syn == 1 and tcp.flags.ack == 0"
tshark -r lab-mixed.pcapng -Y "dns.flags.response == 0"
tshark -r lab-mixed.pcapng -Y "http.response.code >= 400"
tshark -r lab-mixed.pcapng -Y "tcp.stream eq 0" -c 20
```

The `-Y` option takes the display filter as a single quoted argument. Without `-q`, TShark prints one summary line per matching packet.

## Building Filters in the Interface

The filter bar sits below the toolbar. As you type, autocomplete suggests field names and values. A green background means the expression compiles; a red background means it does not. Clicking the indicator at the far right opens a menu of recent filters and saved filters.

The Display Filter Expression dialog, opened with the book-and-expression button or Ctrl+E in many builds, presents a tree of protocols and fields. You select a field, choose a relation, enter a value, and the dialog writes a correct expression. This is the best tool when learning because it exposes the field database directly.

Filters can be saved with a name for reuse. Display filter macros, stored in the `dmacros` configuration file, let you define a long expression once and invoke it with a short name such as `$myfilter`. Macros are textual expansions, so they are evaluated before compiling. They are documented in the wireshark-filter manual page.

## Colouring Rules Are Filters Too

A colouring rule uses the same display filter language, but instead of hiding packets it changes their appearance in the packet list. This is useful for highlighting retransmissions or error responses while keeping all packets visible. Colouring rules are managed in the View menu and are stored per profile, as discussed in [[Profiles]].

## Prepared PCAP Exercise

Use a prepared mixed capture named `lab-mixed.pcapng` containing only traffic you generated in the lab, or generate one with the steps below.

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1` and make two requests with `curl`.
2. Generate DNS lookups for names ending in `.lab.internal` with `dig` against a lab resolver or with a local test server.
3. Capture with `tshark -i lo -a duration:20 -w lab-mixed.pcapng` while generating the traffic.
4. Apply `tcp.flags.syn == 1 and tcp.flags.ack == 0` and note how many connections were opened.
5. Apply `ip.addr == 127.0.0.1` and then `ip.src == 127.0.0.1`. Explain the difference in packet counts.
6. Apply `dns.qry.name contains "lab"` and open one matching packet to find `dns.qry.name` in the tree, confirming why it matched.
7. Apply a filter with a deliberate typo such as `ip.adddr == 127.0.0.1`. Confirm the bar turns red and the list does not change.
8. Try `frame contains "GET"` and explain that it matches raw bytes rather than a decoded field.

## Automation with Python

Display filters are the natural bridge between Wireshark and Python because TShark applies them with `-Y`. Two common output formats are CSV-style fields and JSON.

```python
"""Run a display filter with TShark and parse its CSV-style field output."""
import csv
import io
import subprocess

CAPTURE = "lab-mixed.pcapng"
FILTER = "tcp.flags.syn == 1 and tcp.flags.ack == 0"

command = [
    "tshark", "-r", CAPTURE, "-Y", FILTER,
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "ip.src", "-e", "ip.dst",
    "-e", "tcp.srcport", "-e", "tcp.dstport",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)

rows = list(csv.DictReader(io.StringIO(result.stdout)))
for row in rows:
    print(
        f"SYN in frame {row['frame.number']} from "
        f"{row['ip.src']}:{row['tcp.srcport']} to "
        f"{row['ip.dst']}:{row['tcp.dstport']}"
    )
```

The `-E header=y` option prints field names as the first line, which `csv.DictReader` uses as column keys. `-E separator=,` produces commas, and `-E quote=d` could be added to quote all values. Always parse with a CSV library rather than splitting on commas, because field values can contain commas.

JSON output preserves the nested structure of the protocol tree.

```python
"""Apply a DNS display filter and read decoded fields from TShark JSON."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-mixed.pcapng",
    "-Y", "dns.flags.response == 0",
    "-T", "json",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

for packet in packets:
    layers = packet["_source"]["layers"]
    dns = layers.get("dns", {})
    name = dns.get("dns.qry.name")
    if name:
        print(f"query name: {name}")
```

If a field is absent, `get` returns `None`, so the script is robust to packets that lack a DNS layer. This is the recommended pattern for automation because the field names come from the same database the GUI uses.

## Errors, Troubleshooting and Performance

A red filter bar means a syntax error. Read the message, which usually names the unknown field or the misplaced operator. Common causes include a typo in a field name, a missing closing parenthesis, and a string that is not quoted.

A green filter with no results is not an error. It means no packet satisfied the expression. Check whether the field exists in that capture by opening a packet and looking for the field, or by using a bare protocol filter such as `http`. Remember that a field added by analysis, such as `tcp.analysis.retransmission`, only appears when Wireshark's TCP analysis has run.

A filter that matches too much is usually missing a direction or a value. Replace `ip.addr` with `ip.src` or `ip.dst`, and replace `tcp.port` with `tcp.srcport` or `tcp.dstport`.

Performance is acceptable for learning-size captures. On files with millions of packets, prefer exact comparisons over `contains` and `matches`, apply a broad protocol filter first, and consider slicing the file with `editcap` before detailed work.

## Summary

Display filters test decoded fields after capture and can be changed freely. Learn the comparison and logical operators, remember that `ip.addr` and `tcp.port` match either direction, and always be able to say why a packet matched. Use the GUI expression editor to discover names, and carry the same expressions into TShark with `-Y` for automation.

## References

- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark DisplayFilters wiki](https://gitlab.com/wireshark/wireshark/-/wikis/DisplayFilters) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, Building Display Filter Expressions](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark CaptureFilters wiki](https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark official website](https://www.wireshark.org/) — Wireshark Foundation, current. Accessed 2026-11-25.
