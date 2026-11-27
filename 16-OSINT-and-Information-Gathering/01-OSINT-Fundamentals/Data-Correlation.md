---
title: Data Correlation
aliases:
  - OSINT Correlation
  - Evidence Correlation
tags:
  - osint
  - fundamentals
  - analysis
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Data Correlation

> [!info]+ Key idea
>
> Correlation links separate observations that may describe the same entity or event. The goal is a supported relationship, not a match found by shape alone. False links are a constant risk.

This note explains how to combine observations without inventing relationships. Examples use synthetic records and an owned lab domain.

## Fundamentals

### Definition

Correlation is the process of finding relationships between data items. In OSINT, the items are usually observations from different sources: a name from a certificate, an address from DNS, a page from an archive.

Correlation does not prove identity. Two records that share a value may describe the same thing, or they may describe two different things that happen to share a value. The analyst writes the relationship with a confidence level.

### Entity resolution

Entity resolution asks whether two records refer to the same real-world object. A domain name is a strong identifier when it matches exactly. An address is weak, because hosting providers reuse it. A person's name is very weak and should not be used as a join key in this domain's exercises.

Use layered identifiers. Strong: exact domain name from an authoritative source. Medium: exact IP address with a time. Weak: shared page text, shared style, or a common name.

### Why correlation matters

Single sources answer small questions. A certificate says a name was certified. DNS says where a name points now. An archive says what a page said. Correlation joins them into a profile that answers a bigger question. Without correlation, the report is a list of disconnected facts.

### A small example

Certificate source: name `osint-lab.example` appears. DNS source: the same name maps to a lab address on the same date. Archive source: a page at that name describes a lab service. Correlation produces one finding: "One public lab name appears in three source types on the checked date." Confidence is moderate to high because the identifier is exact and sources are independent.

No person is identified. No private data is used. The relationship is about a system.

## Technical Internals

### Correlation methods

- Exact match: a value is identical, such as a domain string.
- Normalised match: differences in case, trailing dots, or trailing slashes are removed before comparison.
- Temporal match: two observations overlap in time.
- Context match: two records share a mechanism, such as the same certificate authority.
- Pattern match: values share a structure, which is a weak lead only.

Normalisation must be recorded. Changing `WWW.Example.com.` to `www.example.com` is useful, but the report should say that it happened.

### The correlation diagram

```mermaid
flowchart TD
  A["Observation from source one"] --> K["Normalise identifiers"]
  B["Observation from source two"] --> K
  K --> M{"Values agree"}
  M -->|No| N["Record as separate items"]
  M -->|Yes| T{"Times compatible"}
  T -->|No| N
  T -->|Yes| I{"Sources independent"}
  I -->|No| W["Record as related not corroborated"]
  I -->|Yes| C["Create correlated finding"]
```

The diagram adds two gates that beginners skip: time compatibility and source independence. A name that matched in 2021 and 2026 is not a current correlation. Two pages copied from one notice are not independent.

### The correlation table

The main artefact is a table.

| Finding ID | Claim | Source one | Source two | Link type | Confidence |
|---|---|---|---|---|---|
| F-001 | Lab name is public | Certificate log | Public DNS | Exact name | High |
| F-002 | Lab page described a service | Archive snapshot | Official page | Exact URL | Moderate |

Add columns for observation dates and normalisation notes when space allows. A table without dates is hard to review.

### Link strength

- Strong link: exact authoritative identifier, compatible times, independent sources.
- Moderate link: exact identifier, one source indirect, or small time gap.
- Weak link: normalised identifier only, or shared hosting context.
- No link: values differ or times conflict.

Write the link strength beside the finding. It prevents a reader from treating a weak link as proof.

### Shared infrastructure traps

Many false links come from shared infrastructure. A content delivery network serves thousands of sites from one address. A hosting provider registers many domains through one registrar. A cloud load balancer answers for unrelated services. Shared infrastructure is context, not identity.

## Verification and Analysis

### Corroboration versus correlation

Corroboration means sources agree on the same claim. Correlation means records are linked. They overlap but are not the same. Two records can be correlated because they share an address while making different claims. Two sources can corroborate a claim through different identifiers.

Keep both fields: link type for correlation, independent support for corroboration.

### False links

Common false links:

- Same address, different service on shared hosting.
- Same name, different domain suffix.
- Same page text copied by many sites.
- Same timestamp because both records were generated by an automated system.
- Same registrant name used by a reseller for many clients.

Ask what else could produce the match before writing a relationship.

### Disagreement as a finding

If sources disagree, record the disagreement. A DNS answer that points to a new address while a certificate still lists an old name may show a migration in progress. Do not delete the old record to make the table tidy. Disagreement often carries more information than agreement.

### Confidence after correlation

Confidence rises when identifiers are strong, times align, and sources are independent. It falls when links rest on shared infrastructure or normalised values. State the reason for the rating in one line. See [[Confidence-Levels]].

## Practical Implementation

### A correlation helper in Python

Objective: group observations by a normalised key and report which groups have independent sources.

