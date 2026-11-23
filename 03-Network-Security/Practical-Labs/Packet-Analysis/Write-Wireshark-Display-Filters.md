---
title: Writing Wireshark Display Filters
aliases:
  - Display Filters Lab
  - Wireshark Filters Lab
  - Filter Syntax Lab
tags:
  - network-security
  - packet-analysis
  - wireshark
  - filters
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Writing Wireshark Display Filters

> [!info]+ Key idea
>
> A Wireshark display filter is an expression that hides packets you are not interested in without changing the capture file. Learning the field names, comparison operators, and logical operators turns a huge capture into a focused set of evidence.

## Title

Writing and Testing Wireshark Display Filters on a Prepared Lab Capture

## Objective

You will learn the syntax of Wireshark display filters, build expressions for Ethernet, ARP, IP, TCP, UDP, ICMP, DNS, DHCP, and TLS fields, and test each one against a prepared PCAP. You will also compare display filters with capture filters and explain when each is appropriate.

## Difficulty

Beginner to Intermediate.

## Learning Outcomes

- [ ] Explain the difference between capture filters and display filters.
- [ ] Build valid display filters using field names, comparison operators, and logical operators.
- [ ] Use `contains`, `matches`, and length functions for targeted searches.
- [ ] Filter by protocol, address, port, flag, and string values.
- [ ] Save useful filters and create a colouring rule.
- [ ] Verify each filter against a prepared capture and clean up afterwards.

## Prerequisites

- The earlier packet analysis labs in this directory, which introduced individual filters.
- [[OSI-Model]] and [[IP]] — to understand where each field lives.
- Basic familiarity with regular expressions is helpful but not required.

## Required Tools

| Tool | Purpose | Assumption |
|---|---|---|
| Wireshark 4.x | Enter and test display filters | Installed on the analysis VM |
| `tshark` | Test the same filters from the command line | From the `wireshark` package |
| Prepared PCAP | `filters-practice.pcapng` with a mix of protocols | On the analysis VM |

## Lab Environment

Use one analysis VM with a single prepared capture that contains Ethernet, ARP, IPv4, TCP, UDP, ICMP, DNS, DHCP, and TLS traffic generated previously in this lab network. Everything is offline: no capture is taken from a live interface and no traffic is generated. Take a snapshot and use `labuser` / `Lab-Only-Password-123`.

> [!warning]+ Authorized use only
>
> Work only with the prepared PCAP on your own analysis VM. Never scan public IPs, never intercept third-party traffic, never bridge the lab to production, and never use these filters to target systems you do not own. Display filtering is read-only and safe to repeat.

## Network Topology

```mermaid
flowchart LR
    P["Prepared PCAP<br/>filters-practice.pcapng"]
    A["Analysis VM 192.168.56.10<br/>Wireshark"]
    F["Filter bar<br/>enter expression"]
    V["Packet list<br/>matching rows only"]
    T["tshark -Y<br/>same expression on CLI"]
    P --> A
    A --> F
    F --> V
    F --> T
```

The same expression works in the Wireshark filter bar and in `tshark -Y`, which is why practising in the GUI also builds command-line skill.

## IP Addressing Plan

| Device | Role | IP address | Example MAC address | Notes |
|---|---|---|---|---|
| Lab router | Gateway (lab only) | 192.168.56.1 | 02:00:00:00:00:01 | No upstream link |
| Analysis VM | Offline analysis host | 192.168.56.10 | 02:00:00:00:00:0A | Reads the prepared file |
| Client VM | Client in prepared traffic | 192.168.56.20 | 02:00:00:00:00:14 | labuser |
| Server VM | Server in prepared traffic | 192.168.56.30 | 02:00:00:00:00:1E | labuser |
| Lab network | Isolated segment | 192.168.56.0/24 | — | Host-only, never bridged |

All addresses in the prepared capture are from the lab range.

