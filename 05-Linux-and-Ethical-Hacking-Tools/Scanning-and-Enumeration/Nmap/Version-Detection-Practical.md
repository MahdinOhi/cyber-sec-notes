---
title: Version Detection Practical
aliases:
  - Nmap Product Version Lab
  - Practical Banner Interpretation
  - Nmap CPE Parsing Lab
tags:
  - nmap
  - version-detection
  - enumeration
  - practical
  - lab
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Version Detection Practical

> [!info]+ Key idea
>
> Version detection turns a service name into a product string, a version number, extra details, and a CPE identifier. In the lab you can compare those four fields with the software actually installed, which teaches when a version string is evidence and when it is only a banner.

> [!warning]+ Authorized use only
>
> Work only on `192.168.56.20` inside `192.168.56.0/24`. Use software you installed yourself and dummy data. Never correlate scan results with public vulnerability claims about systems you do not own. Snapshot before and after the exercises.

## Relationship to the theory path

How Nmap's probe database matches responses to product strings and how CPE identifiers are formed are explained in `Reconnaissance-Tools/Nmap/Version-Detection.md`. The preceding identification step is in `Reconnaissance-Tools/Nmap/Service-Detection.md`. This note covers only the workflow: running version detection, reading product fields, validating them against the local system, and reporting them with the right level of certainty. Start with [[Nmap-Practical-Overview]], then [[Service-Detection-Practical]].

> [!note]+ Version basis and verification
>
> Commands are written for Nmap 7.9x syntax from the official Reference Guide and were not executed while this note was written. Confirm with `nmap -V`. All illustrative output is labelled and is not captured from a live scan.

## What version detection produces

A `-sV` scan adds up to four data fields to an identified port:

| Field | Meaning | Example value |
|---|---|---|
| product | Software name from a probe match | `OpenSSH` |
| version | Version string reported by the service | `9.6p1` |
| extrainfo | Extra detail from the banner | `Ubuntu 3ubuntu13.5` |
| cpe | Standardised product identifier | `cpe:/a:openbsd:openssh:9.6p1` |

CPE means Common Platform Enumeration, a standard naming scheme for IT products. A CPE string lets tools compare an observed product against catalogues in a consistent way. It is a label produced by Nmap's match rules, not proof of the exact package version installed.

```mermaid
flowchart TD
    A["Open port"] --> B["Service probes"]
    B --> C["Banner or response"]
    C --> D["Product and version fields"]
    D --> E["CPE identifier"]
    E --> F["Compare with local package version"]
    F --> G{"Consistent?"}
    G -->|"yes"| H["Report as observed version"]
    G -->|"no"| I["Report banner only"]
```

The verification step is what separates a careful lab exercise from copying a banner into a report. The diagram ends in two branches because disagreement is common when a distribution patches software without changing the banner.

## Lab preparation

On the target `192.168.56.20`, record the installed versions independently:

```bash
ssh -V
python3 --version
dpkg-query -W openssh-server python3 2>/dev/null
```

`ssh -V` prints the OpenSSH client version, which usually matches the installed server package family. `python3 --version` prints the interpreter version, useful for the simple HTTP server used in earlier notes. `dpkg-query -W` queries the Debian package database for exact installed versions of named packages; `2>/dev/null` suppresses error output if a package name is absent. Save this list as ground truth.

Start the listeners you will probe:

```bash
sudo systemctl start ssh
python3 -m http.server 8080 --bind 192.168.56.20
```

`systemctl start ssh` starts the SSH service. The Python command starts a temporary HTTP server bound only to the lab address. Stop it later with Ctrl+C.

## Exercise 1: collect version data

```bash
sudo nmap -sS -sV -p 22,8080 --version-intensity 5 192.168.56.20 -oA nmap/versions-basic
```

`-sS` establishes which ports are open. `-sV` probes them for product information. `-p 22,8080` limits the work to two services with known ground truth. `--version-intensity 5` uses the middle probe intensity. `-oA nmap/versions-basic` saves text, XML, and grepable output.

