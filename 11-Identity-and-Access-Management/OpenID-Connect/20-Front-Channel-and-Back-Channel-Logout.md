---
title: Front-Channel and Back-Channel Logout
module: Identity and Access Management
category: OpenID Connect
difficulty: Advanced
tags:
  - openid-connect
  - logout
  - front-channel
  - back-channel
  - logout-token
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Front-Channel Logout 1.0
  - OpenID Connect Back-Channel Logout 1.0
---

# Front-Channel and Back-Channel Logout

> [!info]+ Key idea
>
> Front-channel logout notifies relying parties through iframes in the browser. Back-channel logout notifies them through direct HTTP POST messages with a signed logout token. Back-channel delivery is more reliable; front-channel delivery is simpler but affected by browser privacy controls.

## Why propagation mechanisms exist

RP-initiated logout ends the provider session. Other relying parties may still have local sessions for the same user. Those sessions need to end too.

OpenID Connect defines two propagation mechanisms. Front-Channel Logout 1.0 is Final, dated 12 September 2022. Back-Channel Logout 1.0 is Final with errata set 1, dated December 2023.

Both mechanisms carry a notification from the provider to relying parties. They differ in transport and in the trust model.

The two mechanisms can be used separately or together. They also work with RP-initiated logout and Session Management.

## Front-channel logout

### How it works

The relying party registers a front-channel logout URI. The domain, port, and scheme must match a registered redirect URI. The URI must be absolute. It must not contain a fragment.

The provider tracks which relying parties are logged in for a user. It builds a page with iframe elements. Each iframe source is a registered logout URI. The browser loads the iframes. Each relying party clears its local session state, including cookies and HTML local storage.

The provider may add two query parameters.

- `iss`. The issuer identifier of the provider.
- `sid`. The session identifier.

If either is included, both must be. The relying party may verify them against values from an ID token for the session.

Registration metadata includes `frontchannel_logout_uri` and `frontchannel_logout_session_required`. Discovery includes `frontchannel_logout_supported` and `frontchannel_logout_session_supported`.

### Limitations

The front-channel mechanism depends on the browser. The RP's session state must be reachable when the iframe loads. Modern browsers restrict third-party content. The specification notes that site data may be blocked when the iframe origin differs from the top-level page.

A deployment should include defensive code. It should detect when the logout could not be performed. It should tell the user. The specification says the details are beyond its scope.

## Back-channel logout

### How it works

The relying party registers a back-channel logout URI. The provider sends an HTTP POST directly to that URI. The body uses form encoding and contains a `logout_token`.

The logout token is a JWT similar to an ID token. It carries claims about the logout action.

| Claim | Requirement |
|---|---|
| `iss` | Required. Issuer identifier. |
| `aud` | Required. Audience, normally the client identifier. |
| `iat` | Required. Issued at time. |
| `exp` | Required. Expiration time. |
| `jti` | Required. Unique token identifier. |
| `events` | Required. Contains the back-channel logout event name. |
| `sub` | Optional. Subject identifier. |
| `sid` | Optional. Session identifier. |

A logout token must contain either a subject or a session identifier. It may contain both. If no session identifier is present, the intent is to log out all sessions at the relying party for the subject.

A logout token must not contain a nonce. That prohibition makes the token invalid as a forged ID token.

The token must be signed. It may also be encrypted. The same keys are used as for ID tokens. Explicit typing with `typ=logout+jwt` is recommended.

### Validation steps

The relying party performs these checks.

1. Decrypt the token if encrypted.
2. Validate the signature like an ID token.
3. Validate the algorithm against the allow list. `none` is forbidden.
4. Validate issuer, audience, issued at, and expiry.
5. Confirm that a subject or session identifier is present.
6. Confirm the events claim contains the back-channel logout event.
7. Confirm that no nonce claim is present.
8. Optionally check that the token identifier was not recently seen.
9. Optionally match issuer, subject, or session identifier to a current session.

