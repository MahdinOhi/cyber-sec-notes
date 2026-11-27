---
title: Token Exchange
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - token-exchange
  - rfc-8693
  - delegation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Exchange

> [!info]+ Key idea
>
> Token exchange (RFC 8693) lets a service trade one token for another with a different audience, scope, or subject. It supports delegation chains between services, where each hop receives a narrower token than the one it received.

## 1. Introduction

A frontend service often receives a token addressed to itself and must call a downstream service. Forwarding the original token would give the downstream service a credential for the frontend audience. Token exchange solves this by trading the incoming token for a new one addressed to the downstream service.

RFC 8693 defines a grant type with the URN `urn:ietf:params:oauth:grant-type:token-exchange`. The request includes the token being exchanged, its type, an optional actor token, the requested token type, audience, and scope. The response contains a new access token and optionally a new refresh token.

## 2. Request format

```http
POST /token HTTP/1.1
Host: as.example.test
Authorization: Basic c2VydmljZS1mcm9udGVuZDpzZWNyZXQtZnJvbS1zZWNyZXQtc3RvcmU=
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atoken-exchange
&subject_token=original-access-token
&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aaccess_token
&requested_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aaccess_token
&audience=https%3A%2F%2Fapi.internal.example.test
&scope=read%3Ainventory
```

Explanation: `subject_token` is the token being traded. `subject_token_type` and `requested_token_type` identify token formats. `audience` names the target service. `scope` requests a narrower permission set. The service authenticates with its own client credential.

## 3. Flow

```mermaid
flowchart TD
    A["Client obtains token for frontend"] --> B["Frontend receives request"]
    B --> C["Frontend exchanges token for internal audience"]
    C --> D["AS validates subject token and policy"]
    D --> E["AS issues narrower token"]
    E --> F["Internal service validates new token"]
    F --> G["Response returned through frontend"]
```

The diagram shows the delegation chain. Each hop has its own token, and the downstream token is narrower in audience or scope.

## 4. Security considerations

The authorization server must enforce policy. It must verify the subject token, confirm that the authenticated client is allowed to exchange it, and ensure the requested audience and scope are permitted. A permissive exchange endpoint becomes a token laundering service.

The exchanged token should carry an `act` claim describing the actor that performed the exchange. This preserves accountability. The original subject remains in `sub`.

Token exchange is powerful and should be restricted to registered services. Public clients should not be allowed to exchange arbitrary tokens. Use mTLS or private key JWT for service authentication. See [[22-Client-Authentication]].

## 5. Implementation

```python
import os
import requests

GRANT = "urn:ietf:params:oauth:grant-type:token-exchange"


def exchange(subject_token: str, audience: str, scope: str) -> dict:
    response = requests.post(
        os.environ["OAUTH_TOKEN_ENDPOINT"],
        data={
            "grant_type": GRANT,
            "subject_token": subject_token,
            "subject_token_type": "urn:ietf:params:oauth:token-type:access_token",
            "requested_token_type": "urn:ietf:params:oauth:token-type:access_token",
            "audience": audience,
            "scope": scope,
        },
        auth=(os.environ["SERVICE_CLIENT_ID"], os.environ["SERVICE_CLIENT_SECRET"]),
        timeout=10,
    )
    response.raise_for_status()
    return response.json()
```

Explanation: the service credential comes from environment variables. The audience is an exact URI. Dependencies: Python and requests. This is `NOT_TESTED` here.

## 6. Background and use cases

RFC 8693 was published in 2020 to standardise a pattern that organisations had implemented privately. Three use cases dominate. Audience narrowing issues a token for a downstream API. Delegation records an actor that performed the exchange on behalf of a subject. Federation trades a token from one security domain for a token in another, using trusted issuer configuration.

RFC 9700 does not prohibit token exchange, but it requires that resulting tokens be validated like any other token. A permissive exchange endpoint can undermine audience restriction, so policy enforcement is essential.

## 7. Validation checklist

1. Is exchange restricted to registered service clients?
2. Is the subject token fully validated before exchange?
3. Is the requested audience checked against policy?
4. Is the requested scope a subset of what policy allows?
5. Is an `act` claim present to preserve accountability?
6. Are exchanged tokens short lived?
7. Are exchange events logged without token values?
8. Is sender constraint used where available?
9. Does the downstream service validate issuer and audience?
10. Are federation issuers explicitly configured?

A "no" on items 2, 3, or 9 should block deployment.

## 8. Common mistakes and misconceptions

