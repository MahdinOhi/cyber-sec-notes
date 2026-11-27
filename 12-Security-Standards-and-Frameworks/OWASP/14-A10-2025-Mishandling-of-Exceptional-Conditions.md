---
title: A10 2025 Mishandling of Exceptional Conditions
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - top-10
  - error-handling
  - fail-closed
  - resilience
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/
  - https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html
  - https://cwe.mitre.org/data/definitions/636.html
---

# A10:2025 Mishandling of Exceptional Conditions

> [!info]+ Key idea
>
> Mishandling of exceptional conditions happens when a program fails to prevent, detect, or respond to unusual situations. The new 2025 category covers verbose errors, unhandled exceptions, logical errors, and failing open instead of failing closed.

## Position and Data

A10 is a new category in 2025. OWASP maps 24 Common Weakness Enumerations (CWEs) to it. The average incidence rate is 2.95% and the maximum is 20.67%. The data includes about 770,000 occurrences and 3,416 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 7.11 and the average impact score is 3.81.

Notable CWEs include CWE-209 Generation of Error Message Containing Sensitive Information, CWE-234 Failure to Handle Missing Parameter, CWE-274 Improper Handling of Insufficient Privileges, CWE-476 NULL Pointer Dereference, and CWE-636 Not Failing Securely, also called failing open.

OWASP explains that some of these weaknesses were previously treated as general code quality issues. That framing was too broad. A specific category gives better guidance.

## Definition

An exceptional condition is an unusual or unpredictable situation. Examples include a missing parameter, an unexpected type, a null reference, a failed database connection, a network interruption, insufficient privileges, or an unexpected return value.

Mishandling occurs in three ways. The application may fail to prevent the condition. It may fail to recognize the condition while it happens. Or it may respond poorly afterwards. Any time an application is unsure of its next instruction, an exceptional condition has been mishandled.

The category includes several distinct outcomes.

- Generation of an error message containing sensitive information.
- Logical errors, such as an omitted break in a switch statement.
- Uncaught exceptions that leave the system in an unknown state.
- Failing open, where an error causes a control to be skipped.
- Improper cleanup on a thrown exception, leaving resources locked.
- State corruption when a partial transaction is not rolled back.

## Root Cause

The root cause is treating errors as rare accidents rather than expected inputs.

Developers often write the happy path first and handle errors later. Later never arrives. An exception propagates to the framework, which returns a detailed error page. The page reveals versions, paths, and query fragments. An attacker uses that information for reconnaissance.

Error handling is sometimes placed high in the call stack. A global handler catches everything but does not know what resource was locked or what transaction was open. Effective handling happens close to where the error occurs, with a global handler as a backup.

Failing open is a design decision made by omission. If a permission check throws an exception and the code treats the exception as "no restriction," the system grants access in an abnormal state. The safe default is to deny.

Partial transactions are another root cause. A multi-step operation that debits one account, credits another, and writes a log can stop halfway. If the error path does not roll back, money disappears or duplicates.

## Attack Surface

- Error pages and error messages returned to users.
- Missing, extra, or malformed parameters.
- Unexpected types and out-of-range values.
- Null references and unchecked return values.
- Privilege failures and insufficient permissions.
- Resource exhaustion from unhandled exceptions.
- Multi-step transactions and workflows.
- Timeout and network failure paths.
- Switch statements and conditionals without default cases.
- Rate limiting and quota enforcement on error paths.

## Technical Mechanism

The diagram below contrasts an unsafe error path with a safe one.

```mermaid
flowchart TD
  E["Error in multi-step operation"] --> C1{"Handled locally?"}
  C1 -->|"No"| G["Global handler returns detailed page"]
  G --> LEAK["Information disclosure"]
  C1 -->|"Yes"| R["Roll back transaction"]
  R --> D["Deny by default"]
  D --> LOG["Log event with context"]
  LOG --> A["Alert if pattern repeats"]
  F["Permission check throws"] --> O1["Treat as allowed"]
  O1 --> BAD["Fail open"]
  F --> O2["Treat as denied"]
  O2 --> GOOD["Fail closed"]
```

