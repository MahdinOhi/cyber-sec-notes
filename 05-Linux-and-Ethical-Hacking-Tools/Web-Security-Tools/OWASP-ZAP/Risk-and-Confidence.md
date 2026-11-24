---
title: ZAP Risk and Confidence
aliases:
  - ZAP Risk Confidence
  - Risk-and-Confidence-ZAP
tags:
  - web-security
  - zap
  - triage
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ZAP Risk and Confidence

> [!info]+ Key idea
>
> ZAP separates how bad a finding would be if real (risk) from how sure the scanner is that it is real (confidence). Keeping these two axes separate prevents the two most common reporting mistakes: dismissing a high-impact low-confidence lead, and treating a high-confidence observation as automatically important.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Why two axes instead of one

A single severity number forces a false choice. Consider two findings:

A possible SQL injection with strong evidence but on a page that returns no sensitive data to that user. It is likely real but low impact.

A missing authentication control on an administrative endpoint, inferred from a single unusual response. It would be severe if true but the evidence is weak.

A single "severity" field would either exaggerate the first or hide the second. ZAP's model uses risk and confidence independently so a tester can prioritise investigation by impact and confidence separately. This is a deliberate design choice shared with several other scanners.

> [!note]+ The two questions to ask for every alert
>
> Risk asks: if this is real, what could an attacker do? Confidence asks: how strong is the evidence that this is real? Answer them separately, then decide what to do next.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The risk scale

Risk levels describe impact, not certainty:

High means the issue could lead to serious compromise, such as arbitrary code execution, database compromise, or full authorisation bypass.

Medium means a meaningful security weakening, such as reflected cross-site scripting with limited scope, information disclosure of sensitive data, or a exploitable configuration flaw.

Low means a minor weakness, such as version disclosure, a missing low-value header, or a cosmetic issue.

Informational means no direct vulnerability but useful context, such as a technology fingerprint or a benign observation.

False positive is a status meaning a human has decided the alert is not real.

Risk is assigned by the rule author based on the vulnerability class. It is a starting point, not a final judgement. Context changes impact: a low-risk header omission on a payments page may matter more than a medium-risk issue on a static marketing page. A report should adjust the narrative while preserving the tool's original rating for traceability.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## The confidence scale

Confidence levels describe the strength of evidence:

High means the evidence directly shows the issue. A cookie lacking `HttpOnly` is directly visible in a `Set-Cookie` header. A missing security header is directly observable. A reflected payload echoed verbatim into HTML is strongly evidenced.

Medium means the evidence is suggestive but could have another explanation. A response length change after a payload, a database error string that might be generic, or a redirect difference falls here.

Low means the evidence is weak or inferred. A timing difference that might be network jitter, a title change that might be personalisation, or a pattern match on a common word falls here.

Confidence is not the same as exploitability. A high-confidence version-disclosure alert is trivially confirmed but may be low risk. A low-confidence SQL injection alert may turn out to be a genuine critical vulnerability after manual work.

| Combination | Meaning | Suggested action |
| --- | --- | --- |
| High risk, high confidence | Likely serious and well evidenced | Confirm quickly, prioritise remediation |
| High risk, low confidence | Potentially serious lead | Investigate first, do not ignore |
| Low risk, high confidence | Real but minor | Fix during normal hardening |
| Low risk, low confidence | Weak and unimportant | Note, verify cheaply, then deprioritise |

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Where confidence comes from in passive rules

Passive rules inspect existing messages, so confidence is usually high. The rule sees a header or does not. However, confidence can still be reduced by context:

A rule may lower confidence if the evidence appears in a comment rather than in active content.

A rule may be unsure whether a `Server` header value is real or deliberately altered.

A rule may detect a pattern that commonly appears in benign content, such as the word "error" in a generic page.

These cases explain why a passive alert is not automatically a confirmed vulnerability.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Where confidence comes from in active rules

Active rules compare responses, so confidence depends on how distinctive the difference is.

An error-based SQL injection rule that sees a database-specific error message containing the injected marker has strong evidence, often high confidence.

A UNION-based rule that retrieves a controlled value in a specific column position has very strong evidence.

A boolean-blind rule that sees a consistent difference between two logically opposite payloads has medium-to-high confidence, depending on how stable the pages are.

A time-based rule that sees a delay only when a certain condition is true may be medium confidence, because network latency can mimic the effect. ZAP and SQLMap use repeated measurements and statistical comparison to improve this; see [[Time-Based-Blind]] in the SQLMap series.

