---
title: Reconnaissance Automation
aliases:
  - Reconnaissance Automation
  - Automated Recon Pipelines
tags:
  - reconnaissance
  - automation
  - python
  - linux
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Reconnaissance Automation

> [!info]+ Key idea
>
> Reconnaissance automation turns repeated lookups into a reproducible pipeline that collects, normalises, stores, and compares evidence. Its value comes from consistency and change detection, not from running tools faster.

> [!warning]+ Authorized use only
>
> Automate only lab-owned domains and the private range `192.168.56.0/24`. Build scope checks into every script so that a mistyped input cannot send scans to systems outside the authorized boundary.

## Introduction

A manual reconnaissance exercise works once. A scripted one works the same way every time, stores its evidence in a predictable format, and can be compared with earlier runs. That consistency is what makes automation worthwhile. It is not primarily about speed; it is about repeatability and the ability to notice change.

Automation also introduces risk. A loop that was meant to query eight lab hosts can easily be pointed at eight thousand addresses by a typo. A scheduler can run a scan repeatedly and create a persistent load on a network. For these reasons, a reconnaissance pipeline needs guardrails: an explicit scope file, validation before every action, rate limits, and logs.

This note explains how to structure a small, safe automation pipeline using Bash and Python on Linux. It uses Nmap XML output as the main example because parsing scan results is the most common automation task in this domain.

## What to Automate

Not every task benefits from automation. Good candidates are actions that are repeated, produce structured output, and need to be compared over time.

- Host discovery on a fixed lab range, stored as XML for comparison.
- DNS record collection for a fixed set of names.
- Certificate log queries for owned domains.
- Parsing Nmap XML into a simple inventory of hosts and ports.
- Comparing two inventories to find additions and removals.
- Generating a Markdown findings table for a report.

Poor candidates include one-off manual validation, subjective interpretation of a banner, and any action that requires a judgement about scope. Keep those steps manual.

## Pipeline Architecture

A simple pipeline has four stages. Each stage writes files that the next stage reads, which makes failures visible and results reproducible.

```mermaid
flowchart TD
    A["Scope file"] --> B["Collection commands"]
    B --> C["Raw evidence files"]
    C --> D["Normalisation and parsing"]
    D --> E["Structured inventory"]
    E --> F["Compare with previous run"]
    F --> G["Report and alerts"]
```

The scope file is the input that controls everything. Collection commands read it rather than embedding addresses in code. Raw evidence is never overwritten, because a later parsing bug should not force a new scan. Normalisation converts different formats into one inventory structure. Comparison produces change records, and reporting turns them into something a person can read.

## The Scope Guardrail

The most important piece of automation is a check that refuses to run outside the authorized range. The Python example below reads a scope file, validates each target with the `ipaddress` module, and exits if anything is outside the private lab range.

```python
import ipaddress
import sys
from pathlib import Path

scope = Path.home() / "recon-lab" / "scope.txt"
allowed = ipaddress.ip_network("192.168.56.0/24")

targets = [line.strip() for line in scope.read_text().splitlines() if line.strip()]
valid = []
for target in targets:
    try:
        address = ipaddress.ip_address(target)
    except ValueError:
        print(f"Rejected non-address entry: {target}")
        continue
    if address in allowed:
        valid.append(str(address))
    else:
        print(f"Rejected out-of-scope address: {target}")

if not valid:
    raise SystemExit("No valid in-scope targets, refusing to continue")
print("Accepted targets:", ", ".join(valid))
```

The script uses only the standard library. `ip_network` defines the authorized range, and `ip_address` parses each target. Anything that is not an address or is outside the range is rejected with a clear message. The final guard exits before any scanning occurs if the accepted list is empty.

> [!important]+ Validate before every run
>
> A scope check at the top of a script is useful only if the script cannot bypass it. Keep collection commands downstream of the check and pass them only the validated list.

## Collecting Evidence with Bash

A Bash wrapper runs the tools and writes dated output. It reads the validated target file and uses conservative timing.

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE="$HOME/recon-lab"
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
OUT="$BASE/outputs/$STAMP"
mkdir -p "$OUT"

# Record tool versions for reproducibility
nmap --version | head -n 2 > "$OUT/versions.txt"
python3 --version >> "$OUT/versions.txt"

# Scan only hosts accepted by the scope guard
while read -r HOST; do
  nmap -sS -T3 -p 22,80,443 "$HOST" -oX "$OUT/nmap-$HOST.xml"
done < "$BASE/validated-targets.txt"

