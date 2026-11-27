---
title: IDOR Test Lab
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - lab
  - idor
  - object-level
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# IDOR Test Lab

> [!info]+ Key idea
>
> In this lab you reproduce an insecure direct object reference in a local application you own, observe the leak with synthetic records, then fix it with a scoped query and an ownership check.

> [!warning]+ Authorized practice only
>
> Use only the isolated lab described here. Never enumerate identifiers or test object-level access on a production system without written permission. Use synthetic identities and records only.

## Lab Title

Insecure Direct Object Reference Test and Fix Lab

## Objective

By the end of this lab you will be able to:

1. Reproduce an IDOR in a local handler.
2. Explain why authentication does not prevent IDOR.
3. Apply a tenant-scoped query and an ownership check.
4. Write regression tests with two synthetic users.
5. Explain why hiding UI links does not fix the flaw.

## Difficulty

Intermediate. You need basic Python and HTTP test concepts.

## Estimated Duration

90 minutes.

## Prerequisites

- Python 3.11 or later.
- A local editor and terminal.
- Reading of [[18-IDOR-and-BOLA]] and [[26-Resource-Ownership-Checks]].
- Review of [[17-Broken-Access-Control]] for the broader category.

## Environment

Create an isolated folder named `idor-lab`.

```text
idor-lab/
  app.py
  test_app.py
```

The application is a small in-memory service. No database server and no network exposure are required. Bind any local server to `127.0.0.1` only.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.11+ | Runtime and tests | Install from python.org |
| Text editor | Edit source files | Any local editor |
| Terminal | Run commands | Built into the operating system |

No third-party packages are required for the core lab. A local HTTP framework is optional for an extension.

## Setup Instructions

```bash
mkdir -p ~/idor-lab
cd ~/idor-lab
touch app.py test_app.py
python3 --version
```

Explanation: create the lab directory and files, then check the Python version.

Expected output format: a version line such as `Python 3.11.9`. Illustrative, not captured evidence.

Common errors: running from a different directory causes import errors. Change into `idor-lab`.

## Test Identities

| User ID | Tenant | Role | Purpose |
|---|---|---|---|
| usr-alice | north | reader | Owner of doc-1 and doc-4 |
| usr-bob | north | reader | Owner of doc-2 |
| usr-carol | south | reader | Owner of doc-3 |
| anon | none | anonymous | Unauthenticated caller |

Synthetic documents:

| Document ID | Owner | Tenant | Title |
|---|---|---|---|
| doc-1 | usr-alice | north | Synthetic alpha report |
| doc-2 | usr-bob | north | Synthetic beta report |
| doc-3 | usr-carol | south | Synthetic gamma report |
| doc-4 | usr-alice | north | Synthetic archived report |

## Step-by-Step Procedure

1. Implement a vulnerable handler that fetches by identifier only.
2. Write a test that shows alice can read bob's document through the vulnerable handler.
3. Replace the handler with a scoped query and ownership check.
4. Rerun the test and confirm it fails against the fixed handler.
5. Add tests for missing objects, cross-tenant objects, and anonymous callers.
6. Explain why a hidden link would not stop the request.

The diagram contrasts the two handlers.

```mermaid
flowchart TD
  A["Caller requests document id"] --> B{"Vulnerable handler"}
  B --> C["Fetch by id only"]
  C --> D["Return document to any authenticated caller"]
  E["Caller requests document id"] --> F{"Fixed handler"}
  F --> G["Fetch with tenant condition"]
  G --> H{"Object found"}
  H -- No --> I["Return 404"]
  H -- Yes --> J["Check owner or viewer relationship"]
  J -- No --> K["Return 403"]
  J -- Yes --> L["Return document"]
```

Explanation: the fixed handler adds two gates. The tenant filter prevents cross-tenant reads. The ownership check prevents peer reads. See [[05-Access-Decision-Flow]].

## Commands and Code

### Synthetic data store

Purpose: provide an in-memory store for the lab.

Prerequisites: Python 3.11 or later.

Dependencies: Python standard library.

Installation: no extra packages.

