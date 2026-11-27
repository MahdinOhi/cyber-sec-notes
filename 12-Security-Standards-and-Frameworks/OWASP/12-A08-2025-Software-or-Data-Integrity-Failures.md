---
title: A08 2025 Software or Data Integrity Failures
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - top-10
  - integrity
  - deserialization
  - ci-cd
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/
  - https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html
---

# A08:2025 Software or Data Integrity Failures

> [!info]+ Key idea
>
> Software or data integrity failures happen when code or data from an untrusted source is treated as trusted. This category covers unsigned updates, untrusted plugins, weak pipelines, and insecure deserialization at a lower level than supply chain failures.

## Position and Data

A08 stays eighth. The 2025 name changes slightly from Software and Data Integrity Failures to Software or Data Integrity Failures. OWASP maps 14 Common Weakness Enumerations (CWEs) to it. The average incidence rate is 2.75% and the maximum is 8.98%. The data includes about 501,000 occurrences and 3,331 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 7.11 and the average impact score is 4.79, one of the highest in the list.

Notable CWEs include CWE-829 Inclusion of Functionality from Untrusted Control Sphere, CWE-915 Improperly Controlled Modification of Dynamically-Determined Object Attributes, and CWE-502 Deserialization of Untrusted Data.

## Definition and Scope

Integrity means that data has not been changed without authorization. An integrity failure occurs when a system accepts code or data without verifying where it came from and whether it was altered.

A08 focuses on trust boundaries at the level of individual artifacts and objects. This distinguishes it from [[07-A03-2025-Software-Supply-Chain-Failures|A03]], which covers the broader ecosystem of dependencies, build systems, and distribution. A03 asks whether the whole chain is managed. A08 asks whether a specific artifact or object was verified before use.

Typical situations include the following.

- An application loads a plugin from a repository that anyone can publish to.
- An auto-update mechanism downloads code and runs it without a signature check.
- A build pipeline pulls code from an untrusted location and deploys it.
- An application deserializes an object supplied by a client.
- A cookie carries state that the server trusts without a signature.
- A domain name points a support subdomain at a provider, causing authentication cookies to be sent to that provider.

## Root Cause

The root cause is an implicit trust assumption. The developer assumes that data from a familiar source is safe.

Plugins and modules are often treated as extensions rather than code. Yet they run with the privileges of the application. A package downloaded from a website rather than a trusted manager has no provenance and no signature. A content delivery network may be compromised. A repository may allow anyone to publish.

Auto-update mechanisms are a special case. They are designed to fetch and run code automatically. If the update is not signed, an attacker who can alter the download channel can run arbitrary code on every installation. Consumer routers and set-top boxes have historically shipped unsigned firmware, and remediation may require hardware replacement.

Deserialization is a different mechanism with the same root cause. Serialization converts an object into a format that can be stored or sent. Deserialization rebuilds the object. Some formats can instantiate classes and invoke methods during reconstruction. If an attacker controls the serialized bytes, they can trigger behavior chosen during reconstruction. The Java serialized object signature in base64, which begins with the characters rO0, is a well-known indicator.

## Attack Surface

- Plugin and extension repositories.
- Content delivery networks and third-party script hosts.
- Auto-update and firmware update channels.
- Build and deployment pipelines.
- Serialized objects in cookies, request bodies, cache entries, and message queues.
- Cookies and hidden fields used to store client state.
- Domain name mappings that route traffic to third-party providers.
- Infrastructure as code modules from external sources.
- Container base images and their update mechanisms.

## Technical Mechanism

The diagram below shows two trust violations.

```mermaid
flowchart TD
  U["Client sends serialized state"] --> APP["Application deserializes without verification"]
  APP --> OBJ["Attacker-chosen object created"]
  OBJ --> RCE["Code execution on server"]
  UPD["Update server compromised"] --> DL["Application downloads update"]
  DL --> NOSIG["No signature verification"]
  NOSIG --> RUN["Malicious code runs everywhere"]
  SIG["Verify signature and provenance"] --> SAFE["Trusted update applied"]
  JSON["Use data-only format"] --> SAFE2["No object construction"]
```

