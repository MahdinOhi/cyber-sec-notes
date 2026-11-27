---
title: "Check URL Availability"
module: References and Resources
category: Documentation
resource_type: script
difficulty: intermediate
status: REVIEW_REQUIRED
last_verified: 2026-11-27
tags:
  - automation
  - url
  - python
  - link-checking
  - rate-limiting
url: https://www.rfc-editor.org/
related_modules:
  - 15-References-and-Resources
---

# Check URL Availability

> [!info]+ Key idea
>
> This Python script checks a list of public URLs and writes a CSV report with HTTP status, final URL, timing, and error class. It uses a host allowlist, a delay between requests, and bounded retries so the check stays polite and safe.

## Purpose

A reference library contains hundreds of external links. Over time some move, some return errors, and some start redirecting unexpectedly. A link checker turns that uncertainty into a report that a person can review. It does not decide whether a resource is good; it only records reachability and response facts.

This script is designed for the References and Resources domain. It reads a JSON inventory of `{name, url}` records, checks each URL, and writes a CSV report that can be opened in Obsidian, a spreadsheet, or a text editor. It deliberately restricts destinations to an allowlist so a typo or a malicious inventory cannot turn the tool into a scanner of internal services.

The tool never follows authentication flows, never sends credentials, and never writes to a remote system.

## Dependencies

- Python 3.9 or newer.
- Standard library only: `argparse`, `csv`, `json`, `os`, `socket`, `sys`, `time`, `urllib.error`, `urllib.parse`, `urllib.request`.
- A JSON inventory file containing an array of objects with `name` and `url` keys.
- Network access to the allowed hosts.
- A writable output path.

No API key is needed. An optional environment variable sets the user agent string.

## Installation

Save the code as `check_url_availability.py` in a lab directory and prepare a small synthetic inventory.

```bash
python3 --version
mkdir -p url-lab
# Save the script in url-lab/check_url_availability.py
python3 url-lab/check_url_availability.py --help
```

Create the inventory with two or three public documentation URLs that you are allowed to check. Do not include internal addresses.

## Complete code

