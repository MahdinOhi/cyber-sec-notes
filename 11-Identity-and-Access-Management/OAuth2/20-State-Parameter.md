---
title: State Parameter
module: Identity and Access Management
category: OAuth 2.0
difficulty: Beginner
tags:
  - oauth-2.0
  - csrf
  - authorization-code
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# State Parameter

> [!info]+ Key idea
>
> The state parameter is a random value that a client creates before an authorization request and checks when the response returns. It lets the client prove that it started the transaction, so an attacker cannot trick it into accepting a response that belongs to a different browser session. RFC 9700 requires state (or an equally effective mechanism) for authorization requests that carry a user credential.

## 1. Introduction: why a random value is needed

OAuth 2.0 (RFC 6749) is an authorization framework. It lets an application (the client) obtain limited access to a resource on behalf of a user (the resource owner) without learning the user's password for that resource. The protocol moves the user to an authorization server (AS), which authenticates the user and returns a short-lived credential called an authorization code to the client. The client exchanges that code at the token endpoint for an access token.

The weak point in this design is the round trip through the browser. The authorization request leaves the client, goes through the user's browser to the AS, and the response comes back through the browser to a registered callback URL (the redirect URI). Anything that can influence the browser can also try to inject a response. An attacker does not need to read the authorization code to cause harm. The attacker only needs the victim's browser to deliver a code that the attacker chose, so that the victim's client binds the attacker's account or privileges into the victim's session. This class of attack is called cross-site request forgery (CSRF). In the OAuth context it is often called login CSRF or code injection.

> [!warning]+ OAuth 2.0 is not an authentication protocol
>
> OAuth 2.0 delegates authorization. It does not, by itself, tell the client who the user is. The state parameter protects the integrity of the delegation transaction. It does not authenticate the user. OpenID Connect adds an ID token for authentication. See [[20-State-Parameter]] and the OpenID Connect notes for the distinction.

The state parameter is the oldest and simplest defense. RFC 6749 Section 10.12 recommends it for CSRF protection, and RFC 9700 (the current Security Best Current Practice, BCP 240, January 2025) raises it to a requirement for flows where the user is redirected. A related mechanism, PKCE ([[15-PKCE]]), also binds the response to the client that started the flow, but state and PKCE solve different problems. State binds the response to a browser session. PKCE binds the code exchange to the client instance that created the challenge.

## 2. What the state parameter is

State is an opaque string that the client generates before it sends the user to the authorization endpoint. The client includes it in the authorization request as the `state` query parameter. The authorization server copies the value unchanged into the response when it redirects back to the client.

> [!important]+ The server does not interpret state
>
> The authorization server treats state as an opaque value. It stores it, echoes it, and does not read it. All validation happens in the client. This is why state is described as a client-side anti-CSRF token.

The value must be unguessable. In practice this means at least 128 bits of entropy from a cryptographically secure random number generator, encoded so that it survives a URL query string without transformation. Base64url encoding (URL-safe, no padding) is the usual choice. A counter, a timestamp, or a hash of the user name is not acceptable, because an attacker can guess or compute it.

The client must bind state to the user's browser session. A common implementation stores state in a server-side session record, or in an encrypted, authenticated cookie that is tied to the session. The client then compares the state returned in the callback with the stored value. If they differ, the client rejects the response and does not exchange the code.

> [!note]+ Single use
>
> State should be single use. After a successful comparison, the client removes it from the session. This prevents a captured response from being replayed into a second callback.

## 3. The authorization request and response

A typical authorization request with state looks like this. The example uses an authorization code flow with PKCE, which is the modern default.

```http
GET /authorize?response_type=code
    &client_id=lab-web-client
    &redirect_uri=https%3A%2F%2Fapp.example.test%2Foauth%2Fcallback
    &scope=read%3Aprofile
    &state=x9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: as.example.test
```

The authorization server authenticates the user, asks for consent if needed, and redirects back:

```http
HTTP/1.1 302 Found
Location: https://app.example.test/oauth/callback
    ?code=8xLOxBtZp8
    &state=x9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1
```

The client reads `state` from the callback and compares it, byte for byte, with the value stored for this browser session. Only then does it exchange `code` at the token endpoint.

