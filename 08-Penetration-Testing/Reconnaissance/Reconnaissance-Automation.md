---
title: Reconnaissance Automation
aliases:
  - Automated Reconnaissance
  - Recon Pipeline
tags:
  - penetration-testing
  - reconnaissance
  - automation
  - scripting
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Reconnaissance Automation

> [!info]+ Key idea
>
> Automation makes reconnaissance repeatable, auditable, and comparable over time. A pipeline collects raw evidence, parses it into fields, and records the source and date for every item.

> [!warning]+ Authorization boundary
>
> Automate only in-scope targets and owned assets. Apply published rate limits. A pipeline that queries a third-party platform aggressively can breach terms or cause load. Stop on errors rather than retrying in a loop.

---

## 1. Fundamentals

Reconnaissance automation means using scripts and tools to run collection steps with consistent settings. The goal is not speed alone. The goal is repeatability. A tester who runs the same pipeline next week can compare results and see what changed.

A pipeline has three parts. Collection obtains raw responses from selected sources. Parsing converts responses into structured fields. Storage writes the fields to an evidence store with a source and a timestamp. A human then analyses the store. Automation does not replace judgement.

Why automate? Because manual collection is inconsistent. A tester may forget a record type, use different query syntax, or record results in different formats. A pipeline removes that variation. It also captures raw responses, which makes later review possible.

The risks are real. A script may query faster than intended. A script may follow a redirect into an out-of-scope domain. A script may treat a rate limit response as an empty result. A tester designs those cases into the pipeline. A tester stops on an error and records it.

Automation covers passive and active steps. Passive steps include certificate log queries and public record lookups. Active steps include DNS queries to authoritative servers and requests to owned hosts. The pipeline labels each step with its mode. A reviewer can then confirm that active steps stayed inside the authorized window.

The evidence store is the center of the design. [[Reconnaissance-Documentation]] covers its fields. [[Attack-Surface-Mapping]] consumes its output. [[Reconnaissance-Data-Correlation]] scores the confidence of its rows.

---

## 2. Core theory

A good pipeline follows six principles.

1. Scope is an input, not a guess. The script reads a scope file.
2. Raw responses are kept. Parsing never destroys the original data.
3. Every row has a source, a mode, and a timestamp.
4. Errors stop the run or are recorded explicitly.
5. Request rates are conservative and configurable.
6. Output is deterministic for the same input.

Configuration drives the run. A simple configuration file lists the in-scope domains, the sources to query, the record types to request, and the maximum requests per minute. A tester changes configuration rather than editing code. That reduces mistakes.

Idempotence matters. A run should produce the same structure whether it is the first or the tenth execution. A tester uses stable identifiers for rows. A rerun updates an existing row rather than creating duplicates. This makes diffs useful.

Error classification prevents false conclusions. A timeout is different from `NXDOMAIN`. A rate limit is different from an empty result. A script records the exact status and a category. A tester reviews errors before treating a result as complete.

Data minimization applies. A pipeline stores the fields needed for the engagement. A pipeline that reads public pages stores the relevant line, not the whole page, unless the full page is evidence. A pipeline never stores credentials or personal data.

Logging supports compliance. The pipeline writes a run log with the start time, the end time, the sources contacted, the request count, and the errors. `02-Rules-of-Engagement/Testing-Activity-Log-Template.md` provides a template for activity logging. A tester attaches the run log to the evidence store.

```mermaid
flowchart TD
  A["Scope file"] --> B["Collector modules"]
  B --> C["Raw responses"]
  C --> D["Parser modules"]
  D --> E["Evidence store"]
  E --> F["Diff and analysis"]
  F --> G["Human review"]
  G --> H["Map and report"]
  H --> A
```

The diagram shows a loop. Human review can update the scope file, which starts another run. The loop ends when new runs produce no new in-scope facts.

---

## 3. Technical internals

A collector module wraps one source. It takes a target and a configuration, sends a request, and returns the raw response plus metadata. Metadata includes the source name, the mode, the endpoint, the start time, and the status. A tester writes collectors as small functions so that each can be tested separately.

A parser module converts one raw response into rows. It extracts fields such as a name, a record type, a value, and a date. A parser never discards the raw response. It writes the raw response to storage and stores a reference in the row. A parser handles format changes by failing clearly.

