---
title: SOA Records
aliases:
  - SOA Record
  - Start of Authority Record
tags:
  - osint
  - dns
  - zone
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SOA Records

> [!info]+ Key idea
>
> The start of authority record holds a zone's administrative data: the primary server, a contact address, a serial number, and timers. It is the best single record for checking whether a zone is current and who maintains it.

This note explains the start of authority (SOA) record and how its fields guide verification. Examples use owned or reserved zones.

## Fundamentals

### Definition

An SOA record marks the beginning of a zone. Every properly configured zone has exactly one at its apex. The apex is the zone name itself. The record was defined in RFC 1035, and its negative caching behaviour was clarified in RFC 2308.

The record contains several fields. The primary name server is the server that holds the master copy. The responsible mailbox is an email-like address for the zone administrator, written with a dot instead of an at sign. This encoding is a DNS convention that avoids using a special character in the record text. The serial number is a version counter for the zone. Four timers follow: refresh, retry, expire, and minimum. In modern use, the final value is the negative caching time to live.

### What each field means

- The primary server name says which authoritative server holds the editable zone.
- The responsible mailbox identifies a contact for the zone. It is often an alias such as `hostmaster.example.com`.
- The serial number increases when the zone changes. Secondary servers compare it with their copy.
- Refresh is how long a secondary waits before checking the primary.
- Retry is how long a secondary waits after a failed check.
- Expire is how long a secondary keeps serving data if it cannot reach the primary.
- Minimum now sets how long a negative answer may be cached under RFC 2308 rules.

The times are written in seconds. Some tools display them in a compact form such as `1h` or `1d`. An investigator should record the raw seconds so values from different tools can be compared.

> [!note]+ Terminology
>
> A negative answer is a response saying that a name or record type does not exist. Negative caching stores that answer for a limited time. It speeds up repeated failures and reduces query load.

### Why SOA matters in OSINT

The SOA record answers several practical questions. Which server is primary? Which name appears as the administrative contact? When did the zone last change, based on the serial number? How long will a missing name stay cached? Those answers help interpret other records. A stale serial on a secondary server can explain conflicting answers. A date-based serial can hint at the last edit.

The record does not prove who controls the domain in a legal sense, and the mailbox may no longer be monitored. It is a value published in a public database. Treat it with the same caution as any other self-reported field. The contact mailbox may be a generic role address or a provider address. Treat it as a published contact, not as an identified person.

## Technical Internals

### Zone replication

A primary server holds the editable copy of the zone. Secondary servers keep copies. They check the primary's SOA serial on a schedule. If the primary serial is higher, they request the changes through an incremental transfer. If their copy is too old, they request a full transfer. The refresh and retry timers control that schedule.

```mermaid
flowchart TD
  A["Primary zone edited"] --> B["Serial number increases"]
  B --> C["Secondary checks SOA at refresh interval"]
  C --> D{"Primary serial higher"}
  D -->|Yes| E["Secondary requests transfer"]
  D -->|No| F["Secondary keeps current copy"]
  E --> G["Secondary serves updated zone"]
  G --> H["Clients see new records after caching"]
```

The diagram shows why the serial number matters. If an edit is made but the serial is not increased, secondaries will not fetch the change. The zone will appear correct on the primary and stale elsewhere. An investigator who sees different answers from different authoritative servers should compare serials first.

### Serial number conventions

There is no required format for a serial number. It is an unsigned integer with a defined range. Operators often use a date plus a counter, such as `2026112701`. This is a convention, not a standard. Another convention is a simple counter that increases by one per edit. A third is a timestamp. A reader can infer an approximate edit date from a date-like serial, but only if the operator uses that convention. State the inference as an assessment.

Serial numbers also wrap around. When a value reaches the maximum, it returns to a low value. DNS comparison rules define how to decide which serial is newer across the wrap. This is an operational detail that rarely affects an investigation, but it explains very small serial values on old zones.

### Negative caching

RFC 2308 clarified that the minimum field controls the caching of negative answers. When a name does not exist, the response includes the SOA record of the zone. A resolver uses the minimum value to decide how long to remember the failure. A long value means a newly created record may appear to be missing for some users. A short value means more queries but faster updates.

This behaviour affects subdomain discovery, because a negative cache can survive a record change. Always record the answering server when a query returns no result. The same query through another resolver may produce a different answer. A tool that queries a name before it exists may cache the failure. A later query through the same resolver may still report no answer. Query an authoritative server directly to avoid this effect.

### SOA and DNSSEC

When DNSSEC is enabled, the SOA record is signed like other records. A validating resolver can confirm that it came from the zone operator. DNSSEC does not validate that the serial is recent or that the timers are sensible. Those remain operational judgements.

