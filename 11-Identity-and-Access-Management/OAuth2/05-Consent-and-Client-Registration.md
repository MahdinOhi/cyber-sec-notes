---
title: Consent and Client Registration
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth2
  - consent
  - client-registration
  - rfc-7591
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 7591
  - RFC 9700
---

# Consent and Client Registration

> [!info]+ Key idea
>
> Client registration gives an application an identity and a set of approved parameters at the authorization server. Consent is the resource owner's recorded decision to let that application exercise specific permissions. Both are required before a trustworthy token can be issued.

> [!important]+ Registration is a trust anchor
>
> The authorization server should trust only values stored in a registration record. A redirect URI supplied in a request must be compared with a registered value using exact string matching, as required by RFC 9700.

## Introduction

An authorization server cannot issue safe tokens if it does not know who is asking. Client registration answers that question. It creates a record that describes the application, its approved redirect addresses, the grants it may use, and the scopes it may request. Every later protocol check refers back to that record.

Consent answers a different question. It records that the resource owner approved a particular access. Registration happens once during deployment. Consent happens when a user first uses the application, and may be revisited later.

These two topics belong together because they form the decision chain. The registration record says what the client is allowed to ask for. Consent says what the user actually approved. The token reflects the intersection of the two. [[13-Consent-Management]] treats ongoing consent operations in more depth.

## Why registration exists

Without registration, an authorization server would have no way to distinguish a legitimate application from an attacker who chose the same name. It would also have no safe place to send an authorization code. A client could claim any redirect URI and steal codes intended for another application.

Registration solves both problems. The authorization server assigns a client identifier that is unique within its domain. It stores one or more redirect URIs that belong to that client. When a request arrives, the server looks up the identifier and checks the request against the stored record.

Registration also limits grant types. A command-line tool might be allowed to use the device authorization grant but not the client credentials grant. A server-side application might be allowed to use the authorization code grant with a secret. These restrictions reduce the damage if a client is compromised.

## The registration record

A registration record contains several fields. RFC 6749 describes the concept without defining a registration protocol. RFC 7591 defines a dynamic registration protocol with concrete field names.

| Field | Meaning |
|---|---|
| `client_id` | Public identifier assigned by the server |
| `client_secret` | Private credential for a confidential client |
| `redirect_uris` | Approved callback addresses |
| `grant_types` | Grants the client may use |
| `response_types` | Response types the client may request |
| `scope` | Scopes the client may request |
| `token_endpoint_auth_method` | How the client authenticates |
| `client_name` | Human-readable name shown on consent screens |

The record should also include an owner or administrator contact, a registration date, and a policy for rotation. These operational fields are not protocol fields, but they matter for governance.

> [!note]+ Client identifiers are not secrets
>
> A client identifier appears in URLs and browser requests. It is public by design. Treat it as a name, not a credential.

## Client identifiers and secrets

The client identifier is a string assigned by the authorization server. It should be unique and unpredictable enough to avoid collisions. It does not need to be confidential.

A confidential client receives a client secret. RFC 6749 says the secret must be kept confidential. Server-side applications can store it in a secret manager or a protected configuration file. Browser and mobile applications cannot keep a secret, so they are public clients and receive no usable secret.

RFC 9700 requires public clients to use PKCE and requires authorization servers to support it. It also requires mitigation of PKCE downgrade. For confidential clients, stronger authentication methods exist. RFC 8705 defines mutual TLS client authentication, which proves possession of a certificate. A signed client assertion is another option. Both are safer than a shared secret because they do not send a reusable password over the network.

## Redirect URI registration

A redirect URI is the address where the authorization server sends the browser after user approval. Registration must capture the exact string. RFC 9700 requires authorization servers to use exact string matching. Prefix matching, suffix matching, or pattern matching has produced real vulnerabilities.

An attacker who can register a redirect URI such as `https://legitimate.synthetic.example` and then supply `https://legitimate.synthetic.example.evil.synthetic.example` at run time would defeat a prefix check. Exact matching stops that attack. Wildcards should be avoided. A client with many callback addresses should register each one.

Native applications use custom URI schemes or loopback addresses. These require special care because any application on a device may claim a scheme. PKCE is mandatory for these clients.

## Static and dynamic registration

Most deployments use static registration. An administrator or a deployment script creates the client record ahead of time. This gives the organization control over which applications may connect.

RFC 7591 defines dynamic client registration for systems where clients must register automatically. A client posts a JSON document describing itself to a registration endpoint. The authorization server responds with a client identifier and possibly a secret. OpenID Connect Discovery often uses this mechanism.

