---
title: Introduction to OSINT
aliases:
  - OSINT Basics
  - Open-Source Intelligence Introduction
tags:
  - osint
  - fundamentals
  - introduction
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Introduction to OSINT

> [!info]+ Key idea
>
> Open-Source Intelligence, or OSINT, is intelligence produced from information that anyone can lawfully obtain. The value comes from verifying and analysing that information, not from collecting more of it.

This note defines OSINT, explains why it matters, and gives a first look at the workflow. It uses only synthetic and public examples. It does not ask the reader to investigate private people.

## Fundamentals

### Definition

Open-Source Intelligence is a process. A researcher identifies a question, collects information from lawful public sources, records where each item came from, verifies it, combines it with other items, and writes a supported conclusion.

The phrase has three parts. "Open" means the source is available to the general public. "Source" means the origin of an item, such as a web page, a registry, or a public document. "Intelligence" means a conclusion that answers a question and can be defended with evidence.

A public web page is not intelligence by itself. A screenshot is not intelligence by itself. Intelligence appears only after a person interprets the material and states what it means with a stated level of confidence.

### What "public" does and does not mean

Public means accessible without a private agreement or a special credential. A corporate press release is public. A DNS record is public. A public social media post is public. A login-protected area is not public, even if many people have an account.

Public does not mean free of rules. A page may be public but still protected by copyright. A service may be public but limit automated access through its terms of service. A fact may be public but still be private information about a person. The researcher must respect all three ideas at once.

> [!warning]+ Boundary
>
> Never use OSINT methods to harass, stalk, doxx, impersonate, or locate private individuals. Never collect credentials, private documents, or data from systems without authorisation. Use public, synthetic, owned, or explicitly authorised material only.

### Why OSINT matters

OSINT matters because many real questions can be answered without touching a target system. A security team can learn which subdomains a company publishes through certificates. A journalist can confirm a public claim against two independent sources. A student can audit a domain they own and see what search engines expose.

The discipline is also cheap and fast compared with other collection methods. It uses material that already exists. It leaves little trace when done passively. It can be repeated, which makes findings easy to check.

The discipline also has strict limits. Public information is incomplete. It can be old, wrong, or deliberately planted. A finding based on one unverified page is weak. Good OSINT is careful, not clever.

### Core terminology

| Term | Plain meaning |
|---|---|
| Data | Raw values such as a name, a number, or a timestamp. |
| Information | Data placed in context, such as a record with a date and a source. |
| Intelligence | A conclusion that answers a question and is supported by evidence. |
| Source | The place an item came from, with a location and a time of observation. |
| Claim | A statement made by a source. A claim is not automatically a fact. |
| Observation | Something the researcher directly saw, such as a response from a public service. |
| Corroboration | Independent support for the same claim from another source. |
| Confidence | The stated strength of a conclusion, based on source quality and corroboration. |

### A simple, safe example

Imagine a lab domain named `osint-lab.example`. The `.example` suffix is reserved for documentation and testing, so it is safe to use in examples.

A researcher asks: "Which public host names appear for this lab domain?" The researcher checks public certificate records and public DNS records. Each result is written down with the time of observation. Two records agree on one host name. The researcher writes: "One host name appears in both sources; confidence moderate." That is a small but complete OSINT result.

Notice what did not happen. The researcher did not scan a network, guess a password, or read a private message. The researcher observed public records and reported exactly what was seen.

## Technical Internals

### How public information becomes findable

Public information reaches a researcher through several mechanisms.

- Search engines crawl pages and store an index of terms and links. Part of Module 2 and Module 3 covers this. Use path text `02-Google-Dorking/` and `03-Search-Engine-OSINT/` for that material.
- Archives copy pages at points in time. The Internet Archive is the best known example.
- Registration databases publish domain and network ownership data. RDAP is the modern protocol. See RFC 7484.
- The Domain Name System publishes mappings between names and addresses. See RFC 1035.
- Certificate Transparency logs record certificates issued by public certificate authorities.
- File metadata can travel with an image. ExifTool reads that metadata.

