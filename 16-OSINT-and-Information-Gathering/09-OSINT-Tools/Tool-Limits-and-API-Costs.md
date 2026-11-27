---
title: Tool Limits and API Costs
aliases:
  - OSINT API Limits
  - Tool Quotas and Costs
tags:
  - osint
  - tools
  - automation
  - cost
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Tool Limits and API Costs

> [!info]+ Key idea
>
> OSINT tools have limits on requests, results, and cost. A careful researcher records quotas, credits, and rate limits before collection. A result gap must be reported as a gap, not as absence of evidence.

This note explains the types of limits, how to track them, and how to write about them. It applies to every tool in `[[Tool-Maintenance-Status]]`.

## Fundamentals

### Types of limits

- Rate limit: a maximum number of requests in a period.
- Quota: a maximum number of calls or results in a billing period.
- Credit system: a unit that some services consume per query or action.
- Result cap: a local limit on how many findings a tool keeps.
- Page ceiling: a local limit on how many result pages a source follows.
- Licence limit: a feature that requires a paid plan.
- Terms limit: an interface or use case that is not allowed.

Local caps and provider limits are different. A tool may stop early because of its own safety setting even when the provider would allow more.

### Why limits matter in OSINT

A limited query can produce an incomplete result. If the researcher forgets the limit, the report will imply more coverage than actually happened. A zero-result source may have been rate-limited. A small result list may reflect a local cap. Recording limits is part of honest reporting.

> [!warning]+ Respect the rules
>
> Do not bypass rate limits, scrape aggressively, or share credentials. Do not build queries whose purpose is to find credentials, secrets, or vulnerable third-party systems. Follow robots.txt, terms of service, and the engagement scope.

## Technical Internals

### Where limits appear

| Layer | Example | What to record |
|---|---|---|
| Tool configuration | A per-source result limit | The value used in the run |
| Provider plan | A free API tier | The plan name and date |
| Service response | HTTP 429 or 403 | The response and time |
| Evidence model | A partial source outcome | The stop reason |
| User interface | A message that results were truncated | The exact message |

### Stop reasons

The current theHarvester evidence model records a status and a stop reason for each source. A source can complete, be partial, fail, be rate-limited, or be skipped. A partial source can still retain useful results. The operator must read the stop reason before interpreting the run.

```mermaid
flowchart TD
  A["Select sources and limits"] --> B["Run collection"]
  B --> C{"Provider or tool limit reached"}
  C -->|Yes| D["Record stop reason and retained results"]
  C -->|No| E["Record completed outcome"]
  D --> F["Mark coverage gap in the report"]
  E --> G["Record source coverage"]
  F --> H["State confidence with the gap"]
  G --> H
```

The two branches both lead to a confidence statement. A clean run and a partial run need different language.

### Cost units

Different services use different units. Some charge per query. Some charge per record returned. Some charge for a live rescan. A host enrichment endpoint may be designed for high-volume use and may not consume the same credits. Always read the current vendor documentation before estimating cost.

### Budgeting a lab

For learning, prefer tools and sources that need no key. Use synthetic domains. Run one bounded query at a time. A paid service is not required to understand the method. If a paid trial is used, set a personal limit before starting.

## Verification and Analysis

### Four statement types

1. Observed fact: "The tool reported a rate-limited source with a stop reason."
2. Source claim: "The provider says the plan allows 100 calls per day."
3. Corroborated finding: "Two runs at different times both stopped at the same point."
4. Analytical assessment: "Coverage was incomplete, so confidence is moderate."

The assessment follows from the limit. It is not a claim that the target has no exposure.

### Reporting gaps