The upper path shows deserialization leading to object construction and code execution. The middle path shows an unsigned update leading to widespread code execution. The lower paths show the defenses: verify signatures and provenance for artifacts, and use data-only formats such as JSON for state.

Mass assignment is a related mechanism. It appears as CWE-915. A framework binds request fields to object properties automatically. If the binding is unrestricted, an attacker can set properties the developer never intended, such as an isAdmin flag. The fix is an explicit allow-list of bindable properties.

## Vulnerable Local Example

The following Python example uses `pickle`, a serialization format that can execute code during deserialization. It runs locally with synthetic data.

Purpose: demonstrate why untrusted deserialization is dangerous. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import pickle
import base64

def load_state(blob):
    return pickle.loads(base64.b64decode(blob))

state = {"theme": "light", "role": "user"}
blob = base64.b64encode(pickle.dumps(state)).decode()
print("Encoded state:", blob)
print("Loaded:", load_state(blob))
```

`load_state` rebuilds whatever object the blob describes. `pickle` can call functions during reconstruction, so a crafted blob can run commands. The example only carries a harmless dictionary, but the mechanism is the same.

Expected output format: a base64 string and a dictionary. Security considerations: never load a pickle from an untrusted source. Limitations: this is a local demonstration, not an exploit. Testing method: run the script and confirm the dictionary is reconstructed; then note that changing the blob to a crafted payload would change behavior.

## Secure Local Example

The corrected version uses JSON, a data-only format, and an explicit property allow-list.

```python
import json
import hmac
import hashlib

SECRET = b"synthetic-local-key"
ALLOWED = {"theme", "language"}

def sign(data):
    payload = json.dumps(data, sort_keys=True).encode()
    return hmac.new(SECRET, payload, hashlib.sha256).hexdigest()

def load_state(text, signature):
    expected = sign(json.loads(text))
    if not hmac.compare_digest(expected, signature):
        raise ValueError("state integrity check failed")
    data = json.loads(text)
    return {k: v for k, v in data.items() if k in ALLOWED}

