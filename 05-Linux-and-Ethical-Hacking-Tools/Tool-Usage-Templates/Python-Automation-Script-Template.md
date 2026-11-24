---
title: Python Automation Script Template
aliases:
  - Python Automation Script Template
  - Python Script Template
tags:
  - template
  - python
  - automation
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Python Automation Script Template

> [!info]+ Key idea
> A Python automation note must be a complete, runnable script with a clear purpose, argument parsing, error handling, a scope guard, and verification steps. This template provides that skeleton with a working Nmap XML parser that runs on the Python standard library alone.

> [!warning]+ Authorized scope
> Automation must enforce the lab boundary in code, not rely on the operator remembering it. The example script refuses to process addresses outside private ranges. Never adapt it to target public systems or real credentials.

## 1. Purpose of this template

Automation is where a learner turns repeated manual work into a reliable process. A good automation note teaches more than a working script. It explains the input and output formats, the control flow, the error handling, and the reason each safety check exists. A beginner who can only paste a script cannot debug it when the tool version changes.

This template requires a concrete structure: purpose, environment, dependencies, input and output contract, the full script, an explanation of each part, a worked run, verification, error handling, safety notes, and cleanup. The script itself must be complete and runnable. A fragment that omits imports or error handling is not acceptable here, because the reader is expected to copy it into a lab VM and run it.

The example script parses an Nmap XML file into a CSV inventory. It performs no network activity, which makes it safe to run in any lab and easy to test with a generated file. The scope guard demonstrates an important habit: code should refuse out-of-scope data rather than trust the operator.

## 2. When to use this template

Use this template for any Python automation note in the domain: parsing Nmap XML, filtering a PCAP with dpkt, building requests with the requests library, generating test hashes, or summarising tool output. Use the [[Bash-Automation-Script-Template]] when the task is simpler file and process orchestration, and [[Command-Reference-Template]] for the tool commands that produce the input.

Do not use this template for a general Python lesson. The scripting fundamentals belong in the Linux fundamentals module. This template assumes the reader knows variables, loops, and functions.

## 3. The template structure

The block below is the reusable note structure. It names every heading a Python automation note should contain and states what goes in each one.

```text
# Automate <task> with Python

> [!info]+ Key idea
> <One sentence naming the task and the automation benefit.>

> [!warning]+ Authorized use only
> <The exact lab boundary and the rule that the code enforces it.>

## 1. Purpose
<What manual task this replaces and why a script is more reliable.>

## 2. Environment and dependencies
Python version: 3.11 or newer.
Operating system: Ubuntu 24.04 or Kali 2025.x.
Third party libraries: <name and install command, or none>.

## 3. Input and output contract
Input: <file format and a sample path>
Output: <file format and a sample path>
Behaviour on bad input: <fail with a clear message and non-zero status>

## 4. Safety design
<Which checks in the code enforce scope and what they refuse to process.>

## 5. Complete script
<The full runnable program including imports, functions, main, and guard.>

## 6. How the script works
<Explain argument parsing, parsing logic, error handling, and exit codes.>

## 7. Worked run
<The exact command line and a described expected result.>

## 8. Verification
<How to confirm the output file is correct using a second command.>

## 9. Error handling and common failures
<Table of message, cause, and fix.>

## 10. Cleanup
<What generated files to remove after the lab.>

## References
<Five to ten primary sources with the access date 2026-11-25.>
```

## 4. Complete worked script

The program below parses an Nmap XML file and writes a CSV inventory. It uses only the standard library, so it runs on a clean Ubuntu 24.04 or Kali 2025.x VM with Python 3.11 or newer. It performs no network activity. It refuses to emit rows for addresses outside the private ranges used in this domain.