Illustrative output (lab demonstration, not captured from a live scan):

```text
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.5
8080/tcp open  http    SimpleHTTPServer 0.6 (Python 3.12.3)
```

The `VERSION` column packs product and version into one human-readable string. The parentheses usually contain `extrainfo`, such as an operating-system distribution tag. Nmap also prints a `MAC Address` line and may print `Service Info` lines; both are supporting evidence and should be preserved in the saved file.

## Exercise 2: intensity and completeness

```bash
sudo nmap -sV --version-light -p 22,8080 192.168.56.20
sudo nmap -sV --version-all -p 22,8080 192.168.56.20
```

`--version-light` selects intensity 2 and sends only high-value probes. `--version-all` selects intensity 9 and sends every applicable probe. Compare the version fields in both outputs.

Illustrative output (lab demonstration, not captured from a live scan):

```text
Light  : 8080/tcp open http SimpleHTTPServer 0.6
All    : 8080/tcp open http SimpleHTTPServer 0.6 (Python 3.12.3)
```

The extra detail appeared only at higher intensity. A report can note that the Python interpreter tag required `--version-all`. If a version string is important to a conclusion, record the intensity used, because a lighter scan might not have produced it.

## Exercise 3: verify the banner independently

Do not treat a version string as verified until you check it with a second method.

```bash
curl -sSI http://192.168.56.20:8080/ | head -n 10
nc -vz 192.168.56.20 22
```

`curl -sSI` performs a HEAD request and prints response headers; `head -n 10` limits the display. The `Server` header often confirms or contradicts Nmap's version string. `nc -vz` makes Netcat connect to port 22 without sending data; the verbose output shows the SSH banner if the service sends one. Both commands target only the lab host.

If the local package version from `dpkg-query` differs from the banner, write the discrepancy down. Distribution maintainers frequently backport security fixes while keeping the upstream version number, so a banner is a claim by the service, not a complete patch-state record.

> [!important]+ Never invent a vulnerability conclusion
>
> A version string is not a vulnerability. A report may say "service announced OpenSSH 9.6p1". Any claim about exposure requires a separate, verified source and a documented matching process. This lab does not perform vulnerability exploitation.

## Reading XML version fields

Illustrative XML fragment (lab demonstration, not captured from a live scan):

```xml
<service name="http" method="probed" conf="10">
  <product>SimpleHTTPServer</product>
  <version>0.6</version>
  <extrainfo>Python 3.12.3</extrainfo>
  <cpe>cpe:/a:python:simple_http_server:0.6</cpe>
</service>
```

`product`, `version`, `extrainfo`, and `cpe` are child elements, not attributes. `conf="10"` on the parent service element records match confidence. When a field is absent, the corresponding element is simply missing, so parsing code must handle `None`.

## Python XML parsing: products and CPE

This script prints one row per identified service and warns when a CPE identifier is missing.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

tree = ET.parse("nmap/versions-basic.xml")
root = tree.getroot()

def text_of(parent, tag):
    child = parent.find(tag)
    return child.text if child is not None and child.text else ""

for host in root.findall("host"):
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        service = port.find("service")
        if service is None:
            continue
        name = service.get("name", "?")
        product = text_of(service, "product")
        version = text_of(service, "version")
        extra = text_of(service, "extrainfo")
        cpe = text_of(service, "cpe")
        note = "" if cpe else "NO-CPE"
        print(f"{port.get('portid')}/{port.get('protocol')} "
              f"{name:8} {product:20} {version:8} "
              f"{extra:20} {cpe} {note}")