## Verification and Analysis

### Compare serials across servers

Query each authoritative server for the SOA record. Compare the serial numbers. All servers should agree. If one is lower, that server has an older copy. Record the values with the server names and query time. A difference is strong evidence of a replication delay or error. It is not proof of an attack.

### Read the timers as configuration

Short refresh and retry values mean secondaries check often. Long values mean changes propagate slowly. An expire value that is too long can let a secondary serve stale data for weeks after losing contact with the primary. These are observations about design choices. Calling them risky requires context about the service.

### Check the contact field

The responsible mailbox often contains `hostmaster` or a provider name. It may also contain a redacted value. Do not attempt to contact a private person from this field. Do not infer a physical location from the mailbox name. Record it as a published contact string.

### False leads

- A date-like serial is not proof of an edit date.
- A generic mailbox does not identify an administrator.
- A long negative cache timer can hide a new record.
- A low serial does not necessarily mean an old zone because of wrap rules.
- A server that answers with a different serial may simply be catching up.

> [!warning]+ Boundary
>
> Do not use the contact field to contact or profile private individuals. Do not attempt zone transfers on third-party zones. Keep all authoritative tests within owned or authorised environments.

## Practical Implementation

### Query the SOA

```bash
dig +short SOA example.com
```

Expected output is one line containing the primary server, the mailbox, and the serial followed by the timers. An empty result means no SOA answer was returned. That is unusual for a valid zone and may indicate a query issue.

```bash
dig @ns1.example.com example.com SOA +norecurse
```

This command asks a chosen server directly. Expected output shows that server's view of the zone. Repeat with each server in the NS set and compare serials.

### Read timers in Python

Install `dnspython` in a virtual environment with `python -m pip install dnspython`. The script prints SOA fields in a readable form.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "SOA")
soa = answer[0]
for name in ("mname", "rname", "serial", "refresh", "retry", "expire", "minimum"):
    print(name, getattr(soa, name))
