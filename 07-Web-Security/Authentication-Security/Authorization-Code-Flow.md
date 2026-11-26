---
title: Authorization Code Flow
aliases:
  - Authorization Code Grant
  - OAuth Authorization Code
tags:
  - web-security
  - authentication
  - oauth
  - authorization-code
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authorization Code Flow

> [!info]+ Key idea
>
> The Authorization Code flow exchanges a short-lived code for tokens over a server-to-server channel. The code travels through the browser, but the tokens never do. This separation is why it is the most widely recommended OAuth 2.0 grant when paired with PKCE.

## 1. Fundamentals

### 1.1 What the flow accomplishes

The Authorization Code flow lets a client obtain an access token without ever seeing the user's password. The user authenticates directly with the authorization server. The authorization server returns a short-lived authorization code to the client through a browser redirect. The client then exchanges that code for tokens by calling the token endpoint directly. Because the exchange happens server to server, the access token does not pass through the browser.

### 1.2 Why a code is used at all

A beginner may ask why the server does not simply return the access token in the redirect. The reason is exposure. Anything placed in a URL is visible in browser history, server logs, and the Referer header. A code is much safer to expose because it is short-lived, single-use, and useless without the client's authentication and, with PKCE, the original verifier. Tokens are long-lived and powerful, so they must stay on the protected back channel.

### 1.3 When to use the flow

Use Authorization Code for any client that can make a direct HTTPS request to the authorization server, which includes almost every application. Always add PKCE. This includes server web apps, single-page apps, mobile apps, and native apps, as recommended by RFC 8252 and current best practice. See [[PKCE]].

### 1.4 Terminology specific to the flow

- Authorization code: a short-lived credential issued by the authorization server and redeemable once at the token endpoint.
- Redirect URI: the exact client URL to which the authorization server sends the browser with the code.
- Response type: the `response_type=code` parameter that requests a code.
- Code challenge and verifier: the PKCE values that bind the code to the client instance that started the flow.

## 2. Architecture and Technical Internals

### 2.1 The complete sequence

The flow involves the resource owner's browser, the client, and the authorization server. The following sequence diagram shows the messages in order.

```mermaid
sequenceDiagram
  participant U as Resource Owner Browser
  participant C as Client Application
  participant AS as Authorization Server
  U->>C: User clicks Sign in
  C->>U: Redirect to authorization endpoint with state and code challenge
  U->>AS: GET authorization endpoint with request parameters
  AS->>U: Show login and consent screen
  U->>AS: Submit credentials and approve
  AS->>U: 302 redirect to client with code and state
  U->>C: GET callback with code and state
  C->>AS: POST token endpoint with code verifier and client auth
  AS->>C: JSON with access token and optional refresh token
  C->>U: Establish application session
```

Reading the diagram: the browser carries the authorization request and the code, but the token stays on the direct client-to-server line. The client checks that the returned `state` matches the one it saved before it redeems the code.

### 2.2 Step-by-step message detail

#### Step 1: Authorization request

The client redirects the browser to the authorization endpoint with query parameters.

```http
GET /authorize?response_type=code&
client_id=demo-client&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=read%3Aprofile&
state=random-state-value&
code_challenge=EXAMPLE-CHALLENGE&
code_challenge_method=S256 HTTP/1.1
Host: auth.localhost
```

Parameter meanings:

- `response_type=code` requests an authorization code.
- `client_id` identifies the registered client.
- `redirect_uri` states where to send the browser. It must exactly match a registered URI.
- `scope` lists the requested permissions, separated by spaces.
- `state` is a random value bound to the browser session to prevent cross-site request forgery.
- `code_challenge` and `code_challenge_method` are the PKCE values.

#### Step 2: Authentication and consent

The authorization server authenticates the user. It may use a password, a passkey, or another method. It then shows a consent screen listing the requested scopes. The user approves or denies. If the user is already authenticated and has previously approved the same scopes for the same client, the server may skip the screens.

#### Step 3: Authorization response

The server redirects the browser back to the client with the code and the original `state`.

```http
HTTP/1.1 302 Found
Location: http://127.0.0.1:8000/callback?code=EXAMPLE-CODE&state=random-state-value
```

The code is opaque to the client. It has no meaning until it is exchanged.

