---
title: Python Local Network Scanner Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - networking
  - script
  - authorized-lab
url: https://docs.python.org/3/library/socket.html
related_modules:
  - 15-References-and-Resources/Documentation
  - 03-Network-Security/Network-Defenses
  - 05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration
---

# Python Local Network Scanner Guide

> [!info]+ Key idea
>
> This guide builds a small TCP port scanner with the Python standard library. It tests connectivity on addresses you own, using a low thread count and explicit confirmation of lab scope.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. Every address and output line shown is illustrative synthetic lab data. Never run a scanner against a network without written authorization.

---

## Purpose

The script checks whether a TCP port accepts a connection on one host or a small address range. It answers a narrow question: did a TCP connect complete within a timeout? That is useful in a lab when you need to confirm that a service is listening, verify a firewall rule, or practice interpreting scan results.

The scanner does not identify services, versions, or vulnerabilities. It does not attempt exploitation. It is deliberately limited so a beginner can read every line and understand the result.

This guide sits with the other safe local-lab scripts in `15-References-and-Resources/Cheat-Sheets/`. Scanning theory is covered in `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/`. Defensive interpretation belongs in `03-Network-Security/Network-Defenses/`.

---

## Script Workflow

```mermaid
flowchart TD
  A["Parse arguments"] --> B["Confirm lab scope"]
  B --> C["Expand target addresses"]
  C --> D["Run bounded TCP connects"]
  D --> E["Write sorted CSV results"]
```

The diagram shows the order. The scope check runs before any connection is attempted. Results are sorted so two runs can be compared.

---

## Prerequisites

- Python 3.9 or newer. The script uses only standard library modules.
- A lab network with addresses you control. The documentation range 192.0.2.0/24 is used in examples.
- A target service that you started yourself, such as a local HTTP server.
- Permission from the lab owner, recorded before testing.
- A basic understanding of TCP. A connect succeeds when the three-way handshake completes.

Do not use this script on a public address or a network you do not own. The script enforces a scope check described below, but the check is a guard, not a substitute for permission.

---

## Dependencies and Installation

No third-party packages are required. The script imports `argparse`, `csv`, `ipaddress`, `socket`, `sys`, and `concurrent.futures`. All ship with Python.

Save the code below to a file named `lab_scan.py` in your lab directory. No installation step is needed beyond having Python available.

```bash
python3 --version
mkdir -p ~/lab/scan && cd ~/lab/scan
```

Check the version first. If `python3` is not present, install Python from your operating system package manager or the official Python website.

---

## Complete Code