Each mechanism has its own bias. A search engine shows only indexed pages. An archive shows only pages someone captured. A registry shows registered data, which may be redacted. A certificate log shows issued certificates, not live hosts. Knowing the mechanism tells the researcher what a result can and cannot prove.

### The OSINT lifecycle

The lifecycle is the backbone of every later module. It is not a straight line. A researcher often returns to an earlier step when a new question appears.

```mermaid
flowchart TD
  A["Define research question"] --> B["Plan collection"]
  B --> C["Collect from public sources"]
  C --> D["Record source and timestamp"]
  D --> E["Verify source reliability"]
  E --> F["Correlate with other sources"]
  F --> G["Assess confidence"]
  G --> H["Write findings and limitations"]
  H --> I["Archive evidence"]
```

The diagram has nine steps. The first two set direction. The next three gather and record material. The middle two test and combine it. The last two produce a report and preserve the evidence. Skipping the recording step is the most common failure, because a finding without a source record cannot be checked later.

### Collecting information and producing intelligence

Collection answers "what did I see?" Analysis answers "what does it mean?" The two activities need different habits.

Collection needs completeness and accuracy. The researcher writes the exact URL, the exact time, and the exact wording. Analysis needs caution and alternatives. The researcher asks what else could explain the observation, and how strong the conclusion really is.

A common beginner mistake is to treat a pile of collected pages as a finished report. It is not. A pile of pages is evidence notes. Intelligence requires a question, a judgment, and limits.

### Passive and active contact

Passive collection reads material that someone else published or recorded. It normally leaves no direct trace on a target. Active contact sends a request to a system that belongs to the subject of the investigation, such as opening a web page hosted by that subject.

Both can be lawful. Both can also cross a line if the researcher ignores scope. See [[Passive-and-Active-Reconnaissance]] for the decision process, and [[Legal-and-Ethical-Boundaries]] for the rules.

## Verification and Analysis

### Separate four kinds of statement

A careful report labels each statement.

1. An observed fact: "The public DNS record returned address A on this date."
2. A source claim: "The article says the service started in 2020."
3. A corroborated finding: "Two independent registries list the same organisation."
4. An analytical assessment: "The service is likely operated by the same team."

These labels matter. A source claim may be false. A corroborated finding may still be incomplete. An assessment is a judgment, not a measurement.

### Source reliability

Reliability describes how much trust a source deserves for a specific claim. A government registry is strong for registration facts and weak for opinions. A personal blog may be strong for first-hand experience and weak for statistics.

Ask four questions about every source. Who created it? When was it created? Why was it created? Can another source confirm it? The answers produce a simple rating such as high, moderate, or low. [[Source-Reliability]] gives a full scale.

### Corroboration and false positives

Corroboration means that independent sources support the same claim. Independent is the key word. Ten copies of the same press release are one source, not ten.

False positives happen when a researcher reads too much into a match. A shared name does not prove shared identity. A matching address does not prove shared ownership, because hosting providers reuse addresses. A reputation flag is an indicator, not proof of malicious activity. [[Information-Verification]] and [[Data-Correlation]] cover these problems in depth.

### Confidence

Confidence states how sure the researcher is. Use plain words such as low, moderate, and high. Define them in the report so the reader knows what they mean. Avoid false precision: "85 percent certain" is rarely defensible without a model and data.

Confidence depends on three things: source quality, independence of corroboration, and the presence of reasonable alternatives. Good analysis looks for alternatives and explains why they were rejected. [[Confidence-Levels]] develops a consistent scale.

## Practical Implementation

### A minimal source record in Python

Objective: create a small, repeatable record for one observed item and compute a hash so the record can be checked later.

Dependencies: Python 3.11 or newer from the standard library. No installation is needed. The example uses synthetic data only and contacts no network service.

```python
from dataclasses import dataclass
from datetime import datetime, timezone
import hashlib
import json

@dataclass(frozen=True)
class SourceRecord:
    source_id: str
    url: str
    title: str
    observed_utc: str
    source_type: str
    reliability: str
    claim: str

    def to_json(self) -> str:
        return json.dumps(self.__dict__, sort_keys=True)

    def digest(self) -> str:
        return hashlib.sha256(self.to_json().encode("utf-8")).hexdigest()

record = SourceRecord(
    source_id="SR-001",
    url="https://osint-lab.example/status",
    title="Synthetic lab status page",
    observed_utc=datetime(2026, 11, 27, 12, 0, tzinfo=timezone.utc).isoformat(),
    source_type="public website",
    reliability="moderate",
    claim="The lab service is described as available",
)

print(record.to_json())
print(record.digest())
```