An out-of-band callback to a service the tester controls is strong evidence because it cannot be produced by page dynamics, though it requires the target to make an external request.

The practical implication: high-confidence active alerts usually deserve immediate confirmation, while low-confidence ones deserve investigation rather than dismissal.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## False positives and false negatives through the lens of confidence

A false positive is often a low-confidence alert that a reporter promoted to a finding without checking. It can also be a high-confidence alert whose relevance was misjudged: the header really is missing, but an equivalent control exists elsewhere.

A false negative is a vulnerability that never produced an alert, so confidence is not even assigned. The causes are coverage and configuration: uncrawled endpoints, failed authentication, disabled rules, or thresholds too high. Raising confidence thresholds reduces false positives at the cost of more false negatives. Lowering thresholds does the reverse.

This trade-off is unavoidable in heuristic detection. The only robust response is a process: broad detection with lower thresholds, then human validation, then documented filtering. A scanner cannot decide relevance by itself because relevance depends on business context it cannot see.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Tuning threshold and strength

ZAP exposes alert threshold and attack strength per active rule, and threshold per passive rule.

Alert threshold is the bar for raising an alert. Low keeps weak-evidence alerts, medium keeps suggestive ones, high keeps only strong ones. Lowering it reduces false negatives and increases false positives.

Attack strength is how many payload variations a rule tries. Higher strength can produce stronger evidence by testing more cases, but it also sends more traffic and takes longer. It does not directly change the confidence calculation.

For a learning lab, keep thresholds moderate and record every borderline alert. For a scan with a tight time budget and no analyst available, higher thresholds produce a shorter, cleaner list at the cost of missed issues. There is no setting that is correct for every situation.

```bash
# Inspect the current active scan policies through the API
curl -s 'http://127.0.0.1:8090/JSON/ascan/view/policies/?apikey=labkey'

# Inspect the active scanners and their identifiers
curl -s 'http://127.0.0.1:8090/JSON/ascan/view/scanners/?apikey=labkey'
```

Use these read-only calls to confirm what is enabled before changing anything. Exact setter parameters are version-specific; check the API catalogue for the installed release.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Triage workflow

A practical triage process for a lab exercise:

1. Sort alerts by risk, then by confidence.
2. For each high-risk alert, open the message and read the evidence.
3. Replay the request manually and see whether the signal follows the payload.
4. Assign a verdict: confirmed, false positive, or needs investigation.
5. For low-confidence high-risk alerts, spend extra effort; these are where both big findings and big false positives live.
6. Filter only confirmed false positives, with a reason in the notes.
7. Generate the report from the validated set.

Record how many alerts were in each category. A report stating "12 alerts, 4 confirmed, 6 false positives, 2 awaiting review" is far more useful than "12 alerts found".

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Business context changes risk

The rule's risk rating cannot know that a particular parameter controls a low-value setting or that a particular host is an internal test server. A tester must adjust impact in the narrative. Conversely, a "low" finding on a page handling payments may warrant urgent attention.

This is why risk and confidence are inputs to a decision, not the decision itself. Professional reports often include a separate "business impact" column for exactly this reason.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Comparison with other tools

Nikto reports findings in a simpler text format and relies heavily on the tester to judge relevance, especially for version-based findings. SQLMap has its own risk and level settings that change how aggressive detection is, but its output focuses on proven injection rather than a general risk score. Burp Suite uses severity and confidence in a similar two-axis model. Understanding the ZAP model makes the others easier to interpret.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Common errors

Treating informational alerts as vulnerabilities inflates a report and annoys readers.

Treating high-confidence as high-risk hides serious low-confidence leads.

Filtering by rule name across the whole session removes real findings on other URLs.

Leaving default thresholds in place without recording them makes results hard to reproduce.

Comparing two scans with different thresholds and claiming the application improved is invalid. Keep settings constant when measuring remediation.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Defensive considerations

A defender receiving a scan report should apply the same two questions. A high-confidence missing header is a concrete hardening task. A low-confidence injection alert is an investigation task. Both deserve action, but not the same action.

Detection engineering benefits from the same separation: an alert in a SIEM has an impact if true and a confidence based on signal quality. Treating them independently avoids both alert fatigue and missed incidents.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Summary

Risk is impact if true; confidence is strength of evidence. Read them together but think about them separately. High-risk low-confidence findings are the ones that most need human attention, because that is where both serious vulnerabilities and serious false positives hide. Validate, record, filter with reasons, and never let a default number substitute for judgement.

> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Verification and evidence for ZAP work

