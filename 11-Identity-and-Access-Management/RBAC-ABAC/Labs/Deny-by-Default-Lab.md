---
title: Deny by Default Lab
module: Identity and Access Management
category: RBAC and ABAC Labs
difficulty: Beginner
tags:
  - identity-and-access-management
  - lab
  - default-deny
  - fail-closed
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
  - https://owasp.org/Top10/A01_2021-Broken_Access_Control/
---

# Deny by Default Lab

> [!info]+ Key idea
>
> This lab demonstrates fail-closed authorization. It builds a decision wrapper, then tests missing sessions, unknown roles, missing attributes, unavailable services, and malformed responses. Every failure path must deny.

> [!warning]+ Authorized practice
> >
> Use only synthetic identities and a local Python file. Never test denial behaviour against a production system.

## Lab Title

Deny by Default Lab — proving that every failure path refuses access.

## Objective

By the end of this lab you can implement a fail-closed enforcement wrapper, identify fail-open patterns in code, and build a test suite that asserts denial for missing or invalid inputs.

## Difficulty

Beginner to intermediate. You should understand basic Python functions and exceptions.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- Completion of [[21-Default-Deny]].
- Python 3.10 or later.
- A local working directory.

## Environment

Create a directory named `iam-deny-lab`. The lab uses only the Python standard library. All services are simulated in code. No network connection is required.

## Required Tools

- Python 3.10 or later.
- A text editor.
- A terminal.

## Setup Instructions

Create the directory and verify Python.

```bash
mkdir iam-deny-lab
cd iam-deny-lab
python --version
```

Create a file named `deny_lab.py` and add the code in the following sections.

## Test Identities

All identities are synthetic. No credentials are used.

| Identifier | Meaning |
|---|---|
| u-9001 | Active synthetic user with a reader role |
| u-9002 | Synthetic user with no roles |
| session-ok | Valid session for u-9001 |
| session-expired | Session whose expiry has passed |

## Step-by-Step Procedure

1. Build a simulated decision service with controlled outcomes.
2. Build an enforcement wrapper that denies on every path except an explicit Permit.
3. Call the wrapper with a valid permit and confirm access.
4. Call it with Deny, NotApplicable, and Indeterminate and confirm denial.
5. Call it with a service that raises an exception and confirm denial.
6. Call it with a malformed decision value and confirm denial.
7. Add a role check that denies when the role is missing.
8. Add a missing attribute case and confirm denial.
9. Write a unit test suite that asserts all denial paths.
10. Reflect on fail-open patterns you have seen in real code.

## Commands and Code

Part one defines the simulated decision service and the wrapper.

```python
class DecisionUnavailable(Exception):
    pass

class StubDecisionService:
    def __init__(self, outcome):
        self.outcome = outcome

    def evaluate(self, context):
        if self.outcome == "unavailable":
            raise DecisionUnavailable("service down")
        return self.outcome

def enforce(service, context):
    try:
        result = service.evaluate(context)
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

Every path except an explicit Permit returns false. This is the essence of fail-closed design.

Part two exercises the decision outcomes.

```python
for outcome in ["Permit", "Deny", "NotApplicable",
                "Indeterminate", "unavailable", "Perhaps"]:
    service = StubDecisionService(outcome)
    print(outcome, enforce(service, {"action": "read"}))
```

Part three adds an RBAC role check that also fails closed.

```python
def role_allows(user_roles, required_role):
    if not user_roles:
        return False
    return required_role in user_roles

print("reader role:", role_allows({"reader"}, "reader"))
print("no roles:", role_allows(set(), "reader"))
print("wrong role:", role_allows({"writer"}, "reader"))
```

Part four adds a missing attribute check.

```python
def active_subject(context):
    status = context.get("subject", {}).get("status")
    if status is None:
        return False
    return status == "active"

print("missing status:", active_subject({"subject": {}}))
print("inactive:", active_subject({"subject": {"status": "inactive"}}))
print("active:", active_subject({"subject": {"status": "active"}}))
```

Part five provides a unit test suite.

```python
import unittest

class TestFailClosed(unittest.TestCase):
    def test_permit_only(self):
        self.assertTrue(enforce(StubDecisionService("Permit"), {})[0])

    def test_non_permit_outcomes_deny(self):
        for outcome in ["Deny", "NotApplicable", "Indeterminate"]:
            with self.subTest(outcome=outcome):
                self.assertFalse(enforce(StubDecisionService(outcome), {})[0])

    def test_service_failure_denies(self):
        self.assertFalse(enforce(StubDecisionService("unavailable"), {})[0])

    def test_malformed_value_denies(self):
        self.assertFalse(enforce(StubDecisionService("Perhaps"), {})[0])

    def test_missing_attribute_denies(self):
        self.assertFalse(active_subject({"subject": {}}))