Normalization is a shared step. It lowercases names, trims a trailing dot, canonicalizes addresses, and merges duplicate whitespace. A tester applies it after parsing. A tester keeps the original string in a separate field so that a reviewer can check the normalization.

Rate limiting is implemented with a delay between requests and a maximum count. A tester sets the value from the source policy. A tester reads a rate limit response and stops the run. A script should not retry aggressively. A backoff with a long delay is acceptable if the policy allows it.

Error handling uses typed results. A collector returns either a response or an error object. An error object has a category such as timeout, refusal, rate limit, or parse failure. A parser never receives an error object as if it were a response. That rule prevents a failed query from becoming an empty row.

Storage uses a simple schema. A row holds an identifier, a target, a field name, a value, a source, a mode, a timestamp, a confidence, and a raw reference. A relational database or a structured text file both work. A tester chooses the simplest store that supports queries and diffs.

Diffing compares two runs. A tester groups rows by identifier and compares values. A new identifier means a new observation. A changed value means a change. A missing identifier means a removal. A tester reviews every diff before acting on it.

```mermaid
flowchart TD
  A["Collector"] --> B{"Response or error?"}
  B -->|Response| C["Parser"]
  B -->|Error| D["Error log"]
  C --> E["Normalizer"]
  E --> F["Evidence row"]
  D --> G["Run review"]
  F --> G
```

The diagram separates responses from errors. An error goes to a log, not to the evidence store. A tester reviews both.

---

## 4. Practical implementation

Use an owned domain and a small source list. The workflow automates DNS verification of a candidate list.

1. Write a scope file with the owned suffix.
2. Write a candidate list from earlier exercises.
3. Implement a collector that queries one record type.
4. Implement a parser that extracts name, type, value, and time to live.
5. Add a delay between requests.
6. Write rows to a structured file with source and timestamp.
7. Re-run after a change and compare the outputs.

```python
#!/usr/bin/env python3
"""Verify a small candidate list with DNS in an owned lab scope."""

import json
import time
from datetime import datetime, timezone

# Replace with a domain you own.
SUFFIX = "lab.example.test"
CANDIDATES = ["www", "dev", "staging", "mail"]
DELAY_SECONDS = 1


def main():
    """Query each candidate and write structured rows."""
    rows = []
    for label in CANDIDATES:
        name = f"{label}.{SUFFIX}"
        # Illustration only, replace with an approved DNS resolver API.
        status = "NOT_TESTED"
        rows.append({
            "name": name,
            "status": status,
            "source": "configured resolver",
            "mode": "passive toward target when cached",
            "observed": datetime.now(timezone.utc).isoformat(),
        })
        time.sleep(DELAY_SECONDS)
    with open("recon_run.json", "w", encoding="utf-8") as handle:
        json.dump(rows, handle, indent=2)


if __name__ == "__main__":
    main()
```

The script defines a scope suffix, a small candidate list, and a delay. It writes rows with a source, a mode, and a timestamp. The status is marked `NOT_TESTED` because the example does not include a real resolver call. A tester replaces that part with an approved library and executes the script in the lab. Code validation label: NOT_TESTED.

Expected output is a JSON file with one object per candidate. Each object carries a name, a status, a source, a mode, and a timestamp. A tester fills the real status from the resolver and records the status text.

Interpretation follows the schema. A row with an address is verified. A row with a negative status is a lead. A row with an error category is reviewed separately. A tester never treats an error as a negative answer.

Common errors include a typo in the suffix, a missing parser case for a new record type, and a rate limit response. Record each in the run log. A script stops when a rate limit appears.

Limitations include private sources, stale data, and the need for human judgement. A pipeline cannot decide scope. A pipeline cannot assign business relevance. A tester states both limits.

Defensive relevance is strong. An organisation can run the same pipeline on its own domains and diff the results. New assets appear as additions. Unexpected changes trigger review. The same automation that helps an attacker helps a defender.

---

## 5. Advanced practice

Enterprise pipelines use modules for many sources. Each module declares its mode, its rate limit, and its output schema. A scheduler runs passive modules often and active modules only during an authorized window. A tester maintains a module catalogue. A new source is added only after its terms are reviewed.

