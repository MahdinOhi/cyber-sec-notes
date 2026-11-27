---
title: ASN Identification Lab
aliases:
  - ASN Lab
tags:
  - osint
  - ip-network
  - lab
  - bgp
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ASN Identification Lab

> [!info]+ Key idea
>
> This lab identifies the Autonomous System Number (ASN) that serves an authorized public IP address. The analyst combines registry data and routing data, records each source, and states confidence instead of guessing.

## Objective

Identify the ASN associated with one authorized public IP address and the prefix that contains it. Use at least two independent public sources. Record the source URLs, query times, and raw responses. Explain the difference between the registered holder of the prefix and the ASN that originates it. Produce a short evidence record with a confidence level.

The lab has four learning goals. First, practice the lookup workflow from [[ASN-Lookup]]. Second, apply the distinction between allocation and routing from [[IP-Ownership]]. Third, record evidence in a form that another analyst can check. Fourth, recognize when two sources disagree and lower confidence accordingly.

## Difficulty

Beginner to intermediate. The learner needs basic command-line skills and the ability to read JSON (JavaScript Object Notation). No prior BGP (Border Gateway Protocol) experience is required. The conceptual background is in [[BGP-Fundamentals]] and [[Autonomous-System-Numbers]].

## Prerequisites

- Basic networking concepts: IP address, prefix, DNS (Domain Name System).
- Basic Python 3 syntax and the ability to run a script.
- A browser and a command-line terminal.
- An understanding of the ethical boundaries in `01-OSINT-Fundamentals/Legal-and-Ethical-Boundaries.md`.
- Reading of [[Public-and-Private-IPs]] so the target is a public address.

## Required Tools

- A modern browser with a dedicated research profile.
- `curl` for direct API requests.
- Python 3.11 or later with the `requests` package.
- A standard text editor for the evidence record.
- Public services: a Regional Internet Registry (RIR) RDAP (Registration Data Access Protocol) endpoint and a routing data service such as RIPEstat.
- Optional: the `whois` command if it is installed locally.

No paid account is required. The documentation ranges in RFC 5737 are safe for practising command syntax but will not return live registration data. For the substantive exercise, use a public address that belongs to an organization you own or that the organization publishes for public use, such as the address of a public website. Do not use an address associated with a private individual.

## Environment Setup

1. Create a working folder named `asn-lab` in a location you control.
2. Create a subfolder named `raw` for saved responses.
3. Create a file named `evidence.md` with columns for source, URL, query time, observation, and confidence.
4. Create a Python virtual environment and install the dependency:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install requests
```

On Windows PowerShell, activation uses a different command:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install requests
```

5. Open a dedicated browser profile for research. Keep it separate from personal accounts and sessions.
6. Confirm that the target address is public. A private address such as `192.168.1.10` is not routable on the public Internet and is not a valid target for this lab.

## Scope and Authorization

Use only one of these targets.

- A public IP address that you own or operate.
- A public IP address published by an organization for its public service, such as the address of a public website.
- A documentation address from RFC 5737 for syntax practice only.

> [!warning]+ Scope boundary
>
> Do not target private individuals. Do not collect personal information. Do not probe, scan, or send traffic to the target. This lab uses read-only public lookups. Do not attempt to modify any record or to submit reports to any service.

Record the target address and the reason it is in scope before beginning. If the reason cannot be stated in one sentence, choose a different target.

## Procedure

1. Define the research question. Write: "Which ASN is associated with this address, and which prefix contains it?"
2. Check the registry region. Use the IANA (Internet Assigned Numbers Authority) address space registry to find which RIR manages the address.
3. Query the RIR RDAP endpoint for the address. Save the raw response to `raw/rdap-ip.json`.
4. From the response, record `handle`, `name`, `startAddress`, `endAddress`, `country`, and the most recent `events` value.
5. Query the RIR RDAP endpoint for the prefix's origin ASN if the response provides one. Save it to `raw/rdap-asn.json`.
6. Query a routing data service for the most specific prefix that contains the address. Save the response to `raw/routes.json`.
7. Record the origin ASN from the routing data. Compare it with the ASN from the registry response.
8. Look for a more-specific prefix. A longer prefix such as `/24` inside a `/16` may be announced by a different operator.
9. Check whether a Route Origin Authorization (ROA) exists. RPKI (Resource Public Key Infrastructure) validation services publish this information. Record the result as valid, invalid, or unknown.
10. Write the evidence record. State whether the sources agree.
11. Assign a confidence level using the rule in [[Confidence-Levels]].
12. Write a two-sentence finding that describes the ASN and its limits.

## Commands and Code

### Query the registry

The objective is to retrieve the registration object for the address. `curl` sends an HTTP request and prints the response.

```bash
# Replace the address with your authorized target.
# The address below is a documentation example.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.db.ripe.net/ip/192.0.2.10" > raw/rdap-ip.json

python3 -m json.tool raw/rdap-ip.json
```

The `-sS` flags hide progress but show errors. The `Accept` header requests RDAP JSON. The output is redirected to a file so the evidence is preserved. `json.tool` formats it for reading. If the response is a 404, the address is not in the RIPE region. Try the other RIRs listed in [[RIPE-NCC]], [[ARIN]], and [[APNIC]].

### Extract the prefix and ASN with Python

The objective is to read key fields from the saved response and from a routing API. Install `requests` first.