## Safety Requirements

- Use only the prepared PCAP on the isolated analysis VM.
- Snapshot the VM before the lab; restore during cleanup.
- Use only `labuser` / `Lab-Only-Password-123`.
- Never scan public IPs, never intercept third-party traffic, never bridge the lab to production.
- Remember that display filters change only the view; a capture filter discards data permanently, so prefer display filters during investigation.

## Initial Configuration

1. Start the analysis VM and copy `filters-practice.pcapng` into `~/lab-captures/`.
2. Verify the file with `capinfos ~/lab-captures/filters-practice.pcapng`.
3. Open it in Wireshark and note the total packet count shown in the status bar.
4. Confirm `tshark` can read the same file: `tshark -r ~/lab-captures/filters-practice.pcapng -c 3`.
5. Open the filter bar and type `ip`; press Enter and confirm the bar turns green (valid) and red (invalid) as you change the expression.

## Step-by-Step Procedure

1. Enter `arp` and confirm only ARP frames remain; clear with the filter bar's clear button.
2. Enter `ip.addr == 192.168.56.20` and confirm frames to or from the client.
3. Enter `ip.src == 192.168.56.20 && ip.dst == 192.168.56.30` and confirm the result is a subset of step 2.
4. Enter `tcp.flags.syn == 1 && tcp.flags.ack == 0` and confirm only initial SYN segments appear.
5. Enter `udp.port == 53 || tcp.port == 53` and confirm DNS traffic over both transports.
6. Enter `icmp.type == 8 || icmp.type == 0` and confirm echo traffic only.
7. Enter `dns.qry.name contains "lab.local"` and confirm matching DNS queries.
8. Enter `http.request.method matches "^(GET|POST)$"` and note that regular expressions require the `matches` operator.
9. Enter `frame.len > 200 && ip` and confirm large IP frames only.
10. Save a custom filter named Lab TCP SYN from the filter bar's Save button, and create a colouring rule for `tcp.flags.reset == 1`.
11. Reproduce steps 3 and 4 with `tshark -Y` on the command line and compare counts.

## Commands

```bash
# Test a display filter from the command line
tshark -r ~/lab-captures/filters-practice.pcapng -Y "ip.addr == 192.168.56.20"

# Print only selected fields for SYN segments
tshark -r ~/lab-captures/filters-practice.pcapng \
  -Y "tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields \
  -e frame.number -e ip.src -e tcp.dstport

# Use the matches operator with a regular expression
tshark -r ~/lab-captures/filters-practice.pcapng \
  -Y "dns.qry.name matches \"lab\\.local$\""

# Combine length and protocol conditions
tshark -r ~/lab-captures/filters-practice.pcapng \
  -Y "ip && frame.len > 200" | wc -l
```

Purpose and syntax:

