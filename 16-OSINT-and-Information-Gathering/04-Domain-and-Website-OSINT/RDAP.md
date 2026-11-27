---
title: RDAP
aliases:
  - Registration Data Access Protocol
  - RDAP Lookup
tags:
  - osint
  - domain
  - registration
  - protocol
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# RDAP

> [!info]+ Key idea
>
> RDAP is the structured, web-based replacement for WHOIS. It returns defined JSON objects over HTTPS, which makes registration data easier to parse, compare, and verify.

This note explains the RDAP protocol, its object model, and how to use it in an investigation. Commands use owned or reserved example domains. No captured output is presented as a real observation.

## Fundamentals

### Definition and purpose

Registration Data Access Protocol (RDAP) is an application protocol for retrieving registration data. It was defined by the Internet Engineering Task Force (IETF) in a set of Request for Comments (RFC) documents published in 2015. RFC 7480 describes how RDAP uses HTTP and HTTPS. RFC 7482 defines the query format. RFC 7484 defines how a client finds the right server. RFC 9083 defines the JSON response structure and replaces the earlier RFC 7483.

RDAP exists because WHOIS has no standard response format. Every registry writes its own text layout. Automated tools must guess where a field starts and ends. RDAP fixes this by defining object types, field names, and error codes. A client can now ask for a domain, an IP network, an autonomous system number, an entity, or a name server and receive a predictable structure.

The protocol also supports features that WHOIS lacks. It can return data in different languages. It can signal that a response is truncated. It can carry links to related objects. It can support authenticated access with different levels of detail. Those features matter because registration data is now subject to privacy rules.

### Historical background

ICANN began work on a replacement for WHOIS after a global privacy review in 2013. The goal was not to hide registration data. The goal was to make access consistent while allowing different levels of detail for different users. The IETF published the core RDAP documents in 2015. Registries then had to deploy new services and publish bootstrap data so clients could find them. Adoption took several years and is still not complete across every top-level domain.

This history explains a practical fact. RDAP and WHOIS coexist. Some registries offer both, some offer only one, and some offer RDAP for domains but not for network objects. An investigator should not assume that a modern protocol replaced the old one everywhere. Check what a registry publishes, and keep a fallback path. The coexistence is also why registration records can differ between services that claim to show the same data.

### RDAP objects

An RDAP response contains one or more objects. Each object has a type and a set of members.

- A domain object describes a registered name. Its main identifier is `ldhName`, the letters-digits-hyphen form of the name.
- An entity object describes a person or organisation. Entities have roles such as registrant, administrative, or technical.
- A nameserver object describes an authoritative name server.
- An IP network object describes an address block.
- An autonomous system object describes an ASN.

Objects link to one another. A domain object names its name servers and may include embedded entity objects. A response also contains `events`, which are timestamped actions such as registration, last update, and expiry. The `status` array holds status codes similar to WHOIS codes. A `notices` array holds legal text, and a `links` array points to related resources.

> [!note]+ Naming
>
> `ldhName` stands for letters, digits, hyphen. It is the ASCII form of a domain name. Internationalised names may also carry a Unicode form in a separate member.

### Why RDAP matters in OSINT

RDAP gives an investigator consistent data across registries. A single parser works for a `.com` name and a `.org` name. Timestamps arrive in a standard form. Referrals arrive as links instead of free text. This reduces parsing errors and makes corroboration easier.

RDAP also makes uncertainty visible. An error response has a defined status code. A 404 means the object was not found. A 429 means the client sent too many requests. A 501 means the server does not support the query. Those signals are far clearer than the plain text errors of WHOIS.

## Technical Internals

### Finding the right server

An RDAP client must find the authoritative server for a query. The Internet Assigned Numbers Authority (IANA) publishes a bootstrap file at `https://data.iana.org/rdap/dns.json`. That file maps top-level domains to one or more RDAP service URLs. A second file maps IP address ranges and autonomous system numbers to Regional Internet Registry services.

The client downloads the bootstrap file, finds the entry for the TLD, and sends the query to one of the listed base URLs. The query path is fixed. A domain query uses `/domain/<name>`. An IP query uses `/ip/<address>`. An autonomous system query uses `/autnum/<number>`. An entity query uses `/entity/<handle>`. Clients should refresh the bootstrap file on a schedule and honour cache headers.