### 3.1 Message flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Client app
    participant S as Client session store
    participant A as Authorization server

    C->>S: Store random state for this session
    C->>B: Redirect to authorization endpoint with state
    B->>A: GET /authorize with state
    A->>B: 302 to redirect_uri with code and state
    B->>C: GET callback with code and state
    C->>S: Read stored state
    C->>C: Compare returned state with stored state
    C->>A: POST /token with code, verifier, credentials
    A->>C: Access token and refresh token
```

The diagram shows the critical property: state returns through the same browser that started the flow, and the client checks it against a value it kept privately. An attacker who injects a code into a victim's callback cannot also supply the victim's stored state.

## 4. The attack that state prevents

Consider a client that accepts any authorization response arriving at its callback URL. The attacker performs these steps.

1. The attacker starts an authorization flow with the same client and the same redirect URI, using an account the attacker controls at the authorization server.
2. The authorization server issues a code for the attacker's account and sends it to the registered callback URL.
3. The attacker does not complete the flow in their own browser. Instead they induce the victim's browser to visit the callback URL with that code, for example by placing a crafted link or an automatically loading image on a page the victim visits.
4. The victim's client receives the code, exchanges it, and creates a session that is associated with the attacker's account.

The result is login CSRF. The victim believes they are logged in as themselves. In reality their session is tied to the attacker's identity. Any data the victim then enters may be written into the attacker's account. In an enterprise application, the reverse is also possible: the victim's client can be tricked into using a token with privileges the attacker chose.

With state, step 4 fails. The injected callback carries the attacker's state value, not the victim's stored state. The client compares the two, finds a mismatch, and drops the response. No token is issued, no session is created.

> [!note]+ State does not hide the code
>
> State is not a secret that protects confidentiality of the code. It is an integrity check. An attacker may see the code in a referrer header or browser history. PKCE and exact redirect URI matching address code interception. See [[26-Authorization-Code-Injection]] and [[28-CSRF-and-Open-Redirectors]].

## 5. Generating and validating state correctly

A correct implementation has four rules.

1. Generate state with a cryptographically secure random source before sending the user to the authorization server. Use at least 16 bytes (128 bits) of randomness.
2. Store state in a location that the browser cannot rewrite at will. A server-side session record is best. An encrypted, authenticated cookie is acceptable when the client is a browser application with no server session.
3. Send state on every authorization request, including silent or background renewals that involve a redirect.
4. On the callback, require that state is present, that a stored value exists, and that the two match using a constant-time comparison. Then delete the stored value.

The constant-time comparison matters in principle because state is a secret value. In practice the greater risk is a sloppy comparison such as a prefix check or a case-insensitive match. Compare the full decoded string exactly.

### 5.1 Flask example with Authlib

This example uses Flask and the maintained Authlib library. Authlib handles the authorization request construction and token exchange. The application supplies state generation and validation. All values come from environment variables in a real deployment; the literals shown here are synthetic lab values.

```python
import os
import secrets
from flask import Flask, redirect, request, session, url_for
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET_KEY"]  # never a literal in production

oauth = OAuth(app)
as_base = os.environ.get("OAUTH_AS_ISSUER", "https://as.example.test")

oauth.register(
    name="lab_as",
    client_id=os.environ.get("OAUTH_CLIENT_ID", "lab-web-client"),
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),  # None for public clients
    server_metadata_url=f"{as_base}/.well-known/openid-configuration",
    client_kwargs={"scope": "openid profile read:profile"},
)


@app.route("/login")
def login():
    state = secrets.token_urlsafe(32)
    session["oauth_state"] = state
    redirect_uri = url_for("callback", _external=True)
    return oauth.lab_as.authorize_redirect(redirect_uri, state=state)


@app.route("/oauth/callback")
def callback():
    expected = session.pop("oauth_state", None)
    received = request.args.get("state")
    if not expected or not received or not secrets.compare_digest(expected, received):
        return "Invalid state: transaction rejected", 400
    token = oauth.lab_as.authorize_access_token()
    session["access_token"] = token.get("access_token")
    return "Authorization complete"
