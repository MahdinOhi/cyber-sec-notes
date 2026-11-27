---
title: OIDC Logout Implementation
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - logout
  - session
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html
  - https://openid.net/specs/openid-connect-backchannel-1_0.html
  - https://openid.net/specs/openid-connect-frontchannel-1_0.html
---

# OIDC Logout Implementation

> [!info]+ Key idea
>
> Logout must end the application session immediately and then coordinate with the provider. The application deletes its own session first, revokes tokens it holds, and uses the provider's end-session endpoint with a registered redirect address and a checked state value.

## Introduction

Signing out of an OpenID Connect application is more than clearing a cookie. Two sessions exist: the provider session and the application session. They are independent, so a logout on one side does not automatically end the other. A correct implementation handles both and also handles logout messages initiated by the provider or by another application.

Three specifications cover the flows. OpenID Connect RP-Initiated Logout 1.0 defines how an application asks the provider to end its session. OpenID Connect Back-Channel Logout 1.0 defines direct notifications from the provider to applications. OpenID Connect Front-Channel Logout 1.0 defines browser-based notifications.

This note implements all three paths. It assumes the session record described in [[38-OIDC-Session-Creation]] and the security properties in [[33-OIDC-Session-Security]]. [[19-RP-Initiated-Logout]] and [[20-Front-Channel-and-Back-Channel-Logout]] explain the flows at the protocol level.

## RP-Initiated Logout

### The Request

The application redirects the browser to `end_session_endpoint` from discovery. The request carries several parameters.

- `id_token_hint` is the ID token received at login. It tells the provider which session to end.
- `post_logout_redirect_uri` is the address where the browser should return. It must match a value registered with the provider exactly.
- `state` is a random value stored by the application and returned by the provider, so the callback can be bound to the original request.
- `client_id` may be required when no ID token hint is sent.

The post-logout redirect address must be pre-registered. A provider that accepts an arbitrary address would become an open redirect, letting an attacker send users to a malicious site after logout. Exact string matching applies.

### Local Cleanup First

The application deletes its own session record and clears the cookie before redirecting. That guarantees the user cannot continue in the application even if the provider logout fails. If the provider logout succeeds but the local cleanup is skipped, the user can silently sign in again because the provider session is still active.

Token revocation is part of cleanup when the application holds an access or refresh token. The revocation endpoint address comes from discovery. Revocation stops those tokens being used at the provider. The ID token cannot be revoked, but it is short lived and the application no longer accepts it as a session.

## Logout Sequence

The diagram below shows the RP-initiated flow and the local steps that surround it.

```mermaid
sequenceDiagram
  participant B as Browser
  participant R as Relying party
  participant P as Provider
  B->>R: Request sign out
  R->>R: Delete session and clear cookie
  R->>R: Revoke held tokens
  R->>B: Redirect to end session endpoint
  B->>P: Logout request with token hint
  P->>B: Redirect to registered post logout address
  B->>R: Callback with state
  R->>R: Check state and show confirmation
```

The application session is gone before the browser leaves the site. The provider session ends at the provider. The callback checks state so that an unsolicited redirect cannot be mistaken for a completed logout.

## Back-Channel Logout

In back-channel logout the provider makes a direct server-to-server POST to a registered address at each application. The body is a JWT called a logout token. It contains an issuer, audience, subject or session identifier, an `events` member, an issued-at time, an expiration time, and a JWT identifier.

The application validates the logout token before acting on it. Check the signature with the provider's JWK Set, the issuer, the audience, the expiration and issued-at times, the `events` member, and the `jti` against a one-time store. Then find sessions matching the subject or session identifier and delete them.

A back-channel logout token carries no browser cookie, so the request cannot rely on session state. The address itself is registered, and the JWT supplies the identity. Because the token is a bearer artefact, one-time tracking of `jti` prevents replay of an old logout message.

## Front-Channel Logout

In front-channel logout the provider renders a page containing hidden frames or images that call a registered logout address at each application. The browser sends the application's session cookie with those requests, so the application can identify the session to remove.

