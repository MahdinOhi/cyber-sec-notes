---
title: End Session Endpoint
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - end-session
  - logout
  - rp-initiated
  - id-token-hint
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect RP-Initiated Logout 1.0
  - OpenID Connect Discovery 1.0
---

# End Session Endpoint

> [!info]+ Key idea
>
> The end-session endpoint lets a relying party ask the provider to log out the user. The request uses an ID token hint to identify the session. A post-logout redirect is allowed only to a pre-registered URI and only after the provider finishes logout notifications.

## Why logout needs a protocol

Login received a standard protocol. Logout originally did not. Applications cleared their own session cookie and left the provider session active. The user clicked login again and was silently signed back in. This surprised users and created security gaps on shared devices.

OpenID Connect RP-Initiated Logout 1.0 defines the missing mechanism. The specification is Final, dated 12 September 2022. It complements OpenID Connect Core. It can be used with Session Management, Front-Channel Logout, and Back-Channel Logout.

This note covers the endpoint itself. Propagation mechanisms are covered in [[20-Front-Channel-and-Back-Channel-Logout]] and initiation details in [[19-RP-Initiated-Logout]].

## Discovery of the endpoint

A provider that supports RP-initiated logout advertises `end_session_endpoint` in its discovery document. The field is required when RP-initiated logout and discovery are both supported.

The URL must use HTTPS. It may contain a port, a path, and query parameters.

A client must not guess this endpoint. It reads the value from validated metadata. A guessed logout URL is a phishing and denial-of-service risk.

## Request parameters

The logout request is sent to the end-session endpoint by redirecting the user agent. The provider must support both GET and POST. GET uses query serialization. POST uses form serialization.

| Parameter | Requirement | Purpose |
|---|---|---|
| `id_token_hint` | Recommended | Previously issued ID token that identifies the session. |
| `logout_hint` | Optional | Hint about the user being logged out. |
| `client_id` | Optional | Client identifier, used when no ID token hint is present. |
| `post_logout_redirect_uri` | Optional | Registered URI for redirect after logout. |
| `state` | Optional | Opaque value returned to the client after logout. |
| `ui_locales` | Optional | Preferred languages for the logout page. |

### id_token_hint

The hint is an ID token previously issued by the provider. It tells the provider which identity the client wants to log out.

The provider must validate that it issued the token. The provider should accept a token even when `exp` has passed if the RP has a current or recent session. The logout specification says this explicitly. A strict expiry check would break logout after token expiry.

The provider should treat a request as suspect when the token's `sid` claim does not match a current or recent session. It may decline to act.

### logout_hint and client_id

`logout_hint` is a hint about the end user. Its value and meaning are left to the provider. It might be an email address, a phone number, a username, or a session identifier.

`client_id` is optional. When both `client_id` and `id_token_hint` are present, the provider must verify that the client identifier matches the one used when the ID token was issued. A common use is to supply the client identifier when a post-logout redirect is requested without an ID token hint.

### post_logout_redirect_uri

This parameter requests a redirect after logout. Its value must have been registered. Registration uses `post_logout_redirect_uris` in client metadata.

The URI should use HTTPS. HTTP is allowed only for confidential clients when the provider permits it. Native applications may use an alternate scheme.

The provider must not redirect to an unregistered value. An `id_token_hint` is recommended when this parameter is used. If no hint is supplied, the provider must not redirect unless it has another way to confirm the target.

### state

State is an opaque value that the provider returns to the client with the post-logout redirect. The client uses it to bind the logout request to the browser session. It should be unpredictable and consumed once.

## Provider behaviour

The specification defines clear behaviour.

1. The provider receives the logout request.
2. When an `id_token_hint` is present, the provider validates that it issued the token.
3. The provider should ask the user whether to log out at the provider as well.
4. The provider must ask this question when no hint was supplied or when the token does not belong to the current session.
5. If the user agrees, the provider must log the user out.
6. The provider notifies all relying parties logged in for that user through the registered mechanisms.
7. The initiating RP is included in those notifications before any post-logout redirect.
8. The provider then redirects to the registered post-logout URI when requested and valid.

Logout requests are intended to be idempotent. It is not an error to request logout when the provider does not consider the user logged in.

> [!important]+ Confirmation matters
>
> A logout request without a valid ID token hint can be used for denial of service. The specification says the provider should obtain explicit confirmation from the end user before acting on such a request.