```

Explanation of the important lines:

- `secrets.token_urlsafe(32)` produces 32 random bytes encoded as a URL-safe string. That is 256 bits of entropy, well above the minimum.
- `session["oauth_state"]` stores the value in the Flask signed session cookie. In a high-security deployment use a server-side session store so the cookie holds only an identifier.
- `authorize_redirect(..., state=state)` adds `state` to the authorization request and uses a fresh `code_verifier` for PKCE when the client is public.
- `secrets.compare_digest` compares the two strings in constant time.
- `session.pop` removes the value so it cannot be reused.

Prerequisites and dependencies: Python 3.10 or newer, Flask 3.x, Authlib 1.x. Install with `pip install flask authlib`. The authorization server must publish metadata at the well-known URL. The client must be registered with the exact callback URL `https://app.example.test/oauth/callback`. This code is `NOT_TESTED` in this environment; it is a lab pattern, not executed output.

Common errors: a missing `session` secret causes Flask to reject the session; a registered redirect URI that differs by one character causes the AS to reject the request; a callback served over plain HTTP will lose the secure cookie in a browser.

### 5.2 Django example

Django stores state in its session framework. The example uses the `authlib` Django integration with a server-side database session.

```python
import os
import secrets
from django.http import HttpResponse, HttpResponseBadRequest
from django.shortcuts import redirect
from authlib.integrations.django_client import OAuth

oauth = OAuth()
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
    client_kwargs={"scope": "read:profile"},
)


def login(request):
    state = secrets.token_urlsafe(32)
    request.session["oauth_state"] = state
    return oauth.lab_as.authorize_redirect(
        request, "https://app.example.test/oauth/callback", state=state
    )


def callback(request):
    expected = request.session.pop("oauth_state", None)
    received = request.GET.get("state")
    if not expected or not received or not secrets.compare_digest(expected, received):
        return HttpResponseBadRequest("Invalid state")
    token = oauth.lab_as.authorize_access_token(request)
    request.session["access_token"] = token["access_token"]
    return HttpResponse("Authorization complete")
```

Explanation: `request.session` is backed by Django's session engine. Set `SESSION_COOKIE_SECURE = True`, `SESSION_COOKIE_HTTPONLY = True`, and `SESSION_COOKIE_SAMESITE = "Lax"` in settings. The callback view deletes state before any token exchange so a failure cannot leave a reusable value.

## 6. Security analysis

### 6.1 Assets and trust boundaries

The assets in this transaction are the authorization code, the state value, the browser session, and the resulting access token. The trust boundaries are the browser (untrusted in the sense that an attacker may inject requests into it), the authorization server (trusted), and the client callback endpoint (publicly reachable).

State lives only in the client and travels through the browser. An attacker who can read the victim's browser storage may be able to steal state. However, the attacker cannot use stolen state to complete a CSRF attack in the victim's browser unless they can also place the matching code in that browser. The combination of state and exact redirect matching makes this difficult.

### 6.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Login CSRF through injected code | Attacker makes victim's browser visit callback with attacker's code | Random state bound to browser session |
| Replay of an old callback | Attacker resends a captured callback URL | Single-use state deleted on first check |
| Guessing state | Weak or predictable value | 128+ bits from a secure random generator |
| State leakage through referrer | State in URL is copied to third-party referrer headers | Acceptable risk for state; never place tokens in URLs; use Referrer-Policy |
| Mismatch between client instance and session | Multiple tabs start flows at once | Use a dictionary of state values keyed by tab or nonce, not one global slot |

### 6.3 Multiple concurrent tabs

A common bug appears when a user opens two login tabs. Each tab overwrites `session["oauth_state"]`. The first callback then fails. The fix is to store a mapping from state value to request metadata, keyed by state, and to accept any state present in the mapping. Each entry is removed on use and expires after a short lifetime (for example ten minutes). This also limits the damage of a leaked state value.

### 6.4 Interaction with PKCE

PKCE ([[15-PKCE]]) uses a `code_verifier` that stays in the client and a `code_challenge` that travels in the authorization request. PKCE prevents an attacker who intercepts the authorization code from exchanging it, because the attacker lacks the verifier. State prevents an attacker from injecting a response into the wrong session. The two mechanisms are complementary:

- State answers: did this response come from the transaction this browser started?
- PKCE answers: is the party exchanging the code the same party that started the transaction?

RFC 9700 recommends state (or an equivalent binding) plus PKCE for all authorization code flows. In OpenID Connect, the `nonce` parameter adds a third binding for the ID token. See the OpenID Connect notes for `nonce` and `state`.

## 7. Advanced considerations

### 7.1 State in browser-only applications

A single-page application with no server cannot keep a secret session. It can generate state in JavaScript and store it in `sessionStorage`, then compare on the callback. This is better than nothing but weaker than a server-side session, because malicious JavaScript on the same origin can read it. Use a framework that handles this, such as `oidc-client-ts` or `openid-client`, and keep the application free of third-party script injection. Never store state in `localStorage` for a shared device.

### 7.2 State and the `iss` parameter

RFC 9207 defines an `iss` parameter in successful authorization responses. It tells the client which authorization server issued the response, and it helps defeat mix-up attacks ([[27-Mix-Up-Attacks]]). State and `iss` are different controls. State proves session continuity; `iss` proves origin. A robust client checks both. See [[23-Token-Audience-and-Issuer]] for issuer validation on tokens.

### 7.3 Logging and privacy

Do not log state values in plaintext at INFO level. They are short-lived secrets. If a transaction must be traced, log a hash of state together with a timestamp. Do not place state in persistent analytics events.

### 7.4 What state does not fix

State does not fix an open redirector on the client domain ([[28-CSRF-and-Open-Redirectors]]). If the authorization server can be tricked into sending the response to a different endpoint on the client's domain, an attacker who controls that endpoint can read the code. State also does not fix a client that accepts any redirect URI supplied by the user ([[21-Redirect-URI-Validation]]), and it does not fix a public client that omits PKCE. Defense requires the full set of controls described in [[30-RFC-9700-OAuth-Security-BCP]].

## 8. Common mistakes and misconceptions

- Using a constant or a timestamp as state. An attacker can predict it.
- Checking state only when it is present. If the callback omits state, the client must reject it.
- Reusing one state value for the whole browser session. Each transaction needs a fresh value.
- Treating state as a way to transmit application data. It is an integrity token; keep application data in a separate, validated parameter or in the session.
- Believing that state replaces PKCE. It does not.
- Placing state in a cookie without a session binding. An attacker can cause the browser to send a cookie for any request; the value must be tied to a transaction the client initiated.

## 9. Summary

State is a random, single-use value that the client creates before the authorization request and verifies on the callback. It prevents login CSRF and code injection by proving that the response belongs to the browser session that started the flow. Generate it with a secure random source, bind it to the session, compare it exactly, and delete it after use. Combine it with PKCE, exact redirect URI matching, issuer checks, and proper client authentication. State is necessary but not sufficient for a secure OAuth 2.0 deployment.

## 10. Session binding patterns in detail

The quality of a state implementation depends on where the value is stored. Three patterns appear in production systems, each with a different trust model.

The first pattern is a server-side session record. The client writes state into a database or cache entry keyed by a session identifier. The browser holds only an opaque session cookie. This is the strongest pattern because an attacker who can inject a request into the browser cannot modify the stored value. It is also the pattern used by traditional web frameworks such as Django, Rails, and Spring Security. The cost is that the client must maintain session state, which complicates horizontal scaling unless the session store is shared.

The second pattern is an authenticated, encrypted cookie. The client places state inside a cookie that is signed with a server key, so the browser cannot change it without detection. Flask's signed sessions and ASP.NET Core's data protection stack work this way. This pattern removes the shared session store, but it makes revocation harder: a cookie issued before a key rotation stays valid until it expires. Keep the cookie short lived and set the `Secure`, `HttpOnly`, and `SameSite=Lax` attributes.

The third pattern is browser-only storage, used by single-page applications and mobile apps. The app generates state in JavaScript or native code and keeps it in memory or `sessionStorage`. This works, but it places the value in the same execution environment as any script running on the page. If an application loads third-party JavaScript, that code can read state and the authorization code. For this reason, browser-only clients should use a well-maintained client library, avoid third-party scripts on login pages, and prefer the authorization code flow with PKCE.