The logout address must be registered and must not require a cross-site POST body. The application receives a GET request and clears the session associated with the current cookie. The `SameSite` attribute on the cookie matters: a value of `Strict` may block the cookie on this cross-site request, so deployments using front-channel logout often choose `Lax` and test the behaviour.

Front-channel logout depends on the browser loading the provider page. If the user closes the browser, the notification may not arrive. Back-channel logout is more reliable where the provider supports it.

## Python Implementation

### RP-Initiated Logout Route

Purpose: implement the sign-out endpoint in Flask. Prerequisites: Python 3.9 or later. Dependencies: `Flask`, `requests`, `secrets`. Installation: `python -m pip install Flask requests`. The end-session address, post-logout address, and issuer come from environment variables; the ID token is held in the session record only for the duration of the login flow and should be discarded afterwards.

```python
import os
import secrets
import requests
from flask import Flask, session, redirect, request

app = Flask(__name__)
app.secret_key = os.environ["SESSION_SIGNING_KEY"]
END_SESSION = os.environ["OIDC_END_SESSION_ENDPOINT"]
POST_LOGOUT = os.environ["OIDC_POST_LOGOUT_URI"]
REVOCATION = os.environ.get("OIDC_REVOCATION_ENDPOINT")
sessions = {}

@app.route("/logout")
def logout():
    sid = session.get("sid")
    record = sessions.pop(sid, None) if sid else None
    session.clear()
    if record and REVOCATION and record.get("refresh_token"):
        try:
            requests.post(
                REVOCATION,
                data={"token": record["refresh_token"]},
                timeout=10,
            )
        except requests.RequestException:
            pass
    state = secrets.token_urlsafe(32)
    logout_states[state] = True
    params = {
        "post_logout_redirect_uri": POST_LOGOUT,
        "state": state,
        "client_id": os.environ["OIDC_CLIENT_ID"],
    }
    query = "&".join(f"{k}={requests.utils.quote(str(v))}" for k, v in params.items())
    return redirect(END_SESSION + "?" + query)

logout_states = {}

@app.route("/logout/callback")
def logout_callback():
    state = request.args.get("state", "")
    if not logout_states.pop(state, None):
        raise ValueError("Unexpected logout callback")
    return "Signed out"
```

Explanation. The local record is deleted and the cookie cleared before the redirect. The refresh token is revoked when one was stored. A random state is kept in a short-lived dictionary and checked on return. Expected behaviour is a redirect to the provider and a confirmation page after the callback.

Error handling: a revocation failure is logged and does not block logout. An unexpected state raises an error. Security considerations: never log the token hint or refresh token. Limitations: the state dictionary is in memory and should be a shared store with an expiry in production.

### Back-Channel Handler

Purpose: validate a logout token and delete matching sessions. Prerequisites: `PyJWT`, `requests`, and the provider's JWK Set address.

```python
import jwt
import requests
import os

JWKS_URI = os.environ["OIDC_JWKS_URI"]
ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
seen_jti = set()

def handle_logout_token(body):
    keys = requests.get(JWKS_URI, timeout=10).json()["keys"]
    header = jwt.get_unverified_header(body)
    key_data = next(k for k in keys if k.get("kid") == header.get("kid"))
    key = jwt.algorithms.RSAAlgorithm.from_jwk(key_data)
    claims = jwt.decode(
        body, key, algorithms=["RS256"],
        issuer=ISSUER, audience=CLIENT_ID,
        options={"require": ["iss", "aud", "exp", "iat", "jti", "events"]},
    )
    if "http://schemas.openid.net/event/backchannel-logout" not in claims["events"]:
        raise ValueError("Not a logout event")
    if claims["jti"] in seen_jti:
        raise ValueError("Replayed logout token")
    seen_jti.add(claims["jti"])
    return claims.get("sub"), claims.get("sid")
```

Expected output is a tuple of subject and optional session identifier. The caller then deletes matching records from the session store. Security considerations: use a shared one-time store for `jti` in production. Limitations: the example selects the first matching key without filtering by use; add the filters from [[26-Key-Rotation]].

