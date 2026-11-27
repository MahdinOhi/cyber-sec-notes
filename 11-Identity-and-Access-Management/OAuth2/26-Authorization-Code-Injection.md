---
title: Authorization Code Injection
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - code-injection
  - csrf
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authorization Code Injection

> [!info]+ Key idea
>
> Code injection is the act of delivering an authorization code that the attacker obtained into a victim's client session. The client then exchanges the attacker's code and binds the attacker's identity or privileges to the victim. Exact redirect URI matching, state, PKCE, and issuer identification each break a different step of this attack.

## 1. Introduction

An authorization code is a one-time credential. It is created by an authorization server after the user authenticates, and it is meant to travel from that server through the user's browser to the client that requested it. The client then exchanges it at the token endpoint for an access token.

Code injection attacks abuse the browser leg of this journey. The attacker does not need to read the victim's code. Instead, the attacker obtains a code of their own and causes the victim's browser to deliver it to the victim's client. If the client has no way to tell that the response did not belong to the transaction it started, it exchanges the code and creates a session under the attacker's identity.

This is distinct from code interception. In interception, the attacker steals the victim's code and exchanges it themselves. PKCE is the main defence. In injection, the attacker supplies their own code to the victim. State and exact redirect URI matching are the main defences. The two attacks are often combined, and RFC 9700 recommends all of the controls together.

> [!warning]+ OAuth 2.0 is authorization, not authentication
>
> A code injection that results in login CSRF can make a victim believe they are authenticated as themselves when they are not. OpenID Connect adds an ID token and a `nonce` value to bind the authentication event. See the OpenID Connect notes in `11-Identity-and-Access-Management/OpenID-Connect/`.

## 2. Attack prerequisites

For a successful injection, the attacker needs three things.

First, the attacker needs a code from the same authorization server, issued to the same client, and valid for the same redirect URI. The attacker can obtain one by starting their own authorization flow with that client. This is usually easy; authorization endpoints are public and clients are registered publicly.

Second, the attacker needs a way to make the victim's browser visit the callback URL with that code. A link in a message, an image tag, or a script on a page the victim visits can all cause a GET request. No user interaction may be required.

Third, the client must accept the response without verifying that it started the transaction. If the client checks state, the injected code arrives with the attacker's state value, which will not match the victim's stored value. If the client requires a PKCE verifier, the attacker does not possess the verifier created for the attacker's own flow, so the exchange fails.

```mermaid
sequenceDiagram
    participant A as Attacker browser
    participant S as Authorization server
    participant V as Victim browser
    participant C as Victim client

    A->>S: Start authorization flow with state and PKCE
    S->>A: Authorization code for attacker account
    A->>V: Induce visit to callback with attacker code
    V->>C: GET callback with code and attacker state
    C->>C: Compare state with victim session state
    C->>V: Reject response and issue no token
```

The diagram shows the point of failure. The attacker can supply a code and a state value, but cannot supply the state value stored in the victim's session. The client rejects before any token request.

## 3. Variants

### 3.1 Injection into a different client

An attacker registers a malicious client at the same authorization server and obtains a code for it. The attacker then sends that code to a victim client's callback. If the authorization server does not bind codes to client identifiers, or if the victim client does not authenticate at the token endpoint, the exchange may succeed. Public clients rely on PKCE instead; an attacker's code was created with a verifier the attacker holds, not the victim's verifier.

### 3.2 Injection into a different authorization server

When a client talks to several authorization servers, an attacker can obtain a code from server A and deliver it to the client's callback that handles server B. If the client does not check which server issued the response, it may send the code and its PKCE verifier to server A, or send a token request to the wrong endpoint. This is a mix-up attack, covered in [[27-Mix-Up-Attacks]].

### 3.3 Injection through an open redirector

If the authorization server accepts a redirect URI that points to a forwarding page on the client's domain, the code can be delivered to an attacker-controlled destination. Exact redirect URI matching removes this path. See [[21-Redirect-URI-Validation]] and [[28-CSRF-and-Open-Redirectors]].

## 4. Mitigations

### 4.1 Exact redirect URI matching

The authorization server must compare the requested redirect URI with a registered value using exact string equality. This prevents the attacker from naming a destination they control. It is the first control because it stops the code from leaving the intended path.

### 4.2 State

The client generates a random state value before the request, stores it in the session, and compares it on the callback. An attacker who injects a code cannot also inject the victim's state. See [[20-State-Parameter]].

### 4.3 PKCE

PKCE binds the code to the client instance that created the challenge. When the attacker injects their own code, the victim client holds a verifier for a different transaction. The token endpoint rejects the exchange. See [[15-PKCE]].