The unsafe path lets an exception reach a global handler that leaks details. It also treats a thrown permission check as permission granted. The safe path rolls back, denies, logs, and alerts.

## Vulnerable Local Example

The following Python script models a transfer with a partial failure and a check that fails open. It uses synthetic balances.

Purpose: demonstrate state corruption and fail-open behavior. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
balances = {"alice": 100, "bob": 0}

def transfer(amount):
    balances["alice"] -= amount
    if amount > 50:
        raise ValueError("temporary failure")
    balances["bob"] += amount

def may_admin(user):
    try:
        return user["is_admin"]
    except KeyError:
        return True

try:
    transfer(60)
except ValueError as exc:
    print("Error:", exc)
print("Balances:", balances)
print("Admin check:", may_admin({}))
```

The transfer debits Alice before the failure and never credits Bob. The exception is printed with a message. `may_admin` returns True when the key is missing, so a malformed user object gains administrative access.

Expected output format: an error line, balances showing a lost 60 units, and an admin check of True. Security considerations: synthetic values only. Limitations: a real transfer uses a database transaction. Testing method: run the script and confirm that the total money decreased; that demonstrates state corruption.

## Secure Local Example

The corrected version validates first, rolls back on error, and fails closed.

```python
balances = {"alice": 100, "bob": 0}

def transfer(amount):
    if not isinstance(amount, int) or amount <= 0:
        raise ValueError("invalid amount")
    snapshot = dict(balances)
    try:
        if balances["alice"] < amount:
            raise ValueError("insufficient funds")
        balances["alice"] -= amount
        if amount > 50:
            raise ValueError("temporary failure")
        balances["bob"] += amount
    except Exception:
        balances.clear()
        balances.update(snapshot)
        raise

def may_admin(user):
    return bool(user.get("is_admin", False))

try:
    transfer(60)
except ValueError:
    print("Transfer rejected and rolled back")
