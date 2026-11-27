---
title: Subject, Object, Action, and Permission
module: Identity and Access Management
category: Authorization
difficulty: Beginner
tags:
  - authorization
  - access-control-model
  - fundamentals
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Subject, Object, Action, and Permission

> [!info]+ Key idea
>
> Every authorization decision can be reduced to four questions: who is asking, what are they asking about, what do they want to do, and are they allowed. These are the subject, the object, the action, and the permission.

## Introduction

Security engineers need a shared vocabulary for access decisions. Without it, a policy that says "users can read files" is ambiguous. Which users? Which files? What does read mean? Does the rule also allow write? The four-part model of subject, object, action, and permission removes that ambiguity.

This model is the foundation of the access control matrix, a concept described in the U.S. Department of Defense Trusted Computer System Evaluation Criteria and taught in every access control course. Modern systems add attributes and context, but they still reduce to these four parts. Understanding them precisely makes every later model easier: discretionary access control, mandatory access control, role-based access control, attribute-based access control, relationship-based access control, and capabilities. See notes [[10-Discretionary-Access-Control]] through [[16-Access-Control-Model-Comparison]].

> [!note]+ One decision, four inputs
>
> An authorization engine takes the subject, the object, and the action as inputs. It produces a decision based on the permission rules. The "permission" is the rule, not the outcome.

## The subject

A subject is the active entity that requests access. In many systems the subject is a user account. In distributed systems the subject may be a service, a device, or a process acting on behalf of a user.

Subject types include:

- A human user, identified by a user identifier such as `alice@example.test`.
- A service account, used by an application to call another application.
- A device, identified by a certificate or hardware key.
- A process or workload, such as a container with a workload identity.
- An anonymous subject, before authentication completes.

A subject has several identities at once. A person may have a login name, an employee number, an email address, and a directory distinguished name. Authorization engines usually pick one as the canonical subject identifier and treat the others as attributes. Choosing consistently matters. If one service uses email and another uses employee number, a revocation in one place may not reach the other.

Subjects also carry attributes. Attributes are facts about the subject, such as department, role, clearance level, tenant, and employment status. Attributes come from authoritative sources: a directory, an identity provider, a human resources system, or a policy database. Attribute quality determines policy quality. See [[04-Security-Context-and-Access-Policy]].

> [!warning]+ Impersonation and delegation
>
> A privileged subject may act on behalf of another subject. The system must track both the original subject and the effective subject. Confusing the two creates the confused deputy problem, covered in [[23-Confused-Deputy]].

### Subject identity versus session

A subject identity persists across sessions. A session is a temporary context created after authentication. A session references a subject. Authorization should usually read the subject's current attributes, not a frozen copy from login time. Stale attributes cause stale decisions. For example, if an administrator removes a user from a group, the next request should reflect that change. Short token lifetimes or policy caches with short time-to-live values reduce the window of stale decisions.

## The object

An object is the passive entity that contains or receives information. In access control language, the object is the resource being protected.

Object types include:

- A file or directory.
- A database row, table, or column.
- An API endpoint or a remote procedure call.
- A message queue topic.
- A secret in a vault.
- A function or a method that performs a privileged operation.

Granularity matters. A coarse object such as "all documents" makes fine decisions impossible. A very fine object such as "cell B7 in spreadsheet 12" creates unmanageable policy volume. Good design chooses a granularity that matches the business rule. Most web applications choose the individual record as the object.

Objects need stable identifiers. A numeric primary key is common. A universally unique identifier is safer when records are merged across systems. A human-readable slug is convenient but can change. The identifier used in a URL must not be the only basis for authorization. Attackers can change identifiers. This is the basis of insecure direct object references, covered in [[18-IDOR-and-BOLA]].

Objects also have attributes. A document may have an owner, a tenant, a classification label, and a creation time. These attributes feed attribute-based policies. In a multi-tenant application, the tenant attribute is critical. See [[22-Tenant-Isolation-Failures]].

## The action

An action is the operation that the subject wants to perform on the object. Actions are also called operations, verbs, or methods.

Common actions map to create, read, update, and delete, often shortened to CRUD. Web APIs map them to HTTP methods: POST to create, GET to read, PUT or PATCH to update, and DELETE to remove. The mapping is convenient but not exact. A GET request can trigger an expensive export. A POST request can be a search that changes nothing. Authorization should key on the business action, not only the HTTP verb.

