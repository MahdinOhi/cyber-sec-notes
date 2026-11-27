---
title: Scapy
aliases:
  - Scapy Python packet library
tags:
  - digital-forensics
  - network-forensics
  - tool
  - python
type: tool
category: network-forensics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Scapy

> [!info]+ Key idea
>
> Scapy is a Python library that can read, decode, build, and send network packets. In forensics it is used to inspect captures, generate controlled laboratory traffic, and automate extraction tasks that graphical tools cannot express. Packet sending stays inside isolated labs.

## 1. Fundamentals

### Definition and purpose

Scapy is a packet manipulation library written in Python (a general-purpose programming language) by Philippe Biondi. It is distributed under the GNU General Public License version 2. Unlike a fixed application, Scapy is a programming interface. The analyst writes short Python programs that open captures, select packets, read fields, and write derived output.

Scapy models a packet as a stack of layer objects. An IP (Internet Protocol) layer can contain a TCP (Transmission Control Protocol) layer, which can contain a Raw payload. Each layer has named fields. The analyst can read those fields or change them. This object model makes Scapy useful for forensic scripting: a few lines can answer a question that would require many clicks in a graphical tool.

The same flexibility allows Scapy to craft and send packets. That capability is powerful and must be bounded. In this vault, Scapy sending is described only for isolated laboratory networks, such as a host-only virtual machine segment or a local Docker (container platform) lab. It must never be used against systems without explicit permission. Reading and decoding saved captures is passive and carries no such restriction.

Scapy was first released in 2003 and has since become a standard teaching tool for packet structures. Its longevity is useful to an analyst because the layer model mirrors the way protocols are specified in RFCs (Requests for Comments). Reading a packet object in Scapy is close to reading the field layout in a standard. That connection helps a student move between theory and observed bytes, which is one of the goals of this domain.

### Why it exists

Graphical analyzers are excellent for exploration but poor at repetition. A question such as "compute the interval between each pair of DNS (Domain Name System) queries and flag gaps over ten seconds" is natural in code and awkward in a GUI (graphical user interface). Scapy fills that gap. It also lets an analyst create a synthetic capture with known content, which is valuable for teaching and for testing an analysis script against ground truth.

### Terminology defined at first use

- Layer: an object representing one protocol level, such as `IP()` or `UDP()`.
- Packet object: an assembled stack of layers with decoded fields.
- `rdpcap`: a Scapy function that reads a PCAP (Packet Capture) file into a list of packet objects.
- `wrpcap`: a Scapy function that writes packet objects to a PCAP file.
- `sniff`: a Scapy function that captures packets from an interface.
- `Raw`: a layer carrying uninterpreted payload bytes.
- Isolated lab: a network segment with no connection to production systems and explicit permission to test.

### A simple example

An analyst loads a prepared capture with `rdpcap`, loops over the packets, and prints the source address and DNS query name for every packet that has a DNS layer. The output is a list of observations. The analyst writes the list to a derived text file and hashes it. No packets are sent and the original capture is unchanged.

## 2. Technical internals

### Architecture and data path

Scapy sits on top of Python and uses libpcap for live capture on Linux and Npcap on Windows for sending and receiving. Its core is a layer stack with automatic decoding and encoding.

```mermaid
flowchart TD
  A["PCAP file or interface"] --> B["PcapReader or sniff"]
  B --> C["Layer decoder"]
  C --> D["Packet objects"]
  D --> E["Field access and filtering"]
  E --> F["Analysis script"]
  F --> G["Derived text or new PCAP"]
  F --> H["Optional send in isolated lab"]
```

The diagram shows two paths from the analyst's script. The passive path reads packets and writes derived output. The active path sends crafted packets and is restricted to isolated labs. The decoder turns bytes into layer objects. Field access reads named values. The analysis script applies the investigator's logic.

### Layer model and field access

Each protocol is a class with named fields. A packet is built by stacking layers with the `/` operator, for example `IP()/TCP()`. Once decoded, fields are read as attributes such as `packet[IP].src` or `packet[TCP].dport`. A layer may be absent, so scripts must test with `haslayer()` or `in` before reading. Accessing a missing layer raises an exception, which is a common scripting error.