Every ZAP activity, from proxying a single page to running a full automation plan, should be accompanied by a short verification record. The reason is structural: ZAP's features all read from and write to one shared model, and a failure early in the flow produces a plausible-looking but empty result at the end. A scan can complete, exit with code zero, and generate a report that says nothing about the application, simply because traffic never reached the model or a context excluded every URL.

The first verification step is to confirm that messages arrived. Open the History tab, or call the core API endpoint that lists messages, and check that the requests you expected are present with the expected method, URL, and status. If they are absent, no amount of tuning will help. The second step is to confirm that the Sites Tree contains the nodes you intend to test and that those nodes are inside the defined context. A URL can be visible in the tree and still be excluded from an in-scope-only scan. The third step is to confirm the passive queue has drained before reading alerts or generating a report, because passive rules are asynchronous.

The fourth step applies when authentication is involved. Open one scanned message and check that it contains the session cookie or token and that the response shows authenticated content rather than a login form. A scan of the login page is the most common source of a misleading clean result. The fifth step is to validate alerts manually: open the underlying message, read the evidence field, replay the request with a harmless value, and decide whether the signal follows the condition or comes from page dynamics. ZAP separates risk from confidence precisely because a finding can be high impact and weakly evidenced, or trivially confirmed and unimportant.

The sixth step is to write down the settings that produced the result: the ZAP and add-on versions, the context patterns, the scan policy and thresholds, the user identity, the spiders and techniques used, and whether a fresh session was started. Without these details a result cannot be reproduced. The seventh step is to state limitations explicitly, naming the endpoints not discovered, the areas that required authentication that failed, and the checks that were not run.

These seven steps are quick once learned and they apply equally to manual browsing, passive analysis, active scanning, automation plans, and API-driven pipelines. They turn a tool that produces many alerts into an instrument whose output you can defend. They also make remediation verifiable: after a fix, repeat the identical steps with a fresh session and confirm that the specific evidence you recorded is gone.

Keep the evidence in a protected local directory. ZAP sessions and reports can contain cookies, captured request bodies, internal URLs, and error text. Redact before sharing, and delete the artefacts during lab cleanup along with any temporary browser profile that trusts the ZAP root certificate.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## Putting the feature in context

It is easy to learn ZAP as a set of unrelated screens: a proxy tab, a sites tree, a scan dialog, an alerts list, a report wizard. The model described at the start of this series makes those screens into one system. Traffic enters through the proxy or an import, becomes a message, is inserted into the sites tree, is analysed by passive rules, and becomes a candidate for crawling and active scanning. Alerts attach to messages and nodes, and reports read from that same store. Automation and the API simply drive the same components without the graphical interface.

Seen this way, every feature has a clear input and output, and every failure has a location. If a report is empty, ask whether the model was empty. If the model is empty, ask whether traffic arrived. If traffic arrived but nothing is in scope, inspect the context patterns. If scanning produced no alerts, inspect the policy and the logged-in indicator. This is faster and more reliable than randomly changing settings.

The same perspective explains why the recommended lab sequence matters. Start with manual browsing to understand the application and to populate the model. Add crawling to extend coverage. Run passive analysis continuously, then active scanning in the lab. Validate alerts by hand. Only then automate the sequence so that a pipeline repeats a process you already understand. Automating an misunderstood process merely produces wrong results faster.

For the beginner, the most valuable habit is to look at the actual request and response behind every claim. ZAP makes this unusually easy: the History tab stores the raw exchange, the request editor can replay it with a single change, and the API can retrieve a message by identifier. A student who reads real messages will understand HTTP, security headers, cookies, and injection far better than one who only reads alert titles.

The ethical boundary stays constant throughout. All of this work belongs on local intentionally vulnerable applications and private lab networks. Never widen a context to include a public host to see what happens. Never use real credentials. Clean up sessions, browser profiles, certificates, reports, and containers when the exercise ends.
> [!warning]+ Authorized use only

> All exercises in this note are confined to local intentionally vulnerable applications and private lab networks such as 192.168.56.0/24. Never scan public systems or use real credentials.

## References

- [ZAP Alert Details](https://www.zaproxy.org/docs/alerts/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology) — OWASP, current. Accessed 2026-11-25.
- [ZAP Active Scan Documentation](https://www.zaproxy.org/docs/desktop/addons/active-scan/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [ZAP API Documentation](https://www.zaproxy.org/docs/api/) — ZAP Dev Team, current. Accessed 2026-11-25.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current. Accessed 2026-11-25.
