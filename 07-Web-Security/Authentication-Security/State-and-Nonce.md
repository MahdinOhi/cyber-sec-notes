---
title: State and Nonce
aliases:
  - OAuth State Parameter
  - OIDC Nonce
tags:
  - web-security
  - authentication
  - oauth
  - openid-connect
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# State and Nonce

> [!info]+ Key idea
>
> The `state` parameter protects the OAuth callback from cross-site request forgery, while the OIDC `nonce` binds an ID token to one authentication request and blocks replay. They look similar but solve different problems, and a secure client uses both.

## 1. Fundamentals

### 1.1 Why two values exist

OAuth 2.0 and OpenID Connect involve redirects through the browser. Redirection creates an opportunity for an attacker to inject a value into the client's callback. Two distinct attacks must be stopped.

- An attacker injects their own authorization code into the victim's browser session. This is a cross-site request forgery against the login callback. The `state` parameter stops it.
- An attacker replays a previously issued ID token so that the client accepts an old authentication. The `nonce` value stops it.

Because the attacks are different, the two values are different. Confusing them leaves one attack unaddressed.

### 1.2 Definition of state

RFC 6749 defines `state` as an opaque value used by the client to maintain state between the request and the callback. The authorization server passes it back unchanged. The client should bind it to the user's browser session and verify it on arrival. RFC 6749 calls its use strongly recommended for cross-site request forgery protection.

### 1.3 Definition of nonce

OpenID Connect Core 1.0 defines `nonce` as a string value used to associate a client session with an ID token and to mitigate replay attacks. The client sends it in the authentication request. The authorization server places it in the ID token as a claim. The client checks that the claim matches the value it sent.

### 1.4 Simple example

A client starts a login. It creates `state = "s-abc123"` and `nonce = "n-xyz789"`. It stores both in the user's server-side session. It sends both in the authorization request. When the callback arrives, it checks that the returned state equals the stored state. When it receives the ID token, it checks that the token's `nonce` claim equals the stored nonce. Both checks must pass.

## 2. Architecture and Technical Internals

### 2.1 Where each value travels

The following diagram shows the different paths of state and nonce.

```mermaid
flowchart LR
  C["Client Creates State and Nonce"] --> S["Client Stores Both in Session"]
  S --> A["Authorization Request Carries Both through Browser"]
  A --> AS["Authorization Server"]
  AS --> B["Callback Carries Code and State"]
  AS --> I["ID Token Carries Nonce Claim"]
  B --> C
  I --> C
  C --> V["Client Compares State and Nonce to Session"]
```

State returns in the URL query of the callback. Nonce returns inside the signed ID token. That difference is why they protect different things.

### 2.2 Generating state

A secure state value is unpredictable and single use. Use a cryptographically secure random generator with at least 128 bits of entropy. Bind it to the browser session, for example in a server-side session store or an integrity-protected cookie. Remove it when it is consumed.

```python
import secrets

def new_state(session):
    value = secrets.token_urlsafe(32)
    session["oauth_state"] = value
    return value

def check_state(session, returned):
    saved = session.pop("oauth_state", None)
    if not saved or not secrets.compare_digest(saved, returned):
        raise ValueError("State validation failed")
```

Explanation: `secrets.token_urlsafe` produces a random string. The session stores it. `check_state` removes it and compares in constant time. Expected behavior is acceptance only for the matching value. A common error is to generate state with `random` or to accept the callback before checking state.

### 2.3 Generating nonce

Nonce generation is similar: a random high-entropy string stored in the session. It is included in the authorization request and later compared with the ID token claim.

```http
GET /authorize?response_type=code&
client_id=calendar-app&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=openid%20profile&
state=s-abc123&
nonce=n-xyz789&
code_challenge=EXAMPLE-CHALLENGE&
code_challenge_method=S256 HTTP/1.1
Host: auth.localhost
```

### 2.4 Nonce in the ID token

The ID token is a signed JSON Web Token. Its payload includes the nonce claim.

```json
{
  "iss": "http://auth.localhost",
  "sub": "user-123",
  "aud": "calendar-app",
  "exp": 1790000000,
  "iat": 1789999640,
  "nonce": "n-xyz789"
}
```