## Node.js Implementation

Purpose: implement logout in Express. Prerequisites: Node.js 18 or later and `express-session`.

```javascript
import session from "express-session";
import { randomBytes } from "node:crypto";

app.use(session({
  name: "__Host-oidc.sid",
  secret: process.env.SESSION_SIGNING_KEY,
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, secure: true, sameSite: "lax", path: "/" },
}));

app.get("/logout", (req, res) => {
  const state = randomBytes(32).toString("base64url");
  req.session.destroy(() => {
    res.clearCookie("__Host-oidc.sid", { path: "/" });
    const params = new URLSearchParams({
      post_logout_redirect_uri: process.env.OIDC_POST_LOGOUT_URI,
      state,
      client_id: process.env.OIDC_CLIENT_ID,
    });
    res.redirect(process.env.OIDC_END_SESSION_ENDPOINT + "?" + params);
  });
});
```

Expected behaviour is a cleared cookie and a redirect. Security considerations: the state must be stored in a short-lived record because the session is destroyed. Limitations: token revocation is not shown in this snippet.

## Logout Token Validation in Depth

A logout token is a JWT, so it is validated with the same discipline as an ID token. The signature must be verified with a key from the provider's JWK Set. The algorithm must be on the application's allow-list. The issuer and audience must match configuration. The expiration and issued-at times must be acceptable with a small leeway.

The `events` member is a JSON object whose key names the event type. For back-channel logout the key is `http://schemas.openid.net/event/backchannel-logout` with an empty object as its value. The application must confirm that key exists. A JWT with a different event, or with no events member, must be rejected.

The token must contain either a `sub` claim or a `sid` claim, and may contain both. The subject identifies the user at the provider. The session identifier identifies a particular provider session. The application uses whichever value is present to find local sessions to delete. A token with neither claim is invalid.

The `jti` claim is required. It uniquely identifies the logout token and must be tracked for one-time use. An attacker who captures a logout token could otherwise replay it to sign a user out repeatedly, which is a denial of service. Store recent identifiers with an expiry that exceeds the token lifetime.

A nonce must not appear in a logout token. Its presence is a reason to reject the message, because it indicates a token built for a different purpose.

## Token Revocation Details

OAuth 2.0 token revocation is defined in RFC 7009 and the address is advertised as `revocation_endpoint` in discovery. The client posts the token value with a `token_type_hint` such as `access_token` or `refresh_token`, and authenticates as usual. The provider invalidates the token and, when it is a refresh token, may invalidate the chain derived from it.

Revocation is not the same as deleting the local session. Both are needed. Local deletion stops the user from continuing in the application immediately. Revocation stops a token that the attacker already captured from being used elsewhere.

A revocation request must not block the logout if the provider is unreachable. Delete the local session first, attempt revocation with a short timeout, log a failure, and continue. The user's session is already ended locally, which is the security-critical outcome.

Do not keep tokens in the session solely for revocation if your design can avoid it. A refresh token may be stored in a protected server-side token store keyed by the session. If you do store it, never place it in a cookie or a log, and delete it when the session ends.

## Post-Logout Redirect Safety

The post-logout redirect address must be registered with the provider and compared exactly. A provider that accepts an arbitrary value creates an open redirect. An attacker could craft a logout link that sends the user to a lookalike site after the legitimate provider session ends.

The state value binds the callback to a request the application started. Store it in a short-lived record before redirecting, because the application session is about to be destroyed. On the callback, consume the value and show a confirmation only when it matches.

After the redirect, the application should confirm that no session record exists for the browser. If a record was recreated by a race or by another tab, delete it again. A confirmation page that says signed out while a session still exists is a serious user-facing error.

## Front-Channel Cookie Behaviour

Front-channel logout relies on the browser sending the application cookie on a cross-site request. The `SameSite` attribute controls that behaviour. `Strict` blocks the cookie on cross-site navigation and will break front-channel logout. `Lax` permits top-level navigation and generally allows the hidden frame or image request used by the provider, though browser behaviour varies.

