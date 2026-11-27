---
title: Confused Deputy
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - vulnerability
  - delegation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Confused Deputy

> [!info]+ Key idea
>
> A confused deputy happens when a privileged component uses its own authority to perform an action requested by an untrusted caller, without checking whether that caller is allowed to cause the action.

## Introduction

Many systems contain helper components with more privilege than their callers. A compiler service writes files on behalf of users. An API gateway calls internal services with a service account. A background worker has broad database rights. These helpers are deputies: they act for someone else.

A deputy becomes confused when it cannot tell who is really asking, or when it uses its own authority instead of the caller's. The result is that an attacker borrows privilege.

This problem is old. It appears in the classic file server example: a privileged server accepts a request to write a file path supplied by a user, and the server writes it using its own rights. The user could not write the file directly, but the server can.

> [!warning+] Authorized practice only
>
> Demonstrate these patterns only in an isolated lab with synthetic identities. Never exercise delegate access against production systems without permission.

## The classic pattern

A deputy has three properties.

1. It holds authority beyond its callers.
2. It accepts instructions from callers.
3. It executes instructions using its own authority without an authorization check on the caller.

The diagram shows the flow.

```mermaid
flowchart TD
  A["Untrusted caller requests action on resource"] --> B["Deputy receives request"]
  B --> C{"Deputy checks caller rights"}
  C -- No --> D["Deputy uses its own privilege"]
  D --> E["Action succeeds with elevated authority"]
  F["Untrusted caller requests action"] --> G["Deputy checks caller rights first"]
  G --> H{"Caller allowed"}
  H -- No --> I["Return 403"]
  H -- Yes --> J["Deputy acts with scoped authority"]
```

Explanation: the safe path checks the caller and uses scoped authority. The vulnerable path skips the check and borrows the deputy's power.

## Real-world forms

### Service-to-service calls

A public API calls an internal service with a powerful service account. If the public API does not check the end user's rights, an attacker can trigger internal actions through it.

### File and path operations

A web application accepts a file path and asks a privileged helper to write it. Without path validation and caller authorization, the attacker writes anywhere the helper can write.

### Import and export jobs

A job reads a file supplied by a user and writes results using broad credentials. A crafted input can redirect output to a sensitive location.

### Webhooks and callbacks

A service receives a callback and calls internal APIs with a privileged token. If the callback is not authenticated and authorized, an attacker can forge it.

### URL fetching

A service fetches a URL provided by a user from inside the network. The service becomes a proxy into internal systems. This is server-side request forgery, which often combines with confused deputy behavior.

### Impersonation features

An administrator tool can act as another user. If the impersonation token is accepted by downstream services without checking who started it, the deputy chain hides the original subject.

> [!important]+ Track both identities
>
> When a deputy acts for a user, carry the original subject and the effective subject. Policies should see both. Downstream services must know which identity to authorize against.

## Root causes

1. Missing authorization check in the deputy.
2. Ambiguous identity across hops.
3. Broad service credentials.
4. Trusting internal network position.
5. Accepting untrusted paths, URLs, or identifiers.
6. Caching a privileged token and reusing it for all callers.
7. Assuming the front-end already checked.

## Engineering fix: pass the user context

Purpose: show a service client that carries the end-user identity rather than a single privileged token.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: Python standard library.

```python
# Synthetic deputy-safe service client, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class ActorContext:
    original_subject: str
    effective_subject: str
    tenant_id: str
    roles: frozenset


def internal_request(ctx, action, payload):
    """Call an internal service with both actor identities attached."""
    if ctx.original_subject is None:
        raise PermissionError("missing original subject")
    headers = {
        "X-Original-Subject": ctx.original_subject,
        "X-Effective-Subject": ctx.effective_subject,
        "X-Tenant": ctx.tenant_id,
    }
    # The downstream service checks these signed headers against policy.
    return transport.call(action, payload, headers=headers)
```

Explanation: both identities travel with the call. Purpose: let downstream services authorize the real user.

Expected output: a transport call with signed identity headers.

Common errors: sending only the service identity; letting clients set `X-Original-Subject` directly; omitting the tenant.

Security considerations: sign identity headers at the boundary. Downstream services must reject unsigned or modified headers. Do not log secrets.

Limitations: this example does not show signature creation. Use a maintained library.

Testing: assert that a call without an original subject raises. Assert that headers carry both identities with synthetic values.

## Engineering fix: authorize before delegating

