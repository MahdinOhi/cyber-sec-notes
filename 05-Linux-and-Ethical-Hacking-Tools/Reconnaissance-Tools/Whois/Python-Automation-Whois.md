---
title: Python Automation for WHOIS and RDAP
aliases:
  - python-whois
  - RDAP with requests
  - WHOIS socket Python
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - automation
type: tool
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Python Automation for WHOIS and RDAP

> [!info]+ Key idea
>
> Python can query registration data three ways: the `python-whois` library for convenient WHOIS parsing, `requests` for structured RDAP calls against IANA bootstrap registries, and the standard-library `socket` module for a transparent raw port 43 client, each with different trade-offs in reliability and control.

## Why automate registration lookups

A single WHOIS or RDAP query is easy by hand. A hundred is not. Automation matters when you maintain an asset inventory, monitor renewal dates, or enrich a list of discovered domains with registrar and name-server data. It also makes results reproducible: a script records exactly what was queried and when.

This note covers three approaches. The `python-whois` package wraps the legacy protocol and returns a dictionary-like object. The `requests` library queries RDAP over HTTPS and parses JSON. The standard-library `socket` module implements the WHOIS transport directly, which is useful for learning how the protocol works. All examples use authorized domains and documentation addresses, and none attempt to reconstruct redacted personal data.

> [!warning]+ Scope and privacy
>
> Query only domains, addresses, and ASNs you own or are authorized to investigate. Respect registry rate limits and terms of service. Registration data may contain personal-style strings; keep results minimal, store them securely, and do not use them to profile individuals. A discovered email address in a record is not a verified account.

## Setting up the environment

Use a virtual environment so dependencies stay isolated:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install python-whois requests
```

Purpose: create an isolated Python environment and install the two third-party libraries. Prerequisites: Python 3.11 or newer. Expected output: successful installation messages. Common errors: network failure or an unsupported Python version. Verification: `python -c 'import whois, requests; print("ok")'` should print `ok`.

## Approach one: python-whois

The `python-whois` package, distributed on PyPI and developed from the `richardpenman/whois` project, provides a simple interface. It typically invokes the system `whois` command or performs the query itself and parses the text into a WhoisEntry object with attributes such as `domain_name`, `registrar`, `creation_date`, `expiration_date`, `updated_date`, `name_servers`, `status`, and `emails`.

```python
import whois

domain = "example.com"
record = whois.whois(domain)

print("Registrar:", record.registrar)
print("Created:", record.creation_date)
print("Expires:", record.expiration_date)
print("Name servers:", record.name_servers)
```

Purpose: query and print basic registration fields for an authorized domain. Prerequisites: `python-whois` installed and the system `whois` client available in typical setups. Expected output: values for the requested fields, or `None` where a registry omitted them. Common errors: a `None` result for a domain with sparse data, date fields returned as lists when multiple values exist, and rate-limit exceptions from a registry. Verification: compare with a direct `whois example.com` command.

A few practical cautions apply. Field values are inconsistent: a creation date may be a single datetime or a list, and a name server list may contain trailing dots or mixed case. Normalize before comparing. Some records are returned as a `dict` with a raw text field under a key such as `text`; inspect the object when a field is missing. The library is a convenience wrapper over an unstructured protocol, so it inherits WHOIS's fragility. It is not a replacement for RDAP when reliable parsing matters.

Batch lookups should include a delay to respect rate limits:

```python
import time
import whois

domains = ["example.com", "example.org", "example.net"]

for domain in domains:
    try:
        record = whois.whois(domain)
        print(domain, "->", record.registrar)
    except Exception as exc:
        print(domain, "failed:", type(exc).__name__)
    time.sleep(2)
```

Purpose: query several authorized domains politely with error handling. The loop wraps each call in a try/except so one failure does not stop the batch, and `time.sleep(2)` spaces requests. Expected output: one line per domain. Common errors: rate limiting if the delay is too short, or exceptions from malformed records. Security note: use only authorized domains and keep the results minimal.

## Approach two: RDAP with requests

RDAP gives structured JSON, which is far more reliable for automation. The workflow has two stages. First, fetch the IANA bootstrap registry for the resource type and find the authoritative base URL. Second, request the resource path and parse the JSON.

```python
import requests

