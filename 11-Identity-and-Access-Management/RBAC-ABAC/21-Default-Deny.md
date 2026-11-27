---
title: Default Deny
module: Identity and Access Management
category: ABAC Architecture
difficulty: Intermediate
tags:
  - identity-and-access-management
  - default-deny
  - least-privilege
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Default Deny

> [!info]+ Key idea
>
> Default deny means that access is refused unless an explicit rule permits it. Absence of information, an unknown role, a missing attribute, an unavailable service, or a policy that does not apply must all produce denial rather than access.

> [!warning]+ Fail closed
> >
> A system that permits access when a check cannot be completed is fail-open. Fail-open turns every dependency failure into a security hole. Authorization decisions must fail closed.

## Introduction

Default deny is one of the oldest and most reliable rules in access control. It states that the starting position is refusal. Permission must be earned by matching a rule. If nothing matches, or if the system cannot decide, the answer is no.

The opposite is default allow, where access is permitted unless a rule blocks it. Default allow is convenient during development because new features work without new permissions. It is dangerous in production because every forgotten check becomes a vulnerability. A new endpoint added without a permission rule is immediately accessible. A new object type without a classification is immediately readable.

Default deny applies at several layers. In RBAC, a request with no matching permission is denied. In ABAC, a request for which no policy returns Permit is denied. When an attribute is missing and evaluation returns Indeterminate, the enforcement point treats the result as deny. When the decision service is unavailable, the enforcement point denies. When a user is unknown or a role is unknown, the system denies.

The rule is simple to state and surprisingly easy to violate. Frameworks often provide a permissive default. A decorator that skips its check when a user object is missing allows anonymous access. A policy that returns NotApplicable is sometimes treated as permit by a custom engine. A cache miss is sometimes interpreted as no restriction. Each of these is a fail-open path.

## Why Default Deny Matters

Default deny converts security from a list of things to remember into a property of the system. With default allow, every new code path must remember to add a check. With default deny, every new code path is protected automatically and must explicitly opt in to access.

This matters most in large systems and rapid development. A team may add dozens of endpoints in a release. Under default allow, one forgotten check exposes data. Under default deny, one forgotten permission only breaks that endpoint, which is detected in testing and fixed.

Default deny also makes audits tractable. An auditor can ask for the list of rules that grant access and examine each. Under default allow, the auditor must find every place where access is blocked, which is impossible to enumerate reliably.

The principle supports least privilege. A subject receives exactly the permissions defined by rules. Anything outside those rules is unavailable. Privilege creep is still possible if rules are too broad, but it cannot arise from silence.

## Applying Default Deny in RBAC

In RBAC, the decision function compares the requested operation and object with the permissions of the active roles. If no match exists, the result is deny. This default should be explicit in code, not a side effect of a loop that happens to return false.

Unknown values must also deny. An unrecognised role identifier should not be ignored while other roles are evaluated, because a caller may have injected it. Reject the request or ignore the value with an audit event. An unknown operation must deny. An unknown object must deny.

Sessions need the same treatment. A request with no valid session denies. A session whose user has been disabled denies. A role that has been removed from the assignment store must not remain effective.

Review functions should not leak information through denial messages. Return a generic denial to the client and record the detailed reason in the server log. Otherwise an attacker can use error messages to map the role structure.

## Applying Default Deny in ABAC

In ABAC, several outcomes can look similar but mean different things. Permit means a rule explicitly allowed the request. Deny means a rule explicitly refused it. NotApplicable means no rule or policy matched. Indeterminate means the engine could not evaluate an expression, often because an attribute was missing.

Only Permit should result in access. NotApplicable must be converted to deny at the final enforcement point, because a request that no policy covers has no authorization. Indeterminate must also be denied unless the system has a specifically designed and tested degraded mode.

Missing attributes deserve special attention. A condition that reads an absent value produces Indeterminate. A policy author who assumes every subject has a department attribute will create a policy that fails unpredictably. Define required attributes and treat their absence as deny.

Deny rules should be explicit for high-risk cases. Relying on the absence of a permit rule to block access is fragile, because another policy may later add a permit. An explicit deny rule with a precise target is more durable.

