---
title: Historical DNS
aliases:
  - Passive DNS History
  - DNS History
tags:
  - osint
  - dns
  - history
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Historical DNS

> [!info]+ Key idea
>
> Historical DNS records what resolvers observed in the past. It answers when an address, mail host, or name server was seen, but it shows sensor observations rather than a complete record of every change.

This note explains passive DNS collection, its data model, and the way an investigator uses old answers without treating them as current facts. Examples use owned or reserved domains.

## Fundamentals

### Why DNS needs a history

A DNS answer is valid at a moment. Records change during migrations, outages, and provider switches. A single current answer says nothing about the past. Historical DNS fills that gap. It lets an investigator ask whether an address was used before, when a name first appeared, and how a service moved over time.

The data comes from passive DNS systems. A passive DNS system records answers seen by sensors on real networks. The word passive describes the vantage point. The sensor watches traffic that already exists. It does not send new queries to the target. A sensor may sit at a recursive resolver. It observes queries and replies as users make them. The system stores the answers with timestamps. The target's authoritative servers are not contacted by the historian. This makes passive DNS a quiet source.

### Observation versus record

A passive DNS entry is an observation, not a copy of a zone file. It says that a sensor saw a specific answer at a specific time. If no user queried a name, the sensor saw nothing. If a resolver cached an answer, the sensor may see the cached value after the zone changed. Those properties shape every conclusion.

Use precise language in notes and reports. Say "a passive DNS service observed this address for this name between these times". That sentence is accurate and repeatable. Do not say "the domain used this address from this date". The second claim is stronger than the data supports.

### Common uses

- Build a timeline of addresses for a name.
- Find subdomains that appeared in past answers.
- Identify a previous mail provider or name server.
- Compare a current record with an older one to detect a change.
- Corroborate a certificate entry with a DNS observation.

## Technical Internals

### How passive DNS works

A sensor observes traffic at a recursive resolver. It extracts question and answer pairs. It records the name, record type, answer value, and time. The collector normalises the data and removes duplicates. A record that is seen many times is stored once with a first seen and a last seen time.

```mermaid
flowchart TD
  A["User queries a resolver"] --> B["Sensor observes answer"]
  B --> C["Collector extracts name type and value"]
  C --> D["Store first seen and last seen times"]
  D --> E["Researcher queries passive DNS service"]
  E --> F["Observations compared with current DNS"]
```

The diagram shows that the target is not involved. The data is a by-product of ordinary user traffic. This is why coverage varies. A popular domain produces many observations. A name that nobody queries produces none.

### The data model

A passive DNS record usually contains the following fields.

- The queried name.
- The record type, such as A, AAAA, MX, NS, CNAME, or TXT.
- The answer value, often called RDATA.
- A first seen timestamp.
- A last seen timestamp.
- The number of observations, if the service publishes it.

First seen means the earliest observation in that service's dataset. It is not the creation date of the record. Last seen means the most recent observation. It is not proof that the record still exists. A service may stop collecting from a sensor, so the last seen time can be old even for a live record.

### Resource record sets

DNS answers arrive as a resource record set, often shortened to RRset. All records of the same name and type form one set. A passive DNS service may store the set as a unit. An investigator should not split a set into individual facts without noting that they were observed together. A name with two A addresses was answered with both at that moment. Reporting only one address loses context.

### Privacy and data handling

Passive DNS focuses on DNS answers, not on individual users. Responsible services aggregate observations and avoid storing personal identifiers. An investigator should not try to use passive DNS to track a person's browsing. Keep the data at the domain level. Do not attempt to correlate observations with individuals.

## Verification and Analysis

### Judge source coverage

No passive DNS service sees everything. Coverage depends on sensor placement, retention period, and the types of queries captured. A missing entry is not evidence of absence. It may mean no sensor saw the name, or the data has aged out of the service. Use two services when the question matters. Record which service returned each observation.

### Corroborate across sources

Historical DNS works best beside other records.

- A certificate log may show a name at a time when passive DNS shows an address. Agreement supports an assessment that the name was in use.
- Registration data may show a name server change. Passive DNS can show whether answers shifted at the same time.
- A web archive snapshot may show content at a date. A DNS observation near that date supports the timeline.
- Current DNS shows the latest state. Compare it with the most recent passive observation.

Agreement raises confidence in an assessment. Conflict should be recorded. A certificate may precede the first DNS observation because the name was planned before it was used. That is one explanation. Another is incomplete sensor coverage.

### Common false leads

- First seen is not creation time.
- Last seen is not proof of current existence.
- A cached answer can appear after a zone change.
- A short TTL can produce many observations in a short period.
- A shared address can appear for many unrelated names.
- A wildcard can generate observations for guessed names.

