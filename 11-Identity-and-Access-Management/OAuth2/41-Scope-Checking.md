---
title: Scope Checking
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - scope
  - authorization
  - implementation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Scope Checking

> [!info]+ Key idea
>
> Scope is a string that describes what an access token may do. A resource server must check scope on every request and must also apply object-level authorization. Token validation proves who the caller is; scope checking limits what the caller may do.

## 1. Introduction

OAuth 2.0 scopes are defined in RFC 6749 as a way to limit access. A client requests scopes; the authorization server grants a subset; the token carries the granted set. The resource server enforces the grant.

Scopes are not a full authorization model. They answer a coarse question, such as whether the caller may read profiles. They do not answer whether the caller may read a specific profile. Object-level checks remain necessary. See `11-Identity-and-Access-Management/Authorization/`.

## 2. Scope syntax

A scope value is a space-separated list of strings. Names are defined by each API. Common patterns include `read:profile`, `write:profile`, and `delete:records`. Use consistent, documented names. Avoid encoding parameters in scope strings; use claims or API parameters instead.

```json
{
  "scope": "read:profile write:profile"
}
```

The granted scope may be narrower than requested. A client must inspect the token response and adapt rather than assume all requested scopes were granted.

## 3. Checking scope

```python
def has_scope(claims: dict, required: str) -> bool:
    granted = claims.get("scope", "")
    if isinstance(granted, list):
        return required in granted
    return required in granted.split()
```

Explanation: the helper accepts both a space-separated string and a list, because authorization servers differ. A missing scope is treated as not granted. Dependencies: Python standard library. This is `NOT_TESTED` here.

### 3.1 Django REST Framework permission

```python
from rest_framework.permissions import BasePermission
from rest_framework.exceptions import PermissionDenied


class RequireScope(BasePermission):
    def __init__(self, scope):
        self.scope = scope

    def has_permission(self, request, view):
        claims = request.user if isinstance(request.user, dict) else {}
        if not has_scope(claims, self.scope):
            raise PermissionDenied("insufficient_scope")
        return True
```

Explanation: the permission reads validated claims from the request principal. It runs only after token authentication. Dependencies: Django REST Framework. This is `NOT_TESTED` here.

### 3.2 Express middleware

```javascript
function requireScope(scope) {
  return (req, res, next) => {
    const granted = req.auth?.scope || "";
    const list = Array.isArray(granted) ? granted : granted.split(" ");
    if (!list.includes(scope)) {
      return res.status(403).json({ error: "insufficient_scope" });
    }
    next();
  };
}
```

Explanation: the middleware requires validated claims in `req.auth`. Dependencies: Express. This is `NOT_TESTED` here.

## 4. Security analysis

| Threat | Control |
|---|---|
| Token with insufficient scope used | Scope check at every endpoint |
| Scope escalation at token endpoint | Server grants subset of requested scopes |
| Object-level access after scope passes | Ownership or tenant check |
| Excessive default scopes | Narrow registration and consent screen |
| Scope confusion between APIs | Audience check first |

Residual risk: a valid token with a broad scope can still perform harmful actions within that scope. Scope design should follow least privilege.

## 5. Background and design principles

Scopes were defined in RFC 6749 as a way to limit the access granted to a client. They are strings agreed between the client and the resource server. The authorization server records which scopes were granted and includes them in the token or introspection response.

Least privilege is the design principle. A client that needs to read profiles should not receive write access. A client that needs one API should not receive scopes for another. Audience restriction handles the API boundary; scope handles the action boundary. Always read the granted scope from the validated token.

> [!important]+ Granted scope, not requested scope
>
> The authorization server may grant fewer scopes than the client requested. Never assume that a requested scope was approved.

## 6. Advanced considerations

### 6.1 Scope and audience order

Check audience before scope. A token for another API may happen to contain a similar scope name. Audience validation prevents that token from reaching the check at all.

### 6.2 Resource indicators

Request a specific audience with RFC 8707. Scope then applies within that audience. See [[23-Token-Audience-and-Issuer]].

### 6.3 Scope in opaque tokens

The introspection response carries `scope`. Apply the same check after validating `active`, issuer, and audience. See [[33-Token-Introspection]].