Dynamic registration is powerful and must be protected. An open registration endpoint lets anyone create a client. Some providers require an initial access token or an administrator approval step. Without such a control, an attacker can register a client with a redirect URI under their control and build a phishing flow.

## Practical example: dynamic registration request

The example below shows a registration request body from RFC 7591. All values are synthetic.

```json
{
  "client_name": "ChartBot Lab Client",
  "redirect_uris": ["https://chartbot.synthetic.example/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "scope": "metrics.read",
  "token_endpoint_auth_method": "none"
}
```

Purpose: register a public client that uses the authorization code grant with PKCE.

Prerequisites: an authorization server that exposes a registration endpoint and permits this registration method. A production server normally requires an initial access token.

Dependencies: none. The body is sent with HTTP POST and a JSON content type.

Explanation: `client_name` appears on the consent screen. `redirect_uris` is an array because a client may have several. `grant_types` limits the client to code and refresh. `response_types` contains only `code`, which excludes token responses in the front channel. `scope` sets the upper bound of permissions. `token_endpoint_auth_method` value `none` marks the client as public, so PKCE is required.

Expected output format: a JSON document containing `client_id` and the echoed registration fields. A confidential client would also receive `client_secret` and an expiry.

Error handling: `invalid_client_metadata` signals a malformed request. `invalid_redirect_uri` signals an unacceptable callback address.

Security considerations: never expose an unrestricted registration endpoint on the public internet. Restrict scopes and grant types to the minimum.

Limitations: this is an illustrative request body, not captured output from a running service.

## What consent means

Consent is the resource owner's approval of a client's request. It is not the same as authentication. Authentication proves who the user is. Consent decides what the client may do. A user can authenticate successfully and still refuse consent.

RFC 6749 requires the authorization server to obtain authorization from the resource owner. It does not dictate the user interface. Implementations display a consent screen that names the client and lists the requested scopes. The user approves or denies.

Consent can be explicit or implicit. Explicit consent displays a decision at the time of authorization. Implicit consent relies on a prior policy decision, such as an administrator approving an application for the whole organization. Both are valid, but an implementation should be clear about which one it uses.

## The consent decision

A good consent decision requires understandable information. The user needs to know who is asking, what access is requested, and what happens if they approve. A screen that lists raw scope strings such as `urn:example:api:readwrite` does not support a meaningful decision.

The authorization server should present the client name from the registration record. It should translate scopes into short descriptions. It should show who is logged in so the user can notice an account mix-up. It should offer a way to deny.

The decision should be scoped. Approving a request for read access must not silently grant write access later. If the client returns with a larger scope set, the authorization server should treat the extra scopes as a new decision. This is the basis of incremental authorization.

> [!warning]+ Do not pre-tick dangerous permissions
>
> A consent screen that pre-approves broad scopes relies on the user clicking through. Microsoft and other providers have changed their consent UX because of attacks that exploited this pattern. Default to the least permission.

## Consent persistence

If a user approved a client yesterday, asking again today is annoying. Authorization servers therefore store a grant record that represents the consent decision. The record links the user, the client, the granted scopes, and a timestamp.

When a new authorization request arrives, the server checks whether the requested scopes are already covered by an existing grant. If they are, it can skip the consent screen. If the request includes new scopes, it asks again for those.

Persistence raises a security question. A grant that lasts forever is convenient but risky. Policies can require re-consent after a period, when the client changes its scope set, or when the user's role changes. A privileged scope should require fresh consent more often than a read-only scope.

## Consent revocation

Users should be able to withdraw consent. A dashboard can list approved applications with their scopes and a remove action. Removing a grant stops new tokens from being issued for that client and user combination.

Existing access tokens may remain valid until expiry. This is why short access token lifetimes matter. A design that combines long-lived access tokens with consent revocation gives a misleading sense of control. Refresh token revocation is more immediate for clients that rely on refresh, because the next refresh attempt fails.

Administrators may also revoke consent for an entire client. This is useful after a compromise. [[25-Token-Revocation]] covers token revocation endpoints.

## Practical example: listing consent grants

The example below shows a Python function that filters a synthetic consent store. It illustrates the data model, not a real provider API.

