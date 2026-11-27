---
title: OIDC Logout Lab
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - lab
  - logout
  - session
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-rpinitiated-1_0.html
  - https://openid.net/specs/openid-connect-backchannel-1_0.html
  - https://openid.net/specs/openid-connect-frontchannel-1_0.html
---

# OIDC Logout Lab

> [!info]+ Key idea
>
> This lab ends a session through all three OpenID Connect logout paths. The reader verifies that local session deletion happens first, that provider logout requires a registered redirect address and checked state, and that back-channel tokens are validated before they are trusted.

## Lab Title

OIDC Logout Lab

## Objective

Implement RP-initiated logout with state, receive and validate a back-channel logout token, observe front-channel logout in the browser, and verify that no application session survives any path. By the end, the reader can explain why the two sessions are independent and how each path coordinates them.

## Difficulty

Advanced. The reader should have completed [[OIDC-Login-Lab]] and [[OIDC-Provider-Setup-Lab]], and read [[39-OIDC-Logout-Implementation]], [[19-RP-Initiated-Logout]], and [[20-Front-Channel-and-Back-Channel-Logout]].

## Estimated Duration

90 to 150 minutes.

## Prerequisites

- The local provider is running with the synthetic realm.
- The confidential client `synthetic-client` has the post-logout redirect address `http://localhost:9000/logged-out` registered.
- A working login application from [[OIDC-Login-Lab]] that creates a local session.
- Python 3.9 or later with Flask, requests, and PyJWT installed.
- A browser and, for back-channel testing, a way to trigger logout from the provider administration console.
- All values supplied through environment variables.

> [!warning]+ Authorized practice only
>
> Use only synthetic users and the local provider. Do not send logout notifications to other systems. Do not record real cookies or tokens in notes.

## Environment

Three components participate. The application on port 9000 holds a local session. The provider on port 8080 holds its own session. The browser carries both cookies and moves between them.

```mermaid
flowchart TD
  B["Browser"] --> A["Application on port 9000"]
  B --> P["Provider on port 8080"]
  P -->|"Back-channel POST"| A
  P -->|"Front-channel frame"| B
  A --> S["Local session store"]
  P --> Q["Provider session store"]
```

RP-initiated logout starts at the application. Back-channel logout travels directly from provider to application. Front-channel logout uses the browser to call a registered address at the application.

## Required Tools

- Python 3.9 or later.
- Flask, requests, and PyJWT. Installation: `python -m pip install Flask requests PyJWT`.
- A browser with developer tools.
- `curl` and `jq` for inspecting metadata.
- Access to the provider administration console for triggering provider initiated logout.

## Setup Instructions

Set the configuration variables.

```bash
export OIDC_ISSUER="http://localhost:8080/realms/synthetic"
export OIDC_CLIENT_ID="synthetic-client"
export OIDC_CLIENT_SECRET="<from your local secret store>"
export OIDC_POST_LOGOUT_URI="http://localhost:9000/logged-out"
export OIDC_END_SESSION_ENDPOINT="$OIDC_ISSUER/protocol/openid-connect/logout"
export OIDC_JWKS_URI="$OIDC_ISSUER/protocol/openid-connect/certs"
export SESSION_SIGNING_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
```

Confirm that discovery advertises the end-session endpoint.

```bash
curl -fsS "$OIDC_ISSUER/.well-known/openid-configuration" \
  | jq -r '.end_session_endpoint'
```

Expected output is the logout address. An empty result means the realm does not have logout enabled.

Register the front-channel and back-channel logout addresses in the client settings if the provider requires it. Use `http://localhost:9000/backchannel-logout` and `http://localhost:9000/frontchannel-logout`.

## Test Identities

| Principal | Username | Email | Purpose |
|---|---|---|---|
| Test user A | `alice-test` | `alice-test@example.invalid` | Logout flow tests |
| Test user B | `bob-test` | `bob-test@example.invalid` | Multi-session test |
| Administrator | `lab-admin` | none | Provider console only |