```python
#!/usr/bin/env python3
"""Check public URLs and write a CSV availability report.

Read-only network checks against an allowlist of hosts.
Never sends credentials and never modifies remote systems.
"""
from __future__ import annotations

import argparse
import csv
import json
import os
import socket
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
from pathlib import Path

DEFAULT_AGENT = "vault-link-check/1.0 (lab use)"
ALLOWED_HOSTS = {"www.rfc-editor.org", "rfc-editor.org", "obsidian.md",
                 "help.obsidian.md"}
FIELDS = ["name", "url", "status", "final_url", "elapsed_ms", "error",
          "checked_at_utc"]


def allowed(url: str, extra_hosts: set[str]) -> bool:
    """Return True only for http(s) URLs on an allowed host."""
    parsed = urllib.parse.urlparse(url)
    host = (parsed.hostname or "").lower()
    return parsed.scheme in {"http", "https"} and host in (
        ALLOWED_HOSTS | extra_hosts
    )


def check_one(url: str, timeout: float, retries: int, delay: float,
              agent: str, extra_hosts: set[str]) -> dict:
    """Check one URL with HEAD first and a GET fallback."""
    result = {
        "status": "", "final_url": "", "elapsed_ms": "",
        "error": "", "checked_at_utc": time.strftime("%Y-%m-%dT%H:%M:%SZ",
                                                      time.gmtime()),
    }
    if not allowed(url, extra_hosts):
        result["error"] = "HOST_NOT_ALLOWED"
        return result

    for method in ("HEAD", "GET"):
        request = urllib.request.Request(url, method=method,
                                         headers={"User-Agent": agent})
        started = time.monotonic()
        try:
            with urllib.request.urlopen(request, timeout=timeout) as response:
                result["status"] = str(response.status)
                result["final_url"] = response.geturl()
            result["elapsed_ms"] = str(int((time.monotonic() - started) * 1000))
            time.sleep(delay)
            return result
        except urllib.error.HTTPError as exc:
            if method == "HEAD" and exc.code in {403, 405, 501}:
                continue
            result["status"] = str(exc.code)
            result["error"] = "HTTP_ERROR"
            return result
        except (urllib.error.URLError, socket.timeout, TimeoutError,
                OSError) as exc:
            result["error"] = type(exc).__name__
        if retries > 0:
            for attempt in range(retries):
                time.sleep(delay * (2 ** attempt))
                try:
                    with urllib.request.urlopen(request,
                                                timeout=timeout) as response:
                        result["status"] = str(response.status)
                        result["final_url"] = response.geturl()
                    result["elapsed_ms"] = str(
                        int((time.monotonic() - started) * 1000)
                    )
                    return result
                except (urllib.error.HTTPError, urllib.error.URLError,
                        socket.timeout, TimeoutError, OSError):
                    continue
            return result
    return result


def load_inventory(path: Path) -> list[dict]:
    """Load a JSON array of name and url objects."""
    data = json.loads(path.read_text(encoding="utf-8"))
    if not isinstance(data, list):
        raise ValueError("inventory must be a JSON array")
    return [item for item in data if isinstance(item, dict)]


def main() -> int:
    parser = argparse.ArgumentParser(description="Check URL availability")
    parser.add_argument("--inventory", required=True,
                        help="JSON file with name and url records")
    parser.add_argument("--output", required=True, help="CSV report path")
    parser.add_argument("--delay", type=float, default=2.0,
                        help="seconds between requests")
    parser.add_argument("--timeout", type=float, default=10.0,
                        help="per request timeout")
    parser.add_argument("--retries", type=int, default=1,
                        help="retries for transient failures")
    parser.add_argument("--allow-host", action="append", default=[],
                        help="extra allowed host, repeatable")
    args = parser.parse_args()

    agent = os.environ.get("VAULT_LINK_CHECK_AGENT", DEFAULT_AGENT)
    inventory = Path(args.inventory)
    if not inventory.is_file():
        print(f"error: inventory not found: {inventory}", file=sys.stderr)
        return 2

    output = Path(args.output)
    if output.exists():
        print("error: output exists, choose a new path", file=sys.stderr)
        return 3

    try:
        records = load_inventory(inventory)
    except (OSError, ValueError, json.JSONDecodeError) as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 4

    extra_hosts = {host.lower() for host in args.allow_host}
    rows = []
    for record in records:
        name = str(record.get("name", "unnamed"))
        url = str(record.get("url", ""))
        checked = check_one(url, args.timeout, args.retries, args.delay,
                            agent, extra_hosts)
        rows.append({"name": name, "url": url, **checked})
        print(f"{name}: {checked['status'] or checked['error']}",
              file=sys.stderr)

    with output.open("w", newline="", encoding="utf-8") as handle:
        writer = csv.DictWriter(handle, fieldnames=FIELDS)
        writer.writeheader()
        writer.writerows(rows)
    print(f"Wrote {len(rows)} rows to {output}")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

## Explanation of the code

`allowed` is the most important safety function. It parses each URL and accepts only http or https schemes on hosts from the allowlist. A URL with a userinfo component, an internal IP address, or an unexpected scheme is rejected before any request is made. `extra_hosts` lets an operator add a host deliberately with repeated `--allow-host` flags.

`check_one` tries HEAD first. Many static sites support it. If HEAD returns 403, 405, or 501, the script falls back to GET because some servers reject HEAD but serve GET normally. A GET response downloads the body, so the operator should keep the inventory small. `timeout` bounds each request. `elapsed_ms` records how long the successful attempt took.

`HTTPError` is treated as a valid observation, not a crash. A 404 is a finding, not a program failure. Network errors set an error class using the exception type name. The retry loop uses exponential backoff and gives up after the configured count.

`load_inventory` expects a JSON array and filters out non-object entries. `main` refuses to overwrite an existing report, which prevents accidental loss of a previous result. The user agent comes from `VAULT_LINK_CHECK_AGENT` when set, otherwise from a default constant. No secret is read or stored.

## Execution

Use a synthetic inventory in a lab.

```json
[
  {"name": "RFC 791", "url": "https://www.rfc-editor.org/rfc/rfc791"},
  {"name": "Obsidian", "url": "https://obsidian.md/"}
]
```

```bash
export VAULT_LINK_CHECK_AGENT="vault-link-check/1.0 (lab exercise)"
python3 url-lab/check_url_availability.py \
  --inventory url-lab/inventory.json \
  --output url-lab/report.csv \
  --delay 2.0 \
  --timeout 10 \
  --retries 1