state = {"theme": "light", "role": "admin"}
text = json.dumps(state, sort_keys=True)
signature = sign(state)
print(load_state(text, signature))
```

JSON does not construct arbitrary objects. An HMAC over the canonical payload detects tampering. The allow-list removes the role field, so a client cannot set it. The key is a synthetic local value; production should read it from a secret store.

Expected output format: a dictionary containing only the allowed key. Limitations: HMAC requires shared secret management; a stateless client cannot keep the secret. For client-side state, prefer server-side sessions. Testing method: modify the text before verification and confirm the integrity check fails.

## Detection

Detection looks for trust assumptions.

In code review, search for deserialization of data from requests, cookies, or queues. Search for dynamic loading of code from URLs. Search for update checks without signature verification. Search for model binding that accepts all request fields. Search for cookies that carry privileges or state without a signature.

In infrastructure review, check pipeline sources, repository publishing permissions, and container image origins. Check whether artifacts are promoted rather than rebuilt. Check whether deployment verifies signatures.

Monitoring can detect unusual outbound connections from a component after an update, unexpected new files, or a process spawning a shell. These signals often appear after malicious code executes.

## Testing in a Local Lab

1. Send a serialized blob to a local endpoint and confirm the application rejects it.
2. Add an administrator field to a local request body and confirm it is ignored.
3. Modify signed local state and confirm rejection.
4. Serve a local unsigned update and confirm the client refuses it.
5. Serve a locally signed update and confirm acceptance.
6. Check that the pipeline pulls dependencies only from the approved source.
7. Confirm that branch protection requires review before a build definition changes.
8. Check that a support subdomain does not receive authentication cookies.

Keep all tests local and use synthetic artifacts.

## Mitigation and Controls

OWASP recommends the following.

- Use digital signatures or similar mechanisms to verify that software and data come from the expected source and were not altered.
- Consume libraries only from trusted repositories. For higher risk, host an internal known-good repository.
- Use a review process for code and configuration changes.
- Give the build pipeline proper segregation, configuration, and access control.
- Do not accept unsigned or unencrypted serialized data from untrusted clients without an integrity check or signature.
- Prefer data-only formats and explicit property allow-lists.
- Route outbound fetches through controls that verify destination and integrity.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-345 | Insufficient verification of data authenticity | Digital signature or HMAC |
| CWE-494 | Download of code without integrity check | Signed updates |
| CWE-502 | Deserialization of untrusted data | Data-only formats and type restrictions |
| CWE-565 | Reliance on cookies without validation | Server-side state or signed cookies |
| CWE-829 | Inclusion from untrusted control sphere | Trusted repositories and review |
| CWE-915 | Improperly controlled object attribute modification | Explicit property allow-list |

These weaknesses map to ASVS V10 Malicious File Protection and V13 Configuration; see [[27-ASVS|ASVS]].

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in software or data integrity failures. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local application that stores state in a serialized cookie A tester decodes a local cookie, changes a role field, and re-encodes it. The application accepts the modified value and grants administrative access. A second test serves an unsigned update to a local client, which installs it without complaint. Both failures come from treating external artifacts as trusted.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For software or data integrity failures, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. software or data integrity failures matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

## Common Misconceptions

A finding does not prove negligence. It usually proves that a decision was not visible to the team. A standard tool will not find every issue, because tools find patterns they have been taught. Documentation is not enforcement. Fixing one endpoint does not fix a category; the fix belongs in a shared policy. Severity is not fixed: the same weakness in a lab and in a payment system has different consequences.

## Practice Exercises

1. Write a one-page threat model for the local scenario. Name the asset, actor, boundary, and control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm a test catches it.
5. Write an exception record with an owner and an expiry date.
6. Explain the control to a colleague who has not read this note.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for software or data integrity failures. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[07-A03-2025-Software-Supply-Chain-Failures|A03]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. software or data integrity failures matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on software or data integrity failures.

The first is that a finding proves negligence. It usually proves that a decision was not visible to the team. A clearer process would have surfaced the decision earlier.

The second is that a standard tool will find the issue. Tools find patterns they have been taught. Root causes that depend on business context often need a human test. A scanner result is a lead, not a verdict.

The third is that documentation is the same as enforcement. A written rule that no code checks is a statement of intent. It is useful, but it is not a control.

The fourth is that fixing one endpoint fixes the category. A category is a class of root causes. A fix belongs in a shared component or policy so that other endpoints inherit it.

The fifth is that severity is fixed. The same weakness in a personal lab and a payment system has different consequences. Risk depends on the asset and the exposure.

## Practice Exercises

Use a local environment for all exercises. Do not scan a system you do not own.

1. Write a one-page threat model for the local scenario described earlier. Name the asset, the actor, the boundary, and the control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm that a test catches it.
5. Write an exception record for a case where the control must be bypassed. Include an expiry date.
6. Explain the control to a colleague who has not read this note. If they cannot describe the boundary, the explanation needs work.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for software or data integrity failures: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[07-A03-2025-Software-Supply-Chain-Failures|A03]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Common Mistakes

- Treating a plugin repository as inherently safe.
- Skipping signature verification because the transport uses HTTPS.
- Deserializing client state for convenience.
- Binding all request fields to a model object.
- Assuming a familiar domain name is a trusted provider.
- Rebuilding artifacts per environment instead of promoting a verified one.

## Relationship to Other Notes

A08 complements [[07-A03-2025-Software-Supply-Chain-Failures|A03]]. A03 is the ecosystem view; A08 is the artifact and object view. A08 connects to [[19-API3-Broken-Object-Property-Level-Authorization|API3]] through mass assignment and to [[26-API10-Unsafe-Consumption-of-APIs|API10]] through trust in third-party data.

## Summary

Integrity failures come from trusting code or data without verification. The defenses are signatures and provenance for artifacts, trusted repositories, controlled pipelines, data-only formats, and explicit property allow-lists.

## References

- [OWASP Top 10 2025: A08 Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Infrastructure as Code Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Infrastructure_as_Code_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [CWE-502 Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html) — MITRE. Accessed 2026-11-27.
- [SAFECode Software Integrity Controls](https://safecode.org/publication/SAFECode_Software_Integrity_Controls0610.pdf) — SAFECode. Accessed 2026-11-27.
