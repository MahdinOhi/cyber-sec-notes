---
title: Scapy Tool
aliases:
  - Scapy
tags:
  - digital-forensics
  - forensics-tools
  - network-forensics
  - python
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Network Tools
difficulty: advanced
---

# Scapy Tool

> [!info]+ Key idea
>
> Scapy is a current Python library and interactive shell for constructing, sending, sniffing, and dissecting packets. In forensics it is used to parse PCAP files, inspect protocol fields, and generate controlled test traffic in authorized labs.

This note follows five depth levels: fundamentals, technical internals, forensic analysis, practical implementation, and advanced usage. Outputs shown are illustrative. Code validation is NOT_TESTED because no commands were executed during writing.

> [!warning+] Dual-use capability
>
> Scapy can generate arbitrary network traffic. Use that capability only in isolated, authorized labs. For evidence work, prefer read-only functions such as `rdpcap` on preserved capture files.

---

## 1. Fundamentals: definition, purpose, and terminology

### Tool overview

Scapy is a Python package created by Philippe Biondi. It provides classes for network protocols and functions to send, receive, capture, and dissect packets. It can run as an interactive shell or as an imported library in scripts.

Scapy is current and maintained. It is not a historical tool. It differs from [[Wireshark-Tool]] because it is programmable and can create packets as easily as it reads them.

### Purpose and why it exists

Packet analysis tools often hide the bytes behind a user interface. Scapy exposes packets as Python objects. An examiner can build a packet layer by layer, inspect each field, and write custom parsers for unusual protocols.

Typical forensic uses include:

- Reading PCAP files with `rdpcap`.
- Iterating over packets and selecting fields.
- Counting protocol occurrences with Python logic.
- Generating controlled traffic for lab validation.
- Testing how other tools handle crafted packets.

### Importance in cybersecurity

Scapy is widely used in security education and research. Its flexibility makes it useful for experiments that other tools cannot express. In casework, its role is mainly parsing and validation, not automated attribution.

### Supported operating systems

Scapy runs on Linux, macOS, and Windows. Raw capture and sending usually require elevated privileges. On Windows, Npcap is commonly needed.

### Supported evidence formats

Scapy reads PCAP files through `rdpcap`. PCAPNG support depends on the version and underlying reader. For broad PCAPNG support, use [[TShark-Tool]] or [[Wireshark-Tool]].

### Current status and licensing

Scapy is maintained open-source software. The official site and documentation are authoritative.

### Key terminology

- Layer: a protocol object such as `Ether`, `IP`, or `TCP`.
- Packet stack: layers combined with the `/` operator.
- `rdpcap`: function that reads a PCAP file into a packet list.
- `wrpcap`: function that writes packets to a PCAP file.
- `sniff`: function that captures live packets.
- `sr`: function that sends a packet and receives responses.
- Dissection: interpreting raw bytes as protocol fields.

---

## 2. Technical internals: architecture and data structures

### Object model

Scapy represents each protocol as a Python class. A packet is a stack of layered objects. Fields are attributes that can be read or modified. The `/` operator stacks layers in protocol order.

```mermaid
flowchart TD
  A["Raw PCAP bytes"] --> B["rdpcap reader"]
  B --> C["Packet object list"]
  C --> D["Layer objects"]
  D --> E["Field access"]
  E --> F["Custom filters and counts"]
  F --> G["Derived report"]
  H["Crafted layers"] --> I["Packet stack"]
  I --> J["Send in authorized lab"]
```

The diagram separates read-only forensic analysis from traffic generation. The left path reads evidence. The right path creates test traffic and must stay in a lab.

### Dissection mechanism

When Scapy reads bytes, it applies its layer guesses to build objects. Fields become accessible by name, such as `pkt[IP].src` for a source address. Unknown or malformed protocols may be stored as raw payload.

### Reading and writing

`rdpcap` returns a list-like object of packets. `wrpcap` writes a list of packets to a PCAP file. Writing derived packet subsets is safe as long as the original capture is preserved.

### Live capture and sending

`sniff` captures live packets with a filter. `send`, `sr`, and related functions transmit packets. These functions require privileges and must be used only with authorization.

---

## 3. Forensic analysis: evidence, artifacts, and interpretation

### Observable evidence

Scapy exposes packet fields as Python values. An examiner can inspect addresses, ports, flags, payload bytes, and protocol-specific attributes. Each value is derived from capture bytes.

### Recovery mechanisms

