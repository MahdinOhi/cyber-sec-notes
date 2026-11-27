---
title: Tenant Authorization Lab
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - lab
  - multi-tenancy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Tenant Authorization Lab

> [!info]+ Key idea
>
> In this lab you build tenant-aware authorization for a two-tenant application. You will see how a tenant-scoped repository, tenant-aware cache keys, and a two-tenant test matrix prevent cross-customer data leaks.

> [!warning]+ Authorized practice
>
> Use only synthetic tenants and local code. Never connect this lab to a real multi-tenant system or use real customer data.

## Lab Title

Tenant-Aware Authorization Lab

## Objective

By the end of this lab you will be able to:

1. Derive tenant from a trusted session rather than client input.
2. Build a tenant-scoped repository for data access.
3. Construct cache keys that include the tenant.
4. Scope a background export job by tenant.
5. Run a two-tenant test matrix that detects isolation failures.

## Difficulty

Advanced. You need Python classes, dictionaries, and unit tests. Review [[22-Tenant-Isolation-Failures]] first.

## Estimated Duration

110 minutes.

## Prerequisites

- Python 3.11 or later.
- A local editor and terminal.
- Reading of [[27-Tenant-Aware-Authorization]] and [[18-IDOR-and-BOLA]].
- Familiarity with caching concepts.

## Environment

Create an isolated folder named `tenant-lab`.

```text
tenant-lab/
  tenancy.py
  test_tenancy.py
```

The lab uses in-memory dictionaries. No external database or cache server is required.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.11+ | Runtime and tests | Install from python.org |
| Text editor | Edit source files | Any local editor |
| Terminal | Run commands | Built into the operating system |

No third-party packages are required.

## Setup Instructions

```bash
mkdir -p ~/tenant-lab
cd ~/tenant-lab
touch tenancy.py test_tenancy.py
python3 --version
```

Explanation: create the lab directory and files and print the Python version.

Expected output format: a line such as `Python 3.11.9`. Illustrative, not captured evidence.

Common errors: importing from the wrong directory. Change into `tenant-lab`.

## Test Identities

| User ID | Tenant | Role | Purpose |
|---|---|---|---|
| usr-n1 | north | reader | North tenant reader |
| usr-n2 | north | admin | North tenant admin |
| usr-s1 | south | reader | South tenant reader |

Synthetic documents:

| Document ID | Tenant | Owner | Title |
|---|---|---|---|
| doc-n1 | north | usr-n1 | North synthetic one |
| doc-n2 | north | usr-n2 | North synthetic two |
| doc-s1 | south | usr-s1 | South synthetic one |

All sessions contain only a user identifier and a tenant. The tenant is set by the server at login.

## Step-by-Step Procedure

1. Implement a session store that binds each user to a tenant.
2. Implement a tenant-scoped repository that requires a tenant at construction.
3. Implement a cache key builder that includes tenant and policy version.
4. Implement a tenant-scoped export function.
5. Build a handler that ignores a client-supplied tenant field.
6. Write a two-tenant test matrix.
7. Demonstrate that removing the tenant condition causes a test failure.

The diagram shows the request flow.

```mermaid
flowchart TD
  A["Request with session"] --> B["Resolve tenant from session"]
  B --> C{"Tenant present"}
  C -- No --> D["Return 403"]
  C -- Yes --> E["Ignore client tenant field"]
  E --> F["Build tenant-scoped repository"]
  F --> G["Query returns rows in tenant only"]
  G --> H["Cache key includes tenant"]
  H --> I["Audit log records tenant"]
  I --> J["Return response"]
```

Explanation: the tenant flows from the session to the repository, cache, and log. See [[27-Tenant-Aware-Authorization]].

## Commands and Code

### Session and data store

Purpose: create synthetic sessions and documents.

Prerequisites: Python 3.11 or later.

Dependencies: standard library.

Installation: no extra packages.

```python
# tenancy.py - synthetic tenant lab, no real credentials
from dataclasses import dataclass
import hashlib

POLICY_VERSION = "tenant-lab-1"

SESSIONS = {
    "session-n1": {"subject": "usr-n1", "tenant": "north"},
    "session-n2": {"subject": "usr-n2", "tenant": "north"},
    "session-s1": {"subject": "usr-s1", "tenant": "south"},
}

DOCUMENTS = {
    "doc-n1": {"tenant": "north", "owner": "usr-n1",
               "title": "North synthetic one"},
    "doc-n2": {"tenant": "north", "owner": "usr-n2",
               "title": "North synthetic two"},
    "doc-s1": {"tenant": "south", "owner": "usr-s1",
               "title": "South synthetic one"},
}
```

Explanation: sessions bind a subject to a tenant. Purpose: show that tenant comes from server state.

### Trusted context builder

