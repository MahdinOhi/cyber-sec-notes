---
title: Findings Structure
aliases:
  - Penetration Test Finding Structure
  - Finding Anatomy
tags:
  - penetration-testing
  - reporting
  - findings
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Findings Structure

> [!info]+ Key idea
>
> A finding is a self-contained record of one verified weakness. A consistent structure makes findings reproducible, comparable, and actionable. Every field in a finding has a job: identify, explain, prove, rate, and fix.

> [!warning]+ Authorization boundary
>
> Findings describe only authorized work. Use fictional assets and redacted values in all examples. Never include real credentials, personal data, or third-party secrets. If a real proof exposed sensitive data, describe the exposure and omit the values.

---

## 1. What a finding structure is

A finding structure is the fixed set of fields used to record each weakness. A single structure is applied to every finding so that readers know where to look for a specific piece of information. The structure turns a narrative into a reliable record.

The required fields in this module are Finding ID, Title, Severity, CVSS vector and score, Affected asset, Affected endpoint or component, Description, Technical explanation, Root cause, Preconditions, Reproduction steps, Evidence, Impact, Likelihood, Remediation, References, and Retest status. The reusable template is [[Vulnerability-Finding-Template]]. See also [[Executive-Summary]] for how findings are summarized.

Why so many fields? Each field answers a different question. The identifier answers "which one." The title answers "what is it." Severity and vector answer "how bad." Asset and component answer "where." Description and technical explanation answer "how it works." Root cause answers "why it exists." Preconditions and reproduction steps answer "can I repeat it." Evidence answers "how do you know." Impact and likelihood answer "what could happen." Remediation answers "what do I do." References answer "where is the source." Retest status answers "is it fixed."

A finding without any one of these fields is weaker. A finding without evidence is an opinion. A finding without reproduction steps cannot be verified. A finding without root cause invites a superficial fix. A finding without business impact will not be prioritized. See [[Evidence-and-Screenshots]], [[Reproduction-Steps]], [[Root-Cause-Analysis]], and [[Business-Impact]].

> [!note]+ Terminology note
>
> Affected asset means the system or application that contains the weakness. Affected endpoint or component means the specific part of that asset, such as an API route, a configuration file, or a service. Naming both prevents the reader from searching an entire system.

---

## 2. Depth level 1: fundamentals in practice

A beginner should first learn to write one complete finding. The process is straightforward.

1. Assign an identifier that will never be reused, such as PT-2026-001.
2. Write a title that names the weakness and the affected component, not a vague label.
3. Choose a severity using a defined scale and record the scoring vector.
4. Name the asset and the exact endpoint or component.
5. Describe the weakness in one short paragraph.
6. Explain the technical mechanism in one or two paragraphs.
7. State the root cause in one sentence.
8. List the preconditions needed for exploitation.
9. Write numbered reproduction steps.
10. Attach evidence with a caption.
11. Describe technical impact and business impact.
12. State likelihood with reasons.
13. Give specific remediation advice.
14. List references.
15. Mark the retest status as open.

Imagine a fictional finding in a lab API. The identifier is PT-2026-001. The title is "Cross-customer record access in the order endpoint." The severity is High with a CVSS-B score of 7.1. The affected asset is LAB-API-01 and the endpoint is `/v1/orders/{id}`. The description says that an authenticated lab user can request an order identifier belonging to another user and receive the record. The root cause is a missing ownership check in the query. The reproduction steps list login, request capture, identifier change, and response observation. Evidence is a captured response. Impact is unauthorized data exposure. Remediation is to enforce ownership checks on the server side. Retest status is open. That is a complete finding at the fundamentals level.

Notice the discipline. The title is specific. The root cause is precise. The fix is actionable. A vague title such as "Security issue" or a vague fix such as "improve security" would fail.

> [!important]+ One finding, one problem
>
> Do not combine several unrelated weaknesses into one finding. If an application has both an authorization flaw and verbose errors, write two findings. Each finding then has one root cause and one remediation. See [[Root-Cause-Analysis]].

---

## 3. Depth level 2: core theory and mechanisms

The structure works because it separates facts from interpretation and interpretation from action.

```mermaid
flowchart TD
  A["Observation in lab"] --> B["Identity fields"]
  B --> C["Technical fields"]
  C --> D["Evidence fields"]
  D --> E["Rating fields"]
  E --> F["Impact fields"]
  F --> G["Remediation field"]
  G --> H["Retest field"]
  H --> I["Peer review"]
```

