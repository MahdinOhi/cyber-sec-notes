---
title: RP-Initiated Logout
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - logout
  - rp-initiated
  - end-session
  - state
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect RP-Initiated Logout 1.0
  - OpenID Connect Core 1.0
---

# RP-Initiated Logout

> [!info]+ Key idea
>
> RP-initiated logout lets a relying party ask the provider to end the user's session. The client redirects the browser to the end-session endpoint with an ID token hint. A post-logout redirect is allowed only to a registered URI.

## What RP-initiated logout means

OpenID Connect RP-Initiated Logout 1.0 is a Final specification dated 12 September 2022. It defines a mechanism for a relying party to request that an OpenID Provider log out the end user.

The direction matters. The client starts the request. The provider ends its session. This is different from front-channel and back-channel logout, where the provider notifies clients after a session ends.

The specification complements OpenID Connect Core. It can be used alone or with Session Management, Front-Channel Logout, and Back-Channel Logout.

The endpoint itself is described in [[11-End-Session-Endpoint]]. This note focuses on the client's initiation procedure and the redirect rules.

## When to initiate logout

A client should initiate logout when the user asks to leave. It is also useful when the client detects a security event, such as a session timeout or a policy change.

A client should not initiate logout on every page navigation. Logout destroys provider state. It should be an explicit action or a clear policy decision.

In a shared-device scenario, a full logout is important. Clearing only the local session leaves the provider session active. The next user may be signed back in without a password.

## Request construction

The client redirects the browser to the provider's `end_session_endpoint`. The endpoint comes from discovery. The client must not guess it.

The following parameters are available.

| Parameter | Requirement | Client rule |
|---|---|---|
| `id_token_hint` | Recommended | Use the ID token from the session being ended. |
| `logout_hint` | Optional | Use only when the provider documents its meaning. |
| `client_id` | Optional | Include for post-logout redirects or encrypted hints. |
| `post_logout_redirect_uri` | Optional | Use a registered URI only. |
| `state` | Optional | Generate fresh and validate on return. |
| `ui_locales` | Optional | Use supported languages from metadata. |

An illustrative request follows. All values are synthetic.

```http
GET /connect/end_session?id_token_hint=header.payload.signature&post_logout_redirect_uri=https%3A%2F%2Frp.example.test%2Flogged-out&state=synthetic-logout-state-662&client_id=synthetic-rp-one HTTP/1.1
Host: idp.example.test
```

The provider supports GET and POST. GET uses query serialization. POST uses form serialization. GET is common for browser redirects.

## Full logout flow

The following diagram shows the complete RP-initiated logout flow.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant Other as Other Relying Parties

  U->>RP: Click logout
  RP->>RP: Generate logout state
  RP->>U: Redirect to end session endpoint
  U->>OP: Logout request with hint and redirect URI
  OP->>OP: Validate hint issuer and client
  OP->>U: Ask for confirmation when needed
  OP->>OP: Clear provider session
  OP->>Other: Notify session end
  OP->>U: Redirect to registered post logout URI
  U->>RP: Callback with state
  RP->>RP: Validate state and clear local session