```python
# Synthetic context builder, no real credentials
@dataclass(frozen=True)
class Context:
    subject_id: str
    tenant_id: str


def build_context(session_id):
    session = SESSIONS.get(session_id)
    if not session or not session.get("tenant"):
        return None
    return Context(session["subject"], session["tenant"])
```

Explanation: a frozen context prevents mutation. A missing tenant returns `None`, which callers must treat as denial.

Common errors: building context from a client header; falling back to a default tenant.

### Tenant-scoped repository

```python
# Synthetic repository, no real credentials
class TenantRepository:
    def __init__(self, context, records):
        if context is None or not context.tenant_id:
            raise ValueError("tenant context is required")
        self.context = context
        self.records = records

    def visible(self):
        return {
            key: value for key, value in self.records.items()
            if value["tenant"] == self.context.tenant_id
        }

    def get(self, document_id):
        doc = self.records.get(document_id)
        if doc is None or doc["tenant"] != self.context.tenant_id:
            return None
        return doc
```

Explanation: the constructor refuses a missing tenant. `get` returns a document only when its tenant matches. Purpose: make unscoped access hard.

Expected output: only rows in the configured tenant.

Common errors: exposing `records` directly to handlers; allowing an empty tenant.

### Tenant-aware cache key

```python
# Synthetic cache key builder, no real credentials
def cache_key(context, resource, policy_version=POLICY_VERSION):
    raw = "|".join([
        context.tenant_id,
        context.subject_id,
        resource,
        policy_version,
    ]).encode("utf-8")
    return "authz:" + hashlib.sha256(raw).hexdigest()
```

Explanation: tenant, subject, resource, and policy version form the key. Purpose: prevent a north response from being served to south.

Expected output format: a stable string beginning with `authz:`.

Common errors: using only the resource identifier; omitting policy version.

### Tenant-scoped export

```python
# Synthetic export function, no real credentials
def export_titles(context):
    if context is None:
        raise PermissionError("no tenant context")
    repo = TenantRepository(context, DOCUMENTS)
    titles = [doc["title"] for doc in repo.visible().values()]
    return {"tenant": context.tenant_id, "titles": sorted(titles)}
```

Explanation: the export uses the scoped repository. Purpose: prevent a global scan.

Expected output: a dictionary with the tenant and sorted titles.

Common errors: iterating `DOCUMENTS` directly; building a path from a client value.

### Handler that ignores client tenant hints

```python
# Synthetic handler, no real secrets
def read_document(session_id, document_id, client_tenant=None):
    """Client tenant is accepted only to show it is ignored."""
    context = build_context(session_id)
    if context is None:
        return {"status": 403, "error": "no tenant context"}

    repo = TenantRepository(context, DOCUMENTS)
    doc = repo.get(document_id)
    if doc is None:
        return {"status": 404, "error": "not found"}

    key = cache_key(context, document_id)
    return {"status": 200, "body": doc, "cache_key": key,
            "ignored_client_tenant": client_tenant}
```

Explanation: `client_tenant` is recorded only for demonstration and never used in a decision.

Expected output: 403, 404, or 200.

### Two-tenant tests

```python
# test_tenancy.py - synthetic tests, no real credentials
import unittest
from tenancy import (
    build_context, read_document, export_titles,
    TenantRepository, DOCUMENTS, cache_key,
)


class TenantTests(unittest.TestCase):
    def test_north_reads_own(self):
        result = read_document("session-n1", "doc-n1")
        self.assertEqual(result["status"], 200)

    def test_north_cannot_read_south(self):
        result = read_document("session-n1", "doc-s1")
        self.assertEqual(result["status"], 404)

    def test_south_cannot_read_north(self):
        result = read_document("session-s1", "doc-n2")
        self.assertEqual(result["status"], 404)

    def test_client_tenant_field_ignored(self):
        result = read_document("session-n1", "doc-s1", client_tenant="south")
        self.assertEqual(result["status"], 404)

    def test_repository_requires_tenant(self):
        with self.assertRaises(ValueError):
            TenantRepository(None, DOCUMENTS)

    def test_export_is_scoped(self):
        result = export_titles(build_context("session-n1"))
        self.assertEqual(result["tenant"], "north")
        self.assertNotIn("South synthetic one", result["titles"])

    def test_cache_keys_differ_by_tenant(self):
        north = cache_key(build_context("session-n1"), "doc-n1")
        south = cache_key(build_context("session-s1"), "doc-n1")
        self.assertNotEqual(north, south)


if __name__ == "__main__":
    unittest.main()
```

Explanation: the tests cover both directions, client hints, missing context, export, and cache separation.

Expected output format: seven passing tests.

### Running the tests

```bash
cd ~/tenant-lab
python3 -m unittest -v
```

Purpose: run the suite.

## Expected Results

- Seven tests pass.
- North users read north documents only.
- South users cannot read north documents.
- A client-supplied tenant value does not change the decision.
- A repository cannot be built without tenant context.
- Exports contain only the caller's tenant data.
- Cache keys differ between tenants.

