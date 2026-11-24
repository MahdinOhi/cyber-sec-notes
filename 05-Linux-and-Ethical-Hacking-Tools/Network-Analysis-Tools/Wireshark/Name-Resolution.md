---
title: Name Resolution
aliases:
  - Wireshark Name Resolution
  - Resolving Addresses in Wireshark
tags:
  - wireshark
  - tools
  - network
  - configuration
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Name Resolution

> [!info]+ Key idea
>
> Name resolution replaces raw addresses and port numbers with readable names at several layers: MAC addresses through the manufacturer table and ARP, IP addresses through DNS or a hosts file, ports through the services database, and VLAN IDs through a configured mapping. It improves readability but can mislead you and can leak information, so serious analysis often disables it.

## Introduction

A capture shows numbers. Wireshark can optionally display names instead. This is controlled by name-resolution settings that apply at capture and analysis time. Understanding these settings matters because a resolved name is an interpretation, not a fact carried in the packet.

The feature has existed since the earliest packet analysers. It is documented in the User's Guide section on name resolution and in the Wireshark wiki. TShark exposes the same controls through `-n` and `-N`.

> [!warning]+ Authorized use only
>
> Be careful with external name resolution. It can generate DNS queries from your machine to resolvers, revealing addresses you are investigating. In a lab with prepared captures, disable external resolution unless you are deliberately studying it.

## The Four Layers of Resolution

Wireshark can resolve at several layers.

Ethernet or MAC layer resolution translates the first three bytes of a MAC address into a manufacturer name using a local manufacturer table, often called the OUI or manuf file. It can also use captured ARP packets to learn which IP address owns a MAC. This is local and does not generate network traffic.

Network layer resolution translates IP addresses into hostnames. Sources include captured DNS packets, a local hosts file, and external resolvers. Only the external resolver option generates DNS traffic from the analysis host.

Transport layer resolution translates well-known port numbers into service names using a services database. Thus TCP port 80 may appear as `http` and UDP port 53 as `domain`. This is purely local. A service running on a non-standard port will not be named correctly.

VLAN ID resolution translates a numeric VLAN tag into a configured name. Wireshark also supports resolution from Server Name Indication in captured TLS handshakes and geolocation lookups from configured MaxMind databases.

```mermaid
flowchart TD
    A["Raw packet fields"] --> B["MAC address to manufacturer"]
    A --> C["IP address to hostname"]
    A --> D["Port number to service name"]
    A --> E["VLAN ID to configured name"]
    C --> F["Sources include captured DNS hosts file and external resolver"]
    B --> G["Local manufacturer table and ARP"]
    D --> H["Local services database"]
```

## Why Resolution Can Mislead

Every resolved name is an inference that may be wrong.

A manufacturer name identifies the company that received an OUI block, not necessarily the device type. Virtual machines and software-defined networking routinely use addresses that do not correspond to a physical device from that vendor.

A DNS name from a captured packet may be stale or spoofed. A hosts file entry on the analysis machine may map an address to a name unrelated to the capture. External reverse DNS may return a generic name for a shared address.

A resolved service name reflects a convention, not the actual application. An attacker can run a web service on port 53, and Wireshark will still label the port as domain unless Decode As is used.

Because of this, experienced analysts often work with resolution disabled and enable specific types only when needed. Always verify a conclusion against raw fields in [[Packet-Details]] and [[Packet-Bytes]].

## Configuring Resolution in the Graphical Interface

Open Edit, then Preferences, then Name Resolution. The dialog offers separate options for MAC address resolution, transport layer name resolution, and network layer name resolution. A button opens a list of external name resolution sources on some builds. There is also a resolved addresses window under Statistics that shows the results applied to the current capture.

Settings are stored in the active configuration profile, which is covered in [[Profiles]]. If you switch profiles, resolution behaviour changes with it.

## Configuring Resolution in TShark

TShark uses `-n` to disable all name resolution and `-N` to enable selected types. The option letters are documented in the manual page:

- `d` enables resolution from captured DNS packets.
- `g` enables geolocation lookup from configured MaxMind databases.
- `m` enables MAC address resolution.
- `n` enables network address resolution.
- `N` enables external resolvers and has no effect unless `n` is also enabled.
- `s` enables resolution using Server Name Indication found in captured handshakes.
- `t` enables transport layer port name resolution.
- `v` enables VLAN ID resolution.

The default is `-N dmN`, which enables captured DNS, MAC, and external network resolution. For deterministic output in scripts, prefer `-n` or an explicit `-N` string.

```bash
# Disable all name resolution for reproducible output
tshark -n -r lab-names.pcapng

# Enable only MAC and port resolution
tshark -N mt -r lab-names.pcapng

# Use captured DNS but not external resolvers
tshark -N dmn -r lab-names.pcapng

# Dump the manufacturer table used for MAC resolution
tshark -G manuf | head -n 20
```