```

Read the diagram in three parts. The client prepares and sends the request. The provider validates, confirms, clears, and notifies. The client validates the return.

Notice that other relying parties are notified before the redirect. The specification requires the initiating RP to be included in the notifications before post-logout redirection.

## Provider validation of the hint

When an ID token hint is present, the provider must validate that it issued the token. It should accept the token even when the expiry has passed for a current or recent session.

The provider should treat the request as suspect when the hint's session identifier does not match a current or recent session. It may decline to act.

When both `client_id` and `id_token_hint` are present, the provider must verify that the client identifier matches the one used when the token was issued. This stops a client from reusing another client's hint.

## Post-logout redirection rules

The rules are strict.

- The value must exactly match a previously registered `post_logout_redirect_uris` entry.
- An ID token hint is recommended when this parameter is used.
- If no hint is supplied, the provider must not redirect unless it has another way to confirm the target.
- The provider must not redirect when validation fails.
- Post-logout redirection is done only for RP-initiated logout.
- Redirection happens after the provider notifies relying parties.

A client should register a small set of post-logout URIs. Each extra URI is a potential redirect destination.

## Client-side state handling

The client should generate a fresh state value for the logout request. It stores the value in the browser session. When the provider redirects back, the client compares the returned value.

State on logout serves the same purpose as state on login. It binds the response to the request. It stops an attacker from injecting a callback.

A client should consume the state once. A replayed callback should not cause a second logout action.

## Security analysis

### Assets

The provider session, the local session, the ID token hint, and the registered redirect URIs are assets.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Crafted logout link | Denial of service | Hint validation and provider confirmation |
| Open redirect after logout | Phishing | Exact registered URI match |
| Injection of logout callback | Confusion | State validation |
| Hint from wrong issuer | Wrong session targeted | Use hint from matching session |
| Missing propagation | Stale sessions elsewhere | Front or back-channel logout |
| Logout before notification | Inconsistent state | Provider orders notifications first |

Residual risk remains. Logout notification methods may be unreliable. A client may clear its session before the provider confirms. The specification leaves that choice to the client.

> [!warning]+ Logout is a destructive action
>
> A logout request ends a session. The provider must confirm when it cannot identify the session from a valid hint. A client should not treat every logout request as trusted input.

## Practical example: client logout handler

The following Python example builds and validates a logout request. It uses the standard library. All values are synthetic.

Purpose. Show hint use, state generation, and callback validation.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import hmac
import os
import urllib.parse

END_SESSION = "https://idp.example.test/connect/end_session"
POST_LOGOUT = "https://rp.example.test/logged-out"
LOGOUT_STATE = {}

def random_token():
    return base64.urlsafe_b64encode(os.urandom(32)).decode("ascii").rstrip("=")

def begin_logout(session_id, id_token_hint):
    state = random_token()
    LOGOUT_STATE[session_id] = state
    params = {
        "id_token_hint": id_token_hint,
        "post_logout_redirect_uri": POST_LOGOUT,
        "state": state,
        "client_id": "synthetic-rp-one"
    }
    return END_SESSION + "?" + urllib.parse.urlencode(params)

def complete_logout(session_id, returned_state):
    expected = LOGOUT_STATE.pop(session_id, None)
    if not expected:
        raise RuntimeError("No pending logout")
    if not hmac.compare_digest(expected, returned_state):
        raise RuntimeError("Logout state mismatch")
    return True

url = begin_logout("synthetic-session-1001", "header.payload.signature")
print("logout URL ready:", url.startswith("https://"))
```

Explanation of the code.

- The state is generated with 256 bits of randomness.
- It is stored in a server-side dictionary keyed by session.
- The ID token hint comes from the session being ended.
- The post-logout URI is a fixed registered value, not user input.
- `complete_logout` consumes the state before comparison.
- The script prints a flag, not the hint.

Execution.

```bash
python3 rp_logout.py
```

Expected output format. One line. Illustrative output follows. It is not captured output.

```text
logout URL ready: True
```

Error handling. A missing pending logout raises an error. A state mismatch raises an error. A production client shows a generic message.

Security considerations. Do not accept a post-logout URI from a request parameter. Do not log the ID token hint. Do not reuse the login state.

Limitations. The example does not fetch discovery. It does not clear the local session. Code status: NOT_TESTED in this note.

Testing. Call `complete_logout` twice and confirm the second attempt fails. Supply a wrong state and confirm the error.

## Common mistakes and misconceptions

Mistake one. Clearing only the local session. The provider session remains.

Mistake two. Using a wildcard post-logout URI. The provider must refuse it.

Mistake three. Reusing the login state for logout. Generate a new value.

Mistake four. Expecting silent logout without a hint. The provider must ask for confirmation.

Mistake five. Treating an expired ID token hint as invalid. The specification says to accept it for a current or recent session.

Mistake six. Assuming all applications were logged out. Propagation needs another mechanism.

## Advanced considerations

Kiosk environments need special care. The specification notes that giving the user the opportunity to log out at the provider has security benefits. A user who clicks logout at an application expects a full logout.

Multi-provider clients store the hint per issuer. The hint from one provider must not be sent to another. The end-session endpoint also comes from that issuer's metadata.

A client that supports several devices may want to end all sessions. A hint with a session identifier targets one session. Without it, the provider may end all sessions for the user at that client. Policy varies by provider.

Audit records should record issuer, client identifier, session identifier, and whether a hint was used. Do not record the hint value.

## Parameter details for implementers

Each logout parameter has a precise role. Implementers should read the rules before they add fields.

`id_token_hint` is recommended. The value is an ID token that the provider issued to this client. The client takes it from the session being ended. It does not take it from a URL parameter supplied by a user. The provider checks its own issuance.

