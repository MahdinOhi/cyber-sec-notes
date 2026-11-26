---
title: Remediation Recommendations
aliases:
  - Report Remediation Advice
  - Fix Recommendations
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

# Remediation Recommendations

> [!info]+ Key idea
>
> A remediation recommendation tells the client exactly how to remove a weakness, how to verify the fix, and how urgent it is. Specific, actionable advice is more valuable than generic security guidance.

> [!warning]+ Authorization boundary
>
> This note teaches how to write fix advice. All examples are fictional. Do not provide instructions that weaken security, and do not recommend destructive changes without stating a backup and a rollback plan.

---

## 1. What a remediation recommendation is

A remediation recommendation is the action part of a finding. It states what the client should change to eliminate the weakness. A good recommendation is specific to the affected asset, tied to the root cause, and verifiable.

A weak recommendation says "improve security," "apply best practices," or "update the system." These give the reader no action. A strong recommendation says "add a server-side check that compares the record owner with the authenticated identity before returning an order record, and add a regression test for cross-user access." The difference is actionability. See [[Root-Cause-Analysis]].

A recommendation usually has three parts. The first is the fix itself. The second is a verification method that describes how to prove the fix worked. The third is a priority or timeframe, if the engagement agreed one. Some reports also include a temporary mitigation for cases where a permanent fix takes time.

Remediation advice should be realistic. A tester who recommends replacing an entire platform for a small configuration flaw loses credibility. Prefer the smallest effective change. Where a compensating control is reasonable, describe it and state its limits. See [[Risk-Prioritization-Report]].

The recommendation must not be written as a command to the business. It is advice. The client owns the decision and the implementation. This separation is part of professional practice. See [[Professional-Ethics-and-Legal-Responsibilities]] in Module 01.

> [!note]+ Terminology note
>
> A compensating control is a different control that reduces risk when the original fix is not immediately possible. For example, restricting an exposed management interface to a VPN is a compensating control while a permanent network redesign is planned. State that it reduces exposure but does not remove the flaw.

---

## 2. Depth level 1: fundamentals in practice

A beginner can write a recommendation with four sentences.

1. State the change that removes the weakness.
2. State where to apply it.
3. State how to verify it.
4. State what to do in the short term if the fix is delayed.

Imagine a fictional API finding. The recommendation: add an ownership check in the order handler on LAB-API-01 before returning any record. Apply it to all order retrieval paths, not just the tested endpoint. Verify by repeating the reproduction steps with two lab accounts and confirming that the second account receives an authorization error. Short term: restrict the endpoint to an internal network while the fix is deployed. That is a complete recommendation at the fundamentals level.

A second example: an exposed management console. The recommendation: place the console on a dedicated management network and require authentication from an approved jump host. Verify by testing reachability from an untrusted network. Short term: apply a source address filter.

A third example: an unsupported software version. The recommendation: upgrade to a supported release after testing in staging. Verify by confirming the installed version and rerunning the relevant checks. Short term: increase monitoring and restrict exposure.

Notice that each recommendation names a specific control and a verification step. None says "follow best practices."

> [!important]+ Match the fix to the root cause
>
> If the root cause is a missing server-side check, the fix is a server-side check. Adding a client-side restriction or a firewall rule may reduce exposure but does not remove the flaw. State this clearly. See [[Root-Cause-Analysis]].

---

## 3. Depth level 2: core theory and mechanisms

Remediation advice works as a closed loop with evidence and retest.

```mermaid
flowchart TD
  A["Root cause"] --> B["Specific fix"]
  B --> C["Verification method"]
  C --> D["Retest"]
  D --> E["Result recorded"]
  E --> F["Finding closed or reopened"]
  B --> G["Temporary mitigation"]
  G --> H["Exposure reduced"]
  H --> D
```

The diagram shows that a recommendation is not complete without a verification method. The retest needs to know what "fixed" looks like. See [[Retesting-Reports]].

