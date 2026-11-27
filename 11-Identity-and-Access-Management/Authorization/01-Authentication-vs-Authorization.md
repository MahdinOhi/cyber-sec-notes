---
title: Authentication vs Authorization
module: Identity and Access Management
category: Authorization
difficulty: Beginner
tags:
  - authorization
  - authentication
  - fundamentals
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authentication vs Authorization

> [!info]+ Key idea
>
> Authentication proves who a user is. Authorization decides what that user may do. A system can authenticate a user correctly and still authorize the wrong action, so the two decisions must be designed and tested separately.

## Introduction

Access control is the set of rules and mechanisms that decide who may use a resource. People often use one word, "login", to describe two very different jobs. The first job is to establish identity. The second job is to decide permission. Security engineers separate these jobs because they fail in different ways and need different defenses.

Authentication is the process of establishing that an entity is who it claims to be. The word comes from the Greek roots for "real" and "made". In practice, authentication answers the question "who are you?". A user supplies evidence, such as a password, a passkey, or a certificate. The system checks that evidence. If the evidence is valid, the system creates a session or a token that represents the authenticated identity.

Authorization is the process of deciding whether an authenticated entity may perform a specific action on a specific resource. Authorization answers the question "what may you do?". It runs after authentication in most systems, but it is not the same decision. Authorization looks at the identity, the requested action, the target resource, and often extra context such as time, location, or device state.

> [!note]+ Order is not always fixed
>
> Some systems evaluate authorization before they know the full identity. Public endpoints, for example, allow anonymous reads. The important point is that the two questions stay distinct in the design.

The distinction matters because a mistake in one layer does not fix a mistake in the other. Strong passwords do not stop a user from reading another user's data if the authorization check is missing. A perfect authorization engine does not help if anyone can claim any identity. Both layers must be correct.

## Why the two decisions are separated

Early computer systems often mixed identity and permission. A program checked a password and then granted full access to everything the program could reach. This worked for small systems with one user. It failed as soon as systems had many users with different rights.

Modern systems separate the decisions for four reasons.

1. Different evidence. Authentication uses credentials such as passwords, one-time codes, and cryptographic keys. Authorization uses policies, roles, attributes, and relationships. These are different data with different lifecycles.
2. Different failure modes. Authentication fails when credentials are weak, stolen, or replayed. Authorization fails when a check is missing, too broad, or applied to the wrong object. The defenses do not overlap much.
3. Different owners. Identity teams manage authentication. Application and data teams manage authorization. Separation lets each team change its part without rewriting the other.
4. Different scope. Authentication usually happens once per session. Authorization happens on every request that touches a protected resource.

This separation appears in standards and frameworks. NIST SP 800-63-4 describes digital identity and authentication. NIST SP 800-53 family AC describes access control policy and mechanisms. The two publications address different parts of the same access decision.

## Authentication in detail

Authentication begins when a subject claims an identity. A subject is the active entity that requests access. The subject may be a person, a service, a device, or a process. The subject presents evidence called an authenticator or credential.

Common authenticator types include:

- Something known, such as a password or passphrase.
- Something held, such as a security key or a smart card.
- Something inherent, such as a fingerprint or face.

When more than one type is required, the system uses multi-factor authentication (MFA). MFA is covered in `MFA/` notes in this vault.

The verifier compares the presented evidence with stored reference data. For passwords, the system stores a salted hash, never the plaintext. For public-key authentication, the system stores a public key and verifies a signature. For passkeys, the system verifies an assertion from an authenticator after checking origin and challenge. The style guide for this vault forbids implementing cryptographic primitives from scratch in production examples. Use maintained libraries.

If the evidence passes, the system establishes an authenticated session. A web application often stores a session identifier in a cookie. An API often issues an access token. The session or token becomes the input to later authorization decisions.

> [!warning]+ A session is a claim, not a permission
>
> A valid session proves that authentication happened at some time. It does not prove that every later action is allowed. Authorization must still run on each protected request.

## Authorization in detail

Authorization takes a request and decides allow or deny. The decision uses four core elements.

1. Subject. The entity that wants access. This may be a user identifier, a service account, or a session attribute.
2. Object. The resource being accessed. This may be a row in a database, a file, an API endpoint, or a function.
3. Action. The operation being attempted. Common actions are read, write, delete, and execute.
4. Policy. The rule that maps subjects and actions on objects to a decision.

