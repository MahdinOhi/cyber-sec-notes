---
title: Reproduction Steps
aliases:
  - Steps to Reproduce
  - Finding Reproduction
tags:
  - penetration-testing
  - reporting
  - reproducibility
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Reproduction Steps

> [!info]+ Key idea
>
> Reproduction steps are a numbered, exact procedure that lets another authorized tester observe the same finding. They state the starting conditions, every action, and the expected result. Reproducibility is what turns a claim into a verifiable finding.

> [!warning]+ Authorization boundary
>
> Write reproduction steps only for authorized lab or client environments. All examples are fictional. Do not include destructive actions, credential theft, or steps that affect third parties. If a step could disrupt a service, mark it as lab-only and provide a safe alternative.

---

## 1. What reproduction steps are

Reproduction steps are the procedure section of a finding. They answer the question: if I wanted to confirm this myself, what exactly would I do? A good procedure is short, numbered, and specific. It includes the starting state, the inputs used, and the observed result.

Reproduction steps are different from a proof of concept. A proof of concept is a script, request, or artifact that demonstrates the issue. Reproduction steps explain how to use it and what to expect. See [[Proof-of-Concept]].

Reproduction steps are also different from a methodology section. Methodology describes the whole assessment. Reproduction steps describe one finding. See [[Scope-and-Methodology-Report]].

The main quality test is simple: give the steps to a colleague who was not present during the test. If they can reproduce the result without asking questions, the steps are good. If they ask which account, which endpoint, or which value to change, the steps need more detail.

Reproduction steps also serve the retest. After remediation, the retester follows the same steps to see whether the behavior changed. A clear procedure makes retesting fast and objective. See [[Retesting-Reports]].

> [!note]+ Terminology note
>
> Starting conditions describe the state required before step one: a valid account, a network position, a specific setting, or a known identifier. Starting conditions belong at the top of the procedure so the reader can prepare.

---

## 2. Depth level 1: fundamentals in practice

A beginner can write reproduction steps with a five-part pattern.

1. State the starting conditions.
2. Number each action in order.
3. Use exact names for endpoints, parameters, files, and values.
4. State the result observed at the key step.
5. State the expected secure result for comparison.

Imagine a fictional API finding. Starting conditions: a low-privilege lab account and a known order identifier belonging to another lab user. Steps: log in, capture a normal request, replace the identifier, resend the request, observe the response. Result: the response contains the other user's record. Expected secure result: the server denies the request. That is a complete reproduction procedure at the fundamentals level.

A second example: a configuration finding. Starting conditions: access to the lab host as a non-privileged user. Steps: read the configuration file, note the permission value, attempt to write a harmless marker file, observe the result. Result: the write succeeds. Expected secure result: the write is denied. The proof is harmless because it creates only a marker file in the lab and is removed afterward.

A third example: a network finding. Starting conditions: tester host on the internal lab network. Steps: send the defined request to the lab service, observe the response, repeat three times. Result: the service stops responding on each attempt. Expected secure result: the service rejects the malformed request and continues to respond. The steps note that a snapshot was taken before testing.

Notice that every step is observable. No step says "try harder" or "use appropriate tools." Vagueness destroys reproducibility.

> [!important]+ Write for a stranger
>
> Assume the reader has no memory of the engagement. Name every asset, account, and value. A step that seems obvious to you may be ambiguous to someone else.

---

## 3. Depth level 2: core theory and mechanisms

Reproduction steps work as an algorithm. An algorithm is a finite sequence of well-defined actions that produces a result.

```mermaid
flowchart TD
  A["Starting conditions"] --> B["Step 1 action"]
  B --> C["Step 2 action"]
  C --> D["Key observation step"]
  D --> E["Observed result"]
  D --> F["Expected secure result"]
  E --> G["Compare"]
  F --> G
  G --> H["Conclusion"]
  H --> I["Evidence reference"]
```

The diagram shows that reproduction is a comparison. The procedure produces an observed result. The expected secure result is stated separately. Comparing them yields the conclusion. Evidence is attached at the end. See [[Evidence-and-Screenshots]].

