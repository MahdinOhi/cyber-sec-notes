---
title: Scope Enforcement
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - scope
  - enforcement
  - least-privilege
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - RFC 8707
---

# Scope Enforcement

> [!info]+ Key idea
>
> Scope is only useful when the resource server checks it on every request. A token with `photos.read` must not be accepted at an endpoint that deletes photos. Enforcement belongs at the API, close to the operation.

> [!important]+ Scope does not replace object authorization
>
> A scope says what a token may do in general. It does not say which records the caller may touch. Always combine scope checks with ownership or tenant checks.

## Introduction

OAuth 2.0 scope is a named permission. The client requests scopes, the user approves them, and the authorization server records them in a token. Enforcement is the act of comparing those recorded permissions with the operation the client is attempting.

RFC 6749 does not define scope names or enforcement rules. That is intentional because every API has its own model. The consequence is that enforcement is entirely the resource server's responsibility. A token that carries a scope does not automatically restrict anything.

This note explains how to design scopes, where to enforce them, how to test enforcement, and which mistakes recur. [[04-Authorization-Code-and-Scope]] introduces scope in the code flow. [[41-Scope-Checking]] gives a focused implementation example.

## Designing a scope vocabulary

A scope vocabulary should match real operations. Start by listing the API endpoints and the actions they perform. Group actions that share the same risk into one scope. Separate actions whose impact differs greatly.

For a photo API, reading a list of names is lower risk than deleting a photo. A single `photos` scope would give both permissions to every client. Two scopes, `photos.read` and `photos.delete`, let a client hold only what it needs.

Scope names should be stable. A client stores them in configuration. Renaming a scope later requires client changes. Use lowercase names with dots or colons as separators. Document each name with the endpoints it permits.

Avoid scopes that encode user attributes. A scope named `user.admin` confuses client permission with user role. The API should determine user privilege from its own policy, not from a scope requested by a client.

## Requesting and granting scope

The client sends a space-separated list in the `scope` parameter. The authorization server checks each value against known scopes and against the client's registration. Unknown values produce `invalid_scope`.

The authorization server may grant fewer scopes than requested. The token response includes the granted list. A client must use that list rather than assuming full approval.

Scope can be reduced further during a refresh request. RFC 6749 permits a smaller scope list. It forbids adding scopes that were not originally granted. This gives a client a way to drop permissions it no longer needs.

## Enforcement points

Enforcement should happen as early as possible in the request path but after token validation. A typical order is:

1. Validate the token signature or introspect it.
2. Check issuer, audience, and expiry.
3. Read the granted scope list from the validated token.
4. Compare it with the scope required by the endpoint.
5. Apply object-level authorization.
6. Execute the operation.

Placing the scope check in middleware is convenient, but the mapping from endpoint to scope must be explicit. A global default that allows all scopes unless stated otherwise is dangerous. Deny by default, then list the required scope for each protected endpoint.

## Practical example: a scope checker

The example below shows a small Python decorator for a web handler. It uses only the standard library.

```python
from functools import wraps

def require_scope(required):
    def decorator(handler):
        @wraps(handler)
        def wrapper(request, *args, **kwargs):
            granted = set(request.claims.get("scope", "").split())
            needed = set(required.split())
            if not needed.issubset(granted):
                return {"status": 403, "body": "insufficient_scope"}
            return handler(request, *args, **kwargs)
        return wrapper
    return decorator

@require_scope("photos.read")
def list_photos(request):
    return {"status": 200, "body": ["synthetic-photo-1"]}
```

Purpose: enforce a required scope before an API handler runs.

Prerequisites: Python 3 and a request object whose `claims` field was populated only after token validation.

Dependencies: none beyond the Python standard library.

Explanation: `require_scope` builds a decorator. The wrapper splits the granted scope string into a set and checks that the required set is a subset. If not, it returns 403. The `list_photos` handler requires read permission.

Expected output format: a response dictionary with status and body.

Error handling: a missing scope value produces an empty set and therefore a denial. That is the safe default.

Security considerations: the decorator must not run before validation. If `request.claims` is populated from an unverified token, the check is meaningless.

Limitations: this example does not implement object-level checks. It was not executed while writing this note, so no output is claimed.