Write gaps in plain language. "Source X was rate-limited on this run; its coverage is unknown." Do not write "no findings" when the correct statement is "no findings retained before the limit". [[Limitations-Reporting]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the report structure; use path text for that module.

### Confidence

A run with all sources completed supports higher confidence than a run with several partial sources. Confidence also depends on corroboration. [[Confidence-Levels]] gives the shared scale.

## Practical Implementation

### Record limits per run

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class RunLimit:
    tool: str
    source: str
    setting: str
    plan: str
    observed_response: str
    retained_results: int
    stop_reason: str

row = RunLimit(
    tool="Example discovery tool",
    source="certificate source",
    setting="limit 100",
    plan="free tier",
    observed_response="rate limited",
    retained_results=100,
    stop_reason="provider quota reached",
)

print(row)
```

The dataclass stores one limit observation. Output is one line. Limits: the script does not contact a provider and does not verify the plan values. Code validation is NOT_TESTED.

### Track external requests

Keep a simple log when a service is used.

| Time UTC | Tool | Source | Request count | Response | Stop reason |
|---|---|---|---|---|---|

Fill one row per run or per source. Do not log credentials. Delete the log when the engagement ends if it contains sensitive addresses.

### Reduce cost safely

- Start with sources that need no key.
- Use narrow target strings and small result limits.
- Use `--site` style filters where a tool supports them.
- Avoid live rescans unless the question requires them.
- Reuse a cached response only when the observation time is still acceptable.
- Stop a run when it leaves scope.

## Advanced Practice

### Multi-source workflows

A workflow may combine a free source, a tiered API, and a manual check. If the paid source is limited, the other sources may still support the finding. Record which source carried each claim. Disagreement between sources is a finding, not an error to hide.

### Automation limits

Automation makes it easy to exceed limits quickly. Add a delay only when the service documents it, and prefer official interfaces. Log every request. Do not distribute keys across scripts. Do not retry a 429 response aggressively; a backoff strategy should follow the provider's guidance.

### Operational security and privacy

API keys are credentials. Store them in a secret store or a restricted file. Never commit them. Use separate accounts for research and personal work. [[Operational-Security-OSINT]] explains account separation. Delete result files that contain collected personal data.

### Enterprise self-audit

An organisation can record the cost of its own defensive OSINT runs. A monthly summary of queries, credits, and gaps helps justify a plan and prevents surprise bills. Keep the summary with the tool register from `[[Tool-Maintenance-Status]]`.

## Common Mistakes

- Reporting a truncated result as a complete result.
- Ignoring a rate-limit response.
- Sharing an API key in a repository or chat.
- Increasing a result cap without provider permission.
- Assuming all services price queries the same way.
- Retrying a failed request repeatedly.
- Forgetting that local caps and provider limits differ.

## Cost Planning for a Lab

A learning lab should not depend on paid services. Most of the concepts in this module can be practised with local images, owned domains, and free sources. When a paid service is used, set a budget before starting. Write the plan as a short statement: which service, which action, how many calls, and the maximum spend. Record the actual use afterwards.

Credits are consumed differently across services. One service may charge per search result. Another may charge for a live rescan. A third may offer a lightweight enrichment endpoint that does not consume the same credits. Read the current vendor documentation rather than relying on a general rule. A free tier can also have a lower rate limit than a paid plan. [[Tool-Maintenance-Status]] explains how to check that the documentation is current.

## Worked Run Budget

Objective: plan and review a bounded collection run.

1. Write the question and the owned target.
2. List the sources needed for the question.
3. Mark which sources need a key or credits.
4. Set a maximum result limit for each source.
5. Set a maximum number of external requests.
6. Run the collection and log each request.
7. Record any 429 or 403 response with a time.
8. Compare planned and actual use.
9. Write gaps into the report before writing findings.

Expected output is a budget line and a request log. No captured service output is included here. Use an owned target. Do not record credentials in the log.

## Reporting Gaps in Plain Language

A gap is any part of the planned coverage that did not complete. Examples include a rate-limited source, a missing key, a timeout, and a local result cap. Write each gap in one sentence. "Source X returned a rate-limit response at 12:04 UTC, so its coverage for this run is unknown." That sentence is better than "no results from X".

Gaps affect confidence. A finding supported by completed sources can keep moderate confidence. A finding that depends on a failed source should be lowered or withheld. [[Confidence-Levels]] gives the shared scale. [[Limitations-Reporting]] in `10-Reporting-and-Operational-Security/` of the wider vault gives the report structure; use path text for that module.

## Ethical Boundaries for Quota Work

Never try to bypass a rate limit by changing accounts or network addresses. That turns a documented boundary into an evasion technique. Do not distribute a key across scripts that run in parallel. Do not retry a 403 response aggressively. If a service denies access, stop and record the denial. [[Legal-and-Ethical-Boundaries]] explains the wider rule.

## Self-Check Questions

1. What was your planned request limit?
2. Which sources needed a key or credits?
3. What did you log for each request?
4. Did any response indicate a rate limit?
5. Which gaps did you write in the report?
6. How did the gaps change confidence?
7. What would you plan differently next time?


## Additional Notes and Practice

A limit is part of the evidence record. A run that stops after 100 results is different from a run that returns 100 results because only 100 existed. The output can look the same. Only the stop reason distinguishes them. Write the configured limit in the run notes before starting. Then write the observed stop reason after the run. [[theHarvester]] uses this model explicitly.

A budget is not the same as a limit. A budget is the maximum the operator is willing to spend. A limit is what the tool or provider enforces. A run can stay under the budget and still be incomplete because a source was rate-limited. Report both facts. A report that says "within budget" without saying "within coverage" is incomplete.

Terms of service are a boundary, not a technical obstacle. A block or a 403 response should stop the work, not trigger a search for a workaround. Changing accounts or addresses to continue is evasion. Write the denial in the record and reassess the question. [[Legal-and-Ethical-Boundaries]] explains the rule.

Practice task: plan a bounded run with three sources. Write the maximum calls, the result limits, and the planned spend. Run it against an owned target and log actual use. Compare plan and result. Write one gap statement for any source that did not complete. [[Tool-Maintenance-Status]] explains how to re-check the service terms.


## Closing Practice Notes

Limits are evidence. A run that stops at a cap looks like a run that naturally returned a certain number of results. The configured limit and the stop reason are the only way to tell them apart. Write both before and after the run. `[[theHarvester]]` calls this out explicitly with source outcomes.

A budget controls willingness to spend. A limit controls what the tool or provider allows. A run can stay under budget and still have poor coverage. Report coverage separately from cost. A report that says only "within budget" is incomplete. [[Confidence-Levels]] explains how gaps change confidence.

Denials are boundaries. A 403 or 429 response should stop the work. Changing accounts or addresses to continue is evasion, not troubleshooting. Write the denial and reassess the question. [[Legal-and-Ethical-Boundaries]] explains the rule. Keep keys out of logs.

| Term | Meaning |
|---|---|
| Rate limit | Requests per period |
| Quota | Calls or results per billing period |
| Credit | Unit consumed by some actions |
| Result cap | Local limit on retained findings |

Practice task: plan a three-source run against an owned target. Write maximum calls, result caps, and planned spend. Log actual use. Write one gap statement for any source that did not complete.


A useful closing checklist has five lines. First, name the configured limits. Second, name the provider limits. Third, list the stop reasons observed. Fourth, list the gaps created by those stops. Fifth, state how the gaps changed confidence. A report that follows these five lines is easy to review because the reader can trace every limitation back to an observed event. It also prevents a common error. A researcher who writes only "some sources failed" leaves the reader to guess what was missed. Write the source name, the response, and the time instead. The same checklist works for a free source with a local cap and for a paid API with a credit budget. The details differ; the discipline does not.

When planning the next run, change one setting at a time. A limit change and a source change together make it impossible to tell which caused a different result set. Record the baseline run and the changed run with matching targets and time windows. [[Data-Correlation]] explains why comparable observations matter. A careful comparison turns a quota problem into useful evidence about coverage rather than a confusing difference between two runs. [[Tool-Maintenance-Status]] should be re-checked before relying on any documented limit, because plans and endpoints change.


Keep the request log short. A few rows with a time, a source, and a response are enough. Long logs tend to contain copied tokens or addresses that should not be shared. Delete the log at the end of the engagement unless the policy requires retention. [[Evidence-Preservation-OSINT]] explains when retention is appropriate.


## Key Takeaways

1. Record every limit that affected a run.
2. Distinguish local caps from provider rate limits and quotas.
3. Write gaps as gaps, not as absence of findings.
4. Prefer free sources for learning and keep paid use bounded.
5. Protect keys and log requests without storing credentials.

## References

- [theHarvester repository](https://github.com/laramies/theHarvester) — project maintainers. Accessed 2026-11-27.
- [Shodan Help Center](https://help.shodan.io/) — Shodan. Accessed 2026-11-27.
- [Censys documentation](https://docs.censys.com/reference/get-started) — Censys. Accessed 2026-11-27.
- [cencli README](https://github.com/Censys/cencli/blob/main/README.md) — Censys. Accessed 2026-11-27.
- [OpenStreetMap Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) — OpenStreetMap contributors. Accessed 2026-11-27.
- [RFC 3912 — WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — RDAP](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
