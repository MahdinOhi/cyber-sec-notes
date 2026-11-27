---
title: A07 2025 Authentication Failures
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - top-10
  - authentication
  - sessions
  - mfa
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/
  - https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
  - https://pages.nist.gov/800-63-3/sp800-63b.html
---

# A07:2025 Authentication Failures

> [!info]+ Key idea
>
> Authentication failures let an attacker be recognized as an invalid user. The category keeps its rank from 2021 but drops the word Identification from its name. Weak passwords, missing multi-factor authentication, and poor session handling dominate.

## Position and Data

A07 remains seventh. The 2025 name is Authentication Failures, shortened from Identification and Authentication Failures to reflect the 36 mapped Common Weakness Enumerations (CWEs) more accurately. The average incidence rate is 2.92% and the maximum is 15.80%. The data includes about 1.1 million occurrences and 7,147 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 7.69 and the average impact score is 4.44.

Notable CWEs include CWE-259 Use of Hard-coded Password, CWE-297 Improper Validation of Certificate with Host Mismatch, CWE-287 Improper Authentication, CWE-384 Session Fixation, and CWE-798 Use of Hard-coded Credentials.

OWASP notes that standardized authentication frameworks appear to be reducing occurrences. The category remains important because passwords are still the dominant factor.

## Definition

Authentication is the process of proving an identity. Identification answers who a user claims to be. Authentication answers whether that claim is true. Authorization, covered in [[05-A01-2025-Broken-Access-Control|A01]], decides what the verified user may do.

A07 covers failures anywhere in that process. It includes weak credentials, weak recovery, automated attacks, session management errors, and token validation errors.

A session is a server-side record of an authenticated interaction. A session identifier is a random value that links a request to that record. A token is a self-contained credential, often a JSON Web Token (JWT), that carries claims such as subject and expiry. Both can be stolen or misused if handled badly.

## Root Cause

The root cause is treating authentication as a form to be filled rather than a security boundary to be defended.

Many systems still rely on passwords alone. Users choose memorable values and reuse them across sites. When one site is breached, attackers try those credentials everywhere. This is credential stuffing. A hybrid variant adjusts common patterns, such as changing a season or a trailing digit, which is a password spray attack.

Recovery flows are often weaker than login. A knowledge-based question such as a mother's maiden name can be guessed or researched. OWASP rejects this pattern and recommends replacing it.

Session handling fails when identifiers are exposed in URLs, reused after login, or not invalidated on logout. A session identifier in a URL leaks through browser history, logs, and referrer headers. Reusing the identifier after login enables session fixation: an attacker sets a known identifier before the victim logs in, then uses it afterwards.

Token validation fails when an application trusts a token without checking its intended audience, issuer, or expiry. A token issued for one service may be accepted by another.

## Attack Surface

- Login forms and application programming interface (API) authentication endpoints.
- Registration and password change flows.
- Password recovery and knowledge-based questions.
- Multi-factor authentication enrollment and fallback paths.
- Session cookies and their attributes.
- Session identifiers in URLs, hidden fields, and logs.
- JSON Web Tokens, refresh tokens, and revocation endpoints.
- Single sign-on and single logout flows.
- Default accounts and hard-coded credentials in configuration.
- Rate limiting and account lockout behavior.
- Certificate validation in client applications.

## Technical Mechanism

The diagram below shows a credential stuffing attack and the controls that stop it.

```mermaid
flowchart TD
  A["Attacker with breached credential list"] --> B["Automated login requests"]
  B --> C{"Application defenses"}
  C -->|"No MFA and no rate limit"| D["Successful account takeover"]
  C -->|"MFA required"| E["Second factor blocks login"]
  C -->|"Rate limit and delays"| F["Attack slows and alerts fire"]
  G["Unique generic error message"] --> H["No account enumeration"]
  I["New session id after login"] --> J["Session fixation blocked"]
```

The attacker submits many credential pairs. Without defenses, a matching pair leads to account takeover. Multi-factor authentication blocks a password-only match. Rate limits and delays slow automation and generate alerts. A generic error message prevents the attacker from learning which usernames exist. A new session identifier after login prevents fixation.

## Vulnerable Local Example

The following Python script models a login function with several flaws. It uses synthetic credentials.

Purpose: demonstrate weak authentication logic. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
USERS = {"alice": "SyntheticPass1", "bob": "SyntheticPass2"}

def login(username, password, session_id):
    if username not in USERS:
        return "User does not exist"
    if USERS[username] != password:
        return "Wrong password"
    return "Logged in with session " + session_id

print(login("alice", "SyntheticPass1", "attacker-known-id"))
```

The function reveals whether a username exists, compares passwords directly, and accepts a session identifier supplied by the caller. It has no rate limit, no multi-factor check, and no new session generation.

Expected output format: an error string or a login string containing the supplied session identifier. Security considerations: use synthetic credentials only. Limitations: a real system has a database, hashing, and a session store. Testing method: call with an unknown user and confirm the distinct message, demonstrating enumeration.

## Secure Local Example

The corrected version uses generic messages, adaptive hashing, rate limiting, and a new session identifier.

```python
import hashlib
import hmac
import os
import time

STORED = {
    "alice": ("pbkdf2", 100_000, "0123456789abcdef0123456789abcdef", "REPLACE_WITH_SYNTHETIC_DIGEST")
}
ATTEMPTS = {}

def verify(password, salt_hex, rounds, expected_hex):
    candidate = hashlib.pbkdf2_hmac("sha512", password.encode(), bytes.fromhex(salt_hex), rounds)
    return hmac.compare_digest(candidate, bytes.fromhex(expected_hex))