### 4.4 Issuer identification

RFC 9207 defines an `iss` parameter in successful authorization responses. A client that talks to several authorization servers checks that the response came from the expected one. See [[23-Token-Audience-and-Issuer]].

### 4.5 Single-use codes and short lifetimes

An authorization code must be single use and short lived, typically around ten minutes. A server that accepts the same code twice makes replay and injection easier. RFC 9700 reinforces the single-use requirement.

## 5. Security analysis

| Defence | Injection path it blocks | What it does not block |
|---|---|---|
| Exact redirect matching | Delivery to attacker-controlled URL | Injection into the legitimate callback |
| State | Response from a transaction the browser did not start | Code interception by a network attacker |
| PKCE | Exchange by a party without the verifier | Login CSRF if the client skips state |
| Issuer identification | Response from the wrong authorization server | Injection from the expected server |
| Client authentication | Token request by an impersonating client | Injection into a trusted client session |

No single control is sufficient. A client that implements PKCE but skips state is still vulnerable to login CSRF, because the attacker's code may be exchanged by a client that has a verifier only if the attacker started the flow with that same client and the verifier is guessed. In practice the verifier is unguessable, so PKCE often stops injection as a side effect. Relying on that side effect is fragile: a server that skips PKCE for confidential clients, or that accepts the `plain` method, reopens the attack.

## 6. Practical implementation

### 6.1 Django callback with all checks

```python
import os
import secrets
from django.http import HttpResponseBadRequest
from authlib.integrations.django_client import OAuth

oauth = OAuth()
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
    client_kwargs={"scope": "openid profile read:profile"},
)


def callback(request):
    expected = request.session.pop("oauth_state", None)
    received = request.GET.get("state")
    if not expected or not received or not secrets.compare_digest(expected, received):
        return HttpResponseBadRequest("Invalid state")
    iss = request.GET.get("iss")
    if iss and iss != os.environ["OAUTH_ISSUER"]:
        return HttpResponseBadRequest("Unexpected issuer")
    token = oauth.lab_as.authorize_access_token(request)
    request.session["token"] = token
    return HttpResponse("Authorization complete")
```

Explanation: state is checked before any token request. The issuer parameter is checked when present, and a missing value is tolerated only for servers that do not support RFC 9207. Authlib performs the PKCE exchange using the verifier stored at request time. All configuration comes from environment variables.

Prerequisites: Python 3.10+, Django 5.x, Authlib 1.x, and a registered client. Install with `pip install django authlib`. Set secure session cookies in Django settings. This code is `NOT_TESTED` here.

### 6.2 Checking code binding at the server

A maintained authorization server binds each code to a client identifier, exact redirect URI, challenge, and expiry. A reviewer can inspect the configuration rather than writing code. The key fields in a code record are:

```json
{
  "code_hash": "digest-of-code",
  "client_id": "lab-web-client",
  "redirect_uri": "https://app.example.test/oauth/callback",
  "code_challenge": "E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM",
  "code_challenge_method": "S256",
  "expires_at": "2026-11-27T10:15:00Z",
  "used": false
}
```

Explanation: the server stores a hash, not the raw code. On exchange it verifies the client identity, exact redirect URI, challenge, expiry, and unused status in one atomic operation. A code that fails any check is rejected and, where appropriate, the whole transaction is invalidated.

## 7. Advanced considerations

### 7.1 Downgrade attacks on PKCE

An attacker may try to force the `plain` method so that a challenge equals the verifier. RFC 9700 requires authorization servers to support PKCE and to mitigate downgrade. Configure clients to use S256 only and reject `plain` at the server for clients capable of S256. See [[15-PKCE]].

### 7.2 Code injection and consent

If an attacker injects a code for a client with a scope the victim did not approve, the victim's client may store a token with unexpected privileges. Scope validation at the resource server limits the damage. Scope is not a binding control for injection; state and PKCE are.

### 7.3 Detection

Monitor callback endpoints for requests where state is missing or does not match a pending transaction. These are failed injection attempts. Alert when the rate rises. On the authorization server, monitor token endpoint requests where the redirect URI differs from the one in the code record; these are failed exchanges.

### 7.4 Relationship to CSRF

Code injection is a form of cross-site request forgery against the client's callback. The general CSRF problem is described in [[28-CSRF-and-Open-Redirectors]]. The specific defence is state. The specific OAuth defence for code theft is PKCE.

## 8. Common mistakes and misconceptions

