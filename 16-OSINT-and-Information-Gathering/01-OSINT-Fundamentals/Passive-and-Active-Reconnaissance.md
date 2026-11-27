---
title: Passive and Active Reconnaissance
aliases:
  - Passive Reconnaissance
  - Active Reconnaissance
tags:
  - osint
  - fundamentals
  - scope
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Passive and Active Reconnaissance

> [!info]+ Key idea
>
> Passive reconnaissance reads material that already exists. Active reconnaissance sends a request to a system related to the subject. The difference is whether the target can observe the researcher.

This note explains both modes and the boundary between them. It frames active steps as authorised checks on systems the reader owns or is allowed to test. It never suggests contacting private individuals or third-party systems.

## Fundamentals

### Definitions

Reconnaissance is the collection of information about a subject. In this domain the subject is usually a domain, a network, or an organisation, not a person.

Passive reconnaissance uses sources that hold information without the subject seeing the researcher. Archives, public registration data, certificate logs, search results, and published documents are passive sources. The researcher reads them. The subject is not contacted.

Active reconnaissance sends traffic to a system. Opening a web page hosted by the subject, querying its public name service, or testing its published service are active steps. The subject may log the request.

### The trace question

Ask one question before every action: can the subject see a request from me? If the answer is no, the action is passive. If the answer is yes, it is active. This test is more reliable than labels on tools.

Some sources blur the line. A search engine query is passive with respect to the subject, but the search engine records the query. A public archive query is passive with respect to the subject, but the archive may log the reader. Passive does not mean invisible. It means the subject is not directly contacted.

### Why the difference matters

Passive work is safer and repeatable. It can be done without a formal test window. Active work can produce fresher answers, but it may reveal the direction of an investigation and it needs authorisation.

A good sequence uses passive work first. Passive results narrow the question so that active work, if needed, is small and focused. This saves time and reduces risk.

### Examples in an owned lab

Passive examples for `osint-lab.example`:

- Read a public certificate log entry for the domain.
- Read a public DNS record through a third-party resolver.
- Read an archived copy of a public page.

Active examples for the same owned domain:

- Open a page served by the lab host.
- Query the lab's own authoritative name server directly.
- Check a published service from a test machine.

All of these are acceptable for a domain the reader owns. None would be acceptable against a third party without permission.

> [!warning]+ Boundary
>
> Do not send active requests to systems you do not own or do not have written permission to test. Do not use active steps to find credentials, private documents, or vulnerable third-party systems.

## Technical Internals

### The decision path

```mermaid
flowchart TD
  Q["Need a fresh observation"] --> A{"Is the source third-party public data"}
  A -->|Yes| P["Use passive collection"]
  A -->|No| B{"Do I own or have authorisation for the target"}
  B -->|No| X["Stop and record the gap"]
  B -->|Yes| C["Define active scope and time window"]
  C --> D["Send minimal request"]
  D --> E["Record request time and response"]
  P --> E
```

The first branch checks for a third-party public source. If one exists, use it. The second branch checks authorisation. If there is no authorisation, stop and record a gap. Stopping is a valid outcome.

### How passive sources work

- Search engines keep an index built by crawlers. A query reads the index, not the target.
- Archives store snapshots captured at earlier times. Reading a snapshot does not contact the current site.
- Registration databases publish data submitted by registrars. Reading it does not contact the registrant.
- Certificate logs store certificates submitted by certificate authorities. Reading a log does not contact a host.
- DNS resolvers answer from cached or authoritative data. Using a public resolver does not contact the subject's name server directly.

Each source has a delay. Indexes take time to update. Archives have gaps. Registration data may be redacted. Certificate logs show issuance, not current operation. Cached DNS may be old. Freshness is the main reason a researcher considers an active step.

### How active steps appear to a target

A request carries a source address, a time, and often a user agent string. A web server may log all three. A name server may log the query. Repeated or unusual requests stand out.

This is why active steps need a scope and a time window. The owner of an authorised system should know what will happen and when. A short, documented check is professional. A long, unexplained series of requests is not.

### Passive traces

Passive work also leaves traces. A search engine records the query. An archive records access. A certificate log service records lookups. Use a dedicated research profile and keep research accounts separate from personal accounts. The goal is not secrecy. The goal is clean separation so that a research activity cannot be linked to a personal identity by accident.

## Verification and Analysis

### What each mode can prove

Passive evidence is often good for history and ownership records. It is weaker for current status. Active evidence is good for current status on an authorised system. It says nothing about the past.

When the two disagree, do not assume the active result is right. A passive record may be stale, or the active request may have reached a different system, such as a load balancer or a content delivery network. Record both and explain the difference.

### False assumptions

- A DNS answer does not prove that the host is live.
- A certificate does not prove that a service is running.
- An archived page does not prove that the page still exists.
- A search result does not prove that a page is current.
- A direct response does not prove who operates the service.