Scapy does not carve files or reassemble complex sessions in the way Wireshark does. It can extract payload bytes and write selected packets. For full reassembly use [[Wireshark-Tool]] or [[NetworkMiner-Tool]].

### Supported conclusions

Reasonable conclusions include:

- A packet with given fields exists in the capture.
- A count of packets matching a Python condition has a given value.
- A payload contains a given byte sequence.

### Unsupported conclusions

Scapy output alone does not prove:

- Who generated traffic.
- That the capture is complete.
- That a crafted reproduction matches the original event in every way.
- That a source address maps to a person.

### Alternative explanations and reliability

Custom parsing logic can contain errors. Layer detection can misclassify unusual protocols. Validate scripts against known captures before casework. State alternatives.

### Correlation

Use Scapy to validate findings from [[Zeek-Tool]] and [[Suricata-Tool]]. Compare extracted payloads with [[TShark-Tool]] field output. Correlate addresses with logs in `08-Log-Analysis/`.

---

## 4. Practical implementation: installation, interface, and commands

### Installation and dependencies

Typical steps:

1. Install Python 3.
2. Install Scapy with the package manager: `pip install scapy`.
3. On Windows, install Npcap for capture support.
4. Confirm the version by importing the package.
5. Prepare a working-copy PCAP and a case output directory.

### Interface

Scapy can run as an interactive shell with the `scapy` command or be imported into Python scripts. For forensic work, scripts are preferred because they are reproducible.

### Command-line options and key functions

The `scapy` launcher starts an interactive shell. Common startup options include `-h` for help and loading a script file as the final argument. Option availability varies by version, so confirm with the installed help command. Most forensic work uses the Python API described below rather than launcher flags.

| Function | Purpose |
|---|---|
| `rdpcap(path)` | Read a PCAP file into a packet list |
| `wrpcap(path, packets)` | Write packets to a PCAP file |
| `sniff(iface=..., filter=..., count=...)` | Capture live packets |
| `pkt.summary()` | Print a short packet summary |
| `pkt.show()` | Print full packet details |
| `Hexdump(pkt)` | Show hexadecimal packet bytes |
| `sr(pkt)` | Send a packet and receive responses in a lab |
| `ls()` | List available protocol classes |

### Practical example: counting TCP SYN packets

Objective: count TCP SYN packets in a preserved capture using a Python script.

Prerequisites: Python 3 and Scapy installed, a working-copy PCAP, and a case output directory.

```python
# Objective: count TCP SYN packets in a preserved PCAP file.
# Dependencies: Python 3 and the scapy package.
# Install: pip install scapy
# Execution: python3 count_syn.py /evidence/capture_work.pcap
from scapy.all import rdpcap, TCP, IP
import sys

path = sys.argv[1]
packets = rdpcap(path)

count = 0
for pkt in packets:
    if IP in pkt and TCP in pkt:
        flags = pkt[TCP].flags
        if flags & 0x02 and not flags & 0x10:  # SYN set, ACK not set
            count += 1

print("SYN packet count:", count)
```

The script reads a capture read-only and prints a count. It does not send traffic. The flag check uses numeric values where `0x02` is SYN and `0x10` is ACK, which are standard TCP flag bits.

#### Example input

A PCAP file containing a TCP three-way handshake and other traffic.

#### Expected output (illustrative, NOT_TESTED)

```text
SYN packet count: 3
```

The value is illustrative. Never report it as a real result.

#### Output interpretation

Observation: the script counted three SYN-only packets. Interpretation: three SYN attempts appeared in the capture. Unsupported conclusion: three users attempted connections. Retries and scanners can also produce SYNs.

#### Common errors

- Module not found: Scapy is not installed in the active Python environment.
- File not found: the path is wrong.
- Permission denied: the capture file is not readable.
- Unexpected count: the flag logic does not match the intended condition.

#### Troubleshooting

Test the script on a small synthetic capture with known SYN packets. Use `pkt.show()` to inspect fields. Validate the flag values. Record the script and version with the case.

---

## 5. Advanced usage: lab traffic generation and correlation

### Controlled traffic generation

Scapy can craft packets for lab validation. For example, a simple TCP SYN can be sent to a local host to confirm capture behavior. Use an isolated network and never send traffic to systems you do not own or are not authorized to test.

```python
# Objective: craft and send a single TCP SYN in an authorized lab.
# Dependencies: Python 3, scapy, elevated privileges, isolated lab network.
# Install: pip install scapy
from scapy.all import IP, TCP, send

pkt = IP(dst="192.0.2.10") / TCP(dport=80, flags="S")
send(pkt)
```

