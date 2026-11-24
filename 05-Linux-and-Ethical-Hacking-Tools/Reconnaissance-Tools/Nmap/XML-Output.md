---
title: Nmap XML Output
aliases:
  - Nmap XML Output
  - Nmap XML Parsing
tags:
  - nmap
  - xml
  - automation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap XML Output

> [!info]+ Key idea
>
> Nmap's XML output is a structured, versioned representation of a scan. It is the correct format for automation because host states, port states, services, and script results are stored as named elements and attributes rather than prose.

> [!warning]+ Authorized use only
>
> Examples parse files produced from scans of `192.168.56.10` inside the private lab range. XML files contain evidence about authorized systems and should be handled carefully.

## Introduction

Nmap's normal output is written for people. Its wording and layout can change between releases, which makes it a poor input for a program. XML output is written for machines. It has a declared output version, a stable set of element names, and attributes for the values a parser needs.

This note describes the structure of Nmap XML and shows how to read it with Python's `xml.etree.ElementTree`. The examples use `-oX` to create the file, which is the flag that selects XML output.

The goal is not to memorise every element. It is to understand the main hierarchy so that a parser can find hosts, ports, states, services, and script results reliably.

## Producing XML

```bash
# Write XML output from a lab scan
nmap -sS -sV -O -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/xml-example.xml

# Check that the file is well-formed
xmllint --noout ~/recon-lab/outputs/xml-example.xml
```

The `-oX` flag writes the XML file. `xmllint --noout` checks syntax without printing the document. A clean result means the file can be parsed safely. The scan combines several features so that the output contains many element types.

## Document Structure

The root element is `nmaprun`. It carries attributes such as the scanner name, the command arguments, start and end times, the Nmap version, and the XML output version. The `xmloutputversion` attribute is important because it tells a parser which schema to expect.

The main children of `nmaprun` are:

- `scaninfo`, describing the scan type, protocol, and number of services.
- `verbose` and `debugging`, recording output levels.
- `host`, one per scanned host.
- `runstats`, summarising the run.

```mermaid
flowchart TD
    A["nmaprun"] --> B["scaninfo"]
    A --> C["host"]
    A --> D["runstats"]
    C --> E["status and address"]
    C --> F["hostnames"]
    C --> G["ports"]
    C --> H["os"]
    C --> I["times"]
    G --> J["port"]
    J --> K["state"]
    J --> L["service"]
    J --> M["script"]
```

The diagram shows the hierarchy. A parser navigates from the root to hosts, then from hosts to ports, and from ports to states and services.

## The Host Element

A `host` element contains several children. The `status` element has a `state` attribute such as up or down and a `reason` attribute naming the probe that produced the result. The `address` element has `addr` and `addrtype` attributes. The `hostnames` element may contain one or more `hostname` elements with a `name` and `type`.

The `ports` element contains individual `port` elements and may contain an `extraports` element that groups ports sharing a state. A parser that reads only `port` elements will miss the grouped ones. The `os` element contains `osmatch` and `osclass` elements. The `times` element holds measured round-trip values.

## The Port Element

A `port` element has `protocol` and `portid` attributes. Its children include:

- `state`, with a `state` attribute such as open or closed and a `reason` attribute.
- `service`, with attributes such as `name`, `product`, `version`, `method`, and `conf`.
- `cpe`, one or more Common Platform Enumeration identifiers.
- `script`, one or more NSE script results with `id` and `output` attributes.

The `reason` attribute is the most valuable field for evidence. It states the packet-level cause of the classification, such as `syn-ack` or `reset`.

## Parsing Hosts and Ports

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "xml-example.xml"
root = ET.parse(path).getroot()

print("Nmap version:", root.get("version"))
print("XML output version:", root.get("xmloutputversion"))

for host in root.findall("host"):
    status = host.find("status")
    if status is None or status.get("state") != "up":
        continue
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    print("Host", address)
    for port in host.findall(".//port"):
        state = port.find("state")
        if state is None:
            continue
        print(
            " ",
            port.get("protocol"),
            port.get("portid"),
            state.get("state"),
            state.get("reason"),
        )
```

`ET.parse` loads the file and returns the root element. `findall("host")` selects direct host children. The predicate `address[@addrtype='ipv4']` selects only the IPv4 address element. `findall(".//port")` finds ports anywhere below the host. Expected output is a listing of live hosts and their ports with reasons.

## Handling Extraports

When many ports share a state, Nmap groups them under `extraports` instead of listing each one.

```python
for extra in root.findall(".//extraports"):
    state = extra.get("state")
    count = extra.get("count")
    reasons = [
        (item.get("reason"), item.get("count"))
        for item in extra.findall("extrareasons")
    ]
    print(f"{count} ports in state {state}, reasons {reasons}")
