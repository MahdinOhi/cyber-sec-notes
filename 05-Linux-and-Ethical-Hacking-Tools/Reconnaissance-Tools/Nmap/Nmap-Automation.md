---
title: Nmap Automation
aliases:
  - Nmap Automation
  - Automated Nmap Parsing
tags:
  - nmap
  - automation
  - python
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nmap Automation

> [!info]+ Key idea
>
> Nmap automation means running a fixed scan profile, writing XML with `-oX`, and parsing that XML with `xml.etree.ElementTree` into a repeatable inventory. The value comes from consistency and evidence preservation, not from running scans faster.

> [!warning]+ Authorized use only
>
> Automate only the private lab range `192.168.56.0/24`. Build a scope guardrail into every script so that a changed input cannot send a scan outside the authorized boundary.

## Introduction

A single Nmap scan is useful. A scan that runs the same way every time, writes structured output, and can be compared with earlier runs is far more useful. Automation provides that consistency. It also introduces risk: a loop can be pointed at a much larger range by a typo, and a scheduler can repeat a scan indefinitely.

This note builds a small automation pipeline with the Python standard library. It uses `-oX` for output and `xml.etree.ElementTree` for parsing, so no third-party package is required. A scope guardrail validates targets before any scan runs.

The pipeline described here is the Nmap-specific counterpart to the general patterns in [[Reconnaissance-Automation]] and the reporting guidance in [[Reconnaissance-Reporting]].

## Pipeline Structure

```mermaid
flowchart TD
    A["Scope file"] --> B["Validate targets against lab range"]
    B --> C["Run Nmap with fixed profile and -oX"]
    C --> D["Write dated XML evidence"]
    D --> E["Parse XML into inventory"]
    E --> F["Compare with previous inventory"]
    F --> G["Generate findings report"]
```

Each stage writes files that the next stage reads. Raw XML is never overwritten. A comparison step detects change, and a reporting step turns the inventory into something a person can read.

## Scope Guardrail

The guard is the most important part of the pipeline.

```python
import ipaddress
from pathlib import Path

allowed = ipaddress.ip_network("192.168.56.0/24")
scope = Path.home() / "recon-lab" / "scope.txt"

valid = []
for line in scope.read_text().splitlines():
    text = line.strip()
    if not text:
        continue
    try:
        address = ipaddress.ip_address(text)
    except ValueError:
        print("Rejected non-address:", text)
        continue
    if address in allowed:
        valid.append(str(address))
    else:
        print("Rejected out-of-scope:", text)

if not valid:
    raise SystemExit("No valid in-scope targets")
Path.home().joinpath("recon-lab", "validated-targets.txt").write_text(
    "\n".join(valid) + "\n"
)
print("Accepted", len(valid), "targets")
```

`ip_network` defines the authorized range and `ip_address` parses each target. Anything outside the range is rejected. The script writes a validated target file that the collection step must use. Collection commands should not read the original scope file directly.

## Running Nmap From Python

`subprocess.run` invokes Nmap with an explicit argument list. Using a list rather than a shell string avoids injection problems.

```python
import subprocess
from datetime import datetime, timezone
from pathlib import Path

base = Path.home() / "recon-lab"
stamp = datetime.now(timezone.utc).strftime("%Y%m%dT%H%M%SZ")
out = base / "outputs" / stamp
out.mkdir(parents=True)

targets = (base / "validated-targets.txt").read_text().split()
for target in targets:
    command = [
        "nmap",
        "-sS",
        "-T3",
        "-p",
        "22,80,443",
        target,
        "-oX",
        str(out / f"nmap-{target}.xml"),
    ]
    result = subprocess.run(command, capture_output=True, text=True)
    if result.returncode != 0:
        print("Scan failed for", target, result.stderr.strip())

(base / "latest-run.txt").write_text(str(out) + "\n")
print("Evidence in", out)
```

Each target produces a separate XML file in a dated directory. A non-zero return code is reported rather than ignored. The `capture_output` option keeps the terminal clean while preserving errors for diagnosis.

## Parsing XML Into an Inventory

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab"
run = Path((base / "latest-run.txt").read_text().strip())
rows = []

for path in run.glob("nmap-*.xml"):
    root = ET.parse(path).getroot()
    for host in root.findall("host"):
        address = host.findtext("address[@addrtype='ipv4']", "unknown")
        for port in host.findall(".//port"):
            state = port.find("state")
            if state is None or state.get("state") != "open":
                continue
            service = port.find("service")
            name = service.get("name", "unknown") if service is not None else "unknown"
            rows.append(
                (address, port.get("portid"), port.get("protocol"), name)
            )

(run / "inventory.tsv").write_text(
    "\n".join("\t".join(row) for row in rows) + "\n"
)
print("Wrote", len(rows), "open ports")
```

`ET.parse` loads each XML file. Only ports with state open are kept. The service name is read from the optional service element. Expected output is a tab-separated inventory of one row per open port.

## Comparing Runs

```python
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"
runs = sorted(p for p in base.glob("*") if p.is_dir())
if len(runs) < 2:
    raise SystemExit("Need two runs")