## Scope and audience together

A scope check alone is incomplete. Consider two APIs that both define `photos.read`. A token minted for the billing API might carry a scope string that happens to match. Without an audience check, the photo API would accept it.

RFC 8707 gives clients a way to bind a token to one resource. The authorization server sets the audience. The resource server checks that its identifier is in the audience before it reads scope. Both checks are mandatory. [[23-Token-Audience-and-Issuer]] explains the attack in more detail.

## Downscoping

Downscoping means reducing the permissions of a token for a particular use. A client that holds `photos.read` and `photos.write` may want to give a narrow token to a third-party component. RFC 8693 token exchange can create a token with fewer scopes.

Not every authorization server supports downscoping. A simpler approach is to request a smaller scope set when obtaining a token in the first place. Incremental authorization also helps: ask for read access at login and write access only when the user edits.

## Scope creep

Scope creep happens when a client accumulates permissions over time. Each new feature adds a scope. Nobody removes the old ones. The client eventually holds broad access.

A review process should compare granted scopes with actual usage. If a client has never used `photos.delete` in a month, remove it. The authorization server can enforce a smaller scope set in the registration record. This stops the client from requesting the removed scope even if its code still does.

## Testing enforcement

A scope enforcement test suite should include the following cases.

- A request with no token is rejected.
- A request with a valid token and the required scope succeeds.
- A request with a valid token and a different scope is rejected.
- A request with a token for another audience is rejected.
- A request with a valid scope but another user's object is rejected.
- A request with an expired token is rejected.

Run these tests in an isolated lab with synthetic identities. Never test against a real API without written permission. The tests verify the gates described in [[10-Resource-Server-Validation]].

## Common mistakes

A frequent mistake is checking scope in the client rather than the resource server. A client can be bypassed. The API must enforce.

Another mistake is treating the `scope` parameter in a request as the granted scope. The client can request anything. Only the validated token is authoritative.

A third mistake is defining one broad scope for an entire API. This makes least privilege impossible. A fourth is forgetting object-level authorization after a successful scope check.

## Scope design patterns

Several patterns work well in practice.

The first is resource-action naming. A scope is built from a resource name and an action, such as `reports.export` or `reports.delete`. This makes the permission understandable and maps cleanly to endpoints.

The second is tiered read access. A service may offer `data.read.basic` and `data.read.full`. A client that only needs summary information receives the smaller scope. The API enforces field-level restrictions based on the granted scope.

The third is separate administrative scopes. An administrative operation should never be covered by a general write scope. Use a dedicated scope such as `users.admin` and restrict it to confidential clients with strong authentication.

The fourth is environment-specific scopes. A lab token should not work in production. The audience and issuer already separate environments, but scope names can add another signal.

Avoid a single `all` scope. It removes the ability to apply least privilege and makes revocation too broad.

## Enforcement architecture

A clean enforcement architecture places checks in a small number of well-defined locations.

At the edge, a gateway may verify token signature, issuer, audience, and expiry. This rejects obviously invalid requests before they reach application code. The gateway should not make the final authorization decision because it does not know object ownership.

In the application, middleware maps each route to a required scope. The middleware denies a request when the scope is missing. This is the main enforcement point.

In the handler, object-level logic checks ownership and tenant membership. This is the final decision. A request that passes all three layers is allowed.

Keeping these layers separate makes testing easier. A test can target each layer independently.

## Scope in signed tokens

When the access token is a JWT, the scope list is usually carried in a `scope` claim as a space-separated string. The resource server reads it only after signature verification. A token with no scope claim should be denied by default.

A JWT may also carry structured permissions in a custom claim. A resource server should use a documented format and validate types carefully. An attacker cannot change a signed claim, but a server that misparses a claim may reach the wrong decision.

Scope values are case-sensitive. A client that requests `Photos.Read` when the server defines `photos.read` receives an error. Central constants in client code prevent typos.

## Migration and versioning

Scope names become part of an API contract. Changing them requires a plan. One approach is to add the new scope while accepting the old one for a transition period. The server grants both to existing clients. After the transition, the old name is removed.