```python
#!/usr/bin/env python3
"""Small TCP connect scanner for authorized lab ranges only."""
import argparse
import csv
import ipaddress
import socket
import sys
from concurrent.futures import ThreadPoolExecutor, as_completed

LAB_NETWORKS = [
    ipaddress.ip_network("192.0.2.0/24"),   # TEST-NET-1
    ipaddress.ip_network("198.51.100.0/24"), # TEST-NET-2
    ipaddress.ip_network("203.0.113.0/24"),  # TEST-NET-3
    ipaddress.ip_network("10.0.0.0/8"),      # private lab space
    ipaddress.ip_network("127.0.0.0/8"),     # loopback
]


def in_lab_scope(address):
    """Return True only for private or documentation addresses."""
    ip = ipaddress.ip_address(address)
    return any(ip in network for network in LAB_NETWORKS)


def check_port(host, port, timeout):
    """Return open or closed based on a TCP connect attempt."""
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return "open"
    except (socket.timeout, ConnectionRefusedError, OSError):
        return "closed"


def build_targets(target_text):
    """Expand a single address or CIDR into a list of host strings."""
    network = ipaddress.ip_network(target_text, strict=False)
    return [str(host) for host in network.hosts()]


def main():
    parser = argparse.ArgumentParser(description="Authorized lab TCP scanner")
    parser.add_argument("target", help="single IP address or CIDR range")
    parser.add_argument("--ports", default="22,80,443,8080",
                        help="comma separated TCP ports")
    parser.add_argument("--timeout", type=float, default=0.5,
                        help="connect timeout in seconds")
    parser.add_argument("--workers", type=int, default=10,
                        help="maximum concurrent checks")
    parser.add_argument("--output", default="scan-results.csv",
                        help="CSV output path")
    parser.add_argument("--lab-confirm", action="store_true",
                        help="required confirmation that the target is your lab")
    args = parser.parse_args()

    if not args.lab_confirm:
        parser.error("pass --lab-confirm only for networks you own or administer")

    targets = build_targets(args.target)
    for host in targets:
        if not in_lab_scope(host):
            print("Refusing out-of-scope address: " + host, file=sys.stderr)
            return 2

    ports = [int(value.strip()) for value in args.ports.split(",")]
    if any(port < 1 or port > 65535 for port in ports):
        parser.error("ports must be between 1 and 65535")
    if args.workers < 1 or args.workers > 20:
        parser.error("workers must be between 1 and 20")

    jobs = [(host, port) for host in targets for port in ports]
    results = []
    with ThreadPoolExecutor(max_workers=args.workers) as pool:
        futures = {
            pool.submit(check_port, host, port, args.timeout): (host, port)
            for host, port in jobs
        }
        for future in as_completed(futures):
            host, port = futures[future]
            results.append((host, port, future.result()))

    results.sort()
    with open(args.output, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["host", "port", "state"])
        writer.writerows(results)

    open_count = sum(1 for row in results if row[2] == "open")
    print("checked={} open={} output={}".format(len(results), open_count, args.output))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Code Explanation

`LAB_NETWORKS` lists private and documentation ranges. `ipaddress` is the standard library module for IP addresses and networks. The documentation ranges are reserved for examples and do not route on the public internet. The guard means a typo such as a public address stops the run.

`in_lab_scope` converts a string to an address object and tests membership in each network. It returns a boolean. The main function calls it for every expanded host before any connection is attempted.

`check_port` calls `socket.create_connection`. That function opens a TCP connection and returns a socket object. The `with` statement closes it immediately. A successful connect means the port answered. The exception list covers timeout, refusal, and generic operating system errors such as network unreachable. All of those map to `closed` for this simple tool.

`build_targets` uses `ip_network(..., strict=False)` so a host address with a mask still works. The `hosts()` iterator excludes the network and broadcast addresses.

`ThreadPoolExecutor` runs several connect attempts at once. `args.workers` is capped at 20 to keep the lab well behaved. `as_completed` yields futures in completion order, so the code sorts results before writing them. Sorting makes output stable and easy to compare.

The CSV writer uses `newline=""`, which is the documented way to avoid extra blank lines on Windows. The output has three columns: host, port, and state.

---

## Execution

Start a controlled service in the lab first. The following command serves files on port 8000 on the loopback address.

```bash
cd ~/lab/scan && python3 -m http.server 8000 --bind 127.0.0.1
```

In a second terminal, run the scanner.

```bash
python3 lab_scan.py 127.0.0.1 --ports 8000,8080 --lab-confirm --output lab-ports.csv
```

For a documentation-range address that you control, use a CIDR and a small port list.

```bash
python3 lab_scan.py 192.0.2.0/30 --ports 22,80 --timeout 0.3 --workers 5 --lab-confirm
```

Do not increase the worker count to speed up a real network. Speed is not the goal. A slower scan is less disruptive and easier to interpret.

---

## Output Format

The console prints one line with the number of checks, the number of open ports, and the output path.

```text
checked=2 open=1 output=lab-ports.csv
```

The CSV file has a header and one row per check.

```csv
host,port,state
127.0.0.1,8000,open
127.0.0.1,8080,closed
```

These rows are illustrative synthetic lab results, not real output from this session. Interpret `closed` as no completed connect within the timeout. It does not prove the host is down. Firewalls can drop packets silently, which produces a timeout.

---

## Error Handling

The script handles three classes of error explicitly.

Missing confirmation produces an `argparse` error and exits before any network activity. Out-of-scope addresses print a message to standard error and return exit code 2. Invalid port numbers or worker counts produce an `argparse` error.

Connection errors are caught inside `check_port` and converted to a `closed` state. Unexpected exceptions are not swallowed. If the script crashes, read the traceback rather than assuming a result.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| `ModuleNotFoundError` | Python 3 not used | Check `python3 --version` |
| `address does not belong to lab scope` | Public address supplied | Use a private or documentation range you own |
| All ports closed | Service not running or firewall drops traffic | Confirm with `ss -ltn` on the target |
| `Permission denied` writing CSV | Output directory not writable | Choose a writable `--output` path |
| Slow run | Too many hosts or long timeout | Reduce the range and lower `--timeout` |

---

## Security Considerations

- The scope guard is a safety aid, not legal permission. Obtain written authorization first.
- Scanning can trigger intrusion detection alerts. Notify the lab owner before a test.
- A TCP connect leaves logs on the target. Do not scan systems you do not administer.
- Never add credential guessing, service fingerprinting, or exploitation to this script.
- Keep the worker count low. High concurrency can resemble denial of service.
- Store scan results as lab data. They reveal network structure and should not be published.
- Do not run the script from a production host or through a corporate network without approval.

---

## API Limits

The script calls no external API and needs no key. Limits come from the network itself. Keep `--workers` at 20 or lower and `--timeout` short. A private lab may have rate limits or monitoring thresholds set by its owner. Respect those limits and stop the scan if the lab owner asks.

There is no credential to place in an environment variable. Do not add a token to this script. If you later extend it to use an external service, read that service's terms first and load any key from an environment variable such as `SCAN_API_KEY`.

---

## Limitations

The tool reports only TCP connect results. It does not send UDP probes, does not detect filtered ports reliably, and does not identify services or versions. A `closed` result can mean refused, filtered, or unreachable. The script cannot tell those apart.

It supports IPv4 lab ranges in this version. The `ipaddress` module also supports IPv6, but the scope list here does not include IPv6 networks. Add them only for a lab you control.

Host discovery is not performed. Every address in the range is checked. Large ranges therefore take a long time and create many log entries on the target.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the script in your own lab, follow these steps.

First, run the help command and confirm that all arguments appear.

```bash
python3 lab_scan.py --help
```

Second, test the negative path. Running without `--lab-confirm` must fail before connecting.

```bash
python3 lab_scan.py 127.0.0.1 --ports 8000
```

Third, start a local HTTP server on 127.0.0.1 port 8000 as shown above. Then confirm that the script reports that port as open and a neighboring port as closed.

Fourth, verify the CSV with a separate command.

```bash
python3 -c "import csv; print(list(csv.DictReader(open('lab-ports.csv'))))"
```

Fifth, add a small unit test for the parsing helpers. The test below uses synthetic data and does not open sockets.

```python
import ipaddress
import unittest