```

`ET.parse` loads the XML produced by `-oA`. The helper `text_of` safely returns an empty string when a child element or its text is missing, which avoids attribute errors on weak matches. `service.get("name")` reads the service name attribute. The loop prints the four version fields plus a `NO-CPE` marker when identification is incomplete.

Expected behaviour with the illustrative scan is two rows, each with a CPE value. If CPE values are missing, try `--version-all` and confirm that `-sV` was used.

## Automating a version inventory

Once parsing works, extend it into a small inventory file rather than a large framework:

```python
#!/usr/bin/env python3
import csv
import xml.etree.ElementTree as ET

root = ET.parse("nmap/versions-basic.xml").getroot()
rows = []
for host in root.findall("host"):
    address = host.find("address")
    ip = address.get("addr") if address is not None else "unknown"
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        service = port.find("service")
        if service is None:
            continue
        product = service.findtext("product", "")
        version = service.findtext("version", "")
        rows.append([ip, port.get("portid"), port.get("protocol"),
                     service.get("name", ""), product, version])

with open("nmap/version-inventory.csv", "w", newline="", encoding="utf-8") as handle:
    writer = csv.writer(handle)
    writer.writerow(["ip", "port", "protocol", "service", "product", "version"])
    writer.writerows(rows)
```

`findtext` is a shorter ElementTree method that returns a default when the child is missing. `csv.writer` writes a header row and all collected records. `newline=""` is the documented way to avoid extra blank lines on Windows, and `encoding="utf-8"` keeps the file portable. The result can be opened in a spreadsheet or compared with a package list.

Keep automation inside the lab directory. Scheduling scans outside your authorised range would turn a learning script into an unauthorised activity.

## Security analysis

Version detection is valuable to both sides:

- An operator gains specificity: a service name plus version is more actionable than a port number.
- A defender gains an early warning signal: repeated probes against one service can indicate reconnaissance.

Defensive steps include minimising banner detail where policy permits, patching based on installed package versions rather than banners, and logging repeated connections from a single scanner address. On the lab target, confirm observability with:

```bash
sudo journalctl -u ssh --since "5 minutes ago" | tail -n 15
```

`journalctl -u ssh` filters to SSH logs, `--since "5 minutes ago"` limits the period, and `tail -n 15` shows the newest entries. Compare what appears here with what Nmap reported.

Limitations to record: banners can be false or stale; CPE strings can be broad; confidence below the maximum warrants a second check; and a patched system may still announce an older upstream version.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| Version column empty | Service did not respond | Verify with `curl` or `nc` |
| CPE missing in XML | Weak or generic match | Re-run with `--version-all` |
| Light and full scans disagree | Extra probes added detail | Report the intensity used |
| Python script raises `AttributeError` | Missing child element | Use `findtext` or the `text_of` helper |
| Inventory CSV has no rows | Wrong XML file name | Check the `-oA` base name |

## Option-by-option reference

Version detection shares flags with service detection, but the way you use them differs because the goal is the product string rather than just the service name.

| Option | Role | Practical consequence |
|---|---|---|
| `-sV` | Enable version detection | Produces product, version, extrainfo, and CPE fields |
| `-sS` | SYN scan | Finds the open ports that probes will target |
| `-p` | Port specification | Keeps probing focused on known lab services |
| `--version-intensity 5` | Middle intensity | Balanced detail and traffic; suitable baseline |
| `--version-light` | Intensity 2 | Faster, fewer fields, weaker identification |
| `--version-all` | Intensity 9 | Maximum probes; use when a version matters |
| `--version-trace` | Probe diagnostics | Reveals which probe produced a field |
| `-sU` | UDP scan | Allows version detection over UDP |
| `-oA` | All formats | Saves text, XML, and grepable output |
| `-v` | Verbose | Reports detection progress and fallback messages |

One distinction is easy to miss: the `VERSION` column in normal output is a human-readable combination of product and version, while XML keeps them separate. Always parse XML when a report needs exact fields, because splitting the text column by spaces breaks on product names that contain spaces.

A second distinction concerns CPE. A CPE identifier is generated from the match rules and can be broad, such as a family-level value with no exact version. A missing CPE is not a failed scan; it means the match was not specific enough to produce one. Record it as an absence, not as an error.

## Verification checklist

Use this checklist before publishing a version finding:

1. Confirm the listener with `sudo ss -lntp` on the target.
2. Record the locally installed version with `ssh -V`, `python3 --version`, or `dpkg-query -W`.
3. Run `-sV --version-intensity 5` and save with `-oA`.
4. Escalate to `--version-all` if a field is missing and the version matters.
5. Compare the banner with a second client such as `curl -sSI` or `nc`.
6. Parse the XML and record product, version, extrainfo, CPE, and match confidence.
7. State any disagreement between banner and installed package as a limitation.
8. Stop temporary services and restore snapshots.

Step 7 is the most important habit. A distribution may patch a package without changing the version string it announces, so the banner and the installed patch state can legitimately differ. A report that says "banner announced version X" is accurate; a report that says "host is vulnerable because of version X" goes beyond the evidence.

## Advanced: reconcile banner and local version

This short script compares observed versions from XML with versions you recorded locally. It deliberately uses a plain dictionary for ground truth, which is enough for a small lab.

```python
#!/usr/bin/env python3
import xml.etree.ElementTree as ET

