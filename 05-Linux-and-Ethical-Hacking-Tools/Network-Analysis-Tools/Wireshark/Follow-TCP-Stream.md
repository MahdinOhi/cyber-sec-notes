---
title: Follow TCP Stream
aliases:
  - Wireshark Follow TCP Stream
  - Reassembling a TCP Conversation
tags:
  - wireshark
  - tools
  - tcp
  - reassembly
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Follow TCP Stream

> [!info]+ Key idea
>
> Follow TCP Stream gathers every packet in one TCP conversation, orders the segments by sequence number, removes overlapping duplicate data, and shows the payload as a continuous dialogue between client and server. It turns dozens of separate packets into a readable stream that is much easier to interpret than individual frames.

## Introduction

A TCP conversation is split into many segments. A small HTTP response may occupy several frames, and a large transfer may occupy thousands. Reading each frame separately is tedious and can be misleading when a message crosses segment boundaries. Follow TCP Stream solves this by reassembling the byte stream of one conversation.

The feature is available in the Wireshark interface through Analyze, then Follow, then TCP Stream, or by right-clicking a TCP packet and choosing Follow TCP Stream. TShark provides the same function through a statistics option. Both are covered here.

> [!warning]+ Authorized use only
>
> Only follow streams in captures you made in your own lab or in prepared course files. A reassembled stream can contain passwords, cookies, and other private data. Store and share such captures carefully, and never use real credentials in lab exercises.

## How Wireshark Chooses the Packets

When you select a packet and open Follow TCP Stream, Wireshark reads the four-tuple of that packet: source IP, source port, destination IP, and destination port. It then selects every packet whose four-tuple matches, in either direction, and assigns them a stream number. Reversing source and destination still counts as the same conversation because the pair of endpoints is unchanged.

```mermaid
flowchart TD
    A["Selected TCP packet"] --> B["Read source IP port and destination IP port"]
    B --> C["Find all packets with the same four-tuple"]
    C --> D["Assign a stream number"]
    D --> E["Order segments by sequence number"]
    E --> F["Remove duplicate overlapping bytes"]
    F --> G["Show reassembled dialogue"]
```

The stream number shown in the dialog's title matches the display filter field `tcp.stream`. After you close the stream window, Wireshark normally leaves the display filter set to `tcp.stream eq N`, so the packet list contains only that conversation. This is a convenient way to switch from the reassembled view back to individual packets.

## Reassembly Details

Reassembly follows the byte stream defined by TCP sequence numbers. Each segment declares where its payload begins with `tcp.seq` and how long it is with `tcp.len`. Wireshark places the bytes into a reassembled buffer at the correct offsets. Segments with overlapping data are merged, and duplicate bytes are removed.

Two conditions affect the result. If the capture starts after the connection opened, the initial sequence numbers are unknown and Wireshark may use the first observed values as a baseline. If packets are missing from the middle of the capture, the reassembled stream will contain gaps and Wireshark may add an expert warning about an unreassembled or incomplete segment.

Reassembly is per direction. The view combines both directions into one dialogue, but it keeps track of which bytes came from the client and which from the server. By default client-to-server data is shown in one colour and server-to-client data in another; the exact colours depend on the active theme.

## Using the Stream Window

The stream window provides several controls:

- A Stream selector at the top lets you switch between conversations without leaving the window. The numbering starts at zero.
- Direction buttons show both directions, only client-to-server, or only server-to-client. This is useful when you want to read just the requests or just the responses.
- A data format selector offers ASCII, EBCDIC, hexadecimal, and raw views. ASCII is right for text protocols such as HTTP; hexadecimal is right for binary protocols.
- Find controls let you search within the reassembled data.
- Save As writes the stream data to a file. Use a lab directory for this.
- A Print option outputs the current view.

> [!tip]+ Use direction to separate requests from replies
>
> If a stream is hard to read because request and reply text is interleaved, switch to client-to-server only. This is especially helpful with protocols such as HTTP where the server response contains a large body.

## What the Stream Reveals

For clear-text protocols the stream is often the fastest way to answer a question. In a local HTTP stream you can read the request method, path, headers, cookies, and response body without clicking through individual packets. In a Telnet-style lab service you can read commands and replies in order. In a crafted protocol you can see framing, delimiters, and binary fields.

For TLS and other encrypted protocols the stream shows unreadable bytes. Wireshark cannot decrypt them without session keys, which are discussed in [[TLS-Analysis-Wireshark]]. A stream of random-looking data over port 443 is therefore expected, not a decode failure.

The stream view does not show TCP headers. If you need sequence numbers, flags, or window values, return to the packet list and read the Packet Details pane as described in [[Packet-Details]]. The two views are complementary.

## Prepared PCAP Exercise