def load(run):
    path = run / "inventory.tsv"
    if not path.exists():
        return set()
    return {tuple(line.split("\t")) for line in path.read_text().splitlines() if line}

added = sorted(load(runs[-1]) - load(runs[-2]))
removed = sorted(load(runs[-2]) - load(runs[-1]))
report = runs[-1] / "changes.txt"
report.write_text(
    "Added:\n"
    + "\n".join("\t".join(row) for row in added or [("none", "", "", "")])
    + "\nRemoved:\n"
    + "\n".join("\t".join(row) for row in removed or [("none", "", "", "")])
    + "\n"
)
print("Wrote", report)
```

The script loads the two most recent inventories as sets of tuples and reports additions and removals. Expected output in a stable lab is no changes.

## Error Handling

A pipeline must fail loudly. Check that each XML file exists, is non-empty, and parses. A truncated file often means the scan was interrupted. Validate with `ET.ParseError` before building an inventory.

Scans that fail because of privileges should be reported, not silently skipped. A non-zero return code from `subprocess.run` is the signal. Keep the error text in a log file so that a later reader can see why a target is missing.

## Choosing Libraries

The examples use only the standard library. `subprocess`, `ipaddress`, `pathlib`, and `xml.etree.ElementTree` are sufficient for a small pipeline. A maintained library such as `python-nmap` can simplify scan control, but it adds a dependency and should be adopted only when it removes substantial complexity. Record the library version if one is added.

## Privileges and Timing

The scan profile in the examples uses `-sS`, which needs root or `CAP_NET_RAW`. A pipeline that cannot obtain those privileges should use `-sT` instead. The profile should be fixed in one place and recorded with each run.

Timing options are part of the profile. Use `-T3`, a bounded rate, and a bounded retry count. Keep the profile stable across runs so that comparisons are meaningful. See [[Timing-Templates]].

## Firewall Interaction

A firewall that rate-limits drops makes results depend on timing. Because the profile is fixed, a change in results is more likely to be a real change in the target. If the profile changes, note that comparisons across that boundary are weaker.

## Detection and Remediation

An automated scan repeats at predictable intervals, which can make it easier to detect. In a lab this is harmless. On an authorized engagement, schedule scans at an agreed rate and coordinate them with the system owner. Rate limiting on the defender side can change results.

## Limitations

Automation inherits all the limitations of the underlying scan. A filtered result is still an inference. A version string is still a lead. Automation makes results repeatable, not necessarily correct.

## Common Errors

One error is reading a fixed filename that points to an old run. Another is parsing XML with regular expressions. A third is changing the scan profile between runs and treating the difference as a target change.

## Historical Context

Early automation used shell scripts and the greppable output format. As Python became common, XML with ElementTree became the standard approach. The pattern described here reflects that shift.

## Advanced Considerations

A mature pipeline stores the command, version, profile, and timestamps as metadata in each run directory. It generates reports from the normalized inventory and keeps the raw XML unchanged. This supports both automation and audit.

## Extended Discussion: Repeatability and Evidence

The main benefit of automation is not speed. It is that two runs can be compared without wondering whether the command changed. A fixed profile, dated evidence, and a stable parser produce results that can be trusted as a series.

## Summary

Validate targets, run a fixed profile with `-oX`, preserve dated XML, parse with ElementTree, and compare inventories. Use only the standard library unless a dependency clearly pays for itself.

## Historical Context

Early Nmap automation used shell scripts and the greppable output format. A typical script ran Nmap, piped the output through grep and awk, and wrote a text inventory. That worked until the output format changed. XML and Python replaced it because named attributes are more stable than delimited text.

## Verification With a Dry Run

A pipeline should support a dry run that validates targets and prints the commands without executing them.

```python
from pathlib import Path

base = Path.home() / "recon-lab"
targets = (base / "validated-targets.txt").read_text().split()
for target in targets:
    print("would scan", target, "ports 22,80,443 with -sS -T3")
```

A dry run catches a bad target file before any traffic is sent. It is a small piece of code with a large safety benefit. In a lab it is good practice; in an engagement it should be mandatory.

## Detailed Analysis of the Result Model

The pipeline stores three kinds of data: raw XML evidence, a normalized inventory, and a change report. Each serves a purpose. The XML preserves everything Nmap observed, including reasons and evidence that a parser may not yet use. The inventory is a compact view that supports analysis. The change report answers what differed between two runs.

Keeping these separate means a parser improvement can regenerate the inventory from the raw XML without touching the target. That is the main reason never to overwrite raw evidence.

## Security Analysis for Defenders

Automated scans repeat at predictable intervals. A defender can detect that pattern by looking for similar probe sets from the same source over time. Rate limiting changes the result because Nmap adapts its timing, so the defender's control affects the evidence.

Mitigation includes logging dropped packets, alerting on repeated port sequences, and correlating over long windows. The lab pipeline is harmless, but the same patterns matter on an authorized engagement.

## Extended Discussion: Testing the Parser

A parser is code and should be tested. A simple test uses a small XML file with one host, one open port, and one closed port, then asserts that the inventory has one row.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

sample = Path.home() / "recon-lab" / "outputs" / "sample.xml"
root = ET.parse(sample).getroot()
open_ports = [
    port
    for port in root.findall(".//port")
    if port.find("state") is not None
    and port.find("state").get("state") == "open"
]
assert len(open_ports) == 1, "Expected exactly one open port in the sample"
print("Parser self-check passed")
```