During migration the resource server must accept either name for the affected endpoint. This creates a temporary broad check. Keep the transition short and log which clients still use the old name.

Versioning can also apply to scope semantics. If `photos.write` changes meaning, a version claim in the token can tell the resource server which interpretation to use. This adds complexity, so prefer stable semantics.

## Review questions

1. Why is a single broad scope a poor design?
2. Where should object-level authorization happen?
3. Why must scope be read only from a validated token?
4. How can a service migrate a scope name safely?
5. What is the difference between scope enforcement and object authorization?

## Scope in different token formats

The way scope is carried affects how it is enforced. With a JWT, the scope list is a claim inside the signed token. The resource server reads it after verification. The claim is usually a string with space-separated values. A verifier must split it correctly and must treat a missing claim as no permissions.

With an opaque token, the scope list comes from the introspection response. The resource server must still verify that the token is active and that the response belongs to this audience. A scope string from an inactive response must never be used.

Some deployments carry permissions in a structured claim rather than a flat string. A resource server then needs a documented parser. A parser that accepts unexpected types can be tricked. For example, a scope value that is an object instead of a string should be rejected, not coerced.

The client's requested scope is not authoritative. A client can send any value in an authorization request. Only the validated token's scope is authoritative.

## Combining scope with attribute-based policy

Scope can act as a coarse gate, while an attribute-based policy makes the final decision. A policy engine may consider the user's department, the resource's classification, the time of day, and the requested action. Scope tells the engine what the client was authorized to attempt.

This separation keeps the OAuth layer simple. The authorization server grants a narrow scope. The resource server combines that scope with its own policy. [[13-Attribute-Based-Access-Control]] describes attribute-based models in the authorization domain.

A common error is encoding too much policy into scope names. A scope such as `records.read.manager.weekdays` mixes client permission with user role and context. It becomes unmaintainable. Keep scope about the client's permission and let the policy engine handle context.

## Multi-tenant considerations

In a multi-tenant API, scope checks alone do not isolate tenants. A token with `records.read` may be valid for one tenant only. The resource server must determine the tenant from the validated token context and compare it with the tenant of the requested record.

The audience can carry tenant information. A tenant-specific audience value lets the resource server reject a token from another tenant before any data is read. This is stronger than relying on a claim inside the token.

A scope catalogue may differ by tenant. A premium tenant may have additional scopes. The authorization server must know which scopes are valid for which tenant and reject a request for an unavailable scope.

## Testing checklist

A scope enforcement test suite should verify the following behaviours in an isolated lab.

- A token with the exact required scope succeeds.
- A token with a different scope fails with 403.
- A token with no scope fails with 403.
- A token with the required scope but the wrong audience fails.
- A token with a superset of scopes still respects object ownership.
- A token issued to another tenant fails.
- A malformed scope claim fails closed.

Each case uses synthetic tokens and a local resource server. Never use production tokens in tests.

## Governance of scope catalogues

A scope catalogue should have an owner. The owner approves new scopes and deprecates old ones. Each scope needs a description, the endpoints it permits, its sensitivity level, and the client types that may receive it.

A sensitive scope should require a stronger client authentication method and a shorter token lifetime. A read-only scope may be available to public clients. A write scope may be limited to confidential clients.

Deprecation follows a transition. The new scope is introduced first. Existing clients receive both names for a period. Logs show which clients still use the old name. After the transition the old name is removed.

## Review questions

1. Where does a resource server read scope from a JWT?
2. Why should scope not encode user roles?
3. How does audience help with tenant isolation?
4. What should happen when a scope claim is malformed?
5. Who should own a scope catalogue?

## Synthetic case study: a document service

A synthetic document service defines three scopes. `documents.list` returns names. `documents.read` returns content. `documents.delete` removes a document.

A reporting client receives `documents.list` and `documents.read`. A cleanup job receives `documents.delete` through the client credentials grant. The authorization server refuses to issue the delete scope to public clients.

The service implements three middleware layers. The first verifies the token signature, issuer, audience, and expiry. The second maps each route to a required scope. The third checks that the document owner matches the token subject for read and delete operations.