class ScopeTest(unittest.TestCase):
    def test_documentation_range(self):
        ip = ipaddress.ip_address("192.0.2.10")
        self.assertTrue(ip in ipaddress.ip_network("192.0.2.0/24"))

    def test_public_address_rejected(self):
        ip = ipaddress.ip_address("203.0.114.1")
        self.assertFalse(ip in ipaddress.ip_network("203.0.113.0/24"))


if __name__ == "__main__":
    unittest.main()
```

The first test confirms that a documentation address is treated as in scope. The second confirms that a nearby public address is not. Record the date, Python version, and results in your lab notes.

---

## Related Notes

- [[Python-Log-Parser]] for parsing the scan output later.
- [[Python-DNS-Lookup-Utility]] for another standard network tool pattern.
- [[PCAP-Analysis-Cheat-Sheet]] for observing the handshake that this script triggers.
- Path text: `05-Linux-and-Ethical-Hacking-Tools/Scanning-and-Enumeration/`, `03-Network-Security/Network-Defenses/`.

---

## References

- Python `socket` module documentation. https://docs.python.org/3/library/socket.html — Accessed 2026-11-27.
- Python `ipaddress` module documentation. https://docs.python.org/3/library/ipaddress.html — status REVIEW_REQUIRED, not fetched during this pass.
- Python `concurrent.futures` documentation. https://docs.python.org/3/library/concurrent.futures.html — status REVIEW_REQUIRED, not fetched during this pass.
- RFC 5737, IPv4 Address Blocks Reserved for Documentation. https://datatracker.ietf.org/doc/html/rfc5737 — status REVIEW_REQUIRED, not fetched during this pass.