```python
# app.py - synthetic IDOR lab, no real credentials
DOCUMENTS = {
    "doc-1": {"owner": "usr-alice", "tenant": "north",
              "title": "Synthetic alpha report"},
    "doc-2": {"owner": "usr-bob", "tenant": "north",
              "title": "Synthetic beta report"},
    "doc-3": {"owner": "usr-carol", "tenant": "south",
              "title": "Synthetic gamma report"},
    "doc-4": {"owner": "usr-alice", "tenant": "north",
              "title": "Synthetic archived report"},
}

USERS = {
    "usr-alice": {"tenant": "north", "roles": frozenset({"reader"})},
    "usr-bob": {"tenant": "north", "roles": frozenset({"reader"})},
    "usr-carol": {"tenant": "south", "roles": frozenset({"reader"})},
}


def response(status, body=None):
    return {"status": status, "body": body or {}}
```

Explanation: dictionaries hold synthetic records. `response` creates a simple result object.

### Vulnerable handler

```python
# Vulnerable version, used only to demonstrate the flaw in the lab
def get_document_vulnerable(session, document_id):
    """Fetch by identifier without checking owner or tenant."""
    if not session:
        return response(401, {"error": "authentication required"})
    doc = DOCUMENTS.get(document_id)
    if doc is None:
        return response(404, {"error": "not found"})
    return response(200, doc)
```

Explanation: the handler checks only that a session exists. Any authenticated caller can read any document. Purpose: reproduce the IDOR.

Expected output format: a response dictionary.

Common errors: treating the session check as authorization. It is only authentication.

### Fixed handler

```python
# Fixed version with tenant scope and ownership check
def get_document_fixed(session, document_id):
    if not session:
        return response(401, {"error": "authentication required"})

    tenant = USERS[session]["tenant"]

    # Query scope: only rows in the subject's tenant are visible.
    doc = DOCUMENTS.get(document_id)
    if doc is None or doc["tenant"] != tenant:
        return response(404, {"error": "not found"})

    # Object-level check: owner or explicit viewer may read.
    is_owner = doc["owner"] == session
    is_viewer = session in doc.get("viewer_ids", set())
    if not (is_owner or is_viewer):
        return response(403, {"error": "forbidden"})

    return response(200, doc)
```

Explanation: the tenant check returns 404 so the response does not confirm that a foreign object exists. The ownership check returns 403 for a peer object in the same tenant.

Expected output format: a response dictionary with status 401, 404, 403, or 200.

Common errors: returning the document before the checks; taking tenant from a request parameter; using a different status for missing and cross-tenant objects when privacy matters.

Security considerations: log the denial with subject, object, and reason. See [[31-Authorization-Audit-Logging]].

Limitations: an in-memory dictionary does not show SQL injection. Use parameterized queries in real code.

### Tests

```python
# test_app.py - synthetic tests, no real credentials
import unittest
from app import get_document_vulnerable, get_document_fixed


class IdorTests(unittest.TestCase):
    def test_vulnerable_handler_leaks_peer_document(self):
        result = get_document_vulnerable("usr-alice", "doc-2")
        self.assertEqual(result["status"], 200)

    def test_fixed_handler_denies_peer_document(self):
        result = get_document_fixed("usr-alice", "doc-2")
        self.assertEqual(result["status"], 403)

    def test_fixed_handler_allows_owner(self):
        result = get_document_fixed("usr-alice", "doc-1")
        self.assertEqual(result["status"], 200)

    def test_fixed_handler_hides_cross_tenant_object(self):
        result = get_document_fixed("usr-alice", "doc-3")
        self.assertEqual(result["status"], 404)

    def test_fixed_handler_denies_anonymous(self):
        result = get_document_fixed(None, "doc-1")
        self.assertEqual(result["status"], 401)

    def test_fixed_handler_hides_missing_object(self):
        result = get_document_fixed("usr-alice", "doc-99")
        self.assertEqual(result["status"], 404)


if __name__ == "__main__":
    unittest.main()
```

Explanation: the first test documents the vulnerable behavior. The remaining tests verify the fix.

Expected output format: six passing tests.

Common errors: asserting only that status is not 200. Assert exact codes.

### Running the tests

```bash
cd ~/idor-lab
python3 -m unittest -v
```

Purpose: run the suite.

## Expected Results

- The vulnerable handler returns status 200 for alice reading bob's document. This demonstrates the flaw.
- The fixed handler returns 403 for that request.
- The fixed handler returns 200 for the owner.
- The fixed handler returns 404 for cross-tenant and missing objects.
- The fixed handler returns 401 for an anonymous caller.
- Six tests pass.

## Technical Explanation

An IDOR occurs when a client-supplied identifier is treated as authority. The server knows who the caller is but does not ask whether that caller may access the named object. Authentication is necessary but not sufficient.

The fix has two layers. The tenant condition is a data-layer filter. It prevents foreign rows from becoming visible at all. The ownership check is an object-level authorization rule. It handles peers within the same tenant.

