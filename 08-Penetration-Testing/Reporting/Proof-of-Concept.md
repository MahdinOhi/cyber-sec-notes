---
title: Proof of Concept
aliases:
  - PoC in Reports
  - Safe Proof of Concept
tags:
  - penetration-testing
  - reporting
  - validation
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: intermediate
---

# Proof of Concept

> [!info]+ Key idea
>
> A proof of concept is a small, harmless demonstration that a weakness is real. In a report it supports a finding without causing damage. The proof shows just enough to convince a reviewer, and no more.

> [!warning]+ Authorization boundary
>
> Build and run proofs of concept only in authorized labs or agreed test environments. All examples are fictional. Do not write malware, destructive payloads, credential harvesters, or code that affects third parties. A proof that creates a harmless marker is preferred over one that changes real data.

---

## 1. What a proof of concept is

A proof of concept, often shortened to PoC, is a demonstration that a weakness can be triggered. It may be a single request, a short script, a crafted file, or a configuration change. Its purpose is to verify a finding, not to exploit it as far as possible.

In reporting, the proof of concept supports three things. It shows the finding is real. It makes the reproduction steps concrete. It gives the client a test they can rerun after remediation. See [[Reproduction-Steps]] and [[Retesting-Reports]].

A proof of concept is not an exploit toolkit. An exploit is software that takes advantage of a vulnerability, often with a payload. A payload is the code or action the exploit delivers. In this vault, proofs use harmless payloads such as a printed marker or a text file in a lab. The Exploitation domain covers validation concepts; this note covers how to present the proof in a report. See `Exploitation/Exploit-vs-Vulnerability-vs-Payload.md`.

The size of a proof should match the claim. If the finding says an attacker can read another user's record, the proof reads one record. It does not extract a database. If the finding says a service can be stopped, the proof stops a lab service that is restored from a snapshot. It does not crash a production cluster.

> [!note]+ Terminology note
>
> A marker is a harmless value used to show that code ran or that a response was influenced. For example, a script might print the word `LAB_MARKER` in a response. The marker proves execution without changing data or accessing secrets.

---

## 2. Depth level 1: fundamentals in practice

A beginner can design a proof of concept with four rules.

1. Use the smallest action that shows the behavior.
2. Use harmless values and fictional data.
3. Avoid changing real system state.
4. Document exactly what the proof does and what it does not do.

Imagine a fictional lab finding where a web form reflects input into a page without encoding it. The proof submits the text `LAB_MARKER` in the search field. The response shows the text as active content in the page. That proves the behavior. The proof does not steal data or affect other users. See [[Evidence-and-Screenshots]] for capture.

A second example: a lab API with a missing ownership check. The proof sends one request for a known fictional order identifier and displays the returned record. It does not enumerate all identifiers. It reads one record and stops.

A third example: a file permission weakness on a lab host. The proof writes a marker to a temporary copy of a configuration file and observes success. It does not change the original file. Cleanup removes the copy.

Each proof is short and safe. Each has a clear observed result. Each can be rerun after a fix.

Beginners sometimes think a proof must be impressive. It must be convincing, not impressive. A single clear request is more convincing than a long script that is hard to read.

> [!important]+ The proof is evidence, not entertainment
>
> Do not include a proof that demonstrates more impact than the finding claims. If the proof shows something different from the written finding, the report is inconsistent and will fail review.

---

## 3. Depth level 2: core theory and mechanisms

A proof of concept works as a controlled experiment.

```mermaid
flowchart TD
  A["Hypothesis from finding"] --> B["Minimal safe input"]
  B --> C["Run in authorized lab"]
  C --> D["Observe result"]
  D --> E["Marker or change visible"]
  E --> F["Compare with expected secure result"]
  F --> G["Capture evidence"]
  G --> H["Document scope of proof"]
```

The diagram shows the experiment structure. The hypothesis is the finding. The input is minimal and safe. The result is observed and compared with expected secure behavior. The last step, documenting the scope of the proof, is important: the report must say what the proof did not do.