```javascript
// Synthetic Express deputy check, no real secrets
app.post("/api/reports/generate", async function (req, res) {
  const allowed = await can(req.ctx, "report.generate", req.body.templateId);
  if (!allowed) {
    return res.status(403).json({ error: "denied" });
  }
  // Only after the user is authorized does the deputy act.
  const result = await reportService.generate({
    templateId: req.body.templateId,
    actor: {
      originalSubject: req.ctx.subjectId,
      tenant: req.ctx.tenantId,
    },
  });
  return res.json(result);
});
```

Explanation: the caller's rights are checked before the privileged service is invoked. The service receives the actor context.

Expected output: 403 for unauthorized users; a generated report for authorized users.

Common errors: calling the service first and checking later; using a global service token with no actor context.

Security considerations: validate the template identifier and scope it to the tenant. Log the decision.

Limitations: the downstream service still needs its own checks. Do not assume the upstream check is enough.

## Capabilities as a mitigation

Capability-based security reduces confused deputy risk because a deputy receives only the narrow authority it needs. See [[15-Capability-Based-Security]]. If a helper holds a read-only capability for one file, it cannot write elsewhere even if manipulated.

Least privilege on service accounts has the same effect. A service that only needs to create audit events should not hold database administrator rights. See `Privileged-Access-Management/` notes in this vault.

## Detection and testing

Test cases:

1. A low-privilege user triggers a privileged function through a proxy endpoint.
2. A crafted path is passed to a file helper.
3. A callback with a forged identity is sent to an internal service.
4. A downstream service receives only the service identity and must deny.
5. Impersonation ends and the original identity is restored.

Detection signals include internal service calls without an original subject, privileged actions initiated by low-privilege sessions, and file writes outside expected directories.

## Summary

A confused deputy is a privileged helper that acts on an untrusted caller's request without checking the caller's rights. It appears in service-to-service calls, file helpers, jobs, webhooks, and impersonation. Carry both original and effective identities, authorize before delegating, sign identity headers, narrow service credentials, and use least privilege or capabilities. Test proxy paths and downstream services explicitly.

## Standards Mapping

CWE-441 describes an unintended proxy or intermediary, which is the classic confused deputy. CWE-862 covers missing authorization. NIST SP 800-207 treats every request as untrusted and supports the practice of carrying identity explicitly.

## Identity Chains

A request may pass through a browser, a gateway, an application, a queue, and a worker. Each hop is a potential deputy. Record both the original subject and the effective subject at each hop.

Sign identity information at the boundary. An internal service that receives an unsigned identity claim must reject it. Otherwise an attacker can inject a privileged identity.

> [!important+] Deny when the original subject is absent
>
> If a downstream service cannot identify the original subject, it should deny the action rather than assume the service identity is enough.

## Least Privilege for Deputies

A deputy should hold only the authority it needs. A report generator needs read access to report data, not write access to the user table. Narrow authority limits the damage when the deputy is manipulated.

Capabilities are a good fit here because the deputy receives a narrow token. See [[15-Capability-Based-Security]].

## Server-Side Request Forgery Connection

A service that fetches a caller-supplied URL can become a proxy into internal networks. Apply an allow list of destinations, block private address ranges, and disable redirects where possible. See the OWASP Server Side Request Forgery Prevention Cheat Sheet.

## Common Mistakes and Misconceptions

Mistake one: trusting internal network position.

Mistake two: sending only the service identity downstream.

Mistake three: letting clients set identity headers.

Mistake four: giving deputies broad administrator credentials.

Mistake five: assuming the front-end already checked.

## Review Questions

1. What three properties define a deputy?
2. Why carry both original and effective identities?
3. How does least privilege help?
4. How does URL fetching relate to this problem?

## Additional Practical Example: Signed Actor Header Check

```python
# Synthetic signature check placeholder, no real credentials
def verify_actor_header(header, verifier):
    if not header or not header.startswith("v1:"):
        return None
    payload, signature = header[3:].split(".", 1)
    if not verifier.verify(payload, signature):
        return None
    return parse_actor(payload)
```

Explanation: the header is verified before use. Purpose: reject forged identity claims.

Testing: assert an unsigned header returns `None`.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Server Side Request Forgery Prevention Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-441: Unintended Proxy or Intermediary](https://cwe.mitre.org/data/definitions/441.html) — MITRE. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf) — NIST. Accessed 2026-11-27.
