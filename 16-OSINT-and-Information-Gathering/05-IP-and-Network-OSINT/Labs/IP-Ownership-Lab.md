---
title: IP Ownership Lab
aliases:
  - Ownership Lab
tags:
  - osint
  - ip-network
  - lab
  - registries
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IP Ownership Lab

> [!info]+ Key idea
>
> This lab determines who holds the registration for an authorized public IP address. The analyst queries the correct Regional Internet Registry, follows the most specific record, and separates the allocation fact from assumptions about current use.

## Objective

Determine the registered holder of one authorized public IP address. Identify the most specific prefix that contains the address. Distinguish the registered holder from the possible operator of a sub-allocation. Record each source with a URL and a timestamp. State a confidence level and list at least two alternative explanations.

The lab reinforces the concepts in [[IP-Ownership]] and [[Network-Ownership]]. It also applies the registry-specific guidance in [[RIPE-NCC]], [[ARIN]], and [[APNIC]]. The main skill is choosing the right registry and reading the record literally.

## Difficulty

Beginner. The learner needs basic command-line skills and the ability to read JSON (JavaScript Object Notation). No prior registry experience is required.

## Prerequisites

- Understanding of public and private addresses from [[Public-and-Private-IPs]].
- Basic prefix notation, such as `198.51.100.0/24`.
- Basic Python 3 syntax.
- Reading of `01-OSINT-Fundamentals/Source-Reliability.md` for the idea of a primary source.
- A dedicated research browser profile.

## Required Tools

- A modern browser.
- `curl` for direct API requests.
- Python 3.11 or later with the `requests` package.
- A text editor for the evidence record.
- Public RDAP (Registration Data Access Protocol) endpoints for the five Regional Internet Registries (RIRs).
- The IANA (Internet Assigned Numbers Authority) address space registry.

No paid account is needed. Use only a public address that you own or that an organization publishes for its public service. Documentation addresses from RFC 5737 are suitable for practising syntax but will not return a live record.

## Environment Setup

1. Create a working folder named `ownership-lab` with a `raw` subfolder.
2. Create an evidence file with columns for source, URL, query time, literal observation, and layer.
3. Prepare a Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install requests
```

Windows PowerShell uses `.\.venv\Scripts\Activate.ps1`.

4. Open the IANA address space registry in the research browser profile.
5. Choose one authorized target address and write a one-sentence reason it is in scope.
6. Confirm the address is public. A private address such as `10.0.0.5` is not a valid target.

## Scope and Authorization

> [!warning]+ Scope boundary
>
> Use a public address that you own or that belongs to an organization publishing it for public use. Do not target private individuals. Do not collect personal contact details into a profile. Do not probe, scan, or send traffic to the address. All lookups in this lab are read-only.

The registry may return organizational contact roles. Read them as roles, not as people to investigate. If a record names an individual in a personal capacity, do not record that name in the evidence file. Report the organization instead.

## Procedure

1. Write the research question: "Who holds the registration for this address, and which prefix contains it?"
2. Use the IANA registry to identify the RIR that manages the address. Document the top-level block and the registry name.
3. Query that RIR's RDAP endpoint for the address. Save the raw response to `raw/rdap-ip.json`.
4. Read `handle`, `name`, `startAddress`, `endAddress`, `country`, `ipVersion`, and `events`. Confirm that the target falls inside the returned range.
5. Check for a more specific object. Look for a nested record or a referral to another registry. Follow the referral if one exists.
6. If the holder is a hosting provider or a cloud service, note that the registered holder may not operate the specific host. This is an alternative explanation, not a conclusion.
7. Query the RDAP endpoint for the organization handle if the response provides one. Record the organization name and country.
8. Compare with a routing data source. Record the origin Autonomous System Number (ASN) if one is available. This is a separate observation.
9. Check the `events` array for the most recent change date. Note whether the record appears current.
10. Write the evidence record. Place the registry facts in the observed-fact layer and the routing result in the source-claim layer.
11. List two alternative explanations for the holder not being the current operator. Common examples are sub-allocation, transfer, and managed service.
12. Assign a confidence level. Write a finding of two or three sentences.

The workflow has a simple structure, shown in the diagram below.

```mermaid
flowchart TD
  A["Choose an authorized address"] --> B["Identify the RIR with IANA"]
  B --> C["Query RIR RDAP"]
  C --> D["Read the most specific object"]
  D --> E{"Referral to another registry"}
  E -->|Yes| F["Follow the referral"]
  E -->|No| G["Record holder and range"]
  F --> G
  G --> H["Compare with routing data"]
  H --> I["Write finding with confidence"]
```

The diagram shows that the registry lookup is not the end. Comparison with routing data and a written confidence level complete the work.

## Commands and Code

### Identify the registry and query RDAP

The objective is to fetch the registration record from the correct RIR. `curl` is a command-line transfer tool.

```bash
# Syntax example using a documentation address.
# Replace it with your authorized target and the matching RIR endpoint.
curl -sS -H "Accept: application/rdap+json" \
  "https://rdap.arin.net/registry/ip/192.0.2.10" > raw/rdap-ip.json

python3 -m json.tool raw/rdap-ip.json
```

The `Accept` header requests RDAP JSON. The redirect preserves the response. `json.tool` formats it. A 404 response means the address is not in that RIR's region. Use the IANA registry to try the correct one.

### Extract the key fields with Python

```python
import json
from datetime import datetime

with open("raw/rdap-ip.json", encoding="utf-8") as handle:
    record = json.load(handle)

