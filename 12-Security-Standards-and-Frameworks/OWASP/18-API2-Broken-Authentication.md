---
title: API2 Broken Authentication
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - authentication
  - tokens
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/
  - https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html
  - https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/
---

# API2:2023 Broken Authentication

> [!info]+ Key idea
>
> Broken authentication in APIs means tokens or identity mechanisms are implemented badly. Attackers steal, forge, replay, or manipulate credentials to act as another user. The API context makes this worse because clients are machines that can automate attacks.

## Position and Description

API2 is the second risk in the OWASP API Security Top 10 2023. OWASP states that authentication mechanisms are often implemented incorrectly. This allows attackers to compromise authentication tokens or exploit implementation flaws to assume another user's identity temporarily or permanently. Compromising the ability to identify the client compromises API security overall.

The 2019 edition called this risk Broken User Authentication. The 2023 name drops "user" because APIs authenticate machines as well as people.

In the web Top 10, the counterpart is [[11-A07-2025-Authentication-Failures|A07 Authentication Failures]]. The API note goes deeper into tokens, scopes, and machine identities.

## Definition and Terminology

Authentication answers whether a claim about identity is true. In APIs, the claim usually arrives as a token.

A token is a credential that carries information about the caller. A JSON Web Token (JWT) is a common format. It has three parts: a header, a payload, and a signature. The signature proves that a trusted issuer created the token and that it was not changed.

A bearer token is a token that grants access to whoever holds it. There is no proof of possession beyond the token itself. This makes token storage and transport critical.

A refresh token is a longer-lived credential used to obtain a new access token. A scope describes what a token may do. An audience describes which service should accept it. An issuer identifies who created it.

## Root Cause

The root cause is implementing authentication by hand instead of using a trusted, tested system.

Common mistakes include the following.

- Accepting a token without verifying its signature.
- Skipping checks on issuer, audience, expiry, and scope.
- Trusting an algorithm name supplied in the token header, which can enable an algorithm confusion attack.
- Using a weak signing secret.
- Storing tokens in browser local storage where script can read them.
- Keeping tokens valid after logout or password change.
- Using predictable API keys or embedding them in mobile applications.
- Allowing authentication bypass through alternate paths or parameters.
- Exposing session identifiers in URLs, logs, or error messages.
- Failing to rate limit login and token endpoints.

A specific API problem is the difference between user and machine identity. A service account may hold a long-lived key with broad permissions. If that key leaks, the attacker gains durable access.

## Attack Surface

- Login, registration, and token issuance endpoints.
- Token refresh and revocation endpoints.
- Password reset and account recovery APIs.
- API keys and service credentials.
- JSON Web Tokens, cookies, and bearer headers.
- Single sign-on integration and identity providers.
- Machine-to-machine authentication flows.
- Multi-factor enrollment and fallback endpoints.
- GraphQL and RPC endpoints with separate authentication paths.
- Websocket handshake and event subscriptions.

## Technical Mechanism

The diagram below shows a token validation flow and the checks that must pass.

```mermaid
flowchart TD
  C["API client sends bearer token"] --> G["Gateway receives token"]
  G --> V1{"Signature valid?"}
  V1 -->|"No"| R1["Reject 401"]
  V1 -->|"Yes"| V2{"Issuer and audience correct?"}
  V2 -->|"No"| R2["Reject 401"]
  V2 -->|"Yes"| V3{"Token expired or revoked?"}
  V3 -->|"Yes"| R3["Reject 401"]
  V3 -->|"No"| V4{"Scope allows action?"}
  V4 -->|"No"| R4["Reject 403"]
  V4 -->|"Yes"| OK["Authorized request proceeds"]
```

Every check is a gate. Skipping one creates a flaw. A token with a valid signature but the wrong audience should be rejected. A token that was revoked should be rejected even if it has not expired. A valid token with insufficient scope should produce an authorization error, not an authentication error.

## Vulnerable Local Example

The following script models a token check that only verifies the signature field text. It uses synthetic values.

Purpose: demonstrate incomplete token validation. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
def issue(sub, scope):
    return {"sub": sub, "scope": scope, "aud": "local-api", "exp": 9999999999}

def accept(token):
    if token.get("signature") == "signed":
        return True
    return True