Actions can be fine-grained. A document service may define `read`, `comment`, `share`, `download`, `archive`, and `delete` as separate actions. Separating them supports least privilege. A user who can comment need not be able to delete.

Actions can also be administrative. Examples include `grant_role`, `reset_password`, and `impersonate`. These deserve extra checks because they change the authorization state itself. Elevation attacks exploit weak controls on these actions. See [[20-Horizontal-and-Vertical-Escalation]].

> [!important]+ Function-level authorization
>
> Every action endpoint needs its own check. A user who may read a record is not automatically allowed to call the export or admin variant of the same resource. See [[19-Broken-Function-Level-Authorization]].

## The permission

A permission is an authorization rule that links a subject, an object, and an action to an allowed or denied outcome. Some authors call a permission a right, an entitlement, or a privilege. The terms overlap, but this vault uses them carefully.

- A permission is the rule: "members of readers may read documents".
- A privilege is an elevated permission, often one that changes system state.
- An entitlement is a permission assigned to a subject in a specific system. See [[03-Privilege-and-Entitlement]].

Permissions can be positive or negative. A positive permission grants access. A negative permission denies access. Systems that combine both need a conflict resolution rule. Common rules are deny overrides allow, allow overrides deny, and most specific rule wins. Deny overrides is safer. XACML, the OASIS policy language, defines combining algorithms for this purpose. See [[08-Policy-Engines]].

Permissions can be represented as a matrix. The access control matrix has a row for each subject and a column for each object. Each cell lists the actions that the subject may perform on the object.

| Subject | Document A | Document B | Printer |
|---|---|---|---|
| alice | read, write | read | print |
| bob | none | read, write | none |
| backup-service | read | read | none |

The matrix is conceptually clean but hard to maintain at scale. A system with 100,000 users and 1,000,000 objects would have a huge sparse matrix. Real systems store the matrix in one of two compressed forms.

1. Access control lists store a list per object. Each entry names a subject and its allowed actions. This is object-centric. See [[07-Access-Control-Lists-and-Security-Descriptors]].
2. Capability lists store a list per subject. Each entry names an object and the allowed actions. This is subject-centric. See [[15-Capability-Based-Security]].

Role-based systems add an indirection. Permissions attach to roles, and users are assigned to roles. Attribute-based systems compute permissions from attribute rules at decision time.

## The access decision flow

The diagram shows how the four parts come together. It is the canonical decision flow expanded in [[05-Access-Decision-Flow]].

```mermaid
flowchart TD
  A["Subject makes request"] --> B["Identify subject from session or token"]
  B --> C["Identify object from request path or body"]
  C --> D["Identify requested action from method and route"]
  D --> E["Load subject and object attributes"]
  E --> F["Evaluate permission rules"]
  F --> G{"Any rule allows and no rule denies"}
  G -- Yes --> H["Allow request"]
  G -- No --> I["Deny request"]
```

Each step can fail. If the subject cannot be identified, the request is anonymous and should be denied for protected resources. If the object does not exist, the system may return 404. If the action is unknown, the router should return 405 or 404, not allow by default.

## Worked examples

### Filesystem example

A Unix-like filesystem is a familiar access control model. The subject is the effective user and group. The object is a file. The actions are read, write, and execute. The permission bits on the file define the rule.

```bash
# View permission bits on a synthetic file
ls -l /srv/lab-reports/weekly.txt

# Example output format (illustrative, not captured):
# -rw-r----- 1 alice analysts 2048 Nov 27 12:00 /srv/lab-reports/weekly.txt
```

Explanation: the owner `alice` may read and write. Members of group `analysts` may read. Others have no access. The command `ls -l` lists the file with its mode, owner, group, size, and timestamp. The shown output is illustrative. It describes a possible result, not a captured one.

The same idea appears on Windows through security descriptors and access control lists. See [[07-Access-Control-Lists-and-Security-Descriptors]].

### Database example

A multi-tenant application stores documents in a table. Each row has a tenant identifier and an owner identifier. A request from a user in tenant `north` must never read a row from tenant `south`.