### 6.4 Consent

The authorization server should show the user which scopes are requested and record consent. Scope design affects the consent experience. See [[05-Consent-and-Client-Registration]].

## 7. Validation checklist

1. Is every endpoint mapped to a required scope?
2. Is scope taken from the validated token?
3. Does the check accept both string and list encodings?
4. Are audience and expiry checked before scope?
5. Are object-level checks applied after scope?
6. Are default scopes narrow?
7. Does the consent screen describe the scopes?
8. Are scope names documented and stable?
9. Are scope failures logged without token values?
10. Are unrecognised scopes rejected or ignored safely?

A "no" on items 2 or 5 should block deployment.

## 8. Common mistakes and misconceptions

- Trusting requested scope instead of granted scope.
- Skipping object-level checks after scope passes.
- Using scope to encode user identity or tenant identifiers.
- Treating scope as a substitute for audience validation.
- Granting broad default scopes to every client.

## 9. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 8. Scope design

Scope names belong to the API. Design them around resources and actions, such as `read:profile` and `write:profile`. Avoid a single broad scope such as `admin` that grants many unrelated actions. Avoid encoding identifiers in a scope, because the token becomes specific to one object and cannot be reused for a class of objects.

Document each scope with a plain-language description. The consent screen shows these descriptions to users, who must decide whether to grant access. A vague description leads to blind consent. The OpenID Connect notes cover consent presentation in more detail.

Default scopes should be minimal. A client that registers with broad defaults receives more access than it needs. Review default scopes periodically and remove ones no client uses.

## 9. Scope in the OAuth ecosystem

RFC 6749 defines scope as a space-separated list of strings. The authorization server may grant a subset. RFC 8707 lets a client name the target resource, and scope applies within that resource. RFC 8693 token exchange can issue a token with a narrower scope for a downstream service.

OpenID Connect uses scope values such as `openid`, `profile`, and `email` to request claims. Those scopes are not OAuth access-control scopes, although they travel in the same parameter. Do not confuse an OIDC scope that requests a claim with an API scope that authorises an action.

## 10. Enforcement patterns

A central middleware can map routes to required scopes. This is less error-prone than checking scope inside each handler, because a new route must be added to the mapping. Deny by default: a route with no mapping should require a scope or be rejected.

Scope checks must follow token validation and audience validation. A token for another API may carry a similar scope name, so audience is checked first. Object-level authorization follows scope, because scope does not identify a specific record.

For opaque tokens, read scope from the introspection response. For JWTs, read it from the validated payload. The enforcement logic is identical. See [[38-Protected-API]].

## 11. Worked example of privilege escalation

The following lab uses synthetic users and a local API.

Setup: an endpoint `/api/records/delete` checks only that the token is valid, because a developer assumed only clients requesting `delete:records` would call it.

Step 1: an attacker obtains a valid token with scope `read:records`.

Step 2: the attacker calls the delete endpoint. Without a scope check, the request succeeds.

Step 3: the developer adds a scope requirement. The same request returns 403.

Step 4: the attacker crafts a token with `delete:records` in the scope claim and signs it with a synthetic key. Token validation rejects it because the key is untrusted. This shows that scope checks depend on prior validation.

Record status codes only.

## 12. Detection and monitoring

Log scope failures with the required scope, the granted scopes, and a token digest. Do not log the token value. A rising count for one scope may indicate a client requesting access it no longer has, or an attacker probing endpoints.

Review granted scopes during access reviews. A client that holds a scope it never uses should have it removed. This reduces the impact of a token leak and improves the consent experience. The access review process is described in `11-Identity-and-Access-Management/IAM-Fundamentals/`.

## 13. Validation checklist

1. Is every endpoint mapped to a required scope?
2. Is scope taken from the validated token?
3. Does the check accept both string and list encodings?
4. Are audience and expiry checked before scope?
5. Are object-level checks applied after scope?
6. Are default scopes narrow?
7. Does the consent screen describe the scopes?
8. Are scope names documented and stable?
9. Are scope failures logged without token values?
10. Are unrecognised scopes rejected or ignored safely?

A "no" on items 2 or 5 should block deployment.

