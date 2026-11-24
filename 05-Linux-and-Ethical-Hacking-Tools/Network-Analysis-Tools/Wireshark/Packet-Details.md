---
title: Packet Details
aliases:
  - Wireshark Packet Details Pane
  - The Protocol Tree
tags:
  - wireshark
  - tools
  - interface
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Packet Details

> [!info]+ Key idea
>
> The Packet Details pane shows the protocol tree that Wireshark built for the selected packet. Each line is either a protocol or a typed field, and the same tree is available from TShark with `-V` and from display filters by field name. Reading this pane is the core skill of packet analysis.

## Introduction

When you select a row in the packet list, the middle pane of the Wireshark window fills with a hierarchical view of that packet. This is the Packet Details pane. Its top-level lines are the protocols Wireshark recognised, and expanding them reveals the individual fields decoded from each header.

The pane is not a static report. It is a live view of the dissection engine's output, and its context menu lets you build filters, prepare field references, colour packets, and export data. Learning to navigate it well makes every other Wireshark feature easier.

> [!warning]+ Authorized use only
>
> Inspect packets from prepared captures or from traffic generated in your own lab. The pane can reveal passwords, cookies, and personal data, so protect any file you open.

## Layout and Navigation

A typical expanded tree for a DNS query looks like this.

```mermaid
flowchart TD
    A["Frame 12: 78 bytes on wire"] --> B["Ethernet II"]
    B --> C["Internet Protocol Version 4"]
    C --> D["User Datagram Protocol"]
    D --> E["Domain Name System, query"]
    E --> F["Transaction ID"]
    E --> G["Flags"]
    E --> H["Questions: 1"]
    H --> I["Query Name: www.lab.internal"]
```

Each top-level line is a protocol. The text in parentheses is a summary chosen by the dissector, such as the query type or a source and destination pair. Expanding a node with the small triangle or plus sign reveals its fields, and fields can themselves contain subfields.

Navigation tips:

- Click a triangle or press the right arrow key to expand a node, and the left arrow to collapse it.
- Right-click a node to see actions specific to it.
- Double-clicking a field value sometimes selects all packets with that value, depending on the field type and version.
- The status bar at the bottom shows the name and value of the field currently selected, along with its position in the packet.

## The Frame Node

The first top-level node is always Frame. It contains metadata assigned by Wireshark rather than by the network. Important fields include:

- `frame.number`, the packet's position in the file.
- `frame.len`, the length of the frame as captured.
- `frame.time_epoch` and `frame.time`, the timestamp.
- `frame.cap_len`, the number of bytes actually stored, which can be smaller than `frame.len` when a snapshot length was used.
- `frame.protocols`, a colon-separated list of the protocol layers found.

The Frame node is the best place to start when a capture looks wrong. A small `frame.cap_len` points to a snapshot-length problem, and an unexpected `frame.protocols` list points to a decode problem.

## Ethernet and IP Nodes

The Ethernet node shows `eth.dst`, `eth.src`, and `eth.type`. A destination of `ff:ff:ff:ff:ff:ff` is a broadcast, and an EtherType of `0x0800` indicates IPv4. VLAN tags appear as separate nodes before IP when present.

The IPv4 node carries the fields that determine routing and reliability at the network layer. The most useful are:

- `ip.src` and `ip.dst`, the source and destination addresses.
- `ip.version` and `ip.hdr_len`, the version and header length.
- `ip.dsfield`, the differentiated services field used for quality of service markings.
- `ip.len`, the total length of the IP datagram.
- `ip.id`, `ip.flags`, and `ip.frag_offset`, used for fragmentation.
- `ip.ttl`, the time to live, which decreases at each router.
- `ip.proto`, the protocol number that selects the next dissector.
- `ip.checksum`, with a status reported by Wireshark when checksum checking is enabled.

IPv6 nodes use `ipv6.src`, `ipv6.dst`, `ipv6.nxt`, and `ipv6.hlim` instead. The principles are the same.

## Transport Nodes

The TCP node contains the fields that drive stream analysis. The key ones are `tcp.srcport`, `tcp.dstport`, `tcp.seq`, `tcp.ack`, `tcp.hdr_len`, `tcp.flags`, `tcp.window_size`, and `tcp.checksum`. The flags are expanded into individual Boolean fields such as `tcp.flags.syn` and `tcp.flags.ack`, which is why display filters can test them separately. Wireshark may also add a TCP Analysis subsection with inferred fields such as `tcp.analysis.retransmission`.

The UDP node is simpler. It contains `udp.srcport`, `udp.dstport`, `udp.length`, and `udp.checksum`. UDP has no sequence numbers or acknowledgements, so no analysis subsection appears.

## Application Nodes and Generated Fields

Application protocols add their own fields. DNS contributes `dns.id`, `dns.flags.response`, `dns.qry.name`, `dns.qry.type`, and answer records. HTTP contributes request methods, URIs, status codes, headers, and cookies. TLS contributes handshake types, cipher suites, and certificate details.

