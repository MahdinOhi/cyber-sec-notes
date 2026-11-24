---
title: Expert Information
aliases:
  - Wireshark Expert Information
  - Expert Info in Wireshark
tags:
  - wireshark
  - tools
  - troubleshooting
  - analysis
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Expert Information

> [!info]+ Key idea
>
> Expert Information is Wireshark's built-in summary of unusual events in a capture, grouped by severity and type. It collects messages such as malformed packets, retransmissions, zero windows, and bad checksums so you can jump straight to the packets that deserve attention instead of scanning every row.

## Introduction

Dissectors and the analysis engine constantly make judgements: a field is truncated, a checksum looks wrong, a segment repeats data, a window has collapsed. Expert Information gathers those judgements into one window with counts and references to the exact frames. It is the first place to look when you open an unfamiliar capture.

The feature was introduced in the Ethereal era and refined in Wireshark 3.x and 4.x. It is documented in the User's Guide section on Expert Information and is available in TShark through fields and statistics.

> [!warning]+ Authorized use only
>
> Use Expert Information on prepared captures or traffic generated inside your own lab. The messages describe traffic you are authorized to monitor; they are not a substitute for a dedicated security sensor.

## Severity Levels

Every expert message has a severity.

- Chat describes ordinary protocol events, such as a normal request and response pairing. These are informational.
- Note describes something worth noticing but not necessarily a problem, such as a retransmission on a busy network.
- Warning describes a likely problem, such as a malformed packet or a zero window.
- Error describes a serious issue, often a dissection failure or a condition that prevents interpretation.

The severity is colour coded in the interface. Do not treat every warning as proof of an attack; many are ordinary network events.

## Groups

Messages are also grouped by type.

- Comment holds user comments stored in the capture file.
- Conversation covers events such as duplicate or out-of-order packets.
- Reassembly covers incomplete or failed reassembly.
- Protocol covers decoding issues such as malformed packets and unknown protocols.
- Security covers events the dissector considers security relevant, such as suspicious protocol behaviour.
- Checksum covers checksum validation results.

Understanding the group helps you decide where to look next. A checksum warning may be an offloading artefact, while a reassembly warning may mean a missing packet in the capture.

## Opening and Reading the Window

In Wireshark, choose Analyze, then Expert Information. The window shows a tree grouped by severity and group, with counts and example lines. Double-clicking a line selects the corresponding packet in the main window.

Two related views help. The colourised protocol tree marks fields that generated expert messages, making them stand out in the Packet Details pane. An optional Expert column can be added to the packet list so each row shows its highest severity. Both are managed in the View and Preferences menus and are per-profile settings, as described in [[Profiles]].

```mermaid
flowchart TD
    A["Capture file opened"] --> B["Dissectors add expert messages"]
    B --> C["Group by severity and category"]
    C --> D["Double click an entry to select the frame"]
    D --> E["Inspect packet details and bytes"]
    E --> F["Filter with _ws.expert fields for automation"]
```

## Common Expert Messages

Malformed Packet indicates that a dissector could not parse the data. Check [[Protocol-Dissection]] and compare with [[Packet-Bytes]] before blaming the capture.

Packet size limited during capture means the snapshot length cut the frame short. The payload may be missing. See [[Capture-Interfaces]].

Checksum indicates a checksum problem. On a capturing host that uses checksum offloading, the NIC may compute the checksum after the capture point, so apparently bad checksums can be expected. Confirm with a capture taken on a different device before treating it as corruption.

Retransmission and Duplicate ACK are TCP analysis messages described in [[TCP-Retransmissions-Wireshark]].

Zero Window appears when a receiver advertises no available buffer space. This can indicate an overloaded application.

Connection reset appears when a RST ends a conversation, as covered in [[TCP-Teardown-Wireshark]].

Unreassembled Fragmented Packet means a reassembly could not be completed, often because a fragment is missing from the capture.

## Filtering Expert Fields

Expert messages are stored as fields, so display filters can select them.

`_ws.expert` selects any packet with an expert message.

`_ws.expert.message contains "Retransmission"` selects messages whose text includes that word. Message text can change between versions, so prefer structured fields where available.

`_ws.expert.severity == 2` selects a particular severity value. The numeric mapping has changed across versions, so check your version before relying on a specific number.

`_ws.expert.group == "Protocol"` selects protocol group messages, again subject to version differences in representation.

`_ws.malformed` selects packets marked as malformed by the dissector, which is a stable and useful field.

```bash
# All packets with expert messages
tshark -r lab-expert.pcapng -Y "_ws.expert"

# Malformed packets only
tshark -r lab-expert.pcapng -Y "_ws.malformed" \
  -T fields -e frame.number -e _ws.expert.message

# Print expert summary statistics if supported by this version
tshark -r lab-expert.pcapng -q -z expert
```