```

`findall(".//extraports")` selects the grouped entries, and `extrareasons` breaks them down by cause. Expected output in a lab scan is often a large count of closed ports summarized in one line. Ignoring this element means an inventory will not account for all scanned ports.

## Extracting Services and Scripts

```python
for port in root.findall(".//port"):
    service = port.find("service")
    if service is not None and service.get("product"):
        print(
            port.get("portid"),
            service.get("product"),
            service.get("version", ""),
            service.get("method", ""),
        )
    for script in port.findall("script"):
        print("  script", script.get("id"), script.get("output", ""))
```

The `service` element is optional, so the code checks for it. Script results are children of the port element. A host-level script result appears under the host element instead, which is why `.//script` is useful when both are wanted.

## Validation and Error Handling

A parser should handle missing files and malformed XML explicitly.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "xml-example.xml"
try:
    root = ET.parse(path).getroot()
except FileNotFoundError:
    raise SystemExit("Scan output file does not exist")
except ET.ParseError as exc:
    raise SystemExit(f"Malformed XML: {exc}")
print("Parsed", len(root.findall("host")), "hosts")
```

`FileNotFoundError` handles a missing scan, and `ET.ParseError` handles a truncated or malformed file. Both are common when a scan was interrupted or a pipeline wrote output before the scan finished.

## Privileges and Timing

Writing XML does not require privileges; it is an output option. The privileges required come from the scan type. Timing affects the XML only through the measured values recorded in the `times` element.

## Firewall Interaction

A scan that produced filtered results will record them with reason values such as `no-response` or `icmp-unreach`. Reading those reasons is the way to distinguish filtering from timing problems in the parsed data. A parser that records only the state loses that distinction.

## Detection and Remediation

XML files stay on the scanner. Their risk is informational. Store them with restricted permissions and keep the command and version alongside them. A report should cite the exact file that supports each finding.

## Limitations

The XML schema can change between major versions, although it is more stable than normal output. A parser should check `xmloutputversion`. Some fields are optional, so code should use safe defaults with `findtext` or `get`.

## Common Errors

One error is parsing normal output instead of XML. Another is ignoring extraports and then reporting an incomplete inventory. A third is assuming every port has a service element.

## Historical Context

Nmap added XML output as automation became common. It replaced the greppable format for structured work. The schema has remained stable enough that parsers written years ago still work, which is why it is the recommended format.

## Advanced Considerations

A mature parser writes a normalized inventory file from the XML, including extraports, and then performs all analysis on that inventory. This separates the Nmap-specific parsing from later logic and makes the pipeline easier to test.

## Extended Discussion: Evidence Preservation

Keep the original XML file unchanged. Generate derived inventories and reports from it. If a parser is later found to have a bug, the raw file allows a correct result without rescanning the target. This is the main reason to preserve raw evidence.

## Summary

Use `-oX` to produce XML, parse it with `xml.etree.ElementTree`, and preserve the raw file. Read state reasons, service methods, and extraports so that the inventory reflects all the evidence in the scan.

## Historical Context

XML output was added when shell-based text processing was the dominant automation method. The greppable format worked for simple pipelines but broke when output formatting changed. XML provided a stable schema with named attributes, which made parsers reliable across releases. It remains the recommended format today.

## Inspecting a Real File Structure

Reading the beginning of an XML file makes the hierarchy concrete.

```bash
# Show the opening lines of a saved XML scan
head -n 20 ~/recon-lab/outputs/xml-example.xml

# Show the element names present in the file
grep -o '<[a-zA-Z][a-zA-Z0-9]*' ~/recon-lab/outputs/xml-example.xml \
  | sort | uniq -c | sort -rn | head