- Treating a successful token exchange as proof that the user consented in this browser.
- Skipping state because PKCE is present.
- Accepting a callback where state is absent.
- Allowing the authorization server to choose a redirect URI from a wildcard registration.
- Ignoring the `iss` parameter in multi-provider clients.
- Reusing one state value for many transactions.
- Assuming an authorization code is confidential because it is delivered over HTTPS.

## 9. Summary

Authorization code injection delivers an attacker's code into a victim's session. It leads to login CSRF and privilege confusion. Exact redirect URI matching, state, PKCE, issuer identification, and single-use codes each close one step of the attack. Implement all of them, validate state before exchange, and monitor failed callbacks for signs of probing.

## 10. Background: how the attack was discovered

Early OAuth guidance focused on protecting the authorization code from network attackers. TLS protected the channel, and the code was short lived, so many developers assumed it was safe. Researchers later showed that the browser round trip allowed a different class of attack: the attacker did not observe the code, but supplied one.

The key insight is that a callback endpoint is a public URL. Anyone can cause a browser to request it. If the endpoint's only check is that the code looks valid, it will accept a code from any transaction. The fix required clients to remember more about the transaction they started. State was already recommended in RFC 6749 for CSRF, and PKCE was added in RFC 7636 originally for public clients. RFC 9700 (BCP 240, January 2025) made both part of the expected baseline and added issuer identification.

> [!important]+ Current baseline
>
> A modern authorization code client uses exact redirect URI configuration, random single-use state, PKCE with S256, client authentication for confidential clients, and issuer checks. Omitting any one of these creates a known path to code injection or a related attack.

## 11. Worked injection walkthrough in a lab

Use only synthetic accounts and an isolated authorization server.

Setup: a web client registers the callback `https://app.example.test/oauth/callback`. It uses state and PKCE correctly in the baseline configuration.

Step 1: the attacker signs in as their own synthetic user and starts a flow with the same client. The attacker records the callback URL containing a code and the attacker's state value.

Step 2: in a second browser profile that represents the victim, the attacker visits the recorded callback URL. If the victim profile has no matching state, the client rejects the request. This is the expected result with state enabled.

Step 3: temporarily disable the state check in the lab client and repeat. The client exchanges the attacker's code and creates a session under the attacker's identity. This demonstrates the vulnerability without touching a real system.

Step 4: restore state, then disable PKCE verification at the server and repeat. If the attacker's code was obtained without a verifier known to the victim client, the exchange fails. This shows PKCE as a second layer.

Step 5: restore all controls. Add an `iss` parameter check and confirm that a callback with an unexpected issuer is rejected.

Record status codes and whether a session was created. Do not record token values. These are `NOT_TESTED` procedures here; related exercises are in [[PKCE-Flow-Lab]].

## 12. Logging and detection

A client that rejects an injected callback should log a security event. Include a timestamp, a hash of the state value, the client identifier, and a coarse network location. Do not include the authorization code. A rising count of state mismatches is an early indicator of automated probing.

The authorization server can log token requests where the code was issued for a different redirect URI or client. These requests fail but are valuable signals. Correlate them with the callback events at the client if the two systems share a correlation identifier.

Do not return detailed error messages to the browser. A generic 400 response avoids giving an attacker a tool for distinguishing missing state from mismatched state. Detailed reasons belong in server logs.

## 13. Validation checklist for reviewers

1. Does the client generate a fresh random state for every authorization request?
2. Is state stored server-side and bound to the browser session?
3. Is state checked and removed before any token request?
4. Is the redirect URI a fixed configured value?
5. Does the client use PKCE with S256?
6. Does a confidential client authenticate at the token endpoint?
7. Does a multi-provider client check `iss` when available?
8. Are codes single use and short lived at the server?
9. Does the server bind each code to client, redirect URI, and challenge?
10. Are failed callbacks logged without token values?
11. Are state values excluded from analytics and referrer-bearing URLs where practical?
12. Is the client free of open redirectors on its callback path?

A "no" on items 2, 3, or 8 should block deployment.

## 14. Relationship to the token lifecycle

Code injection occurs at the transition from authorization code to access token. It is the last point at which the client can verify that the user interaction belonged to the current browser session. After the token is issued, the client and resource server rely on audience, expiry, and sender constraints.

```mermaid
flowchart TD
    A["Authorization request with state and challenge"] --> B["Code issued"]
    B --> C["Callback with code and state"]
    C --> D{"State and issuer match pending transaction"}
    D -->|"No"| E["Reject before token request"]
    D -->|"Yes"| F["Exchange code with verifier and client auth"]
    F --> G["Access token issued"]
    G --> H["API use with audience and scope checks"]
```