The client must verify the signature, issuer, audience, expiry, and nonce before trusting any claim. See [[ID-Tokens]] and [[JWT-Verification]].

### 2.5 Comparison table

| Property | State | Nonce |
|---|---|---|
| Defined by | RFC 6749 | OpenID Connect Core 1.0 |
| Protects against | Login CSRF on callback | ID token replay |
| Returned in | Authorization response URL | ID token claim |
| Required for plain OAuth | Recommended | Not applicable |
| Required for OIDC | Recommended | Required when using code or implicit flow |
| Lifetime | Single authorization request | Single authentication request |
| Storage | Browser session | Browser session |

### 2.6 Relationship with PKCE

PKCE, state, and nonce are three separate controls. PKCE binds the code to the client instance. State binds the callback to the browser session. Nonce binds the ID token to the authentication request. A secure OpenID Connect client uses all three. See [[PKCE]].

## 3. Security Analysis

### 3.1 Login CSRF without state

Root cause: the client has no way to tell whether a callback belongs to the current browser session. Prerequisite: an attacker can trigger the client callback with a code they obtained. Mechanism: the attacker starts a flow with their own account, then causes the victim's browser to complete the callback. The client signs the victim's browser session into the attacker's account. Impact: the victim's actions may be attributed to the attacker, or data may leak into the attacker's account. Mitigation: random session-bound state.

### 3.2 Predictable or reused state

If state is predictable, the attacker can guess it. If state is reused, an old callback can be replayed. Both reduce the protection to zero. Mitigation: secure randomness and single use.

### 3.3 State in an insecure cookie

If state is stored in a client-side cookie without integrity protection, the attacker may overwrite it. Mitigation: store state in a server-side session, or use an authenticated cookie with a strong message authentication code.

### 3.4 ID token replay without nonce

An attacker who obtains an old signed ID token can replay it. Without nonce, the token is still valid if it has not expired, and the client may accept it as a fresh authentication. Mitigation: include a fresh nonce in the request and verify the returned claim. Also check `iat` and `auth_time` where appropriate.

### 3.5 Nonce omission by the server

If the authorization server ignores the nonce parameter, the client will not find the expected claim and should reject the token. A client must fail closed. A server must echo the nonce exactly.

### 3.6 Detection

Log state validation failures and nonce mismatches. A spike in state failures may indicate a CSRF campaign. A nonce mismatch may indicate a replay attempt or a client bug. Include a request identifier in logs but never log the full token.

## 4. Practical Implementation

### 4.1 Building a request with both values

```python
import secrets

def build_oidc_request(session, authorize_url, client_id, redirect_uri):
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    session["oauth_state"] = state
    session["oidc_nonce"] = nonce
    params = {
        "response_type": "code",
        "client_id": client_id,
        "redirect_uri": redirect_uri,
        "scope": "openid profile",
        "state": state,
        "nonce": nonce,
    }
    import urllib.parse
    return authorize_url + "?" + urllib.parse.urlencode(params)
```

Explanation: the function creates two independent random values, stores both in the session, and builds the URL with correct encoding. Expected output is a URL string. A common error is to use the same value for state and nonce, which merges two protections into one.

### 4.2 Validating both on return

```python
def validate_return(session, returned_state, id_token_claims):
    saved_state = session.pop("oauth_state", None)
    saved_nonce = session.pop("oidc_nonce", None)
    if not saved_state or not secrets.compare_digest(saved_state, returned_state):
        raise ValueError("Bad state")
    if not saved_nonce or not secrets.compare_digest(saved_nonce, id_token_claims.get("nonce", "")):
        raise ValueError("Bad nonce")
```

Explanation: the function consumes both stored values and compares each with constant-time equality. It assumes the ID token signature and other claims were already validated. Expected behavior is acceptance only when both match. A common error is to check nonce before verifying the token signature.

### 4.3 Vulnerable and corrected state checks

Here is a vulnerable pattern.

```python
# Vulnerable: trusts the state from the URL without comparing.
def vulnerable_callback(state):
    return "login ok"
```