The script builds an IP packet with a TCP SYN and sends it. The address uses a documentation range. Do not use this outside a controlled lab.

### Custom protocol parsing

Scapy can be extended with custom layer definitions for unusual protocols. Validate custom layers against synthetic bytes before use. Store parser code with the case record.

### Cross-source correlation

Extract fields from PCAP with Scapy and compare them with [[Zeek-Tool]] logs and [[Suricata-Tool]] alerts. Use Python to join records by address and time. Treat joined output as derived evidence.

### Large captures

Scapy loads packets into memory with `rdpcap`. Very large captures may exhaust memory. Use TShark for initial filtering, then read a smaller subset with Scapy.

### Anti-forensic indicators

Malformed packets and unusual flag combinations can be inspected directly. They can indicate scanning, broken implementations, or capture corruption. State alternatives.

---

## Evidence-integrity considerations

- Analyze preserved working-copy captures with read-only functions.
- Record evidence identifier, source, collector, date, time, timezone, acquisition method, tool name and version, hash algorithm and value, verification status, storage location, transfer history, and examination history.
- Keep generated traffic strictly in authorized labs and never mix it with evidence networks.
- Store scripts and versions with the case record.
- Keep captures, derived outputs, and reports separate.
- A matching hash supports integrity. It does not establish authenticity.
- Do not claim that an address identifies a person without supporting context.

---

## Limitations

- Python scripts require validation before casework.
- `rdpcap` can consume memory on large captures.
- PCAPNG support depends on version and reader.
- Layer detection can misclassify unusual protocols.
- Traffic generation is dual-use and restricted to labs.
- No built-in graphical analysis or timeline view.

---

## Tool selection and comparative context

Scapy is a Python packet library. It is not a packet analyzer in the same sense as Wireshark. Selection depends on whether the goal is parsing, scripting, or generating traffic.

| Need | Better fit | Reason |
|---|---|---|
| Programmatic packet parsing | Scapy | Python objects for every layer |
| Interactive packet inspection | [[Wireshark-Tool]] | Rich graphical views |
| High-volume field extraction | [[TShark-Tool]] | Optimised command-line output |
| Structured connection logs | [[Zeek-Tool]] | Event-based records |
| Controlled lab traffic generation | Scapy | Arbitrary packet construction |

Scapy is strongest when the question requires custom logic that no existing tool supports. It is weaker for large captures because `rdpcap` loads packets into memory.

Licensing is not a constraint. Scapy is open source. Privileges are the practical gate for capture and sending.

A common mistake is using Scapy's traffic-generation functions on a network that is not authorized. Those functions are dual-use. Keep generation in an isolated lab.

Another mistake is trusting a custom parser without validation. Validate layer definitions against synthetic packets with known content before using them on evidence.

---

## Additional worked example: extracting HTTP hostnames

Objective: extract unique HTTP host headers from a preserved capture with a Python script.

Prerequisites: Python 3, Scapy installed, a working-copy PCAP, and a case directory.

```python
# Objective: extract unique HTTP Host values from a preserved PCAP.
# Dependencies: Python 3 and scapy.
# Install: pip install scapy
# Execution: python3 hosts.py /evidence/capture_work.pcap
from scapy.all import rdpcap, TCP, Raw
import sys

packets = rdpcap(sys.argv[1])
hosts = set()

for pkt in packets:
    if TCP in pkt and Raw in pkt:
        payload = bytes(pkt[Raw].load)
        if payload.startswith(b"GET ") or payload.startswith(b"POST "):
            for line in payload.split(b"\r\n"):
                if line.lower().startswith(b"host:"):
                    hosts.add(line.split(b":", 1)[1].strip().decode("utf-8", "replace"))

for host in sorted(hosts):
    print(host)
```

The script reads a capture and prints unique host values. It does not send traffic. The simple line split is illustrative and will not handle every malformed request. Validate on known traffic before casework.

#### Example input

A PCAP containing several HTTP requests with host headers.

#### Expected output (illustrative, NOT_TESTED)

```text
www.example.com
example.org
```

These values are illustrative. Never report them as captured evidence.

#### Output interpretation

Observation: two host values were extracted. Interpretation: those headers appeared in the capture. Unsupported conclusion: a person visited the sites at a known time.

#### Error handling

If no hosts are found, confirm the traffic is unencrypted HTTP. If decoding produces replacement characters, the header may not be UTF-8. Use [[TShark-Tool]] to cross-check.

---