if __name__ == "__main__":
    unittest.main()
```

Run the tests.

```bash
python -m unittest -v deny_lab.py
```

## Expected Results

The loop prints six lines. `Permit` produces a tuple with True and `explicit permit`. Every other outcome produces False with one of the denial reasons.

The role check prints True for the reader, then False for no roles and for the wrong role.

The status check prints False, False, True.

The test suite reports five passing tests. This output is illustrative and has not been executed in this note. The code is `NOT_TESTED`.

## Technical Explanation

Default deny is a property of the enforcement point, not of the policy alone. A policy may return Permit, Deny, NotApplicable, or Indeterminate. Only Permit should grant access. NotApplicable means no policy matched, which is not a permission. Indeterminate means the engine could not decide, which is also not a permission.

The wrapper converts every unexpected condition into denial. A specific exception is caught for service unavailability. A general exception catches programming errors. A decision value outside the known set is denied. This is fail-closed behaviour at every boundary.

The role check demonstrates another fail-open risk. A decorator that calls the next handler when the user object is missing allows anonymous access. Returning false for an empty role set closes that path.

The status check shows how missing attributes are handled. An absent value is treated as not active. A policy that assumes the attribute always exists would otherwise produce inconsistent behaviour.

In a real system, denial should be logged with a reason and a correlation identifier. The client should receive a generic message so that the role and attribute structure is not revealed.

## Verification

Confirm the following.

- Only the explicit Permit outcome grants access.
- Service failure denies.
- Malformed response denies.
- Empty role sets deny.
- Missing attributes deny.
- The test suite passes all five cases.
- No real data appears in the lab.

## Troubleshooting

If Permit does not grant access, check the exact comparison in the wrapper; the value must match the string `Permit`. If an exception escapes the wrapper, check that the general exception handler is present. If the tests do not run, confirm the file name and the command. If a denial reason is unclear, print the outcome before calling the wrapper.

## Security Considerations

Fail-closed behaviour reduces security risk but can affect availability. Manage that trade-off with reliable infrastructure and explicit, time-limited degraded modes. Never make fail-open the default because a service is unreliable. Log every denial with a reason. Use synthetic identities in tests. Confirm that every enforcement point in an application uses the same fail-closed wrapper, because one open path undermines the rest.

## Cleanup

Delete the lab directory when finished.

```bash
cd ..
Remove-Item -Recurse -Force iam-deny-lab
```

## Review Questions

1. Which decision outcomes should grant access?
2. Why is NotApplicable not the same as Deny?
3. What fail-open pattern appears in a decorator that skips checks when the user is missing?
4. Why should an unexpected decision value deny?
5. How can a system remain available while still failing closed?
6. Why must every enforcement point use the same wrapper?

### Extended Observation

Add a new decision outcome called `Allow` to the simulated service and call the wrapper with it. Confirm that the wrapper denies because the value is outside the known set. This exercise shows that an unexpected response must not be interpreted as permission. A system that treats any response other than Deny as permit is fail-open.

Next, write a deliberately fail-open version of the wrapper that calls the next handler when the service is unavailable. Run the same tests against it and confirm that they fail. Comparing the two implementations makes the value of the test suite concrete. Keep the fail-open version only in the lab and never deploy it.

### Discussion Points

Consider a system where the decision service is slow and the team is under pressure to keep requests fast. The tempting fix is to allow requests when a timeout occurs. Discuss why that is unsafe and what alternatives exist, such as caching with short lifetimes, local decision replicas, and explicit time-limited degraded modes. A degraded mode should allow only a narrow set of actions, require strong authentication, write detailed logs, and expire automatically.

Consider also how a user should recover when access is correctly denied but they believe it is a mistake. A generic denial response must be paired with a support process that can read the server-side reason. Without that process, users will seek informal workarounds such as sharing accounts, which destroys accountability.

### Further Practice

Extend the wrapper so that it denies when a required attribute is missing from the context. Add a test case with an empty context. Then add a case with a wrong tenant. Confirm that both deny. Build a small matrix of six cases and assert all of them. This matrix is the pattern used in production authorization test suites.

Add a second enforcement point implemented as a different function and run the same tests against both. A team often fixes one path and forgets another. The exercise shows why every enforcement point needs its own tests.


### Final Reflection

The wrapper in this lab is a few lines long, and those lines are the difference between a secure system and an open one. Every path that is not an explicit permit returns false. Keep that shape in real enforcement points, add a test for each failure path, and resist any change that makes an exception handler call the next handler. Availability problems are solved with infrastructure, not with fail-open code.


### Extra Practice: Multiple Enforcement Points

Implement a second enforcement function that wraps the same decision service but takes a URL path as input. Run the same set of cases against both wrappers and assert identical outcomes. A difference shows that one wrapper has a fail-open branch. This exercise models a common real-world problem: a web interface and an application programming interface that enforce authorization differently.

Add a case where the decision service returns a value that is not a string. Confirm that both wrappers deny. Unexpected types are a common source of bypasses when code uses loose comparisons.


### Extra Practice: Invariants

Write a loop that calls the wrapper with a list of unusual outcomes: an empty string, a number, a list, an object, and a lowercase permit. Assert that every one is denied. A system that compares decision values loosely will permit some of these. Exact comparison is a security control.

Now write a property test that generates contexts with random missing keys and asserts that the wrapper never returns True unless the simulated service was explicitly constructed with the exact value Permit. This is a small property test that captures the central invariant of fail-closed enforcement.


### Final Reflection on Failure Paths

A wrapper is only as strong as its failure paths. The lab tested unavailable services, malformed responses, and missing inputs. A real system adds timeouts, cache failures, and partial responses. Treat every one as denial. The cost of a false denial is a support ticket. The cost of a false permit is a data breach. The trade is not close.


### Additional Practice

Build a table of eight outcomes and run each through the wrapper: Permit, Deny, NotApplicable, Indeterminate, unavailable, malformed string, empty value, and numeric value. Assert that only Permit returns True. Save the table as a test file. This is the smallest complete regression suite for a fail-closed enforcement point.


### Additional Practice Note

Wrap the enforcement function in a timer that returns a denial if the decision takes longer than a set limit. Test it with a slow simulated service. Confirm that a timeout denies rather than permits. Availability controls must never turn a slow check into an open path.


### Final Lab Note

The wrapper in this lab expresses a rule that should hold everywhere in authorization code: only an explicit permit grants access. Whether the failure is a missing session, a malformed response, a slow service, or an unexpected type, the answer is the same. Keep that rule visible in code and protected by tests. A short function with clear failure branches is easier to trust than a long function with exceptions that continue.


### Final Exercise

Write a one-page checklist that a developer can use when adding a new protected endpoint. Include authentication, permission, object scope, tenant, context sources, failure behaviour, status codes, logging, and tests. Apply the checklist to an imagined endpoint and list the checks in order.

The checklist should end with a test requirement: an anonymous request must be denied, a wrong-role request must be denied, a cross-tenant request must be denied, and a service failure must be denied. A new endpoint is complete only when those four cases are asserted in the test suite.


### Additional Worked Example

A synthetic endpoint returns a salary record. The enforcement chain has five checks. First, a session must exist. Second, a valid session must not be expired. Third, the principal must hold the `hr.read_salary` permission. Fourth, the record must belong to the principal's tenant. Fifth, the decision service must return the exact string Permit.

Walk through six requests. A request with no cookie fails the first check. A request with an expired cookie fails the second. A request from an authenticated user without the permission fails the third. A request from a user with the permission but a different tenant fails the fourth. A request where the decision service is unavailable fails the fifth. Only a request that passes all five returns the record.

Write each check as a small function that returns a boolean or a denial reason. Compose them in the order above. The first failing check should terminate the request. Log that reason internally and return a generic response to the client. The order matters for performance: cheap checks such as session existence come before expensive checks such as a decision service call.

Now deliberately invert one check so that it continues on failure. Run the six requests again. Only the request that failed the inverted check will be granted incorrectly. This demonstrates that a single fail-open branch defeats an otherwise correct chain. Write a test that would catch the inverted branch and keep it in the suite.

### Reflection on Availability

A team may argue that denying when the decision service is slow will annoy users. The answer is to improve availability through redundant instances, timeouts with denial, and short-lived caches of stable data. Do not change the failure behaviour to permit. A system that is unavailable for a short period is a visible operational issue. A system that grants access during a failure is a security incident that may remain invisible for a long time.

Every extra check adds a failure point, but that is the price of defence in depth. The correct response is to make each check reliable and to fail closed when it is not. Monitor the rate of denials caused by service failures. A rising rate signals an infrastructure problem before users begin to complain.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification, section 7.2](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