## Full login and logout flow

The following diagram shows a complete session from login through RP-initiated logout. It includes the full authentication flow and the end-session step.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant RPs as Other Relying Parties

  U->>RP: Request protected page
  RP->>U: Redirect with openid scope state and nonce
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code and state
  RP->>OP: Token request with code
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token
  RP->>U: Create local session
  U->>RP: Click logout
  RP->>OP: Redirect to end session endpoint with id token hint
  OP->>U: Ask confirmation when needed
  OP->>RPs: Notify session end
  OP->>U: Redirect to registered post logout URI
  RP->>U: Clear local session
```

Read the diagram in two halves. The first half is the standard authentication flow. The second half is logout. Notice that the provider notifies other relying parties before it redirects back.

## Endpoint architecture diagram

The next diagram focuses on the end-session endpoint alone. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["RP builds logout request"] --> B["Browser visits end_session_endpoint"]
  B --> C["Provider validates id_token_hint"]
  C --> D["Provider asks user to confirm"]
  D --> E["Provider clears provider session"]
  E --> F["Provider notifies relying parties"]
  F --> G["Provider checks registered redirect URI"]
  G --> H["Browser redirected to post_logout_redirect_uri"]
  H --> I["Client validates state and clears local session"]
```

The subject check and the redirect check happen at different places. The provider validates the hint. The client validates the returned state.

## Security analysis

### Assets

The provider session is the main asset. The ID token hint is a bearer-like value for logout. The registered redirect URI list is a trust configuration.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Logout denial of service | User forced out | Confirmation and hint validation |
| Open redirect after logout | Phishing or token leakage | Exact registration match |
| Cross-site logout request | Unexpected session termination | State and user confirmation |
| Forged hint | Wrong session targeted | Provider checks its own issuance |
| Missing propagation | Stale sessions at other RPs | Front or back-channel logout |
| Redirect before notification | Inconsistent state | Notify RPs before redirect |

Residual risk remains when a provider does not support propagation. The RP can clear its own session, but other applications may stay logged in.

> [!warning]+ Do not trust a post-logout redirect target from the request alone
>
> The provider must compare the value with the registered list. A client should also validate the returned `state`. Both sides have a role.

## Practical example: building a logout URL

The following Python example builds a logout request from an ID token hint stored in the server-side session. It uses the standard library. All values are synthetic.

Purpose. Produce a safe RP-initiated logout URL.

Prerequisites. Python 3.9 or later. Provider metadata with `end_session_endpoint`.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import os
import urllib.parse

end_session_endpoint = os.environ.get(
    "OIDC_END_SESSION_ENDPOINT", "https://idp.example.test/connect/end_session"
)
post_logout_uri = os.environ.get(
    "OIDC_POST_LOGOUT_URI", "https://rp.example.test/logged-out"
)
id_token_hint = os.environ.get("SYNTHETIC_ID_TOKEN_HINT", "header.payload.signature")

def random_token():
    return base64.urlsafe_b64encode(os.urandom(32)).decode("ascii").rstrip("=")

state = random_token()

params = {
    "id_token_hint": id_token_hint,
    "post_logout_redirect_uri": post_logout_uri,
    "state": state,
    "client_id": "synthetic-rp-one"
}

