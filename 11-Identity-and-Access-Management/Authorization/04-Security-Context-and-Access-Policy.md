---
title: Security Context and Access Policy
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - security-context
  - policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Security Context and Access Policy

> [!info]+ Key idea
>
> A security context is the set of trusted facts a system knows about a request. An access policy is the rule that turns those facts into allow or deny. If the context is wrong or stale, a correct policy still produces the wrong decision.

## Introduction

A policy engine does not see the world. It sees only the data it is given. That data is the security context. If the context omits the tenant, the engine cannot enforce tenant isolation. If the context contains an attacker-controlled role, the engine will allow the wrong action.

This note explains what belongs in a security context, where each value comes from, how context moves through a distributed system, and how policies consume it. It also covers the failure modes that make context a prime target.

> [!important]+ Trust the source, not the request
>
> Every value in a security context must come from a trusted source. A value copied from a request body or an untrusted header is an attacker input, not a fact.

## What belongs in a security context

A security context is a structured record of facts about the subject, the action, the object, and the environment. It usually includes the following groups.

Subject facts:

- Canonical subject identifier, such as an internal user identifier.
- Authentication method and assurance level.
- Roles and group memberships.
- Attributes such as department, employment status, and clearance.
- Tenant or organization membership.

Action facts:

- Business action, such as `invoice.approve`.
- HTTP method and route, used as supporting evidence.
- Requested parameters that affect the decision, such as a target tenant.

Object facts:

- Object identifier and type.
- Owner and tenant.
- Classification label or sensitivity level.
- Current state, such as locked or archived.

Environment facts:

- Time of request.
- Source network or IP range.
- Device posture and managed status.
- Session age and risk score.

The context should be minimal. Extra values increase the chance of stale or untrusted data entering a decision. Include only facts that a policy actually uses.

## Sources of context

Each fact should have one authoritative source. Mixing sources creates contradictions.

| Context fact | Trusted source | Untrusted source to avoid |
|---|---|---|
| Subject identifier | Verified session or validated token | Client-supplied user field |
| Role membership | Authorization store or directory | Role sent in request body |
| Tenant | Server-side session or token claim | Tenant query parameter |
| Device posture | Device management service | Client assertion without proof |
| Risk score | Risk engine with signed output | Client-computed score |

The identity provider supplies authentication facts. The directory or HR system supplies employment attributes. The application database supplies object attributes. A risk engine supplies behavioral signals. A policy engine combines them.

> [!warning]+ Decoding is not validating
>
> A JSON Web Token (JWT) is encoded and signed. Decoding its payload does not prove the claims are valid. Validate the signature, issuer, audience, expiry, and any required claim before placing values into a context. Token validation belongs in `OAuth2/` and `OpenID-Connect/` notes in this vault.

## Building the context

Most frameworks build context in middleware. The middleware runs before handlers, verifies the session or token, loads attributes, and attaches a context object to the request.

```mermaid
flowchart TD
  A["Incoming request"] --> B["Verify session or token signature"]
  B --> C{"Verification passed"}
  C -- No --> D["Return 401 and stop"]
  C -- Yes --> E["Load current subject attributes from trusted store"]
  E --> F["Load object attributes for target resource"]
  F --> G["Add environment facts from server sources"]
  G --> H["Attach security context to request"]
  H --> I["Policy engine evaluates context"]
  I --> J{"Decision"}
  J -- Allow --> K["Handler runs"]
  J -- Deny --> L["Return 403 and log"]
```

The diagram separates verification from attribute loading. Verification proves that the identity claim is authentic. Attribute loading answers what that identity currently holds. Skipping the second step produces decisions based on stale token contents.

## Policies

A policy is a rule or a set of rules that maps a context to a decision. Three related terms appear in the literature.

- A policy is a complete rule set for a domain, such as "invoice approval policy".
- A rule is a single condition and outcome, such as "if role is approver and tenant matches, allow".
- A combining algorithm resolves conflicts between rules. Common choices are deny overrides, allow overrides, first applicable, and most specific.

Policies should be explicit and closed. Closed means that any request not matched by a rule is denied. This is deny by default, covered in [[29-Deny-by-Default]].

Policies should be small and testable. A single huge policy with dozens of exceptions is hard to reason about. Split it by domain and combine results with a documented algorithm.

### Policy languages

Several languages express policies.

- XACML is an OASIS standard for access control policy. It defines policy sets, policies, rules, targets, conditions, and combining algorithms. It is verbose but precise. See [[08-Policy-Engines]].
- ALFA, the Abbreviated Language for Authorization, is a compact language that compiles to XACML.
- Rego is the policy language of Open Policy Agent. It supports structured data and is popular in cloud-native systems.
- CEL, the Common Expression Language, is used in some authorization systems for compact conditions.
- Django model permissions and DRF permission classes are code-level policies expressed in Python.