`logout_hint` is optional. Its meaning is left to the provider. It might be an email address or a session identifier. The specification says it is analogous to `login_hint`. A client should use it only when the provider documents the behaviour.

`client_id` is optional. When both it and the hint are present, the provider must verify that the identifier matches the token audience. A common use is post-logout redirection without a hint. Another use is a symmetrically encrypted hint that the provider needs help decrypting.

`post_logout_redirect_uri` is optional. The value must exactly match a registered `post_logout_redirect_uris` entry. An `id_token_hint` is recommended with it. Without a hint, the provider must not redirect unless it has another way to confirm the target.

`state` is optional. The provider echoes it after logout. The client uses it to bind the callback. It should be fresh and unpredictable.

`ui_locales` is optional. It lists preferred languages as BCP 47 tags. The provider should not return an error for unsupported values.

## Client and provider responsibilities

The specification divides work clearly.

The client chooses the session to end. It supplies a hint from that session. It supplies a registered redirect URI when it wants a callback. It supplies state. It decides whether to clear its local session before or after the redirect.

The provider validates the hint. It asks the user to confirm when required. It clears its session when the user agrees. It notifies registered relying parties. It performs post-logout redirection only after notifications. It refuses invalid redirect targets.

A client that clears its local session early is safer against a user who never completes the provider logout. A client that waits for notification is more consistent. The specification leaves the choice open.

A provider that receives a logout request without a valid hint should ask for confirmation. The specification warns that such requests can be used for denial of service.

## Worked scenario: cross-provider logout

Consider a synthetic client that supports two providers. The user has sessions at both. The user clicks logout at the client.

The client must decide what logout means. Clearing the local session is easy. Ending both provider sessions requires two requests.

A good design stores the issuer with the local session. If the session was created by provider A, the client uses provider A's hint and provider A's end-session endpoint. It does not send the hint to provider B.

The client then clears its local session. It may choose to ask the user whether to end the provider session as well. The provider will ask its own question when the hint is missing or invalid.

If the client wants to end both provider sessions, it needs hints from both. A single login typically produces one hint. The client may not have a valid hint for provider B. It should not fabricate one. It can redirect to provider B's logout endpoint without a hint and let the provider ask for confirmation.

This scenario shows why issuer storage matters. A client that ignores the issuer may send a token to the wrong endpoint.

## Testing logout

A lab should verify four cases.

Case one. Logout with a valid hint and a registered redirect URI. Confirm that the provider redirects to the registered target and returns state.

Case two. Logout without a hint. Confirm that the provider asks for confirmation.

Case three. Logout with an unregistered redirect URI. Confirm that the provider refuses the redirect.

Case four. Replay the logout callback with the wrong state. Confirm that the client rejects it.

All identities are synthetic. No production session is ended during testing.

## How logout fits with session management

OpenID Connect Session Management 1.0 defines an older way to observe session state. It uses a hidden iframe and an rp iframe at the relying party. The provider reports whether the user's session changed.

RP-initiated logout is different. It is an explicit request from the client to the provider. Session management is an observation channel. The two can be used together.

A client that uses session management may detect that the provider session ended. It can then clear its local session. A client that uses RP-initiated logout tells the provider to end the session.

Front-channel and back-channel logout are propagation mechanisms. They notify relying parties after the provider ends the session. RP-initiated logout starts the process.

A complete design uses all three ideas. The client asks the provider to log out. The provider notifies relying parties. Session management can detect changes that other paths miss.

## User experience decisions

Logout is visible to the user. Several decisions affect the experience.

Should the client ask for confirmation before logout? A local application may log out immediately. A shared device may ask. The provider will ask its own question when the hint is missing or invalid.

Should the client clear its session before or after the provider redirect? Clearing first is safer for the user. Waiting for notification is more consistent. The specification permits both.

Where should the user land after logout? A registered post-logout URI gives a clean page. A provider error page is less friendly. The client must register the URI in advance.

What happens if the provider is unreachable? The client should still clear its local session. It should tell the user that the provider session may remain.

These decisions should be documented. Support teams need to know what a successful logout means.

## Detailed error handling

Logout requests can fail in several ways.

A missing or invalid hint causes the provider to ask for confirmation. The user may still complete logout.

An unregistered post-logout URI causes the provider to refuse redirection. The provider may show an error page. The client should detect this in testing.

A state mismatch at the callback means the response was not from this request. The client should ignore it. It may show a generic message.

A provider that does not advertise an end-session endpoint cannot support RP-initiated logout through discovery. The client should degrade to local logout.

