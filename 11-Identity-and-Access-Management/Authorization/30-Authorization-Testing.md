---
title: Authorization Testing
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - testing
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authorization Testing

> [!info]+ Key idea
>
> Authorization tests prove that each subject can perform only the actions policy allows. Build a matrix of subjects, actions, and objects, then automate it with synthetic identities and data.

## Introduction

Authorization logic changes often. Roles grow, policies are edited, and new endpoints appear. Tests are the only practical way to keep decisions correct as the system changes.

Testing authorization differs from testing business logic. The same endpoint must produce different outcomes for different subjects. A single happy-path test proves almost nothing.

> [!warning+] Authorized practice only
>
> Run tests against local or isolated environments with synthetic data. Never point an authorization test suite at a production system without explicit permission.

## Test dimensions

A good suite varies four dimensions.

1. Subject. Anonymous, low privilege, peer, owner, high privilege, cross tenant.
2. Action. Read, create, update, delete, export, administrative actions, unknown actions.
3. Object. Own object, peer object, cross-tenant object, missing object, archived object.
4. Context. Business hours, outside hours, healthy dependency, failed dependency.

Each combination has an expected decision. Record it in a table before writing tests.

| Subject | Action | Object | Expected |
|---|---|---|---|
| anonymous | read | any | 401 or 403 |
| peer | read | peer object | 403 |
| owner | read | own object | 200 |
| owner from north | read | object in south | 404 |
| reader | approve | invoice | 403 |
| admin | approve | invoice | 200 |
| any | unknown action | any | deny |

## Levels of testing

### Unit tests

Unit tests call the decision function directly with synthetic inputs. They are fast and cover rule branches.

```python
# Synthetic unit tests for a decision function
import unittest


class DecisionFunctionTests(unittest.TestCase):
    def build(self, **overrides):
        values = dict(
            role="reader", subject_tenant="north", object_tenant="north",
            action="document.read", owner_match=False,
        )
        values.update(overrides)
        return decide(**values)

    def test_owner_can_read(self):
        self.assertEqual(self.build(owner_match=True), "permit")

    def test_reader_can_read(self):
        self.assertEqual(self.build(), "permit")

    def test_peer_role_cannot_delete(self):
        self.assertEqual(self.build(action="document.delete"), "deny")

    def test_cross_tenant_denied(self):
        self.assertEqual(self.build(object_tenant="south"), "deny")

    def test_unknown_action_denied(self):
        self.assertEqual(self.build(action="document.export"), "deny")


if __name__ == "__main__":
    unittest.main()
```

Explanation: `decide` stands for the centralized decision function. Each test isolates one rule.

Expected output: five passing tests.

Common errors: testing only the happy path; using real identifiers; asserting a range of statuses instead of the exact one.

### Integration tests

Integration tests call real endpoints with a test client. They catch routes that forget to call the decision function.

```python
# Synthetic Django integration tests
from django.test import TestCase


class DocumentAccessTests(TestCase):
    def setUp(self):
        self.alice = create_lab_user("lab-alice", tenant="north", roles=["reader"])
        self.bob = create_lab_user("lab-bob", tenant="north", roles=["reader"])
        self.alice_doc = create_lab_document(owner=self.alice, tenant="north")
        self.bob_doc = create_lab_document(owner=self.bob, tenant="north")
        self.south_doc = create_lab_document(owner=self.bob, tenant="south")

    def test_alice_reads_own_document(self):
        self.client.force_login(self.alice)
        response = self.client.get(f"/api/documents/{self.alice_doc.pk}")
        self.assertEqual(response.status_code, 200)

    def test_alice_cannot_read_bob_document(self):
        self.client.force_login(self.alice)
        response = self.client.get(f"/api/documents/{self.bob_doc.pk}")
        self.assertEqual(response.status_code, 403)

    def test_alice_cannot_read_cross_tenant_document(self):
        self.client.force_login(self.alice)
        response = self.client.get(f"/api/documents/{self.south_doc.pk}")
        self.assertEqual(response.status_code, 404)
```

Explanation: the setup creates synthetic users and documents. Purpose: verify endpoint behavior with real middleware and queries.

Expected output: three passing tests.

Common errors: reusing production fixtures; asserting only that status is not 200; forgetting to clear the client between tests.

Security considerations: keep fixtures synthetic and never commit real tokens.

Limitations: integration tests may be slower. Keep the most important cases in this layer.

### Express integration tests

```javascript
// Synthetic Express tests with a local HTTP client, no real secrets
const request = require("supertest");
const app = require("../app");

describe("document authorization", function () {
  it("denies anonymous reads", async function () {
    const res = await request(app).get("/api/documents/doc-1");
    expect(res.status).toBe(401);
  });

  it("denies a reader from another tenant", async function () {
    const res = await request(app)
      .get("/api/documents/doc-1")
      .set("Authorization", "Bearer synthetic-south-token");
    expect([403, 404]).toContain(res.status);
  });
});
```

