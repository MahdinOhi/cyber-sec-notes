---
title: Root Cause Analysis
aliases:
  - Finding Root Cause
  - RCA in Reports
tags:
  - penetration-testing
  - reporting
  - remediation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Root Cause Analysis

> [!info]+ Key idea
>
> Root cause analysis identifies the deepest actionable reason a weakness exists. A good root cause points to a specific control or design decision that can be changed. It prevents a symptom-only fix that leaves the real problem in place.

> [!warning]+ Authorization boundary
>
> Root cause analysis uses evidence from authorized work. All examples are fictional. Do not blame individuals, and do not claim knowledge of internal development decisions that the tester did not verify. State what the evidence supports.

---

## 1. What root cause analysis is

Root cause analysis, often shortened to RCA, is the process of finding the underlying reason for a weakness. In a finding, the root cause is one short field. It answers: why does the system behave this way?

A root cause is different from a description. The description states what was observed. The root cause states why it happened. A root cause is also different from remediation. Remediation states what to change. The root cause identifies the thing that needs changing.

Consider a fictional API finding. The description says a user can read another user's order. A shallow cause would be "the endpoint returned the wrong data." That restates the symptom. A better root cause is "the order handler selects records by identifier only and does not compare the owner with the authenticated identity." That points to a specific missing check.

Root cause analysis matters because fixes aimed at symptoms fail. Blocking one identifier in a web application firewall does not fix a missing authorization check in code. Patching one server does not fix a broken deployment process that produced the same misconfiguration on ten servers. See [[Remediation-in-Reports]].

The root cause also helps group findings. Several findings may share one root cause, such as a missing centralized authorization layer. Grouping them lets the client fix one control and close several findings. See [[Risk-Prioritization-Report]].

> [!note]+ Terminology note
>
> A contributing factor is a condition that made the weakness easier to exploit but is not the core reason it exists. For example, a guessable identifier is a contributing factor to a broken authorization flaw. A report can list contributing factors separately from the root cause.

---

## 2. Depth level 1: fundamentals in practice

A beginner can find a root cause by asking "why" repeatedly until reaching a changeable control.

1. Why did the test observe this behavior? Because the server returned another user's record.
2. Why did the server return it? Because the handler did not check ownership.
3. Why was there no ownership check? Because the query used only the identifier from the path.
4. What can be changed? The handler must compare the record owner with the authenticated identity.

The last answer is the root cause statement. Notice that it is specific and actionable. It does not say "developers were careless." It names a control.

A second example: a lab host allows anonymous file access. Why? Because the service configuration grants read to an anonymous group. Why was that configuration present? Because the default template was used without hardening. The root cause can be stated as "the service was deployed with the default configuration, which grants read access to anonymous users." That points to both a configuration change and a deployment process improvement.

A third example: verbose error messages reveal internal paths. Why? Because the framework returns stack traces in the configured environment. Why is that environment active? Because the production deployment uses development settings. The root cause is a deployment configuration error, not the framework itself.

Root cause statements should be one or two sentences. A long root cause section is usually mixing in technical explanation or remediation. Keep those in their own fields. See [[Findings-Structure]] and [[Vulnerability-Description]].

> [!important]+ No blame
>
> Write about controls, not people. "The deployment pipeline used the development profile" is useful. "The administrator forgot" is not. Blame discourages honest reporting and does not help fix the system.

---

## 3. Depth level 2: core theory and mechanisms

Root cause analysis moves from symptom to cause through layers of evidence.

```mermaid
flowchart TD
  A["Observed behavior"] --> B["Immediate cause"]
  B --> C["Design or configuration cause"]
  C --> D["Process cause"]
  D --> E["Changeable control"]
  E --> F["Root cause statement"]
  F --> G["Remediation"]
  G --> H["Retest check"]
```

The diagram shows the layers. Some findings stop at configuration. Others reach a process cause, such as a missing review step. The root cause statement should stop at the deepest layer that the evidence supports and that the client can change. See [[Final-Report-Review]].

Three mechanisms matter. The first is evidence grounding. Each "why" step must be supported by observation or documentation. If the tester cannot see the code, the root cause should be stated as the most likely explanation based on behavior, with that limitation made explicit. The second is actionability. A root cause that cannot be changed is not useful. "Human error" is not a root cause; "no peer review of deployment settings" is.

The third mechanism is scope. A root cause can be local to one endpoint or systemic across an environment. Reports should say which. A local cause gets a local fix. A systemic cause gets a control change. This distinction affects priority. See [[Risk-Prioritization-Report]].

Root cause analysis also interacts with severity and impact. A missing authorization check on one endpoint may have limited impact. The same missing check in a shared library affects many endpoints. The root cause determines the blast radius of the fix. See [[Technical-Impact]].

> [!note]+ Distinguish cause from category
>
> "Broken access control" is a category, not a root cause. It describes the class of weakness. A root cause names the specific missing or incorrect control in this system. Categories belong in references and summaries; root causes belong in the finding.

---

## 4. Depth level 3: technical internals