Change detection is the main value. A daily run writes a diff. A new certificate name may indicate a new service. A changed address may indicate a migration. A removed record may indicate a retirement. A tester reviews the diff and updates the map.

Correlation can be automated partially. A script can join rows that share a name. It cannot decide whether two sources are independent. A tester marks independence in configuration. [[Reconnaissance-Data-Correlation]] explains the reasoning.

Quality gates protect the evidence store. A row is rejected if it lacks a source, a mode, or a timestamp. A row with a parse error is quarantined. A row with a confidence above a threshold is promoted to the map. These rules keep the store clean.

Security of the pipeline matters. A tester stores no credentials in the script. A tester uses an assessment account with limited permissions. A tester protects the evidence store because it contains a map of the client's exposure. Access is limited to the test team.

Trade-offs involve frequency and politeness. A pipeline that runs every minute gives fast change detection but creates load. A daily run is quieter but slower to notice changes. A tester agrees the schedule with the client. A tester reduces frequency when a source shows signs of rate limiting.

> [!important]+ Automation rule
>
> A script never decides scope. Scope comes from the written authorization and is read as configuration. Any asset outside it is recorded as a lead and referred.

---

## Guided lab exercise

The objective is to run a small automated verification pipeline for an owned domain. Prerequisites are Python, a candidate list, and an approved resolver method. No external target is used.

Follow these steps. First, create the scope file with the owned suffix. Second, add five candidate labels. Third, implement a collector with a one second delay. Fourth, implement a parser that extracts the answer status. Fifth, write rows with source, mode, and timestamp. Sixth, run the pipeline twice with a small change between runs. Seventh, diff the two outputs and describe the change.

Expected observations include identical results on the first and second run except for timestamps, or a changed value if the lab zone was edited. A rate limit should not appear at one request per second. All outcomes are normal.

Interpretation stays within evidence. State what changed between runs. State which rows were verified. State which errors were recorded. Do not claim that the pipeline discovered everything.

Cleanup is simple. Delete the generated output after the diff is recorded. Remove any temporary credentials from the environment. Restore the lab zone if it was changed.

## Depth checkpoints

At the fundamentals level, the reader should be able to name the three parts of a pipeline. At the core theory level, the reader should be able to list the six principles. At the internals level, the reader should be able to describe a collector and a parser. At the practical level, the reader should be able to run a small pipeline on an owned domain. At the advanced level, the reader should be able to design a module catalogue and a diff based workflow.

## Field reference

### What this note is for

reconnaissance automation supports one part of reconnaissance: make collection repeatable, auditable, and comparable over time. The tester applies it to in-scope targets and owned assets read from a scope file. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are DNS resolvers, certificate indexes, public registries, and owned web hosts. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, write a scope file with the owned suffix. Second, configure collectors with conservative rates. Third, store raw responses before parsing. Fourth, parse fields and normalize values. Fifth, write rows with source, mode, and timestamp. Sixth, re-run and diff the outputs. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a target, a field, a value, a source, a mode, and a timestamp. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a timeout is not a negative answer, a rate limit must stop the run, a parse error quarantines a row, and a hard-coded scope is a design failure. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private sources, stale data, and the need for human judgement on scope and independence. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. run the same pipeline on owned domains and investigate every new asset in the diff. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does reconnaissance automation answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Reconnaissance-Documentation]] and [[Reconnaissance-Data-Correlation]].

## Common mistakes

- Hard-coding scope instead of reading it from configuration.
- Treating an error as an empty result.
- Retrying rapidly after a rate limit.
- Discarding raw responses after parsing.
- Allowing a script to decide which assets are in scope.

## Defensive perspective

Run the same pipeline against your own domains. Diff the results daily. Investigate new names and changed addresses. Keep credentials out of scripts. Protect the evidence store. Automation turns reconnaissance from a one time project into a continuous control.

## References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [Python json module documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Current documentation. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [OWASP Amass documentation](https://github.com/owasp/amass) — OWASP. Current documentation. Accessed 2026-11-26.
- [Subfinder documentation](https://github.com/projectdiscovery/subfinder) — ProjectDiscovery. Current documentation. Accessed 2026-11-26.
