---
title: Applying Display Filters
aliases:
  - Wireshark Display Filters
  - Display Filter Syntax Lab
  - Filtering Packet Lists
tags:
  - networking
  - wireshark
  - lab
  - filters
status: completed
created: 2026-11-23
updated: 2026-11-23
---

# Applying Display Filters

> [!info]+ Key idea
>
> A display filter hides rows you do not want to see without changing the captured data. It uses field names, comparison operators, and logical operators, and it can be edited as many times as you like because it runs after the capture.

## Objective

By the end of this lab you will build display filters from field names and operators, use autocomplete and the expression editor, and avoid the common mistakes that make filters return too much or nothing at all.

## Prerequisites

Read these theory notes first:

- [[TCP]] and [[UDP]] — the transport fields you will filter on.
- [[IP]] — the address and protocol fields in the network layer.
- [[DNS]], [[HTTP]], and [[ARP]] — protocols with useful filter fields.
- [[Ports-and-Port-Numbers]] — the port values used in filters.

You should also have a saved capture from earlier labs, such as `ethernet-lab.pcapng` or a fresh mixed capture.

## Lab Environment

Use your own machine and a capture you made yourself in an earlier lab. No new traffic is required.

> [!warning]+ Authorized use only
>
> Work with captures you made on networks you own or are authorized to monitor. Display filters change only your local view; they never affect other machines or the packets already recorded in the file.

## Step-by-Step Procedure

1. Open Wireshark and load a saved mixed capture with File → Open.
2. Click inside the display filter bar, just below the toolbar. Type `tcp` and press Enter. The packet list now shows only TCP rows and the status bar reports how many packets are displayed out of the total.
3. Notice the colour of the filter bar background. Green means the filter is valid; red means there is a syntax error. Click the red or green indicator to see a menu of recent filters and saved filters.
4. Try `tcp.flags.syn==1 && tcp.flags.ack==0`. Watch the autocomplete menu as you type; it suggests field names and reduces typos.
5. Press the clear button (the small x at the right of the filter bar) to remove the filter. Confirm that all packets reappear. This proves the display filter is non-destructive.
6. Open the expression editor by clicking the button with the book and expression icon next to the filter bar, or press Ctrl+E. Browse the field tree, select a field such as `ip.addr`, choose a relation and a value, and click OK to build a filter automatically.
7. Use `ip.addr==192.168.1.10` and then `ip.src==192.168.1.10`. Compare the results and confirm that `ip.addr` matches both directions.
8. Save a useful filter by typing it, clicking the red or green indicator, and choosing "Save this filter". Give it a name such as `Handshake Only` so it appears in the drop-down later.
9. Try a content search with `frame contains "example"`. This checks the raw bytes of each frame for the text.
10. Finish with a compound filter such as `tcp.port==443 && ip.addr==192.168.1.10 && tcp.flags.syn==1`.
11. Save nothing new; the capture file is unchanged by any of these steps.

How a display filter is applied is shown below.

```mermaid
flowchart TD
    A[Capture file contains all packets] --> B[Type filter in display filter bar]
    B --> C{Is syntax valid?}
    C -->|No| D[Bar turns red, packet list unchanged]
    C -->|Yes| E[Wireshark evaluates each frame]
    E --> F[Matching rows shown, others hidden]
    F --> G[Filter can be cleared at any time]
```

## Commands and Filters

Comparison and logical operators in Wireshark syntax:

```text
ip.addr==192.168.1.10                 # equality
ip.ttl>10                             # greater than
http.response.code!=200               # not equal to
tcp && ip.addr==192.168.1.10          # both conditions, written with &&
tcp or udp                            # either condition, "or" also works
not arp                               # negation, "!" also works
frame contains "example"              # raw byte text search
dns.qry.name matches "^[a-z]+\.com$" # regular expression match
```

Protocol and field filters:

```text
arp                                   # all ARP frames
dns                                   # all DNS packets
http                                  # all decoded HTTP packets
tls                                   # all TLS packets
udp                                   # all UDP datagrams
tcp.flags.syn==1 && tcp.flags.ack==0  # TCP SYN only
tcp.stream eq 0                       # one TCP conversation
tcp.port==80 || udp.port==53          # web or DNS traffic
ip.addr==192.168.1.10 && !icmp        # one host, excluding ping traffic
```

Each field name comes from the protocol hierarchy in the packet details pane. A useful trick is to right-click a field there and choose "Prepare as Filter", then "Selected", which inserts the correct field name for you.

> [!note]+ Capture filters are different
>
> A capture filter uses libpcap/BPF syntax and is set in Capture → Options before recording. It permanently decides which packets are stored. A display filter uses the syntax in this lab and only changes the view. See [[Applying-Capture-Filters]] for the other syntax.

## Expected Observations

With `tcp` applied, the status bar at the bottom shows something like "Displaying: 143 of 612 packets (23.4%)". Other protocols disappear from the list but remain in the file. Clearing the filter restores the original count.

With `tcp.flags.syn==1 && tcp.flags.ack==0`, only the opening SYN frames of TCP connections remain. Their Info column shows `[SYN]`. This is the filter you used in [[Analyzing-TCP-Three-Way-Handshake]].

With `ip.addr==192.168.1.10` you see traffic in both directions, including frames where that address is the source and frames where it is the destination. Switching to `ip.src==192.168.1.10` removes the replies. This is the single most common surprise for beginners.

A filter with a typo, such as `ip.adddr==192.168.1.10`, turns the bar red and shows an error message explaining that the field does not exist. The packet list keeps showing the previous result until you fix it or clear it.

If a valid filter shows no packets, the field may not exist in that capture. For example, `http` returns nothing in a capture that contains only DNS and ARP traffic.

## Explanation of Results

Wireshark evaluates a display filter against every frame in the loaded capture. Each protocol dissector publishes its fields, such as `ip.src`, `tcp.flags.syn`, or `dns.qry.name`, and the filter engine compares them to the values you supply. The display filter reference linked below is the authoritative list of these fields.

The `==` operator compares a field to a value. Logical `&&` requires both conditions to be true and `||` requires either. Negation with `not` or `!` inverts a condition. Because `ip.addr` represents a field that appears twice in an IP packet, once as source and once as destination, a comparison to it succeeds if either occurrence matches. That behaviour is intentional and is documented in the Wireshark guide.

Autocomplete and the expression editor exist because remembering hundreds of field names is impractical. Right-clicking a decoded field and choosing "Prepare as Filter" is often the fastest and safest route, because it uses the exact name from the capture.

> [!tip]+ Build filters incrementally
>
> Start with a broad protocol name such as `tcp`, then add one condition at a time. If the result becomes empty, you know exactly which condition was too restrictive. This is faster than debugging a long filter written all at once.

## Learning Outcomes

- [ ] Applied display filters and confirmed they do not change the capture file.
- [ ] Used comparison and logical operators correctly.
- [ ] Used autocomplete and the expression editor to build a filter.
- [ ] Explained why `ip.addr` matches both source and destination.
- [ ] Recognised valid, invalid, and empty filter results.

## References

- [Wireshark User Guide: Filtering Packets](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) — official display filter syntax and behaviour.
- [Wireshark Wiki: DisplayFilters](https://wiki.wireshark.org/DisplayFilters) — examples and common pitfalls.
- [Wireshark display filter reference](https://www.wireshark.org/docs/dfref/) — complete list of fields and value ranges.
- [Wireshark man page: wireshark](https://www.wireshark.org/docs/man-pages/wireshark.html) — command-line display filter option.
- [Wireshark Wiki: CaptureFilters](https://wiki.wireshark.org/CaptureFilters) — comparison with the other filter language.