Explanation: the tests call the app with synthetic tokens. Purpose: verify middleware and handler checks together.

Dependencies and installation: `npm install --save-dev supertest jest`.

Expected output: passing tests.

Common errors: using real tokens; skipping negative cases.

### Route inventory test

A route inventory test catches endpoints added without checks.

```python
# Synthetic route inventory test
def test_all_routes_have_authorization_metadata():
    for route in registered_routes():
        if route.is_public:
            continue
        assert route.required_permission, f"missing permission on {route.path}"
```

Explanation: the test inspects route metadata. Purpose: prevent unprotected routes from shipping.

Expected output: passes only when every protected route declares a permission.

## Property-based and combinatorial tests

Authorization rules often involve several conditions. Property-based tests generate many synthetic combinations and assert invariants.

Invariants worth testing:

- A subject never sees an object from another tenant.
- An anonymous request never reaches a protected handler.
- An unknown action always denies.
- A deny rule always overrides a permit rule.
- A decision never depends on a client-supplied role.

```python
# synthetic combinatorial check
def test_no_cross_tenant_access(tenant_a, tenant_b):
    for action in ["document.read", "document.update", "document.delete"]:
        decision = decide(
            role="admin", subject_tenant=tenant_a,
            object_tenant=tenant_b, action=action,
        )
        assert decision == "deny"
```

Explanation: the test loops over actions with a cross-tenant subject. Purpose: ensure the tenant rule has no gap.

## Testing policy engines

When using a policy engine, test the policy itself and the integration.

1. Policy unit tests with synthetic inputs.
2. Conflict tests where deny and permit rules both match.
3. Tests for `not-applicable` and `indeterminate` outcomes.
4. Tests that the enforcement point treats both as deny.
5. Tests that policy version is recorded in logs.

## Continuous integration

Add these checks to the pipeline.

1. Unit tests for decision functions and policies.
2. Integration tests for protected endpoints.
3. Route inventory check.
4. Static check that serializers mark authority fields read-only.
5. Test fixture scan for secrets.

> [!important+] Fail the build on authorization regressions
>
> A failing authorization test should block deployment. Treat it as a release gate.

## Common mistakes

1. Testing only as an administrator.
2. Testing only the read action.
3. Using one tenant.
4. Using sequential identifiers that hide object-level bugs.
5. Asserting approximate outcomes.
6. Skipping failure-path tests for policy services.
7. Reusing production tokens in test configuration.

## Summary

Authorization testing varies subject, action, object, and context. Write fast unit tests for decision functions, integration tests for endpoints, and a route inventory test for missing checks. Add combinatorial checks for tenant and conflict rules. Keep all identities and data synthetic, assert exact outcomes, and make authorization tests a release gate.

## Test Data Design

Synthetic test data should mirror production structure without containing real data. Create at least two tenants, two peers in one tenant, one cross-tenant user, and one administrator. Use fixed identifiers so assertions are readable.

Keep fixtures in one helper. If each test creates its own users with different identifiers, failures become hard to diagnose.

## Test Pyramid for Authorization

Unit tests cover decision branches. They are fast and numerous. Integration tests cover endpoints with real middleware and queries. They are slower but catch missing checks. A small set of end-to-end tests covers complete flows.

Do not rely on manual testing alone. Manual checks are useful during design but cannot guard against regressions.

> [!important+] Negative tests are the point
>
> A test that only proves an administrator can read proves little. The value is in proving that a peer cannot.

## Continuous Integration Rules

Fail the build on any authorization test failure. Add a route inventory check and a serializer field check. Run the suite after every policy change.

## Common Mistakes and Misconceptions

Mistake one: using production data snapshots in tests.

Mistake two: asserting approximate statuses.

Mistake three: testing only one tenant.

Mistake four: skipping dependency failure tests.

Mistake five: treating a passing happy path as proof.

## Review Questions

1. What four dimensions should a test matrix vary?
2. Why are negative tests important?
3. What belongs in the integration layer?
4. Which CI checks catch unprotected routes?

## Additional Practical Example: Fixture Helper

```python
# Synthetic fixture helper, no real credentials
def make_subject(user_id, tenant, roles):
    return {"id": user_id, "tenant": tenant, "roles": frozenset(roles)}
```

Explanation: the helper keeps synthetic identities consistent.

Testing: assert two subjects in the same tenant have different identifiers.

## References

- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [Django testing documentation](https://docs.djangoproject.com/en/5.2/topics/testing/) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework testing](https://www.django-rest-framework.org/api-guide/testing/) — DRF. Accessed 2026-11-27.
- [Supertest documentation](https://github.com/ladjs/supertest) — OpenJS ecosystem. Accessed 2026-11-27.
- [Open Policy Agent testing documentation](https://www.openpolicyagent.org/docs/latest/policy-testing/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