## Technical Explanation

Tenant isolation is a security boundary. The invariant is that a subject may access only objects with the same tenant, unless a reviewed cross-tenant rule applies.

The lab enforces the invariant in four places.

1. Context comes from a server-created session. A client hint is ignored.
2. The repository requires a tenant and filters every read.
3. Cache keys include the tenant, preventing cross-tenant response reuse.
4. The export uses the repository, preventing a global scan.

Multiple layers matter. If a new handler calls `DOCUMENTS` directly, the repository cannot help. If the repository is skipped but the cache key includes tenant, stale data is at least separated. Defense in depth gives more than one chance to stop a leak.

Cross-tenant access is sometimes required for support. Implement it as an explicit, audited rule with step-up authentication. Do not implement it by trusting a client tenant field. See [[22-Tenant-Isolation-Failures]].

The cache key also includes the policy version. After a policy change, old cached decisions become unreachable. That reduces stale decisions without a complex invalidation system.

## Verification

1. Run the suite and confirm seven passing tests.
2. Remove the tenant condition from `TenantRepository.get` and rerun. The cross-tenant tests should fail. Restore it.
3. Remove tenant from `cache_key` and rerun. The cache key test should fail. Restore it.
4. Change `export_titles` to iterate `DOCUMENTS` directly and rerun. The export test should fail. Restore it.
5. Confirm all identifiers and titles are synthetic.

These steps prove the tests detect each isolation failure.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: tenancy` | Wrong directory | Change into `tenant-lab` |
| Cross-tenant test returns 200 | Tenant condition removed | Restore repository filter |
| Cache key test fails | Tenant omitted from key | Restore the key field |
| Export test fails | Global dictionary used | Use the tenant repository |
| Repository error not raised | Tenant check removed | Restore constructor guard |

## Security Considerations

- Use synthetic tenants only.
- Derive tenant from verified server state.
- Ignore client tenant hints.
- Fail closed when tenant context is absent.
- Include tenant in cache keys and job payloads.
- Log tenant, subject, action, and object for every decision.
- Treat cross-tenant access as a high-risk feature with extra review.
- Do not log document contents or personal data.

## Cleanup

```bash
cd ~
rm -rf ~/tenant-lab
```

Explanation: remove the lab directory when finished.

## Review Questions

1. Why must tenant come from the session rather than a request field?
2. What happens if the repository constructor allows an empty tenant?
3. Why include policy version in a cache key?
4. How does the export function avoid a global scan?
5. Which test fails when the cache key omits tenant?
6. How would you implement audited cross-tenant support access?
7. Why is one layer of defense not enough for tenant isolation?

### Extension: Client Tenant Parameter

Add a `tenant` query parameter to the handler and confirm it is ignored. Write a test where a north user requests a south document while sending `tenant=south`. The response must still be 404.

This extension proves that the decision depends only on the session tenant. See [[22-Tenant-Isolation-Failures]].

### Extension: Tenant Switching

Implement a switch operation that validates membership before changing the active tenant.

```python
# Synthetic tenant switch with membership check
MEMBERSHIPS = {
    "usr-n1": frozenset({"north"}),
    "usr-s1": frozenset({"south"}),
}


def switch(session_id, requested_tenant, sessions):
    session = sessions[session_id]
    if requested_tenant not in MEMBERSHIPS[session["subject"]]:
        raise PermissionError("not a member")
    session["tenant"] = requested_tenant
```

Explanation: the switch checks membership and logs would be added in production.

Expected output: an updated session or an exception.

Testing: assert a north user cannot switch to south.

### Extension: Audited Cross-Tenant Support Access

Add a controlled support path. A support subject may read one foreign document when an explicit grant exists and has not expired. Record the grant reason in an audit event. Confirm that normal readers cannot use the path.

This extension shows that cross-tenant access must be explicit, time-limited, and logged. See [[27-Tenant-Aware-Authorization]].

### Discussion Questions with Guidance

Question one asks why the tenant must come from the session. Guidance: a client value is an attack input.

Question two asks why cache keys include tenant. Guidance: without it, one tenant may receive another tenant's cached response.

Question three asks why a repository is useful. Guidance: it makes unscoped access difficult and centralizes the filter.

### What This Lab Does Not Cover

The lab does not cover schema-per-tenant or database-per-tenant isolation. It does not model a real cache server or a distributed job queue. Those designs trade cost for stronger boundaries.

The lab also does not cover incident response after a suspected leak. That belongs in `09-Digital-Forensics/` notes.

### Self-Assessment

Explain aloud the isolation invariant, the four places the lab enforces it, and why a two-tenant matrix is necessary. Revisit [[27-Tenant-Aware-Authorization]] if any point is unclear.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django queryset documentation](https://docs.djangoproject.com/en/5.2/ref/models/querysets/) — Django Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
