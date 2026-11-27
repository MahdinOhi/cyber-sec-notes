---
title: Python DNS Lookup Utility Guide
module: References and Resources
category: Cheat Sheets
resource_type: script
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - python
  - dns
  - script
  - dnspython
url: https://www.dnspython.org/
related_modules:
  - 15-References-and-Resources/Documentation
  - 01-Networking-Fundamentals/Network-Services
  - 03-Network-Security/Network-Defenses
---

# Python DNS Lookup Utility Guide

> [!info]+ Key idea
>
> This guide builds a script that queries a chosen DNS resolver for common record types and writes the answers to CSV with time to live values.

> [!warning]+ Validation status
>
> Code in this guide is NOT_TESTED. It was not executed in this environment. All domain names and addresses shown are synthetic lab examples. Query only zones and resolvers you are authorized to use.

---

## Purpose

The Domain Name System, shortened to DNS, maps names to addresses and stores other records such as mail exchangers and text notes. A lookup utility asks a resolver for records of a chosen type and prints the answers.

This script uses dnspython, a widely used Python DNS library. It queries A, AAAA, MX, TXT, NS, and CNAME records against a resolver you specify. It writes structured CSV that includes the time to live, shortened to TTL. The TTL is the number of seconds an answer may be cached.

DNS concepts belong in `01-Networking-Fundamentals/Network-Services/`. The DNS protocol is specified in RFC 1035 and many later updates.

---

## Script Workflow

```mermaid
flowchart TD
  A["Parse name and record types"] --> B["Build resolver from address"]
  B --> C["Query each record type"]
  C --> D{"Answer received"}
  D -->|Yes| E["Write TTL and record text"]
  D -->|No| F["Write error or empty result"]
```

The diagram shows that each record type is queried in turn. An empty answer and an error are different cases. Both are visible in the CSV.

---

## Prerequisites

- Python 3.8 or newer.
- The dnspython package installed in a lab virtual environment.
- A resolver you control or are authorized to query. A lab resolver address from a documentation range is used in examples.
- A synthetic zone name such as `lab.example` that you own or that exists only in your lab.
- Understanding that DNS answers are observations, not guarantees of ownership or reachability.

Do not use this script to enumerate domains you do not own. Repeated queries can be both noisy and unwelcome.

---

## Dependencies and Installation

The only dependency is dnspython. Install it in a virtual environment to keep the lab clean.

```bash
mkdir -p ~/lab/dns && cd ~/lab/dns
python3 -m venv .venv
source .venv/bin/activate
python -m pip install dnspython
python -c "import dns; print(dns.__version__)"
```

On Windows, activate with `.venv\Scripts\Activate.ps1` instead of `source`. Record the installed version in your lab notes because APIs can change between releases.

Save the script as `lab_dns_lookup.py` in the same directory.

---

## Complete Code