## Fail-Closed Architecture

Fail-closed behaviour must be designed into the architecture, not added at the end.

The enforcement point is the final authority on failure. If it cannot obtain a decision, it must deny. This applies to network failures, timeouts, malformed responses, and authentication failures between components.

The decision point should treat missing attributes as Indeterminate and return that value rather than guessing. Guessing turns uncertainty into possible access.

The information points should return an explicit unavailable signal rather than an empty value. An empty string or null that is interpreted as no restriction is a common fail-open path.

Caches need care. A cache miss should trigger a fresh evaluation, not a permit. A stale cached permit should expire quickly. A cached policy version that cannot be validated should be discarded.

Degraded modes should be explicit. Some systems allow a narrow set of pre-approved emergency actions when the decision service is unavailable. If such a mode exists, it must be time-limited, logged, and reviewed. It must never be an accidental side effect of an exception handler.

## Illustrative Implementation

The example below shows a fail-closed decision wrapper in Python. It is a lab model.

```python
class DecisionUnavailable(Exception):
    pass

def enforce(decision_service, context):
    try:
        result = decision_service.evaluate(context)
    except DecisionUnavailable:
        return False, "decision service unavailable"
    except Exception:
        return False, "decision error"
    if result == "Permit":
        return True, "explicit permit"
    if result in ("Deny", "NotApplicable", "Indeterminate"):
        return False, "no valid permit"
    return False, "unknown decision value"
```

Every path except an explicit Permit returns false. An unexpected exception is caught and denied. An unexpected decision value is denied. This is the shape a fail-closed enforcement point should have.

Illustrative use:

```python
class Stub:
    def evaluate(self, context):
        return "Indeterminate"

print(enforce(Stub(), {"action": "read"}))
```

The expected output format is a tuple with a boolean and a reason string, such as `False no valid permit`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Common Bypasses

Several patterns create fail-open behaviour even when the policy itself is correct.

A decorator that returns the wrapped function when a user object is absent allows anonymous access. The decorator should deny instead.

A middleware that checks a role only when a header is present allows requests without the header. Missing headers must deny.

A policy engine that treats NotApplicable as permit allows any request no policy covers. NotApplicable must become deny at enforcement.

A cache layer that treats a missing entry as unrestricted allows access when the cache has not been populated. A miss must trigger evaluation.

An exception handler that logs and continues allows access after a failure. The handler must deny.

## Security Analysis

Default deny is a design property, so the main risk is inconsistency. One enforcement point that fails open undermines every other one. Inventory all enforcement points and test each with missing inputs.

A second risk is usability. Strict denial frustrates users when permissions are missing. Mitigate this with clear server-side logs and a well-designed access request process, not by weakening the default.

A third risk is availability. Fail-closed systems deny access during outages. Reduce the probability of outage with resilient infrastructure, not with fail-open behaviour.

A fourth risk is silent over-restriction. A new object type with no policy will be denied, which is correct but may break a workflow. Monitor denials for patterns that indicate missing policy.

## Testing Default Deny

A conformance test suite should include the following cases. No policy applies. No role matches. The session is missing. The user is disabled. An attribute is missing. The decision service is unavailable. The decision response is malformed. The role identifier is unknown. Every case must deny.

Add a test for each enforcement point, not only for the decision engine. A correct engine behind a fail-open middleware still permits access.

Record the results as part of the authorization test suite. [[31-Authorization-Unit-Tests]] explains how to structure these tests.

## Summary

> [!important]+ Key points to remember
> >
> Default deny means only an explicit permit grants access. Apply it to missing roles, missing attributes, unknown values, unavailable services, and NotApplicable results. Fail closed at the enforcement point. Treat degraded modes as explicit, time-limited exceptions.

## Related Notes

- [[19-Policy-Combining-Algorithms]] — how results are combined.
- [[20-Deny-Overrides-and-Permit-Overrides]] — deny-biased algorithms.
- [[31-Authorization-Unit-Tests]] — testing denial paths.
- [[32-Multi-Tenant-Access-Checks]] — tenant scope as a denial condition.

## Default Deny in Data Access