IANA_DNS = "https://data.iana.org/rdap/dns.json"

def find_base_url(tld):
    registry = requests.get(IANA_DNS, timeout=15).json()
    for entries, urls in registry["services"]:
        if tld.lower() in [e.lower() for e in entries]:
            return urls[0]
    raise LookupError(f"No RDAP server found for {tld}")

base = find_base_url("com")
print("RDAP base URL:", base)
```

Purpose: discover the RDAP base URL for a top-level domain from the IANA bootstrap registry. Prerequisites: `requests` installed and internet access. The code fetches the JSON registry, iterates over the services array, and returns the first base URL whose entry list contains the requested TLD. Expected output: a URL. Common errors: a changed registry schema, a network timeout, or no matching TLD. Verification: open the bootstrap JSON and confirm the entry.

The bootstrap specification, originally RFC 7484 and now RFC 9224, recommends caching the registry and honoring HTTP cache headers rather than downloading it for every query. A production script should do that; the example is intentionally simple.

With the base URL, query a domain:

```python
import requests

def rdap_domain(base, name):
    url = base.rstrip("/") + "/domain/" + name
    response = requests.get(
        url,
        headers={"Accept": "application/rdap+json"},
        timeout=15,
    )
    response.raise_for_status()
    return response.json()

record = rdap_domain("https://rdap.example-registry.test/v1", "example.com")
print("Object class:", record.get("objectClassName"))
for event in record.get("events", []):
    print(event.get("eventAction"), event.get("eventDate"))
```

Purpose: query RDAP for a domain and print its events. The helper builds the URL from the base and the `/domain/<name>` path, sends an Accept header requesting RDAP JSON, raises on HTTP errors, and returns parsed JSON. Expected output: the object class and a list of actions with dates. Common errors: a 404 from a wrong base URL, a TLS error, or an unexpected schema. Verification: check that `rdapConformance` is present in the response. The base URL is a placeholder; obtain a real one from the bootstrap registry. RFC 9082 defines the query paths and RFC 9083 the response object classes.

The same helper pattern works for other resources by changing the path: `/ip/<address>`, `/autnum/<asn>`, `/nameserver/<name>`, and `/entity/<handle>`. Because RFC 9083 allows servers to omit optional members and add extensions, always use `.get()` with defaults and ignore unknown keys.

## Approach three: raw socket WHOIS

The standard-library `socket` module implements the transport directly. This is the clearest way to understand RFC 3912 and requires no third-party packages.

```python
import socket

def whois_raw(query, server="whois.iana.org", port=43):
    with socket.create_connection((server, port), timeout=10) as sock:
        sock.sendall(query.encode("ascii", errors="replace") + b"\r\n")
        chunks = []
        while True:
            data = sock.recv(4096)
            if not data:
                break
            chunks.append(data)
    return b"".join(chunks).decode("utf-8", errors="replace")