The availability and exact names of statistics options vary by release. Run `tshark -z help` to see the options in your installation before building a script around one.

## Prepared PCAP Exercise

Use a prepared capture named `lab-expert.pcapng` that includes at least one malformed or truncated packet, or generate a clean baseline.

1. Start a local HTTP server on `127.0.0.1:8000` and capture a short clean exchange with `tshark -i lo -c 30 -w lab-clean.pcapng`.
2. Open the clean file and choose Analyze, then Expert Information. Record the messages present. A clean lab capture usually has a small number of notes and chats.
3. Open the prepared file `lab-expert.pcapng` and repeat. Note additional warnings or errors.
4. Double-click a warning to select its frame, then inspect the Packet Details pane for the field that triggered it.
5. Apply `_ws.expert` in the display filter bar and confirm that the packet list matches the window's entries.
6. Apply `_ws.malformed` if malformed packets are present and inspect their bytes.
7. Run the TShark commands above and compare counts with the GUI.

```mermaid
flowchart TD
    A["Clean baseline capture"] --> B["Few expert messages expected"]
    C["Prepared capture with anomalies"] --> D["Open Expert Information"]
    D --> E["Double click a warning to select the frame"]
    E --> F["Filter with _ws.expert to confirm"]
    F --> G["Verify counts with TShark"]
```

## Automation with Python

Expert fields can be extracted as CSV for a report.

```python
"""List expert messages from a prepared capture."""
import csv
import io
import subprocess

command = [
    "tshark", "-r", "lab-expert.pcapng", "-Y", "_ws.expert",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "_ws.expert.severity",
    "-e", "_ws.expert.group", "-e", "_ws.expert.message",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
for row in csv.DictReader(io.StringIO(result.stdout)):
    print(
        f"frame {row['frame.number']}: "
        f"{row['_ws.expert.group']} - {row['_ws.expert.message']}"
    )
```

Because the message field can contain commas, add `-E quote=d` in production and parse with `csv.DictReader`, which handles quoted values correctly.

JSON output preserves repeated expert messages on the same packet.

```python
"""Count expert messages by group using TShark JSON output."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-expert.pcapng", "-T", "json", "-Y", "_ws.expert"
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
packets = json.loads(result.stdout)

groups = {}
for packet in packets:
    layers = packet["_source"]["layers"]
    expert = layers.get("_ws.expert")
    if isinstance(expert, list):
        entries = expert
    elif expert is not None:
        entries = [expert]
    else:
        entries = []
    for entry in entries:
        group = entry.get("_ws.expert.group", "unknown") if isinstance(entry, dict) else "unknown"
        groups[group] = groups.get(group, 0) + 1

for group, count in sorted(groups.items()):
    print(f"{group}: {count}")
```

A field can occur more than once in a frame, so the script normalises both a single value and a list. This pattern applies to many repeated fields in TShark JSON.

## Security Analysis

Expert Information is a triage aid, not an alerting engine. In a lab investigation the workflow is to open the expert window, select high-severity messages, and ask what the message means in context.

Malformed packets may indicate a crafted input, a buggy implementation, or a wrong decode. Checksum errors may indicate corruption or offloading. Reassembly failures may indicate a missing capture fragment rather than an attack. TCP analysis flags can reveal loss or scanning behaviour.

Because the messages are generated by dissectors, an attacker who understands Wireshark can craft packets that trigger misleading expert entries. Correlate with protocol fields and application logs before concluding anything. Remediation is specific to the cause: fix cabling and host load for loss, update software for parser crashes, and configure firewalls for scanning.

> [!note]+ What it is not
>
> Expert Information does not replace a security information and event management system or an intrusion detection system. It tells you what Wireshark noticed in one file. Continuous detection belongs to dedicated tools, with Wireshark used for deep inspection of selected evidence.

## Common Errors

If Expert Information is empty, the capture may genuinely be clean. Do not assume the feature is broken.

If a message refers to a frame number outside the visible list, a display filter is hiding that frame. Clear the filter to inspect it.

If checksum warnings dominate, check the capture method. Capturing on the sending host commonly produces apparent checksum errors because of offloading.

If a filter on `_ws.expert.severity` returns nothing, check the numeric values your version uses. The mapping has changed across releases; filtering on `_ws.expert` or `_ws.malformed` is more portable.

## Performance Notes

Generating expert messages is part of normal dissection, so there is little extra cost in the GUI. Extracting all expert fields with JSON on a large file can be heavy; narrow the capture with a display filter first.

## Summary

Expert Information collects dissector and analysis messages by severity and group, letting you jump to the frames that matter. Learn the common messages, understand that checksum and reassembly warnings are often capture artefacts, and use `_ws.expert` and `_ws.malformed` filters to carry the same triage into scripts.