Authorization at the user interface or API layer is not the only place where default deny matters. Data access layers should refuse queries that do not include a required scope. A repository method that accepts an optional tenant parameter and omits it from the query when absent is a fail-open pattern. Make the scope mandatory in the method signature.

The same applies to object identifiers. A function that fetches a record by identifier and returns it without a scope check trusts the caller. Require a scope argument and filter in the query. This design makes it difficult to write an unsafe call.

## Fail-Closed Caches

Caches are a common source of fail-open behaviour. A cache miss that is treated as no restriction allows access whenever the cache is cold. A cache entry with an expired timestamp that is treated as valid permits stale access. A cache that cannot be reached and is skipped produces an open path.

Treat a cache miss as a reason to perform a fresh authorization check. Treat an expired entry as invalid. Treat a cache failure as a reason to deny or to fall back to the authoritative source, never as a reason to permit. Include the tenant, the principal, the action, and the object in the key.

## Negative Testing as a Practice

A team that only tests successful access will build fail-open systems. Include negative tests in the definition of done for every authorization change. A new endpoint needs a test that shows an anonymous request denied, a wrong-role request denied, and a cross-tenant request denied. A new policy needs a test with missing attributes.

Review test names and assertions. A test named `test_access` that only asserts a successful response does not protect the system. Name tests after the failure they prevent.

## Handling User Impact

Strict denial can interrupt legitimate work. The response is to improve the access request process, not to relax the default. Provide a clear path for a user to request the missing permission. Provide clear internal logs so support staff can explain the denial. Measure repeated denials to find missing permissions.

An organization that weakens default deny to reduce support tickets is trading a visible problem for an invisible risk. The visible problem can be fixed with process. The invisible risk is discovered during an incident.


## Default Deny in Data Access

Authorization at the user interface or API layer is not the only place where default deny matters. Data access layers should refuse queries that do not include a required scope. A repository method that accepts an optional tenant parameter and omits it from the query when absent is a fail-open pattern. Make the scope mandatory in the method signature.

The same applies to object identifiers. A function that fetches a record by identifier and returns it without a scope check trusts the caller. Require a scope argument and filter in the query. This design makes it difficult to write an unsafe call.

## Fail-Closed Caches

Caches are a common source of fail-open behaviour. A cache miss that is treated as no restriction allows access whenever the cache is cold. An expired entry that is treated as valid permits stale access. A cache failure that is skipped produces an open path. Treat a cache miss as a reason to perform a fresh authorization check. Treat an expired entry as invalid. Treat a cache failure as a reason to deny or to fall back to the authoritative source. Include the tenant, the principal, the action, and the object in the key.

## Negative Testing as a Practice

A team that only tests successful access will build fail-open systems. Include negative tests in the definition of done for every authorization change. A new endpoint needs a test that shows an anonymous request denied, a wrong-role request denied, and a cross-tenant request denied. A new policy needs a test with missing attributes. Name tests after the failure they prevent. A test named test_access that only asserts a successful response does not protect the system.

## Handling User Impact

Strict denial can interrupt legitimate work. The response is to improve the access request process, not to relax the default. Provide a clear path for a user to request the missing permission. Provide clear internal logs so support staff can explain the denial. Measure repeated denials to find missing permissions. An organization that weakens default deny to reduce support tickets is trading a visible problem for an invisible risk. The visible problem can be fixed with process. The invisible risk is discovered during an incident.


## Full Worked Example

A synthetic service has one endpoint that returns invoices. The enforcement middleware checks for a valid session, then a permission, then ownership, then tenant. Each check denies on failure with a generic response. The table below shows the expected behaviour for six requests.

| Request | Session | Permission | Owner | Tenant | Result |
|---|---|---|---|---|---|
| 1 | valid | present | match | match | Allowed |
| 2 | missing | present | match | match | 401 |
| 3 | valid | missing | match | match | 403 |
| 4 | valid | present | mismatch | match | 404 |
| 5 | valid | present | match | mismatch | 404 |
| 6 | valid | present | match | match, service down | Denied |