The choice depends on who writes policy. If administrators write rules, a declarative language is better. If developers own rules, code-level policies are simpler.

## Context in distributed systems

A request often crosses several services. The context must travel with it without becoming untrusted.

Common approaches:

1. Pass a signed token that contains a minimal set of claims. Each service validates it.
2. Pass a request identifier and have each service load context from a shared store.
3. Use a service mesh identity to authenticate service-to-service calls, and carry the original subject as a signed attribute.

Each approach has tradeoffs. Signed tokens scale well but can carry stale attributes. Shared stores are fresh but add latency and a dependency. Service mesh identities solve service authentication but do not solve end-user authorization by themselves.

> [!important]+ Avoid context ambiguity
>
> If a service receives both a token claim and a header for the same attribute, define which one wins. Ambiguity is a common source of confused deputy bugs. See [[23-Confused-Deputy]].

## Failure modes

Context failures are subtle because the policy code looks correct.

Stale context. A role was revoked, but a long-lived token still carries it. Mitigation: short lifetimes, introspection, or current-state lookups for sensitive actions.

Incomplete context. The policy needs tenant, but the middleware never loaded it. Mitigation: make context a typed structure with required fields, so missing fields raise errors.

Injected context. The client sends `X-Role: admin` and the application copies it into context. Mitigation: build context only from trusted sources and strip untrusted headers at the edge.

Confused identity. The system uses the service identity where it should use the end-user identity. Mitigation: carry both identities explicitly and document which one each policy uses.

Time skew. Expiry checks depend on synchronized clocks. Mitigation: use Network Time Protocol and allow a small tolerance.

## Engineering example: typed context in Django

A typed context reduces missing-field bugs. The example uses a plain Python dataclass and a helper that builds it from a validated session.

```python
# Synthetic context builder, no real credentials
from dataclasses import dataclass
from datetime import datetime, timezone


@dataclass(frozen=True)
class SecurityContext:
    subject_id: str
    tenant_id: str
    roles: frozenset
    action: str
    object_id: str
    object_tenant_id: str
    evaluated_at: datetime


def build_context(request, document) -> SecurityContext:
    """Build a context only from server-side trusted values."""
    session = request.session
    return SecurityContext(
        subject_id=session["subject_id"],
        tenant_id=session["tenant_id"],
        roles=frozenset(session["roles"]),
        action="document.read",
        object_id=str(document.pk),
        object_tenant_id=document.tenant_id,
        evaluated_at=datetime.now(timezone.utc),
    )


def decide(ctx: SecurityContext) -> bool:
    """Closed policy: allow only matching tenant with an approved role."""
    if ctx.tenant_id != ctx.object_tenant_id:
        return False
    return bool(ctx.roles & {"reader", "owner"})
```

Purpose: show how context and policy stay separate and testable.

Prerequisites: Django with server-side sessions and a synthetic `Document` model.

Dependencies: Python standard library only for the example.

Installation: no extra packages. Place the code in a module imported by views.

Explanation: the dataclass is frozen, so handlers cannot mutate the decision inputs. `build_context` reads only session values and database values. `decide` is a pure function of context and can be unit tested without a web request.

Expected output format: `decide` returns a boolean. The view maps `True` to the resource and `False` to HTTP 403.

Common errors: adding a field from `request.GET` into the context, or letting callers pass roles directly.

Security considerations: session values must be set only after authentication and must be refreshed when roles change. Consider reading roles from the store on each sensitive action.

Limitations: this example has no environment facts such as risk score. Add them as required fields when a policy needs them.

Testing: call `decide` with synthetic contexts for same tenant, cross tenant, correct role, and wrong role. Assert exact booleans. See [[30-Authorization-Testing]].

## Engineering example: Express context middleware

```javascript
// Synthetic Express middleware, no real secrets
async function attachSecurityContext(req, res, next) {
  const claims = req.validatedClaims; // set by earlier verification middleware
  if (!claims) {
    return res.status(401).json({ error: "authentication required" });
  }
  const roles = await directory.rolesFor(claims.sub);
  req.securityContext = Object.freeze({
    subjectId: claims.sub,
    tenantId: claims.tenant,
    roles,
    evaluatedAt: new Date().toISOString(),
  });
  return next();
}

function requireAction(action) {
  return function (req, res, next) {
    const ctx = req.securityContext;
    if (!ctx) {
      return res.status(401).json({ error: "no context" });
    }
    if (!ctx.roles.includes(action)) {
      return res.status(403).json({ error: "denied" });
    }
    return next();
  };
}
```

Explanation: `validatedClaims` comes from a previous middleware that verified the token. `rolesFor` reads current roles from a directory. The context is frozen to prevent later mutation. `requireAction` consumes the context.

Expected output: 401 when no verified claims exist; 403 when roles do not include the action; handler execution otherwise.

Security considerations: do not fall back to request headers when claims are missing. Fail closed.

