---
title: Legacy Grant Types and Status
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - legacy
  - deprecation
  - rfc-9700
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 9700
  - RFC 6749
  - RFC 7636
---

# Legacy Grant Types and Status

> [!info]+ Key idea
>
> RFC 6749 defined four grants, but security guidance has changed. RFC 9700 states that the implicit grant SHOULD NOT be used and that the resource owner password credentials grant MUST NOT be used. Current designs use authorization code with PKCE, client credentials, device authorization, or refresh tokens.

> [!warning]+ Old tutorials are not current guidance
>
> Many examples still show token responses in browser redirects or ask the client to collect a password. Treat those patterns as legacy. Apply RFC 9700 to any new design.

## Introduction

OAuth 2.0 was published in 2012. At that time, browser applications had fewer options and the implicit grant seemed like a practical answer. The resource owner password credentials grant seemed useful for clients that already had a login form.

Experience changed the assessment. Both patterns expose credentials or tokens in ways that attackers exploit. PKCE was extended from native applications to all public clients. The security best current practice was consolidated in RFC 9700, published in January 2025 as BCP 240.

This note records the current status of each grant and explains why the legacy grants were retired. It also gives migration paths. [[06-Grant-and-Delegated-Authorization]] introduces grants as a concept.

## Status table

| Grant | RFC 6749 section | Current status | Replacement |
|---|---|---|---|
| Authorization code with PKCE | 4.1 | Recommended | None needed |
| Authorization code without PKCE | 4.1 | Not acceptable for public clients | Add S256 PKCE |
| Implicit | 4.2 | SHOULD NOT be used | Authorization code with PKCE |
| Resource owner password credentials | 4.3 | MUST NOT be used | Authorization code with PKCE or device grant |
| Client credentials | 4.4 | Recommended for machines | None needed |
| Device authorization | RFC 8628 | Recommended for limited input | None needed |
| Refresh token | 6 | Recommended with constraints | None needed |

The table is a summary. The normative language is in RFC 9700.

## The implicit grant

The implicit grant used a response type of `token`. After the user approved, the authorization server redirected the browser with an access token in the URI fragment. The client read the fragment with script. No token endpoint call was needed.

The design had several weaknesses. The token travelled through the front channel, where it could be captured by script on the page, stored in browser history, or leaked through logs. The client could not authenticate at the token endpoint because there was no token endpoint step. There was no refresh token, so the token had to be long-lived or the user had to sign in again.

RFC 9700 states that the implicit grant SHOULD NOT be used. A browser application should use authorization code with PKCE. That flow keeps the token on the back channel and gives the client a way to prove it started the request.

A related legacy pattern is the hybrid flow from OpenID Connect, which returns a code and an ID token through the front channel. It also carries exposure concerns. See [[16-Hybrid-Flow]] for the OIDC treatment.

## The resource owner password credentials grant

The ROPC grant used a `password` grant type. The client collected a username and password from the user and sent them to the token endpoint. The authorization server returned an access token.

The pattern defeats the purpose of OAuth 2.0. The client sees the user's full credential. It can store it, reuse it, or leak it. Modern authentication methods also break. A client that collects a password cannot perform a multi-factor prompt or a passkey ceremony.

RFC 9700 states that the ROPC grant MUST NOT be used. This is a prohibition, not a recommendation.

A legacy client that depends on ROPC should move to authorization code with PKCE. A desktop or mobile application can use a loopback redirect or a registered custom scheme. A device with limited input can use the device authorization grant.

## Authorization code without PKCE

The base authorization code grant remains valid, but it is no longer sufficient for public clients. An attacker who observes the code can redeem it when the client has no secret.

RFC 9700 requires public clients to use PKCE, requires authorization servers to support it, and requires mitigation of downgrade attempts. It also recommends PKCE for confidential clients. The only permitted method is S256.

An authorization server that accepts a code request without a challenge from a public client is out of step with current guidance. A client that sends a challenge but omits the verifier at the token endpoint will receive `invalid_grant`.

## Why the guidance changed

Three technical changes drove the deprecations.

First, browsers became richer. A single-page application can call a token endpoint with `fetch`, so the implicit grant is no longer necessary.

Second, token interception became better understood. Browser history, referrer headers, extension script, and proxy logs all expose front-channel values. Keeping tokens off the front channel is now a firm rule.

Third, phishing-resistant authentication became practical. Passkeys and hardware keys need an interactive ceremony. A client that collects a password cannot support them. ROPC therefore blocks modern authentication.