The diagram shows the order in which a finding matures. Identity comes first. Technical detail follows. Evidence supports the claim. Rating and impact interpret it. Remediation and retest turn it into action. Peer review checks the whole chain. See [[Final-Report-Review]] and [[Quality-Checklist]].

Three mechanisms matter. The first is atomicity. One finding covers one weakness, so severity and fix are unambiguous. The second is traceability. Each field links to a source: evidence links to a capture, references link to a standard, and the score links to a vector. The third is reusability. The same structure works for network, web, API, internal, and external findings. The nine templates in this module apply it to different report types.

The structure also supports automation. Because fields are fixed, a script can count severities, generate an index, or create tickets. Automation is only useful when the fields are consistent. A tester who writes free-form prose defeats it.

Another mechanism is separation of severity and priority. Severity is stored in the rating fields. Priority is calculated later using business context. Keeping them separate avoids the common error of inflating a severity to get attention. See [[Severity-Classification]] and [[Risk-Prioritization-Report]].

> [!note]+ Findings versus observations
>
> An observation records something that looked suspicious but was not verified. Observations do not receive severity scores. They can be listed in an appendix or a verification notes section. Promoting an observation to a finding requires evidence. See [[Vulnerability-Description]].

---

## 4. Depth level 3: technical internals

Each field has technical requirements that must be met.

Finding ID. Use a stable format such as PT-YYYY-NNN. Never reuse an identifier within an engagement. If a finding is split, give the new part a new identifier and cross-reference the original.

Title. Name the weakness and the component. Include a specific technology when useful. Avoid claim language such as "critical takeover" unless the evidence supports the full impact.

Severity and CVSS vector. CVSS v4.0 requires all Base metrics in a fixed order: AV, AC, AT, PR, UI, VC, VI, VA, SC, SI, SA. Base values are Network, Adjacent, Local, Physical for AV; Low or High for AC; None or Present for AT; None, Low, High for PR; None, Passive, Active for UI; and High, Low, None for impact metrics. Score labels are CVSS-B, CVSS-BT, CVSS-BE, or CVSS-BTE. Scope is retired and impact is split into Vulnerable System and Subsequent System. See [[CVSS-Scoring-in-Reports]].

Affected asset and component. Use the same identifier as the scope section. For an API finding, name the route and method. For a network finding, name the host and service. For a configuration finding, name the file or setting.

Description and technical explanation. The description states what the tester observed. The technical explanation states why the system behaved that way. Separate them so a business reader can stop after the description and an engineer can continue.

Root cause. State the deepest actionable cause. "Missing server-side authorization check" is a root cause. "Developer error" is not. A root cause should point to a control that can be changed. See [[Root-Cause-Analysis]].

Preconditions. List what must be true: an account, a network position, a specific configuration, or a user action. Preconditions map to CVSS metrics such as Privileges Required and User Interaction. If no proof was executed, say so.

Reproduction steps. Use numbered steps with exact requests or commands where safe. Another tester must be able to follow them. Avoid destructive steps. See [[Reproduction-Steps]].

Evidence. Attach a caption that states what the image or log shows, when it was captured, and which asset it came from. See [[Evidence-and-Screenshots]].

Impact. Separate technical impact from business impact. Technical impact describes the system effect. Business impact describes the organizational consequence. See [[Technical-Impact]] and [[Business-Impact]].

Likelihood. State how probable exploitation is and why. Inputs include exposure, prerequisites, and threat intelligence such as CISA KEV and FIRST EPSS. Do not confuse likelihood with severity.

Remediation. Give a specific change, a verification method, and a priority. Avoid generic advice. See `Vulnerability-Analysis/Remediation-Recommendations.md` for the analysis-side view; use the Reporting note [[Remediation-in-Reports]] for report guidance.

References. Cite standards, vendor documentation, or authoritative sources. Never invent a citation. See [[References-in-Reports]].

Retest status. Start with "open." After a retest, record "verified fixed," "still present," or "not retested." See [[Retesting-Reports]].

> [!warning]+ Do not paste real secrets
>
> A captured request may contain a session cookie or token. Redact it before inserting it into a report. Keep the original evidence in an access-controlled evidence store. This protects the client and avoids spreading credentials.

---