printf '%s\n' "$OUT" > "$BASE/latest-run.txt"
echo "Evidence written to $OUT"
```

`set -euo pipefail` makes the script stop on errors, undefined variables, and failures in a pipeline. The `date` command creates a UTC timestamp so that runs sort in chronological order. Versions are stored because output formats change between releases. The loop scans one validated host at a time, which keeps the rate low and makes failures easy to attribute.

Expected output is a directory containing version information and one XML file per host. The path is written to `latest-run.txt` so that the parsing step can find the most recent evidence without guessing.

## Parsing Nmap XML

Nmap's `-oX` option writes structured XML. Python's `xml.etree.ElementTree` reads it with no extra dependency. The example below extracts hosts, ports, states, and service names.

```python
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path.home() / "recon-lab"
latest = (base / "latest-run.txt").read_text().strip()
rows = []

for path in Path(latest).glob("nmap-*.xml"):
    root = ET.parse(path).getroot()
    for host in root.findall("host"):
        address = host.findtext("address[@addrtype='ipv4']", "unknown")
        for port in host.findall(".//port"):
            state_el = port.find("state")
            if state_el is None or state_el.get("state") != "open":
                continue
            service = port.find("service")
            name = service.get("name", "unknown") if service is not None else "unknown"
            rows.append((address, port.get("portid"), port.get("protocol"), name))

out = Path(latest) / "inventory.tsv"
out.write_text("\n".join("\t".join(row) for row in rows) + "\n")
print(f"Wrote {len(rows)} open ports to {out}")
```

`ET.parse` loads each XML file. `findall("host")` selects host elements, and `findall(".//port")` finds port elements anywhere below a host. Only ports with state open are kept. The service name is read from the optional `service` element. The output is tab-separated so that it can be loaded into another script or a spreadsheet.

Expected result is one line per open port with address, port number, protocol, and service name. In the lab this should contain only entries inside `192.168.56.0/24`. A single address outside that range indicates a parsing mistake or a scope failure and should stop the workflow.

## Comparing Runs

Change detection is the main benefit of automation. The script below compares the current inventory with the previous one and reports differences.

```python
from pathlib import Path

base = Path.home() / "recon-lab" / "outputs"
runs = sorted(p for p in base.glob("*") if p.is_dir())
if len(runs) < 2:
    raise SystemExit("Need two runs to compare")

def load(run):
    path = run / "inventory.tsv"
    if not path.exists():
        return set()
    return {tuple(line.split("\t")) for line in path.read_text().splitlines() if line}

current, previous = load(runs[-1]), load(runs[-2])
added = sorted(current - previous)
removed = sorted(previous - current)

report = runs[-1] / "changes.txt"
lines = ["Added:"]
lines += ["\t".join(row) for row in added] or ["none"]
lines += ["Removed:"]
lines += ["\t".join(row) for row in removed] or ["none"]
report.write_text("\n".join(lines) + "\n")
print(f"Wrote change report to {report}")
```

The script loads both inventories as sets of tuples, then computes additions and removals. Using tuples makes comparisons exact and avoids ambiguity from tab characters in values. Expected output is a short text file listing new and removed ports. In a stable lab there should be no changes, which is a useful baseline.

## Choosing Libraries and Avoiding Dependencies

The examples in this note use only the Python standard library. That is a deliberate choice: a parser built with `xml.etree.ElementTree` and `pathlib` works on any Python 3.11 installation and does not need a package manager. For larger pipelines, maintained libraries such as `python-nmap` can simplify scan control, but they add a dependency that must be installed and versioned.

The rule is to add a dependency only when it removes substantial complexity. Parsing XML does not justify one. Driving a tool through a well-tested client library may justify it if the alternative is fragile string handling. When a dependency is added, record its version in `versions.txt` alongside the tool versions so that a report can be reproduced later.

## Error Handling and Verification

Automation must fail loudly. A scan that returns no hosts could mean an empty network, a wrong interface, or a mistyped address. Treat it as an error until verified. Check that output files exist and are non-empty, and confirm that the XML root contains at least one host element.

Rate limits matter even in a lab. A loop that scans many hosts should include a delay or use Nmap's timing options rather than running at full speed. On any authorized production engagement, use conservative timing and coordinate with the system owner.

Verification should be independent of the pipeline. Re-run one command by hand and compare its output with the stored file. If they differ, investigate before trusting the report.

## Scheduling and Guardrails

A scheduled pipeline is useful only when it cannot drift out of scope. The scheduler should run a single entry script, and that script should perform the scope check before any tool is launched. Do not put raw addresses in a crontab where they can be edited without review. Keep the authorized range in one file that is read by every stage.

A simple cron entry for a lab looks like this. It runs once per day at a fixed time and writes output to a log so that failures can be inspected.

```cron
# Daily lab reconnaissance run, authorized range defined in scope.txt
0 3 * * * /usr/bin/python3 /home/user/recon-lab/scripts/guard.py >> /home/user/recon-lab/logs/guard.log 2>&1
```

The script referenced by the entry should validate the scope file and only then call the collection wrapper. Output is appended to a log file rather than discarded, because a silent failure is the most dangerous outcome in automation. In a learning lab, daily collection is more than enough; more frequent runs add load without teaching anything new.

Before enabling a schedule, run the whole pipeline by hand and confirm that every output file lands where expected. Check that the raw evidence directories are being created with dated names and that the comparison step has at least two runs to work with.

## Working With Multiple Output Formats

Nmap can write several formats in a single run by repeating output flags. Writing both XML and normal text is useful because the XML is machine-readable while the text is easy for a person to check.

```bash
# Write XML and normal text from one scan of a lab host
nmap -sS -T3 -p 22,80 192.168.56.10 \
  -oX ~/recon-lab/outputs/lab.xml \
  -oN ~/recon-lab/outputs/lab.txt