Use only these fictional identities. Email addresses use the reserved invalid domain.

## Step-by-Step Procedure

1. Sign in as `alice-test` and confirm the application session exists.
2. Start RP-initiated logout from the application and observe the redirect to the provider.
3. Confirm the application cookie is cleared before the browser leaves the site.
4. Confirm the provider requires credentials on the next login attempt.
5. Sign in again and trigger logout from the provider console.
6. Confirm the application session is removed through the back-channel handler.
7. Attempt to replay a captured logout token and confirm rejection by the `jti` store.
8. Sign in as `bob-test` in a second browser session.
9. Trigger front-channel logout and observe the registered address being called.
10. Confirm that both application sessions are gone and that no page can continue with a stale cookie.

## Commands and Code

Purpose: implement RP-initiated logout and a back-channel handler. Prerequisites: setup above. Dependencies: Flask, requests, PyJWT. The code reads all values from environment variables and uses server-side stores suitable for a lab.

```python
import os
import secrets
import jwt
import requests
from flask import Flask, session, redirect, request

app = Flask(__name__)
app.secret_key = os.environ["SESSION_SIGNING_KEY"]
app.config.update(SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SAMESITE="Lax")

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
JWKS_URI = os.environ["OIDC_JWKS_URI"]
END_SESSION = os.environ["OIDC_END_SESSION_ENDPOINT"]
POST_LOGOUT = os.environ["OIDC_POST_LOGOUT_URI"]
sessions = {}
logout_states = {}
seen_jti = set()

@app.route("/logout")
def logout():
    sid = session.get("sid")
    sessions.pop(sid, None)
    session.clear()
    state = secrets.token_urlsafe(32)
    logout_states[state] = True
    params = {
        "post_logout_redirect_uri": POST_LOGOUT,
        "state": state,
        "client_id": CLIENT_ID,
    }
    query = "&".join(f"{k}={requests.utils.quote(str(v))}" for k, v in params.items())
    return redirect(END_SESSION + "?" + query)

@app.route("/logged-out")
def logged_out():
    state = request.args.get("state", "")
    if not logout_states.pop(state, None):
        return "Unexpected logout callback", 400
    return "Signed out"

@app.route("/backchannel-logout", methods=["POST"])
def backchannel_logout():
    body = request.get_data(as_text=True)
    keys = requests.get(JWKS_URI, timeout=10).json()["keys"]
    header = jwt.get_unverified_header(body)
    match = [k for k in keys if k.get("kid") == header.get("kid")]
    if len(match) != 1:
        return "No key", 400
    key = jwt.algorithms.RSAAlgorithm.from_jwk(match[0])
    claims = jwt.decode(
        body, key, algorithms=["RS256"],
        issuer=ISSUER, audience=CLIENT_ID,
        options={"require": ["iss", "aud", "exp", "iat", "jti", "events"]},
    )
    event = "http://schemas.openid.net/event/backchannel-logout"
    if event not in claims["events"]:
        return "Wrong event", 400
    if claims["jti"] in seen_jti:
        return "Replayed logout token", 400
    seen_jti.add(claims["jti"])
    sub = claims.get("sub")
    for sid, record in list(sessions.items()):
        if sub and record.get("subject") == sub:
            del sessions[sid]
    return "", 200

@app.route("/frontchannel-logout")
def frontchannel_logout():
    sid = session.get("sid")
    sessions.pop(sid, None)
    session.clear()
    return "Local session cleared"
```

Explanation. The RP-initiated route deletes the local record before redirecting and stores state separately because the session is destroyed. The callback consumes that state. The back-channel route validates the JWT, checks the event and `jti`, then deletes matching sessions. The front-channel route clears the session identified by the browser cookie.

Expected output format is a confirmation page on RP-initiated logout, an empty HTTP 200 for a valid back-channel token, and a short confirmation for front-channel logout. Error handling: invalid state returns HTTP 400; invalid tokens return HTTP 400 or 401. Security considerations: no token value is logged. Limitations: the stores are in-memory and suitable only for the lab.