Some lines in the tree are generated by Wireshark rather than decoded from the packet. Examples include "[Response in frame: 14]", "[Time from request: 0.012 seconds]", and the TCP analysis entries. These appear because Wireshark correlates packets across a conversation. They are useful but depend on a complete capture; a packet captured out of order may lack them.

## The Context Menu

Right-clicking a field opens a menu whose exact entries depend on the field type. The most important actions are:

- Prepare as Filter, then Selected, Not Selected, Or Selected, or And Selected. This inserts a syntactically correct expression into the filter bar.
- Follow TCP Stream, Follow UDP Stream, or Follow TLS Stream, when the packet belongs to a suitable conversation.
- Colourize Conversation, which applies a colouring rule to packets in the same conversation.
- Copy, which copies a field name, value, or the whole detail tree as text.
- Export Selected Packet Bytes, which writes the highlighted bytes to a file.
- Go to Corresponding Packet, which jumps to the related request or response.
- Decode As, which changes how the payload is interpreted.

> [!tip]+ Build filters from fields, not from memory
>
> The fastest route to a correct filter is to right-click the field you care about and choose Prepare as Filter, then Selected. This avoids typos and teaches you the exact abbreviation Wireshark uses.

## Comparing the Pane with TShark

TShark prints the same tree as text with `-V`.

```bash
# Full tree for the first packet of a prepared file
tshark -r lab-dns.pcapng -c 1 -V

# Full tree for selected protocols only
tshark -r lab-dns.pcapng -c 1 -O dns,ip -V

# Print a single field with a header
tshark -r lab-dns.pcapng -T fields -E header=y -e dns.qry.name
```

The `-V` output is verbose but faithful: every expanded node in the GUI appears as an indented line. `-O` limits detail to the named protocols and shows only top-level lines for everything else, which makes long captures readable. The `-T fields` form skips the tree entirely and emits selected field values, which is the right choice for scripts.

If a field appears in the GUI but not in TShark output, check that both use the same configuration profile and Wireshark version. Decode As settings and enabled protocols can differ between profiles.

## Prepared PCAP Exercise

Use a prepared capture containing a local HTTP exchange and a DNS query, or create one with the steps below.

1. Start `python3 -m http.server 8000 --bind 127.0.0.1` in a lab directory.
2. Capture with `tshark -i lo -a duration:15 -w lab-details.pcapng` and make one request with `curl`.
3. Open the file and select the first packet. Expand the Frame node and record `frame.number`, `frame.len`, and the protocol list.
4. Find a TCP SYN packet, expand TCP, and identify `tcp.flags.syn`, `tcp.seq`, and `tcp.window_size`.
5. Right-click `tcp.flags.syn` and choose Prepare as Filter, then Selected. Confirm the filter bar shows `tcp.flags.syn == 1`.
6. Select a DNS packet if one exists, expand the DNS node, and find `dns.qry.name`.
7. Right-click a conversation packet and choose Colourize Conversation. Observe that related packets share a colour.
8. Run `tshark -r lab-details.pcapng -c 1 -V` and match the first twenty lines with the GUI tree.

## Automation with Python

The protocol tree is available as JSON from TShark, so Python can inspect the same fields you see in the pane.

```python
"""Print selected fields from the first packet using TShark JSON."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-details.pcapng", "-c", "1", "-T", "json"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

layers = packets[0]["_source"]["layers"]
frame = layers.get("frame", {})
ethernet = layers.get("eth", {})
ipv4 = layers.get("ip", {})

print("frame", frame.get("frame.number"))
print("length", frame.get("frame.len"))
print("source MAC", ethernet.get("eth.src"))
print("source IP", ipv4.get("ip.src"))
```

Each protocol is a key inside `layers`, and each field is a key inside that protocol. Some fields appear as lists when they occur multiple times, so robust scripts should handle both strings and lists.

A second example compares two views of the same capture by extracting a field as CSV and as JSON.

```python
"""Compare CSV field extraction with JSON field extraction."""
import csv
import io
import json
import subprocess

CAPTURE = "lab-details.pcapng"

csv_result = subprocess.run(
    [
        "tshark", "-r", CAPTURE,
        "-T", "fields", "-E", "header=y", "-E", "separator=,",
        "-e", "frame.number", "-e", "ip.src",
    ],
    capture_output=True, text=True, check=True,
)
csv_rows = list(csv.DictReader(io.StringIO(csv_result.stdout)))

json_result = subprocess.run(
    ["tshark", "-r", CAPTURE, "-T", "json"],
    capture_output=True, text=True, check=True,
)
json_rows = json.loads(json_result.stdout)

print(f"CSV rows: {len(csv_rows)}")
print(f"JSON packets: {len(json_rows)}")
```

The two counts should agree because they come from the same file. Differences would indicate that a display filter was applied to one command but not the other.

## Common Errors and Interpretation Mistakes

A node labelled Data usually means the dissector could not identify the payload. Check the port and use Decode As if appropriate. A field whose value looks wrong is often a field from an inner tunnel rather than the outer packet; the layer operator in display filters can select a specific layer when needed.