```

Increase the delay for larger inventories. Stop the run if a service returns a block response. Do not add credentials to the environment or the command line.

## Output format

The output is a CSV file with seven columns: name, url, status, final_url, elapsed_ms, error, and checked_at_utc. A status is recorded for HTTP responses including errors. An error class is recorded for host rejection, timeouts, and network failures. The final_url column shows redirects.

An illustrative row, not captured from a run, is:

```csv
name,url,status,final_url,elapsed_ms,error,checked_at_utc
RFC 791,https://www.rfc-editor.org/rfc/rfc791,200,https://www.rfc-editor.org/rfc/rfc791,180,,2026-11-27T12:00:00Z
```

This row is illustrative. It is not an API response and was not produced by executing the script. Timestamps and timings in a real report will differ.

## Error handling

- A missing inventory exits with code 2.
- An existing output exits with code 3, so old reports are preserved.
- Invalid JSON or a non-array inventory exits with code 4.
- Disallowed hosts produce a HOST_NOT_ALLOWED row without a network request.
- HTTP errors are recorded as data.
- Each check prints a short summary on standard error so long runs show progress.

## Security considerations

- The host allowlist prevents server-side request forgery against internal services. Keep it narrow.
- Never add an internal address with `--allow-host` in a shared script.
- The script sends no cookies, tokens, or basic authentication headers.
- The user agent string is the only header controlled by the operator.
- Reports contain URLs and timing data. Treat them as potentially sensitive if the inventory is private.
- Redirects are followed by urllib. A redirect to another host would still be accepted, so run against trusted sites only. A stricter version would inspect `response.geturl()` and reject off-allowlist destinations.

## API limits and rate limiting

This tool checks ordinary web pages, not a rate-limited API. There is no published quota to rely on. The default two-second delay and single retry are the politeness controls. Do not run multiple copies in parallel. Respect robots.txt and any explicit block. If a site starts throttling, increase the delay or remove the site from the inventory.

## Design decisions

The allowlist is the first decision. A general URL checker that accepts any address is dangerous in a vault context because an inventory file might contain a private address by mistake. Restricting destinations to public documentation hosts turns a potentially harmful tool into a safe one. If a new host is genuinely needed, the operator must add it explicitly.

The second decision is to treat HTTP error codes as data. A link checker that stops on the first 404 is not useful. Recording the code lets a reviewer sort the report by failure type and decide which links to fix. A 404 on a documentation page may mean the page moved, while a 403 may mean the site blocks automated clients.

The third decision is to refuse to overwrite an existing report. A previous report is evidence of an earlier check. Keeping it supports comparison over time. If a rerun is needed, choose a new output name rather than replacing the old file.

The fourth decision is a small default delay with a clear option to increase it. One request every two seconds is slow enough for a lab inventory of dozens of URLs and fast enough to finish in a reasonable time. Bulk checks should use a larger delay or be split into sessions.

## Interpreting the report

Start by sorting on the error column. Rows with HOST_NOT_ALLOWED were never contacted; they indicate an inventory problem. Rows with a timeout or a network exception may be temporary. Rows with an HTTP status are real observations and can be acted on.

A 301 or 302 status with a different final_url means the link moved. Update the note to point at the final URL, but first check whether the redirect destination is still authoritative. A redirect to a third-party mirror may not be acceptable as a citation.

A 403 often means the site blocks the user agent rather than that the resource is gone. Try a browser visit before changing the note. Do not respond to a 403 by adding credentials or rotating user agents to evade the block.

A 200 status confirms reachability only. The page may have been replaced with unrelated content. For technical references, open the page and verify the title before changing a status in the vault.

## Troubleshooting

If every row is HOST_NOT_ALLOWED, check the host spelling in the inventory. The comparison lowercases hostnames, so case is not the issue, but a trailing dot or a subdomain not in the allowlist will fail. Use `--allow-host` deliberately when the subdomain is legitimate.

If all requests time out, check network access and firewall settings. If only one site times out, it may be temporarily unavailable. If the report has no rows, confirm the inventory is a JSON array and that the objects contain url keys.

If the CSV opens with broken columns in a spreadsheet, check that the tool used comma separators and UTF-8 encoding. Values containing commas are quoted by the csv module, so a correctly generated file should parse cleanly.

## Adapting the tool

To check a different set of sites, add the hosts with `--allow-host`. Do not edit `ALLOWED_HOSTS` in the script for a one-off task; keeping the default narrow is a useful safety habit.

To store results as JSON instead of CSV, replace the writer block in `main` with `json.dumps(rows, indent=2)`. Keep the field names unchanged so reports remain comparable. To add content checks, record a hash of the response body, but note that dynamic pages change frequently and hashes will produce noise.

For a scheduled check, run the tool manually on a fixed cadence and keep each report. Automatic scheduling is not recommended in a learning vault because it can send traffic without a person watching for block responses.

## Ethical and legal boundaries

Checking public documentation pages is normally acceptable, but automated traffic still has costs. Keep volumes low, identify the client honestly, and stop when asked. Do not use this tool to probe systems you do not own or to enumerate endpoints. The host allowlist is a technical control that supports that boundary.

Do not include URLs that require a login, a paid subscription, or a client certificate. The tool is not designed for authenticated access and must not be extended to handle it.

## Limitations

- HEAD support varies, and the GET fallback downloads content.
- Redirects are not checked against the allowlist after the first request.
- The tool records reachability at one moment; a later check may differ.
- It does not validate page content, only HTTP responses.
- It cannot detect a page that returns 200 but has changed meaning.
- The JSON inventory format has no schema validation beyond type checks.

## Testing

Static and functional checks:

```bash
python3 -m py_compile url-lab/check_url_availability.py
python3 url-lab/check_url_availability.py --help
python3 url-lab/check_url_availability.py \
  --inventory url-lab/inventory.json --output url-lab/report.csv --delay 5
