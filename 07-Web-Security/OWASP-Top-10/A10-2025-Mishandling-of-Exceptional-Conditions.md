---
title: A10 2025 Mishandling of Exceptional Conditions
aliases:
  - A10 Mishandling of Exceptional Conditions
  - Mishandling of Exceptional Conditions
tags:
  - web-security
  - owasp
  - error-handling
  - fail-open
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A10:2025 Mishandling of Exceptional Conditions

Mishandling of Exceptional Conditions is a new category in the 2025 OWASP Top 10. It contains 24 Common Weakness Enumerations (CWEs) focused on improper error handling, logical errors, failing open, and other scenarios that stem from abnormal conditions. The category was promoted from the community survey. This note explains what exceptional conditions are, how systems mishandle them, and how to fail safely.

> [!info]+ Key idea
>
> An exceptional condition is something unusual, such as an error, a timeout, an unexpected value, or a missing service. This category fails when the response to that condition is unsafe, such as granting access when a check cannot run. The defense is to fail closed, bound error paths, and test abnormal inputs.

## Fundamentals

### What an exceptional condition is

Normal operation follows a planned path. An exceptional condition breaks that path. Examples include a null value where an object was expected, a network timeout, a parsing error, an integer overflow, a missing configuration value, or an unexpected response from a dependency. These conditions are normal in the sense that they will happen eventually in any real system.

A system handles an exception by detecting it and choosing a response. Safe handling means the response keeps the system secure. Unsafe handling means the response weakens security. The category covers the unsafe choices.

> [!important]+ Verified fact
>
> A10:2025 Mishandling of Exceptional Conditions is entirely new in the 2025 edition. It has no 2021 ancestor. It was promoted through the community survey and contains 24 CWEs. Do not confuse it with A10:2021, which was SSRF and is now inside A01:2025. See [[OWASP-Top-10-2021-to-2025-Comparison]].

### Common failure patterns

- Failing open: granting access or skipping a check when an error occurs.
- Ignoring a returned error code and continuing with partial data.
- Catching all exceptions and silently continuing.
- Exposing stack traces or internal paths in error responses.
- Incorrect handling of null, empty, or extreme values.
- Integer overflow or underflow that changes a limit.
- Race conditions triggered by unusual timing.
- Using an error message as a control signal without validation.
- Returning a success status when processing actually failed.

### Terminology

- Fail open (an error leaves the system more permissive).
- Fail closed or fail safe (an error leaves the system more restrictive).
- Exception (a condition that interrupts normal flow).
- Null dereference (using a reference that has no value).
- Integer overflow (a calculation that exceeds the representable range).
- Error leakage (revealing internal details through an error message).

## Technical internals

### Fail-open versus fail-closed

The core decision is what happens when a security check cannot complete. Consider an authorization service that times out. A fail-open system assumes access is allowed and proceeds. A fail-closed system denies the request. The safe choice is fail-closed.

The diagram below shows the two paths.

```mermaid
flowchart TD
  Req["Request arrives"] --> Check["Security check"]
  Check --> Result{"Check completes"}
  Result -->|yes| Decide["Use the decision"]
  Result -->|no error| FailOpen["Fail open: allow"]
  Result -->|no error| FailClosed["Fail closed: deny"]
  FailOpen --> Risk["Unauthorized access"]
  FailClosed --> Safe["Generic deny and log"]
  Decide --> Allow["Allow or deny as decided"]
```

The diagram shows both error branches. Only one is safe. Note that fail-closed must still be usable. A system that denies everything on a minor error creates availability problems. The answer is not to fail open, but to remove single points of failure and to degrade gracefully without dropping checks.

### Error handling in web frameworks

Most frameworks provide a central error handler. Use it to return a generic response and to log the details internally. A traceback shown to a user can reveal framework versions, file paths, and sometimes local variables. A generic message protects while a correlation identifier lets the user report the problem.

Error handlers must not swallow security decisions. A common mistake is a broad `except` block around authorization code that continues on failure. Each handled exception should either produce a safe denial or re-raise.

### Integer and boundary errors

Languages with fixed-size integers can overflow. If a limit is computed from user input, an overflow can turn a small quota into a large one. Validate ranges before arithmetic and use checked operations where available. Boundary conditions such as zero, negative values, and maximum values deserve explicit tests.

### Null and type errors

