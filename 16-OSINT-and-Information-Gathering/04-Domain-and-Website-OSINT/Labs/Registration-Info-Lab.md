---
title: Registration Info Lab
aliases:
  - Domain Registration Lab
tags:
  - osint
  - domain
  - registration
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Registration Info Lab

> [!info]+ Key idea
>
> This lab reads registration data for a domain you own through RDAP and WHOIS, compares it with live DNS delegation, and records which fields are claims rather than verified facts.

The lab produces a small evidence table. It does not try to identify a person behind a privacy service.

## Objective

After this lab you can:

1. Query an RDAP service and locate creation, expiry, status, and name server fields.
2. Follow a WHOIS referral from the IANA server to the registry or registrar.
3. Compare registered name servers with live NS records.
4. Recognise redaction and record it without guessing an identity.
5. Write a timeline of registration events with source labels.

The research question is: what does the public registration record say about a domain I own, and does it agree with live DNS?

## Difficulty

Beginner to intermediate. Expect 45 to 75 minutes. No programming is required for the main path.

## Prerequisites

- A domain you own or administer.
- A shell with `curl` and, ideally, `whois`.
- Python 3 for the optional parser.
- Reading of [[Domain-Registration]], [[WHOIS]], and [[RDAP]].

> [!note]+ Privacy
>
> Registration data may contain personal contact details. Collect only the fields the question needs. Do not copy private names, street addresses, or phone numbers into your report.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| `curl` | RDAP over HTTPS | Preinstalled on many systems |
| `whois` | Legacy text protocol | Package manager |
| `jq` | JSON field selection | Package manager |
| Python 3 | Optional parser | Preinstalled |
| `dig` | Live DNS comparison | `bind-utils` or `bind` |
| Text editor | Evidence log | Any editor |

No scraping tool or bulk lookup service is needed.

## Environment Setup

1. Create a folder named `registration-lab` with a file named `evidence.md`.
2. Set the domain variable.

```bash
export LAB_DOMAIN="example.com"
mkdir -p registration-lab
cd registration-lab
```

Replace the example with your own domain. Keep a note of the date and your timezone at the top of the evidence file.

3. Check that the RDAP bootstrap service is reachable.

```bash
curl -sS https://data.iana.org/rdap/dns.json | head -n 20
```

Expected output is the start of a JSON document with a `services` array. An error means network access is restricted. Use a web-based lookup as a fallback and record the service name.

## Scope and Authorization

> [!warning]+ Scope
>
> Query only a domain you own or administer for detailed records. Do not try to unmask redacted data. Do not use registration data to contact or profile private individuals. Respect the rate limits and terms of every lookup service.

Allowed: one RDAP query, one WHOIS query, and live DNS queries for your domain. Not allowed: bulk collection, attempts to bypass redaction, and queries whose purpose is to find private information about a person.

## Procedure

1. Write the research question in `evidence.md`.
2. Query RDAP and save the raw JSON.
3. Extract creation date, expiry date, status codes, registrar, and name servers.
4. Query WHOIS and follow any referral to the registrar.
5. Note which contact fields are redacted.
6. Query live NS records with `dig`.
7. Compare the two name server lists.
8. Build a timeline of events from the RDAP `events` array.
9. Write a finding that separates observed data from source claims.
10. Record limitations, especially redaction and date formats.

Save each raw response before summarising it. A summary written later cannot settle a disagreement about a field.

## Commands and Code

### RDAP query

```bash
curl -sS "https://rdap.org/domain/$LAB_DOMAIN" > rdap-response.json
python -m json.tool rdap-response.json | head -n 80
```

The first command saves the response. The second formats it for reading. Expected output is a structured record with `ldhName`, `events`, `status`, and `nameservers`. A 404 response means the service has no object. Check the domain spelling and try the IANA lookup service.

### Select fields with jq

```bash
jq '{domain: .ldhName, events: .events, ns: [.nameservers[].ldhName]}' rdap-response.json
```

The filter builds a small object. `events` holds timestamped actions. `ns` collects name server names. Expected output is a short JSON object. If `jq` reports a parse error, check the raw file. A proxy may have returned an error page instead of JSON.

### WHOIS referral

```bash
whois -h whois.iana.org "$LAB_DOMAIN"
whois "$LAB_DOMAIN"
```

The first command asks the IANA server which registry handles the top-level domain. The second queries the registry and follows referrals where the client supports them. Expected output is text with fields such as Domain Name, Creation Date, and Name Server. Field names differ by registry. Record the server that answered.

### Live DNS comparison

```bash
dig +short NS "$LAB_DOMAIN"
```

Expected output is one host name per line. Compare it with the RDAP name server list. A difference is an observation. It may reflect a recent change or a stale registration record.

### Optional Python parser

```python
import json

with open("rdap-response.json", encoding="utf-8") as handle:
    data = json.load(handle)

print("domain:", data.get("ldhName"))
for event in data.get("events", []):
    print("event:", event.get("eventAction"), event.get("eventDate"))
for server in data.get("nameservers", []):
    print("nameserver:", server.get("ldhName"))
```

The script reads the saved file. It prints events and name servers. Expected output is a short list. A `JSONDecodeError` means the file is not valid JSON. Code in this lab is `NOT_TESTED`; treat the described output as illustrative.

## Expected Output