Dependencies: Python 3.11 or newer, standard library only. No network access. Synthetic data.

```python
from dataclasses import dataclass
from collections import defaultdict

def normalise_name(value: str) -> str:
    return value.strip().lower().rstrip(".")

@dataclass(frozen=True)
class Observation:
    obs_id: str
    name: str
    upstream: str
    observed_day: str

records = [
    Observation("O-001", "OSINT-lab.example.", "cert-log", "2026-11-27"),
    Observation("O-002", "osint-lab.example", "dns", "2026-11-27"),
    Observation("O-003", "osint-lab.example", "dns-cache", "2026-11-27"),
]

groups = defaultdict(list)
for record in records:
    groups[normalise_name(record.name)].append(record)

for name, items in groups.items():
    upstreams = {item.upstream for item in items}
    days = {item.observed_day for item in items}
    strength = "strong" if len(upstreams) >= 2 and len(days) == 1 else "weak"
    print(f"{name}: {len(items)} observations, strength={strength}")
```

Key functions: `normalise_name` removes case and trailing dot differences. `defaultdict` groups records by the normalised key. The strength rule counts distinct upstreams, so cached copies of one DNS answer remain one source.

Expected output: one line for `osint-lab.example` with three observations. Because `dns` and `dns-cache` are different upstream labels in this synthetic set, the rule prints `strong`. In real data those might share an upstream, which is why upstream labels must be checked by hand. Output is illustrative; code validation is NOT_TESTED.

Common errors: normalising so aggressively that different domains merge. Limits: the script cannot detect a shared upstream that uses two labels, and it cannot judge whether the match is meaningful.

### Correlation note in text

```text
Finding: F-001
Claim: One lab name appears in two public source types
Source one: certificate log, observed 2026-11-27T09:30Z
Source two: public DNS answer, observed 2026-11-27T10:00Z
Normalisation: trailing dot removed, case folded
Link: exact name, same day, independent upstreams
Alternative: DNS answer cached from an older certificate-backed name
Confidence: high for publication, not for current operation
```

Explain the fields: Normalisation records every change to the raw value. Alternative keeps a plausible rival explanation visible. Confidence states what the finding does and does not cover.

## Advanced Practice

### Multi-source workflows

Advanced work correlates four or more source types. Use a staged approach. First join on strong identifiers. Then add weaker context records as annotations, not as proof. Keep a separate list of unmatched items, because they often reveal gaps in coverage.

### Automation limits

Scripts are good at exact joins and bad at meaning. A script will happily join two records that share a hosting address. Add a manual review step for every strong-sounding finding created automatically. Record which links were machine-made and which were reviewed.

### OPSEC and privacy

Do not use personal names or personal identifiers as correlation keys in this domain. Keep correlation tables inside the authorised team. Source pages may contain personal data; exclude it from the table and note the exclusion. A correlation about a person is outside the scope of these exercises.

### Enterprise self-audit

An organisation can correlate its own public records with its internal inventory. Public names that have no internal owner are exposure findings. Internal names that appear in public logs without approval may show misconfiguration. This is a strong defensive exercise and needs no third-party contact.

### Research findings

Record linkage research shows that false match rates rise quickly when keys are weak and large datasets are joined. The practical lesson is to prefer few high-quality keys over many weak ones. In OSINT, an exact domain string from an authoritative source is worth more than ten fuzzy matches.

## Common Mistakes

- Joining on shared addresses without noting shared hosting.
- Counting cached copies as independent sources.
- Ignoring time gaps between observations.
- Normalising values without recording the change.
- Treating a correlated record as an identified entity.
- Dropping disagreeing records from the table.

## Key Takeaways

1. Correlation links records; it does not prove identity.
2. Apply gates for time compatibility and source independence.
3. Keep a table with link type and confidence.
4. Shared infrastructure is a common false-link source.
5. Record disagreements instead of hiding them.

## Correlating Five Synthetic Records

This walkthrough correlates five invented records about the lab domain. It shows how a strong link is built and how a plausible link is rejected. No live source is used.

### The records

| ID | Name value | Upstream | Day | Claim |
|---|---|---|---|---|
| O-001 | `osint-lab.example.` | certificate log | 2026-11-27 | name was certified |
| O-002 | `OSINT-LAB.EXAMPLE` | public DNS | 2026-11-27 | name resolved to an address |
| O-003 | `osint-lab.example` | dns cache | 2026-11-27 | same answer as O-002 |
| O-004 | `osint-lab.example` | web archive | 2026-05-04 | a page described the lab |
| O-005 | `osint-lab.example.net` | certificate log | 2026-11-27 | a different name was certified |

### Step one: normalise without destroying

Normalise O-001 and O-002 for comparison. Remove the trailing dot from O-001 and fold case in O-002. Record the exact original values before the change. Write the rule: "trailing dot removed; ASCII case folded." Never overwrite the raw field. O-005 must not be normalised into a match, because the suffix differs. A normalisation rule that removes the suffix would merge two different names.

### Step two: apply the time gate