The diagram places injection defence before token issuance. Later lifecycle controls cannot repair a token that was issued into the wrong session. See [[11-Token-Lifecycle]] and [[30-RFC-9700-OAuth-Security-BCP]].

## 15. Detection and monitoring

A client that rejects an injected callback should produce a security event. The event should include a timestamp, a hash of the state value, the client identifier, the provider identifier, and a coarse network location. Do not include the authorization code or the raw state value. A rising count of state mismatches is a useful early indicator of automated probing.

The authorization server should log token endpoint requests where the code was issued for a different redirect URI or client identifier. These requests fail, but they show that an attacker is testing injection paths. Correlate client and server events with a shared transaction identifier where the two systems are under the same operational control.

Alert thresholds should be based on the normal rate of user sign-in failures. A single failed callback is routine; a sudden burst from one network range is not. Avoid alerting on every failure, because users abandon login flows and browsers retry requests. Keep the raw events for investigation and alert on statistical change.

## 16. Consent and scope considerations

A successful injection may give the victim's session a token with scopes the victim never approved. The client should treat the scope in the token response as data, not as proof of consent for this browser. Scope checks at the resource server limit the damage, but they do not restore the correct user identity.

Consent should be recorded by the authorization server against the authenticated user and client. If a client detects that a token's subject differs from the session's expected subject, it should discard the token and require a fresh sign-in. Never silently merge identities on the basis of a token alone; account linking has its own validation requirements and is described in the OpenID Connect notes.

## 17. Testing checklist for code injection

Use only synthetic accounts and an isolated authorization server.

1. Start a flow and copy the callback URL. Visit it in a browser profile with no pending transaction. Expect rejection.
2. Modify the state value in a valid callback. Expect rejection.
3. Remove the state parameter entirely. Expect rejection.
4. Replay the same callback twice. Expect the second attempt to fail.
5. Use a code issued to a different client. Expect the token endpoint to reject it.
6. Use a code issued for a different redirect URI. Expect rejection.
7. Inject a response with an unexpected `iss` value. Expect rejection when the parameter is present.
8. Attempt PKCE downgrade by omitting the challenge or sending `plain`. Expect rejection under current policy.
9. Confirm that a rejection produces no token endpoint request from the client.
10. Confirm that failed attempts are logged without token values.

Record status codes and whether a session was created. These are `NOT_TESTED` procedures here; related exercises are in [[PKCE-Flow-Lab]] and [[Token-Validation-Lab]].

## 18. Client library responsibilities

A maintained OAuth client library removes most of the manual work in this flow. It generates PKCE challenges, stores verifiers, builds authorization URLs, validates state, and performs the token exchange. The application remains responsible for configuration: exact redirect URI, correct issuer, secure session storage, and a callback route that does no forwarding.

When reviewing a library integration, confirm that state generation is automatic and that the library rejects a callback with no state. Confirm that the verifier is generated with a secure random source and that S256 is the default. If the library permits disabling PKCE, treat that option as a finding unless there is a documented compatibility reason.

> [!note]+ Library limitation
>
> A library cannot detect an open redirector on the application host or a stale redirect URI registration. Those are configuration and operational responsibilities. See [[42-Secure-Redirect-URI-Validation]] for the implementation side.

## 19. Threat model of the callback

Spoofing: an attacker injects a code into a victim session. State prevents it. Tampering: a modified state or issuer is rejected. Repudiation: failed callbacks are logged with state digests. Information disclosure: the code in a URL can leak through referrers; use a restrictive Referrer-Policy. Denial of service: pending transaction records must expire; rate limit callbacks. Elevation of privilege: a token with unexpected scope is limited by scope checks at the API.

No single control covers all categories. The overlapping controls are what make the flow safe.

## 20. Decision record

```yaml
state: random_single_use_bound_to_session
pkce: S256_required
redirect_uri: exact_registered_string
issuer_check: when_parameter_present
code_lifetime_seconds: 600
pending_transaction_ttl_seconds: 600
log_code_value: false
```

Explanation: the record makes the policy reviewable. A change to any field requires review. See [[30-RFC-9700-OAuth-Security-BCP]].

## 21. Migration to full protections

If a client currently lacks state, add it first because it closes login CSRF. Then add PKCE S256. Then replace wildcard redirect registrations with exact strings. Finally add issuer checks for multi-provider clients. Test after each step rather than at the end, so a failure can be attributed to one change.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework, Sections 4.1 and 10.12](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [RFC 8252 — OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