Three mechanisms improve recommendations. The first is layering. A strong fix often combines several layers: correct application logic, secure default configuration, network restriction, and monitoring. Recommend the layer that removes the cause and mention supporting layers. The second is verification design. Tell the client how to check the fix without reintroducing risk. A test account with two fictional users is better than a manual attempt against real customer data. The third is effort awareness. Some fixes require a release cycle; others are a configuration change. Stating this helps the client schedule work.

Remediation advice also interacts with priority. An urgent finding may need a temporary mitigation first and a permanent fix later. A lower-priority finding may wait for the next planned release. The report should not dictate business timing but can state technical urgency. See [[Risk-Prioritization-Report]].

When several findings share a root cause, recommend one control change that closes all of them. This is more efficient and reduces the chance of inconsistent fixes. See [[Root-Cause-Analysis]].

> [!note]+ Avoid vendor-specific guesses
>
> If you do not know the exact product configuration syntax, describe the control in general terms and cite the vendor documentation as a reference. Do not invent a setting name. See [[References-in-Reports]].

---

## 4. Depth level 3: technical internals

Different weakness classes need different kinds of fix advice.

Injection flaws. Recommend parameterization or safe APIs, input validation at the correct boundary, and output encoding for the target context. Name the context, such as HTML body, attribute, script, or URL. Do not recommend a generic "sanitize input" phrase without saying where and how.

Access control flaws. Recommend server-side authorization checks that use the authenticated identity, applied consistently across endpoints. Emphasize deny by default. Mention that client-side checks are not sufficient. Reference OWASP categories as supporting context, not as the fix. See [[References-in-Reports]].

Authentication flaws. Recommend secure session handling, multi-factor authentication where appropriate, rate limiting, and secure password storage with a slow hash. Do not prescribe a specific algorithm without checking current guidance. Prefer citing OWASP and NIST sources.

Configuration flaws. Recommend a hardened baseline, removal of default credentials, restriction of management interfaces, and a build-time check to prevent regression. Name the setting type, not an invented exact key.

Dependency flaws. Recommend upgrading to a fixed version after compatibility testing, and adding automated dependency scanning to the build pipeline. State that version numbers must be verified against vendor advisories.

Network findings. Recommend segmentation, firewall rules, disabling unnecessary services, and restricting management protocols. State the network zone the control belongs to.

Cloud findings. Recommend least-privilege policies, explicit resource conditions, and removal of public access where not required. State which layer of the shared responsibility model the client controls.

Verification detail. For every class, state how to confirm the fix: repeat the reproduction steps, check the configuration, confirm the version, or review the policy. A fix without verification is an assumption. See [[Reproduction-Steps]].

> [!warning]+ Do not recommend weakening controls
>
> Never suggest disabling logging, disabling security features, or ignoring monitoring to make a test pass. A recommendation must improve security, not silence evidence.

---

## 5. Depth level 4: practical implementation

A tester can write remediation advice from a structured template. The following fictional example is labeled illustrative and contains no real data.

```text
REMEDIATION - Fictional example only

Finding: PT-2026-001
Root cause: Missing server-side ownership check in the order handler.

Recommended fix:
Add an authorization check in the order retrieval handler on LAB-API-01
that compares the record owner with the authenticated identity before
returning data. Apply the check to every order retrieval path, not only
the tested endpoint. Return an authorization error when the identities
do not match.

Supporting controls:
- Add a regression test that requests a second user's order with the
  first user's account and asserts an authorization error.
- Review other endpoints that accept identifiers from clients.

Temporary mitigation:
Until the fix is deployed, restrict the order endpoint to the internal
application network and increase logging on access failures. This
reduces exposure but does not remove the flaw.

Verification:
Repeat the steps in Reproduction Steps with two lab accounts. Confirm
that the second account receives an authorization error and that the
first account can still read its own records.

Priority: High. Schedule before the next customer release.
```