Write these limits in the report. They are not caveats to hide; they are part of the result.

### Decision records

Record every decision to stay passive or go active. Include the reason and the authorisation reference. If no authorisation exists, write "gap: active check not authorised". This turns a boundary into documented analytic limits.

### Correlation across modes

Use a simple table with a row per observation and columns for mode, source, time, claim, and confidence. Passive and active rows can sit side by side. Confidence should reflect the mode's limits. A current active observation of an owned host can be high confidence for "the host answered". It cannot be high confidence for "this is the only host".

## Practical Implementation

### Passive observation log in Python

Objective: record passive observations with a mode label and a freshness note.

Dependencies: Python 3.11 or newer, standard library only. No network calls. Synthetic data.

```python
from dataclasses import dataclass
from datetime import datetime, timezone

@dataclass(frozen=True)
class Observation:
    obs_id: str
    mode: str
    source: str
    observed_utc: str
    claim: str
    freshness_note: str

    def line(self) -> str:
        return f"{self.obs_id} | {self.mode} | {self.source} | {self.claim}"

observation = Observation(
    obs_id="O-001",
    mode="passive",
    source="public certificate log",
    observed_utc=datetime(2026, 11, 27, 9, 30, tzinfo=timezone.utc).isoformat(),
    claim="A certificate lists a synthetic lab host name",
    freshness_note="Issuance record only; host status unknown",
)

print(observation.line())
print(observation.freshness_note)
```

Key functions: `mode` forces the researcher to classify the action. `freshness_note` keeps the limit beside the claim instead of in a distant section. The frozen dataclass prevents accidental changes after recording.

Expected output: one row and one freshness note. Output is illustrative; code validation is NOT_TESTED.

Common errors: labelling a query to a subject's own server as passive. The trace test says it is active. Limits: the script does not fetch anything and cannot confirm the claim.

### One authorised active command

Objective: check a page on a host you own. Use the lab domain only if you control it; otherwise use `example.com`, which is reserved for documentation.

Dependencies: `curl`.

```bash
curl -sS -I --max-time 10 https://example.com/
```

The `--max-time 10` flag stops the request after ten seconds. `-I` asks for headers only. `-sS` keeps progress quiet but shows errors. A successful run prints header lines. An error means the request failed or timed out. Do not loop this command. Do not point it at a system outside your scope.

### PowerShell variant

Objective: the same header-only check on Windows.

```powershell
Invoke-WebRequest -Uri https://example.com/ -Method Head -TimeoutSec 10
```

`-Method Head` requests headers only. `-TimeoutSec 10` limits the wait. The result object contains a status code and headers. Use it only for owned or documentation domains.

## Advanced Practice

### Hybrid workflows

Most real investigations are hybrid. Start with public indexes and logs. Add one or two active checks only when a requirement still lacks an answer and authorisation exists. Record where the switch happened. A report that mixes modes without labels is hard to review.

### Automation limits

Automated active requests amplify risk. A loop that seems harmless once can become intrusive many times. Set a hard request count in any script. Add a delay that respects service guidance. Keep a log that can be reviewed. Do not automate against third-party systems at all.

### OPSEC

Passive work still reveals interests through query logs. Use a dedicated profile and a separate research account. Do not reuse personal credentials. Do not impersonate a person to view a restricted page. If active work is authorised, tell the system owner the exact window and source addresses.

### Privacy

Reconnaissance of organisations can still surface personal data. Do not collect it. If a public source returns a person's details, leave them out of the record. The requirement should concern a system or domain, not an individual.

### Enterprise self-audit

A useful exercise is to compare what public sources say with what the owner knows. Passive work lists external facts. Active work on owned systems confirms current state. The gap between the two is the exposure to manage. This exercise is lawful and repeatable, and it needs no third-party contact.

## Common Mistakes

- Calling a query to a target's own server passive.
- Skipping authorisation for active steps.
- Assuming passive data is current.
- Treating a response as proof of ownership.
- Forgetting that passive sources keep their own logs.
- Automating active requests without a hard limit.

## Key Takeaways

1. The trace test classifies an action: can the subject see the request?
2. Passive comes first; active needs authorisation and a time window.
3. Passive is good for history, active is good for current state.
4. Both modes leave traces somewhere.
5. Record the mode with every observation.

## Classifying Ten Common Actions

Use the trace test on each action: can the subject observe a request from you? The table below classifies ten actions in an owned lab context. Read the reason column, not just the label.