url = end_session_endpoint + "?" + urllib.parse.urlencode(params)
print(url)
```

Explanation of the code.

- The endpoint and registered redirect URI come from environment variables.
- The ID token hint comes from the server-side session in a real client. It is not read from a URL.
- A fresh state value is generated for the logout request.
- `client_id` is included. The provider checks that it matches the token audience.
- The values are URL encoded correctly.
- The printed URL is for a teaching example. A production client redirects the browser directly.

Execution.

```bash
export SYNTHETIC_ID_TOKEN_HINT="header.payload.signature"
python3 build_logout_url.py
```

Expected output format. One long URL. Illustrative output follows. It is not captured output.

```text
https://idp.example.test/connect/end_session?id_token_hint=header.payload.signature&post_logout_redirect_uri=https%3A%2F%2Frp.example.test%2Flogged-out&state=...&client_id=synthetic-rp-one
```

Error handling. If the provider has no end-session endpoint, the client can only clear its local session. It should inform the user that the provider session may remain.

Security considerations. Never build the redirect target from a request parameter. Use a fixed registered value. Do not log the ID token hint.

Limitations. The script does not validate provider metadata. It does not implement the callback validation. It does not clear the local session. Code status: NOT_TESTED in this note.

Testing. Run twice and confirm the state differs. Change the redirect URI to an unregistered value and confirm that the provider rejects it in a live lab.

## Logout semantics and idempotency

Logout is harder than it looks. It involves several sessions and several applications. The specification defines semantics that reduce ambiguity.

A logout request is idempotent. Sending it twice has the same effect as sending it once. The provider does not treat a second request as an error when the user is already logged out. This allows a client to retry after a timeout.

The provider may ask the user to confirm logout. This is required when no valid ID token hint is supplied. It is also required when the hint does not match the current session. The question protects the user from a denial-of-service request triggered by a crafted link.

The initiating relying party is included in logout notifications. The provider must notify it before any post-logout redirect. This ordering prevents the client from believing the user is still logged in.

Post-logout redirection is allowed only for RP-initiated logout. The target must be registered. The provider must not redirect when validation fails. It may still show an error page at the provider.

A client decides its own local logout timing. It may clear its session before it redirects to the provider. This is safe if the provider later refuses to log out. The user will be logged out locally but may remain logged in at the provider. The alternative is to wait for the provider's notification. That is cleaner but less reliable. The specification leaves the choice to the client.

## Comparison of logout mechanisms

The end-session endpoint starts logout. Other mechanisms propagate it. The following table separates the roles.

| Mechanism | Direction | Transport | Credential | Main limitation |
|---|---|---|---|---|
| RP-initiated logout | Client to provider | Browser redirect | ID token hint | Requires user confirmation |
| Session management | Provider to client | Hidden iframe and polling | Opaque session state | Affected by cookie blocking |
| Front-channel logout | Provider to client | Browser iframe | Registered URI and optional session values | Third-party content blocking |
| Back-channel logout | Provider to client | Direct HTTP POST | Signed logout token | RP URI must be reachable |

The end-session endpoint is the only mechanism initiated by the client. The others notify relying parties after the provider ends the session.

Front-channel logout renders an iframe with the registered logout URI. The provider may include issuer and session identifier query parameters. If either is included, both must be. The RP may verify them against an ID token from the session.

Back-channel logout posts a logout token to the registered URI. The logout token is a signed JWT. It must contain an issuer, audience, issued at, expiry, and a unique identifier. It must contain either a subject or a session identifier. It must not contain a nonce. That prohibition stops a logout token from being reused as an ID token.

A logout token is not an ID token. It carries an event claim that names the back-channel logout event. The RP must validate that claim. See [[20-Front-Channel-and-Back-Channel-Logout]].

## Worked scenario: a shared workstation

Consider a synthetic library computer. A user logs in at a relying party through a provider. The user then walks away. A second user sits down and clicks logout at the RP.

The RP clears its local session and redirects to the end-session endpoint. It includes the ID token hint from the first login. It includes a registered post-logout URI and a fresh state.

The provider validates that it issued the ID token. The token may be expired. The specification says the provider should still accept it for a current or recent session. The provider asks the user to confirm logout. The second user confirms.

The provider clears its own session. It notifies all relying parties logged in for that user. The notification reaches the original RP and any other application the first user used. The provider then redirects to the registered post-logout URI.

The RP validates the returned state. It confirms that its local session is gone. The workstation now shows a logged-out page. The second user cannot reuse the first user's provider session by starting a new login.

Now consider a variant. The RP does not send an ID token hint. The provider must ask for confirmation because it cannot identify the session from the hint. The second user confirms. Logout still succeeds.

Now consider a third variant. The RP requests a post-logout redirect to an address typed by the user. The provider compares it with the registered list. No match is found. The provider refuses the redirect. This stops an open redirect that could be used for phishing.

Now consider a fourth variant. The provider notifies other relying parties before it redirects. One notification fails. The provider still completes the logout. Partial propagation is a known limitation. A client should not assume that all applications received the notice.

## Common mistakes and misconceptions

Mistake one. Treating logout as local cookie deletion only. The provider session remains.

Mistake two. Omitting the ID token hint and expecting silent logout. The provider must ask for confirmation in that case.

Mistake three. Using an unregistered post-logout URI. The provider must refuse it.

Mistake four. Reusing the login state for logout. Generate a fresh state.

Mistake five. Expecting all applications to be logged out automatically. Propagation requires front-channel or back-channel support.

Mistake six. Rejecting an expired ID token hint. The specification says the provider should accept tokens for current or recent sessions even after expiry.

## Advanced considerations

Shared devices need a complete logout. That means clearing the RP session, the provider session, and any downstream sessions. A client should initiate logout at the provider and wait for the notification before it considers the operation complete.

A client that supports several providers needs per-issuer logout metadata. It must use the hint issued by that issuer. A hint from one issuer must not be sent to another.

High-volume providers may use a visited-sites cookie to track which relying parties to notify. Cookie blocking can break this. Back-channel logout is not affected by the same browser restrictions. See [[20-Front-Channel-and-Back-Channel-Logout]].

Logout requests should be idempotent. Retrying a logout request after a timeout is acceptable. The provider should not treat a second request as an error.

Audit records should record issuer, client identifier, session identifier, and outcome. They must not record ID tokens.

## Operational considerations for logout

Logout has a user-visible timing component. A slow or partial logout is often reported as a bug even when the protocol worked.

Define what logout means in your application. Does it clear only the local session? Does it end the provider session? Does it notify every other application? Write the answer down. Users and support teams need it.

Measure each step. Record when the client redirects, when the provider confirms, and when notifications complete. Use durations, not token values. A slow notification service shows up as a logout delay.

Handle partial failure. A notification to one relying party may fail. The provider should continue with the others. The client should not assume every application received the notice.

Test with several browsers. Third-party cookie blocking affects front-channel mechanisms. Back-channel logout is not affected by the same restriction. A deployment that relies only on front-channel logout may fail in modern browsers.

Test the no-hint path. An attacker may send a crafted logout link. The provider must ask for confirmation. The user must not be logged out silently.

Plan for session reuse. A user may log in again immediately after logout. The client should create a new local session. It should not reuse the old session identifier.

## Audit and monitoring for logout

Logout events are security events. They help reconstruct incidents and detect abuse.

Record the issuer, client identifier, session identifier, initiation source, and outcome. Record whether an ID token hint was supplied. Record whether post-logout redirection occurred.

Do not record the ID token hint. It is a bearer-like value for logout. Do not record raw claim values.

Alert on unusual patterns. A large number of logout requests without hints may indicate a denial-of-service attempt. A large number of failed hint validations may indicate misconfiguration or probing. A drop in successful logout notifications may indicate a propagation failure.

Retain logs according to policy. Logout records are useful for proving that a session was ended. They are not proof that every relying party cleared state.

## Final guidance

A logout is complete only when every session it should affect has ended. Start with the provider through the end-session endpoint. Use an ID token hint. Register the post-logout destination. Validate the returned state. Then confirm that propagation reached the other relying parties. A client that does only the first step may leave the user logged in elsewhere.

For high-assurance environments, prefer back-channel logout over front-channel logout. Modern browsers restrict third-party content. Back-channel delivery does not depend on an iframe. It does require the RP endpoint to be reachable from the provider.

## Why logout needs a hint

A logout request is unusual in OAuth and OpenID Connect because it asks a server to destroy state. Destructive requests need authorisation. The ID token hint is the mechanism that gives the provider confidence about which session to destroy.

The hint is not a secret. It is a token that was already delivered to the client. Its value is the signature and the issuer relationship. The provider can check that it issued the token and that the client identifier matches. When the token includes a session identifier, the provider can target the exact session.

Without a hint, the provider has no reliable way to know which user the client means. It may ask the user. That is why the specification requires the question in some cases. A provider that silently honours every hint-less logout request enables an attacker to log users out by sending crafted links.

The hint may be expired. This surprises implementers who apply token expiry rules everywhere. The logout specification says the provider should accept a token whose expiry has passed when the RP has a current or recent session. The reason is practical. Users often log out long after the ID token expired. Requiring a fresh token for logout would break normal behaviour.

The client also has a duty. It must not send a hint belonging to one issuer to another issuer. It must not take a hint from a URL parameter supplied by an attacker. The hint comes from the server-side session that is being ended.

## Summary

The end-session endpoint implements RP-initiated logout. It is discovered through metadata. An ID token hint identifies the session. A registered post-logout URI controls the redirect. The provider confirms logout, notifies relying parties, and then redirects. State binds the request to the client session. Propagation to other applications needs separate mechanisms.

The next note covers client registration.

## References

- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
