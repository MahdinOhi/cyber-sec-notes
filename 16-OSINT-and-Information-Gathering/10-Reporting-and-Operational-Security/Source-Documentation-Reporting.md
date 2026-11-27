---
title: Source Documentation in Reporting
aliases:
  - Source Documentation (Reporting)
  - Source Records for OSINT Reports
tags:
  - osint
  - reporting
  - sources
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Source Documentation in Reporting

> [!info]+ Key idea
>
> A source record is the smallest unit of proof in an OSINT report. It names where an item came from, when it was seen, who published it, and how much trust it deserves for the claim at hand.

This note explains how to document sources so a reader can check every statement. It builds on [[Source-Documentation]] and connects to [[Evidence-Records]], [[Source-Reliability-Reporting]], and [[URL-and-Timestamp-Records]]. All examples are synthetic or owned. No private person is involved.

Collection without documentation produces a pile of untraceable material. Documentation turns that material into evidence. The habit is simple but it must happen at the moment of observation.

## Fundamentals

### What a source is

A source is the origin of an item of information. It can be a web page, a registry, a certificate log, a DNS response, an archive capture, or a document. The source is not the tool you used to reach it. theHarvester, Amass, and SpiderFoot are relays. The underlying provider is the source. See [[theHarvester]], [[Amass-OSINT]], and [[SpiderFoot]].

This distinction matters because reliability belongs to the origin. A tool may present two providers side by side. If you record only the tool name, a reviewer cannot tell which provider supported a claim.

### What a source record contains

A source record is a structured note about one source observation. A practical record contains these fields.

- Source ID, a stable label such as SR-001.
- Source type, such as registry, search result, archive, or direct observation.
- Publisher or author, the organisation or person who created the material.
- Title or description, written exactly as found when possible.
- Location, usually a URL or a query description.
- Observed UTC, the time you saw it, with a time zone.
- Publication date, if the source states one.
- Claim, the specific statement the source supports.
- Reliability rating, tied to that claim.
- Collector, the tool or person that retrieved it.
- Digest, if a file was saved.

Not every field is available for every source. Write unknown instead of guessing. An honest unknown is better than an invented value.

### Why source documentation matters

A report makes claims. Each claim needs a chain that a reader can follow: claim, evidence record, source record, location, time. If any link is missing, the claim becomes an assertion.

Source documentation also supports verification. To check a claim, a reviewer needs the exact location and the time of observation, because pages change. A URL visited today may not show what it showed last month. See [[URL-and-Timestamp-Records]].

Finally, documentation supports correction. When a source is later found to be unreliable, you can find every claim that depended on it and revise the confidence. Without records, that cleanup is impossible.

### A small example

A researcher observes a public status page for a lab domain. The source record says: source ID SR-001, source type public website, publisher lab owner, URL of the page, observed UTC with zone, publication date not stated, claim "the lab service is described as available", reliability moderate because it is a self-description, collector browser, digest of saved page. That record is short and complete.

Notice what the record does not say. It does not say the service is actually available. It says the page describes it that way. That is a source claim, and the wording preserves the limit.

## Technical Internals

### Provenance chains

Provenance means the history of an item from origin to report. A clean chain has four links.

1. Origin. The publisher created the material at a stated time.
2. Retrieval. The investigator or tool obtained it at a stated time and location.
3. Record. The investigator wrote a source record and saved a copy with a digest.
4. Use. A finding cites the source record identifier.

A break in any link weakens the finding. A copied quotation with no URL breaks retrieval. A screenshot with no timestamp breaks the record. A finding with no source ID breaks use.

### First-hand versus second-hand sources

A first-hand source reports something it directly observed or published. A registry that records a domain registration is first-hand for that registration. A second-hand source repeats what another source said. A blog post quoting a registry is second-hand for the registration.

Prefer first-hand sources for factual claims. When you must use a second-hand source, trace it to the original and cite both. If the original cannot be found, lower the reliability. See [[Source-Reliability-Reporting]].

### URL and locator stability

A URL is a locator, not a permanent address. Pages move, query strings change, and content is personalised. Record the exact URL including query parameters, and record the final URL if the first one redirected. See [[URL-and-Timestamp-Records]].

Some sources have no URL. A DNS answer has a query and a response. A certificate log has an entry identifier. Write the locator in the form the source uses. A precise description is better than an approximate URL.

### Primary and derived artifacts

A primary artifact is what the source produced, such as the original page or the raw JSON response. A derived artifact is something you made from it, such as a parsed table or a screenshot with annotations. Keep both and label them. Hash both. A reviewer should be able to see the original and your transformation of it. See [[Hashing-Collected-Files]] and [[Screenshots-OSINT]].

### The documentation flow

```mermaid
flowchart TD
  A["Observe source"] --> B["Assign source ID"]
  B --> C["Record publisher and location"]
  C --> D["Record observed UTC"]
  D --> E["Write exact claim"]
  E --> F["Rate reliability for claim"]
  F --> G["Save original and digest"]
  G --> H["Cite source ID in finding"]
```