O-004 is from May. The others are from November. O-004 can correlate with a historical question, but it cannot confirm a current claim. Put it in a separate row with the label "historical context". If the requirement is about 2026-11-27, O-004 is not a corroborating record for that date.

### Step three: apply the independence gate

O-002 and O-003 carry the same answer. The cache is derived from the DNS answer. Mark them as one upstream family. They are not two independent confirmations. This is the most common false correlation in a small dataset.

### Step four: compare claims, not just values

O-001 says a name was certified. O-002 says the name resolved. They share an identifier but make different claims. They correlate as records about the same name; they do not corroborate the same claim. A third record that repeats "the name resolved" from a separate resolver would corroborate O-002.

### Step five: write the correlation table

| Finding | Linked records | Link type | Strength | Note |
|---|---|---|---|---|
| F-001 | O-001, O-002 | exact name after normalisation | moderate | different claims, independent upstreams |
| F-002 | O-002, O-003 | cache relationship | weak | one upstream family |
| F-003 | O-004 | historical only | weak | different month |
| F-004 | O-005 | no link | none | different suffix |

The table shows that only F-001 has a useful link. Even that link is moderate, because the records make different claims. Calling it strong would overstate the evidence.

### Step six: choose confidence per finding

F-001 supports "the same lab name appeared in two public source types on 2026-11-27" with moderate confidence. It does not support "the service was active". F-002 supports nothing beyond "a cache repeated an answer". F-003 supports a statement about May only. F-004 is a separate item.

### Step seven: record alternatives

For F-001, an alternative is that DNS was populated from a certificate-backed configuration, so the two records may not be fully independent in origin even though the mechanisms differ. Write that line. It keeps the rating honest.

### Step eight: store the normalisation rule

Save the rule with the findings. A reader who does not know that a trailing dot was removed cannot reproduce the link. Small transformations are part of the method, not hidden cleanup.

## Questions Beginners Ask

Does a shared name prove a shared owner? No. It proves the same string appeared. Ownership needs authority and corroboration.

Can I join records on an address? Only with caution. Hosting and content delivery reuse addresses. Treat address matches as weak context.

Why separate correlation from corroboration? Correlation links records. Corroboration supports one claim. A pair can do one without the other.

Should I delete records that do not match? No. Keep them in a separate list. Unmatched items reveal gaps and prevent cherry-picking.

Is normalisation dangerous? Only when it is unrecorded or too broad. Keep raw values and write the rule.

How do I spot a shared upstream? Read the source description and look for credits, imports, or mirrors. Two pages with identical unusual wording often share one origin.

Can automation do this? It can group by exact keys and compute similarity. It cannot decide whether a link is meaningful. Keep a review step.

## Practice Exercises

1. Normalise five invented name values and list the rules you applied. Keep the raw values in a second column.
2. Build a correlation table for four records where two share an upstream. Mark link strength and explain one alternative.
3. Write one finding that uses correlation but not corroboration, and one that uses both.

Use invented values only. Do not collect live records.

## Correlation Errors to Recognise

This section describes five errors in more detail than the short list in the Fundamentals section. Each error appears often in small investigations.

The shared-address error. Three domains resolve to one address and the researcher concludes they belong to one operator. The address belongs to a hosting provider. A better finding is that the domains shared an address on that date. Ownership needs different evidence.

The case-error. A domain string is compared without folding case, so two records look different. The opposite error is worse: folding case on a system where case matters. In DNS names, case is not significant, so folding is safe. In other identifiers it may not be. Write the rule and its scope.

The time-collapse error. A record from 2024 and a record from 2026 are joined because the values match. The join is correct at the value level and misleading at the claim level. Add a time column and state whether the records describe the same period.

The copy-as-source error. Two pages with identical wording are treated as independent. The upstream field reveals one original. Mark the second as related.

The meaning-shift error. One source says a name was certified; another says it resolved. The researcher writes that both "show the service". That is a claim neither source makes. Keep the claims separate and write correlation at the level of the identifier only.

### A Review Habit

Read the correlation table without reading the conclusion. For each row, ask what evidence created the link and what claim the link supports. If you cannot answer both in one sentence, the row is not ready. Then read the conclusion and check that it uses only rows that passed.

This habit catches most false links. It takes a few minutes and is cheaper than rewriting a report after review. It also makes the work easier for a second person to check, because the table carries the reasoning rather than leaving it in the writer's head.

### Recording Unmatched Items

Keep a short list of records that did not match anything. A record may be unmatched because the identifier differs, the date differs, or the claim differs. The list prevents the researcher from quietly dropping inconvenient data. It may also reveal a new question: several unmatched names from one source can point to a part of the topic that was not planned.

## Correlation and Memory

Correlation tables are useful because they hold relationships outside the writer's memory. A researcher who remembers that two records "look related" cannot explain why. A table with a link type and a date can. Write the link when you see it, not when you write the report.

A table also makes disagreement visible. Two records that do not join stay on separate rows. That is better than forcing a join to keep the table tidy. A tidy table with a false link is a misleading artefact.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — collections](https://docs.python.org/3/library/collections.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