A line saying "Packet size limited during capture" means the frame was truncated by the snapshot length. A line saying "Malformed Packet" means a dissector could not parse the data, which can happen with genuinely broken packets or wrong decodes.

Do not assume that every field shown was transmitted. Generated fields such as response references are computed by Wireshark. Check the field's position in the tree and, if in doubt, compare with the raw bytes in [[Packet-Bytes]].

## Security Considerations

The Packet Details pane will happily display clear-text credentials from misconfigured lab services. Avoid storing such captures where others can read them, and never use real credentials in a lab. When analysing a capture from someone else, treat the content as untrusted and keep the software updated.

## Summary

The Packet Details pane is the visible form of the protocol tree. Read it from the outside in: Frame, link layer, network layer, transport layer, application layer. Use the context menu to build filters, distinguish decoded fields from generated ones, and confirm what you see with TShark `-V` or JSON output.

## Worked Example: From Tree to Filter to Evidence

Open a prepared capture containing a DNS query. Select the query and expand the tree from Frame downward. At the Frame level, note the frame number and the protocol list. At Ethernet, note the source and destination MAC addresses. At IPv4, note the source and destination addresses and the time-to-live. At UDP, note the two ports. At DNS, note the transaction identifier and query name.

Right-click `dns.qry.name` and choose Prepare as Filter, then Selected. Wireshark inserts `dns.qry.name == "www.lab.internal"` or a similar expression. Press Enter. The packet list narrows to packets with that field and value. This is the most reliable way to build a filter because the field name cannot be mistyped.

Now expand the generated reference field in the packet tree. A line such as "[Response in frame: 14]" is added by Wireshark after correlating packets. It is useful but is not transmitted. Confirm this by running `tshark -r lab-details.pcapng -T json` and observing that the field appears inside the dns layer even though it has no matching highlight in [[Packet-Bytes]].

Finally, run `tshark -r lab-details.pcapng -c 1 -V` and match the first twenty lines with the GUI tree. The indentation and order correspond closely. If they differ, check the profile and version as described in [[Profiles]].

## Understanding Generated Fields

Wireshark adds several kinds of generated fields. Request and response references link related packets. Expert fields describe warnings. TCP analysis fields describe inferred events such as retransmissions. Reassembly markers show that a logical message was built from several frames.

All of these are available to display filters because they live in the same typed field database as header fields. That is powerful but easy to misuse. A field that was inferred from a complete conversation cannot be trusted if the capture started late. A field added by a dissector may change name between versions.

A simple test distinguishes transmitted from generated data: click the field and look at the byte view. If bytes are highlighted, the field came from the packet. If nothing is highlighted, it was computed or inserted by Wireshark.

## Context Menu Actions in Detail

The field context menu is deeper than it first appears. Prepare as Filter offers Selected, Not Selected, Or Selected, and And Selected, which let you build compound expressions incrementally. Copy offers the field name, the field value, or the entire description, which is useful in a report. Follow Stream works when the packet belongs to a TCP, UDP, or TLS conversation. Colourize Conversation applies a rule that persists in the profile.

Decode As changes interpretation for the current session and can make previously hidden fields appear. It is covered in [[Protocol-Dissection]]. Export Selected Packet Bytes writes the raw bytes of the field, which is described in [[Exporting-Packets]].

## Common Mistakes

Reading only the top-level summary lines is a mistake. Most of the value is in the expanded fields. Get into the habit of expanding each layer in turn.

Believing every field in the tree was on the wire is another. Use the byte-highlight test above.

Using a tutorial's field abbreviation without checking is a third. Right-click the field to insert the correct name, or confirm with `tshark -G fields`.

Finally, comparing GUI and command-line trees without matching profiles produces false discrepancies. Use the same profile with `-C` and the same version.

## Further Practice

Use the prepared capture `lab-details.pcapng` for these exercises.

1. For ten consecutive packets, record the top-level protocol list from the tree and compare it with the protocol column. Explain any packet where the column shows a different label.
2. Right-click five different fields and use Prepare as Filter, then Selected. Record the expressions and predict how many packets each will match before pressing Enter.
3. Find a generated field such as a response reference and confirm with the byte view that it has no highlight. List three other generated fields you can find in the same capture.

Building filters from the tree is faster than memorising field names, and it produces expressions you can explain.

## Version and Compatibility Notes

The tree layout is stable, but value strings and some field abbreviations change between releases. Right-click a field to insert its exact name, or query `tshark -G fields` with a protocol prefix. The `-O` option takes protocol abbreviations from `tshark -G protocols`.

Expand and collapse state is not saved in the capture file. Reopening a file resets the tree, so record important field values in your notes rather than relying on the view remaining expanded.

TShark's `-V` output follows the tree closely but omits interactive decorations such as colour and tooltips. When comparing the two, use the same profile and version, as explained in [[Profiles]].

## References

- [Wireshark User's Guide, The Packet Details Pane](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [wireshark-filter(4) manual page](https://www.wireshark.org/docs/man-pages/wireshark-filter.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark Developer's Guide](https://www.wireshark.org/docs/wsdg_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