The `-G manuf` option prints the local manufacturer table, which is read-only and useful when a resolved vendor name looks surprising. In single-pass mode, external resolution and geolocation lookups are synchronous, which can slow a live capture and increase the chance of dropped packets. Disable them when capturing on a busy interface.

## Prepared PCAP Exercise

Use a prepared capture named `lab-names.pcapng` generated inside the lab, or create one with a local web server and DNS resolver.

1. Open the file in Wireshark with name resolution enabled and note the names shown in the source and destination columns.
2. Open Statistics, then Resolved Addresses, and list which names came from which source.
3. Disable name resolution in preferences and reopen the file. Confirm that raw addresses and port numbers replace the names.
4. From the command line, run `tshark -n -r lab-names.pcapng` and `tshark -N mt -r lab-names.pcapng`. Compare the first few lines.
5. Find a TCP packet on port 8000. Confirm that port resolution labels only conventional ports, not your lab service.
6. Run `tshark -G manuf` and find the vendor prefix that appears in the capture.
7. Explain why a resolved name must be verified against the raw field.

```mermaid
flowchart TD
    A["Prepared capture"] --> B["Enable resolution and read names"]
    B --> C["Check Resolved Addresses window"]
    C --> D["Disable resolution and compare"]
    D --> E["Use tshark -n and -N mt"]
    E --> F["Verify raw fields in the packet details"]
```

## Automation with Python

Name-resolution flags can be centralised in a Python wrapper so that all scripts behave consistently.

```python
"""Run TShark with name resolution disabled and parse the summary lines."""
import subprocess

CAPTURE = "lab-names.pcapng"

command = [
    "tshark", "-n", "-r", CAPTURE,
    "-T", "fields", "-E", "header=y", "-E", "separator=,",
    "-e", "frame.number", "-e", "ip.src", "-e", "ip.dst",
    "-e", "_ws.col.Protocol",
]
result = subprocess.run(command, capture_output=True, text=True, check=True)
print(result.stdout)
```

Using `-n` ensures the field values are stable numbers. The `_ws.col.Protocol` field still gives the decoded protocol because that comes from dissection, not name resolution.

A second script compares output with and without resolution to show exactly what changed.

```python
"""Compare TShark output with and without name resolution."""
import subprocess

CAPTURE = "lab-names.pcapng"

def first_lines(arguments):
    command = ["tshark", "-r", CAPTURE, "-c", "5"] + arguments
    result = subprocess.run(command, capture_output=True, text=True, check=True)
    return result.stdout.splitlines()

without_names = first_lines(["-n"])
with_names = first_lines([])

for plain, resolved in zip(without_names, with_names):
    print(f"raw:      {plain}")
    print(f"resolved: {resolved}")
```

The script uses `-c 5` to keep the comparison short. Differences come entirely from resolution because both commands read the same file.

## Security and Privacy Considerations

External name resolution can leak information. If you open a capture containing addresses of systems you are investigating, Wireshark may query a DNS resolver for those addresses. That resolver logs the query. In a lab this is harmless, but in an investigation it can reveal what you are looking at.

Captured DNS resolution has a different problem. If an attacker controls a DNS response in the capture, Wireshark may display a misleading name. Treat resolved names as labels, not evidence.

Server Name Indication resolution uses names from captured TLS handshakes, which are sent in clear text. It is useful for identifying a service but should not be treated as proof of the server's identity; see [[TLS-Analysis-Wireshark]].

> [!note]+ Recommended lab default
>
> Use `tshark -n` for scripts and turn off external resolution in the GUI unless you specifically need it. Enable `m` and `t` when readability helps, and verify every important name against its raw field.

## Common Errors

If names differ between the GUI and TShark, the two tools are using different profiles or flags. TShark does not save preferences, so command-line flags override the profile.

If a port appears with the wrong service name, the application is using a non-standard port. Use Decode As from [[Protocol-Dissection]] instead of relying on the name.

If MAC addresses show a vendor that does not match the device, remember that OUIs identify address block holders, not device models.

If live capture performance drops after enabling resolution, disable external and geolocation lookups. The manual page warns that single-pass external resolution is synchronous.

## Performance Notes

MAC and port resolution are local and cheap. External DNS and geolocation lookups can be slow and can cause packet drops during live capture. Disable them while capturing and enable them later on a saved file if needed.

## Summary

Name resolution improves readability at the MAC, IP, port, and VLAN layers, but every name is an inference. Prefer local sources, disable external resolvers by default, and use `-n` or an explicit `-N` string in TShark for reproducible output. Always verify resolved names against raw fields.

## Worked Example: Tracking a Name to Its Source

