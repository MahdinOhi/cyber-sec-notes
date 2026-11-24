---
title: XML Output Practical
aliases:
  - Nmap XML Parsing Lab
  - Practical Nmap XML
  - Nmap -oA Workflow
tags:
  - nmap
  - xml
  - output
  - automation
  - practical
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# XML Output Practical

> [!info]+ Key idea
>
> Nmap XML is the machine-readable record of a scan. In the lab you save it with `-oA`, inspect its element tree, and parse it with Python standard-library tools so that results become data you can query, compare, and report.

> [!warning]+ Authorized use only
>
> All scans that produce XML target only `192.168.56.0/24` on an isolated host-only network. Parsing happens offline on the scanner. Never publish scan XML containing real addresses, hostnames, or credentials from systems you do not own.

## Relationship to the theory path

The XML schema, DTD, and comparison with normal, grepable, and script-kiddie output formats are explained in `Reconnaissance-Tools/Nmap/XML-Output.md` and `Reconnaissance-Tools/Nmap/Output-Formats.md`. This note covers only practical handling: generating clean XML, examining elements, parsing them safely, and avoiding common data-loss mistakes. Earlier notes that parse small slices of XML are [[Host-Discovery-Practical]], [[TCP-Scanning-Practical]], and [[NSE-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Verify with `nmap -V`. Illustrative XML fragments are labelled and are not captured from a live scan.

## Generating output in the right format

```bash
mkdir -p nmap
nmap -sS -sV -p 22,80,8080 192.168.56.20 -oX nmap/scan.xml
nmap -sS -sV -p 22,80,8080 192.168.56.20 -oN nmap/scan.nmap -oG nmap/scan.gnmap
nmap -sS -sV -p 22,80,8080 192.168.56.20 -oA nmap/scan-all
```

`-oX nmap/scan.xml` writes XML only. `-oN` writes normal text, the same format displayed on screen. `-oG` writes grepable text, a compact line-oriented format kept for legacy scripts. `-oA nmap/scan-all` writes all three at once with a shared base name: `scan-all.nmap`, `scan-all.xml`, and `scan-all.gnmap`. Using `-oA` is the simplest way to guarantee that a human-readable copy and a machine-readable copy describe the same scan.

To write XML to standard output for piping:

```bash
nmap -sS -p 22 192.168.56.20 -oX - | head -n 20
```

`-oX -` sends XML to standard output instead of a file. `head -n 20` shows the first 20 lines. This is useful for inspection but not for saving evidence; use `-oA` for the saved scan.

If you want an HTML stylesheet reference in the XML for browser viewing, add `--webxml`:

```bash
nmap -sS -p 22,80 192.168.56.20 --webxml -oX nmap/scan-web.xml
```

`--webxml` adds a stylesheet declaration pointing to Nmap's online stylesheet. It changes presentation, not scan data, and requires a browser with internet access to render nicely. Offline parsing is unaffected.

```mermaid
flowchart TD
    A["Run scan"] --> B["-oA base name"]
    B --> C["Normal text .nmap"]
    B --> D["XML .xml"]
    B --> E["Grepable .gnmap"]
    D --> F["ElementTree parse"]
    F --> G["Host and port inventory"]
    G --> H["Comparison and report"]
```

The diagram shows one scan feeding three files and only the XML file feeding automated parsing. Keeping all three prevents arguments about which output was analysed.

## Inspect the XML directly

```bash
head -n 25 nmap/scan-all.xml
grep -c '<host' nmap/scan-all.xml
grep -o 'state="[a-z|]*"' nmap/scan-all.xml | sort | uniq -c
```

`head -n 25` shows the declaration, DTD reference, and root element attributes. `grep -c '<host'` counts host elements as a quick sanity check. `grep -o 'state="[a-z|]*"'` extracts every state value, `sort` groups them, and `uniq -c` counts each group. These shell checks are useful before writing a parser.

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nmaprun>
<?xml-stylesheet href="https://nmap.org/xslt/nmapview.xsl" type="text/xsl"?>
<nmaprun scanner="nmap" args="nmap -sS -sV -p 22,80,8080 192.168.56.20"
         start="1764041700" startstr="Tue Nov 24 09:15:00 2026"
         version="7.94" xmloutputversion="1.05">
  <scaninfo type="syn" protocol="tcp" numservices="3" services="22,80,8080"/>
  <verbose level="0"/>
  <debugging level="0"/>
```

The declaration states XML version and encoding. The DOCTYPE names the root element. The `nmaprun` attributes preserve the scanner, exact command line, start time, scanner version, and XML output version. `scaninfo` records scan type, protocol, number of services, and the service list. These attributes are what make a saved scan reproducible.

## Element map

| Element | Location | Important attributes or children |
|---|---|---|
| `nmaprun` | root | `args`, `scanner`, `version`, `start`, `startstr` |
| `scaninfo` | under root | `type`, `protocol`, `numservices`, `services` |
| `host` | under root | `starttime`, `endtime` |
| `status` | under host | `state`, `reason`, `reason_ttl` |
| `address` | under host | `addr`, `addrtype`, `vendor` |
| `hostnames` | under host | `hostname` children with `name`, `type` |
| `ports` | under host | `extraports`, `port` children |
| `extraports` | under ports | `state`, `count`, `extrareasons` |
| `port` | under ports | `portid`, `protocol` |
| `state` | under port | `state`, `reason`, `reason_ttl` |
| `service` | under port | `name`, `method`, `conf` and child fields |
| `script` | under port or hostscript | `id`, `output` |
| `os` | under host | `portused`, `osmatch`, `osclass` |
| `uptime` | under host | `seconds`, `lastboot` |
| `runstats` | under root | `finished`, `hosts` summary values |

A `host` element may lack `ports` when the host was down or discovery-only scanning was used. A parser must handle that case instead of assuming every host has an open port.

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<host starttime="1764041700" endtime="1764041702">
  <status state="up" reason="arp-reply" reason_ttl="0"/>
  <address addr="192.168.56.20" addrtype="ipv4"
           vendor="Oracle VirtualBox Virtual NIC"/>
  <ports>
    <extraports state="closed" count="0"/>
    <port protocol="tcp" portid="22">
      <state state="open" reason="syn-ack" reason_ttl="64"/>
      <service name="ssh" method="probed" conf="10"/>
    </port>
  </ports>
</host>
```

`extraports` summarises ports not listed individually; `count="0"` means every scanned port was listed. In larger scans a high `extraports` count is normal. A report that counts only `port` elements would undercount the ports examined, so read `extraports` too.

## Exercise: parse a full scan into a summary

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

FILE = "nmap/scan-all.xml"
root = ET.parse(FILE).getroot()

print("Command :", root.get("args"))
print("Scanner :", root.get("scanner"), root.get("version"))
scaninfo = root.find("scaninfo")
if scaninfo is not None:
    print("Type    :", scaninfo.get("type"), scaninfo.get("protocol"))
    print("Ports   :", scaninfo.get("numservices"))

for host in root.findall("host"):
    status = host.find("status")
    if status is None or status.get("state") != "up":
        continue
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        print(f"{ip}: up, no port data")
        continue
    open_ports = []
    for port in ports.findall("port"):
        state = port.find("state")
        if state is not None and state.get("state") == "open":
            service = port.find("service")
            name = service.get("name", "?") if service is not None else "?"
            open_ports.append(f"{port.get('portid')}/{name}")
    extra = ports.find("extraports")
    note = ""
    if extra is not None:
        note = f" ({extra.get('count')} {extra.get('state')} not listed)"
    print(f"{ip}: {', '.join(open_ports) or 'none'}{note}")
```

`ET.parse` loads the file; `.getroot()` returns the `nmaprun` element. The header block reads the exact command and scan type from attributes. The host loop skips hosts not marked `up`. For each host, only `open` ports are collected, with the service name when present. `extraports` is read so the summary acknowledges ports summarised rather than listed.

Expected behaviour with the illustrative scan is one host line listing SSH and HTTP ports. If you parsed a discovery-only scan, the `no port data` branch appears instead, which is correct behaviour.

## Exercise: compare two scans

Re-run the same command after stopping one service and save under a new name:

```bash
nmap -sS -p 22,80,8080 192.168.56.20 -oA nmap/scan-second
```

Then compare port states:

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

def states(path):
    result = {}
    for host in ET.parse(path).getroot().findall("host"):
        address = host.find("address")
        if address is None:
            continue
        ip = address.get("addr")
        ports = host.find("ports")
        if ports is None:
            continue
        for port in ports.findall("port"):
            state = port.find("state")
            if state is not None:
                result[(ip, port.get("portid"), port.get("protocol"))] = state.get("state")
    return result

first = states("nmap/scan-all.xml")
second = states("nmap/scan-second.xml")

for key in sorted(set(first) | set(second)):
    before = first.get(key, "absent")
    after = second.get(key, "absent")
    if before != after:
        print(f"{key[0]} {key[1]}/{key[2]}: {before} -> {after}")
```

The `states` function builds a dictionary keyed by address, port, and protocol. `set(first) | set(second)` is the union of keys, so a port present in only one scan is included. `absent` marks that case explicitly. Only changed entries are printed. This is a practical change-detection script that stays entirely in the lab directory.

## Safety and data handling

XML files are evidence. Preserve them with read-only permissions when you need to demonstrate chain of custody:

```bash
chmod 444 nmap/scan-all.xml
ls -l nmap/scan-all.xml
```

`chmod 444` removes write permission for all users. `ls -l` confirms the mode. In a real engagement, hashes would also be recorded; in the lab, simply note that the file was not edited after parsing. Never edit scan XML by hand to "fix" results: a parser should handle missing elements instead.

Parsing untrusted XML can be risky because entity expansion attacks exist. Nmap output from your own lab is trusted, but ElementTree does not resolve external entities by default. Do not point a parser at XML from unknown sources.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `ParseError: no element found` | File empty or truncated | Re-run the scan with `-oA` |
| Script prints no ports | Parsed discovery XML | Use the port-scan XML file |
| Missing service names | Scan run without `-sV` | Re-run with version detection |
| `FileNotFoundError` | Wrong relative path | Check `pwd` and `ls nmap/` |
| Counts disagree with screen output | `extraports` ignored | Read both `port` and `extraports` |

## Option-by-option reference

Output options decide what evidence survives the scan. Use this table when choosing how to save a run.

| Option | Role | Practical consequence |
|---|---|---|
| `-oN file` | Normal output | Human-readable text, the same style as the screen display |
| `-oX file` | XML output | Structured data for parsing; supports `--webxml` styling |
| `-oG file` | Grepable output | Compact legacy lines; kept for older shell scripts |
| `-oA base` | All formats | Writes `.nmap`, `.xml`, and `.gnmap` in one step |
| `-oX -` | XML to stdout | Useful for inspection, not for saving evidence |
| `--webxml` | Stylesheet reference | Adds a browser stylesheet declaration; no data change |
| `--stylesheet path` | Custom stylesheet | Points XML at a local XSL file when needed |
| `-v` | Verbose | Adds detail to normal output, not to the XML schema |
| `-d` | Debugging | Adds internal diagnostics to normal output |

Choosing `-oA` avoids the most common evidence mistake: having a text result but no machine-readable file, or vice versa. The three files share a base name and are produced from the same scan, so a later argument about what was analysed can be resolved by comparing them.

`--webxml` and `--stylesheet` are presentation options. They do not change element names or attributes, so a parser written against one XML file works with the other. Do not rely on browser rendering as evidence; parse the file instead.

## Verification checklist

Before treating an XML file as final evidence, check the following:

1. Confirm the file exists and has nonzero size with `ls -l nmap/`.
2. Check the first lines with `head -n 25` and confirm the `nmaprun` attributes.
3. Confirm the `args` attribute matches the command you intended to run.
4. Confirm `scaninfo` records the expected scan type, protocol, and port count.
5. Count `host` elements with `grep -c '<host'` and compare with the screen summary.
6. Parse the file with ElementTree; a `ParseError` usually means truncation.
7. Read `extraports` as well as `port` elements before reporting totals.
8. Avoid editing the file by hand; if a field is wrong, re-run the scan.

Step 3 is the strongest reproducibility check. It captures the exact command, including flags you may have forgotten to mention in notes. If the `args` attribute differs from your recollection, trust the attribute.

## Advanced: validate and census the XML

External validation is useful when a parser behaves unexpectedly. The `xmllint` tool from the `libxml2-utils` package checks XML syntax against its declaration.

```bash
sudo apt install libxml2-utils
xmllint --noout nmap/scan-all.xml
```

`sudo apt install libxml2-utils` installs the validator from the official repository. `xmllint --noout` checks syntax without printing the document. No output means the file is well formed; a parse error identifies the line where structure breaks. This check does not validate Nmap's schema, only XML syntax.

A small census script shows which element types are present, which helps confirm that a scan actually produced the data you expect:

```python
#!/usr/bin/env python3
from collections import Counter
import xml.etree.ElementTree as ET

root = ET.parse("nmap/scan-all.xml").getroot()
counts = Counter(element.tag for element in root.iter())
for tag, count in sorted(counts.items()):
    print(f"{tag:16} {count}")
```

`root.iter()` walks every descendant element, and `Counter` tallies tag names. `sorted(counts.items())` gives a stable alphabetical list. In a full scan you should see `host`, `ports`, `port`, `state`, and `service` elements; in a discovery-only scan those port elements will be absent. This is a quick way to detect that you parsed the wrong file before writing a report.

If you add `-sC` or `-O`, the census will also show `script`, `os`, `osmatch`, or `hostscript` elements. That change is expected and confirms those phases ran.

## File naming discipline

Parsing scripts depend on predictable file names. Use a scheme that encodes the scan phase and the date, such as `nmap/discovery-20261125`, `nmap/tcp-20261125`, and `nmap/nse-20261125`. With `-oA`, each base name produces all three formats, so the parser only needs one name to find the XML. This avoids the common mistake of pointing a script at an older scan and reporting stale results.

Keep one directory for a single exercise and avoid overwriting files when repeating a scan. A repeated run with the same base name replaces the earlier evidence and makes change detection impossible. Adding a time suffix, as shown in the discovery logging example, is enough for a lab where only a few runs occur.

Finally, record the output base name in the command log alongside the command itself. A report that cites `scan-all.xml` is only useful if that file still exists and has not been edited. Read-only permissions help preserve it, but a clear name and a log entry are what let another person find and trust the file.

## Cleanup

Restore write permission if you need to delete a read-only file (`chmod 644` first). Remove duplicate scans you no longer need, restore VM snapshots, and confirm the lab remains isolated. Keep one XML file and one parsed report for [[Result-Analysis-Practical]].

## Knowledge check

1. Which three files does `-oA nmap/scan` create?
2. Which `nmaprun` attribute preserves the exact command line?
3. Why must a parser read `extraports` as well as `port` elements?
4. What does `-oX -` do, and why is it unsuitable for saved evidence?
5. How does the comparison script mark a port present in only one scan?

## References

- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide: Output Options](https://nmap.org/book/man-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Output Formats](https://nmap.org/book/output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Python `xml.etree` Vulnerability Guidance](https://docs.python.org/3/library/xml.html#xml-vulnerabilities) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [W3C XML 1.0 Specification](https://www.w3.org/TR/xml/) — W3C, current. Accessed 2026-11-25.
- [Linux `chmod` Manual](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