## Migrating a legacy client

A migration follows a predictable path.

1. Inventory clients and record which grant each one uses. Logs at the token endpoint contain the grant type.
2. Classify each client as public or confidential.
3. For an implicit client, add PKCE and switch to the code response type. Update the redirect handler to exchange a code.
4. For an ROPC client, add an interactive authorization step. Remove password handling from the client code.
5. Register exact redirect URIs and narrow scopes.
6. Test in an isolated lab with synthetic identities before changing production configuration.
7. Disable the old grant for the client once migration succeeds.

A migration should not leave both paths enabled indefinitely. A client that can fall back to the legacy path will eventually do so.

## Detecting legacy usage

The following Python example scans synthetic log records for legacy grant usage.

```python
RECORDS = [
    {"client": "chartbot-lab", "grant_type": "authorization_code", "pkce": True},
    {"client": "old-desktop", "grant_type": "password", "pkce": False},
    {"client": "old-browser", "grant_type": "implicit", "pkce": False},
]

def find_legacy(records):
    findings = []
    for record in records:
        grant = record["grant_type"]
        if grant == "password":
            findings.append((record["client"], "ROPC must not be used"))
        elif grant == "implicit" or grant == "token":
            findings.append((record["client"], "implicit should not be used"))
        elif grant == "authorization_code" and not record.get("pkce"):
            findings.append((record["client"], "code without PKCE"))
    return findings

for client, reason in find_legacy(RECORDS):
    print(client, reason)
```

Purpose: identify clients that need migration.

Prerequisites: Python 3. Records are synthetic.

Dependencies: none.

Explanation: the function classifies each record and returns findings. The final loop prints them. A real implementation would read structured logs and would need to infer PKCE from request parameters.

Expected output format: one line per finding with client name and reason.

Error handling: a missing grant type should be reported as unknown rather than ignored.

Security considerations: logs must not contain tokens or secrets. Grant type and client identifier are sufficient.

Limitations: real log formats vary. It was not executed while writing this note, so no output is claimed.

## Timeline of security guidance

The base framework appeared in 2012. Native application guidance in RFC 8252 recommended PKCE for mobile clients. Later best practice extended that recommendation to all public clients. RFC 9700, published in January 2025, consolidated the rules as BCP 240.

This timeline explains why older material disagrees with current guidance. A document that calls the implicit grant acceptable may have been accurate when written. It is not accurate now.

## Common mistakes

A frequent mistake is keeping a legacy grant enabled for a single client because migration is hard. Another is treating PKCE as optional for a confidential client. A third is confusing the implicit grant with the authorization code grant because both involve a browser redirect.

A fourth mistake is assuming that a password grant is safe because the connection uses TLS. TLS protects transport. It does not stop the client from learning the password.

## Detailed implicit weaknesses

The implicit grant returned an access token in a URI fragment. The browser never sent the fragment to the server, so client script had to read it. That requirement created several problems.

Any script running on the callback page could read the token. A third-party analytics library or a compromised dependency could exfiltrate it. The token was also visible in browser history and could appear in referrer headers when the page loaded external resources.

The grant had no token endpoint exchange. The authorization server could not authenticate the client at that point. An attacker who registered a client with a similar name could receive tokens intended for another application if redirect validation was weak.

No refresh token was issued. To keep the application working, providers made implicit access tokens long-lived. A long-lived token in a browser is a valuable target.

These weaknesses are why RFC 9700 states that the implicit grant SHOULD NOT be used. The replacement is authorization code with PKCE, which keeps tokens off the front channel.

## Detailed ROPC weaknesses

The ROPC grant moved password collection into the client. That single design choice broke several security properties.

The client could store the password. A mobile application might write it to a file. A desktop tool might keep it in memory for the session. Either behaviour expands the places where a credential exists.

Multi-factor authentication became impossible. A password alone cannot satisfy a push prompt or a hardware key. A client that collects a password must either bypass multi-factor authentication or ask the user to enter a one-time code, which recreates a phishing target.

Password policy changes at the authorization server were hidden from the client. A client could not display a meaningful error when the user's account was locked or required a reset.

Credential stuffing moved to the token endpoint. Without user interaction, an attacker could try many passwords directly.

RFC 9700 states that this grant MUST NOT be used. The word MUST NOT leaves no room for a risk-based exception.

## A migration case study