#### Step 4: Callback validation

The client receives the callback. Before doing anything else, it must compare the `state` parameter with the saved value. If they differ, the client must reject the request. This check prevents an attacker from injecting a code into the client. See [[State-and-Nonce]].

#### Step 5: Token request

The client makes a direct POST to the token endpoint.

```http
POST /token HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded
Authorization: Basic ZGVtby1jbGllbnQ6RVhBTVBMRS1TRUNSRVQ=

grant_type=authorization_code&
code=EXAMPLE-CODE&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
code_verifier=EXAMPLE-VERIFIER
```

For a public client there is no `Authorization` header. The PKCE verifier takes the place of client authentication. The `redirect_uri` must be identical to the one used in step 1. The authorization server verifies the code, the client identity, the redirect URI, and the code verifier.

#### Step 6: Token response

The server returns the token JSON.

```json
{
  "access_token": "EXAMPLE-ACCESS-TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "EXAMPLE-REFRESH-TOKEN",
  "scope": "read:profile"
}
```

The client stores these values safely and starts an application session. It never puts the access token in a URL.

### 2.3 Code properties

RFC 6749 requires that codes be short-lived and single-use. Best practice limits lifetime to about ten minutes or less and recommends one minute. The code must be bound to the client ID and the redirect URI. PKCE binds it further to the client instance. Authorization servers should invalidate a code if it is redeemed twice, and should treat reuse as a possible theft signal.

### 2.4 Error responses

If the user denies access, the authorization server redirects with an error parameter instead of a code.

```http
HTTP/1.1 302 Found
Location: http://127.0.0.1:8000/callback?error=access_denied&state=random-state-value
```

The client must still validate `state` on an error response. Token endpoint errors use a JSON body with `error` and `error_description`, as defined in RFC 6749.

## 3. Security Analysis

### 3.1 Authorization code interception

An attacker who can read the browser redirect may capture the code. Without PKCE, the attacker could redeem the code if they also know the client credentials or if the client is public. The mitigation is PKCE, which ties the code to the verifier that only the legitimate client holds. RFC 7636 was written specifically for this threat. See [[PKCE]].

### 3.2 Cross-site request forgery on the callback

If the client does not use `state`, an attacker can cause the victim's browser to hit the callback with the attacker's code. The client would then associate the victim's session with the attacker's account. This is a login CSRF attack. A random `state` bound to the browser session stops it. The value must be unpredictable and checked with exact comparison.

### 3.3 Redirect URI abuse

If the authorization server allows a wildcard or unregistered redirect URI, an attacker can arrange for the code to be delivered to their own site. Exact matching of the registered URI is required. Open redirects on the client domain are also dangerous because the code can be forwarded. See [[Redirect-URI-Validation]].

### 3.4 Code replay and brute force

An attacker may try to redeem a code more than once or guess codes. High-entropy codes and single-use enforcement stop this. Servers should log repeated redemption attempts.

### 3.5 Mix-up attacks

When a client talks to more than one authorization server, an attacker can substitute one server's response for another. The client might send its code or credentials to the wrong server. The mitigation is to bind each request to a specific issuer and to validate issuer information in the response. OpenID Connect clients should check the `iss` value during code exchange. See [[OAuth-Security-Threats]].

### 3.6 Impact

A successful code attack yields tokens for the client, which may allow access to the user's data within the granted scopes. If the flow is used for sign-in through OpenID Connect, it can lead to account takeover. The deprecated implicit grant is more exposed than Authorization Code because it returns tokens directly in the URL; current best practice forbids it.

### 3.7 Detection and prevention summary

Detect by logging request parameters, callback validation failures, code redemption failures, and reuse attempts. Prevent with PKCE, random `state`, exact redirect matching, short code lifetime, single-use codes, and no tokens in the front channel.

## 4. Practical Implementation

### 4.1 Building and validating the request in Python

The following local-lab function builds an authorization request and later validates the returned state.

```python
import secrets
import urllib.parse

def make_request(session, authorize_url, client_id, redirect_uri):
    state = secrets.token_urlsafe(32)
    session["oauth_state"] = state
    query = urllib.parse.urlencode({
        "response_type": "code",
        "client_id": client_id,
        "redirect_uri": redirect_uri,
        "scope": "read:profile",
        "state": state,
    })
    return authorize_url + "?" + query

def validate_callback(session, returned_state):
    saved = session.pop("oauth_state", None)
    if not saved or not secrets.compare_digest(saved, returned_state):
        raise ValueError("Invalid state")
```