```

The opening lines show the root element and its attributes, including the Nmap version and XML output version. The element count shows which parts of the schema the scan actually used. Expected elements include nmaprun, scaninfo, host, status, address, ports, port, state, and runstats.

## Detailed Attribute Reference

The `status` element's `state` attribute is up or down. Its `reason` attribute names the response that determined the state. The `address` element's `addrtype` distinguishes ipv4, ipv6, and mac addresses.

The `port` element's `state` child has a `state` attribute with values such as open, closed, filtered, unfiltered, open|filtered, and closed|filtered. The `reason` attribute names the packet-level cause. The `service` element's `method` attribute distinguishes table, probed, and wrapped identifications, and `conf` is a numeric confidence value.

The `os` element contains `osmatch` entries with an `accuracy` attribute and nested `osclass` elements with device type, vendor, and family. The `times` element stores smoothed round-trip time, variance, and timeout values.

## Security Analysis for Defenders

XML files remain on the scanner. The information inside them is the risk: hostnames, ports, versions, and script results. Store files with restricted permissions and follow the engagement's data handling rules. A report should cite the exact file that supports each finding.

## Extended Discussion: Building a Normalized Inventory

A robust pipeline reads XML once and writes a normalized inventory file. That inventory contains one row per host and port with state, reason, service, and confidence. All later analysis reads the inventory, not the XML. This separation makes it easy to change parsing logic without changing reporting logic.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

source = Path.home() / "recon-lab" / "outputs" / "xml-example.xml"
root = ET.parse(source).getroot()
rows = []

for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    for port in host.findall(".//port"):
        state = port.find("state")
        if state is None:
            continue
        service = port.find("service")
        rows.append(
            "\t".join(
                [
                    address,
                    port.get("protocol", ""),
                    port.get("portid", ""),
                    state.get("state", ""),
                    state.get("reason", ""),
                    service.get("name", "") if service is not None else "",
                ]
            )
        )

(source.parent / "inventory.tsv").write_text("\n".join(rows) + "\n")
print(f"Wrote {len(rows)} rows")
```

The script builds a tab-separated inventory from the XML. Expected output is a count of rows. Each row preserves the state and reason so that evidence is not lost in normalization.

## Additional Practical Notes

A parser should check `xmloutputversion` before relying on a field. Most fields are stable, but a major schema change could move or rename an attribute. A small check at the start of a parser prevents silent failures later.

## Summary of Practice

Generate XML with `-oX`, validate it, parse with `ElementTree`, preserve the raw file, and normalize once. Read reasons and methods so that the output reflects evidence rather than just states.

## Common Errors in Practice

A frequent error is reading only the `state` attribute and ignoring `reason`. Two ports with the same state can have very different evidence. Another error is forgetting that extraports exist, which makes an inventory incomplete. A third is assuming every port has a service element.

## Final Note on Automation

XML parsing should be deterministic. Use attribute lookups with safe defaults, check for optional elements, and preserve the raw file. A parser that crashes on a missing element is worse than one that reports unknown, because it stops the whole pipeline.

## Extended Example: Complete Inventory

The following script builds an inventory that includes both individual ports and extraports, so no scanned port is lost.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

path = Path.home() / "recon-lab" / "outputs" / "xml-example.xml"
root = ET.parse(path).getroot()

for host in root.findall("host"):
    address = host.findtext("address[@addrtype='ipv4']", "unknown")
    for port in host.findall(".//port"):
        state = port.find("state")
        if state is not None:
            print(address, port.get("portid"), state.get("state"))
    for extra in host.findall(".//extraports"):
        print(
            address,
            "grouped",
            extra.get("count"),
            "ports",
            extra.get("state"),
        )
```

The script prints individual ports and then grouped ports. Expected output includes a grouped line for ports that were not listed individually. A report built from this inventory accounts for every scanned port.

## Final Note

The XML file is the authoritative record of a scan. Preserve it unchanged and derive reports from it. A parser bug can then be fixed without rescanning the target.

## Additional Discussion

A parser should be defensive about optional elements. A host without hostnames, a port without a service, and a scan without OS detection are all normal. Use `findtext` with a default and check for `None` before reading attributes. A parser that assumes every element exists will fail on legitimate scans.

A final practical note is to keep the XML file readable by storing it with a clear name and a metadata record. A file called scan.xml in an unlabelled directory is much less useful than one in a dated run directory with its command recorded.

A final practical habit is to write a small parser test with a known XML file and assert the expected host count. Once that passes, a change in results can be attributed to the scan rather than to the parser.

A parser built on attribute lookups with safe defaults will survive most legitimate variations in scan output. That robustness is worth more than clever parsing shortcuts.

The schema is stable enough that a parser written today will usually keep working, but checking the output version at the start of a script is cheap insurance against a future change.

## Closing Remarks

The XML file is the bridge between a scan and a report. It preserves evidence that normal output discards, such as the reason for each port state and the method behind each service name. A tester who learns to read it can explain a result rather than merely repeat it.

Preserve the raw file and derive everything else from it.

## Final Summary

Use `-oX` to produce XML, validate it with `xmllint` or `ET.ParseError`, and parse it with `ElementTree`. Preserve the raw file, read state reasons and service methods, and include extraports so that the inventory accounts for every scanned port.

## Knowledge Check

- Which flag writes XML output?
- Which element groups ports that share a state?
- Where are NSE script results stored?
- Why should the raw XML file be preserved?

## References

- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python xml.etree.ElementTree Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Nmap Output Formats](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