An error response from the provider may carry an error parameter. The client must not render it as HTML. It should show a fixed message.

## Common integration errors

The first error is guessing the logout endpoint. The client must read `end_session_endpoint` from discovery. A guessed URL may belong to an attacker or simply not exist.

The second error is using a post-logout URI that was never registered. The provider refuses the redirect. The user sees an error at the provider.

The third error is reusing login state for logout. The two requests are separate. Each needs fresh state.

The fourth error is taking the ID token hint from a URL parameter. The hint must come from the server-side session being ended. A URL parameter can be crafted by an attacker.

The fifth error is assuming logout always completes. A provider may ask for confirmation. The user may decline. The client must handle a missing callback.

The sixth error is assuming all applications logged out. Propagation needs front-channel or back-channel support. The client should document the limit.

## Final note

RP-initiated logout is one part of a complete logout design. It ends the provider session. Propagation ends sessions at other applications. Local session clearing ends the session at this client. A design that handles all three gives the user the logout they expect.

## Security review questions

A review of RP-initiated logout should ask the following questions.

Does the client read the logout endpoint from discovery? A hardcoded endpoint is fragile and unsafe.

Does the client use an ID token hint from the session being ended? A hint from an untrusted source is a red flag.

Does the client register exact post-logout URIs? A wildcard or unregistered target must be rejected.

Does the client generate fresh logout state? Reusing login state is a common error.

Does the client validate state on the callback? A callback with state must be checked.

Does the provider ask for confirmation when the hint is missing? The specification requires it in that case.

Does the provider notify relying parties before redirecting? The specification requires that ordering.

Does the client document whether offline-access tokens survive logout? The behaviour can surprise users.

## Closing perspective

Logout is a destructive operation. Treat it with the same care as a state-changing API call. Bind it to a session. Register its destinations. Confirm when identity is uncertain. Propagate the result.

## Comparison with other logout starting points

Logout can start at a client, at the provider, or at an external policy system. RP-initiated logout covers the client case. Other starting points use different paths.

When the user logs out directly at the provider, there is no RP-initiated request. The provider clears its session and notifies relying parties through front-channel or back-channel logout. The client learns through those notifications.

When an administrator revokes a session, the provider may treat it like a direct logout. The same propagation mechanisms apply. The client may have no ID token hint from the user's session. It must rely on the notification.

When an external policy engine forces logout, it typically calls a provider administration API. That API is outside OpenID Connect. The provider then uses the standard propagation mechanisms.

A client should not assume that every logout arrives through the RP-initiated endpoint. It should implement notification handlers. A client that only handles its own logout requests will leave stale sessions when logout starts elsewhere.

## Worked message exchange with state

A complete exchange shows how the state value travels. All values are synthetic.

The client stores `synthetic-logout-state-662` in the browser session. It builds the logout URL with the hint, the registered redirect URI, the state, and the client identifier.

The provider validates the hint and ends the session. It notifies relying parties. It then redirects the browser.

```http
HTTP/1.1 302 Found
Location: https://rp.example.test/logged-out?state=synthetic-logout-state-662
```

The client reads the state from the callback. It compares with the stored value. A match confirms that this callback belongs to the logout request. The client clears the local session and shows a logged-out page.

If the attacker crafts a callback with a different state, the comparison fails. The client ignores it. The local session remains until a valid logout completes.

If the provider cannot validate the hint, it asks the user to confirm. The user may agree. Logout proceeds. The callback still carries the state.

If the redirect URI is invalid, no callback occurs. The provider shows an error. The client must handle that path by timing out or by detecting the missing callback on the next request.

## Backend considerations

A server-side client stores logout state in its session store. A load-balanced deployment needs a shared store. All callback instances must read the same value.

A client with several providers stores state per issuer. A callback with a state from one issuer must not be accepted by another. The issuer is part of the pending logout record.

A client should set a short expiry on logout state. A callback that arrives too late is ignored. This limits replay.

Audit records should record the issuer, client identifier, state identifier, and outcome. The state value itself is not a secret, but it need not be stored long term.

## Summary

RP-initiated logout redirects the browser to the end-session endpoint. An ID token hint identifies the session. A fresh state binds the callback. A post-logout redirect must use a registered URI. The provider validates, confirms, clears, notifies, and then redirects. The client validates state and clears its local session.

The next note covers front-channel and back-channel logout propagation.

## References

- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0 incorporating errata set 1](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) — IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