text = whois_raw("example.com")
print(text[:800])
```

Purpose: perform a WHOIS query over a raw TCP socket. The function opens a connection to port 43, sends the query terminated by CRLF as RFC 3912 requires, reads until the server closes the connection, and decodes the result. Expected output: the first part of the server's text reply. Common errors: a connection timeout, a server that expects a different query format, or garbled characters because the response encoding is unknown. Verification: compare with the system `whois` command.

This example queries `whois.iana.org`, which is a useful teaching endpoint because it often returns a short record with a referral. Handling referrals automatically requires parsing the response for a server name and repeating the query, which is exactly what the `whois` client does for you. For routine work, prefer `python-whois` or RDAP; use the raw version only to learn the protocol or when you need full control.

> [!note]+ Encoding ambiguity
>
> RFC 3912 states that WHOIS has no mechanism to indicate character encoding. The raw example decodes as UTF-8 with replacement, which is a pragmatic choice, not a guarantee. Some servers return other encodings, which is one of the reasons RDAP's defined JSON and UTF-8 are preferable.

## Choosing an approach

Use RDAP with `requests` when you need reliable, automatable fields and when the registry supports it. Use `python-whois` for quick convenience where legacy WHOIS is still the only source, accepting inconsistent fields. Use the raw socket only for learning or specialized control. In practice, a robust tool tries RDAP first and falls back to WHOIS, recording which source answered. Document the method in any report so results can be interpreted correctly.

## Normalization and data handling

Registration data needs cleanup before analysis. Lowercase domain and name-server names, strip trailing dots, and normalize dates to UTC. Where a field may be a list, handle both single values and lists. Compare values across sources cautiously, because RDAP and WHOIS may disagree when one is stale.

Store results as structured records with the queried resource, source, and timestamp. Avoid collecting contact details you do not need. If a record contains an email-style string, treat it as a published observation, not a verified account, and do not use it for messaging. Delete datasets when the engagement ends according to policy.

## Performance and rate limiting

Automated lookups are bounded by provider rate limits. Space requests with a delay, cache bootstrap registries, and avoid querying the same domain repeatedly in a short period. For large batches, use a modest concurrency with a queue and back off when a server returns errors. RDAP over HTTPS is usually faster and more predictable than WHOIS, but it still has limits. Never try to evade a provider's blocking.

## Troubleshooting automation

If `python-whois` returns `None` for many fields, assume sparse or redacted data rather than a code bug. If dates appear as lists, normalize them. If RDAP requests fail with 404, re-check the bootstrap URL instead of hard-coding one. If JSON parsing fails, print the raw response to see whether an HTML error page was returned. If socket queries hang, check firewall rules for outbound port 43. If a batch gets blocked, increase the delay. More context is in [[Limitations-Whois]] and [[Command-Line-Usage]].

## Summary

Python offers three practical routes to registration data. `python-whois` gives convenient but inconsistent parsed WHOIS fields, `requests` gives reliable structured RDAP responses when you discover endpoints through the IANA bootstrap registries, and the standard-library `socket` module demonstrates the raw port 43 protocol from RFC 3912. Normalize values, record sources, respect rate limits, and keep queries within authorized scope. Prefer RDAP for automation and legacy WHOIS for convenience, and never treat a published contact string as a verified account.

## Worked example: a three-source registration report

This example combines the three approaches into one script that queries an authorized domain through RDAP, falls back to `python-whois`, and records a raw socket query for comparison. Adapt field names to your versions.

```python
import json
import socket
from pathlib import Path

import requests
import whois

DOMAIN = "example.com"
result = {"domain": DOMAIN, "sources": {}}

try:
    bootstrap = requests.get(
        "https://data.iana.org/rdap/dns.json", timeout=15
    ).json()
    base = None
    for entries, urls in bootstrap["services"]:
        if DOMAIN.split(".")[-1] in [e.lower() for e in entries]:
            base = urls[0]
            break
    if base:
        response = requests.get(
            base.rstrip("/") + "/domain/" + DOMAIN,
            headers={"Accept": "application/rdap+json"},
            timeout=15,
        )
        response.raise_for_status()
        data = response.json()
        result["sources"]["rdap"] = {
            "events": data.get("events", []),
            "status": data.get("status", []),
        }
except requests.RequestException as exc:
    result["sources"]["rdap"] = {"error": type(exc).__name__}

try:
    legacy = whois.whois(DOMAIN)
    result["sources"]["python_whois"] = {
        "registrar": legacy.registrar,
        "created": str(legacy.creation_date),
    }
except Exception as exc:
    result["sources"]["python_whois"] = {"error": type(exc).__name__}

with socket.create_connection(("whois.iana.org", 43), timeout=10) as sock:
    sock.sendall(DOMAIN.encode("ascii") + b"\r\n")
    chunks = []
    while True:
        part = sock.recv(4096)
        if not part:
            break
        chunks.append(part)
