---
title: Capability-Based Security
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - access-control-model
  - capabilities
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Capability-Based Security

> [!info]+ Key idea
>
> A capability is an unforgeable token that grants a specific right to a specific holder. Instead of asking "is this user allowed?", a capability system asks "does the caller hold the token for this right?".

## Introduction

Most access control systems are identity-based. The caller says who they are, and the system looks up permissions. Capability-based systems work differently. The caller presents a token that itself carries authority. If the token is valid and unforgeable, the right is granted.

The idea appears in operating system design, programming languages, and web applications. A file descriptor in a Unix-like system is a simple capability. A capability URL with a secret path component is another. Bearer tokens in APIs behave like capabilities because possession grants access.

> [!note+] Two meanings of capability
>
> In operating systems, a capability is a protected reference to an object. In identity and access management, a capability may also mean a permission assigned to a role. This note uses the security meaning: an unforgeable token of authority.

## Core principles

A capability has two properties.

1. Unforgeability. A subject cannot create a valid capability without the authority to do so.
2. Specificity. A capability grants a particular right on a particular object, not general access.

Capabilities support the principle of least authority, often shortened to POLA. A component receives only the capabilities it needs. It cannot reach anything else, even if other parts of the system trust it.

### Confinement

Confinement is a central idea. If a program holds only a narrow capability, it cannot pass broader authority to another component. This limits the damage from a compromised component. It also addresses the confused deputy problem, covered in [[23-Confused-Deputy]].

## Comparison with ACLs

| Aspect | ACL | Capability |
|---|---|---|
| Authority stored with | Object | Subject or holder |
| Question asked | Who may use this object | What token does caller hold |
| Granting | Edit the object ACL | Hand a token to a subject |
| Revocation | Remove an ACL entry | Invalidate or expire the token |
| Delegation | Needs ACL edit | Pass the token onward |
| Confused deputy risk | Higher | Lower with least authority |

ACLs answer "who can access this object?" easily. Capabilities answer "what can this holder do?" easily. Each model compresses the access control matrix in a different direction. See [[02-Subject-Object-Action-and-Permission]].

## Capability flow

The diagram shows delegation. The owner holds a capability and grants a narrowed copy to a worker.

```mermaid
flowchart TD
  A["Owner holds capability for document read and write"] --> B["Owner creates narrowed capability for read only"]
  B --> C["Owner passes read capability to worker"]
  C --> D["Worker presents capability to resource"]
  D --> E{"Capability valid and not expired"}
  E -- No --> F["Deny"]
  E -- Yes --> G{"Action within capability rights"}
  G -- No --> F
  G -- Yes --> H["Allow read"]
  A --> I["Owner revokes capability"]
  I --> J["Invalidation record checked on each use"]
  J --> F
```

Explanation: the narrowed capability follows the least authority principle. Revocation requires an invalidation check, because a copied token cannot be recalled physically.

## Forms of capabilities

### File descriptors

When a program opens a file, the operating system returns a file descriptor. Later reads use the descriptor, not the path. The descriptor carries the granted access mode. A compromised component that holds a read-only descriptor cannot write through it.

### Capability URLs

A capability URL contains a long random secret in the path. Anyone who knows the URL can access the resource. This is common in share links and invitation links.

Purpose: show safe generation of a capability URL token in Python.

Prerequisites: Python 3.11 or later in a lab environment.

Dependencies: Python standard library.

```python
# Synthetic capability token generation, no real secrets
import secrets
import hashlib


def new_capability():
    """Return a high-entropy token and a stored hash of it."""
    token = secrets.token_urlsafe(32)
    fingerprint = hashlib.sha256(token.encode("utf-8")).hexdigest()
    return token, fingerprint


def verify(candidate, fingerprint):
    digest = hashlib.sha256(candidate.encode("utf-8")).hexdigest()
    return secrets.compare_digest(digest, fingerprint)
```

Explanation: `secrets.token_urlsafe` uses a cryptographically secure random source. The store keeps a hash, not the token. `compare_digest` reduces timing differences during comparison.

Expected output: a long URL-safe string and a 64-character hex fingerprint. Verification returns a boolean.

Common errors: using `random` instead of `secrets`; storing the raw token in a database; logging the full capability URL.

Security considerations: capability URLs leak through browser history, referrer headers, screenshots, and chat messages. Add expiry and narrow rights. Set `Referrer-Policy: no-referrer` on pages that contain them.

Limitations: anyone who obtains the token can use it. There is no subject binding unless the system adds one.

Testing: generate two tokens and assert they differ. Assert verification rejects a modified token.

### Bearer tokens

A bearer token is a capability in the sense that possession grants access. OAuth 2.0 access tokens are commonly bearer tokens, defined in RFC 6750. This makes token protection critical. RFC 9700 recommends sender-constrained tokens where possible, with DPoP or mutual TLS. See `OAuth2/` notes in this vault.

> [!warning]+ Bearer tokens are not bound to a subject by default
>
> If a bearer token is stolen, the attacker can use it. Sender-constraining the token to a cryptographic key reduces this risk.

### Object capabilities in software

Object-capability languages such as CAP and E enforce capabilities at the language level. A reference to an object is the only way to invoke it. There is no global namespace that code can reach implicitly. JavaScript's `with` and global objects complicate this model, but careful patterns can approximate it.

## Advantages and limitations