print("handle:", record.get("handle"))
print("name:", record.get("name"))
print("range:", record.get("startAddress"), "-", record.get("endAddress"))
print("version:", record.get("ipVersion"))
print("country:", record.get("country"))

for event in record.get("events", []):
    print("event:", event.get("eventAction"), event.get("eventDate"))
```

`json.load` reads the saved file. The prints extract the fields needed for the evidence table. The event loop shows registration and change history. A recent change date suggests the record is current. An old date calls for caution.

### Save an evidence row in JSON

```python
import json
from datetime import datetime, timezone

row = {
    "source": "RIR RDAP",
    "url": "<the exact URL you queried>",
    "query_time": datetime.now(timezone.utc).isoformat(),
    "observation": "<literal fields you observed>",
    "layer": "Observed fact",
    "confidence": "<your level and reason>",
}
with open("evidence.json", "a", encoding="utf-8") as handle:
    handle.write(json.dumps(row) + "\n")
```

Append one row per source. Replace placeholders with your own values. Never paste invented values into an evidence file. Code validation status: NOT_TESTED. Output shown here is illustrative syntax, not captured data.

## Expected Output

A successful lab produces a saved RDAP response, an evidence file with at least two rows, and a short finding. The finding should name the holder, the prefix range, and the retrieval date. It should also state the confidence level and the main limitation.

Use this template rather than copied values:

```text
The address [target] falls inside the prefix [range] registered to
[holder] in [country]. The most recent registry event was [date].
Routing data from [source] shows origin ASN [asn]. The sources
[agree or disagree]. Confidence: [level], because [reason].
```

## Interpretation

Read the record literally. If the registry says the holder is an organization in a country, report that as the registry's statement. Do not convert it into a claim about where a host is located. The registered address belongs to the holder, not to the machine.

Look for specificity. A top-level block may be assigned to a large provider. A nested object may name a smaller operator. The most specific object that contains the target is usually the most informative. If a referral points to a National Internet Registry (NIR), follow it. A referral is not an empty result.

Consider the possibility of shared infrastructure. A cloud provider holds large prefixes and assigns addresses to many customers. The registry cannot show the customer. A hosting classification or a generic organization name is a signal to lower confidence in any claim about a specific operator.

Compare the registry holder with the routing origin. Agreement supports a network-level association. Disagreement is common and often benign. A provider may announce a prefix for the holder. A managed service may separate the two. Record the difference and explain it.

Assign confidence using independence. The registry is one primary source. Routing data is a second source with a different data origin. RPKI (Resource Public Key Infrastructure) validation can be a third. Two independent sources that agree support medium confidence. A third can raise it. One source or unresolved disagreement keeps it low.

The organization handle deserves a closer look. An RDAP response often links to an entity object that carries the organization's registered name and country. Query that entity with the `/entity/` path and record the result. This adds a second registry view of the same holder. It does not add an independent source, because both objects come from the same registry. Record it as supporting detail and do not count it as corroboration.

Transfer history is another useful dimension. An address block may have been transferred from one holder to another. The registry event history may show a change date. Third-party archives may hold older records, but they must be labelled as historical. Two records from different years do not conflict. They describe different moments. A timeline of holder changes is a valid research output when each entry carries a date and a source.

Finally, write the finding in plain language. Say "the registry lists this organization as the holder as of this date." Avoid saying "this organization owns the host." The first statement is what the source supports. The second adds a claim about a specific machine that the registry cannot prove. This habit of matching wording to evidence is the most transferable skill in the lab.

### Checking the raw response before parsing

Open the saved file once before running any parser. Confirm that it contains a JSON object and not an error page. A 404 response saved to a file can look like a valid record to a careless script. If the file contains an error, fix the registry choice and rerun the query. This check takes a moment and prevents a false holder from entering the evidence table.

## Limitations

Registration data can be stale after a transfer. The `events` array helps but depends on registrant updates.

Privacy rules reduce contact details. A role contact is normal and is not evidence of concealment.

A registry does not show sub-allocation customers in every case. SWIP (Shared WHOIS Project) records help but are not universal.

Routing data is a collector view. It can differ between vantage points and can change quickly.

The lab does not determine physical location. See [[IP-Geolocation]] and [[Geolocation-Limitations]] for that topic.

No conclusion about a person can be drawn from an IP address. Keep every statement at the network or organization level.

## Cleanup

1. Close research browser tabs and remove bookmarks created for the exercise.
2. Delete the working folder or archive it as a study record.
3. Remove any API key from scripts and rotate it if it was exposed.
4. Delete screenshots that contain contact details or keys.
5. Restore the browser profile to its normal state if it was used only for this lab.

## Review Questions

1. Why must the correct RIR be chosen before a query?
2. What does a referral to another registry mean?
3. Why is the most specific object preferred?
4. What is the difference between a registered holder and a routing origin?
5. Name two benign reasons the holder and the origin may differ.
6. Why is the registry country not a reliable host location?
7. How does an independent third source affect confidence?

## References

- [IANA address space registry](https://www.iana.org/assignments/ipv4-address-space/) — IANA. Accessed 2026-11-27.
- [RIPE Database documentation](https://docs.ripe.net/User-Manuals/ripe-database/) — RIPE NCC. Accessed 2026-11-27.
- [ARIN RDAP service documentation](https://www.arin.net/resources/registry/rdap/) — ARIN. Accessed 2026-11-27.
- [APNIC RDAP service](https://www.apnic.net/manage-ip/using-whois/rdap/) — APNIC. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 9083 — JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