```mermaid
flowchart TD
  A["Investigator names a domain"] --> B["Download IANA bootstrap file"]
  B --> C["Match TLD to service URL"]
  C --> D["Send HTTPS GET to /domain/name"]
  D --> E{"Response status"}
  E -->|200| F["Parse JSON object"]
  E -->|404| G["Record object not found"]
  E -->|429| H["Back off and retry later"]
  F --> I["Extract events, status, nameservers"]
  I --> J["Compare with DNS and other sources"]
```

The diagram shows why bootstrap data matters. The query cannot be sent until the TLD is matched to a service. If the bootstrap file is stale, the client may query the wrong server and receive an error. Record which service answered so the observation can be repeated later.

### The query and response

RDAP normally uses HTTPS GET requests. The response body is JSON with a media type of `application/rdap+json`. A successful response starts with an object that includes an `objectClassName`. Common status codes follow normal HTTP rules. A 200 response carries the object. A 404 response says the object does not exist in that registry. A 400 response means the query was malformed. A 429 response asks the client to slow down.

Responses may be truncated. A `truncated` member tells the client that more data exists. A 301 or 302 response can point to another service. A client should follow redirects only to trusted addresses and should record the final URL. Some registries require authentication for fuller data. RDAP defines a framework for this, but public anonymous access still returns useful fields.

### Response structure in detail

A typical domain response begins with common members. The `rdapConformance` array lists the specification versions the server supports. The `objectClassName` member says what kind of object follows. The `handle` member gives a registry identifier. The `ldhName` member gives the domain name. The `status` array holds state codes. The `events` array holds actions with dates. The `entities` array holds people and organisations with roles. The `nameservers` array holds delegation. The `links` array holds URLs for related objects. The `notices` array holds human-readable rules.

Each event has an `eventAction` and an `eventDate`. Common actions are registration, expiration, last update, and last change of registrar. Not every registry publishes every action. An absent event is not proof that the action never happened. It may simply not be published. The same logic applies to roles. A response with no registrant entity usually means redaction, not that the name has no registrant.

Related objects can be embedded or referenced by URL. An embedded entity saves a second request. A referenced object requires another query. Record which form appeared, because a referenced object may change later. When a report cites an entity, cite the URL and the time it was retrieved.

### Time and privacy in RDAP

Event dates use a standard time format defined by RFC 3339. That removes the ambiguity of older WHOIS text. A value such as `2019-05-14T07:32:10Z` is unambiguous because the trailing `Z` means coordinated universal time. Convert values only after recording the original string.

Privacy redaction appears in RDAP as generic entities or as roles with reduced contact arrays. A registrant entity may contain only an organisation name, or only a handle with no address. This is expected. The response may include a `remarks` array explaining why data is withheld. Record that explanation instead of guessing an identity.

## Verification and Analysis

### Which fields to trust

RDAP structure is reliable; the values inside it are still source claims. The registry records what the registrar submitted. The registrar records what the registrant submitted. A field can be accurate in format and wrong in content.

| Field | Nature | How to treat it |
|---|---|---|
| Query result and status code | Observed fact | Record with URL and timestamp. |
| Creation and expiry events | Source claim from the registry | High value, but confirm with a second service if it matters. |
| Registrar entity | Source claim | Compare with the IANA registrar list. |
| Name servers | Source claim | Verify against live DNS with `dig`. |
| Registrant entity | Self-reported and often redacted | Do not infer identity from it. |
| Status array | Operational state | Treat as a setting, not as behaviour. |

### Corroboration workflow

1. Query the registry service returned by the bootstrap file. Save the raw JSON and the query URL.
2. Follow any link to the registrar service. Save that response separately.
3. Compare creation date, expiry date, and name servers across responses.
4. Query live DNS for the same name servers and addresses.
5. Check a public certificate log for related names.
6. Write a table with one row per source and one column per field. Mark agreement and conflict.
7. Assign confidence after the table is complete, not before.

A conflict is a finding worth keeping. If the registry says one name server and DNS answers with another, both may be true at different times. A change may be in progress. Report the conflict and the timestamps rather than choosing one.