Some systems add a fifth element: context. Context includes time of day, network location, device posture, and current risk score. Context is central to attribute-based access control and to Zero Trust designs. See [[04-Security-Context-and-Access-Policy]] and [[13-Attribute-Based-Access-Control]] for deeper treatment.

A policy may be explicit or implicit. An explicit policy lists allowed combinations, often called an allow list. An implicit policy allows everything except listed denials, often called a deny list. Secure systems prefer explicit allow lists and deny by default. See [[29-Deny-by-Default]].

Authorization can be enforced at several places in a system:

- In the user interface, to hide controls the user cannot use.
- In the routing or middleware layer, to block requests early.
- In the service layer, to apply business rules.
- In the data layer, to restrict which rows or columns are visible.

Only the server-side layers are security controls. The user interface is a usability feature. This point is important enough to state plainly: hiding a button or a menu item does not stop a determined user from calling the underlying endpoint. An attacker can send the request directly with a proxy or a script. Every authorization decision must be enforced on the server, close to the resource it protects. See [[25-Permission-Middleware]] and [[26-Resource-Ownership-Checks]].

## The access decision flow

The diagram below shows where authentication and authorization sit in a typical request. The flow is a simplified version of the decision described in [[05-Access-Decision-Flow]].

```mermaid
flowchart TD
  A["Client sends request with credential"] --> B["Authentication layer verifies credential"]
  B --> C{"Credential valid"}
  C -- No --> D["Return 401 Unauthorized"]
  C -- Yes --> E["Build security context from identity and attributes"]
  E --> F["Authorization layer evaluates policy"]
  F --> G{"Decision"}
  G -- Deny --> H["Return 403 Forbidden"]
  G -- Allow --> I["Controller or handler runs"]
  I --> J["Data layer applies object-level filters"]
  J --> K["Return response"]
```

In this flow, authentication first establishes a security context. The context is a structured collection of facts about the subject and the request. Authorization then evaluates a policy against that context. A denial at authentication returns status 401. A denial at authorization returns status 403. The distinction helps clients and logs, even though some APIs deliberately blur the two to avoid leaking information.

Notice that the data layer applies its own filter. This is defense in depth. An object-level check close to the database catches mistakes in higher layers. It is the defense against insecure direct object references, covered in [[18-IDOR-and-BOLA]].

## A worked request

Consider a document service. A user named `alice` signs in with a passkey. The server creates a session and stores the user identifier. Alice then sends this request:

```http
GET /api/documents/1042 HTTP/1.1
Host: docs.example.test
Cookie: session=synthetic-session-value
```

The server performs these steps.

1. It reads the session cookie and looks up the session. If the session is missing or expired, it returns 401.
2. It loads Alice's user record and her attributes. These may include her tenant identifier and her role.
3. It builds a security context with the subject, action `read`, object `document 1042`, and context such as the current time.
4. It asks the policy whether Alice may read document 1042.
5. If the policy allows, it queries the document with a tenant filter attached.
6. If the query returns no row, it returns 404 so the response does not reveal that the object exists.

This example shows that authorization is not one boolean check. It is a chain of checks that ends at the data store.

## Common confusions

Several confusions appear again and again in reviews.

Confusion one: "The user is logged in, so the request is authorized." Login proves identity only. A logged-in user can still request another user's record.

Confusion two: "The token is signed, so the permission is valid." A signed token may contain stale roles. If a user's role is revoked, a long-lived token can keep the old role. Authorization should read current state when the decision is sensitive. Token validation is covered in `OAuth2/` and `OpenID-Connect/` notes in this vault.

Confusion three: "The endpoint is not linked from the menu." Attackers do not use menus. They enumerate endpoints and call them directly.

Confusion four: "Authorization is a UI concern." UI controls improve experience. They do not enforce security.

Confusion five: "Authentication and authorization happen in the same library, so they are the same thing." A library may provide both, but the decisions remain separate.

> [!important]+ The enforcement rule
>
> Enforce authorization on the server for every request that reaches a protected resource. Treat the browser as an untrusted client that can send any request at any time.

## Security implications

Broken authorization is consistently among the most serious web risks. OWASP Top 10 lists Broken Access Control as category A01 in the 2021 edition. The OWASP API Security Top 10 lists Broken Object Level Authorization and Broken Function Level Authorization as separate risks. These categories exist because authorization mistakes are common and often lead to data disclosure or privilege escalation.