Three mechanisms make steps reliable. The first is determinism. Each step should have one clear outcome. If a step depends on timing or chance, say so and describe how many attempts were made. The second is minimality. Remove steps that do not affect the result. A short procedure is easier to follow and less likely to cause harm. The third is safety. A proof should demonstrate the issue with the least disruptive action. In a lab, a service stop may be acceptable with a snapshot. In production, a non-disruptive check is required.

Reproduction steps also document preconditions implicitly. An account requirement shows Privileges Required. A requirement that a user click something shows User Interaction. A race condition shows Attack Requirements. These details help the score maker. See [[CVSS-Scoring-in-Reports]].

The steps must match the root cause. If the root cause is a missing ownership check, the key step changes the identifier. If the root cause is a weak password policy, the key step attempts a weak value in the lab. Alignment between steps, root cause, and evidence is a core review check. See [[Root-Cause-Analysis]].

> [!note]+ Numbering discipline
>
> Use a numbered list, not bullets. Each number is one action. If an action has sub-details, place them in a sentence under the number. This makes it easy to refer to "step 3" during review or retest.

---

## 4. Depth level 3: technical internals

Precise reproduction steps require attention to technical detail.

Exact request description. For web and API findings, name the method, path, parameters, and changed values. Do not paste a live session token. Use a placeholder such as `[lab token]`. Include only the headers that matter to the behavior. See [[References-in-Reports]] for citation of standards.

Command description. For network or host findings, give the command syntax and explain each important flag in a nearby note. Do not introduce a new tool without explaining its purpose. Full tool documentation belongs in Module 05 (`05-Linux-and-Ethical-Hacking-Tools/`). In a report, a short explanation is enough.

State and cleanup. If a step changes system state, state what to restore. For a marker file, give the removal step. For a service stop, state that a snapshot was restored. Cleanup is part of responsible testing and belongs in the procedure. See [[Cleanup-and-Restoration]] in Module 08.

Safety labels. If a step is destructive in principle, label it lab-only. Provide a non-destructive alternative for production where one exists. If no safe alternative exists, do not include the step in a production engagement. See [[Denial-of-Service-Restrictions]] in Module 02.

Repeatability. If the result occurred three out of five attempts, say so. Reliability is technical information, not a detail to hide. A low-reliability proof should not be presented as deterministic. See [[Exploit-Reliability]] in Module 06.

Expected result. State the secure behavior explicitly. This helps the retester judge success. Without it, a retester may not know whether the fix worked.

Evidence reference. At the end, point to the evidence file identifier. The reader can then compare the described result with the captured artifact. See [[Evidence-and-Screenshots]].

> [!warning]+ No real secrets in steps
>
> Replace real tokens, cookies, passwords, and keys with placeholders. The procedure remains clear without exposing credentials. Keep the original values only in the controlled evidence store if needed at all.

---

## 5. Depth level 4: practical implementation

A tester can write a reproduction procedure from the activity log. The following fictional example is labeled illustrative and contains no real data.

```text
REPRODUCTION STEPS - Fictional example only

Finding: PT-2026-001
Asset: LAB-API-01

Starting conditions:
- A low-privilege lab account on LAB-API-01.
- The identifier of an order belonging to a different lab user.
- Tester host on the internal lab network.

1. Log in with the low-privilege lab account and record the session
   value in a local variable named [lab token]. Do not share the value.
2. Send GET /v1/orders/1001 with header Authorization: Bearer
   [lab token]. Confirm the response shows your own order.
3. Send GET /v1/orders/1002 with the same header. The identifier 1002
   belongs to the second lab user.
4. Observe that the response contains the second user's order details.
5. Send GET /v1/orders/9999 to confirm the server returns a not-found
   response for a nonexistent identifier.

Observed result: Step 4 returns a record owned by another lab user.
Expected secure result: Step 4 returns an authorization error.
Evidence: PT-2026-001-evidence-01.txt.
Cleanup: No data was changed. The lab session was closed at the end.
```