## Reporting and documentation checklist

Record the following for each Scapy analysis.

- The capture path, size, and hash.
- The Python and Scapy versions.
- The complete script and its hash.
- The functions used and whether any were write-capable.
- Validation performed on synthetic traffic.
- The output path and hash of derived results.
- Confirmation that no traffic was sent to evidence systems.
- Cross-checks with [[TShark-Tool]].
- Alternatives for each extracted value.

---

## Extended discussion: read-only discipline with a dual-use library

Scapy can read packets and create them with the same few lines of code. That closeness is useful in teaching and dangerous in evidence work. An examiner who copies a snippet from a lab exercise into a case script may accidentally include a `send` or `sr` call. Such a call would put packets on the network, potentially changing the environment being investigated.

The safest discipline is to separate scripts by purpose. Analysis scripts import only reading functions and never import sending functions. Lab scripts that generate traffic live in a different directory with a clear name. Before running any script on evidence, read every line and confirm that no sending function is present.

Memory is a second concern. `rdpcap` builds a Python list of packet objects. A capture with millions of packets can exhaust memory. Use [[TShark-Tool]] to filter the capture first, then read the smaller result with Scapy. This preserves the full capture as evidence while keeping the working set small.

Parsing is a third concern. Scapy's layer detection is flexible but not infallible. Unusual protocols, malformed packets, and proprietary encapsulation can be misread. Validate with `pkt.show()` on a sample and compare with a verbose TShark view. If a custom layer is written, store it with the case.

Finally, remember that a Python object is not a fact. It is a representation produced by code. The report should cite the capture and the script, not the object. This habit keeps the evidence chain intact.

---

## Extended discussion: validating custom parsing logic

Custom parsing is the main reason to use Scapy in forensics. It is also the main source of error. A parser that works on one capture can silently misread another.

Validation starts with synthetic data. Build a small PCAP containing packets with known fields. Include at least one negative case, such as a packet that should not match. Run the script and compare the output with the known values. Store the synthetic capture and its hash with the case so the validation can be repeated.

Layer assumptions are the next risk. Scapy decides which layers are present based on bytes and its own definitions. A protocol that looks like another protocol can be misclassified. Inspect sample packets with `show()` and compare with a verbose TShark view. If they disagree, resolve the difference before using the parser on evidence.

Field interpretation is a third risk. Some fields are numeric, some are enumerated, and some are byte strings. Converting a byte string to text with the wrong encoding produces replacement characters. Converting an enumerated value to a label requires a correct mapping. Record the mapping in the script comments.

Error handling should be explicit. A script that raises on the first malformed packet may stop before producing useful output. A script that silently skips malformed packets may miss important evidence. Choose the behavior deliberately and document it. Log the number of packets skipped.

Finally, keep the evidence chain intact. The script does not replace the capture. Cite both in the report. If the script is changed after a report is written, re-run it and compare results. Treat the new output as a new derived artifact rather than overwriting the original analysis.

---

Scapy also supports reading packets from a live interface with `sniff`. That function is read-only with respect to the network, but it still requires privileges and it still changes the analyst's system through the capture process. Treat live sniffing as an acquisition activity with its own authorization and logging requirements. Prefer a preserved PCAP for casework.

When a capture is large, filter first with [[TShark-Tool]] and write a smaller PCAP. Read that smaller file with Scapy. The original capture stays intact and the derived subset is clearly labeled. This pattern combines the speed of a compiled analyzer with the flexibility of Python.

---

This discipline keeps the dual-use nature of Scapy under control. The analysis path stays read-only and evidence-focused, while the generation path stays in the lab where it belongs. A report that cites Scapy output should name the script and the capture, not just the Python object that was printed.

---

## Related notes

- [[Wireshark-Tool]] — graphical packet inspection.
- [[TShark-Tool]] — scripted field extraction at scale.
- [[Zeek-Tool]] — structured logs for correlation.
- [[Suricata-Tool]] — signature-based alerts.
- [[Packet-Capture]] — capture principles.
- [[Evidence-Integrity]] — governing rules for derived output.

For topics outside this domain, use path text: `01-Networking-Fundamentals/`, `03-Network-Security/`, `08-Log-Analysis/`.

---

## References

- [Scapy](https://scapy.net/) — Scapy community. Accessed 2026-11-27.
- [Scapy Documentation](https://scapy.readthedocs.io/) — Scapy contributors. Accessed 2026-11-27.
- [Wireshark](https://www.wireshark.org/) — Wireshark Foundation and community. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