token = issue("alice", "read")
token["signature"] = "forged"
print("Accepted:", accept(token))
```

The `accept` function returns True in both branches, so any token passes. It does not verify a signature, audience, expiry, or scope.

Expected output format: `Accepted: True`. Security considerations: synthetic tokens only. Limitations: a real token uses cryptography. Testing method: change the audience and confirm the result is unchanged, demonstrating the flaw.

## Secure Local Example

```python
import hashlib
import hmac
import time

SECRET = b"synthetic-local-key"
AUDIENCE = "local-api"

def issue(sub, scope):
    payload = f"{sub}|{scope}|{AUDIENCE}|{int(time.time()) + 300}"
    sig = hmac.new(SECRET, payload.encode(), hashlib.sha256).hexdigest()
    return {"payload": payload, "signature": sig}

def accept(token, required_scope):
    payload = token.get("payload", "")
    signature = token.get("signature", "")
    expected = hmac.new(SECRET, payload.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected, signature):
        return False
    sub, scope, audience, expires = payload.split("|")
    if audience != AUDIENCE or int(expires) < time.time():
        return False
    if required_scope not in scope.split(","):
        return False
    return True

token = issue("alice", "read")
print("Accepted:", accept(token, "read"))
```

The secure version signs a canonical payload with HMAC and compares in constant time. It checks audience, expiry, and scope. Production should use a trusted JWT library and a real key service, and should check revocation.

Expected output format: `Accepted: True` for a valid token and False for a modified one. Limitations: no revocation list and no issuer check in this minimal example. Testing method: modify the payload and confirm rejection.

## Detection and Testing

Review every authentication path for the full set of checks. Look for custom token parsing where a library would be safer. Look for algorithm values taken from the token. Look for tokens in URLs and logs. Look for missing revocation.

Test locally with the following cases.

1. Submit a token with a modified payload and confirm rejection.
2. Submit an expired token and confirm rejection.
3. Submit a token issued for a different audience and confirm rejection.
4. Submit a valid token with insufficient scope and confirm 403.
5. Log out, then replay the token and confirm rejection.
6. Change a password and confirm existing tokens are revoked.
7. Attempt credential stuffing and confirm rate limits and alerts.
8. Check that error messages do not reveal whether an account exists.

## Mitigation and Controls

- Use a trusted, well-tested authentication system and transfer the risk where possible.
- Verify signature, issuer, audience, expiry, and scope on every request.
- Keep signing keys in a key service and rotate them.
- Use short-lived access tokens and refresh tokens with revocation.
- Invalidate sessions and tokens on logout, password change, and suspected breach.
- Enforce multi-factor authentication.
- Screen new passwords against breached password lists.
- Rate limit authentication endpoints and alert on attacks.
- Do not place tokens in URLs or logs.
- Use secure cookie attributes for browser clients.
- Align password policy with NIST Special Publication 800-63b.

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in API authentication. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local service that parses tokens with custom code A tester modifies a token payload and the service still accepts it. A second token with an expired time is accepted. A third token issued for another audience is accepted. After logout, the original token continues to work. Every gate in the validation chain is missing except the presence of a token string.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For API authentication, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. API authentication matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for API authentication. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[11-A07-2025-Authentication-Failures|A07]], [[08-A04-2025-Cryptographic-Failures|A04]], [[35-Secure-Authentication-Example|Secure authentication example]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. API authentication matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on API authentication.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for API authentication: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[11-A07-2025-Authentication-Failures|A07]], [[08-A04-2025-Cryptographic-Failures|A04]], [[35-Secure-Authentication-Example|Secure authentication example]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, API authentication is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of API authentication commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[11-A07-2025-Authentication-Failures|A07]], [[35-Secure-Authentication-Example|Secure authentication example]].

## Common Mistakes

- Writing a custom JWT parser.
- Trusting the algorithm field from the token.
- Treating a valid signature as sufficient.
- Keeping access tokens valid for days.
- Ignoring revocation after logout.
- Using one API key for all clients.
- Embedding secrets in mobile applications.

## Relationship to Other Notes

API2 maps to [[11-A07-2025-Authentication-Failures|A07]] and [[08-A04-2025-Cryptographic-Failures|A04]] for key management. It enables [[17-API1-BOLA|API1]] when identity is wrong, though the two categories remain distinct. [[35-Secure-Authentication-Example|Secure authentication example]] gives a fuller implementation.

## Summary

API authentication fails when tokens are hand-built or incompletely validated. Use trusted systems, verify every claim, keep tokens short-lived, revoke aggressively, rate limit, and alert.

## References

- [OWASP API Security Top 10 2023: API2 Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [NIST Special Publication 800-63b](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.