Returning 404 for a cross-tenant object avoids existence disclosure. If the server returned 403, an attacker could learn which identifiers exist in other tenants. Consistency between missing and foreign objects is a privacy choice. Use it for sensitive resources.

Hiding a link in the user interface does not fix this flaw. The endpoint still exists. An attacker can send a request directly with a proxy or script. The only fix is server-side authorization. This principle appears across [[17-Broken-Access-Control]] and [[19-Broken-Function-Level-Authorization]].

> [!note+] Identifiers are not secrets
>
> Unique identifiers raise the effort of enumeration. They do not enforce authorization. Keep the checks even when identifiers are hard to guess.

## Verification

1. Run the suite and confirm six passing tests.
2. Temporarily remove the tenant check from `get_document_fixed` and rerun. The cross-tenant test should fail. Restore it.
3. Temporarily remove the ownership check and rerun. The peer test should fail. Restore it.
4. Confirm every document and user is synthetic.
5. Confirm no test connects to a network service.

These steps prove that each layer of the fix matters.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: app` | Wrong directory | Change into `idor-lab` |
| Vulnerable test fails | Handler already fixed | Restore the vulnerable version for that step |
| Cross-tenant test returns 403 | Tenant check returns wrong code | Return 404 for foreign objects |
| Peer test returns 404 | Tenant check blocks same tenant | Check tenant values in the dictionaries |
| Anonymous test returns 403 | Session check missing | Return 401 when no session exists |

## Security Considerations

- Keep the lab offline and isolated.
- Use only synthetic users and documents.
- Never point the test suite at a real application.
- In production, use parameterized database queries with tenant conditions.
- Log denials with reason codes.
- Apply the same checks to update, delete, export, and custom actions.
- Do not rely on hidden UI elements or hard-to-guess identifiers.

## Cleanup

```bash
cd ~
rm -rf ~/idor-lab
```

Explanation: remove the lab directory when finished.

## Review Questions

1. Why does a valid session not prevent IDOR?
2. What does the tenant filter add beyond the ownership check?
3. Why return 404 for a cross-tenant object instead of 403?
4. Why does hiding a link not fix the flaw?
5. Which test would fail if the ownership check were removed?
6. How would you extend the fix to an update endpoint?
7. Why are unique identifiers not a substitute for authorization?

### Extension: Update and Export Endpoints

Object-level flaws often hide in operations other than read. Add an update handler and an export handler to the lab. Apply the same tenant filter and ownership check. Then write tests where alice attempts to update and export bob's document.

Steps:

1. Implement `update_document(session, document_id, patch)` using `get_document_fixed` logic.
2. Implement `export_document(session, document_id)` with the same checks.
3. Add tests asserting 403 for peer access on both.
4. Add a test asserting 404 for cross-tenant access on both.

If either endpoint returns data without a check, the extension found a real gap.

### Extension: Viewer Relationships

Add a `viewer_ids` set to a synthetic document and grant alice viewer access to doc-2. Change the fixed handler to allow explicit viewers. Then confirm that a viewer can read but not write.

This extension demonstrates that ownership is one of several valid relationships. See [[26-Resource-Ownership-Checks]].

### Detection Extension

Write a helper that counts object identifiers requested by one subject in a short window. Feed it synthetic request records. Alert when the count exceeds a threshold.

```python
# Synthetic enumeration detector, no real credentials
def count_identifiers(events, subject):
    return len({event["object_id"] for event in events
                if event["subject"] == subject})
```

Explanation: the helper counts distinct identifiers. Purpose: flag enumeration.

Expected output: an integer.

Security considerations: do not store object contents in events.

### Discussion Questions with Guidance

Question one asks why authentication does not stop IDOR. Guidance: authentication establishes identity; it says nothing about which records that identity may read.

Question two asks why 404 is preferred for cross-tenant objects. Guidance: a 403 confirms existence, which helps enumeration.

Question three asks why unique identifiers do not fix the problem. Guidance: identifiers leak through logs, shares, and other endpoints.

### What This Lab Does Not Cover

The lab does not cover SQL injection, path traversal, or mass assignment. It does not use a real HTTP server or a real database. Those topics belong in `07-Web-Security/` and [[21-Mass-Assignment]].

### Self-Assessment

Explain aloud why the vulnerable handler leaks data, which two gates the fix adds, and why hiding a UI link would not help. Revisit [[18-IDOR-and-BOLA]] if needed.

## References

- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