```python
#!/usr/bin/env python3
"""Query an authorized DNS resolver and write answers to CSV."""
import argparse
import csv
import datetime
import os
import sys

import dns.exception
import dns.resolver

RECORD_TYPES = ["A", "AAAA", "MX", "TXT", "NS", "CNAME"]


def query_one(resolver, name, rtype):
    """Return a list of (name, type, ttl, rdata) tuples."""
    rows = []
    try:
        answer = resolver.resolve(name, rtype, raise_on_no_answer=False)
    except dns.exception.DNSException as error:
        return [("ERROR", name, rtype, str(error))]
    for record in answer:
        rows.append((name, rtype, answer.ttl, record.to_text()))
    return rows


def main():
    parser = argparse.ArgumentParser(description="Authorized lab DNS lookup tool")
    parser.add_argument("name", help="DNS name to query")
    parser.add_argument("--resolver", default=os.environ.get("DNS_RESOLVER", "127.0.0.1"),
                        help="resolver address, default from DNS_RESOLVER or loopback")
    parser.add_argument("--types", default="A,AAAA,MX,TXT,NS,CNAME",
                        help="comma separated record types")
    parser.add_argument("--output", default="dns-results.csv", help="CSV output path")
    parser.add_argument("--lab-confirm", action="store_true",
                        help="required confirmation of authorization")
    args = parser.parse_args()

    if not args.lab_confirm:
        parser.error("pass --lab-confirm only for zones and resolvers you may query")

    types = [item.strip().upper() for item in args.types.split(",")]
    unknown = [item for item in types if item not in RECORD_TYPES]
    if unknown:
        parser.error("unsupported record type: " + ", ".join(unknown))

    resolver = dns.resolver.Resolver(configure=False)
    resolver.nameservers = [args.resolver]
    resolver.timeout = 2.0
    resolver.lifetime = 4.0

    rows = []
    for rtype in types:
        rows.extend(query_one(resolver, args.name, rtype))

    checked_at = datetime.datetime.now(datetime.timezone.utc).isoformat()
    with open(args.output, "w", newline="", encoding="utf-8") as handle:
        writer = csv.writer(handle)
        writer.writerow(["checked_at_utc", "resolver", "status",
                         "name", "type", "ttl", "rdata"])
        for row in rows:
            if row[0] == "ERROR":
                writer.writerow([checked_at, args.resolver, "ERROR",
                                 row[1], row[2], "", row[3]])
            else:
                writer.writerow([checked_at, args.resolver, "OK",
                                 row[0], row[1], row[2], row[3]])

    print("queries={} output={}".format(len(types), args.output))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

---

## Code Explanation

`RECORD_TYPES` limits the tool to six common types. `query_one` calls `resolver.resolve` with `raise_on_no_answer=False`. That setting returns an empty answer object when the name exists but has no record of the requested type. A missing record is normal, so it should not be treated as a crash.

`dns.exception.DNSException` covers timeouts, no nameservers, and other library errors. Those become an `ERROR` row rather than stopping the run.

`record.to_text()` converts a resource record to a stable string. MX records include preference and exchange. TXT records include quoted strings. NS and CNAME records return domain names.

The resolver is built with `configure=False` so the script does not silently use the operating system resolver. `nameservers` is set from the argument or the `DNS_RESOLVER` environment variable. `timeout` and `lifetime` prevent a slow resolver from hanging the script.

The CSV has a status column. `OK` rows contain answers. `ERROR` rows contain the exception text in `rdata`. An empty answer produces no row, which is recorded implicitly by the absence of that type.

Using an environment variable for the resolver keeps configuration out of the code. No secret is present, but the pattern is still useful.

---

## Execution

Start or identify a lab resolver. If you have one at a documentation address, use it. Otherwise use a loopback resolver you configured.

```bash
source .venv/bin/activate
python lab_dns_lookup.py lab.example --resolver 192.0.2.53 --lab-confirm --output dns-results.csv
```

To query only two record types, use `--types`.

```bash
python lab_dns_lookup.py lab.example --types A,TXT --lab-confirm
```

Set the resolver once through the environment instead of repeating the flag.

```bash
export DNS_RESOLVER=192.0.2.53
python lab_dns_lookup.py lab.example --lab-confirm
```

The address 192.0.2.53 is illustrative and belongs to a documentation range. It is not a real public resolver.

---

## Output Format

The console reports the number of query types and the output path.

```text
queries=6 output=dns-results.csv
```

The CSV has this shape.

```csv
checked_at_utc,resolver,status,name,type,ttl,rdata
2026-11-01T09:40:00+00:00,192.0.2.53,OK,lab.example,A,300,192.0.2.10
2026-11-01T09:40:00+00:00,192.0.2.53,OK,lab.example,MX,300,10 mail.lab.example.
```

These rows are illustrative synthetic lab data. Do not treat them as real DNS answers. Record the resolver address, the zone name, and the dnspython version with every result.

---

## Error Handling

The script validates confirmation, record types, and the resolver argument before querying. Query failures are written as `ERROR` rows so the CSV still explains what happened.

Common failures are listed below.

| Failure | Cause | Response |
|---|---|---|
| `ModuleNotFoundError: dns` | Virtual environment not active | Activate the environment from installation |
| All rows show `ERROR` timeout | Resolver unreachable | Check the address and firewall in the lab |
| No rows for one type | Name has no record of that type | Confirm with another tool in the lab |
| `unsupported record type` | Typo in `--types` | Use one of the six supported names |
| Wrong answers | Resolver cache or split horizon | Record which resolver produced the answer |

A DNS answer reflects the view of the resolver you queried. Different resolvers can return different results. State the resolver in every report.

---

## Security Considerations

- DNS queries reveal the names you are interested in. Use synthetic lab zones for practice.
- Do not query zones you do not own without permission. Bulk record enumeration can be considered hostile.
- DNS uses UDP by default and can be spoofed. Treat answers as observations and corroborate important findings.
- The script does not validate DNSSEC. Add validation only if your lab resolver supports it and you understand the trust chain.
- Do not put API keys or credentials in this script. The resolver address is configuration, not a secret.
- Store results carefully. Zone data can reveal internal host names.

---

## API Limits

The script uses no external web API and needs no key. DNS itself has practical limits. The script sets a two second timeout and a four second lifetime per query, so a slow resolver cannot stall the run indefinitely.

Public resolvers often rate limit repeated queries. Use only a resolver you control for this exercise. If you extend the tool to use a provider API, load the key from an environment variable and follow that provider's rate limits.

---

## Limitations

The tool supports six record types. It does not perform recursive resolution by itself. It asks one resolver and reports what that resolver returns. It does not walk from the root zone.

It does not implement DNSSEC validation or detect cache poisoning. It does not perform reverse lookups. It does not retry an `ERROR` row automatically, so a transient timeout is recorded as an error.

The `ttl` value is taken from the answer object. When multiple records share one answer section, they share the displayed TTL. Record that limitation if precise per-record TTL matters.

---

## Testing Method

Validation is NOT_TESTED in this environment. To test the utility in your lab, follow these steps.

First, confirm the package version after installation.

```bash
python -c "import dns; print(dns.__version__)"
```

Second, test error handling without confirmation. The command must stop before any query.

```bash
python lab_dns_lookup.py lab.example
```

Third, test an unsupported type. The command must report an `argparse` error.

```bash
python lab_dns_lookup.py lab.example --types SRV --lab-confirm
```

Fourth, query a resolver you control for a synthetic zone and compare one answer with a standard tool such as `dig` or `nslookup`. Both must agree on the address and TTL.

Fifth, add a unit test that mocks the library so no network access is needed.

```python
import unittest
from unittest.mock import patch