The objective is a procedure a colleague can follow exactly. There are no code dependencies. To use the format, replace fictional values with verified ones. Expected result: independent reproduction. A common error is to skip step 2, which establishes the baseline. Limitation: steps written for a lab may not transfer to production configuration. Defensive relevance: developers can turn the steps into an automated regression test.

A second example shows a safe host-level procedure.

```text
Finding: PT-2026-007
Asset: LAB-LINUX-01

Starting conditions: a local lab account, and a snapshot taken before
testing.

1. Log in as the lab user.
2. List the permissions of /opt/labapp/config.ini.
3. Note that the file is writable by the lab user's group.
4. Append a harmless marker string to a copy of the file, not the
   original, and observe that the write succeeds.
5. Remove the copy.

Observed result: Step 4 succeeds.
Expected secure result: The lab user cannot write the configuration.
Evidence: PT-2026-007-evidence-01.txt.
Cleanup: The copy was removed. No original file was changed.
```

Explain this example in the text: it demonstrates a permission weakness without changing the real configuration. That is the correct approach when a harmless proof exists.

> [!note]+ Validation label
>
> These procedures are illustrative. Do not present them as executed commands or captured output from a real engagement.

---

## 6. Depth level 5: advanced practice

Mature teams refine reproduction steps for scale and safety.

Step libraries. Common starting sequences, such as logging in and capturing a request, are stored as shared snippets. Findings reference the snippet and list only the unique steps. This reduces repetition and errors.

Variants. A finding may have several reproduction paths: unauthenticated, low privilege, and high privilege. Each variant has its own steps and result. This shows how prerequisites change impact.

Automation. Reproduction steps can become a script that a retester runs. The script must be harmless and scoped. Keep the human-readable steps as the authoritative version; automation supports it.

Cross-reference to root cause. Each step maps to a part of the root cause. Reviewers can see that the procedure actually exercises the claimed cause. See [[Root-Cause-Analysis]].

Retest reuse. The retest report repeats the original steps verbatim and records the new result. Changing the steps during retest destroys comparability. If a step must change, explain why. See [[Retest-Report-Template]].

Client-specific sanitization. Some clients require that steps not reveal internal naming. The tester can use generic labels while keeping the procedure precise. This is a disclosure decision, not a reason to make steps vague.

> [!important]+ Reproducibility is the core of a finding
>
> If another person cannot repeat the steps, the finding is not verified. Spend the time to write the procedure well. It pays off in review, remediation, and retest.

---

## 7. Common mistakes and how to avoid them

- Using bullets instead of numbered steps. Fix: number every action.
- Skipping starting conditions. Fix: list accounts, network, and values first.
- Omitting the expected secure result. Fix: state it explicitly.
- Including real tokens. Fix: use placeholders.
- Hiding failed attempts. Fix: state reliability honestly.
- Leaving out cleanup. Fix: add a cleanup line when state changed.
- Changing steps between test and retest. Fix: reuse them verbatim.

---

## 8. How this note connects to the rest of Module 09

This note supports [[Findings-Structure]], [[Evidence-and-Screenshots]], [[Proof-of-Concept]], [[Technical-Impact]], [[Retesting-Reports]], and [[Quality-Checklist]]. Reliability concepts are in `Exploitation/Exploit-Reliability.md`.

---

## 9. Worked example: improving a procedure

The following fictional scenario shows how reproduction steps improve under review. All values are fictional.

A tester writes a first draft for an API finding. It says: "Log in and try to access another user's order." The reviewer rejects it. It does not name the account, the endpoint, the identifier, or the expected result. A colleague could not follow it.

The second draft adds detail: "Log in with a low-privilege account. Send a GET request to /v1/orders/{id} with another user's identifier. Observe the response." This is better but still incomplete. It does not state how the baseline is established, what token is used, or what the secure behavior should be.