## Worked Example: Triage by Severity

Open a prepared capture and sort the Expert Information window by severity. Start with errors. An error usually means a dissector could not interpret the data. Double-click the entry, read the protocol tree in [[Packet-Details]], and compare with the raw bytes in [[Packet-Bytes]]. If the top-level line says Data, a wrong decode is likely; apply Decode As from [[Protocol-Dissection]] and see whether the error disappears.

Move to warnings. A malformed packet warning can indicate a genuinely broken frame or a truncated one. Check `frame.cap_len` against `frame.len` in the Frame node. If they differ, the snapshot length was too small and the correct remedy is a new capture, not a different filter. A zero-window warning points to flow control; open the stream and inspect `tcp.window_size` with [[TCP-Stream-Analysis]].

Then read notes. Retransmissions and duplicate acknowledgements are common notes. A small number is normal on a busy link; a large concentration in one stream deserves attention. Apply `tcp.stream eq N` from [[TCP-Stream-Analysis]] and look at the sequence numbers.

Finally scan chats. These informational entries often explain request and response pairing and are useful when correlating frames. Two-pass analysis with `-2` adds more of them by filling in forward references.

Record the counts by severity in your report. A capture with errors and many warnings is a poor basis for conclusions about application behaviour until the capture problems are resolved.

## Advanced Expert Analysis

Expert messages are generated during dissection, so they reflect both the traffic and the configuration of the profile. A protocol enabled in one profile but disabled in another can produce different messages for the same file. Select a known profile with `-C` before comparing captures, as explained in [[Profiles]].

Fields with multiple occurrences need care in scripts. A single frame may generate several expert entries, so TShark JSON can return `_ws.expert` as a list rather than an object. The normalisation pattern shown earlier handles both forms.

Message text is not a stable interface. Wireshark may reword a message between releases, so filter on stable fields such as `_ws.malformed` or on structured fields where available. If you must match text, record the version and accept that the script may need updating.

Expert information also interacts with colouring. A profile can colour packets by severity, which is helpful interactively but invisible to TShark. When producing a report, export the fields rather than describing colours, since colours depend on the theme.

## Common Mistakes

Treating every warning as an attack is the most common mistake. Checksum warnings in particular are often caused by offloading on the capturing host, and reassembly warnings often mean a missing fragment in the file.

Assuming an empty Expert window proves a clean capture is another. Some conditions are not reported, and a display filter may be hiding relevant packets. Check the packet count with `capinfos` first.

Filtering on a numeric severity value without checking the version can silently return nothing. The mapping has changed across releases. Prefer `_ws.expert` and `_ws.malformed`.

Finally, forgetting that expert messages are generated rather than transmitted matters for evidence. A message describes Wireshark's judgement; the underlying field values in the packet are the facts to cite.

## Further Practice

Use the prepared capture `lab-expert.pcapng` for these exercises.

1. Count entries by severity using the GUI window and then with `tshark -n -r lab-expert.pcapng -Y "_ws.expert" -T fields -e _ws.expert.severity`. Compare the totals and explain any mismatch.
2. Select one warning, note its frame number, and find the same frame in a TShark field export. Confirm that the message text matches.
3. Apply `_ws.malformed` and inspect every matching packet in the byte view. Decide for each whether the cause is truncation, a wrong decode, or genuinely malformed data, and record your reasoning.

A report is stronger when it states how many expert messages were present and what the capture limitations were.

## Version and Compatibility Notes

Expert field names are fairly stable, but severity values and message wording have changed across releases. Prefer `_ws.expert` and `_ws.malformed` as filters, and treat message text as descriptive rather than programmatic. If a script must match text, record the version as shown in [[TShark]].

The `_ws.expert` field can occur more than once in a frame. TShark JSON may return it as a list, so normalise the value as shown earlier. Field output repeats the frame number for each message, which is why a naive line count can exceed the packet count.

The statistics option for expert information is version-dependent. Check `tshark -z help` before relying on it; the GUI window is the more portable reference.

## Quick Reference

| Task | Method |
|---|---|
| Open the summary | Analyze, then Expert Information |
| Jump to a frame | Double-click an entry |
| Filter any expert message | `_ws.expert` |
| Filter malformed packets | `_ws.malformed` |
| Show a table from TShark | `tshark -q -z expert` if supported |

Severity tells you how unusual an event is, and group tells you what kind of event it is. Neither proves an attack. Always read the packet's field values and the capture metadata before interpreting a message, and confirm the statistics option exists with `tshark -z help` in your version.

## References

- [Wireshark User's Guide, Expert Information](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Display Filter Reference, Expert fields](https://www.wireshark.org/docs/dfref/_/_ws.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark Developer's Guide](https://www.wireshark.org/docs/wsdg_html_chunked/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