def login(username, password, client_ip):
    key = (username, client_ip)
    now = time.monotonic()
    recent = [t for t in ATTEMPTS.get(key, []) if now - t < 60]
    if len(recent) >= 5:
        raise PermissionError("too many attempts")
    record = STORED.get(username)
    if record is None or not verify(password, record[2], record[1], record[3]):
        ATTEMPTS[key] = recent + [now]
        raise ValueError("Invalid username or password")
    return os.urandom(32).hex()
```

The error is identical for an unknown user and a wrong password. Verification uses a constant-time comparison. A simple in-memory rate limit tracks attempts by user and address. On success the function returns a new random session identifier, so a value chosen before login cannot persist.

Expected output format: a 64-character hexadecimal identifier or an exception. Limitations: the placeholder digest must be replaced with a real derived value; the rate limit is per-process and needs a shared store in production; multi-factor authentication is not implemented and should be added through a trusted identity system. Testing method: call with a wrong password five times and confirm the sixth call is rejected.

## Detection

Detection starts with a review of every authentication path.

Look for distinct error messages that reveal account existence. Look for password comparison without a constant-time function. Look for session identifiers in URLs or logs. Look for identifiers that are not regenerated after login. Look for logout that only clears client state. Look for tokens accepted without checking issuer, audience, and expiry.

Log all authentication failures with enough context to identify an attack. Credential stuffing appears as many failures across many accounts from one source or one failure pattern repeated across accounts. Alert on those patterns. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains alerting.

Test registration and recovery for enumeration. A password reset endpoint that responds differently for registered and unregistered addresses is a common finding.

## Testing in a Local Lab

1. Submit an unknown username and a known username with a wrong password. Confirm identical messages.
2. Send repeated wrong passwords and confirm increasing delay or lockout.
3. Log in with a chosen session identifier and confirm the server issues a new one.
4. Log out and replay the old session identifier. Confirm rejection.
5. Log in on two devices and confirm one logout does not leave an untracked session where policy forbids it.
6. Submit a JWT with a changed signature, a wrong audience, and an expired time. Confirm rejection.
7. Enroll in multi-factor authentication and test the fallback path.
8. Try common breached passwords and confirm rejection.

Use only local accounts and synthetic credentials. [[35-Secure-Authentication-Example|Secure authentication example]] gives a fuller implementation.

## Mitigation and Controls

OWASP recommends the following.

- Enforce multi-factor authentication where possible.
- Encourage password managers.
- Do not ship default credentials, especially for administrators.
- Check new passwords against a list of the most common weak passwords.
- Validate new and changed passwords against known breached credentials.
- Align password policy with NIST Special Publication 800-63b section 5.1.1 on memorized secrets.
- Do not force rotation unless a breach is suspected. Reset immediately if it is.
- Harden registration, recovery, and API paths against enumeration with identical messages.
- Limit or delay failed attempts without creating a denial-of-service condition. Log and alert.
- Use a server-side session manager that creates a new high-entropy identifier after login. Keep identifiers out of URLs, store them in secure cookies, and invalidate on logout, idle, and absolute timeouts.
- Prefer a well-trusted authentication and identity system.
- Validate token audience, issuer, and scope.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-259 | Hard-coded password | Secret store and no default credentials |
| CWE-287 | Improper authentication | Trusted identity system |
| CWE-307 | Excessive authentication attempts | Rate limiting and delays |
| CWE-384 | Session fixation | New identifier after login |
| CWE-521 | Weak password requirements | Evidence-based policy and screening |
| CWE-613 | Insufficient session expiration | Idle and absolute timeouts |
| CWE-640 | Weak password recovery | Secure recovery design |
| CWE-798 | Hard-coded credentials | Remove secrets from code |
| CWE-1392 | Default credentials | Mandatory change at setup |

These weaknesses map to ASVS V2 Authentication; see [[27-ASVS|ASVS]].

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in authentication failures. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local login endpoint with a custom token parser A tester submits a token with a changed payload and the application accepts it. The tester then requests a password reset for an unknown and a known account and receives different messages, confirming account enumeration. Finally, a session identifier chosen before login remains valid after authentication. Each flaw is separate but all sit in the identity boundary.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For authentication failures, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. authentication failures matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for authentication failures. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[08-A04-2025-Cryptographic-Failures|A04]], [[18-API2-Broken-Authentication|API2]], [[35-Secure-Authentication-Example|Secure authentication example]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. authentication failures matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on authentication failures.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for authentication failures: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[08-A04-2025-Cryptographic-Failures|A04]], [[18-API2-Broken-Authentication|API2]], [[35-Secure-Authentication-Example|Secure authentication example]].

## Common Mistakes

- Treating complexity rules as a substitute for length and screening.
- Forcing rotation every 90 days without evidence of breach.
- Returning different messages for unknown user and wrong password.
- Keeping the same session identifier across login.
- Storing session identifiers in URLs or logs.
- Accepting a token without checking audience and issuer.
- Building custom cryptography for tokens instead of using a trusted library.

## Relationship to Other Notes

A07 connects to [[08-A04-2025-Cryptographic-Failures|A04]] through password storage. It connects to [[18-API2-Broken-Authentication|API2 Broken Authentication]], which covers API-specific token and identity flaws. Weak recovery design also belongs to [[10-A06-2025-Insecure-Design|A06]].

## Summary

Authentication failures persist because passwords remain common and session handling is easy to get wrong. The strongest controls are multi-factor authentication, trusted identity systems, breached password screening, rate limiting, generic errors, and new session identifiers after login.

## References

- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Secure Coding Practices Quick Reference Guide](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Special Publication 800-63b Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Authentication Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/) — OWASP Foundation. Accessed 2026-11-27.
- [CWE-384 Session Fixation](https://cwe.mitre.org/data/definitions/384.html) — MITRE. Accessed 2026-11-27.