result["sources"]["raw_socket_preview"] = b"".join(chunks).decode(
    "utf-8", errors="replace"
)[:400]

Path("registration-report.json").write_text(
    json.dumps(result, indent=2), encoding="utf-8"
)
```

Purpose: build a combined report from RDAP, python-whois, and a raw socket query. Prerequisites: `requests`, `python-whois`, and internet access. Expected output: a JSON file with a section per source. Common errors: a base URL that does not match the TLD, a rate-limit response, or a schema difference in the RDAP data. Verification: confirm each source section either has data or an error name; never treat a missing section as success. Security note: query only authorized domains, keep the report minimal, and do not treat any email string as a verified account.

The script demonstrates an important design pattern: try the most reliable structured source first, fall back to a convenient legacy source, and preserve a raw observation for debugging. It also records failures explicitly, so a later reader can see which sources actually answered. That is what turns a script into a defensible data-collection tool.

## Choosing a method for production

For a production inventory, prefer RDAP because its schema makes normalization and diffing reliable. Keep `python-whois` for cases where a registry has no RDAP service or where you need a quick human-readable summary. Use the raw socket approach only for teaching or when you need exact control over the bytes sent and received. Whatever you choose, cache bootstrap registries, space requests, and record the source with every finding.

## Common mistakes and misconceptions

A frequent mistake is assuming a field returned by `python-whois` has a consistent type. Dates may be single values or lists, and missing fields return `None`. Normalize before comparison.

Another misconception is that a raw socket query is more accurate because it is closer to the protocol. It returns the same unstructured text; it simply gives you more control and more failure modes.

A third mistake is collecting without rate limiting. A loop over hundreds of domains can exhaust a quota or get a client blocked. Add delays and back off on errors.

## Knowledge check

1. Which library provides convenient WHOIS parsing? Answer: python-whois.
2. Which library is used for RDAP HTTP requests here? Answer: requests.
3. What does the socket example teach? Answer: the raw port 43 request and response cycle from RFC 3912.
4. Why prefer RDAP for automation? Answer: structured, consistent fields.
5. What should a combined report record? Answer: the source for each fact and explicit failures.

## Closing perspective

The three approaches in this note form a useful progression. The raw socket shows you the protocol itself, `python-whois` shows how a library can make an awkward legacy format convenient, and RDAP with `requests` shows what a modern protocol looks like when the data is structured. Learning all three gives you both conceptual understanding and practical flexibility. In real work, prefer RDAP, record failures explicitly, and keep collection minimal and authorized.

## Quick reference: method selection

| Need | Method | Reason |
|---|---|---|
| Learn the protocol | Raw socket | Shows the exact request and response |
| Quick field extraction | python-whois | Convenient dictionary-like access |
| Reliable automation | RDAP with requests | Structured fields and predictable paths |
| Endpoint discovery | IANA bootstrap files with requests | Avoids hard-coded URLs |
| Source comparison | Combine all three | Reveals disagreements and gaps |

Choosing the right method for the task avoids wasted effort. The raw socket is educational but fragile; the library is convenient but inconsistent across registries; RDAP is structured but depends on deployment. A mature script uses RDAP first, records failures explicitly, and keeps a raw response for debugging. Whatever you build, space requests, validate schemas, and query only authorized resources.

## References

- [python-whois on PyPI](https://pypi.org/project/python-whois/) — python-whois maintainers, current. Accessed 2026-11-25.
- [richardpenman/whois Source Repository](https://github.com/richardpenman/whois) — python-whois contributors, current. Accessed 2026-11-25.
- [Requests Documentation](https://requests.readthedocs.io/) — Requests contributors, current. Accessed 2026-11-25.
- [Python socket Module Documentation](https://docs.python.org/3/library/socket.html) — Python Software Foundation, current. Accessed 2026-11-25.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — L. Daigle, IETF, September 2004. Accessed 2026-11-25.
- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