The `summary()` method prints a one-line description of a packet. The `show()` method prints the full layer tree. The `ls()` function lists fields of a layer type. These are the main inspection tools when learning the structure of an unfamiliar capture.

### Input and output formats

Scapy reads classic PCAP files with `rdpcap` and `PcapReader`. Recent versions also include a PCAPNG (PCAP Next Generation) reader, but support should be verified in the installed version. It writes PCAP with `wrpcap` and `PcapWriter`. It can also export packet bytes and field values to text or JSON (JavaScript Object Notation) through ordinary Python file handling.

When writing a derived capture, the analyst must remember that the output is a new evidence item. It needs a new name, a hash, and an entry in the evidence log. The original capture is never rewritten.

Scapy also preserves the link-layer type when it writes a capture in most cases. If a script builds packets from scratch, the resulting file has the link type chosen by the layer stack, usually Ethernet. An analyst who later opens that file in Wireshark should confirm the link type, because a mismatch produces confusing decode results. This is a small but practical check before a synthetic capture is used for teaching.

### Sending and receiving

Scapy provides `sr` for send-and-receive at layer 3 (the network layer) and `srp` at layer 2 (the data-link layer). The `send` function transmits without waiting for replies. These functions require privileges and a live interface. Their use in this domain is limited to generating synthetic laboratory traffic with known content, such as a controlled DNS query from a test client. No scanning, flooding, or targeting of external systems is described.

## 3. Forensic analysis

### Observable evidence

Scapy exposes every decoded field in a packet. Observations include addresses, ports, flags, timestamps, protocol identifiers, and payload bytes. It does not interpret those observations. It does not decide whether a pattern is malicious. That decision stays with the analyst and follows [[Scientific-Method-in-Digital-Investigations]].

Because Scapy is a library, the analyst chooses exactly what to record. This is both a strength and a risk. A script that omits a field will never show it. A report based on such a script must state which fields were extracted, so a reviewer knows the scope of the observation.

### Artifact creation and storage location

Derived artifacts are created only when the script writes them. A script may write to the current directory unless the analyst specifies a path. Forensic practice requires an explicit derived directory and a hash of every output. Scapy itself writes no hidden evidence files when reading a capture.

Packet crafting creates a different class of artifact: synthetic traffic. Such traffic is evidence of the laboratory exercise, not evidence of an incident. It must be labelled clearly as synthetic and kept separate from case evidence. Mixing a generated capture with an acquired one would corrupt the analysis.

### Recovery method

To recover a value, the analyst selects packets and reads the field. For example, a DNS query name is read from the DNS layer. A payload is read from the Raw layer. The recovered values are written to a derived file. If a full session is needed, Scapy can group packets by address and port pairs, but a dedicated tool such as [[Wireshark]] is usually clearer for stream reconstruction.

### Supported and unsupported conclusions

Scapy can support statements about the bytes in a capture and the fields decoded from them. It cannot prove that a capture is complete. It cannot attribute traffic to a person. It cannot decrypt encrypted payloads. Its decoders may fail on malformed packets, and a failed decode must be reported as uncertainty rather than silently skipped.

### Alternative explanations

When Scapy reveals an unusual field value, the analyst must consider benign causes. An odd TCP flag combination may be a non-standard implementation, a deliberate evasion, or corruption. A strange payload may be a proprietary protocol. The script reports the value; the analyst provides the explanation and the test that would confirm it.

The same caution applies to generated traffic. A synthetic packet crafted for a lab has exactly the fields the script wrote. If an analyst later forgets that the capture was synthetic, those fields can look like evidence of an attack. For that reason every synthetic file should carry the word `synthetic` in its filename and a corresponding entry in the evidence log. The risk is not theoretical; it is a common way that teaching material leaks into real reports.

### Reliability and correlation

Reliability depends on the decoder and the script. A script with a logic error can produce a clean-looking but wrong result. Analysts should validate a new script against a small capture whose contents are known, ideally a synthetic capture generated in the lab. Correlation with other sources uses address, port, and time keys, with timestamps normalised to UTC (Coordinated Universal Time) first. [[Network-Timeline-Analysis]] describes the broader process.