- Forwarding the original token instead of exchanging it.
- Allowing any client to exchange any token.
- Requesting a broader scope than the subject token carries.
- Treating token exchange as user authentication.
- Omitting audience checks at the downstream service.

## 9. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 7. Response format

A successful exchange returns a JSON body like this:

```json
{
  "access_token": "new-access-token-for-internal-api",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "read:inventory"
}
```

Explanation: `issued_token_type` tells the client what it received. `token_type` describes how to present it. `expires_in` is a relative lifetime in seconds. A response may also contain a refresh token and an `id_token` in profiles that allow it. The client must validate the new token like any other token.

## 8. Token types and URN values

RFC 8693 defines token type identifiers as URNs. Common values are `urn:ietf:params:oauth:token-type:access_token`, `urn:ietf:params:oauth:token-type:refresh_token`, `urn:ietf:params:oauth:token-type:id_token`, and `urn:ietf:params:oauth:token-type:jwt`. Using the correct URN matters because the server uses it to decide how to validate the subject token.

The `subject_token` is the credential being traded. The optional `actor_token` identifies the party performing the exchange on behalf of the subject. The `requested_token_type` names the desired output. A server that ignores these values may apply the wrong validation policy.

## 9. Background and use cases

RFC 8693 was published in 2020 to standardise a pattern that organisations had implemented privately. Three use cases dominate. Audience narrowing issues a token for a downstream API. Delegation records an actor that performed the exchange on behalf of a subject. Federation trades a token from one security domain for a token in another, using trusted issuer configuration.

RFC 9700 does not prohibit token exchange, but it requires that resulting tokens be validated like any other token. A permissive exchange endpoint can undermine audience restriction, so policy enforcement is essential.

## 10. Policy enforcement in detail

The authorization server makes three decisions during an exchange. First, it validates the subject token using the rules for its type. Second, it confirms that the authenticated client may exchange tokens of that type from that issuer. Third, it checks that the requested audience and scope are within policy.

Policy should never allow a client to obtain a token with more privilege than the subject token carries. A frontend with `read:reports` must not exchange it for `write:reports` unless an explicit administrative rule permits it. A client that needs elevated access should use a separate, authorised flow.

Log each exchange with the client identifier, the subject token digest, the requested audience, and the decision. Do not log token values. A spike in denied exchanges may indicate an attacker probing the endpoint.

## 11. Actor and subject claims

An exchanged token should carry the original subject in `sub` and an `act` claim describing the actor. The `act` claim may contain a `sub` field naming the service that performed the exchange. Downstream services can then distinguish a direct call from a delegated call.

This preserves accountability in a chain of services. Without it, every request appears to come from the original user and an investigator cannot tell which service introduced a step. See the audit guidance in `11-Identity-and-Access-Management/IAM-Fundamentals/`.

## 12. Token lifecycle considerations

The original token remains valid until it expires or is revoked. The new token starts its own lifecycle. Both should be short lived where possible. A long-lived exchanged token extends the window in which a stolen credential is useful.

Revocation of the original token does not automatically revoke exchanged tokens unless the authorization server implements family tracking. Document this behaviour. A high-value deployment should keep exchanged tokens short enough that orphaned tokens expire quickly.

## 13. Worked example of a delegation chain

The following lab uses synthetic services and a local authorization server.

Setup: a frontend service holds a token for audience `frontend-api`. An internal service requires audience `inventory-api`.

Step 1: the frontend authenticates with its own client credential and sends a token exchange request with the incoming token as `subject_token` and `audience` set to `inventory-api`.

Step 2: the authorization server validates the subject token, confirms the frontend client is registered for exchange, checks that the requested audience is permitted, and issues a narrower token with `scope=read:inventory`.

Step 3: the internal service validates the new token's signature, issuer, audience, and scope. It also inspects the `act` claim to see which service performed the exchange.

Step 4: an attacker attempts to exchange a token from a different issuer. The server rejects it because the issuer is not in the federation policy.

Record status codes and reason categories only.

## 14. Validation checklist

1. Is exchange restricted to registered service clients?
2. Is the subject token fully validated before exchange?
3. Is the requested audience checked against policy?
4. Is the requested scope a subset of what policy allows?
5. Is an `act` claim present to preserve accountability?
6. Are exchanged tokens short lived?
7. Are exchange events logged without token values?
8. Is sender constraint used where available?
9. Does the downstream service validate issuer and audience?
10. Are federation issuers explicitly configured?

A "no" on items 2, 3, or 9 should block deployment.