```python
#!/usr/bin/env python3
"""Parse an Nmap XML file into a CSV inventory of lab hosts.

Authorized use only. This script never opens a network socket. It refuses to
write rows for addresses outside the lab private ranges.
"""

import argparse
import csv
import ipaddress
import logging
import sys
import xml.etree.ElementTree as ET
from pathlib import Path

ALLOWED_NETWORKS = (
    ipaddress.ip_network("192.168.56.0/24"),
    ipaddress.ip_network("10.0.0.0/24"),
    ipaddress.ip_network("172.16.0.0/16"),
)


def in_scope(address):
    """Return True when an address belongs to an authorized lab range."""
    try:
        ip = ipaddress.ip_address(address)
    except ValueError:
        logging.warning("Skipping invalid address %s", address)
        return False
    return any(ip in network for network in ALLOWED_NETWORKS)


def parse_scan(xml_path):
    """Yield tuples of address, hostname, port, and service state."""
    tree = ET.parse(xml_path)
    root = tree.getroot()
    for host in root.findall("host"):
        address_node = host.find("address")
        if address_node is None:
            continue
        address = address_node.get("addr", "")
        if not in_scope(address):
            logging.warning("Out of scope address skipped: %s", address)
            continue
        hostnames = host.find("hostnames")
        name = ""
        if hostnames is not None:
            first_name = hostnames.find("hostname")
            if first_name is not None:
                name = first_name.get("name", "")
        ports = host.find("ports")
        if ports is None:
            yield address, name, "", "no port data"
            continue
        for port in ports.findall("port"):
            port_id = port.get("portid", "")
            state_node = port.find("state")
            state = state_node.get("state", "") if state_node is not None else ""
            yield address, name, port_id, state


def write_inventory(rows, output_path):
    """Write inventory rows to a CSV file with a stable header."""
    with output_path.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["address", "hostname", "port", "state"])
        writer.writerows(rows)


def build_parser():
    """Define command line arguments with helpful defaults."""
    parser = argparse.ArgumentParser(
        description="Convert an authorized Nmap XML scan into a CSV inventory."
    )
    parser.add_argument("xml_file", type=Path, help="path to the Nmap XML file")
    parser.add_argument("output_file", type=Path, help="path for the CSV output")
    parser.add_argument(
        "-v", "--verbose", action="store_true", help="enable debug logging"
    )
    return parser


def main(argv=None):
    """Run the program and return a process exit status."""
    logging.basicConfig(
        level=logging.DEBUG if argv and "-v" in argv else logging.INFO,
        format="%(levelname)s: %(message)s",
    )
    args = build_parser().parse_args(argv)

    if not args.xml_file.is_file():
        logging.error("Input file not found: %s", args.xml_file)
        return 2

    try:
        rows = list(parse_scan(args.xml_file))
    except ET.ParseError as error:
        logging.error("Invalid XML in %s: %s", args.xml_file, error)
        return 3
    except OSError as error:
        logging.error("Could not read %s: %s", args.xml_file, error)
        return 4

    if not rows:
        logging.error("No in-scope hosts found in %s", args.xml_file)
        return 5

    try:
        write_inventory(rows, args.output_file)
    except OSError as error:
        logging.error("Could not write %s: %s", args.output_file, error)
        return 6

    logging.info("Wrote %d rows to %s", len(rows), args.output_file)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### 4.1 Why this skeleton is safe and complete

The script has a shebang, a docstring that states the authorized boundary, explicit imports, constants for the allowed networks, four small functions, an argument parser, a main function that returns exit codes, and a standard entry point guard. Error handling covers a missing input file, malformed XML, an unreadable file, an empty result, and an unwritable output. Each failure returns a distinct non-zero status, which is useful in automation because a calling shell can test the result.

The scope guard is the important teaching point. The function in_scope converts each address with the ipaddress module and checks membership against three lab networks. Any address outside those ranges is skipped with a warning. If a learner accidentally points the script at a scan of a public range, it produces an empty result and exits with status 5 rather than writing a report.

## 5. Worked run

Assume a lab scan was saved with an XML output option, which is described in [[Command-Reference-Template]]. The following commands are run inside the lab VM.

```bash
python3 nmap_inventory.py ~/lab03-scan.xml ~/inventory.csv
wc -l ~/inventory.csv
head -5 ~/inventory.csv
```

The first command parses the file and writes the CSV. The second counts lines; with a header and four rows it prints 5. The third shows the header and first rows. The output is described rather than invented, because the actual values depend on the learner's own scan.

## 6. Verification and common failures

Verification means checking the output with a second tool that does not share the script's logic. Count the lines, open the file in a spreadsheet, or compare against a known generated input. Confirm that no out-of-scope address appears in the CSV.

| Message or symptom | Cause | Fix |
| Input file not found | Wrong path or wrong working directory | Use an absolute path and run ls first |
| Invalid XML | Scan was interrupted or truncated | Re-run the scan and write a fresh XML file |
| No in-scope hosts found | Target was outside the allowed ranges | Confirm the lab range and the scan target |
| Could not write output | Directory does not exist or is not writable | Create the directory with mkdir and check permissions |
| SyntaxError on run | File was edited on Windows with CRLF or has a typo | Check line endings and run python3 -m py_compile |

## 7. Safety and ethics reminder

State the authorized boundary at the top of every automation note and repeat it in the safety design section. Prefer scripts that read prepared files over scripts that send packets. When a script must interact with a target, include a scope guard in code and a dry-run mode. Never embed real credentials, and never use generated data from one lab in another context. Remind the reader that a script scales mistakes as well as successes, so a bad scope check can cause far more harm than a manual error.

## 8. Cleanup

Delete the CSV and any generated XML file after the exercise, or move them into the lab evidence folder if the report requires them. Remove any virtual environment created for the lab. Restore the VM snapshot if the script installed packages. Keep the script itself in the vault as a reusable template.

## Extending the skeleton safely

The parser shown above reads a file and writes a file, which is the safest possible starting point for automation. When you extend it, add one capability at a time and keep the scope guard in place. A common first extension is to accept more than one input file. Do that with a list argument and parse each file through the same validation function so that no file bypasses the guard. A second extension is to write JSON as well as CSV. Put the format choice behind an argument and keep the row building logic shared, so the two output paths cannot disagree.

If you add network activity, introduce a dry-run mode before anything else. A dry run prints what the script would do without sending packets, and it should be the default. Only an explicit flag should enable live behaviour, and that flag should still enforce the allowed networks. Explain in the note that the dry run is the verification step for the scope guard. Never remove the guard because it makes a lab exercise inconvenient; that is exactly the moment a script becomes dangerous.

Dependencies deserve a short paragraph even when the example uses only the standard library. Name the Python version you tested and give the official installation command for any third party module. Explain why the module is needed rather than adding it by habit. If a module is educational or a reimplementation, label it as such and point to the maintained library that should be used in production. This keeps the automation notes consistent with the accuracy rules of the domain.

## Pre-save validation checklist

Before saving, run the script on a generated input file and confirm it exits with status zero. Test at least one failure path, such as a missing input file or malformed XML, and confirm the message is clear. Check that the script has a shebang, a docstring stating authorized use, explicit imports, a main function, and an entry point guard. Verify that every error path returns a distinct non-zero status and that out-of-scope addresses are skipped. Confirm all code blocks have language identifiers and that every reference ends with Accessed 2026-11-25.

## References

- Python 3 Documentation — Python Software Foundation, current. https://docs.python.org/3/. Accessed 2026-11-25.
- argparse documentation — Python Software Foundation, current. https://docs.python.org/3/library/argparse.html. Accessed 2026-11-25.
- ipaddress documentation — Python Software Foundation, current. https://docs.python.org/3/library/ipaddress.html. Accessed 2026-11-25.
- xml.etree.ElementTree documentation — Python Software Foundation, current. https://docs.python.org/3/library/xml.etree.elementtree.html. Accessed 2026-11-25.
- logging documentation — Python Software Foundation, current. https://docs.python.org/3/library/logging.html. Accessed 2026-11-25.
- csv documentation — Python Software Foundation, current. https://docs.python.org/3/library/csv.html. Accessed 2026-11-25.
- Nmap XML output reference — Nmap Project, current. https://nmap.org/book/output-formats-xml-output.html. Accessed 2026-11-25.
- NIST SP 800-115 Technical Guide to Information Security Testing — NIST, 2008. https://csrc.nist.gov/pubs/sp/800/115/final. Accessed 2026-11-25.
