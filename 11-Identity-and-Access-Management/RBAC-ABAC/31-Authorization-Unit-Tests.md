---
title: Authorization Unit Tests
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - identity-and-access-management
  - testing
  - authorization
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/A01_2021-Broken_Access_Control/
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Authorization Unit Tests

> [!info]+ Key idea
>
> Authorization tests assert that allowed actions succeed and that denied actions fail, including missing roles, missing attributes, wrong tenants, and service failures. Tests are the only reliable way to prove that default deny and separation rules actually operate.

> [!important]+ Test both sides
> >
> A suite that only checks permitted actions will pass even when the system fails open. Always include negative cases that must deny.

## Introduction

Authorization logic is small but unforgiving. A single inverted condition or a missing check can expose every resource. Unit tests turn the intended behaviour into executable assertions. They also protect against regressions when roles, policies, or middleware change.

Testing authorization has a particular requirement. It is easy to write tests that prove the happy path and miss fail-open behaviour. A useful suite includes explicit cases for absence: no session, no role, missing attribute, unknown object, wrong tenant, unavailable decision service, and malformed decision response. Each must deny.

Tests should be written at two levels. Unit tests exercise a decision function directly with synthetic contexts. Integration tests call the real enforcement point through its public interface and assert the response status. Both are needed because a correct decision function behind a fail-open middleware still permits access.

The examples in this note use Python's `unittest` module and the evaluator from [[30-Python-Policy-Evaluator]]. They are lab examples and are `NOT_TESTED` in this note.

## Prerequisites

The examples require Python 3 with `unittest` from the standard library.

```bash
python -m unittest discover -v
```

Place the test file in the same lab directory as the evaluator module.

## Testing a Decision Function

The first suite tests the evaluator directly with a decision table. A table-driven test makes the cases readable and easy to extend.

```python
import unittest
from evaluator import decide, policies

class TestPolicyDecisions(unittest.TestCase):
    CASES = [
        ("active same department", {
            "action": "read", "object_type": "patient_record",
            "subject": {"status": "active", "department": "cardiology"},
            "object": {"department": "cardiology", "restricted": False},
        }, "Permit"),
        ("restricted record", {
            "action": "read", "object_type": "patient_record",
            "subject": {"status": "active", "department": "cardiology"},
            "object": {"department": "cardiology", "restricted": True},
        }, "Deny"),
        ("department mismatch", {
            "action": "read", "object_type": "patient_record",
            "subject": {"status": "active", "department": "radiology"},
            "object": {"department": "cardiology", "restricted": False},
        }, "Deny"),
        ("missing subject status", {
            "action": "read", "object_type": "patient_record",
            "subject": {"department": "cardiology"},
            "object": {"department": "cardiology", "restricted": False},
        }, "Deny"),
    ]

    def test_decision_table(self):
        for name, context, expected in self.CASES:
            with self.subTest(name=name):
                self.assertEqual(decide(policies, context).effect, expected)
```

The fourth case is the important one. A missing status attribute must deny. If the implementation changes to treat a missing status as active, this test fails.

## Testing RBAC Decisions

A second suite tests role-based logic. It covers assigned roles, wrong roles, unknown roles, and empty role sets.

```python
class TestRoleDecision(unittest.TestCase):
    def test_permission_requires_matching_role(self):
        permissions = [{"role": "reader", "action": "read",
                        "object_type": "report"}]
        roles = {"reader"}
        allowed = any(p["role"] in roles and p["action"] == "read"
                      and p["object_type"] == "report"
                      for p in permissions)
        self.assertTrue(allowed)

    def test_wrong_role_denies(self):
        permissions = [{"role": "reader", "action": "read",
                        "object_type": "report"}]
        roles = {"writer"}
        allowed = any(p["role"] in roles and p["action"] == "read"
                      and p["object_type"] == "report"
                      for p in permissions)
        self.assertFalse(allowed)

    def test_no_roles_denies(self):
        self.assertFalse(any(p["role"] in set() for p in []))
```

Add cases for exact string matching. A permission for `read` must not be satisfied by `read_all` or by `READ`. These cases catch prefix and case-insensitive comparison bugs.

## Testing Fail-Closed Behaviour

The enforcement wrapper must deny on every failure path.

```python
class Unavailable:
    def evaluate(self, context):
        raise RuntimeError("service unavailable")

class Malformed:
    def evaluate(self, context):
        return "Maybe"

class TestFailClosed(unittest.TestCase):
    def test_service_failure_denies(self):
        allowed, _ = enforce(Unavailable(), {})
        self.assertFalse(allowed)

    def test_unknown_decision_denies(self):
        allowed, _ = enforce(Malformed(), {})
        self.assertFalse(allowed)
```

These tests are essential. An exception handler that returns permit would pass every happy-path test and fail this one.

## Testing Constraints