## 4. Practical implementation

### Installation

Install Python 3, then install Scapy with the package manager:

```bash
python3 -m pip install scapy
```

On Linux, live capture and sending require root privileges or appropriate capabilities. On Windows, install Npcap and select the option that allows it to be used by Python programs. For offline reading of captures, no special driver is needed. Version differences matter, so record the output of `scapy.__version__` with every script result. All code below is illustrative and labelled `NOT_TESTED`; it was not executed in this environment.

### Commands and functions

The most used functions are:

- `rdpcap(path)`: read a PCAP file into a list.
- `PcapReader(path)`: read a file as an iterator, which uses less memory.
- `wrpcap(path, packets)`: write packets to a PCAP file.
- `sniff(iface=..., filter=..., count=...)`: capture from an interface with a BPF (Berkeley Packet Filter) filter.
- `haslayer(LayerClass)`: test whether a packet contains a layer.
- `summary()` and `show()`: inspect packets.
- `ls(LayerClass)`: list the fields of a layer.

### Example 1: list DNS query names

```python
from scapy.all import rdpcap, DNS, IP

packets = rdpcap("evidence/case01-working.pcap")
for pkt in packets:
    if pkt.haslayer(IP) and pkt.haslayer(DNS) and pkt[DNS].qd is not None:
        print(pkt.time, pkt[IP].src, pkt[DNS].qd.qname.decode())
```

Objective: extract a timestamp, source address, and query name for each DNS query. Dependencies: Python 3 and Scapy. Structure: the script reads all packets, tests for a DNS layer with a question section, and prints three values. Key functions: `rdpcap` loads the file, the two `haslayer` tests avoid errors on frames without an IP or DNS layer, and `.decode()` converts bytes to text. Execution: run from the case directory with `python3 script.py`. Expected output: one line per query, such as `1764234000.12 192.0.2.10 example.com.` Interpretation: each line is an observation; the trailing dot is the DNS root notation. Error handling: the layer tests prevent exceptions when a frame is not IP or not DNS, and the question-section test prevents a null access. Evidence implications: redirect output to a derived file and hash it. Limitations: loading a large capture into memory may be slow; use `PcapReader` for big files.

### Example 2: count packets by protocol

```python
from scapy.all import PcapReader, IP, TCP, UDP, ICMP

counts = {"tcp": 0, "udp": 0, "icmp": 0, "other": 0}
for pkt in PcapReader("evidence/case01-working.pcap"):
    if not pkt.haslayer(IP):
        continue
    if pkt.haslayer(TCP):
        counts["tcp"] += 1
    elif pkt.haslayer(UDP):
        counts["udp"] += 1
    elif pkt.haslayer(ICMP):
        counts["icmp"] += 1
    else:
        counts["other"] += 1
print(counts)
```

Objective: produce a protocol count for triage. Dependencies: Python 3 and Scapy. Structure: a dictionary holds counters, and an iterator reads the file without loading everything. Expected output: a dictionary such as `{'tcp': 120, 'udp': 40, 'icmp': 2, 'other': 0}`. Interpretation: counts describe captured packets only. Errors: a missing layer is handled by the `haslayer` tests. Limitations: encapsulated traffic may be counted by its outer protocol.

### Example 3: generate a synthetic lab capture

```python
from scapy.all import IP, UDP, DNS, DNSQR, wrpcap

test_dns = IP(dst="192.0.2.53") / UDP(dport=53) / DNS(rd=1, qd=DNSQR(qname="lab.example"))
wrpcap("derived/synthetic-dns.pcap", [test_dns])
```

Objective: create a small capture with a known DNS query for teaching and script testing. Dependencies: Python 3 and Scapy on an isolated lab host. Structure: a DNS query packet is built from stacked layers and written to a new file. Expected output: a small PCAP file containing exactly one packet. Interpretation: the file is synthetic and must be clearly labelled as such in every record. Error handling: verify the file with `rdpcap` and print `summary()` before use. Evidence implications: never place a synthetic capture in the evidence store. Limitations: no reply is generated, so it does not model a full transaction. This example builds a packet but does not send it, which keeps it passive.