A tester presents a token with `documents.list` to the delete endpoint. The second layer rejects it. A tester presents a valid read token for another user's document. The third layer rejects it. A tester presents a token issued for the billing API. The first layer rejects it because the audience is wrong.

The service publishes its scope catalogue in developer documentation. Each scope has an owner and a review date. A quarterly review removes scopes no client uses.

## Security analysis with STRIDE

Spoofing. An attacker may present a token with a forged scope. Signature verification prevents tampering with the claim.

Tampering. An attacker may change a query parameter to request a different document. Object-level checks prevent access.

Repudiation. Log the request identifier, token subject, endpoint, and outcome. Do not log the token.

Information disclosure. A broad scope may expose fields the service intended to hide. Tiered read scopes limit this.

Denial of service. Malformed scope claims can exhaust a parser. Reject unexpected types early.

Elevation of privilege. A delete request with only a read scope must be denied. Mapping routes to scopes prevents this.

## Operational runbook

Publish a scope catalogue with an owner for each entry. Add a new scope only after reviewing whether an existing scope can be reused.

Deploy a deny-by-default mapping. Add a route to the map only when the required scope is known.

Test negative cases in every release. A change to the routing table can silently remove a scope check.

Review usage each quarter. Remove a scope only after confirming no client requests it.

## Review questions

1. Which three layers protect the document service?
2. Why does a read scope not grant access to another user's document?
3. Who should own a scope catalogue entry?
4. How can a routing change remove a scope check?
5. What should happen to an unused scope?

## Scope and consent alignment

A scope that the authorization server grants must match what the user understood. A consent screen that says "read photos" while the token carries `photos.delete` is a serious design failure. The mapping from scope to description should come from a single catalogue shared by the authorization server and the consent interface.

When a scope changes meaning, the catalogue must be versioned. A client that requested the old meaning should not silently receive the new behaviour. A version claim in the token can help, but a simpler approach is to introduce a new scope name and deprecate the old one.

A reviewer should be able to trace a scope from the consent screen text to the API endpoint that requires it. If that trace is unclear, users cannot give informed consent.

## Common failure patterns

A route added without a scope mapping is a frequent failure. If the middleware denies by default, the new route simply fails closed. If the middleware allows by default, the route is unprotected. Deny by default.

A refactor that moves the scope check after the database query is another failure. The query may expose data before the check runs. Checks must precede data access.

A client that caches a scope list from a previous token and uses it after refresh may hold stale permissions. Always read scope from the current validated token.

## Review questions

1. Where should scope descriptions come from?
2. How should a scope's meaning change be handled?
3. What happens to a route with no scope mapping in a deny-by-default design?
4. Why must scope checks precede data access?
5. Why must a client read scope from the current token?

## Scope and rate limiting

Scope can inform rate limits. A read scope may allow a higher request rate than a write scope. A sensitive scope may require additional checks such as recent authentication. A resource server can read the granted scope after validation and apply the appropriate limit.

This is another reason to keep scope names stable. A rate-limit rule that refers to a scope string will break if the name changes without updating the rule.

## Scope documentation

A developer who calls an API needs to know which scope each endpoint requires. The catalogue should be published in developer documentation and generated from the same source the resource server uses. A separate manually maintained list will drift.

## Enforcement checklist for a release

A release review should confirm each of the following points. Every protected route maps to a scope. Routes with no mapping deny by default. Scope is read from the validated token. Audience is checked before scope. Object-level checks run before data access. A missing or malformed scope claim denies access. Negative tests exist for each route. The published catalogue matches the code. No client receives a scope outside its registration.

A team that performs this review on every release avoids the most common scope defects. The review is short when the routing table and catalogue share a source of truth.

## The cost of weak enforcement

A broad scope lets a compromised client do more damage. A missing audience check lets a token cross APIs. A missing object check exposes another user's data. A default-allow route creates an unprotected endpoint. Each defect turns a valid authorization decision into excessive access.

The remedy is not complicated. Deny by default. Check the token before reading claims. Check scope before data access. Check object ownership before returning a record. These four habits cover most scope failures.

## Summary

Scope enforcement is a resource server duty. Design narrow scopes, deny by default, check scope on every request, and combine the check with audience verification and object-level authorization. Test both positive and negative cases in an isolated lab.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