The flow ends with a citation in the finding. A source record that is never cited is unused material. A finding that cites no source is an assertion. Both are common mistakes.

## Verification and Analysis

### Rating reliability for a specific claim

Reliability is not a property of a source in general. It is a judgment about a source for a specific claim. A government registry is strong for registration facts and weak for an opinion about intent. A personal blog may be strong for first-hand experience and weak for statistics.

Use plain levels such as high, moderate, low, and unknown. Define them in the report. Ask four questions before assigning one.

1. Who created the material, and are they identified?
2. When was it created, and is that date stated?
3. Why was it created, and might that purpose distort it?
4. Can an independent source confirm the claim?

A source with no identified author and no date usually earns unknown or low. See [[Source-Reliability-Reporting]].

### Independence of sources

Two sources are independent when they do not draw from the same origin. Ten websites that copy one press release are one source. Two registries that license the same dataset are one source for the underlying fact. Record the upstream origin when you can find it. See [[Corroboration-Reporting]].

Independence is a key input to confidence. A single high-reliability source can support a finding with moderate confidence. Two independent moderate sources can raise it. One source repeated many times cannot. See [[Confidence-Assessment]].

### Handling conflict between sources

Sources disagree. When they do, do not hide the conflict. Record both records, note the exact point of disagreement, and look for a third source. Conflicts often reveal a difference in time, method, or definition. A DNS record may have changed between two observations. A registry may show data from a different date than a website.

Write the conflict into the report as a limitation if it remains unresolved. A documented conflict is a strength of the analysis, not a weakness.

### Classifying what the source gives you

A source record describes a statement. The statement still needs a class.

- An observed fact is what you directly saw, such as a response line with a timestamp.
- A source claim is what the source says, such as a page stating a service date.
- A corroborated finding is a claim supported by independent sources.
- An analytical assessment is your interpretation with a confidence level.
- An unverified assumption has no support and must stay out of findings.

The source record itself usually contains observed facts about retrieval and a source claim about the world. Keeping those apart is the core skill. See [[Evidence-Records]] and [[Findings-Writing]].

## Practical Implementation

### Create source records in Python

Objective: store source records in a fixed structure and export them as JSON.

Dependencies: Python 3.11 or newer, standard library only, no network access.

```python
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
import json

@dataclass(frozen=True)
class SourceRecord:
    source_id: str
    source_type: str
    publisher: str
    title: str
    url: str
    observed_utc: str
    publication_date: str
    claim: str
    reliability: str
    collector: str

    def to_json(self) -> str:
        return json.dumps(asdict(self), indent=2, sort_keys=True)

record = SourceRecord(
    source_id="SR-001",
    source_type="public website",
    publisher="Lab owner",
    title="Synthetic lab status page",
    url="https://osint-lab.example/status",
    observed_utc=datetime(2026, 11, 27, 12, 0, tzinfo=timezone.utc).isoformat(),
    publication_date="unknown",
    claim="The page describes the lab service as available",
    reliability="moderate",
    collector="research browser profile",
)
print(record.to_json())
```

Key functions: `dataclass(frozen=True)` prevents accidental edits after creation, `asdict` converts the record to a dictionary, and `isoformat` on an aware datetime writes an RFC 3339 style value. The URL uses the reserved `.example` domain, so no real request is implied.

Input: the literal values. Output: one JSON record. Code validation for this example is NOT_TESTED in this environment.

Common errors: writing a naive datetime without `timezone.utc`, and recording a tool name in `publisher` when the real publisher is known. Limit: the dataclass does not verify the URL or the claim. It records what you decided to write.

### Export many records to CSV

Objective: produce a table for the report appendix.

```python
import csv
from io import StringIO

records = [record]
buffer = StringIO()
writer = csv.DictWriter(buffer, fieldnames=list(asdict(record).keys()))
writer.writeheader()
for rec in records:
    writer.writerow(asdict(rec))
print(buffer.getvalue())
```

`DictWriter` uses the record keys as column names. A real script writes to a file, then hashes the file. The CSV is a view of the same records as the JSON. Do not maintain two separate sources of truth.

### Link a source record to a finding

```python
FINDINGS = [
    {"finding_id": "F-001", "text": "The lab page describes the service as available", "sources": ["SR-001"]},
]
for finding in FINDINGS:
    missing = [sid for sid in finding["sources"] if sid != "SR-001"]
    print(finding["finding_id"], "unresolved:", missing)
```

This small check finds findings that cite an unknown source ID. In a larger system, compare against the real registry. Limit: the example has one known source, so it catches only obvious errors.

## Advanced Practice

### Canonical URLs and link rot