Key functions: `dataclass` stores the fields in a fixed structure. `json.dumps` with `sort_keys=True` makes the output stable, so the same record always produces the same text. `hashlib.sha256` turns that text into a short fixed-length value. A change to any field changes the value, which helps detect accidental edits.

Input: the literal values in the constructor. Output: one JSON line and one hexadecimal digest. The digest shown in a report must come from an actual run; do not invent it. Code validation for this example is NOT_TESTED in this environment.

Common errors: forgetting `tzinfo=timezone.utc` produces a timestamp without a zone, which makes comparison harder. Including a live URL in a record does not by itself collect private data, but the record must not contain personal information. Limits: this record does not verify the URL, does not fetch the page, and does not prove that the claim is true. It only records what the researcher decided to write down. See [[Source-Documentation]] for a fuller schema and [[Evidence-Preservation-OSINT]] for hashing files.

### A first command-line observation

Objective: look at response headers from a page that the reader owns or that is explicitly in scope.

Dependencies: `curl` on Linux, macOS, or Windows. No installation guide is given here because packages differ by platform.

```bash
curl -sS -I https://example.com/
```

The `-sS` flags keep progress output quiet but still show errors. The `-I` flag requests headers only. The expected result is a short block of header lines such as status code and content type. Interpreting those lines belongs in later modules. Do not point this command at systems outside scope, and do not repeat it rapidly.

## Advanced Practice

### Automation limits

Scripts help with volume, but they do not replace judgment. Search engines change their results, block automated queries, and personalise output. Archives have gaps. Registries redact fields. A script that records results today may produce different results tomorrow.

Respect rate limits, `robots.txt`, and service terms. Prefer official application programming interfaces when they exist. Keep one request at a time unless a service documents a higher limit. Log every request so the collection can be reviewed.

### Multi-source workflows

Advanced work uses several source types for one question. A domain investigation may combine registration data, DNS, certificates, and an archive. Each source answers a different part of the question. The researcher then writes a table that shows which source supports which claim. Disagreement between sources is a result, not a problem to hide.

### Operational security and privacy

A researcher's own traces can reveal the direction of an investigation. Use a dedicated browser profile and keep research accounts separate from personal accounts. Do not impersonate someone to gain access. Do not collect more personal data than the question requires. Store records with limited access and delete them on schedule. [[Operational-Security-OSINT]] and [[Privacy-Protection-OSINT]] cover these habits.

### Enterprise self-audit

The safest practice target is a system you own. An organisation can list the public facts about its own domain, check whether old pages are archived, and review what a search engine exposes. This is defensive OSINT. It finds exposure before someone else does and it needs no permission beyond normal system ownership.

### Professional habits

Write the question before collecting anything. Record the source at the moment of observation. Label claims and assessments separately. State limitations even when they weaken the conclusion. Keep a copy of the original material. These habits make work repeatable and honest.

## Common Mistakes

- Collecting first and asking a question later.
- Treating one source as proof.
- Treating copies of one source as independent corroboration.
- Reporting a reputation flag as malicious activity.
- Ignoring the date of a page or record.
- Investigating private individuals "for practice".
- Omitting limitations because they make the report look weak.

## Key Takeaways

1. OSINT is intelligence from lawfully available public sources.
2. Collection and analysis are different jobs; both are required.
3. Record every source and time of observation.
4. Verify reliability, corroborate independently, and state confidence.
5. Work only inside public, synthetic, owned, or authorised scope.

## Worked Walkthrough of a Small Task

This section follows one complete task from start to finish. The target is the documentation domain `osint-lab.example`. The domain is used as a label only. No request is sent to it.

Step one is the question. Write one sentence: "Which public host names appear for the lab domain on 2026-11-27?" The sentence names the subject, the attribute, and the date. It does not assume an answer. It does not mention a person.