Advantages:

- Least authority is natural.
- Delegation is simple.
- Confused deputy risk is reduced.
- Fine-grained rights without role explosion.
- Works well in distributed systems with signed tokens.

Limitations:

- Revocation is hard when tokens are copied.
- Audit must track token issuance and use.
- Lost tokens grant access until expiry.
- Users find opaque tokens confusing.
- Capability URLs leak through normal workflows.

## Revocation strategies

Because a capability can be copied, revocation needs design.

1. Short expiry. Limit the time window.
2. Invalidation list. Check a central registry on each use.
3. Epoch or generation number. Rotate a secret included in the token so old tokens fail.
4. Reference monitoring. Check a current-state flag before granting access.

The first option is simplest. The third is common in multi-tenant systems where a tenant-wide revocation is needed.

> [!important]+ Check revocation at enforcement time
>
> A capability that is validated only once at the edge cannot be revoked mid-session. Sensitive actions need a current-state check.

## Engineering example: capability middleware in Express

Purpose: enforce a read capability on a document route.

Prerequisites: Node.js with Express and a synthetic token store.

Dependencies and installation: `npm install express`.

```javascript
// Synthetic capability check, no real secrets
const crypto = require("crypto");

function requireCapability(permission) {
  return async function (req, res, next) {
    const presented = req.get("X-Capability-Token");
    if (!presented) {
      return res.status(401).json({ error: "capability required" });
    }
    const fingerprint = crypto
      .createHash("sha256")
      .update(presented)
      .digest("hex");
    const record = await capabilities.find(fingerprint);
    if (!record || record.revoked || record.expiresAt < Date.now()) {
      return res.status(403).json({ error: "capability not valid" });
    }
    if (record.permission !== permission) {
      return res.status(403).json({ error: "capability scope mismatch" });
    }
    req.capability = record;
    return next();
  };
}

app.get("/api/documents/:id", requireCapability("document.read"), handler);
```

Explanation: the middleware hashes the presented token, looks up a record, checks revocation and expiry, and verifies scope. Purpose: enforce capability validity before the handler.

Expected output: 401 without a token; 403 for revoked, expired, or mismatched capabilities; handler execution otherwise.

Common errors: comparing raw tokens with string equality in a way that leaks timing; skipping the expiry check; logging the token.

Security considerations: use a secure transport. Store only fingerprints. Add rate limits to reduce brute-force attempts.

Limitations: the token is still a bearer token. Add sender binding for high-risk use.

Testing: use synthetic tokens with a stub store. Assert each status branch, including a revoked token.

## Summary

A capability is an unforgeable token of authority. It answers what the holder can do rather than who the holder is. Capabilities support least authority and reduce confused deputy risk. They appear as file descriptors, capability URLs, and bearer tokens. The main weakness is revocation after copying. Use short expiry, invalidation records, and current-state checks. Store hashes, never raw tokens, and do not log them.

## Historical Background

Capability ideas appeared in early operating system research. Designers wanted a way to confine programs so that a compromised component could not reach the whole machine. A capability is an unforgeable reference that grants a narrow right.

The idea reappeared in web applications through capability URLs. A long random path component acts as a token. Anyone who knows it can access the resource. This is convenient for share links and dangerous when links leak.

Bearer tokens in APIs are capabilities in the same sense. Possession grants access. RFC 9700 recommends sender-constraining such tokens where possible.

## Unforgeability

A capability must be impossible to guess or fabricate. Use a cryptographically secure random source with enough entropy. Store a hash of the token and compare with a constant-time function.

Do not derive capability tokens from predictable values such as record identifiers or timestamps. Do not expose them in logs or referrer headers.

> [!warning+] Capability URLs leak
>
> Browser history, chat messages, screenshots, and referrer headers expose URLs. Add expiry and narrow rights to every capability URL.

## Revocation Design

Because capabilities can be copied, revocation requires a check at use time. Practical strategies include short expiry, a revocation registry, and a generation number that invalidates a whole family of tokens.

A generation number is useful for tenant-wide revocation. Increase the tenant generation and require tokens to carry the current value. Old tokens fail immediately.

## Least Authority

Least authority means giving a component only the capability it needs for its task. A worker that generates thumbnails needs read access to one image and write access to one output path. It does not need database administrator rights.

Confinement follows from least authority. A compromised component cannot escalate because it holds no broader reference.

## Common Mistakes and Misconceptions

Mistake one: using a sequential identifier as a capability.

Mistake two: storing raw tokens in a database.

Mistake three: logging full capability URLs.

Mistake four: treating bearer tokens as bound to a subject.

Mistake five: omitting expiry.

## Review Questions

1. What two properties define a capability?
2. Why is revocation difficult?
3. How does a generation number help?
4. What is confinement?
5. Why should stored tokens be hashed?

## Additional Practical Example: Generation Check

```python
# Synthetic generation check, no real credentials
def valid_token(token_record, current_generation):
    if token_record["revoked"]:
        return False
    if token_record["generation"] != current_generation:
        return False
    return token_record["expires_at"] > now()
```

Explanation: the check combines revocation, generation, and expiry.

Expected output: a boolean.

Testing: assert a token fails after generation rotation.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [Capability-based security overview](https://en.wikipedia.org/wiki/Capability-based_security) — Wikipedia, used as a general overview only. Accessed 2026-11-27.