Consider a synthetic organization with a legacy desktop client using ROPC. The client asks for a username and password and posts them to the token endpoint.

The migration team first registers a new client with a loopback redirect URI. The client opens the system browser to the authorization endpoint with S256 PKCE. The user authenticates at the authorization server. The browser redirects to the loopback address. The client exchanges the code with its verifier.

The team keeps the old client registered but disables the password grant for it. Users are prompted to update. After a month, logs show no remaining password grant requests. The old registration is retired.

Throughout the migration, logs record grant type and client identifier. No passwords or tokens appear in logs. The team tests each step in an isolated lab with synthetic identities.

## Compliance and audit framing

An auditor may ask which grants an organization permits. The answer should come from authorization server configuration, not from documentation. A token endpoint that accepts ROPC is non-compliant with RFC 9700 regardless of what a policy document says.

An audit should also check that PKCE is enforced for public clients and that the plain method is rejected. A server that advertises S256 but accepts plain is vulnerable.

Findings should be ranked. A permissive ROPC endpoint is critical. A confidential client that omits PKCE is a lower but still real issue.

## Testing for legacy usage

A test plan should confirm the following behaviours in a lab.

- A password grant request is rejected.
- An implicit response type is rejected.
- A code request with `code_challenge_method=plain` is rejected.
- A public client code request without a challenge is rejected.
- A confidential client can still use code with PKCE.
- A device authorization request succeeds.

Run these checks against a local authorization server. Do not probe a real provider without written permission.

## Review questions

1. Why was the implicit grant deprecated?
2. What does RFC 9700 say about ROPC?
3. Why does ROPC break multi-factor authentication?
4. What is the first step in migrating a legacy client?
5. Which grant checks should an audit perform?

## Synthetic case study: retiring two legacy clients

A synthetic organization has two legacy clients. The first is a browser application that uses the implicit grant. The second is a desktop application that uses ROPC.

The team begins with an inventory. Token endpoint logs show the grant type for each client. They confirm that no other applications use the legacy paths.

For the browser application, the team adds an authorization code callback handler with S256 PKCE. The response type changes from `token` to `code`. The callback exchanges the code at the token endpoint. The access token now arrives on the back channel. The team shortens the token lifetime and adds a rotated refresh token.

For the desktop application, the team registers a loopback redirect URI. The application opens the system browser instead of showing its own login form. The authorization server performs authentication, including multi-factor prompts. The application receives a code and redeems it with PKCE. Password handling is removed from the client code.

Both clients are tested in an isolated lab with synthetic identities. The team verifies that codes are single-use, that PKCE is enforced, and that redirect URIs match exactly. Only then are the old paths disabled.

After two weeks, logs show no legacy grant requests. The old registrations are retired. The organization can now demonstrate that its token endpoint rejects both deprecated grants.

## Security analysis with STRIDE

Spoofing. A legacy implicit client can be impersonated because it has no client authentication. The replacement uses PKCE and a registered redirect URI.

Tampering. A ROPC client sends a password that an attacker may intercept if TLS is misconfigured. The replacement keeps credentials at the authorization server.

Repudiation. Legacy clients often log little. The migration adds structured event logging with request identifiers.

Information disclosure. An implicit token in a fragment may leak through history and script. The replacement keeps tokens off the front channel.

Denial of service. A ROPC endpoint is a password-guessing target. Removing it removes that attack surface.

Elevation of privilege. A legacy client with a broad token can act beyond its purpose. The migration introduces narrow scopes and audiences.

## Operational runbook

Inventory legacy grants from token endpoint logs. Record client identifiers and owners. Do not discover the situation during an incident.

Communicate the migration to application owners early. Provide a lab authorization server and test clients.

Enable the new path first. Verify it with negative tests. Disable the old path only after logs are clean.

Update monitoring to alert on any legacy grant request. A request after retirement indicates a missed client or an attack.

## Review questions

1. How should an organization discover legacy grant usage?
2. Why should the new path be enabled before the old one is disabled?
3. Which STRIDE category applies to a leaked implicit token?
4. Why does removing ROPC reduce denial-of-service risk?
5. What should an alert on a legacy grant request mean?

## Comparison of replacement grants

A legacy implicit client should move to authorization code with PKCE. The user experience stays similar. The browser still redirects, but the redirect carries a code instead of a token. The client exchanges the code on the back channel.