1. Start a local HTTP server with `python3 -m http.server 8000 --bind 127.0.0.1` in a lab directory.
2. Start a capture with `tshark -i lo -f "tcp port 8000" -a duration:20 -w lab-follow.pcapng`.
3. From another terminal, run `curl http://127.0.0.1:8000/`.
4. Open the file in Wireshark, select any packet in the exchange, and choose Analyze, then Follow, then TCP Stream.
5. Read the request line and the response status line. Identify which direction is which by colour.
6. Change the Stream selector to another number if the capture contains more than one conversation.
7. Switch the direction view to client-to-server only and confirm that only the request remains.
8. Close the window and confirm that the display filter is now `tcp.stream eq 0`.
9. Repeat from the command line with the TShark command below.

```bash
# Reassembled ASCII view of stream 0
tshark -r lab-follow.pcapng -q -z follow,tcp,ascii,0

# Reassembled hexadecimal view of stream 0
tshark -r lab-follow.pcapng -q -z follow,tcp,hex,0

# Reassembled raw bytes of stream 0
tshark -r lab-follow.pcapng -q -z follow,tcp,raw,0

# List the streams present before choosing a number
tshark -r lab-follow.pcapng -q -z conv,tcp
```

The `-z follow,tcp,ascii,0` form takes the protocol, output format, and stream number separated by commas. The `-q` option suppresses per-packet output so that only the reassembled result is printed. The conversation table from `-z conv,tcp` helps you confirm which stream number belongs to which endpoints.

## Automation with Python

TShark's follow output can be captured from a script. The ASCII form is convenient for text protocols, while the raw form returns hexadecimal bytes.

```python
"""Retrieve the reassembled ASCII view of TCP stream 0."""
import subprocess

command = [
    "tshark", "-r", "lab-follow.pcapng", "-q",
    "-z", "follow,tcp,ascii,0",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)

for line in result.stdout.splitlines():
    print(line.rstrip())
```

The output includes textual markers added by TShark to separate directions, along with the reassembled payload. Because markers are part of the output, do not treat every line as application data. For a stricter parse, use JSON output filtered by stream and reconstruct the payload yourself.

```python
"""Reassemble client-to-server payload bytes from TShark JSON."""
import json
import subprocess

command = [
    "tshark", "-r", "lab-follow.pcapng",
    "-Y", "tcp.stream eq 0 and tcp.srcport == 8000",
    "-T", "fields", "-E", "separator=,", "-e", "tcp.payload",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)

payload = "".join(line.strip().replace(":", "") for line in result.stdout.splitlines())
raw = bytes.fromhex(payload)
print(f"reassembled {len(raw)} bytes of payload")
print(raw[:120].decode("utf-8", errors="replace"))
```

Here `tcp.payload` is emitted as colon-separated hexadecimal by `-T fields`. The script strips the colons, concatenates the values, and decodes the result with error replacement so that binary bytes do not crash it. This simple approach works when segments are already in order in the file; the built-in follow function is more robust because it uses sequence numbers.

A third example locates all stream numbers and their endpoint pairs using the conversation statistics output.

```python
"""Extract TCP stream numbers and endpoints from field output."""
import subprocess

command = [
    "tshark", "-r", "lab-follow.pcapng",
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "tcp.stream", "-e", "ip.src", "-e", "tcp.srcport",
    "-e", "ip.dst", "-e", "tcp.dstport",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
print(result.stdout)
```

Using a header row makes the CSV self-describing. In a larger script you would parse it with `csv.DictReader` and build a dictionary keyed by stream number.

## Limitations

Follow TCP Stream only works for TCP. For UDP conversations use Follow UDP Stream, and for TLS use Follow TLS Stream when keys are available. The feature does not decode the application protocol for you; it shows bytes. You still need protocol knowledge to interpret them.

Reassembly assumes a complete capture. Missing packets create gaps that no display filter can fix. Capture filters that drop packets before storage are a common cause, so capture broadly when you expect to need a full stream.

Colour coding depends on the theme. Do not rely on a specific colour in documentation; identify direction with the direction buttons or by inspecting the endpoints.

The stream window is a view, not a saved object. Closing it does not change the capture file. To preserve a stream, save the reassembled data explicitly or keep the capture file and the stream number in your notes.

## Security and Privacy Considerations

A reassembled stream is often more sensitive than individual packets because it joins fragments into a complete message. A password split across three segments may be invisible in a quick packet scan but obvious in the stream view. Treat exported stream files as sensitive, delete them after the lab, and use dummy credentials only.

From a defensive perspective, the ability to reassemble traffic is why clear-text protocols are risky on any shared network. The remediation is to use encrypted protocols and to validate certificates, which leads naturally to [[TLS-Analysis-Wireshark]].

## Troubleshooting

If the stream window is empty, confirm that the selected packet is TCP and that the capture contains payload bytes, not only handshake packets.