The typical impacts include:

- Reading another user's private data, called horizontal escalation.
- Performing an administrator action as a normal user, called vertical escalation.
- Changing fields that should be read-only, such as `role` or `tenant_id`, through mass assignment.
- Crossing tenant boundaries in a multi-tenant system.

Each impact has a dedicated note in this category: [[20-Horizontal-and-Vertical-Escalation]], [[21-Mass-Assignment]], and [[22-Tenant-Isolation-Failures]].

Threat modeling helps here. An analyst draws the trust boundary around the server and treats every request as hostile. The analyst then asks where the subject identity is established and where each permission check happens. STRIDE is a useful memory aid: Spoofing affects authentication; Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege often affect authorization.

## Authorization in modern architectures

Distributed systems make authorization harder. A request may pass through an API gateway, a service mesh, several microservices, and a data store. Each hop may re-authenticate the caller or pass a token.

A common pattern separates decision from enforcement. The policy decision point (PDP) evaluates policy and returns allow or deny. The policy enforcement point (PEP) sits in front of a resource and asks the PDP. Supporting components supply data and rules. See [[06-Policy-Architecture-PDP-PEP]] and [[08-Policy-Engines]].

This pattern has a clear benefit. Policy changes happen in one place, and every service enforces the same decision. It also has a cost. Each request may involve a network call to the PDP, so engineers add caching and careful timeouts. A cached decision must include the inputs it used. If roles change, caches must be invalidated or kept short-lived.

Zero Trust architecture extends this idea. No request is trusted because of its network location. Every request is authenticated, authorized, and encrypted. Continuous and context-aware access re-evaluates decisions during long sessions.

## Practical example: Django

Django provides an authentication system and a permission framework. The framework stores permissions on models and can assign them to users and groups. The key point for this note is that `request.user.is_authenticated` answers the authentication question only. It does not answer the authorization question.

Purpose: show the difference between an authentication check and an authorization check in a Django view.

Prerequisites: a Django 5.x project with the built-in auth app installed and a migrated database.

Dependencies: Django from the Python Package Index. Install with `pip install "Django>=5.0,<6.0"`.

```python
# views.py - synthetic example, no real credentials
from django.contrib.auth.decorators import login_required
from django.core.exceptions import PermissionDenied
from django.shortcuts import get_object_or_404
from .models import Document


@login_required
def document_detail(request, document_id):
    """Only the owner or a member of the reader group may read a document."""
    document = get_object_or_404(Document, pk=document_id)

    is_owner = document.owner_id == request.user.pk
    is_reader = request.user.groups.filter(name="readers").exists()

    # login_required above handled authentication.
    # The checks below are authorization.
    if not (is_owner or is_reader):
        raise PermissionDenied("You may not read this document")

    return render_document(request, document)
```

Explanation of the code:

- `@login_required` redirects anonymous users. It enforces authentication.
- `get_object_or_404` fetches the target object. The object is the authorization object.
- `is_owner` compares the owner identifier with the current user identifier. This is an object-level check.
- `is_reader` checks group membership. This is a role-based check.
- `PermissionDenied` produces HTTP 403. The response does not reveal the document contents.
- The synthetic helper `render_document` stands in for the real rendering code. It is not a framework function.

Common errors: developers often forget the owner check and rely only on group membership. That mistake allows any reader to read every document. Another common error is checking `is_authenticated` and stopping there.

Expected output format: an allowed request returns the document page with status 200. A denied request returns status 403. An anonymous request redirects to the login page.

Security considerations: the check uses current database state, so role removal takes effect immediately. The object fetch is scoped by primary key only. In a multi-tenant system, add a tenant filter to the query itself, as shown in [[27-Tenant-Aware-Authorization]].

Limitations: this example uses a simple group check. Larger systems should centralize policy in a reusable helper or a policy engine.

Testing: write unit tests for three cases. Test that the owner can read. Test that a reader in the same tenant can read. Test that an unrelated authenticated user receives 403. See [[30-Authorization-Testing]].

## Summary