A failure returns HTTP 400. Success returns HTTP 200. A provider should also accept HTTP 204 because some frameworks substitute it for an empty 200.

The response should include `Cache-Control: no-store`. This prevents a cached response from interfering with later logout requests.

### Refresh token handling

The specification gives guidance on refresh tokens. Refresh tokens issued without `offline_access` to a session being logged out should be revoked. Refresh tokens issued with `offline_access` normally should not be revoked.

The provider should use short expiry times in logout tokens, preferably at most two minutes in the future. This limits replay.

## Comparison

| Property | Front-channel | Back-channel |
|---|---|---|
| Transport | Browser iframe | Direct HTTP POST |
| Credential | Registered URI and optional parameters | Signed logout token |
| Reliability | Depends on browser state | Higher, no browser dependency |
| Reachability | RP needs a browser-visible URL | RP endpoint must be reachable by provider |
| Privacy | Browser sees RP URLs | No browser involvement |
| Browser restrictions | Affected by third-party blocking | Not affected |
| State in request | `iss` and `sid` query values | Claims inside token |

## Full flow with both mechanisms

The following diagram shows login followed by both propagation paths.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant OP as OpenID Provider
  participant RP1 as Relying Party One
  participant RP2 as Relying Party Two

  U->>RP1: Request login
  RP1->>U: Redirect to provider
  U->>OP: Authentication request
  OP->>U: Authenticate user
  U->>RP1: Callback with code
  RP1->>OP: Token request
  OP->>RP1: Tokens
  U->>OP: Logout at provider
  OP->>RP1: Back-channel POST with logout token
  RP1->>OP: HTTP 200
  OP->>U: Page with iframe for RP2
  U->>RP2: GET front-channel logout URI
  RP2->>U: Clear local session
```

Read the diagram in two phases. The first phase is a normal login. The second phase shows the two notification paths. RP1 uses back-channel delivery. RP2 uses front-channel delivery.

## Architecture diagram for back-channel

The following flowchart shows the back-channel validation path. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Provider builds logout token"] --> B["POST to registered logout URI"]
  B --> C["RP receives request"]
  C --> D["Decrypt if needed"]
  D --> E["Validate signature and algorithm"]
  E --> F["Validate issuer audience and time"]
  F --> G["Check events claim"]
  G --> H["Check subject or session present"]
  H --> I["Check nonce absent"]
  I --> J["Clear matching sessions"]
  J --> K["Return HTTP 200"]
  I --> L["Return HTTP 400 on failure"]
```

Each check is a gate. A failed gate stops the logout action.

## Security analysis

### Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Forged logout request | Both | Signed token or registered URI |
| Cross-JWT confusion | Back-channel | No nonce and explicit token type |
| Replay of logout token | Back-channel | Short expiry and jti tracking |
| Denial of service | Both | Validate before clearing sessions |
| Browser blocking | Front-channel | Prefer back-channel where possible |
| Unreachable RP endpoint | Back-channel | Network design and fallback |

Residual risk remains. A provider that cannot reach an RP endpoint cannot deliver a back-channel notice. A browser that blocks third-party content may not deliver a front-channel notice. A robust deployment uses both where supported.

## Practical example: logout token claim validation

The following Python example checks the required claims of a synthetic logout token. It uses the standard library. It does not verify a signature. A production client must use a maintained JOSE library.

Purpose. Show the structural checks for a logout token.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import json
import os

EVENT = "http://schemas.openid.net/event/backchannel-logout"
EXPECTED_ISSUER = "https://idp.example.test"
EXPECTED_AUDIENCE = "synthetic-rp-one"

claims = json.loads(os.environ.get(
    "SYNTHETIC_LOGOUT_CLAIMS",
    '{"iss":"https://idp.example.test","aud":"synthetic-rp-one",'
    '"iat":1764163200,"exp":1764163260,"jti":"synthetic-jti-1",'
    '"sub":"248289761001","events":{"http://schemas.openid.net/event/backchannel-logout":{}}}'
))