An unexpected null can bypass a check if the code treats it as "no restriction". For example, a missing role list might mean all roles rather than none. Treat missing security data as a denial. Validate types before use, especially at trust boundaries where data arrives as JSON or form fields.

### Timeouts and dependencies

When a dependency is slow, a caller may time out. If the timeout path skips validation, an attacker can induce timeouts deliberately. Preserve checks on timeout paths, set reasonable timeouts, and use circuit breakers that fail closed for security decisions.

## Security analysis

### Threat model

The attacker intentionally triggers abnormal conditions. They may send extreme values, malformed data, or requests that exhaust a dependency. They may exploit a race by sending requests concurrently. Prerequisites are usually low because the inputs are ordinary HTTP requests.

The attack surface includes every error path, every boundary check, and every fallback route.

### Impact

- Authorization bypass through fail-open errors.
- Information disclosure through verbose errors.
- Integrity loss when partial processing is treated as success.
- Denial of service from unhandled extreme inputs.
- Incorrect audit records when failures are silently ignored.

### Detection

1. Review every `catch` or `except` block for security-relevant actions.
2. Search for fallbacks that allow access after an error.
3. Send null, empty, negative, and very large values in a local lab.
4. Force timeouts in a dependency and observe the response.
5. Check that error responses are generic.
6. Confirm that failures are logged and alerted where appropriate.
7. Test concurrent requests for race conditions.

> [!warning]+ Safety boundary
>
> Test abnormal inputs only on local services or authorized labs. Do not try to exhaust real services.

### Prevention principles

1. Fail closed on every security decision.
2. Handle exceptions centrally with generic user responses.
3. Never swallow a security check failure.
4. Validate ranges and types before arithmetic or use.
5. Treat missing security data as denial.
6. Keep checks on timeout and fallback paths.
7. Log exceptional conditions with enough context.
8. Test negative and extreme cases as part of normal testing.

## Practical implementation

### Vulnerable and secure authorization error handling

```python
# Vulnerable illustrative error handling for a local lab only.
def can_access_vulnerable(user, resource):
    try:
        return policy_service.decide(user, resource)
    except Exception:
        return True  # Fail open: error grants access.
```

```python
# Secure alternative that fails closed and logs.
import logging

logger = logging.getLogger("authz")

def can_access_secure(user, resource):
    try:
        return policy_service.decide(user, resource)
    except Exception as exc:
        logger.warning("policy check failed user=%s resource=%s", user, resource)
        return False  # Fail closed on error.
```

Explain the code. The vulnerable version returns true on any exception, so a timeout or bug grants access. The secure version logs the failure and returns false. Dependencies are Python 3.11 and a local `policy_service` stub. Expected output is a decision for normal calls and a denial for forced errors. Security implication: the error path is part of the security boundary. A common error is catching broad exceptions without logging. Verify by forcing the stub to raise in the lab and confirming denial.

### Generic error response with Flask

```python
# Secure generic error handler for a local lab.
from flask import Flask, jsonify

app = Flask(__name__)

@app.errorhandler(Exception)
def handle_error(exc):
    app.logger.exception("unhandled error")
    return jsonify({"error": "internal error", "ref": "lab-123"}), 500
```

Purpose: the handler logs full details internally and returns a generic message with a reference identifier. `app.logger.exception` records the traceback for operators. Prerequisites are Flask 3.x. Expected output is a JSON body with no internal paths. Security implication: users get no sensitive detail while analysts keep full context. A common error is returning `str(exc)` to the client. Verify by triggering an error in the lab and inspecting the response body.

### Boundary validation for numeric limits

```python
# Secure range validation before arithmetic.
def apply_quantity_vulnerable(quantity):
    limit = 100
    total = quantity * 10  # Large values can exceed expectations.
    return min(total, limit)

def apply_quantity_secure(quantity):
    if not isinstance(quantity, int):
        raise ValueError("quantity must be an integer")
    if quantity < 1 or quantity > 10:
        raise ValueError("quantity out of range")
    return quantity * 10
```

Explain the code. The vulnerable version accepts any value and relies on `min` after multiplication. An extreme value or a non-integer can produce unexpected behavior. The secure version validates type and range before arithmetic. Dependencies are Python 3.11. Expected output is a computed value for valid input and an error otherwise. Security implication: validation before use prevents boundary abuse. A common error is validating after the operation. Verify by passing zero, a negative number, and a very large number in the lab.