Separation of duties tests should check both static and dynamic cases, including conflicts that arrive through inheritance.

```python
EXCLUSIONS = [("creator", "approver")]

def violates(roles, exclusions, edges=None):
    reached = set(roles)
    for left, right in exclusions:
        if left in reached and right in reached:
            return True
    return False

class TestConstraints(unittest.TestCase):
    def test_direct_conflict(self):
        self.assertTrue(violates({"creator", "approver"}, EXCLUSIONS))

    def test_safe_pair(self):
        self.assertFalse(violates({"creator", "auditor"}, EXCLUSIONS))

    def test_inherited_conflict(self):
        self.assertTrue(violates({"senior"}, EXCLUSIONS))
```

The third case assumes that `senior` is expanded to `creator` and `approver` by a closure function before the check. A production test must compute that closure explicitly.

## Testing Tenant Boundaries

A multi-tenant test must show that the same role in another tenant does not grant access.

```python
class TestTenantBoundary(unittest.TestCase):
    def test_cross_tenant_denies(self):
        assignment = {"user": "u-1", "role": "reader", "tenant": "tenant-a"}
        request = {"user": "u-1", "role": "reader", "tenant": "tenant-b"}
        self.assertNotEqual(assignment["tenant"], request["tenant"])
```

In a real system the assertion is on the decision, not on the data. Call the decision function with a context whose tenant differs from the assignment's tenant and assert deny.

## Integration Tests

Unit tests exercise logic in isolation. Integration tests call the real endpoint. A minimal integration test using Python's standard library is shown below.

```python
from urllib.request import Request, urlopen
from urllib.error import HTTPError

def attempt(url, headers=None):
    request = Request(url, headers=headers or {})
    try:
        return urlopen(request, timeout=2).status
    except HTTPError as exc:
        return exc.code

class TestEndpoint(unittest.TestCase):
    def test_anonymous_request_denied(self):
        self.assertEqual(attempt("http://127.0.0.1:8000/api/invoices/1"), 401)

    def test_wrong_role_denied(self):
        status = attempt(
            "http://127.0.0.1:8000/api/invoices/1",
            {"Cookie": "session_id=reader-session"})
        self.assertEqual(status, 404)
```

Run these against a local lab server with synthetic identities. Never point tests at a production system.

## Test Design Guidelines

A useful authorization test suite follows several rules.

Use descriptive case names that state the condition being tested. A reader scanning failures should know which rule broke.

Keep contexts minimal. Include only attributes relevant to the case. A large context hides which attribute caused the result.

Assert the exact effect, not merely that access was not granted. NotApplicable and Deny are different engine results even though enforcement denies both.

Include missing values for every attribute that a condition reads. A condition that assumes a value exists is a latent failure.

Include one test per enforcement point. A middleware fix does not prove that another route is protected.

Run tests in continuous integration so that a role or policy edit cannot change behaviour silently.

## Security Analysis

Tests are a control, not a proof. They cover only the cases someone thought to write. Maintain a checklist of known failure modes and confirm that each has a case. Review the suite when a new vulnerability is discovered and add a regression test.

Never use real user data in tests. Synthetic identities keep the suite safe to run anywhere. Do not commit session identifiers, tokens, or credentials.

## Common Mistakes

A common mistake is testing only permitted actions. Another is asserting a generic non-200 status instead of the exact expected code. A third is omitting missing-attribute cases. A fourth is testing the engine but not the enforcement point. A fifth is using production endpoints for integration tests.

## Summary

> [!important]+ Key points to remember
> >
> Test both permit and deny paths. Include missing roles, missing attributes, unknown values, constraint conflicts, wrong tenants, and service failures. Test the engine and every enforcement point. Use synthetic identities and run tests in continuous integration.

## Related Notes

- [[30-Python-Policy-Evaluator]] — the evaluator under test.
- [[21-Default-Deny]] — the fail-closed requirement.
- [[29-Express-Authorization-Middleware]] — an enforcement point to test.
- [[32-Multi-Tenant-Access-Checks]] — tenant boundary tests.

## Test Organization

Organize tests by the property they protect. One group covers decision logic, one covers RBAC permissions, one covers fail-closed behaviour, one covers constraints, one covers tenant boundaries, and one covers endpoints. This structure makes it clear which part of the system a failure affects. A single large test file with unrelated cases is harder to maintain.

Name each case after the condition it exercises. A name such as `restricted_record_denies` is useful. A name such as `test_case_12` is not. Use subtests when iterating over a decision table so that a failure identifies the specific row.

## Continuous Integration Details

Run unit tests on every commit and integration tests in a separate stage with a local server. Keep unit tests fast so that developers do not bypass them. Do not use production endpoints in integration tests. Use synthetic identities and a disposable database. Reset state between tests so that one test cannot affect another.

