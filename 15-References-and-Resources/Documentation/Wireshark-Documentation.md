---
title: Wireshark Documentation
module: References and Resources
category: Tool Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - wireshark
  - packet-analysis
  - networking
url: https://www.wireshark.org/docs/
related_modules:
  - "01-Networking-Fundamentals"
  - "03-Network-Security"
  - "05-Linux-and-Ethical-Hacking-Tools"
  - "09-Digital-Forensics"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Wireshark Documentation

> [!info]+ Key idea
>
> The official Wireshark documentation explains capture, display filters, protocol dissection, and command-line analysis. This note shows how to use the User's Guide and display filter reference during networking and forensics labs.

> [!important]+ Capture and display filters are different
>
> A capture filter decides what Wireshark records. A display filter decides what Wireshark shows from an existing capture. The documentation separates them, and a learner must know which one a question refers to.

## Introduction

Wireshark is a network protocol analyser. It captures packets from a network interface and decodes them into readable protocol fields. It is used for learning protocols, troubleshooting networks, and examining evidence in forensics labs.

The documentation is published by the Wireshark Foundation. The docs portal at `https://www.wireshark.org/docs/` was fetched successfully on 2026-11-27. The User's Guide at `https://www.wireshark.org/docs/wsug_html_chunked/` and the display filter reference at `https://www.wireshark.org/docs/dfref/` were also reached.

This note explains the documentation set. It does not replace the Wireshark filters cheat sheet in `15-References-and-Resources/Cheat-Sheets/`.

## Reference record

| Field | Value |
|---|---|
| Official organization | Wireshark Foundation |
| Documentation name | Wireshark User's Guide, display filter reference, man pages, developer guide |
| Official URL | https://www.wireshark.org/docs/ |
| Purpose | Document capture, filtering, dissection, statistics, and command-line analysis |
| Main sections | User's Guide, display filter reference, man pages, developer guide, FAQ, wiki |
| Important technical topics | Capture filters, display filters, protocols, follow stream, TLS decryption, tshark, statistics |
| Version information | Documentation follows Wireshark releases; use the version that matches your installation |
| Target audience | Networking students, analysts, administrators, forensics learners |
| Recommended starting point | User's Guide chapters on capturing and filtering, then the display filter reference |
| Related vault modules | `01-Networking-Fundamentals`, `03-Network-Security`, `05-Linux-and-Ethical-Hacking-Tools`, `09-Digital-Forensics`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Capture permissions vary by platform; TLS decryption needs keys; protocol support is broad but not exhaustive |
| Last verified | 2026-11-27 |

## Main sections

### User's Guide

The User's Guide is a complete book in HTML form. It covers installation, capturing, display filters, packet viewing, following streams, statistics, and command-line use. A learner should begin with the chapters on capturing and filtering. Those two chapters unlock most lab work.

### Display filter reference

The display filter reference lists every protocol and field that can be used in a display filter. Each entry shows the field name, its type, and a short description. This is the page you open when a filter does not work because the field name is wrong.

### Man pages

The man pages document the command-line tools, including `tshark`, `editcap`, `mergecap`, and `text2pcap`. They are useful for scripting and forensics work.

### Developer guide and FAQ

The developer guide explains dissectors and packet decoding internals. The FAQ answers common questions about permissions, decryption, and performance. A learner should read the FAQ when Wireshark does not see an interface or cannot decrypt traffic.

## Important technical topics

### Capture filters

A capture filter uses the Berkeley Packet Filter syntax. It is applied before packets are stored. The User's Guide explains the syntax and gives examples such as filtering by host or port. A capture filter reduces file size and system load.

### Display filters

A display filter uses Wireshark's own syntax. It is applied to packets already in a capture. The reference gives exact field names. A learner can combine fields with logical operators and compare values.

```text
tcp.port == 443
http.request.method == "GET"
ip.addr == 192.0.2.10
```

These examples use an address from a documentation range reserved for examples. They are syntax illustrations, not captured data. The display filter reference explains each field.

### Protocol dissection

Wireshark decodes packets into layers. Each protocol has a dissector that interprets fields. The User's Guide explains how to expand protocol trees and read field values. A learner should compare the decoded fields with the RFC text in `[[RFC-Index]]`.

### Following a stream

The follow stream feature reassembles a conversation into readable text. It is useful for HTTP and other text-based protocols. The User's Guide explains how to select a stream and interpret the output.

### TLS decryption