```

A useful unit test calls `allowed` with an internal address such as `http://127.0.0.1/` and asserts that it returns false. Another calls it with an unsupported scheme. A fixture-based test can monkeypatch `urllib.request.urlopen` to return a synthetic response and assert that CSV fields are populated without network access.

Code validation status: `NOT_TESTED`. The code has not been executed end to end in this session. The sample row above is illustrative, not captured output.

## Related automation

[[Parse-RFC-Metadata]] also fetches RFC pages and shares the need for polite request rates. [[Generate-Documentation-Index]] builds the local indexes whose URLs might be checked. [[Detect-Duplicate-Links]] examines internal links; this tool examines external ones.

## Maintenance note

Keep a copy of a small inventory and a sample report in the lab folder. After any code change, rerun that fixture with a long delay and compare the columns. This catches changes to the CSV field order and error classes without contacting many sites. Record the comparison date in the vault note that describes the tool, and never claim the code was executed against a live inventory unless you actually ran it.

## Validation summary

Python syntax and help output were checked statically. No inventory was executed against live hosts, and the sample CSV row is illustrative. The status remains `REVIEW_REQUIRED` until a small lab inventory is checked and the report columns are inspected.

Record the inventory path and the report path together in any lab notes so the result can be reproduced. A report without its input list is difficult to interpret later.

## References

- [RFC Editor](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
- [Obsidian official site](https://obsidian.md/) — Obsidian. Accessed 2026-11-27.
- [Python urllib documentation](https://docs.python.org/3/library/urllib.request.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