```

Each attribute maps to one SOA field. `mname` is the primary server. `rname` is the mailbox. The remaining values are integers. Expected output is seven short lines. A `NoAnswer` exception means no SOA record was returned. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

## Advanced Topics

### NOTIFY and replication

Modern authoritative servers often send a NOTIFY message to secondaries when a zone changes. This reduces the delay implied by the refresh timer. A secondary that receives NOTIFY checks the serial immediately. An investigator cannot observe NOTIFY through ordinary DNS queries. A difference in serials still shows the resulting state.

### Serial planning during migrations

An operator planning a migration may lower timers in advance and then increase the serial at the change. An investigator who sees unusual timers and a recent serial can infer a planned change. The inference is an assessment. Confirm it with other records before reporting it.

### Enterprise self-audit

An organisation can query the SOA of each zone it operates from several networks. Check that all authoritative servers return the same serial. Verify that timers match the internal standard. Look for contact mailboxes that point to departed staff or retired providers. Keep the audit private.

### Investigator OPSEC

Queries to authoritative servers reveal the researcher's address. Use a dedicated research profile for sensitive work. Prefer passive archives when possible. More guidance is in `10-Reporting-and-Operational-Security/`.

## Zone Replication in Detail

A secondary server starts with a copy of the zone. It reads the primary's SOA record at the refresh interval. If the primary serial is newer, the secondary requests an incremental transfer. The transfer contains only the changed records. If the secondary cannot reach the primary, it waits for the retry interval and tries again. If it still cannot reach the primary when the expire timer runs out, it stops serving the zone. That behaviour prevents a secondary from serving data forever after the primary disappears.

An investigator can observe only the results of this process. A matching serial across servers suggests healthy replication. A lower serial on one server suggests that server is behind. No answer from one server suggests it has stopped serving the zone or is refusing the query. Each of these is an observation. The cause needs more evidence.

NOTIFY changes the timing. When a primary zone is edited, the server can send a short message to known secondaries. They then check the serial immediately. This means a change can propagate in seconds even when the refresh timer is hours. A report should not estimate propagation time from timers alone. Observe the answers instead.

## Interpreting Timers Carefully

The refresh timer is a maximum waiting time, not a guarantee. A secondary may check sooner after a NOTIFY. The retry timer applies only after a failed check. The expire timer is measured from the last successful contact, not from the last edit. The minimum timer controls negative caching, which is separate from the TTL of positive records.

A zone with a refresh of one day and an expire of one week can still update quickly if NOTIFY is used. A zone with a refresh of five minutes can still be stale if secondaries are misconfigured. Timers describe intent. Answers describe state. When the two conflict, report both.

Long negative caching can confuse discovery. If a name did not exist when a resolver cached the failure, a later query may still return no answer. The authoritative server may already have the record. Use `dig @server name +norecurse` on a server from the NS set to bypass that effect. Keep the test within an owned or authorised zone.

## More Practical Guidance

`dig SOA example.com` shows the full record with TTL. `dig +short` gives a compact one-line form. `dig @ns1.example.com example.com SOA +norecurse` asks one server directly. Repeat for every server in the NS set and store each answer separately. Use the same query text each time so results are comparable.

When saving evidence, include the exact command in the file name or log. Include the date and the server. A raw answer with a serial number is more useful than a note that says the zone looks current. Six months later, the serial is the only way to know which version was observed.

Be careful with serial comparisons. DNS defines wrap-around behaviour, but a human reading two numbers may not apply it. If one serial is very large and another is very small, the small one may be newer after a wrap. Check a third server before drawing a conclusion. For most student labs, serials will not wrap.

## Worked Investigation Scenario

### Question and scope

A student owns a zone with two authoritative servers. The question is whether both servers serve the same version. The scope allows ordinary read-only DNS queries to those servers.

### Collection

The student obtains the NS set from a recursive query. Two servers are listed. The student queries each one for the SOA record with `+norecurse`. Both answers are saved with the server name and the time. One serial is higher by two. The refresh and retry timers are the same in both answers.

### Analysis

The student records the serial difference as an observed fact. A second query a short time later shows the same values. The zone on the second server is behind. The student does not claim to know why. Possible explanations include a failed transfer, a recent edit, or a deliberate difference. Without logs, none can be confirmed.

### Reporting

The report states the two serials, the time, and the servers. It states that the primary server from the SOA record matches the server with the higher serial. It describes the other server as serving an older copy. Limitations note that NOTIFY behaviour and server logs were not available. The report does not call this an attack.

## Historical Background and Detailed Field Analysis

The SOA record comes from the first DNS specification. Its fields were designed for a world of manual zone edits and slow networks. Refresh, retry, and expire made sense when transfers were expensive. Today, NOTIFY and fast links have changed the practice, but the fields remain. Reading them is still useful because they show the operator's choices.

The mailbox field uses a dot where an email address would use an at sign. This is a historical encoding rule. A value of `hostmaster.example.com` represents `hostmaster@example.com`. Some operators use a mailbox that does not exist. That is a configuration choice. An investigator should not attempt delivery tests.

The minimum field has changed meaning over time. Older documents describe it as a default TTL for records without one. RFC 2308 redefined it for negative caching. Modern zones usually give every record an explicit TTL, so the old meaning rarely matters. When reading an old document, note this difference to avoid a wrong interpretation.

A serial number that looks like a date can be read as a hint. For example, a value shaped like year, month, day, and counter suggests the last edit. The hint is only as good as the operator's discipline. A zone can keep the same serial for months. Another zone can update the serial without changing anything. State the serial exactly and describe any date inference as an assessment.

## Evidence Table Example

| Server | Serial | Refresh | Retry | Expire | Minimum |
|---|---|---|---|---|---|
| First authoritative server | Observed | Observed | Observed | Observed | Observed |
| Second authoritative server | Observed | Observed | Observed | Observed | Observed |
| Recursive resolver view | Observed | Observed | Observed | Observed | Observed |

Fill the table from raw queries. Add the query time and the primary server name. Agreement across rows supports a finding about zone consistency. A differing serial is a finding about replication state.

## Limitations and Common Mistakes

- A serial number is a version counter, not a reliable timestamp.
- The mailbox is a published contact, not a verified identity.
- Timers show configuration, not current behaviour.
- A negative cache timer can delay the appearance of new names.
- Different authoritative serials indicate replication state, not intent.
- DNSSEC validation does not confirm that data is fresh.
- A zone can be valid with a single authoritative server.

The SOA record is small but dense. It describes the zone's identity, its version, and its replication policy. Read it before interpreting other records. A stale serial can explain why two authoritative servers disagree. A long negative cache timer can explain why a new name appears to be missing. Those explanations come from the record itself, not from guesswork. A version counter is still not a reliable calendar date, so keep any date inference clearly labelled.

## Related Notes

- [[NS-Records]] lists the servers that should share the serial.
- [[DNS-Records-Overview]] explains TTL and negative caching.
- [[DNSSEC-OSINT]] covers signed zones.
- [[Historical-DNS]] can show how a zone changed over time.
- [[DNS-Record-Analysis-Lab]] compares authoritative answers.

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 2308 — Negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308) — IETF, 1998. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-27.
- [ISC BIND 9 documentation hub](https://www.isc.org/bind/) — Internet Systems Consortium. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