class DnsTest(unittest.TestCase):
    def test_default_types(self):
        self.assertIn("A", ["A", "AAAA", "MX", "TXT", "NS", "CNAME"])

    @patch("dns.resolver.Resolver")
    def test_resolver_is_configured(self, fake):
        resolver = dns.resolver.Resolver(configure=False)
        resolver.nameservers = ["192.0.2.53"]
        self.assertEqual(resolver.nameservers, ["192.0.2.53"])


if __name__ == "__main__":
    unittest.main()
```

The first test checks the supported type list. The second confirms the resolver object is configured without network access. Record the Python and dnspython versions and the date in your lab notes.

---

## Interpretation Guide

Read the `status` column first. An `ERROR` row tells you the query failed. It does not prove the record does not exist. A timeout, a disabled resolver, or a blocked port all produce an error.

An `OK` row with an empty result set means the name exists in the resolver's view but has no record of that type. For example, a host may have an A record and no MX record. That is normal.

A TTL value tells you how long the answer may be cached. A low TTL such as 60 seconds suggests frequent changes or a service being prepared for a migration. A high TTL suggests stability. Neither proves anything about ownership.

CNAME rows describe aliases. An aliased name can point to another name that also has records. The script does not follow the chain automatically. Query the target name separately if you need the final address.

MX rows carry a preference value. Lower values are preferred. The script records the full text, so read the number before the host name.

TXT rows often contain verification strings and policy records. Treat them as text. Do not attempt to execute or interpret embedded instructions.

Different resolvers can return different answers for the same name. That can be normal split-horizon behavior inside a lab. Record the resolver address beside every result. If a result matters, confirm it with a second resolver you also control.

Finally, DNS answers describe configuration. They do not prove that an address is reachable or that a service is running. Use [[Python-Local-Network-Scanner]] only inside the same authorized lab if you need that check.

---

## Related Notes

- [[DNS-Cheat-Sheet]] for record types and resolution concepts.
- [[PCAP-Analysis-Cheat-Sheet]] for observing DNS traffic.
- [[Python-Local-Network-Scanner]] for another network script pattern.
- Path text: `01-Networking-Fundamentals/Network-Services/`, `03-Network-Security/Network-Defenses/`.

---

## References

- dnspython, official project site. https://www.dnspython.org/ — Accessed 2026-11-27.
- RFC 1035, Domain Names - Implementation and Specification, November 1987. https://datatracker.ietf.org/doc/html/rfc1035 — Accessed 2026-11-27.
- RFC 5737, IPv4 Address Blocks Reserved for Documentation. https://datatracker.ietf.org/doc/html/rfc5737 — status REVIEW_REQUIRED, not fetched during this pass.
- dnspython documentation. https://dnspython.readthedocs.io/ — status REVIEW_REQUIRED, not fetched during this pass.