```python
import json
import requests

with open("raw/rdap-ip.json", encoding="utf-8") as handle:
    record = json.load(handle)

print("registry handle:", record.get("handle"))
print("range:", record.get("startAddress"), "-", record.get("endAddress"))
print("country:", record.get("country"))

# Routing data for the most specific prefix containing the address.
asn = "AS64496"  # Replace with an authorized ASN from the registry step.
url = "https://stat.ripe.net/data/announced-prefixes/data.json"
response = requests.get(url, params={"resource": asn}, timeout=15)
response.raise_for_status()
prefixes = response.json().get("data", {}).get("prefixes", [])
for entry in prefixes[:10]:
    print("prefix:", entry.get("prefix"))
```

`json.load` reads the saved evidence. `requests.get` queries the routing API. `raise_for_status` stops on an HTTP error. The loop prints the first ten prefixes. A documentation ASN will return an empty list. That is a valid result for the syntax test.

### Record the evidence

Use a plain-text table in `evidence.md` with these columns:

| Source | URL | Query time | Observation | Layer |
|---|---|---|---|---|
| RIR RDAP | `<recorded URL>` | `<timestamp>` | `<literal fields>` | Observed fact |
| Routing API | `<recorded URL>` | `<timestamp>` | `<origin ASN>` | Source claim |
| RPKI view | `<recorded URL>` | `<timestamp>` | `<valid, invalid, or unknown>` | Observed fact |

Fill the placeholders with real values from your own queries. Do not copy values from this lab. Code validation status: NOT_TESTED.

## Expected Output

A successful run produces three outputs. First, a saved RDAP JSON file that contains a network range and an organization. Second, a list of prefixes with timelines from the routing service. Third, an evidence table with at least two sources and a confidence level.

The exact values depend on the target. Do not expect the documentation address in the syntax example to return a registration. Use a template rather than invented values:

```text
Finding: The address [target] is contained in prefix [prefix] registered to
[holder] in [country]. Routing data from [collector] shows origin ASN [asn].
The two sources [agree or disagree]. Confidence: [level].
```

This is a template, not captured output. Fill it only with values observed in your own queries.

## Interpretation

Start with the registry result. It tells you who holds the address range. That is an allocation fact. It does not tell you who uses a specific address at this moment.

Next read the routing result. The origin ASN identifies the network that announces the prefix. If the registry holder and the origin ASN belong to the same organization, the sources agree at the network level. If they differ, consider three benign explanations. The prefix may be announced by a provider on behalf of the holder. The address may be in a sub-allocation. The data may be stale. Do not assume an attack.

More-specific prefixes change the picture. A `/24` announced inside a `/16` may be operated by a customer of the prefix holder. Always prefer the most specific prefix that contains the target. Record both prefixes in the evidence table.

RPKI validation adds a third view. A valid ROA means the origin ASN is authorized by a signed object. It does not prove physical location. An unknown result means no ROA was found. An invalid result means the origin is not authorized. Investigate an invalid result carefully and look for a misconfiguration before considering a more serious explanation.

Finally, assign confidence. Two independent sources that agree support medium confidence. A third source, such as a ROA or a second routing collector, can raise it. One source or unresolved disagreement keeps it low. Write the level and the reason.

A useful habit is to compare the target with its neighbours. Query an address a few values away in the same prefix. If both addresses resolve to the same ASN, the finding describes the network rather than a single host. If the neighbour resolves elsewhere, the target may be in a sub-allocation or a special routing case. This comparison uses context and does not require any private information. Record it as a supporting observation, not as a separate finding.

Write the final finding in plain language. A good sentence names the prefix, the holder, the origin ASN, and the date. A weak sentence claims to know who operates a host or where a user is located. The difference is the boundary between what public sources show and what they cannot show. Practice staying on the strong side of that boundary.

## Limitations

Registry data shows allocation, not current use. Records can be stale after transfers. Privacy rules reduce contact details, so a role contact is normal.

Routing data is a view from collectors. One collector may miss a path that another sees. An announcement can change in minutes. A snapshot taken today may not describe tomorrow.

RPKI coverage is incomplete. Many prefixes have no ROA. An unknown result is not a negative finding.

Geolocation is not part of this lab. A registry country is the holder's address, not the host location. See [[Geolocation-Limitations]] and [[IP-Geolocation]].

The lab uses public read-only sources. It cannot reveal the customer behind a shared prefix or the person using an address.

## Cleanup

1. Close the browser tabs used for the lookups.
2. Delete the working folder if the exercise is complete, or archive it if the evidence record is needed for study.
3. If an API key was created, revoke it or store it outside the project folder. Never leave a key in a script.
4. Remove the virtual environment if it is no longer needed.
5. Delete any screenshots that contain personal data or API keys.

## Review Questions

1. Why is the registry result not enough to identify the current operator of an address?
2. What does an origin ASN tell you that a registry record does not?
3. Why should you prefer the most specific prefix that contains the target?
4. What are three benign explanations for a disagreement between registry and routing data?
5. What does an unknown RPKI result mean?
6. How does the independence of sources affect the confidence level?
7. Why must the target be a public address that belongs to an organization or to you?

## References

- [RIPEstat API documentation](https://stat.ripe.net/docs/) — RIPE NCC. Accessed 2026-11-27.
- [RIPE Database documentation](https://docs.ripe.net/User-Manuals/ripe-database/) — RIPE NCC. Accessed 2026-11-27.
- [ARIN RDAP service documentation](https://www.arin.net/resources/registry/rdap/) — ARIN. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 4271 — Border Gateway Protocol 4](https://www.rfc-editor.org/rfc/rfc4271) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