This is an assert-based self-check, not a full test suite. It catches the most common parser mistake: reading the wrong state value. Add tests when parsing logic becomes more complex.

## Additional Practical Notes

A pipeline should record its own errors. If a scan fails for one target, the other results are still valid, but the missing target must appear in the report. Write failures to a log file alongside the XML evidence.

## Final Note

The goal of automation is repeatable evidence. A pipeline that runs quickly but loses provenance has failed at its main purpose.

## Extended Example: A Run Metadata File

A metadata file makes a run self-describing.

```python
import platform
from datetime import datetime, timezone
from pathlib import Path

base = Path.home() / "recon-lab"
run = Path((base / "latest-run.txt").read_text().strip())
metadata = [
    f"UTC: {datetime.now(timezone.utc).isoformat()}",
    "Command: nmap -sS -T3 -p 22,80,443 <validated targets> -oX <file>",
    "Profile: SYN scan, normal timing, explicit ports",
    f"Python: {platform.python_version()}",
    "Scope: 192.168.56.0/24",
]
(run / "metadata.txt").write_text("\n".join(metadata) + "\n")
print((run / "metadata.txt").read_text())
```

The script writes the time, command, profile, Python version, and scope into the run directory. Expected output is a short record that explains how the XML files were produced. This is the minimum needed to make a run auditable months later.

## Extended Example: Verifying a Run Before Reporting

Before a report is generated, the pipeline should check that every expected file exists and parses.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab"
run = Path((base / "latest-run.txt").read_text().strip())
targets = (base / "validated-targets.txt").read_text().split()

for target in targets:
    path = run / f"nmap-{target}.xml"
    if not path.exists():
        print("MISSING", path)
        continue
    try:
        root = ET.parse(path).getroot()
    except ET.ParseError:
        print("MALFORMED", path)
        continue
    print("OK", target, len(root.findall("host")), "hosts")
```

The script verifies one XML file per validated target. Expected output is an OK line for each lab host. A missing or malformed file must be reported rather than silently skipped, because its absence changes the inventory.

## Extended Example: A Small End-to-End Runner

The following function ties the guard, collection, and parsing together. It is deliberately small so that each step can be read.

```python
import subprocess
import xml.etree.ElementTree as ET
from pathlib import Path

def run_lab_scan(target, output):
    command = ["nmap", "-sS", "-T3", "-p", "22,80", target, "-oX", str(output)]
    result = subprocess.run(command, capture_output=True, text=True)
    if result.returncode != 0:
        return None, result.stderr.strip()
    root = ET.parse(output).getroot()
    return len(root.findall("host")), None

base = Path.home() / "recon-lab"
out = base / "outputs" / "runner.xml"
hosts, error = run_lab_scan("192.168.56.10", out)
print("Hosts:", hosts, "Error:", error)
```

The function runs a narrow scan and returns either a host count or an error string. It never scans an address that was not passed in, so the guard remains outside the function. Expected result in the lab is one host and no error.

## Final Notes on Evidence

Automation should make evidence stronger, not weaker. Keep raw XML, write metadata, validate targets, and record failures. A pipeline that produces a clean report while silently dropping a target is worse than a manual scan that reports the failure.

## Final Summary

A safe Nmap pipeline has five properties: a hard scope check, a fixed scan profile, dated and unmodified XML evidence, a defensive parser, and a comparison step that reports change. Each property protects a different failure mode. Scope drift is prevented by the guard, inconsistent evidence by the profile, lost evidence by dated files, parser bugs by defensive code, and unnoticed change by comparison.

The pipeline in this note uses only the Python standard library. That is intentional: a small parser built with ElementTree works everywhere and is easy to review. Add dependencies only when they remove real complexity, and record their versions with the evidence.

The examples in this note are intentionally small enough to read in one sitting. A learner should run them by hand before putting them on a schedule, confirming that each file lands where expected and that the comparison step has two runs to work with.

The standard-library approach also makes the pipeline portable across a lab VM and a scanning host with minimal setup. That is a small but practical benefit when learning.

## Knowledge Check

- Why must a scope guardrail run before collection?
- Which Python module reads Nmap XML in these examples?
- Why should the raw XML file never be overwritten?
- Why should the scan profile stay stable across runs?

## References

- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python xml.etree.ElementTree Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Python subprocess Documentation](https://docs.python.org/3/library/subprocess.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Python ipaddress Documentation](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