Explanation: `make_request` stores a random state in the server-side session and builds the URL with correct encoding. `validate_callback` removes the saved state and compares it with a constant-time comparison. Using `pop` makes the state single-use. The expected input is the value from the callback query string. A common error is to compare state values with a plain equality check that leaks timing, or to forget to remove the saved value.

### 4.2 Vulnerable and corrected callback handling

Here is a vulnerable callback that trusts the incoming code and state.

```python
# Vulnerable: no state check, code used directly.
def vulnerable_callback(code, state):
    token = exchange_code(code)
    return token
```

Here is the corrected version with a state check and scoped variables.

```python
# Corrected: validates state before exchanging the code.
def safe_callback(session, code, returned_state):
    saved = session.pop("oauth_state", None)
    if not saved or not secrets.compare_digest(saved, returned_state):
        raise ValueError("State mismatch, reject callback")
    return exchange_code(code, redirect_uri="http://127.0.0.1:8000/callback")
```

The first function accepts any code, which permits login CSRF and code injection. The second function validates the state and uses a fixed redirect URI. Both depend on an `exchange_code` helper that performs the back-channel POST described in Section 2.2.

### 4.3 Verifying the flow with curl

The following template exchanges a code against a local server. The values are placeholders.

```bash
curl -s -X POST http://127.0.0.1:9000/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d grant_type=authorization_code \
  -d code=EXAMPLE-CODE \
  -d redirect_uri=http://127.0.0.1:8000/callback \
  -d client_id=demo-client \
  -d code_verifier=EXAMPLE-VERIFIER
```

Explanation: the command sends one form parameter per `-d` flag. A confidential client would add an `Authorization: Basic` header. The expected output is a token JSON object. No real captured output is shown, because the result depends on a running lab server. Common errors are a code that has already been redeemed, a redirect URI mismatch, and a missing verifier.

### 4.4 Lab verification checklist

1. Start a local authorization server and client on `127.0.0.1`.
2. Confirm that the callback with a wrong `state` is rejected.
3. Confirm that redeeming the same code twice fails.
4. Confirm that a token exchange with a different redirect URI fails.
5. Confirm that the access token never appears in a browser URL.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Authorization Code with PKCE as the default

Current security guidance recommends PKCE for every client using the Authorization Code flow, not only public clients. PKCE adds a per-request secret even when the client has a static secret, which limits code interception damage. Readers should treat "Authorization Code" and "PKCE" as a single modern pattern. See [[PKCE]].

### 5.2 Browser-based apps and token storage

Single-page applications face a hard problem: any token in JavaScript can be stolen by cross-site scripting. The recommended pattern is either a BFF that holds tokens in a server-side session, or a browser app that keeps tokens in memory only and uses a secure refresh strategy. Tokens must not be stored in local storage for sensitive applications. See [[Token-Theft-and-Storage]].

### 5.3 Native apps and loopback redirects

RFC 8252 recommends that native apps use a loopback redirect on `127.0.0.1` or a claimed HTTPS redirect, and that they use PKCE. A loopback redirect keeps the code on the local machine. Custom URL schemes are weaker because another app can register the same scheme. This is why many desktop tools bind a temporary local listener.

### 5.4 Authorization server implementation concerns

At scale, the authorization server must handle code storage and cleanup, replay detection across distributed nodes, rate limiting of the token endpoint, and protection of signing keys. Codes may be stored in a shared cache with a short time to live. Reuse detection should be atomic to avoid race conditions.

### 5.5 Research and standards direction

The OAuth 2.0 Security Best Current Practice document deprecates the implicit grant and the password grant and requires PKCE for code flows. The draft OAuth 2.1 incorporates these rules. Research continues into proof-of-possession tokens, which would make a stolen token unusable without a private key. Until such tokens are standard, bearer tokens with short lifetimes remain the norm.

## 6. Worked Examples and Deeper Analysis

### 6.1 Why the implicit grant was replaced