Step two is the boundary. Write two lines below the question. "Sources: public certificate records and public DNS records." "Excluded: direct requests to the domain, accounts, personal data, credential searches." These lines stay in the project folder so every later action can be compared with them.

Step three is the source list. Choose two source types that can answer the question. A certificate log lists names that a certificate authority certified. A public DNS answer lists a name-to-address mapping. Neither one contacts the domain owner. Neither one proves that a service is running.

Step four is observation. Read one source at a time. Write down the exact value you saw, the source reference, and the time in UTC. Do not tidy the value while recording it. If the name ends with a dot, keep the dot. Normalisation belongs later, in a separate field.

Step five is the source record. A minimal record has eight fields: an identifier, the source reference, the source type, the observation time, the observer, the tool, the exact claim, and the scope reference.

| Field | Example value |
|---|---|
| source_id | `SR-001` |
| url | certificate log query for `osint-lab.example` |
| source_type | public certificate record |
| observed_utc | `2026-11-27T09:30:00+00:00` |
| observer | `lab-student` |
| tool | research browser profile |
| claim | one synthetic lab name was listed |
| scope_reference | owned lab domain |

The second record gets identifier `SR-002` and the same structure with a DNS source type. The two records must not share an identifier. A reused identifier destroys the trace.

Step six is reliability. Ask who published each record and whether it is original. A certificate log is original for issuance. A DNS answer is original for the mapping it returned. Both carry a date. Rate them high for the narrow claim each supports.

Step seven is correlation. Compare the exact names. If they differ only by a trailing dot or letter case, record the raw values and write a separate normalised value. State the rule you used. Do not silently change the evidence.

Step eight is confidence. Two independent source types agree on one exact name and the same date. Confidence is high for publication. It is unknown for current operation because no active check was authorised.

Step nine is the report. Write the answer first. Put the evidence identifiers next to it. Add one limitation sentence. Add one alternative explanation, such as a name certified for planned future use.

Step ten is archiving. Store the two records and the report together. If a file was captured, compute a hash and put it in the index. Record the deletion date. Delete after the agreed period and log the deletion.

The whole task fits in one short note. Its value does not come from length. It comes from the fact that every sentence in the report can be traced back to a record made at the moment of observation.

## Questions Beginners Ask

Is a screenshot enough on its own? No. A screenshot shows what a browser displayed at one moment. Keep the URL, the time, the tool, and the source reference beside it. Without those fields the image is hard to interpret.

Is a public page free to copy? Not necessarily. Reading a public page is different from storing it and different again from republishing it. Check copyright and terms. When in doubt, quote the smallest useful part and attribute the source.

Does a search result prove anything? It proves that a search provider returned a link at that time. It does not prove the page is current, accurate, or independent. Open the source and check its date.

Why not collect everything first? Collection without a question creates noise and raises privacy risk. It also wastes time. A written question tells you what to stop collecting.

Can I investigate a person who seems suspicious? Not with these methods. These exercises concern systems, domains, and public records about organisations. If a real person has harmed you, use the proper reporting channel instead of OSINT.

What tool should I learn first? Learn the lifecycle first. Tools change; the need for a question, a source record, verification, and a limitation does not.

Does high confidence mean the finding is important? No. Confidence describes evidence strength. Importance describes consequences. Keep them in separate columns.

Why record the observation time in UTC? Local times are ambiguous, especially across dates and time zones. UTC gives every reviewer the same reference point.

## Practice Exercises

1. Write three versions of a question about the lab domain: one broad, one loaded, and one that is specific, neutral, and dated. Explain what is wrong with the first two in two sentences each.
2. Take five invented observations. Label each as an observed fact, a source claim, a corroborated finding, or an analytical assessment. Give one reason per label.
3. Write a report paragraph with one finding, one evidence identifier, one confidence rating, one limitation, and one alternative explanation. Then ask a partner to identify each part. If they cannot, rewrite the paragraph.

Do not collect live material for these exercises. Invent the values and label them as synthetic.

## References

- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [ICANN](https://www.icann.org/) — ICANN. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [ExifTool](https://exiftool.org/) — Phil Harvey. Accessed 2026-11-27.