Track denial-path coverage separately. A suite can have high line coverage and still miss fail-open behaviour if no test asserts a denial. Review the negative cases when a new enforcement point is added. Add a test that enumerates routes and checks that protected ones require authentication.

## Regression Practice

When an authorization defect is found, write a failing test that reproduces it before changing the code. Confirm that the test fails for the expected reason. Then fix the code and confirm the test passes. Record the incident identifier in a comment so that the reason for the case remains clear. This practice turns each incident into a permanent guard.

## Common Test Mistakes

Testing only permitted actions is the most common mistake. Asserting a generic non-200 status instead of the exact expected code is the second. Omitting missing-attribute cases is the third. Testing the engine but not the enforcement point is the fourth. Using real credentials or production data is the fifth. Each has a concrete remedy described in this note.


## A Complete Test Plan

A complete authorization test plan covers five layers. The decision layer is tested by supplying contexts directly to the engine and asserting the effect. The policy layer is tested with a decision table that varies one condition at a time. The role layer is tested with combinations of assigned and active roles. The enforcement layer is tested with direct calls to middleware or decorators. The endpoint layer is tested over HTTP against a local server.

Each layer has different failure modes. The decision layer may mishandle Indeterminate. The policy layer may use the wrong combining algorithm. The role layer may fail to scope assignments by tenant. The enforcement layer may fail open on missing data. The endpoint layer may omit the middleware entirely. A test at one layer cannot detect a defect at another, which is why all five are needed.

Write the negative cases first. For each layer, list every way access could be granted incorrectly: no session, no role, wrong role, missing attribute, wrong tenant, expired assignment, unavailable service, malformed response. Assert denial for each. Then write the positive cases that should be allowed. This ordering keeps fail-open defects visible.

## Test Data Design

Use synthetic identities with descriptive identifiers that encode the scenario. A user named `u-active-cardiology` is clearer than `u-1001` when reading a failure report. Keep a fixture per scenario rather than mutating a shared fixture, because mutation makes tests depend on order. Reset state between tests.

Create two tenants with identical role names and object identifiers but different data. This is the only reliable way to detect a missing tenant predicate. A test where the tenants differ in many ways may pass for the wrong reason. By keeping everything identical except the tenant, the test isolates the boundary.

Use boundary values for thresholds and time windows. If a policy permits amounts at or below one thousand, test 999, 1000, and 1001. If the window is eight to eighteen, test eight, twelve, seventeen, and eighteen. These cases catch off-by-one errors that a single happy-path test cannot.

## Running and Interpreting Tests

Run unit tests on every commit. Keep them fast by avoiding network calls and databases where possible. Run integration tests in a separate stage with a disposable server and database. Never point a test at a production system. Confirm that test data cannot leak into a demo database.

Interpret results carefully. A passing test suite proves only that the cases in the suite behave as expected. When an authorization incident occurs, add a case that reproduces it before fixing the code. The case becomes a permanent guard and the incident becomes an improvement in the suite. Track the number of denial cases so that a future refactor does not drop them.

## Reviewer Checklist

A reviewer of an authorization test suite should ask the following questions. Does every protected endpoint have a denial test? Are missing attributes tested? Are wrong tenants tested? Are expired assignments tested? Are service failures tested? Are exact status codes asserted? Is the test data synthetic? Do tests reset state? Is the suite run in continuous integration? A no answer to any question is a finding to address.


## Additional Review Notes

A test suite is itself a security artifact and should be reviewed. Check that the synthetic identities cannot be confused with real users. Check that no credential or token is committed. Check that tests reset state so that order does not affect results. Check that assertions use exact expected outcomes rather than broad ranges. Check that negative cases are named clearly so that a failure tells the reader which control broke.

Add a test that runs the same decision through two enforcement points and asserts identical results. A divergence indicates that one path has a different check or a stale cache. This is especially valuable in applications with both a web interface and an application programming interface.

## Closing Perspective

Authorization tests are the only practical way to demonstrate that a design behaves as intended across many inputs. A short suite that covers denial paths is worth more than a long suite of happy paths. Keep it fast, keep it synthetic, and grow it after every incident. The suite then becomes a durable record of the failures the system must never repeat.


## Additional Test Patterns

A parameterized test over a decision table is the most compact way to cover many cases. Each row is a small dictionary with a name, a context, and an expected effect. The test loops over rows and uses a subtest so that a failure reports the row name. Add rows over time as new conditions are introduced. The table becomes the clearest statement of intended behaviour.

A property test can check invariants that should hold for all inputs. For example, for any context where the subject is inactive, the decision must be Deny. A property test generates many synthetic contexts and asserts the invariant. This catches surprising interactions that a hand-written table may miss.

A test for every enforcement point should call the real middleware or decorator, not just the decision function. A correct engine behind an unprotected route provides no security. An endpoint inventory test that enumerates routes and checks that each protected path requires authentication is a useful addition in large frameworks.