No captured output is fabricated here. Expect the following shapes.

- RDAP returns a JSON object with an event array. Event actions may include registration, expiration, and last update.
- The status array contains short codes describing locks or other state.
- The name server list contains host names.
- WHOIS returns free text with similar fields, though names and formats differ.
- Contact fields may show a privacy service or generic values.
- Live DNS returns the current name server set.

An empty or redacted contact field is a valid result. Record it as redacted rather than leaving it blank.

## Interpretation

Classify the evidence before writing the finding.

- An observed fact is a field value returned by a named service at a stated time.
- A source claim is the human meaning of the field, such as a registrant organisation name.
- A corroborated finding appears in both RDAP and WHOIS, or in registration data and live DNS.
- An assessment is an interpretation, such as "the delegation is consistent".

A creation date is a registry claim. It is strong evidence about the record, but it is not the founding date of an organisation. A registrar entity is a claim about sponsorship. A privacy service value is evidence of redaction, not an identity.

### Timeline construction

Copy every event from the RDAP `events` array into a table. Keep the original date string. Add a column with the same time converted to coordinated universal time if the source used another format. Do not write a conversion without keeping the original.

| Event action | Original date | Normalised time | Source |
|---|---|---|---|
| Registration | Recorded | Recorded | RDAP service |
| Last update | Recorded | Recorded | RDAP service |
| Expiration | Recorded | Recorded | RDAP service |

Add a row for the DNS observation time at the end. A timeline with one source is a list of claims. A timeline with two sources that agree is stronger.

### Worked example of a difference

Suppose the RDAP name server list has two names and live DNS has the same two. The finding says the registered delegation and the live delegation agreed at the stated time. Confidence in that agreement is high. Suppose only one name matches. The finding says the lists differed and gives both. The assessment says a change may be in progress. The limitation says the registration record may lag the zone.

### Worked example of redaction

Suppose the registrant entity contains only a privacy service name. The note says the field was redacted. It does not name a person or organisation behind it. The limitation says identity was not established. This is the correct end of that line of inquiry.

### Extra depth on event fields

The `events` array is the most useful part of an RDAP response. Each event has an action and a date. The registration action corresponds to the creation date in older WHOIS output. The expiration action corresponds to the expiry date. A last update action may come from a routine edit, such as a registrar refreshing contact data. Do not treat an update as a change of control.

Not every registry publishes every action. An absent event is not proof that the action never occurred. It may simply not be published. When you build a timeline, write "not published" rather than "did not happen". This small habit prevents a false claim.

The status array also deserves attention. Codes beginning with `client` are set by the registrar. Codes beginning with `server` are set by the registry. A transfer lock is an operational setting. It does not describe the behaviour of the site. Record the codes exactly and resist interpreting them as security indicators.

### Evidence table template

| Field | RDAP value | WHOIS value | Agreement | Source and time |
|---|---|---|---|---|
| Domain name | Recorded | Recorded | Yes or no | Named service |
| Registration event | Recorded | Recorded | Yes or no | Named service |
| Expiration event | Recorded | Recorded | Yes or no | Named service |
| Registrar | Recorded | Recorded | Yes or no | Named service |
| Name servers | Recorded | Recorded | Yes or no | Named service |
| Contact data | Redacted or recorded | Redacted or recorded | Yes or no | Named service |

Use one row per field. Add a separate row for live DNS name servers. A table with source names and times is evidence. A table without them is only a list.

### Reporting habit

Write the finding in three sentences. First, state the observed registration facts. Second, state whether RDAP and WHOIS agreed. Third, state whether the registered delegation matched live DNS. Add one limitation sentence about redaction or date formats. Keep personal data out of the report.

## Limitations

- Registration data is a claim, not proof of ownership.
- Redaction is normal and should not be bypassed.
- WHOIS output has no standard format.
- RDAP and WHOIS may use different date formats.
- A thin registry requires a second lookup for full data.
- A registration record may lag a DNS change.
- Public lookups reveal the researcher's address to the service operator.

## Cleanup

1. Keep `evidence.md` and the raw response files.
2. Check that no private contact details appear in saved files. Remove any that are not needed.
3. Unset the shell variable with `unset LAB_DOMAIN`.
4. Do not delete evidence. It is the product of the lab.
5. Close any browser tab used for a web lookup.

## Review Questions

1. Which RDAP field gives the creation date?
2. Why can WHOIS require two queries for one domain?
3. What does a privacy service value tell you, and what does it not tell you?
4. Why should a raw date string be kept next to a normalised time?
5. What does agreement between RDAP name servers and live NS records support?
6. Why is a creation date not the founding date of an organisation?
7. Which parts of this lab are passive?

## References

- [RFC 7484 — Finding the authoritative RDAP service](https://www.rfc-editor.org/rfc/rfc7484) — IETF, 2015. Accessed 2026-11-27.
- [RFC 9083 — JSON responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF, 2021. Accessed 2026-11-27.
- [RFC 3912 — WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-27.
- [IANA RDAP bootstrap registry](https://data.iana.org/rdap/dns.json) — IANA. Accessed 2026-11-27.
- [ICANN Registration Data Lookup](https://lookup.icann.org/) — ICANN. Accessed 2026-11-27.
- [IANA WHOIS server list](https://www.iana.org/domains/root/servers) — IANA. Accessed 2026-11-27.