Test front-channel logout in the browsers your application supports. If the cookie is not sent, the handler cannot identify the session and cannot clear it. Back-channel logout avoids this dependency because it does not use the browser.

The logout address should accept only GET requests, require no authentication body, and perform no state-changing action beyond session deletion. It must not redirect to arbitrary addresses. Keep the response small because the provider embeds it in a page.

## Testing All Three Paths

Purpose: verify that logout ends both sessions and that notifications work. Prerequisites: a local provider with an RP-initiated, back-channel, and front-channel enabled client, plus synthetic users.

Procedure. Sign in as `alice-test`. Start RP-initiated logout and confirm that the application cookie is cleared, the local record is gone, and a new login at the provider requires credentials. Next, sign in again and trigger logout from the provider administration interface. Confirm that the application session is removed through the back-channel handler. Finally, enable front-channel logout for a second application and repeat.

Expected output format is a table of session states before and after each action. Error handling: a missing state error means the callback was unsolicited. A validation error on the logout token means the provider configuration or key set is wrong. Security considerations: use only synthetic accounts. Limitations: browser SameSite behaviour differs between versions; test in the target browser.

## Monitoring

Log logout events with a flow identifier, the issuer, the client identifier, and the outcome. Do not log token values. Track the number of local sessions deleted, the number of back-channel notifications accepted, the number rejected, and revocation failures.

A replayed logout token should trigger an alert. A burst of back-channel notifications for one user may indicate an administrator ending sessions or an attacker with provider access. A rise in revocation failures suggests network or configuration trouble at the provider.

Review the logs periodically to confirm that every provider logout event results in local session deletion. A gap means one of the three paths is misconfigured.

## Comparison of Logout Paths

The following table summarises the three paths and when each is useful.

| Path | Who initiates | How the application learns | Main dependency |
|---|---|---|---|
| RP-initiated | The application | The user returns from the provider | Registered post-logout address and state |
| Back-channel | The provider | Direct POST with a logout token | Server-to-server connectivity and token validation |
| Front-channel | The provider | Browser loads a registered address | Browser sends the session cookie cross-site |

A complete deployment supports RP-initiated logout for its own sign-out button and back-channel logout for provider initiated events. Front-channel logout is a fallback for providers that do not offer back-channel support. Supporting all three gives the best coverage because no single path works in every situation.

## Session Identifier Correlation

A back-channel logout token may carry a `sid` value that identifies the provider session. If the application stored that value at login, it can delete only the sessions created from that provider session and leave other sessions for the same user intact. Store the `sid` claim from the ID token when the provider issues it.

If no `sid` is available, delete all sessions whose issuer and subject match the token. That is broader but safe. A user with several browsers will be signed out everywhere, which is usually acceptable for a security event.

Add an index from issuer and subject to session identifiers in the store. The logout handler then finds records quickly without scanning. Keep the index consistent when sessions expire, so it does not grow without limit.

## Failure Handling

A logout must end the local session even if every remote step fails. Write the local deletion first and treat remote failures as secondary. Show a confirmation that distinguishes local success from provider failure if the provider endpoint is unreachable.

If the state check fails on the callback, do not treat the logout as failed in a way that recreates the session. The session is already gone. Show a generic confirmation and log the mismatch for investigation.

If a back-channel token fails validation, return an error status to the provider and do not delete any sessions. Accepting an invalid logout token would let an attacker sign users out. Log the issuer, audience, and reason, but not the token.

## Common Mistakes

The first mistake is deleting only the provider session. The second is accepting any post-logout redirect address. The third is skipping the state check on the callback. The fourth is processing a back-channel logout token without validating it.

The fifth mistake is replaying an old logout token. The sixth is clearing the cookie but leaving the server record. The seventh is logging the token hint. Each mistake leaves a session active or creates a new attack surface.

