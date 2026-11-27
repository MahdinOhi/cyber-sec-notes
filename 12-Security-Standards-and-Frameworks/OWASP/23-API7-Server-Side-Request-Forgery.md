---
title: API7 Server Side Request Forgery
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - api-security
  - ssrf
  - request-forgery
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/
  - https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/
  - https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
---

# API7:2023 Server Side Request Forgery

> [!info]+ Key idea
>
> Server-side request forgery happens when an API fetches a remote resource from a user-supplied address without validation. The attacker makes the server send a request from a privileged network position.

## Position and Description

API7 is the seventh risk in the OWASP API Security Top 10 2023. OWASP states that server-side request forgery (SSRF) flaws occur when an API fetches a remote resource without validating the user-supplied uniform resource identifier (URI). This enables an attacker to coerce the application to send a crafted request to an unexpected destination, even when protected by a firewall or a virtual private network (VPN).

In the web Top 10 2025, SSRF was folded into [[05-A01-2025-Broken-Access-Control|A01 Broken Access Control]]. It was A10 in the 2021 web edition. The API list keeps it as a separate risk because APIs often fetch remote resources by design.

## Definition

SSRF is a confused deputy problem. The attacker cannot reach an internal service directly. The application can. The attacker supplies a destination and the application makes the request.

The response may be returned to the attacker, which is a direct SSRF. It may not be returned, which is a blind SSRF. In a blind case the attacker infers success through timing, error differences, or side effects.

A cloud metadata service is a common target. Cloud providers expose an address that returns temporary credentials to a running instance. If an application can fetch that address and return the response, an attacker may obtain credentials.

## Root Cause

The root cause is trusting a destination supplied by the caller.

Developers often treat a URL as data. They pass it to an HTTP client and return the result. The code does not ask whether the destination is appropriate. An HTTP client will happily connect to a loopback address, a private network address, or a link-local metadata address.

A second cause is weak validation. A string check for "localhost" is easy to bypass with an alternative representation, a decimal address, a redirect, or DNS rebinding.

A third cause is following redirects. An application may validate the first address and then follow a redirect to a forbidden destination. Each hop needs its own check.

## Attack Surface

- URL preview and link unfurling features.
- Image, document, or media import by URL.
- Webhook configuration and test buttons.
- Report generators that fetch templates.
- Document conversion services.
- Proxy endpoints that fetch remote content.
- Any parameter named url, uri, target, feed, or callback.
- Features that accept a hostname for health checks.

## Technical Mechanism

The diagram below shows the request path and the checks needed.

```mermaid
flowchart TD
  A["Attacker supplies URL"] --> APP["API fetch function"]
  APP --> V1{"Scheme allowed?"}
  V1 -->|"No"| R1["Reject"]
  V1 -->|"Yes"| V2["Resolve hostname to addresses"]
  V2 --> V3{"Addresses in private ranges?"}
  V3 -->|"Yes"| R2["Reject"]
  V3 -->|"No"| CON["Connect to pinned address"]
  CON --> V4{"Redirect encountered?"}
  V4 -->|"Yes"| V2
  V4 -->|"No"| RET["Return response"]
  P["Outbound proxy"] --> CON
```

The check loop resolves the hostname, rejects private addresses, pins the validated address, and revalidates every redirect. An outbound proxy enforces the policy independently.

## Vulnerable Local Example

Purpose: demonstrate unvalidated URL fetching locally. Prerequisites: Python 3.8. Dependencies: none. Code validation: `NOT_TESTED` unless run locally.

```python
from urllib.request import urlopen

def fetch_preview(url):
    with urlopen(url, timeout=2) as response:
        return response.read(200)

print(fetch_preview("http://127.0.0.1:8080/internal-status"))
```

The function connects to whatever address the caller supplies. A local internal service can be reached. A cloud metadata address would also be reachable in a real environment.

Expected output format: bytes from the local endpoint or an exception. Security considerations: use only local addresses you control. Limitations: no redirect or DNS handling is shown. Testing method: point the function at a local service and confirm data is returned.

## Secure Local Example

```python
import ipaddress
import socket
from urllib.parse import urlparse
from urllib.request import urlopen

ALLOWED_SCHEMES = {"http", "https"}
ALLOWED_HOSTS = {"localhost", "127.0.0.1"}

def validated_addresses(host):
    infos = socket.getaddrinfo(host, None)
    return {ipaddress.ip_address(info[4][0]) for info in infos}

def fetch_preview(url):
    parsed = urlparse(url)
    if parsed.scheme not in ALLOWED_SCHEMES:
        raise ValueError("scheme not allowed")
    if parsed.hostname not in ALLOWED_HOSTS:
        raise ValueError("host not allowed")
    addresses = validated_addresses(parsed.hostname)
    if any(addr.is_private or addr.is_loopback or addr.is_link_local for addr in addresses):
        raise ValueError("destination not allowed")
    with urlopen(url, timeout=2) as response:
        return response.read(200)
```