A legacy ROPC client has two destinations. If it has a browser or a loopback option, use authorization code with PKCE. If it has limited input, use the device authorization grant. Both keep the password at the authorization server.

A legacy client that used a long-lived implicit token may need refresh tokens during migration. A rotated refresh token gives silent renewal without the exposure of a long-lived front-channel token.

## Verifying the retirement

After disabling a legacy grant, a team should verify the change with a lab request. A password grant request must return an error. An implicit response type must be rejected. The test uses synthetic values and a local authorization server.

Production logs should then be monitored for a defined period. A legacy grant request after retirement means either a client was missed or an attacker is probing. Both require investigation.

Documentation should be updated at the same time. A developer portal that still shows implicit examples will produce new legacy clients. The documentation should show authorization code with PKCE as the only browser pattern.

## Review questions

1. What does an implicit client receive after migration?
2. Which two grants can replace ROPC?
3. Why might a migrated client need a rotated refresh token?
4. How should a team verify retirement?
5. Why must documentation be updated during migration?

## Returning to first principles

Both legacy grants broke a core rule of OAuth 2.0. The resource owner's credential must stay at the authorization server. The implicit grant exposed a directly usable token on the front channel. ROPC gave the client the user's password. Both therefore weakened the delegation boundary.

The replacements restore the rule. Authorization code with PKCE keeps tokens on the back channel and binds the code to the client. Client credentials avoids a user entirely. Device authorization moves credential entry to a trusted device. Refresh with rotation keeps renewal safe.

A reader who remembers the rule can evaluate new proposals. A design that puts a token or a password in a browser redirect is wrong. A design that asks a third-party client to collect a password is wrong. The specific RFC language follows from that principle.

## Relationship to OpenID Connect

OpenID Connect defines its own implicit and hybrid flows. They share the front-channel exposure concerns of the OAuth implicit grant. Modern OpenID Connect clients should use the authorization code flow with PKCE. [[17-Implicit-Flow-Legacy-Status]] covers the OIDC side of the same retirement.

## Checklist for a legacy-free deployment

A deployment should confirm the following points. The token endpoint rejects the password grant. The authorization endpoint rejects the token response type. PKCE is required for public clients. Plain PKCE is rejected. Legacy grants are disabled at the authorization server. Logs contain no legacy grant requests. Documentation shows only current patterns. Developer training covers the reasons. Alerts fire if a legacy request appears.

A deployment that passes this checklist can answer an auditor with configuration evidence rather than a policy statement. That is a much stronger position during review.

## Common questions

Is the implicit grant still valid in old standards? RFC 6749 defines it, but RFC 9700 states it SHOULD NOT be used. Current guidance supersedes older practice.

Is ROPC ever acceptable? No. RFC 9700 states it MUST NOT be used. A legacy dependency is a migration task, not an exception.

Can a client use both code with PKCE and a legacy grant during migration? Yes, temporarily. The legacy path must be disabled after migration is confirmed.

Does this guidance apply to OpenID Connect? Yes. Modern OIDC clients use authorization code with PKCE. Legacy OIDC implicit and hybrid flows have the same front-channel concerns.

These answers help readers apply the guidance across related protocols.

## Reviewing a legacy-free deployment

An auditor should be able to obtain the token endpoint configuration, the authorization endpoint configuration, the client inventory, and a sample of logs showing grant types. The configuration should show that password and token response types are disabled. The inventory should show that no client depends on them. The logs should show no legacy requests during the review period.

A useful test is to send a password grant request and an implicit response type request to a lab endpoint and confirm rejection. A second test is to confirm that a public client code request without PKCE is rejected.

## Final perspective

RFC 9700 did not change OAuth 2.0 arbitrarily. It removed two shortcuts that broke delegation. A client that sees a password is not a delegate. A token in a browser redirect is not protected. The current grants restore the boundary between the user's credential and the application. A reader who understands that reasoning can spot old patterns quickly and replace them with confidence.

## Summary

Implicit and ROPC are legacy grants. RFC 9700 states that implicit SHOULD NOT be used and ROPC MUST NOT be used. Authorization code without PKCE is not acceptable for public clients. Migrate to authorization code with S256 PKCE, client credentials, device authorization, or refresh tokens with rotation.

## References

- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
- [RFC 8628: OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628) — IETF. Accessed 2026-11-27.
- [RFC 6749 Section 10: Security Considerations](https://www.rfc-editor.org/rfc/rfc6749#section-10) — IETF. Accessed 2026-11-27.