Different technologies produce different kinds of root causes.

Web and API findings. Common root causes include missing server-side authorization checks, client-side-only checks, unsanitized input passed to an interpreter, missing output encoding, and reliance on hidden identifiers for access control. Name the handler, middleware, or validation step involved. Reference OWASP categories carefully: OWASP Top 10 2025 and OWASP API Security Top 10 2023 are current editions, but the category name is not the root cause. See [[References-in-Reports]].

Network findings. Common root causes include default service configuration, missing network segmentation, exposed management interfaces, and unsupported software versions. Name the service and the setting. Avoid claiming a vendor bug unless verified.

Cloud findings. Common root causes include over-permissive identity policies, missing resource conditions, public storage settings, and absent logging. Name the policy statement or resource property. Remember shared responsibility: state whether the client or provider owns the control.

Host and privilege findings. Common root causes include excessive file permissions, unwanted capabilities, scheduled tasks with writable targets, and services running with excessive privilege. Name the exact permission or configuration. Module 07 (`07-Privilege-Escalation/`) covers these mechanisms.

Process root causes. When several technical findings share a pattern, the root cause may be a process gap: no patch baseline, no secure configuration standard, no code review for authorization, or no check before deployment. Process root causes are valuable because one change closes many findings.

Evidence limits. If the tester had no source code or configuration access, the root cause is inferred. Write "the observed behavior is consistent with a missing ownership check" rather than asserting the code. This is honest and still actionable. See [[Vulnerability-Description]].

> [!warning]+ Never invent an internal detail
>
> Do not claim to know a code path, a developer decision, or a system design that you did not observe. If you did not see the source, say the root cause is inferred from behavior. False certainty damages credibility.

---

## 5. Depth level 4: practical implementation

A tester can write a root cause from the finding notes. The following fictional example is labeled illustrative and contains no real data.

```text
ROOT CAUSE - Fictional example only

Finding: PT-2026-001
Observed behavior: A low-privilege lab account received an order record
owned by another lab user when it requested that record's identifier.

Root cause: The order handler selects records using the identifier from
the request path and does not compare the record owner with the
authenticated identity. The behavior observed in the lab is consistent
with a missing server-side ownership check.

Contributing factor: Order identifiers are sequential, so an identifier
can be guessed.

Evidence basis: Behavior was reproduced through the API. Source code was
not available to the tester, so the code-level implementation is
inferred from the response behavior.

Scope: The check was missing on the tested endpoint. Other endpoints
were not tested for the same pattern.

Suggested control change: Add a centralized ownership check for all
order retrieval paths and cover it with an automated test.
```

The objective is a clear, bounded cause statement that points to a change. There are no code dependencies. To use the format, replace fictional details with verified observations. Expected result: a developer knows what to fix and a reviewer knows how certain the tester was. A common error is to present an inferred cause as proven. Limitation: without source access, the deepest layer may remain inferred. Defensive relevance: a precise root cause enables a regression test.

A second example shows a process root cause.

```text
Finding group: PT-2026-002, PT-2026-005, PT-2026-006
Root cause: The three lab hosts were built from a shared image that did
not include the agreed hardening baseline. The same default settings
appeared on each host.
Scope: Systemic across hosts built from that image.
Suggested control change: Update the image and add a build-time check
for the baseline settings.
```

Explain this example in the text: grouping findings by root cause saves effort and shows the client a systemic issue. See [[Findings-Structure]].

> [!note]+ Validation label
>
> These examples are illustrative. In a real report, write only what the evidence supports.

---

## 6. Depth level 5: advanced practice

Mature teams use root cause analysis for program improvement.

Cause taxonomy. Organizations define a small set of cause classes such as missing check, incorrect configuration, weak default, process gap, and design flaw. Consistent classes support trend analysis across engagements.

Five whys and fishbone methods. Structured techniques from quality engineering can be applied to security findings. They help a team move past the first explanation. The report does not need to show the full analysis; it shows the result.

Cross-finding clustering. A script can group findings that share cause keywords or affected components. This reveals systemic issues that a single finding hides. See [[Risk-Prioritization-Report]].

Verification through retest. A retest confirms that the fix addressed the root cause, not just the symptom. If the finding reappears through a different endpoint, the root cause statement was too narrow. See [[Retesting-Reports]].

Feedback into development. Root cause data can be fed into secure coding standards and review checklists. This is how an assessment program improves the organization rather than producing a repeated list of findings.

Root cause confidence labels. Some reports label a cause as confirmed, inferred, or unknown. This is a useful honesty mechanism when source access is limited. See [[Quality-Checklist]].

> [!important]+ The root cause is the lever
>
> Fixing a symptom closes one finding. Fixing a root cause closes a class of findings. Spend the effort to find the deepest changeable control.

---

## 7. Common mistakes and how to avoid them