print("Balances:", balances)
print("Admin check:", may_admin({}))
```

`transfer` validates the amount, takes a snapshot, and restores it on any exception. The caller sees a generic message. `may_admin` uses a default of False, so a missing key denies access.

Expected output format: a rejection message, unchanged balances, and an admin check of False. Limitations: a snapshot of a dictionary is not a substitute for a database transaction with isolation. Testing method: run with amount 60 and confirm balances remain 100 and 0.

## Error Message Design

A good error message helps the user without helping the attacker. It states what happened in plain language and gives a reference identifier. It does not include stack traces, file paths, library versions, query text, or internal host names. Those details go to the server log.

The reference identifier links the user's report to the detailed log entry. An operator can find the cause quickly. This pattern also improves support quality.

Consistency matters. One application should handle errors the same way everywhere. A central handler plus a small number of local handlers is easier to audit than dozens of ad hoc blocks. OWASP notes that one application should not have many different functions for handling exceptional conditions.

## Rate Limits and Resource Quotas

OWASP recommends adding rate limits, resource quotas, and throttling so exceptional conditions are less likely. Nothing in information technology should be limitless. Unbounded work leads to denial of service, successful brute force, and large cloud bills.

Limits belong on file uploads, request body size, query complexity, concurrent sessions, and outbound calls. When a limit is exceeded, the application should return a clear error and log the event. Repeated breaches of a limit may indicate an attack and should trigger an alert.

Error bursts should also be summarized. If the same error occurs thousands of times, logging every instance wastes storage. A counter with a time window is more useful, provided it is appended to the log stream in a way that automated tools can parse. See [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]].

## Detection

Detection combines static analysis, testing, and monitoring.

Static analysis can find uncaught exceptions, unchecked return values, and missing default cases. It can flag a bare except block that swallows errors. It cannot tell whether a specific fallback is safe.

Testing should deliberately cause errors. Send missing parameters, wrong types, oversized values, and interrupted requests. Check the response for sensitive details. Check that state is unchanged after a failure. Check that resources are released.

Monitoring should watch error rates and repeated identical errors. A sudden spike may be an attack. A slow rise may be a dependency failing. Alert thresholds should be tuned to avoid noise.

## Testing in a Local Lab

1. Send a request with a missing required parameter.
2. Send a request with a wrong type and an oversized value.
3. Inspect the error response for stack traces and version strings.
4. Interrupt a multi-step local transaction and confirm rollback.
5. Cause an error after a file is opened and confirm the file handle is released.
6. Remove a privilege field from a local request and confirm denial.
7. Trigger many identical errors and confirm summarization and alerting.
8. Confirm a global handler catches anything missed by local handlers.

Keep everything local and use synthetic data.

## Mitigation and Controls

OWASP recommends the following.

- Plan for exceptional conditions and expect the worst.
- Catch errors at the point where they occur and handle them meaningfully.
- Throw a user-friendly error, log the event, and alert when justified.
- Keep a global exception handler as a backup.
- Use monitoring that watches for repeated errors or attack patterns.
- Roll back every part of a transaction on error and fail closed.
- Add rate limiting, quotas, and throttling.
- Consider summarizing repeated identical errors.
- Use strict input validation and centralized error handling.
- Create project security requirements, perform threat modeling and secure design review, review code or run static analysis, and execute stress, performance, and penetration tests.
- Handle exceptional conditions consistently across the organization.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-209 | Error message with sensitive information | Central generic error page |
| CWE-234 | Failure to handle missing parameter | Strict input validation |
| CWE-248 | Uncaught exception | Local handlers plus global handler |
| CWE-476 | NULL pointer dereference | Defensive checks and tests |
| CWE-636 | Not failing securely | Deny by default on error |
| CWE-703 | Improper check or handling of exceptional conditions | Defined failure states |
| CWE-754 | Improper check for unusual conditions | Plausibility checks at each tier |
| CWE-755 | Improper handling of exceptional conditions | Recovery with rollback |

These weaknesses map to ASVS V16.5 Error Handling; see [[27-ASVS|ASVS]].

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in mishandling of exceptional conditions. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local transfer function that debits before it validates A tester interrupts a two-step transfer after the debit. The credit never happens and the application returns a detailed error page with a library version. A second test removes a privilege field from a request and observes that the application treats the missing field as permission granted. The abnormal state becomes the attacker's normal path.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For mishandling of exceptional conditions, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. mishandling of exceptional conditions matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for mishandling of exceptional conditions. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]], [[09-A05-2025-Injection|A05]], [[10-A06-2025-Insecure-Design|A06]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. mishandling of exceptional conditions matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on mishandling of exceptional conditions.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for mishandling of exceptional conditions: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]], [[09-A05-2025-Injection|A05]], [[10-A06-2025-Insecure-Design|A06]].

## Common Mistakes

- Returning a stack trace to the user.
- Catching every exception with a bare handler that does nothing.
- Treating an exception in a permission check as permission granted.
- Continuing a transaction after a partial failure.
- Forgetting to release resources on the error path.
- Logging every repeated error without summarization.
- Having a different error format in every endpoint.

## Relationship to Other Notes

A10 connects to [[09-A05-2025-Injection|A05]] when errors reveal parser details, to [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] when errors are not logged, and to [[10-A06-2025-Insecure-Design|A06]] when failure states were never designed.

## Summary

Exceptional conditions are predictable. The safe response is to handle errors close to their source, roll back state, deny by default, log with context, alert on patterns, and keep a global handler as a backup. The new category gives teams a clear place to track these weaknesses.

## References

- [OWASP Top 10 2025: A10 Mishandling of Exceptional Conditions](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Testing for Error Handling](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP MASVS Resilience](https://masvs.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [Best practices for exceptions](https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions) — Microsoft. Accessed 2026-11-27.
- [CWE-636 Not Failing Securely](https://cwe.mitre.org/data/definitions/636.html) — MITRE. Accessed 2026-11-27.