Limitations: the example checks only roles. Object-level checks remain in handlers.

Testing: use synthetic claims and a stub directory to assert each branch.

## Summary

A security context is the trusted input to a policy. Include only facts the policy uses, and source every fact from a trusted store. Separate verification from attribute loading so revocations take effect. Express policies in a language that matches the policy authors, and define conflict resolution explicitly. Keep context typed and immutable, pass it carefully across services, and test the policy as a pure function. A correct policy cannot rescue an untrusted context.

## Standards Background

The idea of a decision request with structured attributes comes from XACML. XACML defines how a subject, resource, action, and environment are represented. The OASIS specification does not dictate how an application stores those facts. It only defines how they are exchanged during a decision.

NIST SP 800-162 describes attribute-based access control and names the sources of attributes as attribute authorities. NIST SP 800-207, the Zero Trust architecture publication, extends the idea. In Zero Trust, a decision may include device state, session age, and behavioral signals. These are environment attributes.

Modern policy engines kept the structure but changed the representation. Rego uses JSON documents. Django permissions use model instances and user objects. The underlying pattern stays the same: gather facts, evaluate a rule, enforce the result.

> [!note+] Context is a boundary object
>
> A security context crosses the boundary between authentication and authorization. Anything that crosses a boundary must be validated. Treat the context builder as that validation point.

## Propagating Context Across Services

A distributed request may pass through several services. The context must survive each hop without becoming untrusted.

Three patterns appear in practice.

1. Signed claims in a token. Each service verifies the signature and reads a small set of attributes. Fast, but attributes may be stale.
2. Request identifier with shared lookup. Each service resolves the identifier against a central store. Fresh, but adds latency.
3. Service mesh identity plus original subject. The mesh authenticates the service. A signed attribute carries the original user. Strong, but requires infrastructure.

Whichever pattern is used, define one field as authoritative for each attribute. If two fields disagree, the decision must be deterministic. Document the precedence rule.

```mermaid
flowchart TD
  A["Edge verifies token"] --> B["Edge sets signed context header"]
  B --> C["Service A verifies header signature"]
  C --> D["Service A loads current roles from store"]
  D --> E["Service A forwards signed context"]
  E --> F["Service B verifies signature again"]
  F --> G["Service B evaluates policy"]
  G --> H["Decision returned to caller"]
```

Explanation: each service verifies the context before use. Purpose: prevent a service from accepting a forged header from an internal caller. See [[23-Confused-Deputy]].

## Common Mistakes and Misconceptions

Mistake one: copying all request headers into context. Headers are client input. Only infrastructure-set headers may be trusted.

Mistake two: using the token subject for a service-to-service call. The original subject may be different. Carry both.

Mistake three: treating a decoded token payload as valid. Validate signature, issuer, audience, and expiry first.

Mistake four: omitting object attributes. A context with only subject attributes cannot enforce ownership or tenant rules.

Mistake five: mutating context in a handler. A later component may read changed values. Freeze the context.

Mistake six: using local wall-clock time for conditions. Use a synchronized clock and a single time zone.

## Review Questions

1. Which fields belong in a security context?
2. Why must attributes come from authoritative sources?
3. What is the risk of a stale role in a token?
4. How do you prevent header injection into context?
5. Why freeze the context object?
6. What should happen when an attribute source is unavailable?
7. How does Zero Trust use environment attributes?

## Additional Practical Example: Validated Context Builder

Purpose: build a context that rejects missing or untrusted fields.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: standard library.

```python
# Synthetic validated context builder, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class Context:
    subject_id: str
    tenant_id: str
    roles: frozenset
    action: str
    object_id: str


REQUIRED = ("subject_id", "tenant_id", "roles", "action", "object_id")


def build_context(verified_session, action, object_id):
    for field in REQUIRED:
        if field not in verified_session:
            raise ValueError("missing trusted field: " + field)
    if not verified_session["tenant_id"]:
        raise ValueError("tenant is required")
    return Context(
        subject_id=verified_session["subject_id"],
        tenant_id=verified_session["tenant_id"],
        roles=frozenset(verified_session["roles"]),
        action=action,
        object_id=object_id,
    )
```

Explanation: the builder rejects missing fields and an empty tenant. Purpose: make incomplete context impossible.

Expected output: a frozen `Context` or a `ValueError`.

Common errors: supplying defaults for missing fields; accepting roles from the client.

Security considerations: call this only after token or session verification.

Limitations: no environment attributes. Add them when policy needs them.

Testing: assert that each missing field raises and that a complete session produces a context.

## References

- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent Rego documentation](https://www.openpolicyagent.org/docs/latest/policy-language/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django sessions documentation](https://docs.djangoproject.com/en/5.2/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [CWE-807: Reliance on Untrusted Inputs in a Security Decision](https://cwe.mitre.org/data/definitions/807.html) — MITRE. Accessed 2026-11-27.