- Restating the description as the cause. Fix: ask why the behavior occurs.
- Naming a category instead of a cause. Fix: name the specific control.
- Blaming a person or team. Fix: write about controls and processes.
- Claiming unverified internal detail. Fix: label inference clearly.
- Stopping at the first cause. Fix: ask why again until reaching a changeable control.
- Ignoring systemic patterns. Fix: group findings that share a cause.
- Forgetting scope. Fix: say which endpoints or hosts were checked.

---

## 8. How this note connects to the rest of Module 09

This note supports [[Remediation-in-Reports]], [[Findings-Structure]], [[Vulnerability-Description]], [[Risk-Prioritization-Report]], and [[Retesting-Reports]]. Analysis-side context is in `Vulnerability-Analysis/Remediation-Recommendations.md`.

---

## 9. Worked example: finding the deeper cause

The following fictional scenario shows how a tester moves from a symptom to a changeable cause. All values are fictional.

A tester observes that an API returns another user's order record. The first explanation is "the endpoint returned the wrong record." The reviewer points out that this restates the symptom. The tester asks why. The system returned the record because the query selected it by identifier. It selected by identifier because the handler used the path value alone. It used the path value alone because no ownership comparison was implemented in that handler. The tester stops there and writes: "The order retrieval handler does not perform a server-side ownership check before returning a record." That is a cause a developer can change.

The tester then considers a contributing factor. Order identifiers are sequential, so an identifier can be guessed. This makes exploitation easier but is not the reason the flaw exists. The report lists it separately as a contributing factor. If the identifier were random, the missing check would still be a flaw. See [[Findings-Structure]].

A second finding group shows a wider cause. Three lab hosts share the same excessive permission. The tester asks why each host has it. Each was built from the same image. The image did not include the agreed hardening baseline. The root cause is the image and the build process, not three separate files. The report writes one systemic cause and links all three findings to it. The remediation recommends updating the image and adding a build-time check. This closes a class of findings rather than three instances.

A third finding involves verbose errors. The tester cannot see source code. The observed behavior is consistent with a production deployment using a development profile. The tester writes: "The observed behavior is consistent with a development error-handling profile being active in this environment. Source access was not available, so this cause is inferred." That wording is honest and still actionable. See [[Vulnerability-Description]].

A reviewer checks that each cause is deeper than the description and points to a control that can be changed. None blames a person. None claims unverified internal detail. Each states its evidence basis.

---

## 10. Root cause categories in practice

A small taxonomy helps testers write consistent causes.

Missing check. A required validation or authorization step is absent. "No server-side ownership check" belongs here. The fix adds the check at the trust boundary.

Incorrect check. A check exists but uses the wrong value or context. "The handler compared the supplied identifier with the session identifier instead of the record owner" belongs here. The fix corrects the comparison.

Insecure default. A product or image ships with a weak setting that was not changed. "The service was deployed with the default anonymous read setting" belongs here. The fix changes the setting and the baseline.

Excessive privilege. An identity has more access than its role requires. "The application service runs with administrative privileges" belongs here. The fix applies least privilege.

Broken process. A step that should catch a problem is absent or ineffective. "No peer review of deployment settings" belongs here. The fix changes the process and prevents recurrence.

Design flaw. The architecture places trust in the wrong place. "Authorization decisions are made in the client" belongs here. The fix moves the decision to the server.

Each category suggests a kind of fix. A missing check needs code or configuration. An insecure default needs a hardened baseline. A broken process needs a review step. Naming the category in internal notes is useful, but the finding should still name the specific control. A category alone is not a root cause. See [[Remediation-in-Reports]] and [[Risk-Prioritization-Report]].

When several findings share a category, check whether they also share a control. Two findings with "missing check" may be unrelated. Two findings with "insecure default" on hosts from one image are related. Group by control, not by label. The five whys method from quality engineering can help when the first explanation feels shallow.

---

## 11. Quick reference for root cause statements

A root cause statement has three qualities. It is deeper than the description. It names a control that can be changed. It states its evidence basis when the deepest detail was inferred. If any quality is missing, rewrite the statement.

Use a short test. Replace the root cause with the description. If the finding still makes sense, the root cause added nothing. Replace the root cause with a category such as broken access control. If the fix is still unclear, the statement is too general. The right statement makes the remediation obvious.

Keep blame out. Write about handlers, policies, baselines, and review steps. Do not write about careless people or lazy teams. Blame is not evidence and does not help a developer fix the problem.

Group by control, not by label. Two findings can share a category and need different fixes. Two findings can share an image or a middleware layer and need one fix. The grouping tells the client where to spend effort. See [[Risk-Prioritization-Report]].

Revisit the root cause after retest. If a fix closes one endpoint but the issue reappears elsewhere, the statement was too narrow. Update it and improve the remediation advice for future reports. See [[Retesting-Reports]].

---

## Final reminder

A root cause is a lever. Fixing a symptom closes one finding; fixing a cause closes a class. Write one or two sentences that name a changeable control and state the evidence basis. Keep blame out. Group findings by shared control rather than by shared label. Revisit the cause after retest if the issue reappears elsewhere. See [[Remediation-in-Reports]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [NIST Special Publication 800-53, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