### A worked comparison approach

Suppose a domain response lists two name servers and an event action called registration. The analyst copies both name servers into a table. A DNS query shows the same two names, so the delegation is corroborated. The registrar response lists the same creation date, so the date is corroborated too. The registrant entity contains only a generic privacy service name. That field is recorded as redacted, with no assessment about the real registrant. The final finding says the domain was registered on the stated date and is delegated to the stated name servers. It does not say who owns it. This discipline keeps the report defensible.

Now suppose the DNS query shows a third name server that RDAP does not list. The analyst does not delete it. The analyst records it as a conflict, queries an authoritative server, and checks whether the domain uses a service that manages DNS outside the registrar. The report then says the records differ and gives both timestamps. A reader can see exactly what was observed.

### Error handling as evidence

An error response is not a failed investigation. A 404 for an RDAP object means the service has no record of that name. It may be unregistered, or it may be registered in a TLD served by another service. Check the bootstrap match before recording the result. A 429 means the service is rate limiting. Stop querying and wait. Repeated attempts after a 429 can lead to a longer block and can damage access for other researchers.

> [!warning]+ Boundary
>
> RDAP can expose personal data where redaction does not apply. Collect only the fields needed for the research question. Do not build a profile of a private person from registration records. Use owned or authorised domains for practice.

## Practical Implementation

### Query with curl

`curl` is a command-line tool that sends requests using URLs. The command below asks a public RDAP service for a reserved example domain.

```bash
curl -sS -H 'Accept: application/rdap+json' https://rdap.org/domain/example.com | python -m json.tool
```

The `Accept` header tells the server which response format the client wants. `-sS` keeps progress hidden but shows errors. The pipe sends the body into Python's JSON formatter. Expected output is formatted JSON containing `ldhName`, `events`, `status`, and `nameservers`. A 404 response produces a JSON error object instead. If the output is empty, check network access and the domain spelling.

### Query with Python

The script below reads the IANA bootstrap file, finds the service for a TLD, and queries that service. It uses only the standard library. Save it as `rdap_lookup.py` and run it with `python rdap_lookup.py example.com`.

```python
import json
import sys
import urllib.request

BOOTSTRAP = "https://data.iana.org/rdap/dns.json"

def fetch_json(url):
    request = urllib.request.Request(url, headers={"User-Agent": "osint-study/1.0"})
    with urllib.request.urlopen(request, timeout=15) as response:
        return json.load(response)

def find_service(tld):
    data = fetch_json(BOOTSTRAP)
    for entry in data.get("services", []):
        if tld in entry[0]:
            return entry[1][0]
    return None

def main():
    if len(sys.argv) != 2:
        print("usage: python rdap_lookup.py DOMAIN")
        return
    domain = sys.argv[1].lower()
    tld = domain.rsplit(".", 1)[-1]
    base = find_service(tld)
    if not base:
        print("no RDAP service in bootstrap for", tld)
        return
    result = fetch_json(base.rstrip("/") + "/domain/" + domain)
    print("domain:", result.get("ldhName"))
    for event in result.get("events", []):
        print(event.get("eventAction"), event.get("eventDate"))
    for server in result.get("nameservers", []):
        print("nameserver:", server.get("ldhName"))

if __name__ == "__main__":
    main()
```

The `fetch_json` function performs one HTTPS request and decodes JSON. `find_service` walks the bootstrap `services` array. Each service entry holds a list of TLDs and a list of base URLs. `main` builds the query path from the domain label. Expected output is a short list of events and name servers. An `HTTPError` with code 404 means no object was found. Code 429 means too many requests. Code in this note is `NOT_TESTED`; treat the output description as illustrative.

### Extract fields with jq

`jq` is a command-line JSON processor. It is not installed everywhere, but it is available in most package managers. It makes field selection explicit and reduces the risk of misreading a large response.

```bash
curl -sS https://rdap.org/domain/example.com | jq '{domain: .ldhName, events: .events, ns: [.nameservers[].ldhName]}'
```

The filter builds a small object from three paths. `domain` takes the `ldhName` value. `events` copies the event array. `ns` collects each name server's `ldhName` into a list. Expected output is a short JSON object. If `jq` reports a parse error, the response was probably not JSON, which can happen when a proxy returns an error page. Check the raw response with `curl -i` before continuing.