## 5. Depth level 4: practical implementation

A tester can keep findings in a structured file. The following fictional example is labeled illustrative and contains no real data.

```text
FINDING PT-2026-001 - Fictional example only

Title: Cross-customer record access in the order endpoint
Severity: High
CVSS: 7.1 - CVSS:4.0/AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N - CVSS-B
Affected asset: LAB-API-01
Affected endpoint: GET /v1/orders/{id}
Description: A low-privilege lab user can request an order identifier
that belongs to a different user and receive that record.
Technical explanation: The handler queries orders by identifier only.
It does not compare the record owner with the authenticated identity.
Root cause: Missing server-side ownership check in the order handler.
Preconditions: A valid low-privilege lab account and knowledge of a
second user's order identifier.
Reproduction steps:
  1. Log in with the low-privilege lab account.
  2. Capture a normal GET /v1/orders/{id} request.
  3. Replace the identifier with the second user's identifier.
  4. Observe that the response returns the second user's record.
Evidence: PT-2026-001-evidence-01.png, captured 2026-11-11, shows the
response body with the second user's fictional order details.
Impact: Technical - unauthorized read of one record. Business - privacy
exposure and potential regulatory obligation.
Likelihood: High. The prerequisite is a normal account and a guessable
identifier.
Remediation: Enforce an ownership check on the server for every order
request. Add an automated test for cross-user access.
References: OWASP API Security Top 10 2023, API1 Broken Object Level
Authorization.
Retest status: open
```

The objective is to show all fields in one place. There are no code dependencies. To use the format, copy the fields into each finding file and fill them from verified work. Expected result: another tester can reproduce the finding. A common error is to leave the CVSS label off the score; always write "CVSS-B" or the correct nomenclature. Limitation: the text format does not enforce field presence, so use a checklist. Defensive relevance: a clear root cause helps developers fix the correct component.

A Python check can verify that required fields exist.

```python
# Purpose: verify required finding fields are present.
# Environment: local folder. Status: NOT_TESTED.

from pathlib import Path

REQUIRED = [
    "Title", "Severity", "CVSS", "Affected asset",
    "Affected endpoint", "Description", "Technical explanation",
    "Root cause", "Preconditions", "Reproduction steps", "Evidence",
    "Impact", "Likelihood", "Remediation", "References", "Retest status",
]

text = Path("findings/PT-2026-001.md").read_text(encoding="utf-8")
print("Missing:", [f for f in REQUIRED if f not in text] or "none")
```

The objective is completeness before review. The dependency is the Python standard library. Run it in a folder containing the finding file. Expected output is an empty list when complete. A common error is a renamed field heading. Limitation: presence is not accuracy. Security implication: store finding drafts in an access-controlled folder.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note.

---

## 6. Depth level 5: advanced practice

Mature teams refine finding structure for scale.

Canonical field schema. A single schema is shared across network, web, API, internal, and external reports. Different report types add sections but never rename core fields. This allows cross-engagement analysis.

Linked evidence store. Evidence files are stored outside the report with stable identifiers and hashes. The finding references the identifier. This supports chain of custody and reduces report size.

Finding lifecycle states. Findings move through states: draft, verified, reviewed, delivered, retest requested, fixed, closed. Recording the state prevents confusion about whether a finding is final.

Machine-readable export. Findings can be exported as JSON (JavaScript Object Notation, a text data format) for ticketing systems. The narrative fields remain human-written. This reduces duplicate entry.

Chained findings. Some attacks combine two weaknesses. The structure still uses one finding per weakness, with a separate section describing the chain and its combined impact. This avoids double-counting severity while showing real risk.

Lessons feedback. When a retest shows that a fix failed, the root cause field is revisited. Perhaps the fix addressed a symptom rather than the cause. This feeds better remediation advice in future reports.

> [!important]+ Structure serves the reader
>
> Every field exists because a reader needs it. If a field never helps a decision, question whether it belongs. A lean, complete structure beats a large, inconsistent one.

---

## 7. Common mistakes and how to avoid them

- Combining two weaknesses in one finding. Fix: split them.
- Writing a title that does not name the component. Fix: include asset and function.
- Omitting preconditions. Fix: list every prerequisite.
- Using generic remediation. Fix: name the exact control to change.
- Missing the CVSS nomenclature label. Fix: label every score.
- Pasting unredacted tokens. Fix: redact before writing.
- Leaving retest status blank. Fix: start with "open."