Three mechanisms make a proof acceptable. The first is minimality. A proof uses the shortest path to the observation. The second is reversibility. Any state change is undone, or the target is restored from a snapshot. The third is transparency. The report states the proof's boundaries so no reader assumes broader impact.

Proofs also interact with likelihood and severity. A reliable proof that works every time supports a higher confidence assessment. A proof that required several attempts should be described as such. Reliability is not the same as impact, but it affects how strongly the finding is stated. See [[Technical-Impact]] and [[Exploit-Reliability]] in Module 06.

A proof should be reproducible by the client. If it depends on a special tool the client does not have, provide an equivalent using a standard tool or describe the behavior in words. The goal is verification, not dependence on a specific product.

> [!note]+ Distinguish demonstration from expansion
>
> A demonstration shows access or behavior at one point. Expansion means moving to other systems or accounts. Do not expand during a proof unless the scope explicitly allows it. See [[Demonstrating-Access-vs-Impact]] in Module 08.

---

## 4. Depth level 3: technical internals

Several technical details determine whether a proof is safe and useful.

Input choice. Use fictional values and markers. Avoid real personal data. If a parameter influences a response, submit a unique marker string and show where it appears. Keep the request structure intact so the reader understands the mechanism.

Payload safety. A harmless payload prints a marker, creates a temporary file, or returns a known value. A destructive payload deletes data, stops services, or spreads. Only the first kind belongs in a report proof. If a service stop must be demonstrated, do it in an isolated lab with a snapshot and restore it.

State management. Record what the proof changed. If it created a file, list the path and the removal step. If it changed a setting, list the original value and the restore step. If nothing changed, say so.

Script structure. A small proof script should be readable. Include a comment at the top stating the purpose, the authorized environment, and the fact that it is harmless. Use clear variable names. Avoid hiding behavior in obfuscated code. A reader must be able to audit the proof before running it.

Error handling. A proof should fail safely. If the target is unreachable, it should print a clear message and stop. It should not retry aggressively or continue to other hosts. This is both a safety and an ethical requirement.

Dependencies. List any required tool or library and how to install it in the lab. Prefer standard library solutions when possible. Do not include API keys or credentials in the script. Use placeholders or environment variables.

Legal and policy notes. Some organizations prohibit certain proof types even in labs, such as anything that resembles malware. Check the rules of engagement. See [[Allowed-and-Prohibited-Activities]] in Module 02.

> [!warning]+ No malware, no credential theft, no third-party impact
>
> Do not write code that harvests credentials, persists on a system, evades monitoring, or attacks systems outside the lab. These are outside the safety boundary of this vault. A proof that needs those capabilities is not acceptable.

---

## 5. Depth level 4: practical implementation

The following fictional proof script is labeled illustrative. It reads one lab endpoint and prints a marker from the response. It changes nothing.

```python
# Purpose: demonstrate that a lab API returns a record owned by another
# lab user. Environment: authorized internal lab only. Harmless read.
# Status: NOT_TESTED - illustrative example for this note.

import urllib.request

BASE = "http://lab-api.internal.example"
ORDER_ID = "1002"          # fictional identifier of another lab user
TOKEN = "[lab token]"      # insert a lab token locally, never commit it

request = urllib.request.Request(
    f"{BASE}/v1/orders/{ORDER_ID}",
    headers={"Authorization": f"Bearer {TOKEN}"},
    method="GET",
)

with urllib.request.urlopen(request, timeout=5) as response:
    body = response.read().decode("utf-8")

print("LAB_MARKER: response received")
print("Length of response body:", len(body))
```