Older applications used the Implicit grant, where the authorization server returned an access token directly in the URL fragment. The client read it with JavaScript. This avoided a token endpoint call, which was convenient for early single-page apps. It also exposed the token to browser history, logs, and any script running on the page. There was no robust way to bind the token to the client instance.

The Authorization Code flow with PKCE replaced it. A code travels through the browser, but the token does not. PKCE proves that the client redeeming the code is the one that requested it. Current best practice forbids the implicit grant for new applications. A reader may still see it in legacy code and should plan a migration.

### 6.2 Code lifetime and single use

A code should live for a very short time. RFC 6749 does not fix a number, but best practice suggests about one minute and no more than ten. The shorter the lifetime, the smaller the window for interception and replay.

Single use is equally important. The authorization server must mark a code as consumed atomically when it is redeemed. In a distributed deployment, two token endpoint instances might receive the same code at nearly the same time. A shared store with an atomic check-and-set operation prevents both from succeeding. Reuse should be logged as a possible attack, and the server should consider revoking tokens issued from the original code.

### 6.3 Handling callback errors well

The callback may carry an error instead of a code. Common values include `access_denied`, `invalid_scope`, and `server_error`. The client must validate `state` even on an error response. A client that skips state checking on errors opens a smaller but real injection path.

The client should show a clear message and avoid retrying automatically in a loop. Automatic retries can amplify an attack or lock out a user. Log the error code and request identifier, but never log the full URL if it might contain sensitive parameters.

### 6.4 Case study: code replay across instances

A provider runs three token endpoint instances with separate in-memory code stores. A load balancer sends the authorization request to instance one, where the code is stored. The callback triggers a token request that lands on instance two, which does not know the code and rejects it. Users see intermittent login failures. The fix is a shared code store with a short time to live and atomic consumption.

### 6.5 Case study: code in analytics

A client includes the full callback URL in an analytics event. The code is captured by a third-party analytics service. An attacker with access to that service could redeem the code if PKCE is not enforced. The fix is to strip query parameters before logging or sending analytics, and to enforce PKCE at the server. Codes are credentials and must be treated as such.

### 6.6 Token storage after exchange

Once the token response arrives, the client must protect it. A server application should keep tokens in a server-side session or a protected store, never in a URL or a client-readable cookie. A browser application should keep tokens in memory and prefer a Backend for Frontend for sensitive data. Refresh tokens deserve stronger protection because they last longer. See [[Token-Theft-and-Storage]] and [[Token-Revocation-and-Rotation]].

### 6.7 Testing the flow locally

1. Confirm the authorization request contains a fresh state and a PKCE challenge.
2. Confirm the callback with a wrong state is rejected.
3. Confirm the token endpoint accepts the matching verifier.
4. Confirm redeeming the same code twice fails.
5. Confirm a mismatched redirect URI fails at the token endpoint.
6. Confirm no token appears in any URL or browser history.
7. Confirm a denied consent produces a clean error path.

Record only observed behavior. Mark untested steps clearly. Do not copy illustrative output from documentation and present it as captured evidence.

### 6.8 Common errors

- Omitting state because PKCE is present. Fix: use both.
- Accepting the code before checking state. Fix: validate first.
- Storing the code in a log. Fix: redact it.
- Using a long code lifetime. Fix: keep it short.
- Returning tokens in the front channel. Fix: keep them on the back channel.
- Skipping the redirect URI check at the token endpoint. Fix: check it again.

Each error maps to a specific negative test. A small integration suite should cover them.

## Summary

The Authorization Code flow keeps tokens off the front channel by exchanging a short-lived code at the token endpoint. Its safety depends on several checks: exact redirect URI matching, a random `state` validated on callback, PKCE to bind the code to the client, single-use codes, and correct client authentication. Used this way, it is the most reliable OAuth 2.0 grant for modern applications.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF, September 2015. Accessed 2026-11-26.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF, October 2017. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [RFC 6749 Section 10: Security Considerations](https://www.rfc-editor.org/rfc/rfc6749#section-10) — IETF, October 2012. Accessed 2026-11-26.
- [OAuth 2.0 Security Best Current Practice draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-security-topics/) — IETF OAuth Working Group. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OpenID Connect Core 1.0, Section 3.1](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth) — OpenID Foundation, November 2014. Accessed 2026-11-26.