def validate_logout_claims(claims):
    for name in ("iss", "aud", "iat", "exp", "jti", "events"):
        if name not in claims:
            raise RuntimeError("Missing claim: " + name)
    if claims["iss"] != EXPECTED_ISSUER:
        raise RuntimeError("Issuer mismatch")
    if claims["aud"] != EXPECTED_AUDIENCE:
        raise RuntimeError("Audience mismatch")
    if claims["exp"] <= claims["iat"]:
        raise RuntimeError("Invalid time window")
    if EVENT not in claims["events"]:
        raise RuntimeError("Missing logout event")
    if "sub" not in claims and "sid" not in claims:
        raise RuntimeError("Need subject or session identifier")
    if "nonce" in claims:
        raise RuntimeError("Nonce is prohibited in a logout token")
    return True

validate_logout_claims(claims)
print("logout token structure: valid")
```

Explanation of the code.

- The claims come from an environment variable with a synthetic default.
- Required claims are checked first.
- Issuer and audience are compared with expected values.
- The time window is checked for basic sanity. A real client also compares with current time.
- The event name is the exact back-channel logout event.
- The token must identify a subject or a session.
- A nonce is explicitly rejected.
- Signature verification is still required in production.

Execution.

```bash
python3 logout_token_check.py
```

Expected output format. One line. Illustrative output follows. It is not captured output.

```text
logout token structure: valid
```

Error handling. Every failure raises `RuntimeError`. A production handler returns HTTP 400 and logs the reason without token values.

Security considerations. Never clear a session before validation. Keep a short record of token identifiers to detect replay.

Limitations. The example does not verify the signature. It does not decrypt. It does not clear sessions. Code status: NOT_TESTED in this note.

Testing. Add a nonce and confirm rejection. Remove both subject and session identifier and confirm the second error.

## Common mistakes and misconceptions

Mistake one. Treating a logout token as an ID token. It has different claims and a different purpose.

Mistake two. Accepting a logout token with a nonce. The specification prohibits it.

Mistake three. Clearing sessions before validation. That enables denial of service.

Mistake four. Registering a front-channel logout URI on a different host than a redirect URI. The specification requires the same domain, port, and scheme.

Mistake five. Assuming front-channel logout works in every browser. Third-party content blocking affects it.

Mistake six. Revoking offline-access refresh tokens on logout by default. The specification says they normally should not be revoked.

## Advanced considerations

Nested logout is possible when a relying party is also a provider. A logout request to the RP should trigger downstream logout requests. Front-channel achieves this with nested iframes. Back-channel achieves it with direct posts.

A provider should send logout notifications in parallel. A slow RP should not block others. The specification encourages parallel delivery.

Key rotation affects logout tokens because they use the same keys as ID tokens. A client that refreshes keys on an unknown identifier handles both token types.

Session identifiers need entropy. The specification says collisions and guessing are prevented by sufficient entropy. A predictable session identifier weakens targeted logout.

Audit records should record issuer, subject, session identifier, mechanism, and outcome. Do not record logout token values.

## Front-channel registration and iframe details

The front-channel specification has several precise rules. They matter when a deployment behaves unexpectedly.

The logout URI must be an absolute URI. It may include a query component. It must not include a fragment. Its domain, port, and scheme must be the same as a registered redirect URI. This requirement prevents a logout URI from pointing at an unrelated host.

The provider renders an iframe with the logout URI as its source. The relying party receives a request to that URI. It clears state associated with the logged-in session. That includes cookies and HTML local storage. If the user is already logged out, the logout is considered successful.

The provider may include issuer and session identifier query parameters. If either is included, both must be. The relying party may check them against values from an ID token for the session. A mismatch means the request can be ignored.

The response should carry `Cache-Control: no-store`. A cached logout page could prevent a later notification from taking effect.

The specification describes nested logout. When a relying party is also a provider, its iframe content can contain iframes for downstream relying parties. The chain ends when all sessions are cleared.

Browser privacy controls are the main limitation. The specification notes that some user agents block third-party content by default. The iframe may then be unable to access the relying party's login state. Deployments should include defensive code that detects the situation.

## Choosing a mechanism

A deployment can support one or both mechanisms. The choice depends on the environment.

Choose back-channel when reliability matters. A direct POST does not depend on browser state. It works when the user has navigated away. It requires the relying party endpoint to be reachable from the provider. A relying party behind a firewall or NAT may not be reachable by a public provider.

Choose front-channel when the relying party cannot expose a backend endpoint. The logout URI is browser-visible. It can run on the same host as the application. The cost is dependence on browser behaviour.

Use both when the deployment supports them. A provider can send a back-channel notice and render front-channel iframes. A relying party that implements both endpoints has redundancy.

A client that is also a provider should think about downstream sessions. Both mechanisms support nested logout. Back-channel delivery is simpler to reason about because it does not rely on frame rendering.

## Logout token validation in depth

The logout token is the core of back-channel logout. It is similar to an ID token but has different rules.

The signature is validated like an ID token. The algorithm must follow the same allow list. The value `none` is forbidden.

The `events` claim must contain the member name for back-channel logout. Its value should be an empty JSON object. This claim is what makes the token a logout token.

A logout token must contain a subject, a session identifier, or both. A subject targets all sessions for that user at the relying party. A session identifier targets one session.

The nonce claim is prohibited. This is a security rule. It makes a logout token syntactically invalid if an attacker tries to use it as an ID token in a forged authentication response.

Explicit typing is recommended. A token with `typ` set to `logout+jwt` is clearly distinguished from an ID token. Requiring explicit typing can break older deployments, so it is a recommendation rather than a requirement.

A provider should use short expiry times, preferably at most two minutes. The short window limits replay. A relying party may track token identifiers for a short period as an extra defence.

If the logout request is invalid, the relying party returns HTTP 400. It may include a JSON error body. If the logout succeeded, it returns HTTP 200. A provider should also accept 204.

## Testing propagation

A lab should verify both mechanisms with synthetic identities.

For front-channel, register a logout URI at the provider. Start a login. End the session at the provider. Confirm that the browser loads the logout URI and that the relying party session is cleared. Then repeat with a browser that blocks third-party content and observe the failure.

For back-channel, register a logout URI and start a login. End the session. Capture the POST at the relying party. Validate the logout token claims. Confirm that no nonce is present. Confirm an HTTP 200 response.

Then test invalid tokens. Send a token with a nonce and confirm rejection. Send a token with the wrong audience and confirm rejection. Send a token with no subject or session identifier and confirm rejection.

Finally test refresh token behaviour. Use a refresh token issued without offline access and confirm revocation on logout. Use one issued with offline access and confirm the documented behaviour.

## Session identifiers and their role

Both mechanisms may use a session identifier. The `sid` claim appears in ID tokens when the provider supports session-aware logout. It appears in logout tokens and as a front-channel query parameter.

The identifier represents a session of a user agent at the relying party. Different sessions have different values. The value is opaque to the relying party. It needs only be unique within the issuer.

A provider that supports session identifiers advertises this in discovery. Front-channel uses `frontchannel_logout_session_supported`. Back-channel uses `backchannel_logout_session_supported`.

A relying party can require the identifier. Front-channel uses `frontchannel_logout_session_required`. Back-channel uses `backchannel_logout_session_required`.

When a logout token has no session identifier, the relying party should log out all sessions for the subject. When it has one, only that session is targeted. When both subject and session are present, the client can choose the more specific target.

A provider should generate session identifiers with high entropy. A guessable identifier weakens targeted logout. The front-channel specification says collisions and guessing are prevented by sufficient entropy.

## Metadata for logout

Discovery tells a client which mechanisms a provider supports. The relevant fields are listed below.

| Field | Meaning |
|---|---|
| `end_session_endpoint` | URL for RP-initiated logout. |
| `frontchannel_logout_supported` | Whether front-channel logout is supported. |
| `frontchannel_logout_session_supported` | Whether issuer and session values are passed. |
| `backchannel_logout_supported` | Whether back-channel logout is supported. |
| `backchannel_logout_session_supported` | Whether a sid claim can be sent. |

Registration tells the provider which endpoints the client offers. The fields are `frontchannel_logout_uri`, `frontchannel_logout_session_required`, `backchannel_logout_uri`, and `backchannel_logout_session_required`.

A client should read metadata before it registers logout endpoints. A provider that does not support a mechanism will ignore the registration field.

## Failure and fallback design

A logout notification may fail. A robust design defines fallback behaviour.

If a back-channel POST fails, the provider may retry after a delay for recoverable errors. The specification says a provider should not retransmit in all other cases. A client that returns HTTP 200 quickly reduces retries.

If a front-channel iframe is blocked, the relying party may never see the request. A client can detect this by checking its own session on the next request.

A client should not force logout based on an unvalidated notification. A forged request could cause denial of service.

A client that supports both mechanisms can accept either notification. A success from one is enough to clear the affected session.

## Common integration errors

A client that registers a front-channel logout URI on an unrelated host will fail validation. The domain, port, and scheme must match a registered redirect URI.

A client that renders a logout iframe without issuer and session parameters when it required them will ignore its own notifications. Registration and provider behaviour must agree.

A client that accepts a logout token with a nonce has broken a key security rule. The nonce prohibition prevents cross-JWT confusion.

A client that clears all sessions when a token carries only a session identifier is over-broad. Use the identifier when it is present.

A client that returns HTTP 500 for a valid logout token causes retries. Return HTTP 200 after success. Return HTTP 400 only for invalid requests.

A client that logs logout token values creates a replay opportunity. Tokens should never appear in logs.

## Final note

Logout propagation is easy to overlook. Login gets the attention. Logout protects the user when they leave. Choose a mechanism that the environment supports. Validate before you clear state. Test the failure paths as well as the success paths.

## The logout token in context

The logout token is a compact JWT. It follows the JOSE structure. A synthetic claims set follows.

```json
{
  "iss": "https://idp.example.test",
  "sub": "248289761001",
  "aud": "synthetic-rp-one",
  "iat": 1764163200,
  "exp": 1764163260,
  "jti": "synthetic-jti-1",
  "sid": "synthetic-session-id",
  "events": {
    "http://schemas.openid.net/event/backchannel-logout": {}
  }
}
```

Explanation of the claims.

The issuer identifies the provider. The audience identifies the client. The issued at and expiration times bound the token. The unique identifier supports replay detection.

The subject identifies the user. The session identifier targets one browser session. When both are present, the client can be precise.

The events claim declares the purpose. The member name is the back-channel logout event. An empty object is the recommended value.

A nonce is absent by design. Its absence prevents the token from being used as a forged ID token. A client must reject a token that contains one.

The token is sent inside a form body. The content type is application/x-www-form-urlencoded. The parameter name is `logout_token`.

## Meeting session management

OpenID Connect Session Management 1.0 is a third logout-related specification. It uses an iframe at the provider and an iframe at the relying party. The provider reports whether the user's session state changed.

Session management is an observation mechanism. It does not start logout and does not carry a signed notification. A relying party polls or receives a message that state changed. It can then use `prompt=none` to confirm.

Front-channel and back-channel logout are notification mechanisms. They carry an explicit request to log out.

A deployment may use all three. Session management detects changes. Front-channel and back-channel deliver signed or registered notifications. RP-initiated logout starts the process at the client.

## Summary

Front-channel logout uses browser iframes to call registered RP logout URIs. Back-channel logout posts a signed logout token directly to the RP. The token must carry an event claim, a subject or session identifier, and no nonce. Validation comes before session clearing. Back-channel delivery is more reliable; front-channel delivery is affected by browser privacy controls. Many deployments support both.

## References

- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Session Management 1.0](https://openid.net/specs/openid-connect-session-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