In all three patterns the lifetime of state should be short. A value that stays valid for hours gives an attacker a long window in which to find a matching code. Five to fifteen minutes is typical for an interactive login. Background or silent flows should use even shorter lifetimes.

### 10.1 Multi-tab and multi-device handling

Users routinely open several tabs that each start an authorization flow. A naive implementation with a single session slot fails in this situation. The correct approach stores a collection of pending transactions. Each entry contains the state value, the redirect URI used, the client identifier, the PKCE verifier reference, and an expiry timestamp. When a callback arrives, the client looks up the state in the collection, checks the expiry, removes the entry, and proceeds.

A dictionary keyed by state is enough for most web applications. The comparison is then a dictionary lookup rather than a string comparison, which is both simpler and safe from timing issues because the key is a high-entropy random value. Expired entries should be removed by a scheduled cleanup task so the collection does not grow without bound.

Multi-device flows need more care. If a user starts a flow on a phone and completes it on a laptop, state stored only in the phone's session will not be present on the laptop. This is intentional: the client should reject such a callback. Cross-device continuation belongs in protocols designed for it, such as the device authorization grant, not in a relaxed state check.

### 10.2 State and logout

Logout flows sometimes reuse the state parameter to bind a logout callback to a browser session. OpenID Connect defines a separate `state` parameter for RP-initiated logout with the same semantics. Keep logout state separate from authorization state. A value stored for login must not be accepted by the logout callback, because the two transactions have different meanings and different redirect URIs. Use distinct session keys such as `oauth_login_state` and `oidc_logout_state`.

## 11. Testing state handling

A client's state handling is easy to test in a lab. The goal is to confirm that the client rejects responses it did not start. Use an isolated authorization server and synthetic accounts only.

1. Start a normal authorization flow and copy the callback URL before following it. Open a private browser window and visit that URL. The client should reject it because the private window has no matching session state. This simulates a stolen authorization response.
2. Start a flow, then modify the `state` parameter in the callback URL to another random string. The client should return an error and must not exchange the code.
3. Remove the `state` parameter entirely from the callback. The client must reject the request. A client that silently continues is vulnerable.
4. Replay the same callback twice. The first request may succeed; the second must fail because state was deleted.
5. Open two tabs, start a flow in each, and complete both. Both should succeed. If the second fails, the implementation uses a single global slot instead of a collection.
6. Start a flow, wait longer than the state lifetime, then complete it. The client should reject the expired transaction.

Record the results as a table in the lab report. Do not record real tokens or codes. The authorization server logs can confirm whether a token endpoint request happened after a rejected callback; a rejection should produce no token request at all.

> [!note]+ Test environment only
>
> Run these checks against a local or authorized test deployment. Injecting callbacks into a production client can create real sessions and may disrupt users. See [[PKCE-Flow-Lab]] and [[Token-Validation-Lab]] for related lab exercises.

## 12. Relation to other OAuth controls

State is one control in a layered design. The table below shows what each nearby control contributes, so that no single mechanism is mistaken for a complete defense.

| Control | Primary question it answers | Specification |
|---|---|---|
| State | Did this response come from the transaction this browser started? | RFC 6749 Section 10.12, RFC 9700 |
| PKCE | Is the party exchanging the code the party that created it? | RFC 7636 |
| Exact redirect URI matching | Was the response delivered to the registered endpoint only? | RFC 6749 Section 3.1.2.3, RFC 9700 |
| Client authentication | Is the client at the token endpoint the registered client? | RFC 6749 Section 2.3, RFC 8705 |
| Issuer identification | Which authorization server produced this response or token? | RFC 9207, RFC 8414 |
| Audience restriction | Is this token intended for this resource server? | RFC 8707, RFC 7519 |

A secure authorization code flow uses all six. Removing state leaves login CSRF. Removing PKCE leaves code interception. Removing exact redirect matching leaves open redirector abuse. Removing client authentication lets an impersonator obtain tokens. Removing issuer checks leaves mix-up attacks. Removing audience checks lets a token be used at the wrong API.

## References

- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 10.12](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [Authlib Documentation — OAuth 2.0 Client](https://docs.authlib.org/en/latest/client/) — Authlib project. Accessed 2026-11-27.
- [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