## Advanced topics

### Reliability and security together

Failing closed can reduce availability if checks are fragile. The answer is to design redundancy for the check itself, not to bypass it. Use multiple policy nodes, cache decisions carefully with short time limits, and monitor dependency health. Security and reliability improve together when failure paths are explicit.

### Error handling in distributed systems

Microservices multiply exceptional paths. A timeout in one service can cascade. Use consistent error contracts, correlation identifiers, and circuit breakers that deny on security checks. Ensure that a fallback service applies the same policy. Log across services so one incident can be reconstructed.

### Relationship to other categories

A10 overlaps with A01 when a fail-open error bypasses authorization, with A06 when the workflow design is flawed, and with A09 when errors are not logged. Map to A10 when the root cause is the handling of an abnormal condition. The underlying bug may be in a specific area, but the failure mode is the exceptional path.

## Summary

A10:2025 Mishandling of Exceptional Conditions is new. It covers improper error handling, logical errors, failing open, and abnormal conditions. The durable fix is to fail closed, handle exceptions centrally with generic responses, validate types and ranges before use, keep checks on timeout paths, and test extreme and negative cases. [[A09-2025-Security-Logging-and-Alerting-Failures]] ensures those failures are recorded and acted on.


## Review questions with worked answers

Question one. Is A10:2025 the same as A10:2021? No. A10:2021 was Server-Side Request Forgery, now inside A01:2025. A10:2025 is Mishandling of Exceptional Conditions.

Question two. How many CWEs are in A10:2025? Twenty-four, covering improper error handling, logical errors, failing open, and abnormal conditions.

Question three. What does fail open mean? An error leaves the system more permissive, such as granting access when a policy service times out.

Question four. What is the safe alternative? Fail closed: deny the request and log the error. Preserve checks on timeout paths.

Question five. Why expose generic error messages? To avoid revealing stack traces, paths, versions, or internal logic to users.

Question six. Why validate ranges before arithmetic? To prevent overflow or unexpected boundary behavior that changes a limit.

## Extended scenario: a timeout in the policy service

An authorization check calls a remote policy service. The service times out. The handler catches the exception and returns allow so that users are not inconvenienced. An attacker can force timeouts and gain access. This is a classic fail-open flaw in A10:2025.

The fix returns deny on error and logs the failure with context. Availability is restored by making the policy service redundant, not by skipping checks. Add a circuit breaker that denies while the dependency is unhealthy. Test with a local stub that raises on demand.

```python
# Illustrative fail-closed policy call for a local lab.
import logging

logger = logging.getLogger("authz")

def decide(user, resource):
    try:
        return policy.decide(user, resource)
    except TimeoutError:
        logger.warning("policy timeout user=%s resource=%s", user, resource)
        return False
```

Explain the code. The timeout path denies and logs. Dependencies are Python 3.11 and a local policy stub. Expected output is a decision or a denial with a log line. Security implication: the error path is part of the security boundary. A common error is catching broad exceptions and continuing. Verify by forcing a timeout in the lab.

## Extended scenario: numeric boundaries

A quantity field is multiplied by a price before a limit is applied. An extreme value causes overflow or unexpected behavior. Validate type and range before arithmetic. Use a checked operation where the language provides one. Test zero, negative, and maximum values. Add these cases to the regression suite.

## Extended scenario: error messages in a public API

A handler returns the exception text to the client. It reveals library versions and internal paths. The fix logs details internally and returns a generic message with a reference identifier. The identifier lets a user report the problem without exposing internals. Test by triggering an error and inspecting the response body.

## Extended scenario: consistency across services

A distributed system has several fallback paths. One service fails closed, another fails open. A request that crosses both inherits the weak behavior. Define a consistent error contract and review every fallback. Ensure that a replacement service applies the same policy. Log across services with a shared correlation identifier so a single incident can be reconstructed.

## Extended scenario: mapping the finding

A fail-open authorization error also touches A01. A workflow that fails open by design touches A06. A swallowed error that is not logged touches A09. Use A10 when the root cause is the handling of an abnormal condition. Explain the overlap in the report so the developer knows which code path to change.

## Final notes

Exceptional conditions will occur. Handle them so that security improves or stays the same, never degrades. Fail closed, validate boundaries, return generic errors, keep checks on timeout paths, and test abnormal inputs. A10 is new in 2025 and must not be confused with the former SSRF category.