```

The `-oX` flag writes structured output for parsing, and `-oN` writes a plain report. A third format, `-oG`, is greppable but is deprecated in current Nmap releases and should not be used in new automation. The XML format is the correct choice for a Python pipeline.

When a run completes, verify that both files exist and that the XML contains a host element. A truncated XML file will cause `ElementTree.parse` to raise an exception, which should be caught and reported rather than ignored. A small wrapper that checks file size before parsing prevents a partial write from producing a misleading inventory.

## Security Analysis

Automation helps defenders as well as testers. A scheduled pipeline that watches your own external assets detects changes that might otherwise go unnoticed for months. New certificates, new DNS records, and newly open ports are all signals worth reviewing.

From an attacker's perspective, the same pipeline reduces the effort needed to monitor a target continuously. This asymmetry is why defensive monitoring is important: an organisation that watches its own surface can detect changes as quickly as an outside observer.

Detection of automated reconnaissance is easier than detection of a one-off scan because repetition creates patterns. Rate-based alerts, consistent timing intervals, and repeated queries to the same source can all be flagged. Rate limiting by the defender reduces the effect of such activity.

## Legal and Operational Risks

The main risk is scope drift caused by automation. A script that reads a target list will happily process whatever is in that file. Validate the list against a hard-coded authorized range before every run, as shown above. Keep the scope file under version control so that changes are visible.

Operational risk comes from repetition. A scan that is safe once may be disruptive if it runs every hour. Schedule collection at a rate appropriate to the question, and stop the pipeline if a target begins to behave unexpectedly.

Another risk is storing sensitive evidence. Even lab evidence should be kept in a dedicated directory with restricted access. On real engagements, follow the client's data handling requirements.

## Common Errors

One error is parsing XML with regular expressions instead of a proper parser. XML has escaping rules and attribute variations that make ad hoc parsing fragile. Use `ElementTree`.

A second is overwriting previous output. A pipeline that writes to a fixed filename loses history, which destroys change detection. Always write to a dated directory.

A third is assuming an empty result means no exposure. Verify connectivity and scope first. A fourth is ignoring tool version changes, which can silently alter output structure.

## Advanced Considerations

A mature pipeline stores raw evidence in an append-only layout, produces a structured inventory on every run, and emits an alert when a change is detected. Reports are generated from the same data so that they cannot drift from the evidence. This connects directly to [[Reconnaissance-Reporting]].

Further advanced work includes parallel collection with strict rate limits, deduplication of assets across sources, and correlation with registration and certificate data. Each addition increases complexity, so add it only when the simple pipeline cannot answer the question.

## Summary of the Pipeline

A safe pipeline has one authorized input, a validation step that refuses out-of-scope targets, collection commands that write dated raw evidence, a parser that produces a structured inventory, and a comparison step that reports change. Each stage reads files written by the previous one and never overwrites history. Start with the smallest version that works, run it by hand, and add features only when a missing capability becomes obvious.

## Knowledge Check

- Why is repeatability more valuable than raw speed in reconnaissance automation?
- What should a scope guardrail do before any collection command runs?
- Why must raw evidence never be overwritten?
- Which Python module reads Nmap XML in the examples above?

## References

- [Nmap XML Output](https://nmap.org/book/output-formats-xml-output.html) — Nmap Project, current. Accessed 2026-11-25.
- [Nmap Reference Guide](https://nmap.org/book/man.html) — Nmap Project, current. Accessed 2026-11-25.
- [Python xml.etree.ElementTree Documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Python ipaddress Documentation](https://docs.python.org/3/library/ipaddress.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/) — Free Software Foundation, current. Accessed 2026-11-25.
- [NIST SP 800-115: Technical Guide to Information Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-25.
- [MITRE ATT&CK: Active Scanning T1595](https://attack.mitre.org/techniques/T1595/) — MITRE, current. Accessed 2026-11-25.