## Test Maintenance

Tests must evolve with the system. When a role is renamed, update test fixtures and keep identifiers stable where possible. When a new attribute is added, add a case where it is missing. When a policy is changed, rerun the full suite and review any changed expectations. A test expectation that changes without a documented reason is a signal that the policy change may have been broader than intended.

Keep test data synthetic and descriptive. Do not use real identifiers, even in a local lab. A test suite that is safe to run anywhere can be shared across environments and used in continuous integration without risk.


## Additional Detailed Example

A synthetic test suite for an approval endpoint contains five cases. The first sends no session and expects 401. The second sends a session with the wrong permission and expects 403. The third sends a valid session with the right permission but an invoice from another tenant and expects 404. The fourth sends a valid session where the principal is the invoice creator and expects a denial. The fifth sends a fully valid approval and expects 200.

Each case creates its own fixture so that order does not matter. The fixtures use synthetic identifiers that describe the scenario. The test asserts the exact status code and checks that no business side effect occurred in the denial cases. The last check is important: a denial that still writes a record is a defect even when the response code is correct.

Add a sixth case where the decision service is unavailable and confirm that the endpoint denies. Add a seventh where the context is missing a required attribute. These two cases protect against fail-open behaviour that the first five would not detect.

## Test Review Checklist

A reviewer should confirm that every protected endpoint has a denial test, that exact outcomes are asserted, that side effects are checked, that fixtures are independent, that data is synthetic, that missing attributes are tested, that service failures are tested, and that the suite runs automatically. A missing item is a finding. Keep the checklist with the suite so that a new endpoint is added only with its tests.

## Final Perspective

Authorization tests are a record of the failures the system promises not to repeat. A suite with strong denial coverage is one of the cheapest security controls a team can maintain. Keep it small enough to run often and clear enough to review. Grow it after every incident. Over time, the suite becomes a specification of the authorization behaviour that the organization relies on.


## Working Example of a Regression Case

Suppose a defect allowed a user from tenant A to read a record in tenant B because a cache key omitted the tenant. Write a test that performs a decision in tenant A, then a decision for the same user and object identifier in tenant B, and asserts that the second is denied. Run the test before the fix and confirm that it fails. After adding the tenant to the cache key, confirm that it passes.

Record the defect in a comment with a short description. The test then documents both the expected behaviour and the reason it is tested. Repeat this practice for every authorization defect found. Over time the suite becomes a precise history of the ways the system could have failed.

## Final Advice on Coverage

Aim for coverage of behaviour, not lines of code. A single line that returns permit on a failure path is more dangerous than a hundred untested lines of formatting. Review the negative cases first. Ask whether every way of being unauthorised has a test. Then add the positive cases to confirm that legitimate work still functions.


## Additional Coverage Exercise

Build a table of ten cases for a decision function: permit, explicit deny, department mismatch, outside hours, restricted object, inactive subject, missing status, missing object attribute, wrong tenant, and unavailable service. Assert the exact effect for each. Then remove one case at a time and ask which defect could slip through. The exercise shows why each denial case earns its place.

Keep the table in version control with the code. Add a row for every defect found in testing or production. Over time the table becomes the most accurate description of the system's authorization behaviour.


## Additional Practice Note

Create a mutation exercise. Change one condition in a policy from an exact equality to a prefix match, then run the test suite without looking at the diff. A good suite should fail. Restore the condition and confirm that the suite passes. Repeat with a change that removes a tenant filter from a query. The exercise shows whether the tests actually protect the properties the team cares about.

A suite that passes after a deliberate weakening of a control is not protecting that control. Add the missing case and repeat. This practice turns a test suite from a collection of examples into a real security control.


## Final Study Guide

A reader should be able to answer four questions after studying this note. Why test denial paths? Because a suite of happy paths cannot detect fail-open code. What should a negative case assert? The exact expected outcome and the absence of side effects. What data should tests use? Synthetic identities with descriptive names. When should a test be added? Before fixing a defect, so that the defect cannot return.

These four answers capture the practice. Apply them to every enforcement point, every policy change, and every role change. A suite built this way is a durable security control.

## Final Caveat

A passing test suite proves only that the cases in it behave as expected. New conditions create new input space. Add cases when the policy changes, when attributes change source, and when an incident reveals a new failure mode.


## One Last Check

Review the suite after each release. Confirm that negative cases still assert denial and that new endpoints have tests. A suite that grows only with happy paths slowly loses its value. Keep the failure cases prominent so that a future change cannot remove them unnoticed.

The cheapest test to add is the one that reproduces a real defect. Write it before the fix, confirm that it fails, and keep it permanently. A suite built this way records the organization's experience and prevents the same mistake from being repeated.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