> [!warning]+ Boundary
>
> Use historical DNS for domain-level research on owned, authorised, or public organisational domains. Do not use it to track private individuals. Do not collect data for the purpose of finding secrets or vulnerable systems.

## Practical Implementation

### Build a local observation log

The simplest reproducible history is your own. The script below queries an owned domain once per hour and appends a timestamped line. Run it from a scheduled task on your own machine. It sends one query per run and respects rate limits.

```bash
#!/bin/bash
DOMAIN="example.com"
STAMP=$(date -u +%Y-%m-%dT%H:%M:%SZ)
ANSWER=$(dig +short A "$DOMAIN" | tr '\n' ' ')
echo "$STAMP $DOMAIN A $ANSWER" >> dns-history.log
```

`date -u` produces a coordinated universal time stamp. `dig +short` prints answers. `tr` joins multiple answers onto one line. The append operation keeps previous observations. Expected output is no terminal text. The log file gains one line per run. An empty answer field is still a useful observation. Over weeks, the file becomes a first-party history for a domain you own.

### Query a public passive DNS service

Commercial and research services expose historical data through web interfaces or application programming interfaces. Access terms differ. Some require an account and an API key. Never hard-code a key in a script. Read the key from an environment variable.

The example below is illustrative. It uses the Python `requests` library, which can be installed in a virtual environment with `python -m pip install requests`. Replace the endpoint and parameter names with those documented by the service you use.

```python
import os
import requests

key = os.environ.get("PDNS_API_KEY")
if not key:
    raise SystemExit("set PDNS_API_KEY first")

url = "https://api.example-passive-dns.invalid/v1/lookup"
response = requests.get(
    url,
    params={"domain": "example.com"},
    headers={"Authorization": "Bearer " + key},
    timeout=30,
)
response.raise_for_status()
for item in response.json().get("records", []):
    print(item.get("rrtype"), item.get("rdata"), item.get("first_seen"), item.get("last_seen"))
```

The environment variable keeps the key out of the file. `requests.get` sends one query. `raise_for_status` stops the script on an HTTP error. The loop prints record type, answer, and time fields. Expected output depends entirely on the provider's schema. The endpoint shown is a reserved invalid domain and will not work. Code in this note is `NOT_TESTED`; do not treat it as a working integration.

### Compare with current DNS

```bash
dig +short A example.com
```

Run the current query and place the result beside the most recent historical observation. A match shows continuity. A difference shows a change between the observation time and now. Neither outcome proves why the change happened.

## Advanced Topics

### Operating a small collector

An organisation can run its own passive collector at its recursive resolver. This gives first-party history for domains its users visit. Talk to the legal and privacy team before doing this. DNS data can reveal user behaviour. Aggregate at the domain level and set a short retention period. Keep access limited. A student lab can instead log answers for a single owned domain, as shown above.

### Time series analysis

A sequence of observations can show patterns. A regular change of address may indicate scheduled maintenance. A new record type may indicate a deployment. A gap may reflect a collection outage rather than a service change. Mark gaps as unknown. Do not interpolate missing data.

### Enterprise self-audit

An organisation can query historical data for its own domains and compare it with change records. Look for addresses that are still present in history but not in the current zone. Look for unexpected mail hosts. Review entries that predate the current provider. Keep the results internal, because they map past infrastructure.

### Investigator OPSEC

Passive DNS queries go to a service that may log the researcher's requests. Use a dedicated research profile. Keep research accounts separate from personal accounts. Do not enter personal credentials on third-party dashboards. More guidance is in `10-Reporting-and-Operational-Security/`.

## Data Interpretation in Detail

A passive DNS observation has three dimensions. The first is the name and record type. The second is the answer value. The third is time. An investigator who drops one dimension loses information. A list of addresses without times cannot show a migration. A list of times without the answering record type cannot show what changed. Keep all three.

RDATA is the answer part of a resource record. For an A record it is an address. For an MX record it is a preference and a host name. For a CNAME record it is a target name. For a TXT record it is a text string. A service may store RDATA in a normalised form. Compare the normalised value with the raw DNS answer before treating a difference as a change. Text records with several chunks are a common source of apparent mismatch.

Multiple observations of the same value matter less than the boundaries. First seen and last seen define the window in which a sensor saw the value. A value seen once may be a transient test. A value seen every day for a year is likely a stable configuration. Where a service publishes an observation count, record it. The count is a rough measure of confidence, not proof of importance.

A change in an RRset can happen without an address change. A CNAME target may change while the final address stays the same. A mail preference may change while the host stays the same. A name server set may lose one member. Read the full record set at each time. A narrow query for A records will miss these patterns.