Run with `python app.py` on port 9000. Confirm the provider can reach the back-channel address; because both run on the same host, loopback works.

## Expected Results

- RP-initiated logout clears the application cookie and record before redirecting.
- The provider returns the browser to the registered post-logout address with state.
- An unexpected state produces an HTTP 400.
- A back-channel logout token with a valid signature and event causes matching sessions to be deleted.
- A replayed `jti` is rejected.
- A front-channel request clears the session tied to the browser cookie.
- After each path, no protected page is reachable with the old cookie.

## Technical Explanation

The two sessions are independent. The provider session lets the user sign in to several applications without repeating authentication. The application session lets the user keep working in one application. Ending one does not automatically end the other, which is why logout needs explicit coordination.

RP-initiated logout uses the ID token as a hint to identify the provider session. It also uses a registered post-logout address and state to prevent an attacker from crafting a logout link that redirects users to an arbitrary site. The local deletion happens first so that the user cannot continue even if the provider is unreachable.

Back-channel logout is a server-to-server notification. The logout token is a signed JWT. It must be validated like any other token, including issuer, audience, time, event type, and one-time identifier. Without those checks, an attacker could send a forged notification and sign users out.

Front-channel logout uses the browser to call each application. It depends on the browser sending the application cookie on a cross-site request. The `SameSite` attribute affects this; `Lax` generally works while `Strict` can block it. Back-channel logout is more reliable where available.

### Provider Configuration Requirements

A back-channel logout notification is delivered to a registered address. The provider must know that address before it can send the POST request. In the lab, register `http://localhost:9000/backchannel-logout` and `http://localhost:9000/frontchannel-logout` in the client settings. Confirm the support flags in discovery as described in the verification section.

The client must also be registered with the post-logout redirect address. A provider that accepts an arbitrary address becomes an open redirect. The exact string `http://localhost:9000/logged-out` must be registered. A trailing slash difference will cause an error at the provider.

The ID token hint is passed to the end-session endpoint. If the application did not keep the ID token from login, some providers accept a client identifier and a subject hint instead. Check the provider documentation for the supported form. In this lab, keep the ID token in the server-side record for the duration of the session so that the hint is available.

### Testing Order

Run RP-initiated logout first. It is the path the application controls directly, and it confirms that local deletion and state handling work before adding provider notifications. Then test back-channel logout, which exercises token validation. Finally test front-channel logout, which depends on browser cookie behaviour.

If a later test fails, repeat the earlier tests. A change to the session store or cookie attributes can break all three paths at once. Keeping the paths independent makes it easier to locate the fault.

### Local Session Index

The back-channel handler needs to find sessions by subject. The lab code scans the session dictionary, which is acceptable for a handful of records. A production store should maintain an index from issuer and subject to session identifiers. Delete entries from that index when sessions expire so that it does not grow without limit.

If the provider supplies a session identifier claim, store it at login. A back-channel token with that identifier can delete only the affected session, leaving the user's other sessions intact. Without it, delete every session for the subject. The broader action is safe but less precise.

### Cookie Attributes and Logout

Clear the cookie with the same attributes used to set it. The browser matches cookies by name, domain, and path. A cookie created with `Path=/` must be cleared with `Path=/`; otherwise the browser keeps a stale cookie. The `Secure` attribute on a loopback lab can cause the browser to reject the cookie entirely, so confirm the actual cookie behaviour in developer tools before interpreting a failure.

## Verification

Run the following checks and record results.

1. After RP-initiated logout, inspect the `Set-Cookie` header and confirm the cookie is cleared.
2. Confirm the local session store no longer contains the identifier.
3. Confirm the provider requires credentials on the next login.
4. Trigger a back-channel logout and confirm the handler returns HTTP 200.
5. Confirm matching sessions are removed.
6. Replay the same token and confirm an HTTP 400.
7. Trigger front-channel logout and confirm the cookie is cleared in the browser.

A useful diagnostic lists the advertised logout support.