```sql
-- Synthetic schema and query for a tenant-scoped read
CREATE TABLE document (
  id          BIGINT PRIMARY KEY,
  tenant_id   TEXT NOT NULL,
  owner_id    BIGINT NOT NULL,
  title       TEXT NOT NULL
);

-- The application injects the tenant from the security context.
SELECT id, title
FROM document
WHERE id = %(document_id)s
  AND tenant_id = %(subject_tenant_id)s;
```

Purpose: show how the object filter enforces the tenant boundary at the data layer.

Prerequisites: a PostgreSQL-compatible database with a synthetic table. Dependencies: none beyond the database driver already used by the application. Installation: create the table in an isolated lab database.

Explanation: the `WHERE` clause includes both the object identifier and the tenant identifier. If an attacker changes `document_id` to a record in another tenant, the query returns no row. The application can then return 404. This is stronger than checking the tenant after the query, because the check happens in the same statement that reads the data.

Expected output format: zero or one row. Common errors: omitting the tenant condition, or taking the tenant value from a client-supplied parameter instead of the server-side security context. Security considerations: parameterized queries also prevent SQL injection. Limitations: this pattern protects reads through this query only. Other queries need the same discipline. Testing: create two tenants with one document each and assert that a user from tenant north cannot fetch the south document. See [[27-Tenant-Aware-Authorization]].

### API example

A REST API exposes documents. The route includes a document identifier. The handler must verify that the authenticated subject may read that specific object.

```python
# Synthetic Flask-style handler, no real secrets
from flask import g, abort

def get_document(document_id: int) -> dict:
    """Return a document only when the subject owns it or shares its tenant."""
    row = db.query(
        "SELECT id, tenant_id, owner_id, title FROM document WHERE id = ?",
        (document_id,),
    ).fetchone()
    if row is None or row["tenant_id"] != g.subject.tenant_id:
        abort(404)
    if row["owner_id"] != g.subject.user_id and not g.subject.is_reader:
        abort(403)
    return {"id": row["id"], "title": row["title"]}
```

Explanation: `g.subject` stands for the security context built by earlier middleware. The tenant check returns 404 to avoid confirming that the object exists in another tenant. The ownership check returns 403 when the object is in the same tenant but the user lacks the role. Common errors: returning the object before checking, or using a role check alone without an ownership check. Testing: use unit tests with synthetic subjects and rows.

## Threats and misuse

Several recurring attacks target the four-part model.

1. Identifier tampering. The attacker changes the object identifier in a request. Defense: object-level checks and tenant filters.
2. Action confusion. The attacker calls an administrative action through a different route. Defense: function-level authorization on every handler.
3. Subject spoofing. The attacker claims another subject. Defense: strong authentication and signed sessions.
4. Attribute poisoning. The attacker supplies an attribute such as `role=admin` in a request body. Defense: derive attributes from trusted server-side sources only. Mass assignment is covered in [[21-Mass-Assignment]].
5. Permission drift. Old grants accumulate over time. Defense: access reviews and recertification.

## Engineering guidance

Build a small, reusable authorization helper and call it from every handler. Do not repeat ad hoc checks in each view. A centralized helper has three benefits: consistent decisions, one place to add logging, and one place to add tests.

In Django REST Framework, permission classes implement function-level checks. Object-level permissions require overriding `has_object_permission`. A serializer can control which fields a client may set, which prevents mass assignment.

```python
# Synthetic DRF permission and serializer, no real credentials
from rest_framework.permissions import BasePermission
from rest_framework import serializers


class IsOwnerOrReadOnly(BasePermission):
    message = "You may not modify this object."

    def has_object_permission(self, request, view, obj):
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return True
        return obj.owner_id == request.user.pk


class DocumentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Document
        fields = ["id", "title", "body"]
        read_only_fields = ["id"]
```

Explanation: `has_object_permission` runs after the object is fetched. It allows safe methods and restricts writes to the owner. The serializer excludes `owner_id` and `tenant_id` from writable fields, so a client cannot set them directly. Purpose: demonstrate function-level and object-level checks together. Prerequisites: DRF installed and a synthetic `Document` model. Expected output: allowed writes return 200 or 204; denied writes return 403. Security considerations: always pair object permissions with a queryset filter, because `has_object_permission` runs after retrieval. Limitations: this example uses a simple owner check and does not cover group sharing. Testing: assert that a non-owner receives 403 on PUT and that a crafted body with `owner_id` is ignored.