## 15. Testing token exchange in a lab

- Exchange a valid token and confirm the new audience.
- Request a broader scope and confirm rejection.
- Request an unpermitted audience and confirm rejection.
- Exchange a token from an untrusted issuer and confirm rejection.
- Attempt exchange as an unregistered client and confirm rejection.
- Confirm the downstream service rejects the original token.
- Confirm logs contain token identifiers rather than values.

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Common mistakes and misconceptions

- Forwarding the original token instead of exchanging it.
- Allowing any client to exchange any token.
- Requesting a broader scope than the subject token carries.
- Treating token exchange as user authentication.
- Omitting audience checks at the downstream service.
- Assuming revocation of the original token revokes the exchanged token.

## 17. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 15. Detailed request construction

A complete exchange request includes the grant type URN, the subject token, its type, the requested type, an audience, and a scope. The client authenticates with its own credential.

```http
POST /token HTTP/1.1
Host: as.example.test
Authorization: Basic c2VydmljZS1mcm9udGVuZDpzZWNyZXQtZnJvbS1zZWNyZXQtc3RvcmU=
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Atoken-exchange
&subject_token=original-access-token
&subject_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aaccess_token
&requested_token_type=urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aaccess_token
&audience=https%3A%2F%2Fapi.internal.example.test
&scope=read%3Ainventory
```

Explanation: the `audience` parameter is an exact URI. The `scope` parameter requests a narrower permission set. The subject token type tells the server how to validate the incoming credential.

A response and its meaning:

```json
{
  "access_token": "new-access-token-for-internal-api",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 600,
  "scope": "read:inventory"
}
```

Explanation: `issued_token_type` names the format received. `expires_in` is a relative lifetime. The new token must be validated by the downstream service like any other token.

## 16. Federation use case

In a federation, a token from one security domain is traded for a token in another. The authorization server must trust the issuing domain and validate the subject token's signature, issuer, and audience. Keep an explicit allow list of trusted issuers.

An attacker who controls an untrusted issuer may try to exchange a self-signed token. The allow list rejects it. A permissive federation policy defeats the purpose of the control.

## 17. Worked example of a delegation chain

The following lab uses synthetic services and a local authorization server.

Setup: a frontend service holds a token for audience `frontend-api`. An internal service requires audience `inventory-api`.

Step 1: the frontend authenticates with its own client credential and sends a token exchange request with the incoming token as `subject_token` and `audience` set to `inventory-api`.

Step 2: the authorization server validates the subject token, confirms the frontend client is registered for exchange, checks that the requested audience is permitted, and issues a narrower token with `scope=read:inventory`.

Step 3: the internal service validates the new token's signature, issuer, audience, and scope. It also inspects the `act` claim to see which service performed the exchange.

Step 4: an attacker attempts to exchange a token from a different issuer. The server rejects it because the issuer is not in the federation policy.

Record status codes and reason categories only.

## 18. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 15. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Valid exchange | New token with requested audience | Baseline works |
| Broader scope requested | Rejected | Policy missing |
| Unpermitted audience | Rejected | Audience policy missing |
| Untrusted issuer subject token | Rejected | Federation allow list missing |
| Unregistered client | Rejected | Client restriction missing |
| Original token at downstream API | Rejected | Audience check working |
| `act` claim present | Yes | Accountability missing |

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Case study: privilege laundering

A frontend service with `read:reports` asks to exchange its token for one with `write:reports` at the admin API. A permissive authorization server approves it. The frontend now has write access it was never granted. The fix is a policy that limits the requested scope to a subset of the subject token's scope unless an explicit administrative rule applies.

## 17. Case study: federation with an untrusted issuer

A client accepts a subject token whose issuer is not in the federation allow list. The server validates the token against its own key and issues a token for an internal API. The fix is to check the issuer against an explicit allow list before any exchange occurs. An attacker who controls an external provider must not be able to mint tokens for internal services.

## 18. Case study: lost accountability

A chain of three services exchanges tokens at each hop. Every downstream service sees the original user in `sub` and cannot tell which service called it. During an incident, investigators cannot reconstruct the path. The fix is to include an `act` claim describing the actor at each exchange, and to log exchange events with client identifiers and token digests.

## 19. Operational playbook

Keep exchanged tokens short lived. Revocation of the original token does not necessarily revoke exchanged tokens unless the server tracks families; document the behaviour. Monitor denied exchange rates by client. A spike may indicate an attacker probing for a permissive path.