The objective is advice a developer can act on and a retester can verify. There are no code dependencies. To use the format, replace fictional details with verified context. Expected result: the client has a clear change and a clear check. A common error is to omit the verification section. Limitation: the tester may not know the client's code structure, so advice should stay at the control level. Defensive relevance: a precise recommendation reduces the chance of an incomplete fix.

A second example shows a configuration fix.

```text
Finding: PT-2026-007
Recommended fix: Update the shared host image so the service
configuration no longer grants write access to non-privileged groups.
Apply the updated image to all hosts built from it.
Verification: Repeat the permission check on each rebuilt host and
confirm the write attempt fails.
Temporary mitigation: Remove the excessive group permission on
existing hosts after confirming the service still functions.
```

Explain this example in the text: it addresses a systemic root cause across several hosts rather than fixing one machine.

> [!note]+ Validation label
>
> These examples are illustrative. Do not present them as verified configurations for a real product.

---

## 6. Depth level 5: advanced practice

Mature organizations connect remediation to engineering workflows.

Ticket integration. Each recommendation becomes a ticket with the finding identifier, owner, and due date. The ticket links back to the report. This closes the loop between assessment and implementation. See [[Report-Writing-Workflow]].

Fix validation guidance. Provide the client with a short test they can run in staging before deploying. This catches incomplete fixes early. The retest then verifies the production state.

Cost-aware options. When a perfect fix is expensive, present two options: the complete fix and a risk-reducing interim control with explicit limits. The business chooses. The tester does not hide the residual risk.

Reference to standards. Cite OWASP, NIST, or vendor guidance for the recommended control. This gives the client an authoritative source beyond the tester's opinion. See [[References-in-Reports]].

Systemic remediation. When many findings share a cause, write one recommendation for the control change and cross-reference the findings. This is more persuasive than repeating similar advice many times.

Tracking effectiveness. After remediation, track whether the finding reappears in later tests. If it does, revisit the recommendation and the root cause. This is a learning loop for the assessment program. See [[Retesting-Reports]].

> [!important]+ Advice must be actionable and verifiable
>
> A recommendation that cannot be implemented is noise. A recommendation that cannot be verified is a hope. Write both parts every time.

---

## 7. Common mistakes and how to avoid them

- Giving generic advice. Fix: name the specific control.
- Recommending a client-side fix for a server-side flaw. Fix: fix the trust boundary.
- Inventing product setting names. Fix: describe the control and cite vendor docs.
- Omitting verification. Fix: tell the client how to prove the fix.
- Ignoring temporary mitigation for urgent findings. Fix: offer a bounded interim control.
- Recommending a change that weakens monitoring. Fix: never silence controls.
- Repeating the same advice for grouped findings. Fix: write one control change.

---

## 8. How this note connects to the rest of Module 09

This note works with [[Root-Cause-Analysis]], [[Findings-Structure]], [[Risk-Prioritization-Report]], [[Retesting-Reports]], [[Reproduction-Steps]], and [[References-in-Reports]]. Analysis-side context is in `Vulnerability-Analysis/Remediation-Recommendations.md`.

---

## 9. Worked example: writing a fix that can be verified

The following fictional scenario shows how a tester turns a root cause into actionable advice. All values are fictional.

The finding is a cross-user record access issue in a lab order API. The root cause is a missing server-side ownership check in the order handler. The tester writes the recommendation in three parts.

The fix: add an authorization check in the order retrieval handler on LAB-API-01 that compares the record owner with the authenticated identity before returning data. Apply the check to every order retrieval path, not only the endpoint that was tested. Return an authorization error when the identities do not match. This is specific. It names the component, the comparison, and the scope of application.

Supporting controls: add a regression test that requests a second user's order with the first user's account and asserts an authorization error. Review other endpoints that accept identifiers from clients. These changes prevent recurrence and catch related instances.

Verification: repeat the reproduction steps with two lab accounts. Confirm that the second account receives an authorization error and that the first account can still read its own records. This tells the retester exactly what success looks like. It also tells the developer that the fix must not break legitimate access.