The last row is the one teams forget. When the decision service is unavailable, the middleware must deny. A system that returns allowed in that row is fail-open. Write the table into the test suite and assert every row. A passing suite with only row one proves nothing about security.

## Final Guidance

Default deny is not a single check. It is a property of every layer: the decision function, the enforcement point, the data query, the cache, and the exception handler. Review each layer with the same question: what happens when the expected information is absent? If the answer is allow, the layer is fail-open. Fix it before deployment.


## Deny by Default in ABAC Engines

An ABAC engine must deny when no policy produces a permit. Some engines return NotApplicable for such a request and expect the caller to interpret it. If the caller treats NotApplicable as success, the system is fail-open. Document the mapping from engine results to enforcement behaviour and test it.

The same applies to error conditions. A policy engine that returns an error status must not be interpreted as a denial that the caller ignores. Treat every non-permit result, including errors, as deny. Log the reason so that an operator can distinguish a policy decision from a failure.

## Default Deny and Usability

A strict default can produce false denials when attributes are incomplete. The right fix is to improve data quality, not to permit unknown values. Provide a clear internal path for a user to report a denial that seems wrong. The support team can check the decision log and identify the missing attribute. Feed that information back to the source owner.

Some organizations allow a temporary manual override for critical work. If such a mechanism exists, it must be a separate, audited process with an expiry. It must not be implemented as a general bypass in the decision function. A bypass that is easy to use will be used routinely.


## Final Checklist

Check every layer with the same question: what happens when the expected information is absent? The answer must be deny at the decision function, the enforcement point, the data query, the cache, and the exception handler. Write negative tests for missing session, missing role, missing attribute, wrong tenant, unavailable service, and malformed response. Log denials with a reason and a correlation identifier. Provide a support path so that users can recover from false denials without weakening the control.

## Closing Perspective

Default deny is not a feature that can be added at the end. It is a property of the whole authorization path. A single fail-open layer makes every other control irrelevant. The good news is that fail-open paths are easy to find when the right question is asked consistently. Ask it at every design review and every code review.


## Applied Example Across Layers

A synthetic service exposes a report endpoint. At the decision layer, a request with no matching permission returns no permit. At the enforcement layer, middleware requires a session and a permission. At the data layer, the report query requires a tenant predicate. At the cache layer, the key includes tenant, user, and report identifier. At the exception layer, any failure returns a denial.

Now remove one control at a time and observe the result. If the decision layer treats NotApplicable as permit, an unauthorised request succeeds. If the middleware calls next when the session is missing, an anonymous request succeeds. If the query omits the tenant, a cross-tenant request succeeds. If the cache key omits the tenant, a decision from one customer is reused for another. If the exception handler continues, any service failure opens access.

Each of these changes is a small code edit and each produces a serious defect. This is why default deny must be checked at every layer rather than assumed from the policy. A test suite that covers the six failure paths would catch all of them.

## Practical Advice for Code Review

When reviewing authorization code, read the failure branches first. Look for return statements that grant access after an exception or a missing value. Look for conditions that skip a check when data is absent. Look for cache lookups that treat a miss as unrestricted. Look for functions with optional scope parameters that default to none. These patterns are easy to spot once the reviewer knows to look for them.

Ask what the code does when every external dependency fails. The answer should be deny. If the answer depends on configuration that is not present in the repository, treat that as a gap. A fail-open behaviour hidden in configuration is still fail-open.


## Final Example

A synthetic endpoint returns a report only when a session exists, a permission matches, the tenant agrees, and the decision service returns Permit. Remove any one of those conditions and the endpoint denies. A test suite with six rows proves it. The first row permits; the other five deny for missing session, missing permission, wrong tenant, unavailable service, and malformed response. Keep this table beside the code so that a future change cannot remove a condition silently.


## One Last Practical Point

Add a test that calls every enforcement point with an empty context. The expected result is denial. An empty context is the simplest possible failure and the one most likely to be mishandled by a decorator or a cache layer. A suite that includes this case catches fail-open code quickly.


## Closing Note

A single fail-open path defeats every other control. Trace a request through every layer and ask what happens when each input is absent. The answer must be deny, and a test must prove it.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification, section 7.2](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