```bash
curl -fsS "$OIDC_ISSUER/.well-known/openid-configuration" \
  | jq '{end_session_endpoint,
         backchannel_logout_supported,
         frontchannel_logout_supported}'
```

Expected output is an object with boolean values for the two notification methods. Security considerations: use only the local provider. Limitations: provider support differs by version.

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| Provider ignores logout | Missing or wrong token hint | Send the ID token from login |
| Callback says unexpected state | State not stored or already used | Store before redirecting |
| Back-channel returns no key | Wrong JWK Set | Confirm `OIDC_JWKS_URI` |
| Back-channel audience error | Wrong client identifier | Copy from registration |
| Front-channel does not clear session | SameSite blocks cookie | Test with `Lax` |
| Session survives logout | Record not deleted | Check store key and cookie |

Change one setting at a time and re-run the affected path.

## Security Considerations

Keep all values synthetic. Do not log the ID token hint, logout token, or session cookie. The state value and `jti` are short-lived security values; store them in a shared, expiring store in production.

The post-logout redirect address must be registered and compared exactly. A provider that accepts arbitrary values creates an open redirect. The state check binds the callback to a request the application started.

A back-channel logout token is a bearer artefact. Track `jti` values with an expiry that exceeds the token lifetime. Reject a token with a nonce, a missing event, or an unexpected subject.

Front-channel logout depends on browser behaviour. Test in every supported browser and version. Never rely on front-channel alone for a security-critical logout.

## Cleanup

Stop the application with `Ctrl+C`. Clear environment variables and delete any token files captured during the lab.

```bash
unset OIDC_END_SESSION_ENDPOINT OIDC_POST_LOGOUT_URI
rm -f /tmp/logout-token.txt
```

On Windows, use `Remove-Item Env:OIDC_END_SESSION_ENDPOINT` and `Remove-Item` for files. When the whole OIDC lab series is complete, stop and remove the provider container as described in [[OIDC-Provider-Setup-Lab]].

## Review Questions

1. Why must the application session be deleted before the provider redirect?
2. What does the post-logout redirect address registration prevent?
3. Why is state needed on the logout callback?
4. What claims must a back-channel logout token contain?
5. Why is one-time tracking of `jti` important?
6. Why does front-channel logout depend on the SameSite cookie setting?
7. Why is back-channel logout more reliable than front-channel logout?

### Notes on Evidence

All expected output in this lab is illustrative. No commands were executed against a live service while writing this note. The code is `NOT_TESTED`. Record your own observations with the provider version and synthetic identities. Do not include raw tokens or cookies in the report.

### Understanding Session Independence

A useful mental model is that the provider session answers whether the user has recently authenticated anywhere, while the application session answers whether this browser may use this application right now. Removing one does not remove the other unless an explicit logout path does so. This is why a user can appear to be signed out of one application yet be signed straight back in without credentials.

When troubleshooting a logout that did not take effect, determine which session survived. If the application cookie is gone but a new login requires no password, the provider session remains. If the cookie still exists, the local deletion failed. These two cases need different fixes.

### Extended Exercises

Add a second application registration and a second client on port 9001. Sign in as `bob-test` in that application and trigger a single provider logout. Confirm that both applications receive the notification and that both sessions are cleared. This demonstrates why logout propagation matters in single sign-on.

Add a negative test for the back-channel handler. Send a JWT signed with a locally generated key and confirm rejection at signature verification. Send a validly signed JWT with the wrong audience and confirm rejection at audience validation. Send a token with a different event name and confirm rejection at the event check. Each case proves a different gate.

### Lab Report Table

| Case | Expected result | Observed result |
|---|---|---|
| RP-initiated logout | Cookie cleared, state checked | |
| Provider login after logout | Credentials required | |
| Back-channel valid token | HTTP 200, sessions removed | |
| Back-channel replayed token | HTTP 400 | |
| Front-channel logout | Local session cleared | |
| Unexpected logout callback state | HTTP 400 | |

## References

- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