```python
from datetime import datetime, timezone

GRANTS = [
    {"user": "ada.synthetic", "client": "chartbot-lab", "scopes": ["metrics.read"], "approved": "2026-10-01T09:00:00Z"},
    {"user": "ada.synthetic", "client": "photo-print-lab", "scopes": ["photos.read"], "approved": "2026-11-02T14:30:00Z"},
]

def grants_for(user):
    return [g for g in GRANTS if g["user"] == user]

def covers(grant, requested):
    return set(requested).issubset(set(grant["scopes"]))

for grant in grants_for("ada.synthetic"):
    print(grant["client"], grant["scopes"], "recent" if "2026-11" in grant["approved"] else "older")
```

Purpose: demonstrate how a consent store answers two common questions.

Prerequisites: Python 3. The data is synthetic and stored in memory.

Dependencies: none beyond the Python standard library.

Explanation: `grants_for` filters by user. `covers` checks whether a stored grant includes all requested scopes. The final loop prints a readable summary. A real implementation would load grants from a database and check timestamps using `datetime` rather than a string fragment.

Expected output format: one line per grant with client name, scope list, and a recency label.

Error handling: a missing user yields an empty list. A malformed grant record should be rejected at load time.

Security considerations: never print user identifiers that are real personal data. Do not expose this function through an unauthenticated interface.

Limitations: the example uses a string check for recency to keep it short. Production code should parse the timestamp. It was not executed while writing this note, so no output is claimed.

## Security considerations

The registration record is a trust anchor. Protect it with administrative access control and change logging. A change to a redirect URI can redirect every user's authorization code to a new destination.

Validate registration input. Reject redirect URIs that use plain HTTP in production. Reject wildcards. Reject scope names the server does not recognize. Reject grant types the client is not allowed to use.

Protect the registration endpoint if it is dynamic. Require an initial access token or an approval workflow. Rate limit registration attempts.

Treat consent records as sensitive. They reveal which applications a user uses. Apply the same access controls as other identity data.

## Registration lifecycle

A client record has a lifecycle similar to the identity lifecycle described in [[17-Joiner-Mover-Leaver]]. It is created, reviewed, changed, and retired.

Creation begins with a request from an application owner. The request states the client name, the redirect URIs, the grants, and the scopes. An administrator verifies that the owner is authorized to request them. The authorization server creates the identifier and any credential.

Review happens periodically. The owner confirms that the redirect URIs are still correct and the scopes are still needed. Unused clients should be disabled. A client whose secret may have leaked should be rotated rather than deleted, so that existing grants can be migrated.

Change control matters because a redirect URI update is powerful. A change should require approval and should be logged with the requester and the previous value. An attacker who can silently change a redirect URI can capture codes for every user of that client.

Retirement disables the client and revokes its grants. Refresh tokens issued to it should be revoked. Access tokens expire naturally, which is another reason to keep their lifetimes short.

## Consent UX and attack patterns

Consent screens have been the target of real attacks. Two patterns are worth understanding.

The first is the deceptive name. A malicious client registers a display name that resembles a trusted brand. Users approve because the name looks familiar. Defences include verified publisher information, domain display, and administrator approval for sensitive scopes.

The second is consent fatigue. Users who see frequent prompts learn to approve without reading. Defences include clear descriptions, fewer prompts for low-risk scopes, and fresh prompts for high-risk scopes. A provider may require re-authentication before granting a sensitive permission.

Neither problem is solved by protocol fields alone. User interface design and policy are part of the security boundary. RFC 9700 focuses on protocol requirements, but a deployment must also design the human step carefully.

## Governance questions

An organization should answer the following questions before opening registration.

Who may register a client, and how is that person authenticated? Who approves sensitive scopes? How are redirect URIs verified? How long does a grant last? Who can revoke a client? How are registration changes logged? What happens when an application owner leaves the organization?

Without answers, registration becomes an unmanaged path to token issuance. [[24-Identity-Governance-and-Administration]] discusses governance structures, and [[25-Access-Review-and-Certification]] covers periodic review.

## Registration metadata in depth

RFC 7591 defines a set of metadata fields that a client may send during dynamic registration. Understanding them helps explain what the authorization server stores.

`redirect_uris` is an array of exact callback strings. The server should validate that each URI uses TLS and contains no fragment. A fragment would cause the browser to drop the query parameters that carry the code.

`grant_types` and `response_types` describe which protocol paths the client may use. A client that declares only the `code` response type cannot obtain a token through the front channel. This is a useful restriction because it prevents an accidental fallback to the implicit grant.

`scope` is a space-separated list of permitted scopes. It acts as an upper bound. A client cannot successfully request a scope outside this set. The server should still apply its own policy and may grant less.