The third draft passes. It starts with starting conditions: a low-privilege lab account, a known second-user identifier, and a tester host on the internal lab network. It numbers five steps. Step one logs in and stores a session value as `[lab token]`. Step two sends a request for the tester's own order to establish a baseline. Step three sends the request with the second user's identifier. Step four records the observed result. Step five sends a request for a nonexistent identifier to confirm the normal not-found behavior. The procedure ends with an expected secure result, an evidence identifier, and a cleanup line.

The tester writes a second procedure for a host-level finding. Starting conditions include a local lab account and a snapshot taken before testing. The steps list the permission check, the write attempt to a copy of the file, and the removal of the copy. The observed result is that the write succeeded. The expected secure result is denial. Cleanup says the copy was removed and the original file was unchanged.

A reviewer checks both procedures against the captured evidence. The evidence for the API finding shows the changed identifier. The evidence for the host finding shows the permission value. Both match the steps. The procedures are now ready for the report and for a later retest.

---

## 10. Writing safe and repeatable steps

Reproduction steps must be safe even when they describe a weakness.

Use the least disruptive action. If a marker proves execution, use a marker. If a single record proves an access control failure, read one record. If a permission flaw can be shown with a copy of a file, do not change the original. A proof that is safer is also easier to approve. See [[Proof-of-Concept]].

State the cleanup. Any change to system state needs a restoration step. A temporary file is removed. A copied configuration is deleted. A service that was stopped is restored from a snapshot. A lab session is closed. Cleanup is part of the procedure, not an afterthought. See [[Cleanup-and-Restoration]] in Module 08.

Label lab-only steps. If a step would be disruptive in a production environment, say so. Provide a non-destructive alternative if one exists. If none exists, do not include that step in a production engagement. This is a scope decision, not a writing style choice. See [[Denial-of-Service-Restrictions]] in Module 02.

State reliability. If the result occurred three times in five attempts, say so. A deterministic claim based on an unreliable proof will fail review. Reliability belongs in the procedure notes and in the technical explanation. See `Exploitation/Exploit-Reliability.md`.

Avoid real secrets. Use placeholders for tokens and cookies. A procedure that contains a real session value is both unsafe and likely to break when the session expires. The reader can insert a fresh local value.

Keep steps reusable for retest. The retest report copies the same steps verbatim. If the environment changed, the retest adds a change note rather than editing the original steps. This preserves comparability. See [[Retesting-Reports]].

Explain each command briefly. If a step uses a command, state its purpose and the meaning of the important flags. Full tool documentation is not repeated here; use path text such as `05-Linux-and-Ethical-Hacking-Tools/`. A step that a reader cannot understand is not reproducible.

These habits turn a procedure into a reliable test artifact. See [[Quality-Checklist]] for the broader review standard.

---

## 11. Quick reference for reproduction steps

Write the procedure as an algorithm. Starting conditions come first. Then one numbered action per line. Then the observed result. Then the expected secure result. Then the evidence reference. Then the cleanup note. This order is easy to follow and easy to review.

Test the procedure with a colleague. If they ask a question, the procedure has a gap. Common gaps include the account to use, the exact endpoint, the value to change, the tool required, and the meaning of a result. Fill each gap before delivery.

Keep the proof harmless. A marker is enough to show execution. One record is enough to show an access control failure. A copy of a file is enough to show a permission flaw. A proof that changes less is easier to authorize and easier to repeat. See [[Proof-of-Concept]].

Use the same steps in the retest. The retest report copies them verbatim and records the new result. If the environment changed, add a change note rather than rewriting the steps. Comparability is the reason for the discipline. See [[Retesting-Reports]].

A procedure with no expected secure result is unfinished. The retester needs to know what a fixed state looks like. State it in one sentence at the end. See [[Quality-Checklist]].

---

## Final reminder

Write reproduction steps for a stranger. Name the account, the endpoint, the values, and the expected result. Number every action. Add cleanup when state changes. Reuse the same steps in the retest so the comparison is meaningful. A procedure that needs explanation at delivery is not finished. See [[Retesting-Reports]] and [[Quality-Checklist]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [PortSwigger Web Security Academy documentation](https://portswigger.net/web-security) — PortSwigger. Accessed 2026-11-26.