---

## 8. How this note connects to the rest of Module 09

This note is the hub for [[Vulnerability-Finding-Template]], [[Vulnerability-Description]], [[Technical-Impact]], [[Root-Cause-Analysis]], [[Reproduction-Steps]], [[Evidence-and-Screenshots]], [[Severity-Classification]], [[CVSS-Scoring-in-Reports]], [[Remediation-in-Reports]], and [[Retesting-Reports]]. Summary views are in [[Executive-Summary]] and [[Technical-Summary]].

---

## 9. Worked example: assembling a finding field by field

The following fictional scenario shows how a tester fills a finding from raw lab work. All values are fictional.

A tester observes a behavior in an API. The first action is to write an identifier, PT-2026-001, into a new file. The identifier is chosen because it is unique within the engagement and will be used in evidence names, summaries, review notes, and the retest report. The tester never changes it later.

The title is written next. The first draft says "API problem." The tester rejects it because it does not name the component. The final title is "Cross-customer record access in the order endpoint." A reader now knows both the weakness and the place to look.

Severity and scoring come next. The tester lists the facts: the attack is reachable over the network, no built-in condition must be evaded, no deployment condition is required, a low-privilege account is needed, no other user acts, and one record can be read. The resulting vector is entered into the FIRST calculator. The tester records the score, the label CVSS-B, and the full vector string together. Writing only the number would force recalculation later.

The affected asset and endpoint are copied from the scope and inventory sections. Using copy and paste prevents a mismatch. The tester writes LAB-API-01 and GET /v1/orders/{id}.

The description is written as two short paragraphs. The first states the observed behavior. The second states the expected behavior and why the difference is a weakness. The tester deliberately keeps scores, fixes, and impact out of the description. The technical explanation then describes the handler query and the absence of an ownership comparison.

The root cause is written as one sentence naming a changeable control: the handler does not compare the record owner with the authenticated identity. The tester adds a note that source code was not available, so the code-level cause is inferred from behavior.

Preconditions are listed. A valid low-privilege account, a known second-user identifier, and a tester host on the lab network. Each precondition maps to a CVSS metric, which helps the score maker.

Reproduction steps are numbered. The first step establishes a baseline with the tester's own record. The second sends the request with the other identifier. The third records the result. The tester adds a control check with a nonexistent identifier to show that the server normally returns a not-found response.

Evidence is attached with a stable name and a caption. The caption states the asset, date, and meaning. The tester adds a "not demonstrated" line for bulk extraction, modification, and other services. This line prevents a later reader from expanding the claim.

Impact is split. Technical impact names the confidentiality effect and the absence of integrity, availability, privilege, and downstream effects. Business impact describes privacy exposure and a possible review obligation, bounded by the fact that production was not tested. Likelihood is stated separately with a reason based on the normal account and sequential identifiers.

Remediation names the exact change, a verification method, and a temporary mitigation with its limit. References cite OWASP API Security Top 10 2023 and the FIRST CVSS specification with access dates. Retest status starts as open. Every field now has a job and a source.

---

## 10. Finding quality checks

A finding is ready for review when it passes the following checks.

Completeness. All required fields are present. A field that does not apply says so with a short reason. An empty field is never left blank.

Atomicity. One finding covers one weakness. If two problems were found, there are two findings with different identifiers. A combined finding has one root cause and one remediation.

Traceability. The identifier appears in evidence names, the summary, the review log, and the retest plan. The asset name matches the scope section. The title matches across sections.

Evidence quality. Every evidence file exists, is readable, is captioned, and is redacted. A screenshot of a scanner alert is not accepted as proof of a vulnerability. The observed behavior itself is captured.

Reproducibility. The steps are numbered, include starting conditions, and end with an expected secure result. Another tester could follow them without asking questions.

Scoring integrity. The vector contains all eleven Base metrics in order. The score matches the calculator output. The label is present. The qualitative band matches the numeric value.

Cause and fix alignment. The root cause is deeper than the description and points to a changeable control. The remediation addresses that control. The verification method would prove the fix worked.

Impact honesty. Technical and business impact are separated. Claims are bounded by what was demonstrated. No invented financial figure or legal conclusion appears.

A finding that fails any of these checks returns to the author. See [[Quality-Checklist]] and [[Final-Report-Review]] for the broader process.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