expected = {
    "22": "9.6p1",
    "8080": "0.6",
}

root = ET.parse("nmap/versions-basic.xml").getroot()
for host in root.findall("host"):
    ports = host.find("ports")
    if ports is None:
        continue
    for port in ports.findall("port"):
        service = port.find("service")
        if service is None:
            continue
        portid = port.get("portid")
        observed = service.findtext("version", "")
        local = expected.get(portid, "not recorded")
        status = "match" if observed == local else "differs"
        print(f"port {portid}: banner={observed!r} "
              f"local={local!r} {status}")
```

`expected` holds the versions you recorded from the target; in a real exercise these would come from a package inventory. `service.findtext("version", "")` safely returns an empty string when no version element exists. The `status` comparison is string equality, which is sufficient for a teaching lab. A difference is not automatically a problem: it may reflect a patched package keeping its upstream banner.

For a larger lab, replace the dictionary with a CSV read by the `csv` module and keep the comparison logic unchanged. That is the smallest useful extension, and it avoids turning a teaching script into a framework.

## Handling partial matches

A partial match is common when a service returns only a fragment of a banner. The XML may contain a `product` element but no `version`, or a `cpe` value that names a family without a release. Treat these as useful but incomplete observations. A report can say that the service identified as a product family while leaving the version field blank.

When a field is missing, the first response should be to raise intensity deliberately and re-run on the same port. If the field still does not appear, check the service with an independent client. Some services never reveal a version, and no amount of probing will create one. Writing "version not observed" is more accurate than copying a version from a different port or from an assumption about the default installation.

Partial matches also matter when comparing scans. A lighter intensity may produce a family name while a heavier one adds a release number. Both results are valid for the settings used, so keep both XML files and record which one supports each statement in the report.

## Cleanup

Stop the temporary HTTP server, restore snapshots, and keep only the XML and CSV files needed for analysis. Confirm the lab network remains isolated.

## Knowledge check

1. Name the four version fields Nmap can report.
2. Why is a banner not proof of patch state?
3. What is CPE and why is it useful in a report?
4. How does `--version-all` differ from `--version-light`?
5. Which ElementTree method returns a default when a child is missing?

## References

- [Nmap Reference Guide: Service and Version Detection](https://nmap.org/book/man-version-detection.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Version Detection Technique](https://nmap.org/book/vscan-technique.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap XML Output Documentation](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [NIST Common Platform Enumeration Specification](https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir7695.pdf) — NIST, 2011. Accessed 2026-11-25.
- [Python `xml.etree.ElementTree` Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Python `csv` Module Documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation, 3.11+. Accessed 2026-11-25.
- [Debian `dpkg-query` Manual](https://man7.org/linux/man-pages/man1/dpkg-query.1.html) — Debian project, current. Accessed 2026-11-25.