Temporary mitigation: until the fix is deployed, restrict the order endpoint to the internal application network and increase logging on access failures. The tester states plainly that this reduces exposure but does not remove the flaw. That sentence prevents the client from treating the mitigation as a permanent fix.

The tester rejects two weaker recommendations. "Improve API security" gives no action. "Block the affected identifier in the firewall" treats a symptom and can be bypassed by using another identifier. Both would fail review.

A second example covers a systemic configuration issue. Three lab hosts were built from an image without the agreed hardening baseline. The recommendation updates the image and adds a build-time check, then applies the updated image to all hosts built from it. Verification repeats the permission check on each rebuilt host. Temporary mitigation removes the excessive permission on existing hosts after confirming the service still functions. This recommendation closes a class of findings with one control change.

---

## 10. Qualities of strong remediation advice

Strong advice has several qualities.

Specific. It names the component, the change, and the scope. General phrases such as "follow best practices" are not advice.

Root-cause aligned. It fixes the reason the weakness exists. If the cause is a missing server-side check, a client-side change is not a fix. A firewall rule may reduce exposure but does not remove the flaw.

Verifiable. It states how to prove the fix worked. A verification step usually reuses the reproduction steps and defines the expected secure result. See [[Reproduction-Steps]].

Realistic. It prefers the smallest effective change. Recommending a platform replacement for a configuration flaw loses credibility. Where a larger change is genuinely needed, explain why.

Bounded. A temporary mitigation states its limit. A compensating control reduces risk but does not remove the weakness. The report says so.

Sourced. Where possible, cite OWASP, NIST, or vendor documentation for the recommended control. Do not invent a product setting name. Describe the control and cite the source. See [[References-in-Reports]].

Safe. It never recommends disabling logging, turning off security features, or hiding monitoring. A fix that silences evidence is not a fix.

Prioritized. It states technical urgency without dictating business timing. Urgency comes from severity, exposure, and threat intelligence. The client owns the schedule. See [[Risk-Prioritization-Report]].

Grouped. When several findings share a cause, one recommendation for the control change is better than repeated advice. Cross-reference the finding identifiers so each finding still points to its fix.

A reviewer checks that each finding has a fix and a verification method. If either is missing, the finding returns to the author. See [[Quality-Checklist]] and [[Final-Report-Review]].

---

## 11. Quick reference for remediation advice

Write four short paragraphs per finding. The first names the change and where to apply it. The second names supporting controls or a regression test. The third states how to verify the fix. The fourth states a temporary mitigation and its limit if one is needed.

Test the advice with a simple question. Could a developer start work after reading only the first paragraph? If not, the paragraph is too general. Add the component, the comparison or setting, and the scope of application.

Test the verification with a second question. Could a retester decide pass or fail without asking the developer? If not, the verification is too vague. State the steps to repeat and the expected secure result. See [[Reproduction-Steps]].

Avoid three common errors. Do not fix a server-side flaw in the client. Do not treat a compensating control as a permanent fix. Do not recommend disabling logging or monitoring. Each error leaves the real risk in place or hides the evidence.

Keep severity and urgency separate from effort. A finding can be technically urgent and slow to fix. State the urgency, then let the client schedule the work. Record business timing as a priority factor rather than changing the score. See [[Severity-Classification]] and [[Risk-Prioritization-Report]].

---

## Final reminder

Advice must be actionable and verifiable. A recommendation that cannot be implemented is noise. A recommendation that cannot be verified is a hope. Name the change, name where to apply it, state how to prove it worked, and describe any temporary mitigation with its limit. Keep severity objective and let the client own the schedule. See [[Reproduction-Steps]] and [[Quality-Checklist]].

---

## One last consideration

Remediation advice is read long after the tester has left. Write it so a developer who was not present can act without guessing. Name the component, the change, and the check. Cite a standard where one exists. If the fix is deferred, state the interim control and its limit. A recommendation that survives handoff is worth the extra paragraph.

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP, 2025 edition. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [NIST Special Publication 800-53, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