Wireshark can decrypt TLS traffic when it has the right key material. The documentation explains the requirements. A learner should not expect to decrypt a session without keys. This is an important limitation to understand during a lab.

### Command-line analysis

`tshark` performs capture and analysis from a terminal. The man page documents its options. It is useful for repeatable lab exercises and for processing saved captures.

## Navigating the documentation

The following diagram shows how to move from a capture question to a verified filter.

```mermaid
flowchart TD
  A["Packet question"] --> B["Capture a small local trace"]
  B --> C["Open the User's Guide chapter"]
  C --> D{"Capture or display filter"}
  D -->|Capture| E["Use capture filter syntax"]
  D -->|Display| F["Open display filter reference"]
  E --> G["Apply and inspect"]
  F --> G
  G --> H["Compare fields with the RFC"]
  H --> I["Record the filter"]
```

The diagram includes a step that compares decoded fields with the RFC. That step is what turns a tool exercise into protocol learning. A learner who only clicks through packets remembers little.

A practical sequence for a learner studying TCP looks like this. Capture a short trace in a local lab. Open the User's Guide chapter on display filters. Filter for TCP. Expand a packet and read the flags. Open `[[RFC-793-TCP]]` and compare the field names.

```text
https://www.wireshark.org/docs/
https://www.wireshark.org/docs/wsug_html_chunked/
https://www.wireshark.org/docs/dfref/
```

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Documentation portal | Links to all guides | Starting a search |
| User's Guide | Complete workflow guide | Learning capture and filters |
| Display filter reference | Exact field names | Building a filter |
| Man pages | Command-line tools | Scripted analysis |
| FAQ | Common problems | Permissions and decryption issues |
| Developer guide | Dissector internals | Advanced protocol work |

> [!warning]+ Authorized capture only
>
> Capture only on networks you own or are authorized to monitor. A capture can contain credentials and personal data. Store lab traces securely and delete them when the exercise ends.

## Practical example

A learner wants to confirm the fields of a TCP handshake. Capture a short trace between two local machines. Filter for TCP in the display filter bar. Select the first three packets of a connection. Expand the TCP section and read the flags. Compare them with the RFC note.

```text
1. Capture a short local trace
2. Apply a display filter
3. Select three handshake packets
4. Read the flags
5. Record the observation
```

No packet values are fabricated. The observation depends on your capture. The documentation explains the tool; the RFC explains the protocol.

## Target audience and prerequisites

The User's Guide suits beginners with basic networking knowledge. The display filter reference is a lookup tool for all levels. The developer guide is for advanced learners. A learner should know what an IP address, a port, and a protocol are before starting.

## Reliability and limitations

Wireshark documentation is a primary source maintained by the project. It matches the release it was published with. Check your installed version before relying on a field name or an option.

The tool decodes packets but does not interpret intent. A learner must understand the protocol to draw conclusions. The documentation explains the fields; RFC material explains the rules.

Capture permissions depend on the operating system. The FAQ explains the options. Do not bypass system permissions on a machine you do not control.

## Recommended starting point

Read the User's Guide chapters on capturing and display filters. Capture a small trace in a local lab. Write three display filters and record what each shows. Then open the display filter reference and look up one field you used.

For protocol depth, pair each capture with the relevant RFC note in `[[RFC-Index]]`. For command-line work, read the `tshark` man page.

## Related vault notes