## Summary

The subject is the entity asking. The object is the resource. The action is the operation. The permission is the rule that connects them. Every system compresses the access control matrix in some way: by object with access control lists, by subject with capabilities, by role, or by attribute rule. Keep subject identifiers consistent, derive attributes from trusted sources, choose sensible object granularity, key on business actions, and default to deny. Then enforce the decision on the server and test each part.

## Historical Background

The access control matrix comes from formal security research in the 1970s. Researchers wanted a precise way to describe protection in operating systems. They named the active entities subjects and the passive entities objects. Each cell of the matrix listed the actions a subject could perform on an object.

The matrix was never meant to be stored literally. It was a thinking tool. Engineers soon compressed it along one axis. Storing each column produced the access control list. Storing each row produced the capability list. Adding a layer of named roles produced role-based access control. Computing cells from attributes produced attribute-based access control.

The vocabulary survived because it stays useful. Every modern policy decision can be described with the same four parts, even when the engine uses a graph or a policy language.

## Access Control Matrix in Practice

A matrix view is useful during design. It forces the team to list objects and actions explicitly.

| Subject | Invoice A | Invoice B | User directory | Audit log |
|---|---|---|---|---|
| alice | read | none | none | none |
| approver role | read, approve | read, approve | none | read |
| auditor role | read | read | none | read |
| admin role | read, write | read, write | read, write | read |

Reading the rows answers "what can this subject do?". Reading the columns answers "who can touch this object?". A review that only reads rows will miss a broadly shared column. A review that only reads columns will miss a subject that accumulated many grants.

> [!note+] Sparse matrices
>
> Real matrices are sparse. Most subjects cannot touch most objects. That is why systems store lists or compute decisions instead of building a full table.

## Common Mistakes and Misconceptions

Mistake one: treating the HTTP verb as the action. A GET request can export all records. A POST request can perform a search. Define actions from business meaning.

Mistake two: using the URL path as the object. The object is the record, not the path. A path may map to a collection, a filtered view, or an alias.

Mistake three: confusing the subject with the session. The subject is the identity. The session is a temporary context. A subject may have several sessions.

Mistake four: letting the client name the role. Roles are attributes of the subject from a trusted store. A role field in a request body is an attack input. See [[21-Mass-Assignment]].

Mistake five: assuming that an object identifier is an object. The identifier points to the object. It carries no authority by itself.

Mistake six: using one canonical identifier for humans and another for services. Revocation becomes unreliable. Choose a canonical subject identifier per domain and map other identifiers to it.

## Review Questions

1. Name a subject that is not a human user.
2. What is the difference between an object and an object identifier?
3. Why is an HTTP verb not always the business action?
4. What does a permission rule contain?
5. How does an access control list compress the matrix?
6. How does a capability list compress the matrix?
7. Why should roles come from a trusted store?

## Additional Practical Example: Decision Table in Python

Purpose: implement a small decision table keyed by subject, action, and object type.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: standard library only.

```python
# Synthetic decision table, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class Request:
    subject_role: str
    action: str
    object_type: str
    object_tenant: str
    subject_tenant: str


TABLE = {
    ("reader", "read", "document"): "permit",
    ("reader", "delete", "document"): "deny",
    ("admin", "delete", "document"): "permit",
    ("auditor", "read", "auditlog"): "permit",
}


def decide(req):
    if req.object_tenant != req.subject_tenant:
        return "deny"
    return TABLE.get((req.subject_role, req.action, req.object_type), "deny")
```

Explanation: the table is an allow list. The tenant check applies to every row. An unknown combination denies.

Expected output format: `permit` or `deny`.

Common errors: returning permit for a missing table entry; applying the tenant check to only some rows.

Security considerations: keep the table under version control and review changes.

Limitations: the table has no object-level ownership rule. Add a separate check for owner-specific actions.

Testing: assert each table row, a cross-tenant denial, and an unknown combination denial.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Access Control Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Access_Control_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [Django REST Framework serializers](https://www.django-rest-framework.org/api-guide/serializers/) — DRF. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