## Extended questions and scenarios

Question seven. Why is A10:2025 not the same as A10:2021? A10:2021 was Server-Side Request Forgery, now folded into A01:2025. A10:2025 is Mishandling of Exceptional Conditions.

Question eight. Why was A10 added? OWASP promoted it through the community survey because abnormal conditions and error handling were a concern not represented in the data.

Question nine. What is a logical error? A wrong decision in normal reasoning, such as treating a missing value as permission. It is part of this category when it stems from abnormal conditions.

Question ten. How do you test a fail-open path? Force the dependency to fail in a controlled lab and assert that access is denied and an event is logged.

## Extended scenario: a validation service outage

An application checks addresses with a remote validation service. The service is down. The handler catches the exception and skips validation so orders keep flowing. An attacker submits invalid addresses. The design fails open. The fix denies the order when validation cannot complete, and alerts operations. Availability is handled with redundant validators, not by skipping the check.

## Extended scenario: error codes as signals

A parser returns a negative value on error. The caller ignores it and uses the value as an index. The process crashes or reads unexpected memory. The fix checks every return value and handles failure explicitly. Use a language or library that surfaces errors clearly where possible.

## Extended scenario: generic error pages

An exception handler returns the exception message. It reveals a library version and a file path. The fix logs details internally and returns a generic message with a reference identifier. A support agent can use the identifier to find the internal record. Test by triggering an error in the lab.

## Extended scenario: abnormal input testing

A test suite includes empty strings, null values, negative numbers, maximum integers, and very long strings for every input field. Most tests pass. One field overflows a counter and changes a limit. The finding is an exceptional condition failure. Add the case to the regression suite and validate ranges before arithmetic.

## Extended scenario: mapping the finding (continued)

A fail-open authorization check touches A01 and A10. Choose A01 if the root cause is a missing authorization rule. Choose A10 if the rule exists but the error path bypasses it. A verbose traceback from a debug setting is A02. A swallowed error with no log touches A09. Explain the boundary in the report.

## Final notes (continued)

Abnormal conditions will occur. Handle them so security never degrades. Fail closed, validate boundaries, return generic responses, keep checks on timeout paths, log failures, and test negative cases. Remember that A10:2025 is new and is not SSRF.


## Final verification note

A10:2025 is new and is not SSRF. The older A10:2021 SSRF was folded into A01:2025. Keep that distinction explicit in every report that mentions either number. The 2025 category covers improper error handling, logical errors, failing open, and abnormal conditions with 24 CWEs.

The safe default is fail closed. Validate types and ranges before use, return generic errors, keep checks on timeout paths, and log failures. Cite the official OWASP introduction for the category name and record the access date. Pair this note with A09 so failures are both safe and visible.


## Final note on the two A10s

A10:2025 Mishandling of Exceptional Conditions is new. A10:2021 was Server-Side Request Forgery, which is now inside A01:2025 Broken Access Control. These two facts are the most common source of confusion when a reader moves between editions. State the edition in every report. Never write A10:2025 SSRF.

The 2025 category holds 24 CWEs about improper error handling, logical errors, failing open, and abnormal conditions. OWASP promoted it through the community survey. The safe response to an abnormal condition is to deny, log, and keep the system in a secure state. Record the access date for the official introduction. Pair this note with A09 so failures are both safe and visible, and with A06 when the abnormal path was designed incorrectly.

## References

- [OWASP Top 10:2025 A10 Mishandling of Exceptional Conditions](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Fail-Safe Defaults guidance](https://owasp.org/www-community/Fail_Safe_Defaults) — OWASP. Accessed 2026-11-26.
- [Flask Error Handling Documentation](https://flask.palletsprojects.com/en/stable/errorhandling/) — Pallets. Accessed 2026-11-26.
- [CWE-636: Not Failing Securely](https://cwe.mitre.org/data/definitions/636.html) — MITRE. Accessed 2026-11-26.
- [CWE-209: Generation of Error Message Containing Sensitive Information](https://cwe.mitre.org/data/definitions/209.html) — MITRE. Accessed 2026-11-26.
- [CWE-369: Divide By Zero](https://cwe.mitre.org/data/definitions/369.html) — MITRE. Accessed 2026-11-26.