## Correlating Timelines

Build one timeline per record type. Place certificate log entries, registration events, and DNS observations on separate rows. Use a common time axis. Mark each item with its source. A change that appears in several rows near the same time is more credible than one that appears in a single row.

A common sequence during a provider migration looks like this. A certificate appears for the new service. A new address appears in passive DNS. The MX record changes. The name server set changes. The old address disappears last. Not every migration follows this order. Some reverse parts of it. Describe the order you observed instead of expecting a pattern.

A gap in a timeline is not evidence of downtime. It may be a collection outage or a period with no queries. Label gaps as unknown. If a conclusion depends on continuous coverage, state that the data cannot provide it. An authorised zone export or internal change log is a better source for exact edit times.

## Source Selection and Documentation

Choose a service based on its documented coverage and terms. Some focus on domains and others on network objects. Some provide a web interface and others provide an API. An account may be required. Read the terms before automating queries. Record the service name, the query, the query time, and the raw response for every lookup.

If two services disagree, keep both results. One may have a newer sensor. The other may have longer retention. A disagreement is a finding about the sources as much as about the domain. Report both and explain the likely reason only when there is evidence.

## Historical Background and Detailed Analysis

Passive DNS was described in the early 2000s as a way to reconstruct changes from resolver traffic. The idea spread through security operations because it answered questions that live DNS could not. Research and commercial services now maintain large datasets. The core method has not changed. A sensor sees an answer, and the collector records the time.

The value of the data lies in its time dimension. A current lookup can tell an investigator where a name points now. A historical lookup can show that the name pointed somewhere else last year. That fact can be compared with a certificate date, a registration event, or a public announcement. The comparison is an analytical step, not a fact from the dataset.

First seen and last seen deserve special care. A service with sensors in one country may never see a name used elsewhere. A new sensor can make an old record appear new. A retired sensor can make a live record appear old. Record the service and query time. If the exact time matters, corroborate with a second source.

Retention varies. Some services keep years of data. Others keep months. A query that returns nothing may be outside the retention window. Do not interpret an empty result as evidence that a record never existed. State the service and the date of the query.

## Worked Scenario

### Question and scope

A student owns a domain and asks whether its address changed during the last year. The scope allows a query to a passive DNS service the student is authorised to use, plus current DNS lookups.

### Collection and analysis

The service returns several observations for the A record. Two addresses appear across different time ranges. The student records the first seen and last seen times for each. A query for the MX record returns one mail host across the whole period. A query for NS records shows a name server change near the middle of the year. All values are copied into a timeline with source names.

The student compares the timeline with an internal change log. The address change matches a planned migration. The name server change matches a provider switch. The student notes that the passive data shows when sensors observed the change, not the exact moment the zone was edited.

### Reporting

The report lists each observation with source and time. It states the two address ranges and the name server change. It describes the match with the internal log as corroboration. Limitations note sensor coverage and retention limits. No claim is made about unobserved periods.

## Evidence Table Example

| Name | Type | Answer | First seen | Last seen | Source |
|---|---|---|---|---|---|
| Owned domain | A | First address | Observed | Observed | Named service |
| Owned domain | A | Second address | Observed | Observed | Named service |
| Owned domain | MX | Mail host | Observed | Observed | Named service |
| Owned domain | NS | Name server set | Observed | Observed | Named service |

Add one row per distinct answer. Include the query time in a separate column or in a log file. Do not replace an empty field with a guess. A service that does not publish a last seen time should be recorded as such.

## Limitations and Common Mistakes

- First seen is not the creation time of a record.
- Last seen is not proof that a record is still live.
- Sensor coverage is incomplete.
- A cached answer may appear after a zone change.
- Shared addresses create false associations.
- An empty result may reflect retention limits.
- The data describes domains, not individual users.

Historical DNS turns a single DNS answer into a timeline. That timeline is most useful when every entry keeps its source and its time. The result is not a record of what the zone contained. It is a record of what the internet saw. That distinction is the key to using it well.

## Related Notes

- [[DNS-Records-Overview]] explains record types and TTL.
- [[A-Records]] and [[AAAA-Records]] cover address answers.
- [[Certificate-Transparency]] provides an independent timeline.
- [[Domain-Registration]] provides registration events for comparison.
- [[DNS-Record-Analysis-Lab]] includes historical comparison.

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 2308 — Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308) — IETF, 1998. Accessed 2026-11-27.
- [IANA DNS parameters registry](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
- [SecurityTrails documentation](https://docs.securitytrails.com/) — SecurityTrails. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