A prepared capture shows the source column containing `lab-server` rather than an IP address. To decide whether that name is trustworthy, work backwards.

First open Statistics, then Resolved Addresses. The window records which resolution source produced each name. If the entry came from a captured DNS packet, the name reflects what a resolver told the client during the recorded session. If it came from a hosts file or an external resolver on the analysis machine, it is an independent lookup performed later and may not match the state of the network at capture time.

Next, select a packet whose column shows the name and expand the address field in [[Packet-Details]]. The raw IP address is always present in the tree. Note it.

Now run `tshark -n -r lab-names.pcapng` and confirm that the same packets show only addresses. Compare with `tshark -N dmn -r lab-names.pcapng`, which enables captured DNS, MAC, and network resolution but not external resolvers. If the name disappears in the second command, it came from an external resolver and should not be treated as evidence from the capture.

Finally, filter on the raw address with `ip.addr` and inspect any DNS packets in the file. A DNS response containing that address and name is stronger evidence than a name produced by a later lookup. The same reasoning applies to service names: a port labelled `http` is only a convention, and the decoded protocol in the tree is the real evidence.

## Advanced Resolution Sources

Captured DNS is the most defensible source because it is part of the evidence. Wireshark matches query names with responses in the capture and uses the result to label addresses. Two-pass analysis improves this for responses that appear after the packets they describe.

The hosts file on the analysis machine is static and local. It can be useful in a lab where you control the mapping, but it can also contain entries left over from a previous exercise. Review it when a name looks plausible but wrong.

Server Name Indication resolution uses the host name sent in a TLS Client Hello, as discussed in [[TLS-Analysis-Wireshark]]. It identifies what the client thinks it is contacting, not what the certificate proved. A mismatched SNI and certificate is a useful finding in a lab.

Geolocation resolution uses MaxMind databases if configured. It provides approximate location for public addresses, which is rarely relevant in a private lab and introduces privacy considerations. Disable it unless a task explicitly needs it.

MAC resolution reads the manufacturer prefix from a local table. It identifies the organisation that received the address block, not the device model, and virtual adapters frequently use addresses that do not correspond to a physical product. `tshark -G manuf` shows the table in use.

## Common Mistakes

Believing a resolved name is a fact is the central mistake. Every name is an inference from a source that may be wrong, stale, or absent. Verify against raw fields.

Enabling external resolution on an untrusted capture is a privacy mistake. It can send the addresses you are studying to a resolver. Use `-n` by default.

Assuming port names describe the application is another. A service running on a non-standard port will be mislabelled, and a standard port can carry anything. Use Decode As from [[Protocol-Dissection]] when the tree says Data.

Finally, comparing GUI and TShark output without aligning profiles and flags produces false disagreements. TShark does not save preferences and `-n` overrides the profile, as described in [[Profiles]].

## Further Practice

Use the prepared capture `lab-names.pcapng` for these exercises.

1. Run TShark three times on the first five packets: with `-n`, with `-N mt`, and with no resolution flag. Tabulate the differences and attribute each to a resolution layer.
2. Open Resolved Addresses in the GUI and identify which source produced each name. Confirm whether any name came from an external resolver rather than the capture.
3. Find a packet whose port is labelled with a service name and inspect the decoded protocol in the tree. Explain why the label is a convention and not evidence of the application.

Turn resolution off for routine analysis. Enable it only for a specific question, and record which types you enabled.

## Version and Compatibility Notes

The `-N` flag letters are documented in the TShark manual page and have been stable, but the default preference string can change between releases. Check `tshark -h` and the Name Resolution preferences page in your version rather than assuming a particular default.

The Resolved Addresses window exists in most builds, but its columns vary. Wireshark 4.x includes resolution from captured DNS, Server Name Indication, and configured geolocation databases; older builds offered fewer sources.

Field values that depend on resolution, such as columns showing resolved addresses, are not stable inputs for scripts. Extract raw address fields with `-n` instead. Use a named profile with `-C` to make GUI and command-line behaviour match, as described in [[Profiles]].

## References

- [Wireshark User's Guide, Name Resolution](https://www.wireshark.org/docs/wsug_html_chunked/) — Wireshark Foundation, online edition 5.1.0, Wireshark 4.x assumed. Accessed 2026-11-25.
- [Wireshark NameResolution wiki](https://gitlab.com/wireshark/wireshark/-/wikis/NameResolution) — Wireshark Foundation, current. Accessed 2026-11-25.
- [tshark(1) manual page](https://www.wireshark.org/docs/man-pages/tshark.html) — Wireshark Foundation, current. Accessed 2026-11-25.
- [Wireshark FAQ](https://gitlab.com/wireshark/wireshark/-/wikis/FAQ) — Wireshark Foundation, current. Accessed 2026-11-25.