Pages move and copies spread. A canonical URL is the address the publisher treats as the official one, often declared in the page head. Record both the requested URL and the final URL. When a page disappears, an archive capture can preserve it, but the capture has its own timestamp and its own source record. Cite the capture as a source, not as the original. See [[Internet-Archive]].

### Provenance graphs

Advanced reports model sources as a graph. Nodes are sources and claims. Edges mean "supports" or "copies from". A graph makes independent corroboration visible and reveals when many apparent sources collapse to one origin. It also shows which claims depend on a single weak source. A simple table is often enough for small work, but the graph idea improves large reports.

### Machine-generated and synthetic sources

Automated accounts, generated pages, and republished feeds can look like independent sources. Check whether the content is original. Look for identical wording, identical timestamps, and a common publisher. Assign low reliability when origin is unclear. This is especially important for reputation and social material. See [[False-Information-and-Disinformation]].

### Automation limits

Scripts can store records, export tables, and check citation links. They cannot decide whether a publisher is trustworthy for a claim. Storage formats change, so keep records in plain text or standard JSON rather than a proprietary export. See [[Tool-Maintenance-Status]].

### Operational security and privacy

Source records can contain personal data and can reveal the direction of an investigation. Store them with restricted access. Use a separate research identity for collection. Do not include more personal information than the question needs. Delete on schedule. See [[Investigator-OPSEC]], [[Account-Separation]], and [[Data-Retention-OSINT]].

### Enterprise self-audit

An organisation can apply this schema to its own public material. Each public page becomes a source record. Each statement about the organisation becomes a claim. The resulting catalogue supports future reports and shows which public claims are self-authored and which come from third parties.

### A worked source record for each source type

Different source types need slightly different fields. Seeing several records side by side makes the schema concrete.

A web page record holds the raw URL, the final URL after redirect, the publisher, a title, the observed UTC, the publication time if stated, the claim, and a reliability reason. If the page was saved, the file name and digest are added. The record says what the page states, not what is true. See [[URL-and-Timestamp-Records]].

A DNS record holds a locator description instead of a URL. It names the resolver used, the queried name, the record type, the response, and the observed UTC. The source is the resolver operator or the published zone data. The record class is an observed fact about the response. It does not claim ownership. See [[Evidence-Records]].

A certificate log record holds the log operator, an entry identifier, the host names in the entry, the stated issuance time, and the observed UTC. The claim is that a certificate was issued. It is not a claim that a host is live. See [[Certificate-Transparency]].

An archive capture record holds the archive operator, the capture URL, the capture time, and the observed UTC of the researcher's view. The capture time and the observed time are separate. The claim is what the captured page displayed at capture time. See [[Internet-Archive]].

A tool export record holds the tool name and version, the underlying source types, the output file name, the digest, and the observed UTC. The tool is recorded as a collector. The underlying provider is recorded as the source. This prevents a reviewer from treating a tool as an origin. See [[SpiderFoot]] and [[Tool-Maintenance-Status]].

After writing all five records, the analyst checks that each one has a source ID and that every finding cites one of those IDs. A record that no finding cites may still be useful as a considered source, but it should be marked as such in the appendix. See [[Report-Writing]].

These examples lead to a rule. The locator format changes with the source type, but the core fields do not. Every record needs an identity, a time, a claim, and a reliability reason. If any of those is missing, the record cannot support a finding. See [[Source-Reliability-Reporting]].

### Final review of the source register

Before writing findings, scan the source register for four things. Every record needs a source ID, a locator, an observed UTC, a claim, and a reliability reason. Every claim should be one statement, not a paragraph. Every reliability level should have a reason written by the analyst. Every record should say whether it is an origin or a relay.

Then compare the register with the question set. A question with no source record is a gap. A source record with no question may be context. Mark both cases so a reader knows the material was considered. Do not delete an unused record silently. See [[Research-Questions-Reporting]].

Finally, generate the appendix table from the register and hash the exported file. Do not edit the appendix by hand. A mismatch between the register and the report is a broken chain, and a reader who finds one will doubt the rest. See [[Report-Writing]] and [[Evidence-Records]].

## Common Mistakes

- Recording the tool name instead of the underlying source.
- Leaving out the observed UTC time.
- Writing a source claim as if it were a fact.
- Counting copies of one page as independent sources.
- Guessing a publication date when none is stated.
- Saving only a derived artifact and losing the original.
- Citing a source ID that does not exist in the registry.
- Storing records where the subject can infer the investigation.

## Key Takeaways

1. A source record names origin, location, time, claim, and reliability for one observation.
2. The underlying publisher, not the tool, is the source.
3. Reliability is judged for a specific claim, not for a source in general.
4. Keep the original artifact and a digest beside the record.
5. Every finding must cite a source ID that resolves to a real record.

## References

- [RFC 3339 — Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — IETF. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — csv](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [theHarvester project repository](https://github.com/laramies/theHarvester) — laramies. Accessed 2026-11-27.