| Action | Mode | Reason |
|---|---|---|
| Reading an archived snapshot | Passive | The archive holds the copy; the current site is not contacted |
| Searching an index for a domain string | Passive | The index is queried, not the subject |
| Reading a public certificate log entry | Passive | The log is append-only and separate from the host |
| Looking up DNS through a public resolver | Passive | The resolver answers; the subject's server is not contacted directly |
| Reading an official press page | Passive | The page is already published to everyone |
| Asking an authoritative name server directly | Active | The subject's server sees the query |
| Opening a page served by the lab host | Active | The web server can log the request |
| Checking whether a published port answers | Active | A request is sent to the subject's system |
| Submitting a form on the public site | Active | Data is sent to the subject's application |
| Sending a message to an account | Active | Contact is direct and personal |

Two rows deserve comment. Looking up DNS through a public resolver is passive with respect to the subject, but the resolver keeps a log. Reading a press page is passive with respect to the subject, but the hosting provider may log readers. Passive does not mean unlogged. It means the subject is not the direct recipient.

## Worked Decision Example

A researcher has a requirement: confirm whether the lab name still appears in a public record. Four possible actions are considered.

Action one is a search index query. It is passive and cheap. It finds a page that mentions the name, but the page may be old. The researcher records the query and the result time. This action answers discovery, not current state.

Action two is a certificate log search. It is passive and authoritative for issuance. It finds a certificate with the name. The researcher records the log reference and the certificate's own date. This action answers publication, not operation.

Action three is a direct query to the lab's authoritative name server. Because the domain is owned, this is authorised. It is active and gives a current mapping. The researcher tells the lab owner the time window first and records the query and response. This action answers current mapping from that server's view.

Action four is a port check against an address that appeared in an older record. The address now belongs to an unrelated provider. The researcher stops. There is no authorisation for active testing there. The stop is recorded as a gap.

The decision path produces three allowed actions and one exclusion. Each allowed action answers a different part of the requirement. The report separates the parts instead of merging them into one claim.

### Recording the decision

Write four lines in the plan. "Passive sources: search index, certificate log." "Active source: authoritative name server, owned lab." "Window: one session, recorded." "Excluded: direct checks on the old address, no authorisation." A reviewer can now judge whether any later step stayed inside the decision.

### When a passive result is enough

Passive results are enough for any question about what was published. They are not enough for questions about current operation. If a requirement says "currently", the plan must either use a fresh authoritative source that answers it passively or authorise an active check. Do not blur the two.

## Questions Beginners Ask

Is reading a public web page always passive? It is passive when the site is not the subject of the investigation. If you open a page served by the subject's host, it is active because the host can log the request.

Does a public resolver hide my query? No. The resolver operator can log it. Use a dedicated profile and accept that logs exist.

Can I skip authorisation for a single request? No. One request is still a request. Authorisation depends on scope, not on count.

What if a source is stale? Record the source date and lower confidence. Consider a passive alternative before an active one.

Does active always mean intrusive? No. A single header-only request to an owned host is modest. It still needs scope and a record.

Why record the decision to stay passive? Because it shows the boundary. A reviewer can tell that an active step was considered and rejected.

Can a tool make an active step passive? No. The tool changes who sends the request, not who receives it. Apply the trace test to the real destination.

## Practice Exercises

1. Classify six actions of your own with the trace test. Write one reason per action.
2. Take a requirement that needs a current answer. List one passive source that could partly answer it and one active source that would complete it. State what authorisation the active source needs.
3. Write a stop note for a source you are not allowed to contact. Include the reason and the missing authorisation without trying to obtain it.

Invent all values. Do not send requests for these exercises.

## Two More Classification Cases

Consider an interface that offers a free lookup of a domain string. The researcher sends the string and reads a summary. The subject of the investigation is not contacted. The service logs the query. Mode: passive with respect to the subject. The report should still name the service and the time, because the researcher has a trace there.

Now consider the same lookup aimed at the subject's own name server. The request goes directly to a system the subject controls. Mode: active. If the domain is owned by the researcher, authorisation is clear. If it belongs to someone else, the request is out of scope even though it asks for the same public data. The data's public nature does not change who receives the request.

The two cases show that a source label is not enough. A `whois`-style lookup and a direct server query can return overlapping data, but they differ in mode. Write the destination, not just the data type, in the collection record. A reviewer can then apply the trace test without knowing the tool.

A third case is a public file published by the subject. Downloading it contacts the subject's host and is active with respect to the subject. Many students call this passive because the file is public. The trace test disagrees. If the file is on an owned lab host, this is fine. If it is on a third-party site, use an archive copy instead.

## References

- [RFC 1035 — Domain names — implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Internet Archive](https://archive.org/) — Internet Archive. Accessed 2026-11-27.
- [Certificate Transparency](https://certificate.transparency.dev/) — CT Project. Accessed 2026-11-27.
- [curl documentation](https://curl.se/docs/) — curl Project. Accessed 2026-11-27.
- [Python 3 documentation — dataclasses](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-27.