### Verify the name servers

RDAP gives the registered name servers. DNS gives the ones currently in use. Compare them with the following command.

```bash
dig +short NS example.com
```

The expected output is a list of host names. If the RDAP list and the DNS list differ, record both with timestamps. A difference is not automatically an error. Delegation may have changed recently, and cached answers may still show the old value. Query an authoritative server directly when the difference matters.

## Advanced Topics

### Automation and rate limits

RDAP is designed for automation, but services still apply limits. Read the service's published policy. Send a modest number of requests per minute. Cache results and re-query only when a change is plausible. Honour HTTP cache headers and retry-after values. A task that needs thousands of objects should use an official bulk interface instead of looping over RDAP endpoints.

### Authentication and tiered access

RDAP supports authenticated access. A service may return more fields to an authenticated user under an access framework. This is how registries can comply with privacy rules while still serving legitimate requests. For most student work, anonymous access is enough. Do not attempt to bypass redaction or to claim an eligibility category that does not apply.

### Multi-source workflows

RDAP works best beside other passive sources. Combine it with DNS records, Certificate Transparency, and web archives. Use a single evidence table with a column for source, a column for time, and a column for confidence. This structure prevents a reader from assuming that every value was verified to the same level. It also makes a later review much faster.

### Enterprise self-audit

An organisation can query its own domains through RDAP and compare the result with an internal registry. Check that creation and expiry dates are expected, that name servers are authorised, and that no unknown registrar appears. Keep the audit inside the organisation. Do not publish a full export, because it may contain staff contact data.

### Cross-registry differences

Registries implement RDAP consistently in structure but not in coverage. One registry may publish a full event list. Another may publish only creation and expiry. One may embed a registrar entity. Another may supply a link. A script that assumes an array is always present will fail on the second registry. Use defensive access with defaults, such as `data.get("events", [])`, and record missing values as missing rather than as empty facts.

Bootstrap entries can list several services for one TLD. A client should try them in order and record which one answered. If one service is unavailable, another may still work. This is useful during outages and during registry migrations. It is also a source of apparent conflicts, because different services can publish at different times.

### Investigator OPSEC

RDAP runs over HTTPS, so query content is encrypted in transit. The service operator still sees the client address. Use a dedicated research environment. Do not log in to a personal account on a lookup site. Keep a separate browser profile for research dashboards. More detail sits in `10-Reporting-and-Operational-Security/`.

## Limitations and Common Mistakes

- The bootstrap file can be stale. Refresh it and record the version used.
- A 404 may reflect the wrong service rather than an unregistered name.
- Structure is standard; values are not verified. Treat fields as claims.
- Redaction is normal. Do not try to infer a hidden identity.
- Some registries return truncated data. Check the `truncated` member.
- A response can include personal data. Reduce it before storing.
- RDAP does not replace DNS. It describes delegation, not the current answer.

## Related Notes

- [[Domain-Registration]] explains the roles behind the data.
- [[WHOIS]] covers the older text protocol and its quirks.
- [[DNS-Records-Overview]] shows how to verify name servers in live DNS.
- [[Historical-DNS]] covers earlier observations of the same names.
- [[Registration-Info-Lab]] uses RDAP on an owned domain.

## References

- [RFC 7480 — HTTP usage in RDAP](https://www.rfc-editor.org/rfc/rfc7480) — IETF, 2015. Accessed 2026-11-27.
- [RFC 7482 — RDAP query format](https://www.rfc-editor.org/rfc/rfc7482) — IETF, 2015. Accessed 2026-11-27.
- [RFC 7484 — Finding the authoritative RDAP service](https://www.rfc-editor.org/rfc/rfc7484) — IETF, 2015. Accessed 2026-11-27.
- [RFC 9083 — JSON responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — IETF, 2021. Accessed 2026-11-27.
- [IANA RDAP bootstrap registry](https://data.iana.org/rdap/dns.json) — IANA. Accessed 2026-11-27.
- [ICANN Registration Data Lookup](https://lookup.icann.org/) — ICANN. Accessed 2026-11-27.