Authentication answers "who are you?". Authorization answers "what may you do?". Authentication produces a security context. Authorization consumes that context and evaluates a policy against a subject, an object, an action, and optional context. The two decisions use different data, fail in different ways, and belong to different owners. UI hiding is not enforcement. Server-side checks must run on every protected request, close to the resource. Get both layers right, then test them independently.

## Historical Background

The separation of authentication and authorization was not always explicit. Early multi-user systems often treated a successful login as a general grant. If a terminal session belonged to a user, programs running in that session could reach everything the user could reach. There was no separate permission decision. This worked when machines had few users and little valuable data.

Three trends forced a change. First, networks connected systems that did not share a single administrator. Second, applications began to hold data for many customers at once. Third, regulation and audit requirements asked organizations to prove who could do what. A single login event could not answer those questions.

The access control matrix gave engineers a formal vocabulary. NIST publications later separated digital identity guidance from access control guidance. NIST SP 800-63 covers proofing and authentication. NIST SP 800-53 family AC covers access control policy and mechanisms. The split in publications mirrors the split in system design.

Web frameworks followed. Early frameworks provided only session handling. Developers wrote ad hoc checks in each handler. Modern frameworks provide permission classes, policy engines, and middleware. These tools help, but they do not remove the need to decide where each question is answered.

> [!note]+ A useful mental model
>
> Authentication creates an identity claim. Authorization spends that claim. If the claim is weak, spending it is unsafe. If spending is uncontrolled, the strength of the claim does not help.

## Common Mistakes and Misconceptions

Misconception one: faster authentication improves authorization. It does not. A faster login simply produces a context sooner. The quality of the decision still depends on policy and object checks.

Misconception two: single sign-on removes authorization work. Single sign-on moves authentication to an identity provider. Each application still decides what its authenticated users may do. See `SSO/` notes in this vault.

Misconception three: a signed token contains current permissions. A token is a snapshot at issuance time. Roles may have changed since. Sensitive actions need a current-state lookup. See [[03-Privilege-and-Entitlement]].

Misconception four: the API gateway handles authorization. A gateway can enforce coarse rules such as a required scope. It cannot usually decide whether a user owns a specific record. That decision belongs close to the data.

Misconception five: an authorization denial should reveal why. Detailed denial messages help attackers enumerate. Many systems return the same generic response for missing and unauthorized objects. Log the reason internally instead.

Misconception six: authorization is a one-time setup task. Roles, tenants, and policies change constantly. Authorization needs continuous testing and review. See [[30-Authorization-Testing]].

## Review Questions

1. What does a valid session prove, and what does it not prove?
2. Name two failure modes that are unique to authentication and two that are unique to authorization.
3. Why should authorization read current state for sensitive actions?
4. What is wrong with hiding an endpoint from the menu?
5. How would you explain a 401 versus a 403 response to a client developer?
6. Where should object-level checks run in a Django view?
7. Why do standards publish authentication and access control guidance separately?

## Additional Practical Example: Two-Step Decision in Express

Purpose: show the two decisions in one small Express handler with explicit status codes.

Prerequisites: Node.js with Express and a synthetic session store.

Dependencies and installation: `npm install express`.

```javascript
// Synthetic two-step decision, no real secrets
app.get("/api/orders/:id", async function getOrder(req, res) {
  // Authentication: establish who the caller is.
  const session = await sessions.find(req.cookies.sessionId);
  if (!session || session.expiresAt < Date.now()) {
    return res.status(401).json({ error: "authentication required" });
  }

  // Authorization: decide if this subject may read this object.
  const order = await orders.findOne({
    id: req.params.id,
    tenantId: session.tenantId,
  });
  if (!order) {
    return res.status(404).json({ error: "not found" });
  }
  if (order.customerId !== session.subjectId && !session.roles.includes("support")) {
    return res.status(403).json({ error: "forbidden" });
  }
  return res.json({ id: order.id, total: order.total });
});
```

Explanation: the first branch answers "who are you?". The remaining branches answer "what may you do?". The query includes the tenant, so cross-tenant objects never load.

Expected output: 401, 404, 403, or 200 with a small JSON object.

Common errors: skipping the session check; returning the order before the ownership check; taking the tenant from the query string.

Security considerations: log denials with the reason. Do not log the session identifier.

Limitations: this example has no step-up authentication for high-value orders. Add it for sensitive actions.

Testing: use synthetic sessions for alice, a support agent, and a cross-tenant user. Assert each status code.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