- [[Nmap-Documentation]] — generates traffic worth inspecting.
- [[OpenSSL-Documentation]] — explains the TLS material that affects decryption.
- [[RFC-Index]] — provides protocol specifications for comparison.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `01-Networking-Fundamentals/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Why does Wireshark see no interfaces? Check capture permissions for your operating system. The FAQ explains the options.

Why does a filter return nothing? Check the field name in the display filter reference. A wrong field name is the most common cause.

Can Wireshark decrypt TLS without keys? No. The documentation states the key material requirements. Treat encrypted content as opaque unless you have the keys and permission.

## Common mistakes

The first mistake is confusing capture filters with display filters. A capture filter limits what is recorded. A display filter limits what is shown. They use different syntax. The documentation separates them clearly. A learner should name which one they mean in every note.

The second mistake is using a field name from memory. Field names differ between protocols and versions. The display filter reference is the authority. Open it when a filter returns an error.

The third mistake is expecting to decrypt TLS without key material. The documentation states the requirements. If you do not have the keys and permission, treat the payload as opaque.

The fourth mistake is treating a decoded field as proof. Wireshark shows what a packet contains. It does not explain why a host sent it. Protocol rules belong in the RFC notes reachable through `[[RFC-Index]]`.

## Practice plan

A learner can build a strong routine from the User's Guide. Capture a short trace in a local lab. Write one capture filter and one display filter. Save the trace. Open a packet and expand every layer. Write one sentence for each layer describing what it does.

For protocol study, use this order. Start with Ethernet and IP. Move to TCP or UDP. Then study DNS and HTTP. Finish with TLS, which builds on the earlier layers. At each step, compare the decoded fields with the corresponding RFC note.

For tool study, learn `tshark` after the graphical interface. The man page documents the options. A repeatable command is useful when you need to process several traces.

Store captures securely. They can contain credentials and personal data. Delete lab traces when the exercise ends. Do not capture on a network you do not control.

## Deep dive: four areas of the documentation

### Capture filters

A capture filter uses the Berkeley Packet Filter syntax. It is applied before packets are stored. The User's Guide explains common expressions. A learner should use a capture filter to keep a lab trace small. A smaller trace is faster to inspect and easier to store securely.

The syntax does not support every protocol field. When you need a field that a capture filter cannot express, capture broadly and use a display filter instead.

### Display filters

The display filter reference lists every field. A field name includes a protocol prefix, such as `tcp` or `http`. A learner should search the reference for the field rather than guessing. Comparison operators and logical operators are explained in the User's Guide.

A useful exercise writes three filters for the same trace. Each filter answers a different question. Record the filter and what it showed. This builds a personal library of verified expressions.

### Dissectors and protocol layers

Wireshark uses a dissector for each protocol. The User's Guide explains how to expand the protocol tree. A learner should read each layer and name its purpose. The developer guide explains how dissectors are built, which helps advanced learners understand why some fields are unavailable.

Compare the decoded fields with the RFC notes in `[[RFC-Index]]`. The tool shows the value. The specification explains the rule.

### Decryption limits

TLS decryption requires key material. The documentation explains the requirements. Without the keys, the payload remains opaque. A learner should state this in any report. The packet headers are still useful even when the payload is encrypted.

## Verification record and scope

Three official addresses were reached on 2026-11-27. The documentation portal, the User's Guide, and the display filter reference all returned successful responses. Those addresses are recorded in the references.

Verification here means the addresses were reached. It does not mean every guide chapter and filter entry was rechecked. A learner who needs exact field syntax should open the display filter reference directly.

No Wireshark version is asserted in this note. The documentation follows releases. A learner should check the installed version before relying on a field name or an interface description. Record the version in any lab note.

The documentation describes the tool, not the protocols. Protocol rules belong in the RFC notes reachable through `[[RFC-Index]]`. A capture paired with the relevant RFC is the strongest learning method in this vault.

Captures may contain sensitive data. Store them securely and delete them when the exercise ends. Capture only on networks you are authorized to monitor.

## Scope and limitations

The documentation describes the analyser. It does not interpret the traffic. A decoded field is a value. The meaning of that value comes from the protocol specification in the RFC notes reachable through `[[RFC-Index]]`.

Capture permissions differ across operating systems. The FAQ explains the options. A learner should understand what permission is being granted before changing system settings. Do not capture on a network you do not control.

Encryption limits what can be seen. The documentation explains the key material requirements. Without keys, the payload remains opaque. State this limitation in reports.

The documentation changes with each release. A learner should check the installed version before relying on a field name or an interface description. Record the version in any lab note.

Captures can contain credentials and personal data. Store them securely and delete them when the exercise ends. This is part of evidence handling in `09-Digital-Forensics`.

## Final note on study order

A learner should learn capture and display filters before any other feature. They control everything else. A small, well-filtered trace is easier to study than a large capture full of background traffic.

After filters, learn the protocol tree. Expand each layer and name it. Then follow a stream to see a conversation as text. Statistics and graphs come later, when you have a question they can answer.

When a field is unclear, open the display filter reference for the exact definition. When a protocol rule is unclear, open the matching RFC note through `[[RFC-Index]]`. The tool shows values. The specification explains rules. A learner who uses both sources builds understanding rather than button knowledge.

## References

- [Wireshark documentation](https://www.wireshark.org/docs/) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation. Accessed 2026-11-27.
- [Wireshark display filter reference](https://www.wireshark.org/docs/dfref/) — Wireshark Foundation. Accessed 2026-11-27.