- `tshark -r <file>` reads the prepared capture; `-Y "<expression>"` applies the display filter; `-T fields -e <field>` prints only chosen fields.
- `&&` means AND, `||` means OR, `!` means NOT. The words `and`, `or`, and `not` are also accepted.
- `==` tests equality, `!=` inequality, `>` and `<` compare numbers, and `>=` / `<=` compare inclusively.
- `contains` tests whether a string or byte sequence appears anywhere; `matches` applies a regular expression and is slower.
- Privileges: all commands read a file and need none.
- Expected errors: `tshark: "foo" is not a valid field` means the field name is wrong; a red filter bar in Wireshark means a syntax error; an empty result with a green bar means the expression is valid but matches nothing.
- Verification: the Wireshark status bar shows `Showing n of N packets`, which should match the `tshark -Y ... | wc -l` count (allowing for Wireshark's display of the same file).

```text
# Capture filters (BPF) - decided before storage, cannot be undone
host 192.168.56.20            # traffic to or from one lab address
tcp port 8000                 # TCP traffic on one port
arp                           # ARP frames only

# Display filters (Wireshark) - decided after capture, fully reversible
ip.addr == 192.168.56.20                    # either source or destination
ip.src == 192.168.56.20 && ip.dst == 192.168.56.30
tcp.flags.syn == 1 && tcp.flags.ack == 0    # SYN only
udp.port == 53 || tcp.port == 53            # DNS over either transport
icmp.type == 8 || icmp.type == 0            # echo request or reply
dns.qry.name contains "lab.local"
frame.len > 200 && ip
http.request.method matches "^(GET|POST)$"
tls.handshake.extensions_server_name == "lab.local"
dhcp.option.dhcp == 2                       # DHCP Offer
```

The two languages are different: a capture filter uses BPF syntax and runs inside libpcap before packets are saved; a display filter uses Wireshark's field names and runs when you view the file. Confusing them is a common mistake.

## Scripts

This Bash script runs a set of display filters against the prepared capture and prints a count for each, giving a quick regression check of your filter syntax.

```bash
#!/usr/bin/env bash
# Check a list of display filters against the prepared lab capture.
set -euo pipefail
FILE="$HOME/lab-captures/filters-practice.pcapng"

filters=(
  "arp"
  "ip.addr == 192.168.56.20"
  "tcp.flags.syn == 1 && tcp.flags.ack == 0"
  "udp.port == 53 || tcp.port == 53"
  "icmp.type == 8 || icmp.type == 0"
  "dns.qry.name contains \"lab.local\""
)

for f in "${filters[@]}"; do
  n=$(tshark -r "$FILE" -Y "$f" | wc -l)
  printf '%-55s %s\n' "$f" "$n"
done
```

Explanation: the array holds each expression as a quoted string; `tshark -Y "$f"` applies it and `wc -l` counts matching frames; `printf` aligns the output. Run with `bash filter_check.sh`. If a filter is invalid, `tshark` prints an error and `set -e` stops the script, which helps you catch typos. A result of zero is valid but means no match in this particular file.

## Expected Output

Illustrative results from the script, showing that each filter parsed and matched something:

| Filter | Illustrative matches |
|---|---|
| `arp` | 28 |
| `ip.addr == 192.168.56.20` | 312 |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | 14 |
| `udp.port == 53 \|\| tcp.port == 53` | 36 |
| `icmp.type == 8 \|\| icmp.type == 0` | 20 |
| `dns.qry.name contains "lab.local"` | 18 |

The exact counts depend on the prepared file; what matters is that every expression is valid (green bar) and that combining conditions narrows the result as expected.

## Packet-Level Explanation

Display filters reference names that map directly to decoded header fields. The table below lists real fields from the protocols used in this lab and the header each one comes from.

| Display filter field | Protocol | Source header or structure | Meaning |
|---|---|---|---|
| `eth.src`, `eth.dst` | Ethernet | Ethernet frame | Source and destination MAC addresses |
| `eth.type` | Ethernet | Ethernet frame | EtherType identifying the payload protocol |
| `arp.opcode` | ARP | ARP message | 1 request, 2 reply (RFC 826) |
| `arp.src.proto_ipv4` | ARP | ARP message | Sender protocol (IPv4) address |
| `ip.src`, `ip.dst` | IPv4 | IP header | Source and destination addresses (RFC 791) |
| `ip.ttl` | IPv4 | IP header | Time to Live |
| `ip.proto` | IPv4 | IP header | Protocol number: 6 TCP, 17 UDP, 1 ICMP |
| `tcp.srcport`, `tcp.dstport` | TCP | TCP header | Port numbers (RFC 793) |
| `tcp.seq`, `tcp.ack` | TCP | TCP header | Sequence and acknowledgment numbers |
| `tcp.flags.syn`, `tcp.flags.ack`, `tcp.flags.reset` | TCP | TCP flags field | Individual flag bits |
| `udp.srcport`, `udp.dstport` | UDP | UDP header | Port numbers (RFC 768) |
| `udp.length` | UDP | UDP header | Datagram length including header |
| `icmp.type`, `icmp.code` | ICMP | ICMP header | Message type and code (RFC 792) |
| `dns.qry.name` | DNS | DNS question section | Queried name (RFC 1035) |
| `dns.flags.rcode` | DNS | DNS header | Response code, e.g. 3 = NXDOMAIN |
| `dhcp.option.dhcp` | DHCP | DHCP options | Message type: 1 Discover, 2 Offer, 5 ACK |
| `tls.handshake.type` | TLS | TLS handshake | 1 ClientHello, 2 ServerHello, 20 Finished |
| `frame.len` | Wireshark | Frame metadata | Total captured frame length in bytes |

Reading this table alongside the earlier protocol labs shows that a filter name is simply a path to a decoded field. Once you know the header, the filter name is predictable.

A defender expects filters to be narrow and specific: an address plus a port plus a flag, for example, rather than a broad protocol name. Narrow filters reduce false leads and make counts meaningful.

## Security Analysis

Display filters are read-only, so they are safe to experiment with and form the basis of reproducible investigations. The risk is interpretive: a filter that looks correct can silently exclude relevant packets, for example using `ip.addr == X && ip.addr == Y` with AND when you meant OR. Always check the `Showing n of N` count and cross-verify important results with `tshark` or a second filter. Capture filters carry more risk because discarding packets cannot be undone, so use broad capture filters and narrow display filters during an investigation.

## Verification

1. Confirm the filter bar turns green for every expression in the Commands section and red for a deliberate typo such as `ip.adrr == 192.168.56.20`.
2. Confirm `ip.addr == 192.168.56.20 && ip.dst == 192.168.56.30` is a subset of `ip.addr == 192.168.56.20`.
3. Run the Bash script and confirm each filter produces a count without errors.
4. Confirm the saved filter appears in Wireshark's filter drop-down after you save it.
5. Confirm the colouring rule highlights RST frames and no others.

## Troubleshooting

- Filter bar is red: check field spelling and operator syntax; `ip.addr == 192.168.56.20` needs a full address, not a hostname.
- Filter matches nothing: the field may not exist in this capture (for example TLS in a file with no TLS); check with the Display Filter Reference.
- `matches` produces an error: regular expressions require a recent Wireshark build; use `contains` for simple substring checks.
- `&&` is rejected in the shell: quote the expression in `tshark -Y "..."` so the shell does not interpret it.
- `ip.addr == X && ip.addr == Y` matches nothing: one packet cannot have a single address field equal to two values; use `||` for either endpoint.

## Cleanup

1. Clear the display filter in Wireshark and close the prepared capture.
2. Remove the temporary script if you do not want to keep it: `rm ~/filter_check.sh`.
3. If you created a colouring rule only for this lab, delete it in Edit → Preferences → Coloring Rules.
4. Restore the analysis VM to the pre-lab snapshot.
5. Confirm no capture process is running with `pgrep -a tshark`.

## Questions

1. Why is a display filter reversible but a capture filter not?
2. What is the difference between `contains` and `matches`?
3. Why does `ip.addr == A && ip.addr == B` match no packets?
4. Which field would you use to isolate only SYN segments with no ACK?
5. How can you confirm that a valid filter has not accidentally hidden all relevant packets?

## References

- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark User Guide: Filtering Packets](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) — Wireshark Team, current 4.x, Accessed 2026-11-23.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Team, current, Accessed 2026-11-23.
- [Wireshark Wiki: CaptureFilters](https://wiki.wireshark.org/CaptureFilters) — Wireshark community, current, Accessed 2026-11-23.
- [RFC 791: Internet Protocol](https://www.rfc-editor.org/rfc/rfc791) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
- [RFC 793: Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793) — J. Postel, IETF, September 1981, Accessed 2026-11-23.