`token_endpoint_auth_method` selects how the client authenticates. Value `none` marks a public client that relies on PKCE. Value `client_secret_basic` uses HTTP Basic authentication. RFC 8705 adds a mutual TLS method. The server should reject a method that is inconsistent with the client type.

`jwks_uri` may be supplied when a client uses a signed authentication assertion. The server fetches the client's public keys from that address. This creates a new trust boundary that must be protected by HTTPS.

`client_uri`, `logo_uri`, and `policy_uri` help build a consent screen. The server must treat these as untrusted input. A logo retrieved from a client-supplied address could be used for tracking or could contain misleading content.

## Consent records and audit

A consent record should contain enough information to answer an auditor's questions later. Useful fields include the user identifier, the client identifier, the granted scopes, the approval timestamp, the method of approval, and the authorization request identifier.

The method matters. A consent granted after an interactive screen is different from a consent granted by an administrator policy. An auditor may need to know which one applied to a sensitive scope.

The record should not contain the access token or refresh token. Tokens are transient credentials. Keeping them in a consent store expands the impact of a database compromise.

Audit logs should record consent changes separately from token issuance. A reviewer can then answer two questions independently: who approved an application, and what tokens were issued under that approval. [[29-Identity-Audit-Trails]] describes audit design in the identity domain.

## Common mistakes

One mistake is treating the client name from an authorization request as trustworthy. The name displayed on the consent screen must come from the registration record. A client that can supply its own display name can impersonate another application.

Another mistake is storing the client secret in a mobile application. A secret extracted from an application binary is public. Use a public client with PKCE instead.

A third mistake is skipping consent for a new scope because the user already approved the client. Consent applies to permissions, not just to applications. Each new scope requires a decision.

## Minimal implementation checklist

A small deployment can use the following checklist.

- Register each client with an exact redirect URI and a minimal scope set.
- Decide whether the client is public or confidential, and record the choice.
- For public clients, require S256 PKCE on every authorization request.
- Reject unknown scopes and unregistered grant types.
- Present a consent screen that names the client and explains the scopes.
- Store the grant with user, client, scopes, and approval time.
- Provide a way to revoke a grant and a way to rotate a client secret.
- Log registration changes and consent changes without logging tokens.

This checklist does not replace RFC 9700. It is a reminder of the decisions that must be made before a token is issued.

## Registration security checklist

A deployment should confirm the following points before allowing clients. The registration endpoint is protected by authentication or an initial access token. Redirect URIs are exact and use HTTPS. Scope values are drawn from a known catalogue. Grant types are limited to those the client needs. The client type is recorded and cannot be changed without review. Every registration change is logged with the actor and the previous value.

## Registration records in audits

An auditor may ask for proof that a client was approved. The registration record supplies the client identifier, redirect URI, grant types, scopes, and the date of registration. A change log supplies the history. A deployment that lacks these records cannot demonstrate control over token issuance.

## Client registration and zero trust

A zero trust architecture treats every request as untrusted until it is checked. Client registration is part of that model. The authorization server does not accept a client identifier at face value. It looks up the registration record and evaluates the request against it. A client that cannot produce the expected authentication or PKCE evidence is denied regardless of where the request came from. See [[35-Zero-Trust-Identity-Principles]] for the broader model.

## Full decision chain

It helps to see the entire decision chain in one place. The application owner requests a registration. An administrator approves it. The authorization server stores the client identifier, redirect URIs, grants, and scopes. Later a client sends an authorization request. The server checks it against the registration. The user authenticates and consents. The server records a grant. A code is issued. A token is exchanged. An API validates the token. Each step depends on the one before it.

A failure at the registration stage affects every later step. A wildcard redirect URI registered by mistake makes every code delivery unsafe. A scope that should be restricted to confidential clients but is available to public ones creates privilege escalation. A grant type that should be disabled remains available. These are not minor configuration details. They are the foundation of token security.

A review that starts from the token endpoint and works backwards will always reach registration. That is why this topic appears early in the OAuth 2.0 category.

## Summary

Registration creates the client record that anchors every later check. Exact redirect URI matching and a controlled registration endpoint are essential. Consent records the resource owner's approval and should be understandable, scoped, and revocable. Short access token lifetimes ensure that revocation takes effect quickly.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7591: OAuth 2.0 Dynamic Client Registration Protocol](https://www.rfc-editor.org/rfc/rfc7591) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8705: OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