An eighth mistake is accepting a logout token without checking the `events` member. A validly signed JWT of another type must not trigger session deletion. A ninth is using `SameSite=Strict` while depending on front-channel logout. Test the cookie behaviour before choosing that value.

A tenth is destroying the session record before storing the logout state, which makes the callback impossible to validate. Store the state in a separate short-lived record that survives the session destruction.

## Final Review Points

Review the logout handler as three independent operations. Local session deletion must be immediate and complete. Provider coordination must use registered addresses and checked state. Incoming logout notifications must be validated like any other signed token.

Run the test matrix after any change to the session store, because logout depends on the same records that login created. Confirm that a user cannot continue in the application after any of the three paths, and that an unexpected callback cannot create a new session.

### Logout State Machine

It helps to model logout as three independent states. The application session is either present or gone. The provider session is either present or gone. Each registered client's session is either present or gone. A complete logout moves all three to gone, but the paths can fail independently.

The application controls its own state directly. It controls the provider state only by redirecting the browser and hoping the provider honours the request. It controls other clients' state only by relying on provider notifications. This asymmetry explains why local deletion is mandatory and why provider coordination is a best effort that must be monitored.

Design the callback page to report what succeeded. If the provider logout failed, say so. If a back-channel notification was rejected, record it and alert. A user who sees a confirmation while a provider session remains will be silently signed back in later, which damages trust.

### ID Token Hint Handling

Keep the ID token available for the duration of the application session if the provider requires a token hint at logout. Store it in the server-side record, not in the cookie. When logout starts, read it from the record before deleting the record. Passing a stale or malformed token hint will cause the provider to ignore the logout request.

If the provider supports logout without a hint, prefer to send a client identifier and a subject hint instead. That avoids keeping an authentication token longer than necessary. Check the provider documentation for the accepted forms and record the choice in configuration.

Never log the token hint. It is a signed artefact that can reveal the subject and issuer, and in some deployments it may be accepted as a login proof by a misconfigured client.

### Revocation Endpoints

The revocation endpoint address comes from discovery. Authentication at that endpoint follows the same client authentication rules as the token endpoint. A confidential client supplies its secret or private key JWT; a public client supplies what it can and relies on PKCE-bound tokens.

A revocation response is usually an empty HTTP 200. Treat any 2xx status as success. A 401 means client authentication failed, which is a configuration problem. A 400 often means an unsupported token type hint. Log the status without the request body.

Revocation is not available for ID tokens. Their short lifetime is the control. Do not attempt to pass an ID token to the revocation endpoint; the provider will reject it, and the attempt may be logged as an anomaly.

### Multi-Application Considerations

A single sign-on estate has several applications. When a user signs out of one, the others may still hold sessions. RP-initiated logout should be paired with back-channel notifications so that the provider tells every registered client to clear its session.

Register a distinct back-channel address for each client. The notification arrives without a browser cookie, so the address and the signed token are the only identifying inputs. Validate the audience against that client's identifier. A token intended for another client must not clear sessions in this application.

A user may hold several sessions in one application, for example in two browsers. Delete all sessions matching the subject when no session identifier is available. If the provider supplies one, delete only that session. Keep the index from subject to session identifiers current so that the handler does not need a full scan.

### Testing and Evidence

Run the three paths in sequence and record the state of both sessions after each. Use `alice-test` and `bob-test` only. Include a negative test for each validation gate on the back-channel token: signature, issuer, audience, time, event, and identifier replay.

Do not paste raw tokens or cookies into the report. Record the rejection reason, the provider version, and the observed cookie attributes. All output described in this note is illustrative; code is `NOT_TESTED` until you run it in the lab.

## Summary

Logout deletes the application session and cookie first, revokes held tokens, then redirects to the provider end-session endpoint with a registered post-logout address and a checked state. Back-channel and front-channel logout let the provider notify applications; both require validation and one-time handling. Keep tokens out of logs and test all three paths in a local lab.

## References

- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [Flask documentation](https://flask.palletsprojects.com/) — Flask contributors. Accessed 2026-11-27.