The secure version checks scheme, host, and resolved addresses. It rejects private, loopback, and link-local ranges. A local allow-list demonstrates the pattern; production should use a proper allow-list of business destinations and an outbound proxy.

Expected output format: bytes from an allowed local service or a ValueError. Limitations: the example does not pin the resolved address or handle redirects; both are required in production. Testing method: pass an external host and confirm rejection.

## Detection and Testing

Review every function that accepts a URL or hostname. Look for a validation step before the network call. Look for redirect handling. Look for a proxy.

Test locally with the following cases.

1. Request a loopback address and confirm rejection.
2. Request a private network address and confirm rejection.
3. Use a decimal or hexadecimal form of an address and confirm rejection.
4. Use a URL that redirects to a blocked address and confirm rejection on the second hop.
5. Use a hostname that resolves to a private address and confirm rejection.
6. Use an unsupported scheme such as file and confirm rejection.
7. Confirm outbound requests pass through the proxy.
8. Confirm blocked attempts are logged and alerted.

## Mitigation and Controls

- Prefer an allow-list of destinations over a deny-list.
- Validate scheme, host, and resolved address.
- Block private, loopback, link-local, and reserved ranges.
- Resolve before connecting and pin the address.
- Disable redirects or revalidate each hop.
- Use an outbound proxy that enforces the same policy.
- Require authentication for cloud metadata services where possible.
- Do not return raw responses from internal services.
- Log and alert on blocked destinations.

## A Worked Local Scenario

Imagine a local link preview feature that fetches a caller-supplied address. A preview endpoint accepts a URL and returns page metadata. A tester supplies a loopback address for a local internal service and receives a response. A second tester uses a hostname that resolves to a private address. A third uses an allowed address that redirects to a blocked one. Each variant exploits a different gap in validation.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Destination allow-list Permit only business-approved destinations instead of blocking known bad ones.
2. Address validation Resolve names and reject private, loopback, link-local, and reserved ranges.
3. Address pinning Connect to the validated address so DNS cannot change between check and use.
4. Redirect revalidation Validate every hop rather than only the first.
5. Outbound proxy Route fetches through a proxy that enforces the policy independently.
6. Metadata protection Require authentication for cloud metadata where the platform supports it.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to server-side request forgery.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Request a loopback address
2. Request a private address
3. Use an alternative numeric form
4. Follow a redirect to a blocked address
5. Use a hostname resolving to a private address
6. Use a non-HTTP scheme
7. Confirm proxy use
8. Confirm blocked attempts are logged

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Checking only the hostname string
- Following redirects after one check
- Using a deny-list
- Ignoring DNS rebinding
- Returning raw internal responses

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for server-side request forgery defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[05-A01-2025-Broken-Access-Control|A01]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Background and Evolution

Understanding server-side request forgery is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about server-side request forgery is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local link preview feature that fetches a caller-supplied address A preview endpoint accepts a URL and returns page metadata. A tester supplies a loopback address for a local internal service and receives a response. A second tester uses a hostname that resolves to a private address. A third uses an allowed address that redirects to a blocked one. Each variant exploits a different gap in validation.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For server-side request forgery, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does server-side request forgery protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[05-A01-2025-Broken-Access-Control|A01]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. server-side request forgery matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on server-side request forgery.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for server-side request forgery: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[05-A01-2025-Broken-Access-Control|A01]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Common Mistakes

- Checking only the hostname string.
- Following redirects after one validation.
- Using a deny-list instead of an allow-list.
- Ignoring DNS rebinding.
- Allowing file and other non-HTTP schemes.
- Returning internal responses to the caller.

## Relationship to Other Notes

API7 maps to A01:2025 in the web list through [[05-A01-2025-Broken-Access-Control|Broken Access Control]]. It also relates to [[26-API10-Unsafe-Consumption-of-APIs|API10]], where third-party data introduces risk. The SSRF discussion in A01 covers additional detail.

## Summary

SSRF turns the API server into a proxy for the attacker. The defense is destination validation at every hop, address pinning, blocked private ranges, an outbound proxy, and monitoring.

## References

- [OWASP API Security Top 10 2023: API7 Server Side Request Forgery](https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [CWE-918 Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html) — MITRE. Accessed 2026-11-27.
- [OWASP Top 10 2025 Introduction: SSRF rolled into A01](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP Top 10 Team. Accessed 2026-11-27.