Here is the corrected pattern.

```python
# Corrected: rejects when state is absent or mismatched.
def safe_callback(session, returned_state):
    saved = session.pop("oauth_state", None)
    if not saved or not secrets.compare_digest(saved, returned_state):
        raise ValueError("Reject callback")
    return "login ok"
```

The vulnerable function accepts any callback, enabling login CSRF. The corrected function enforces the single-use session value.

### 4.4 Lab verification checklist

1. Confirm a callback with a wrong state is rejected.
2. Confirm the same state cannot be used twice.
3. Confirm an ID token with a wrong nonce is rejected.
4. Confirm state and nonce are different random values.
5. Confirm a replayed valid ID token is rejected because its nonce was consumed.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Multiple concurrent flows

A user may open two login tabs at once. A single session slot for state would break the first tab when the second overwrites it. Store state and nonce keyed by a unique flow identifier included in the redirect URI or a short-lived cookie, and validate the specific flow on return.

### 5.2 State in single-page apps

A browser-only client cannot keep a server-side session. It can store state in session storage and use an integrity-protected cookie for correlation. This is weaker than a server session and is one reason the Backend for Frontend pattern is recommended for sensitive applications.

### 5.3 Standards direction

OpenID Connect Core makes nonce required for the implicit flow and recommended for the code flow when the `openid` scope is used. Current best practice discourages the implicit flow entirely, so the code flow with PKCE, state, and nonce is the modern default. The OAuth 2.0 Security Best Current Practice document reinforces state as the CSRF control.

### 5.4 Trade-offs

State and nonce add session storage and a few comparisons. The cost is trivial compared with the attacks they stop. The main complexity is handling concurrent flows and browser restarts, which requires careful session design rather than skipping the controls.

## 6. Worked Examples and Deeper Analysis

### 6.1 Attack walkthrough: login CSRF

To understand state, follow an attack step by step. An attacker starts an authorization flow with their own account at a legitimate provider. The provider issues a code for the attacker's account. Instead of completing the callback in their own browser, the attacker crafts a URL to the victim client's callback with that code. The attacker then causes the victim's browser to open that URL, for example through an image tag or a link. The client receives the code, redeems it, and creates a session for the attacker's account in the victim's browser. The victim may enter sensitive data into what they believe is their own account.

With state, the client had stored a random value in the victim's session. The attacker's injected URL does not contain that value. The client rejects the callback before redeeming the code. The attack fails.

### 6.2 Attack walkthrough: ID token replay

To understand nonce, consider an attacker who obtains a signed ID token from an earlier login. The token has not expired. The attacker sends it to a client that accepts ID tokens without nonce. The client validates the signature, issuer, audience, and expiry, all of which pass, and creates a session for the token's subject. The attacker is logged in as that user.

With nonce, the client stored a fresh random value when it started the login. The old token contains a different nonce. The client rejects it. The attacker cannot predict the new nonce because it was generated with secure randomness.

### 6.3 Property comparison in depth

The two values differ in several subtle ways.

- State is defined in RFC 6749 and available to plain OAuth 2.0. Nonce is defined by OpenID Connect and only appears when identity is requested.
- State travels in the authorization response URL and is echoed by the authorization server. Nonce travels inside the signed ID token and is placed there by the server.
- State protects the integrity of the callback. Nonce protects the freshness of the identity assertion.
- State must be checked before code redemption. Nonce must be checked after signature verification.
- State can be used with any grant that involves a redirect. Nonce is most relevant to the code and implicit flows.

A client that implements only one of them leaves one attack open. Because both are cheap, a correct client uses both.

### 6.4 Entropy and generation details

Both values need at least 128 bits of entropy. A 32-byte random value encoded with base64url gives 256 bits. Use a cryptographically secure generator such as `secrets` in Python, `crypto.getRandomValues` in the browser, or `crypto.randomBytes` in Node.js. Never use `random`, `Math.random`, a timestamp, or a counter.