The objective is to show that the request returns a response for an identifier the caller should not own. The dependency is the Python standard library, so no installation is needed. The key variable is `ORDER_ID`, which is changed to the other user's fictional identifier. The bearer token is a placeholder, not a real credential. Run the script only from an authorized tester host on the lab network. Expected output is a marker line and a response length. Interpretation: a non-empty response for another user's identifier supports the finding. A common error is an unreachable host; the script raises a timeout error and stops. Limitations: it does not prove bulk access and does not change data, so the finding must remain bounded to one record. Security implication: keep the token out of version control and delete it after the test. Defensive relevance: developers can turn this into a regression test that asserts an authorization error.

A second example shows a harmless marker in a web form.

```text
PROOF DESCRIPTION - Fictional example only

Input: the text LAB_MARKER in the LAB-WEB-01 search field.
Observed: the submitted text appears as active content in the
response page.
Not observed: no other user's browser was affected, no data was read,
and no session was accessed.
Evidence: PT-2026-002-evidence-01.png.
Cleanup: none required; no state changed.
```

Explain this example in the text: it states exactly what the proof showed and what it did not. That discipline keeps the finding honest.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed against a real target. The address and token are fictional placeholders.

---

## 6. Depth level 5: advanced practice

Mature teams treat proofs as managed artifacts.

Proof library. Safe proof snippets are stored with clear labels and reuse rules. Each snippet states its authorized environment and its harmless behavior. Testers reuse them rather than writing new code under deadline pressure.

Review before execution. A second tester reads a proof before it runs. This catches unintended side effects, wrong targets, and hard-coded credentials. It is especially important for scripts that will be handed to a client.

Proof versus exploit distinction in reports. A report states that a proof was executed and what it showed. It does not claim that a full exploit chain was built unless one was. This protects the report from overclaiming.

Red team context. In an authorized red team engagement, more extensive tooling may be allowed by the rules of engagement. Even then, the report proof should be the smallest artifact that supports the finding. See [[Red-Team-vs-Blue-Team-vs-Purple-Team]] in Module 01.

Client handoff. Some clients want the proof script so they can reproduce the issue internally. Provide it with a safety note and remove all lab-specific credentials. Keep a copy in the evidence store.

Disclosure caution. A proof for a third-party product flaw must not be published before coordination. Public release can cause harm and can damage trust. See [[Responsible-Disclosure]].

> [!important]+ A proof demonstrates, it does not destroy
>
> The best proof is the smallest one that convinces a reviewer. If you can show a weakness with a printed marker, do not use a payload that changes data.

---

## 7. Common mistakes and how to avoid them

- Writing a proof that changes real data. Fix: use a marker or a copy.
- Hard-coding real credentials. Fix: use placeholders and environment variables.
- Including obfuscated code. Fix: write readable code with comments.
- Claiming more than the proof shows. Fix: state the proof's bounds.
- Using a destructive payload. Fix: choose the least disruptive demonstration.
- Forgetting cleanup. Fix: list removed files and restored settings.
- Publishing a proof before coordination. Fix: follow [[Responsible-Disclosure]].

---

## 8. How this note connects to the rest of Module 09

This note supports [[Reproduction-Steps]], [[Evidence-and-Screenshots]], [[Findings-Structure]], [[Technical-Impact]], and [[Responsible-Disclosure]]. Validation concepts are in `Exploitation/Exploit-vs-Vulnerability-vs-Payload.md` and `Exploitation/Safe-Validation-in-Labs.md`.

---

## 9. Worked example: designing a harmless proof

The following fictional scenario shows how a tester chooses a proof that convinces without harming. All values are fictional.

A tester verifies a stored script issue on LAB-WEB-01. The first idea is to submit a script that reads cookies from other users. The tester rejects it. That would affect other users and access data outside the agreed proof. It is also unnecessary. The finding is that input is rendered as active content, so the proof only needs to show that.

The tester submits the text `LAB_MARKER` in the feedback field. When the feedback page is viewed in the lab, the marker appears as active content. The proof is one request and one page view. It does not read data, change data, or affect another user. The captured screenshot shows the rendered marker. The report says exactly what was observed and what was not.