If the stream shows garbled text, switch the format to hexadecimal. The payload may be compressed, encrypted, or a binary protocol.

If two conversations appear merged, check that you did not select a packet from a different four-tuple. Ports define the conversation, so a client reusing the same ephemeral port for a new connection can be confused if the capture is incomplete.

If TShark's follow output differs from the GUI, compare stream numbers and confirm both tools read the same file. Also check that no display filter is hiding packets that reassembly needs.

## Summary

Follow TCP Stream reassembles one conversation using the four-tuple and sequence numbers, then presents a readable dialogue. Use it for clear-text protocols, switch direction and format as needed, and remember that encryption and incomplete captures limit what it can show. Reproduce the same view from scripts with `tshark -z follow,tcp` or with field extraction.

## Worked Example: Reading an HTTP Stream

Open a prepared capture containing one complete HTTP exchange and follow the TCP stream of the request. The window shows a continuous text view with two colours. Read from top to bottom.

The first lines are the request line and headers from the client. The Host header identifies the requested name, the User-Agent identifies the client, and any Cookie header shows session state travelling in clear text. A blank line separates headers from the body; a POST request has content after it.

After the request, the server's response begins with a status line and its own headers. Set-Cookie headers show the server assigning session state. The body follows, and Wireshark may mark it as decoded file data when the content type is recognised.

Use the direction control to show only client-to-server traffic. The response disappears, leaving a clean request. Switch to server-to-client to read only the answer. This is much faster than scrolling through a mixed view.

Now compare with the packet list. Close the stream window and note the applied filter `tcp.stream eq 0`. Count how many packets carried the request and how many carried the response. This demonstrates why reassembly is useful: the logical request is one message but may occupy several frames.

If the stream shows unreadable bytes, the conversation was encrypted. [[TLS-Analysis-Wireshark]] explains what remains visible and how decryption works for traffic you generate yourself.

## Reassembly Edge Cases

Streams that begin mid-connection cannot be fully interpreted. Wireshark uses the first observed sequence number as a baseline, so the relative numbers start near zero and the ordering is still useful, but any data sent before the capture began is missing. The application message may be incomplete.

Missing middle packets create gaps. Wireshark may insert a placeholder or add an expert message about an unreassembled segment, as described in [[Expert-Information]]. The stream view still shows what was captured; do not assume it shows everything the application sent.

Overlapping segments are merged. If a retransmission contains bytes already received, Wireshark keeps one copy. This is why the stream often looks cleaner than the packet list, where the retransmission is still visible as a separate frame.

Multiple protocols can share a port in a lab. If two applications use the same port at different times, Decode As applies to both. The stream selector lets you switch between them and identify which is which by content.

## Common Mistakes

Treating the stream as the capture is the first mistake. It is a derived view of one conversation; the packet list remains the authoritative record.

Assuming colours are fixed is the second. Colours depend on the active theme. Use the direction buttons to identify sides rather than memorising a colour.

Exporting a stream without thinking about sensitivity is the third. Reassembled data can contain credentials that were split across segments and invisible in a quick scan. Delete exported files after the lab.

Finally, trying to follow a UDP conversation with the TCP command produces no result. Use Follow UDP Stream for datagram protocols, and remember that UDP has no sequence numbers to order the data.

## Further Practice

Use the prepared capture `lab-follow.pcapng` for these exercises.

1. Follow every stream in the file and record the stream number, endpoints, and a one-line description of the application protocol. Confirm that the stream numbers match the TCP conversation table from [[Conversations]].
2. For one stream, run `tshark -n -r lab-follow.pcapng -q -z follow,tcp,ascii,N` with the correct number and compare the result with the GUI window. Note where the command-line output adds markers that the GUI does not show.
3. Change the data format to hexadecimal in the GUI and identify the byte sequence that starts an HTTP request. Explain why the ASCII view is easier for this protocol.

Record the stream number in every note you take. Without it, a reviewer cannot locate the same dialogue.

## Version and Compatibility Notes

The follow option name and format keywords have been stable across the 4.x series, but the exact set of supported protocols varies. Check `tshark -z help` for the follow options in your build. The GUI menu is more discoverable and lists the available stream types directly.

Stream numbers are assigned per file, not globally. A stream number in one capture has no relationship to the same number in another. Always include addresses and ports when documenting a stream.

When a conversation uses TLS, Follow TCP Stream shows ciphertext. Follow TLS Stream may work if the required secrets are supplied, as described in [[TLS-Analysis-Wireshark]]. Do not treat unreadable output as a failed decode.

## References

- [Wireshark User's Guide, Following Protocol Streams](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark User's Guide, Packet Reassembly](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0. Accessed 2026-11-25.
- [Display Filter Reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation, current. Accessed 2026-11-25.
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293) — IETF, 2022. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