## 14. Testing scope checks in a lab

- Call an endpoint with the required scope and expect success.
- Call it without the scope and expect 403.
- Call with a token for another audience and expect 401 before the scope check.
- Request another user's object with a valid scope and expect 403.
- Confirm the server grants a subset of requested scopes when policy requires it.
- Confirm that scope names are stable across deployments.

Record result categories only. These are `NOT_TESTED` procedures here.

## 15. Common mistakes and misconceptions

- Trusting requested scope instead of granted scope.
- Skipping object-level checks after scope passes.
- Using scope to encode user identity or tenant identifiers.
- Treating scope as a substitute for audience validation.
- Granting broad default scopes to every client.

## 16. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 16. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Required scope present | Access granted | Baseline works |
| Required scope absent | 403 | Scope check missing |
| Token for another audience | 401 before scope | Audience order wrong |
| Other user's object | 403 or 404 | Ownership check missing |
| String scope encoding | Parsed correctly | Encoding assumption |
| List scope encoding | Parsed correctly | Encoding assumption |
| Server grants subset | Client adapts | Client assumption |

Record result categories only. These are `NOT_TESTED` procedures here.

## 17. Case study: the broad default

A client registers with a default scope that includes `write:records`. It only needs `read:records`. A token leak gives the attacker write access. The fix is to narrow the default and request additional scopes only when needed. Review default scopes quarterly and remove those no client uses.

## 18. Case study: the consent mismatch

The authorization server shows a consent screen that says the client requests access to profile data. The granted scope actually includes `delete:records`. The user consents without understanding the grant. The fix is to generate consent text from the same scope registry that defines enforcement, so the two cannot drift.

## 19. Operational playbook

Keep a central registry of scope names with descriptions and owning teams. The consent screen, the API enforcement code, and the client documentation all draw from it. A scope that is not in the registry is rejected.

Access reviews should include granted scopes per client. Remove scopes a client no longer uses. This reduces token value and improves the user experience. The review process is described in `11-Identity-and-Access-Management/IAM-Fundamentals/`.

## 20. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 21. Threat model of scope enforcement

Spoofing: a forged scope claim is rejected by token validation. Tampering: scope cannot be changed without invalidating the signature. Repudiation: log scope decisions with token digests. Information disclosure: scope names describe capabilities but should not contain sensitive data. Denial of service: a large scope string should be bounded. Elevation of privilege: the primary risk. A missing scope check lets a valid token perform an action beyond its grant.

The control is simple but must be applied everywhere. One endpoint without a check is enough to defeat it.

## 22. Decision record for scope design

Record the registry, the naming convention, the default set, and the enforcement point.

```yaml
registry: central scope registry
naming: action:resource
defaults: [read:profile]
enforcement: central route mapping
deny_unmapped_routes: true
object_level_checks: required
consent_text_source: registry
```

Explanation: the record prevents drift between the consent screen and the enforcement code. A scope added to one but not the other is a common defect.

## 23. Migration to least privilege

Inventory the scopes each client currently holds and which API calls it actually makes. Remove unused scopes from the registration. Update the consent screen. Deploy the narrower grant and monitor for client failures. Add a test that confirms a client requesting a removed scope receives a subset rather than an error, so the change is graceful.

## 24. Practice questions with answers

Question one: requested scope or granted scope? Answer: granted scope from the validated token. The authorization server may grant a subset, and a client that assumes otherwise will request access it does not have.

Question two: why check audience before scope? Answer: a token for another API may carry the same scope name. Audience validation rejects it before the scope check, so a misaddressed token cannot pass on a coincidental scope.

Question three: is scope an authorization decision? Answer: only a coarse one. It says what the token may do, not which records it may touch. Object-level authorization is still required on every object endpoint.

Question four: what belongs in a scope registry? Answer: the scope name, a plain-language description, the owning team, and the API endpoints that require it. The consent screen, enforcement code, and client documentation all draw from it so they cannot drift.

## 25. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 26. Final review checklist