### Example 4: write a derived capture with a filter

```python
from scapy.all import PcapReader, wrpcap, IP

selected = []
for pkt in PcapReader("evidence/case01-working.pcap"):
    if pkt.haslayer(IP) and pkt[IP].dst == "198.51.100.20":
        selected.append(pkt)
wrpcap("derived/to-suspect.pcap", selected)
```

Objective: create a smaller working capture for one destination. Dependencies: Python 3 and Scapy. Structure: an iterator reads the input, a conditional selects matching packets, and a writer saves them. Expected output: a new PCAP file with no terminal text. Interpretation: the output is derived evidence and must be hashed. Error handling: the layer test prevents exceptions on non-IP frames. Limitations: the filter reads decoded addresses, so malformed frames may be skipped, and the file holds only captured packets.

### Example 5: inspect one packet

```python
from scapy.all import rdpcap

pkt = rdpcap("evidence/case01-working.pcap")[0]
pkt.show()
```

Objective: display the full layer tree of the first packet. The `show` method prints each layer and its fields. Expected output: an indented listing beginning with the frame metadata and proceeding through the protocol layers. Interpretation: use this to confirm that the decoder understood a packet before trusting a field extraction. Limitations: output can be long for packets with many layers.

### Workflow summary

1. Hash the acquired capture and make a working copy.
2. Write the smallest script that answers the question.
3. Test it against a synthetic capture with known content.
4. Run it against the working copy and write output to a derived directory.
5. Hash every derived file and record the script and library version.
6. Verify a sample of results in Wireshark.

## 5. Advanced techniques

### Automation and testing

Scapy scripts can be version-controlled and reviewed, which makes them suitable for repeatable analysis. A good practice is to keep a small synthetic capture beside the script as a regression test. When a library upgrade changes behaviour, the test reveals the change before it affects a case. Record the Scapy and Python versions in the script output.

### Timelines and correlation

Packet timestamps in Scapy are epoch seconds. They can be merged with log timestamps after timezone normalisation. Use a common key such as address or session to join records. [[Event-Correlation]] covers the general method. Be aware that Scapy reports the timestamp recorded in the capture, not a corrected time.

When building a timeline, write the epoch value and the original timestamp string into the derived file together. If the capture clock later proves to be wrong, the original value is still available for audit. This is the same principle applied to log timestamps in [[Timestamp-Formats]]: keep the raw value and the normalised value side by side rather than overwriting one with the other.

### Encrypted evidence

Scapy decodes headers but not encrypted application data. It can read TLS (Transport Layer Security) record headers and expose handshake metadata if those layers are present, but it cannot decrypt payloads. Report metadata as metadata. Do not infer content from packet size alone without support.

### Large-scale processing

Use `PcapReader` instead of `rdpcap` for large files because it iterates rather than loading everything. Avoid storing every packet in a list. Write results incrementally to a derived file. For very large captures, use [[Zeek]] or [[TShark]] to carve a window first.

A second performance concern is field extraction. Reading a field from every packet in Python is far slower than a compiled dissector. For a one-off question that cost is acceptable. For a repeated pipeline, prefer a command-line tool and use Scapy only for the parts that need custom logic. Record the trade-off in the notes so a reviewer understands why a particular tool was chosen.

### Anti-forensic indicators and limits

Scapy decoders may fail on fragmented or malformed traffic. A script that skips such packets can create a blind spot. Count the skipped packets and report the count. Crafted packets can be used in a lab to test how a tool handles unusual flags, but the results describe the lab, not an incident.

> [!warning]+ Scope warning
>
> Packet sending with Scapy is permitted only on isolated laboratory networks with explicit authorisation. Reading and decoding saved captures is passive and is the normal forensic use of this library.

## References

- [Scapy Documentation](https://scapy.readthedocs.io/en/latest/) — Scapy project. Current documentation. Accessed 2026-11-27.
- [Scapy GitHub repository](https://github.com/secdev/scapy) — Scapy project. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [tshark man page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation. Accessed 2026-11-27.
- [RFC 5737: IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 2606: Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