Use mTLS or private key JWT when services exchange tokens. See [[22-Client-Authentication]]. A client secret in a configuration file is a weaker choice for a service that can mint delegated credentials.

## 20. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 20. Threat model and residual risk

Spoofing: a client may impersonate another service during exchange. Client authentication and registration binding prevent it. Tampering: an attacker may alter the requested audience or scope in transit. TLS and policy checks prevent it. Repudiation: log exchange events with client identifiers and token digests. Information disclosure: the subject token is sent to the token endpoint over TLS; do not log it. Denial of service: rate limit the exchange endpoint. Elevation of privilege: the primary risk. Policy must cap the requested scope and audience.

Residual risk: an exchanged token is a new credential. If it is long-lived, a leak has a long window. If the original token is revoked, the exchanged token may remain valid. Document both behaviours and keep exchanged tokens short.

## 21. Detailed policy example

A policy engine for exchange can use three rules. First, the subject token issuer must be in the trusted list. Second, the authenticated client must be registered for this issuer and token type. Third, the requested audience and scope must be a subset of the client's allowed set and of the subject token's grant.

```json
{
  "client_id": "frontend-service",
  "allowed_subject_issuers": ["https://as.example.test"],
  "allowed_targets": ["https://api.internal.example.test"],
  "max_scope": ["read:inventory"],
  "require_act_claim": true,
  "max_lifetime_seconds": 600
}
```

Explanation: the policy is explicit and reviewable. A request outside it is denied. Avoid implicit rules that a future configuration change could widen accidentally.

## 22. Practice questions with answers

Question one: why not forward the original token to the downstream service? Answer: the token's audience names the frontend service. A downstream service that accepts it cannot tell who the intended recipient was. Forwarding breaks audience restriction. Exchange the token for one addressed to the downstream service.

Question two: what policy checks must an exchange endpoint perform? Answer: validate the subject token, confirm the authenticated client is allowed to exchange tokens of that type from that issuer, and cap the requested audience and scope at what policy permits.

Question three: what is the `act` claim for? Answer: it records the actor that performed the exchange. Without it, every downstream request appears to come from the original user and an investigator cannot reconstruct the service chain.

Question four: does revoking the original token revoke exchanged tokens? Answer: not necessarily. It depends on whether the authorization server tracks families across exchanges. Document the behaviour and keep exchanged tokens short lived so orphaned tokens expire quickly.

## 23. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 24. Final review checklist

1. Restrict exchange to registered service clients with strong authentication.
2. Validate the subject token fully before any exchange.
3. Confirm the subject issuer is in the trusted allow list.
4. Cap the requested audience at the client's permitted targets.
5. Cap the requested scope at a subset of the subject grant and policy.
6. Include an `act` claim naming the actor at each hop.
7. Keep exchanged tokens short lived.
8. Validate issuer, audience, and expiry at the downstream service.
9. Log exchange events with client identifiers and token digests.
10. Rate limit the endpoint and alert on denied exchange spikes.
11. Document whether revocation of the original token revokes exchanged tokens.
12. Use mTLS or private key JWT for service authentication where possible.

A failure on items 2, 4, or 8 should block deployment.

## 25. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 28. Additional case study: service mesh delegation

A service mesh deploys twenty microservices. Each service receives a token addressed to itself and calls three downstream services. Without exchange, every downstream service would have to accept a token addressed to a different service. The team configures token exchange at each hop, issuing a token with the downstream audience and a scope limited to the call being made. Each exchanged token carries an `act` claim listing the calling service, so the audit team can reconstruct a request path from the chain of claims.

The authorization server enforces a policy file that maps each service to its permitted target audiences and scopes. A service that requests an audience outside its list is denied and the event is logged. Reviewing this file is part of the quarterly access review.

## 29. Summary

Token exchange issues a new token with a different audience or scope for a downstream service. Restrict it to registered services, enforce policy on audience and scope, preserve actor information, and validate the new token at its destination.

## 30. Closing note on policy ownership

Token exchange is a privilege-bearing operation. The policy file that governs it should have a named owner and a review date. A change to permitted audiences or scopes is an access change and should follow the organisation's access-request process. Log every policy change with the author, the reason, and the diff. An unowned policy file becomes a permanent source of excessive access.

## 31. Final note

Treat the exchange endpoint as a privileged operation in the threat model. It takes a valid credential and produces another one, so a policy mistake has the same impact as an issuance mistake. Review the policy with the same care as client registration.

## References

- [RFC 8693 — OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 8705 — Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