1. Maintain a central registry of scope names and descriptions.
2. Map every route to a required scope, denying unmapped routes.
3. Read granted scope from the validated token.
4. Handle both space-separated strings and lists.
5. Check audience and expiry before scope.
6. Apply object-level authorization after scope on every object endpoint.
7. Default to the narrowest scope set.
8. Generate consent text from the same registry used for enforcement.
9. Remove unused scopes during access reviews.
10. Log scope failures with required and granted scope plus a token digest.
11. Test missing scope, wrong audience, and other-user object access in a lab.
12. Document the least-privilege rationale for each scope.

A failure on items 3 or 6 should block deployment.

## 27. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 31. Additional case study: scope registry drift

An organisation documents scopes in a wiki and enforces them in code. Over time the wiki and the code diverge. The consent screen promises read-only access while the code requires a write scope. Users consent to something broader than they understand.

The fix is a single registry file consumed by the consent screen, the API middleware, and the client documentation. A build step generates the consent text from the registry. A test asserts that every scope used in code exists in the registry. A scope removed from the registry cannot be silently kept in enforcement code. Access review then becomes a review of the registry rather than a search across many repositories.

## 32. Additional case study: nested scopes

A team considers scopes such as `read:reports:europe` to encode a region. This is a mistake. Scope should describe a capability, not a parameter. The region belongs in a validated claim or in the resource itself. Encoding it in scope multiplies the number of scope names and makes consent screens unreadable.

The correct design is a scope `read:reports` plus a claim or an object-level check that limits the user to their region. This keeps the registry small and moves the decision to the authorization layer where contextual checks belong.

## 33. Additional case study: stale grant after role change

A user holds a token with `write:records` granted before an administrator removed that privilege. The token is still valid for ten minutes. During that window the user can still write records. The API has no way to know the privilege changed unless it checks a fresh source.

Options include short access token lifetimes, an introspection check that reflects current policy, or a deny list for the affected subject. The right choice depends on how quickly the organisation must end the privilege. Document the window explicitly so that the risk is visible rather than assumed.

## 34. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 35. Closing note on enforcement discipline

Scope checking is easy to describe and easy to omit. The defence is structural: put the check in middleware, map routes in one place, deny by default, and add a test that enumerates every route. A checklist in a document helps a reviewer but does not run on every commit. Code that enforces the policy automatically is worth more than a longer policy document. Combine this with the object-level checks in [[38-Protected-API]] so that a valid token with the right scope still cannot read another user's record.

## 36. Summary

Check granted scope on every API request, after token validation and audience checks. Use clear, least-privilege scope names, handle both string and list encodings, and always add object-level authorization.

## 37. Practical implementation checklist with explanations

The following checklist expands each review item into a short explanation, which helps a new engineer understand why the item matters.

Use a central route map. When scope requirements live inside handlers, a new handler can be added without one. A central map makes omissions visible and lets a test enumerate every route.

Read claims from the validated token. A requested scope is a request, not a grant. The authorization server decides what to grant, and that decision is in the token.

Accept both encodings. Some servers emit a string and others a list. A helper that handles both avoids a break when the provider changes.

Check audience first. A token for another API may carry the same scope name. Audience validation removes it before the scope decision.

Add object checks. Scope cannot identify one record. Every object endpoint must compare the requested object with the validated principal.

Keep defaults narrow. A broad default spreads access to clients that never requested it.

Generate consent from the registry. The consent screen and the enforcement code must describe the same permission set.

Remove unused scopes. An unused scope is an unnecessary privilege if the token leaks.

Log failures with digests. Required and granted scopes are useful diagnostic data; the token value is not.

Test denial paths. A suite that only tests success can pass after every check is removed.

## 38. Final note on depth

Scope is one layer of authorization. It works with token validation, audience restriction, and object-level checks to produce a decision. A reviewer should trace a denied request through all four layers and confirm that each would have blocked it independently. That exercise exposes the endpoints where one layer is missing. See [[12-Scope-Enforcement]] for the architecture view and [[38-Protected-API]] for the API implementation.

## 39. Final note on scope names

Stable names matter. A client that requests `read:profile` should keep working when the API is refactored. Rename a scope only with a migration window where both names are accepted, and update the registry, consent screen, and client documentation together. A rename that touches only the code leaves the other three out of sync and produces confusing consent text.

## References

- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 3.3](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7662 — Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