For an API authorization finding, the tester writes a short script that reads one order identifier belonging to a second lab account and prints the response length. The script changes nothing. It uses a placeholder for the lab token. It stops with a clear message if the host is unreachable. It does not loop over identifiers or try other hosts. The reader can audit the script in seconds.

For a permission finding on a lab host, the tester writes a marker to a copy of a configuration file and then removes the copy. The original file is never changed. The report states that the original was untouched. This proof demonstrates the permission gap without risking service behavior.

A reviewer checks each proof against the finding claim. The stored script proof shows active rendering, so it supports the category but not a claim of session theft. The API proof shows one cross-user read, so it supports that claim but not bulk extraction. The host proof shows a write to a copy, so it supports a permission finding but not code execution. Each finding's impact statement stays within those bounds.

---

## 10. Proof safety rules

The following rules keep proofs of concept inside the safety boundary.

Use fictional data. Markers and fictional records prove behavior. Real customer records do not add technical proof and create privacy risk.

Never harvest credentials. A proof must not collect passwords, cookies, tokens, or keys from any account. If a report needs to show that a token is exposed, redact the value and describe the exposure.

Never persist on a system. A proof must not create startup entries, scheduled tasks, or other mechanisms that survive a restart. Persistence is outside the reporting proof boundary.

Never evade monitoring. Do not disable logging, alter timestamps, or hide activity. A proof that evades detection is not a reporting artifact.

Never affect third parties. A proof must stay on authorized assets. A request that passes through a provider or a shared service must be checked against the rules of engagement. See [[Third-Party-Infrastructure]] in Module 02.

Keep code readable. A tester who cannot explain every line of a proof should not run it. Obfuscation is a warning sign. Comments at the top should state the purpose, the authorized environment, and the harmless behavior.

List dependencies. If a tool or library is needed, state how to install it in the lab. Prefer standard library solutions. Never embed a real key in a script.

Provide cleanup. If a proof creates anything, state how to remove it. If it changes state, state how to restore. A proof without cleanup is unfinished.

Coordinate before publication. A proof for a third-party flaw must not be published before the agreed disclosure date. See [[Responsible-Disclosure]].

A proof of concept is a controlled experiment whose result is evidence. Keep it small, safe, and explainable. See [[Evidence-and-Screenshots]] and [[Quality-Checklist]].

---

## 11. Quick reference for proof of concept

Before writing a proof, ask what single observation would convince a reviewer. If the answer is "a script ran," a marker is enough. If the answer is "an unauthorized record was returned," one request is enough. If the answer is "a permission was too broad," one harmless write to a copy is enough. Choose the smallest proof that answers the question.

Check the proof against five safety rules. It uses fictional data. It does not collect credentials. It does not persist on a system. It does not hide activity. It does not touch third parties. If any rule fails, redesign the proof.

Document the proof in the report with four lines. State the environment. State the action. State the observed result. State what the proof did not do. Those four lines prevent a reader from expanding the claim beyond the evidence.

Review the code before running it. A reviewer should be able to explain every line. Comments at the top state the purpose, the authorized environment, and the harmless behavior. Obfuscated code is a warning sign, not a sign of skill. See [[Evidence-and-Screenshots]].

A proof of concept is a tool for verification, not a demonstration of maximum impact. Keep it small, safe, and explainable. See [[Responsible-Disclosure]] for publication rules.

---

## Final reminder

A proof of concept demonstrates; it does not destroy. Use the smallest harmless action that convinces a reviewer. State what the proof showed and what it did not. Keep code readable and free of real secrets. A proof that is smaller, safer, and easier to explain is always better than a dramatic one. See [[Evidence-and-Screenshots]] and [[Responsible-Disclosure]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
- [CVSS v4.0 User Guide](https://www.first.org/cvss/v4.0/user-guide) — FIRST. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [FIRST Guidelines for Multi-Party Vulnerability Coordination and Disclosure](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines) — FIRST. Accessed 2026-11-26.