Bind the value to the browser session. In a server application, store it in the server-side session record keyed by a session identifier held in a secure cookie. In a browser-only application, use session storage and an integrity-protected cookie for correlation. A value stored in a readable cookie without a message authentication code can be overwritten by an attacker on a sibling domain.

### 6.5 Multiple concurrent tabs

A subtle implementation problem arises when a user opens two login tabs. If the client stores one state value per session, the second tab overwrites the first. When the first callback arrives, the state check fails. The user sees a login error.

The fix is to key state and nonce by a unique flow identifier. Include the identifier in the redirect URI query or in a short-lived cookie that is unique to the tab. Store a mapping from identifier to state and nonce. On callback, read the identifier and look up the corresponding values, then remove them. This supports parallelism without weakening the single-use property.

### 6.6 Case study: state in a client-side cookie

A single-page application stores state in a cookie that JavaScript can read. An attacker who controls a subdomain sets a cookie for the parent domain with a chosen state value. The application reads the attacker's value, and the callback appears valid. The fix is to use an HTTP-only, secure, same-site cookie with an integrity tag, or to keep state in a server-side session. This is one reason the Backend for Frontend pattern is recommended for sensitive applications.

### 6.7 Testing locally

1. Start a local provider and a local client on `127.0.0.1`.
2. Begin a login and record the state and nonce in server-side storage.
3. Call the callback with a wrong state and confirm rejection.
4. Call the callback twice with the same state and confirm the second fails.
5. Obtain an ID token and confirm its nonce matches the stored value.
6. Replace the nonce in a copied token payload and confirm rejection after signature handling is simulated correctly.
7. Replay a previously used valid ID token and confirm rejection because the nonce was consumed.

Record only observed behavior. Do not present invented output as real evidence. If signature manipulation is not available in the lab, state that the nonce test was performed by direct claim comparison rather than with a forged token.

### 6.8 Common errors

- Using the same random value for state and nonce. Fix: generate two independent values.
- Comparing with plain string equality where timing matters. Fix: use a constant-time comparison.
- Checking nonce before verifying the ID token signature. Fix: verify signature first.
- Reusing state across flows. Fix: consume it on first use.
- Storing state where an attacker can overwrite it. Fix: use a protected server-side session.
- Skipping state because PKCE is present. Fix: keep both controls.

Each error has a direct test. A small automated suite can verify all of them in a local environment.

## 7. Quick Reference

| Situation | Required value |
|---|---|
| Plain OAuth 2.0 code flow | `state`, plus PKCE |
| OIDC code flow | `state`, PKCE, and `nonce` |
| Error callback | Validate `state` too |
| Multiple simultaneous logins | Key values by a unique flow identifier |
| CLI or native app | PKCE is essential; still use `state` if a browser callback exists |
| Device grant | No `state` in the same form; the device code provides correlation |

A final rule: correlation values are credentials for one request. Generate them with secure randomness, bind them to the session, consume them once, and never log them. If a client cannot store them safely, it should use a Backend for Frontend so that a trusted server component handles the flow.

## 8. Final Notes

A useful way to remember the two values is to associate state with the URL and nonce with the token. State answers the question "did this callback come from the request we started" while nonce answers "is this identity token fresh for this request". Neither replaces the other, and neither replaces PKCE.

In code reviews, check that both values are generated in the same function that starts the flow and consumed in the same function that completes it. This locality makes it harder to accidentally skip a check on an error path or a second entry point.

## Summary

State stops an attacker from injecting a callback into the victim's session. Nonce stops an attacker from replaying an old ID token. Both must be random, session-bound, and single use. Together with PKCE, they form the three correlation controls of a secure OpenID Connect code flow.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework, Section 10.12](https://www.rfc-editor.org/rfc/rfc6749#section-10.12) — IETF, October 2012. Accessed 2026-11-26.
- [OpenID Connect Core 1.0, Section 3.1.2.1](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest) — OpenID Foundation, November 2014. Accessed 2026-11-26.
- [OpenID Connect Core 1.0, Section 2](https://openid.net/specs/openid-connect-core-1_0.html#IDToken) — OpenID Foundation, November 2014. Accessed 2026-11-26.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF, September 2015. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
