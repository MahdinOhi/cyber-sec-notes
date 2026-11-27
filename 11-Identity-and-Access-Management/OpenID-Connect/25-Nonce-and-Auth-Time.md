---
title: Nonce and Auth Time
module: Identity and Access Management
category: OpenID Connect
difficulty: intermediate
tags:
  - oidc
  - nonce
  - replay
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7636
  - https://www.rfc-editor.org/rfc/rfc9700
---

# Nonce and Auth Time

> [!info]+ Key idea
>
> The nonce binds an ID token to one specific authentication request, and the authentication time claim tells the relying party how recently the user actually logged in. Without the nonce, a stolen token can be replayed; without authentication time, a long-lived single sign-on session can look like a fresh login.

## Introduction

Two questions often get confused in OpenID Connect. The first is: is this token the response to the request my browser just started? The second is: did the user recently prove their identity? The nonce answers the first question. The authentication time claim answers the second.

Both are small values inside the authentication request and the ID token, but they protect against different failures. A nonce stops an attacker from injecting an old or foreign ID token into a new login. Authentication time lets an application require a fresh login before a sensitive action, such as changing a password or approving a payment.

This note explains how to generate and check a nonce, how it differs from the state parameter and the PKCE verifier, and how to use authentication time with the `max_age` parameter. It also covers the ACR and AMR claims that describe how authentication was performed. The full validation order is in [[27-ID-Token-Validation-Steps]].

## The Nonce

### What a Nonce Does

A nonce is a string that the relying party creates and sends in the authorization request. The provider copies it into the ID token as the `nonce` claim. When the token returns, the relying party checks that the claim matches the value it originally created and that the value has not been used before.

The effect is a binding between request and response. An attacker who steals an old ID token cannot present it in a new login, because the old token carries the old nonce and the relying party expects the new one. An attacker who obtains a token from a different client cannot use it either, because that token carries a nonce that this relying party never issued.

OpenID Connect Core 1.0 requires the `nonce` claim in the ID token when the authentication request contained a `nonce` parameter. A relying party that uses the authorization code flow should always send a nonce. The hybrid and implicit flows also use it, and in those flows it is especially important because the ID token arrives directly in the browser response.

### Generating a Strong Nonce

A nonce must be unpredictable and unique for each authentication request. Generate at least 128 bits from a cryptographically secure random source. Use the random functions provided by the language runtime or operating system; never use a simple pseudo-random generator, a timestamp, or a counter.

The relying party stores the nonce in the browser session before redirecting the user to the provider. The stored copy must be associated with that browser, so a token returned to a different browser or device fails the check. A server-side session store is the natural place. If the application uses a signed cookie, the nonce can be stored there with integrity protection, but a server-side store also allows one-time use to be enforced reliably.

After a successful check, delete the nonce. If a token with the same nonce arrives again, reject it. This one-time rule turns the nonce into a replay detector rather than just a matcher.

### Nonce, State, and PKCE Compared

These three values are often mixed up because all three are generated before a redirect and checked after the return. The following table separates them.

| Value | Purpose | Where it travels | What breaks if it is omitted |
|---|---|---|---|
| `state` | Protects the browser session against cross-site request forgery | Authorization request and response | An attacker can inject a foreign response into a login |
| `nonce` | Binds the ID token to one authentication request | Authorization request and ID token | An old or stolen ID token can be replayed |
| `code_verifier` | Proves that the client that started the flow is the one exchanging the code | Stored locally, challenge sent in request, verifier sent to token endpoint | An intercepted code can be exchanged by an attacker |

State is about the integrity of the browser round trip. Nonce is about the integrity of the token. PKCE is about the integrity of the code exchange. Use all three. RFC 9700 requires public clients to use PKCE and recommends it for confidential clients. OpenID Connect adds the nonce on top of the OAuth 2.0 requirements.

## The Authentication Time Claim

### What Authentication Time Means

The `auth_time` claim records the moment when the user last authenticated at the provider. It is not the moment when the token was created. In a single sign-on session, a user may sign in once in the morning and visit five applications during the day. Each application receives an ID token with a recent issued-at time, but the authentication time stays at the morning value.

This difference matters for step-up authentication. An application that handles sensitive data may require that the user logged in within the last five minutes. It sends `max_age=300` in the authorization request. The provider compares the age of the existing session with that value and either returns a token immediately or prompts the user to sign in again. The relying party then checks that the returned `auth_time` is recent enough.

OpenID Connect Core 1.0 requires `auth_time` in the ID token when `max_age` was requested or when the client asked for the claim. A relying party that relies on the value must treat a missing claim as a failure, not as a reason to guess.

### Using `max_age` Safely

The `max_age` parameter is an upper bound in seconds on the acceptable age of the authentication. A value of zero means the provider must prompt the user to authenticate again, although in practice providers vary in how strictly they interpret it. To force a new login, many deployments send `prompt=login` as well.

The relying party repeats the age check after validation. It computes the difference between its current time and the `auth_time` claim, allows a small leeway for clock skew, and rejects the token if the difference exceeds the maximum. Checking only on the provider side is not enough, because a token can be delayed or replayed.

### ACR and AMR Claims

The authentication context class reference claim, `acr`, names the assurance level of the authentication method. The authentication methods references claim, `amr`, lists the methods used, such as a password or a hardware key. A client can request particular values with the `acr_values` parameter.

A relying party that requires phishing-resistant multi-factor authentication can request a specific ACR value and then check that the returned value satisfies the requirement. The check must be explicit: a token that returns a weaker ACR must be rejected or escalated, even if every other claim is correct. NIST SP 800-63-4 describes authenticator assurance levels, which are a common source of ACR values, but the exact strings are deployment-specific and must be agreed with the provider.

## How Nonce Binding Works

The diagram below shows the path of a nonce through a login and where the checks happen.

```mermaid
flowchart TD
  RP["Relying party"] --> N["Generate random nonce"]
  N --> S["Store nonce in browser session"]
  S --> A["Send nonce in authorization request"]
  A --> OP["Provider copies nonce into ID token"]
  OP --> T["ID token arrives at client"]
  T --> C["Compare token nonce with stored nonce"]
  C --> D["Delete stored nonce after one use"]
  C --> X["Reject if missing or different"]
```

The nonce is created by the relying party, echoed by the provider, and checked by the relying party. The provider does not generate or interpret it. That asymmetry is what makes the check useful: the attacker controls the provider response but does not know the nonce that was stored in the browser session.

## Practical Examples

### Python: Generating, Storing, and Checking a Nonce

Purpose: create a cryptographically strong nonce, keep it in a server-side session, and verify it after the token is validated. Prerequisites: Python 3.9 or later. Dependencies: none for nonce generation; `PyJWT` for token verification. Installation: `python -m pip install PyJWT`. No secret is stored in source; the session store is represented by a dictionary for clarity.

```python
import secrets

sessions = {}

def start_login(session_id):
    nonce = secrets.token_urlsafe(32)
    sessions[session_id] = {"nonce": nonce, "used": False}
    return nonce

def check_nonce(session_id, id_token_claims):
    record = sessions.get(session_id)
    if record is None or record["used"]:
        raise ValueError("No unused nonce for this session")
    expected = record["nonce"]
    received = id_token_claims.get("nonce")
    if not isinstance(received, str) or not secrets.compare_digest(received, expected):
        raise ValueError("Nonce mismatch")
    record["used"] = True
    return True
```

`secrets.token_urlsafe` produces a URL-safe string from 32 random bytes. `secrets.compare_digest` compares values in constant time, which avoids leaking information through timing. The `used` flag enforces one-time use. Expected output format: `start_login` returns a string; `check_nonce` returns `True` on success. A missing or reused nonce raises `ValueError`.

Security considerations: a real application stores the record in a server-side session with a short expiry, not in a module-level dictionary. The session identifier must come from a secure cookie. Limitations: the snippet assumes the ID token has already been signature-verified; never call it with decoded but unverified claims. Testing: call `check_nonce` twice with the same token and confirm the second call fails.

### Python: Checking Authentication Time

Purpose: enforce a maximum authentication age. Prerequisites and dependencies as above.

```python
import os
import time

def check_auth_time(claims, max_age=None, leeway=30):
    if max_age is None:
        return True
    if "auth_time" not in claims:
        raise ValueError("auth_time required when max_age is used")
    age = int(time.time()) - int(claims["auth_time"])
    if age > int(max_age) + leeway:
        raise ValueError("Authentication is too old")
    return True
```

The function only runs when the application requested a maximum age. It requires the claim, computes the age in seconds, and adds a small leeway. Expected output is `True` when the login is fresh enough. Security considerations: keep leeway small. Limitations: a valid `auth_time` does not prove that the right person authenticated; it only reports a time. Testing: set `max_age` to 60 and use synthetic tokens with authentication times of 10 seconds and 600 seconds ago.

### Node.js: Verification with Nonce and Maximum Age

Purpose: apply nonce and age checks together with a maintained library. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const expectedNonce = process.env.OIDC_EXPECTED_NONCE;
const JWKS = createRemoteJWKSet(new URL(process.env.OIDC_JWKS_URI));
const { payload } = await jwtVerify(process.env.OIDC_ID_TOKEN, JWKS, {
  issuer: process.env.OIDC_ISSUER,
  audience: process.env.OIDC_CLIENT_ID,
  algorithms: ["RS256"],
  maxTokenAge: "5m",
  clockTolerance: 30,
});
if (payload.nonce !== expectedNonce) {
  throw new Error("Nonce mismatch");
}
console.log(payload.nonce, payload.auth_time);
```

`maxTokenAge` checks token freshness in jose, while the explicit nonce comparison binds the token to the request. Expected output is the nonce and authentication time values. A thrown error indicates a failed check. Security considerations: delete the stored nonce after this check. Limitations: `maxTokenAge` checks issued-at, not authentication time; use the explicit function above when you need fresh login semantics.

## Nonce Behaviour Across Flows

The authorization code flow sends the nonce in the authorization request and receives it back in the ID token from the token endpoint. The code itself travels through the browser, but the ID token comes from a direct server-to-server call. That makes the code flow the safest place to use a nonce, because an attacker who observes the browser cannot easily alter the token response.

The implicit flow returns the ID token directly in the browser fragment. Historically this flow was widely used by single-page applications, and the nonce was the main defence against token injection. Current best practice discourages the implicit grant and recommends the authorization code flow with PKCE, as stated in RFC 9700. [[17-Implicit-Flow-Legacy-Status]] explains the legacy status.

The hybrid flow returns some tokens from the authorization endpoint and others from the token endpoint. The nonce still binds the ID token to the request. A hybrid client must validate the ID token received from the front channel before using it, because it travelled through the browser.

Refresh tokens introduce a special case. When a client uses a refresh token to obtain a new access token, the provider may issue a new ID token. OpenID Connect Core 1.0 says that the new ID token must not contain a nonce unless the client supplied one in the refresh request. A relying party that enforces nonce on every token must account for this, or refresh-driven logins will fail. [[18-Refresh-Token-Usage]] covers the flow.

## Session Storage Designs

A nonce is useful only if it survives until the response returns and cannot be modified by the browser. Three designs are common.

The first design stores the nonce in a server-side session record keyed by a random session identifier. The browser receives only the identifier in an HTTP cookie with the `HttpOnly`, `Secure`, and `SameSite` attributes. This is the strongest option because the value never leaves the server and one-time use is easy to enforce. It requires a shared session store if the application runs on several servers.

The second design stores the nonce in a signed cookie. The cookie contains the value in readable form but carries a keyed integrity tag, so the browser cannot change it without detection. This avoids server-side state but still exposes the value to the browser, and one-time use requires a separate record or a short expiry. Use a maintained session library rather than writing the signing code yourself.

The third design stores the nonce in browser local storage for a single-page application. This works but increases exposure to cross-site scripting. If an attacker can run script in the page, they can read the nonce and potentially substitute a token. Prefer a server-side session where possible, and combine it with PKCE.

Whichever design is chosen, set an expiry on the stored nonce. A login that is abandoned should leave no valid nonce behind. A reasonable lifetime is a few minutes. On expiry, the callback fails closed and the user starts a new login.

## Step-Up Authentication Design

Step-up authentication raises the assurance of an existing session before a sensitive action. The application first decides which actions need a stronger proof. Examples include changing an email address, adding a new multi-factor method, viewing financial data, or granting a new delegate.

For each such action the application records the required assurance. When the user requests the action, it compares the current session's authentication time and assurance level with the requirement. If the session is too old or too weak, it starts a new OpenID Connect request with `max_age` set to the allowed age and `acr_values` set to the required level. It also sends `prompt=login` when a fresh interaction is essential.

When the token returns, the application checks the signature, issuer, audience, nonce, expiration, authentication time, and ACR. Only then does it set a flag in the local session recording that the elevated assurance was achieved. That flag should carry a timestamp, so it can expire independently of the login session. A common pattern is to require step-up again if the elevated flag is older than a few minutes.

Stay aware of user experience. Repeated prompts cause fatigue and encourage users to choose weaker methods. Apply step-up to genuinely sensitive actions and record the decision so the reasoning can be reviewed.

## Lab Exercise: Detecting a Replayed Token

Purpose: confirm that a nonce check rejects an old token. Prerequisites: a local test provider, the Python examples in this note, and a validated ID token saved in a temporary file. Use only synthetic users.

Procedure. Start a login for the synthetic user `alice-test` and let `start_login` create nonce A. Complete the login and validate the token with nonce A; record the success. Start a second login and let it create nonce B, but do not complete it. Now resubmit the first token while nonce B is the active value. The expected result is a nonce mismatch error. Next, resubmit the first token again while nonce A is still in the store. The expected result is a rejected reuse error because the one-time flag was set.

```python
nonce_a = start_login("browser-a")
nonce_b = start_login("browser-b")
check_nonce("browser-a", {"nonce": nonce_a})
check_nonce("browser-b", {"nonce": nonce_a})
```

The expected output format is `True` for the first call and a `ValueError` for the second. Error handling: if the provider issues a token without a nonce, confirm that the authorization request contained the parameter. Limitations: the exercise does not test state or PKCE; include those in [[OIDC-Login-Lab]]. Security considerations: delete the temporary token file after the exercise; never copy a token into a shared document.

## Nonce and Token Substitution

Token substitution is the attack the nonce is designed to stop. In a substitution attack, the attacker obtains a valid ID token from a session they control and causes the victim's browser to deliver it to the relying party during a different login. Every other check can pass: the signature is valid, the issuer is correct, the audience is correct, and the token has not expired. The nonce is the only value that differs.

The attack works when an application treats the receipt of any valid token as proof that the current browser just authenticated. The nonce breaks that assumption because the token carries a value the attacker could not know. For the defence to hold, the nonce must be unpredictable, bound to the browser session, checked against the stored copy, and consumed once.

A related attack targets the authorization code rather than the token. PKCE stops code interception, while nonce stops token substitution. Because the two attacks use different entry points, defending against one does not defend against the other. [[35-OIDC-Login-Flow]] shows a login implementation that generates both values together.

## Testing Checklist

A reliable test suite for nonce and authentication time covers six cases. First, a token with the expected nonce is accepted. Second, a token with a different nonce is rejected. Third, a token with no nonce is rejected when the request sent one. Fourth, a token with a previously used nonce is rejected. Fifth, a token with a nonce belonging to another browser session is rejected. Sixth, a token with an authentication time older than the requested maximum is rejected.

Each case should assert both the outcome and the reason for failure, so that a check is not accidentally satisfied by an unrelated error. Log the rejected claim value only when the value is synthetic; production logs must not carry raw token material. Run the suite against the local provider before deploying any change to validation code, and repeat it when you upgrade the client library because default behaviours can change between versions.

## Common Mistakes

The first mistake is treating state as a substitute for nonce. State protects the browser round trip and is not copied into the ID token, so it cannot detect a replayed token. The second mistake is generating a nonce from a counter or a timestamp. The third is storing a single global nonce for all users, which allows one browser's token to be used in another.

The fourth mistake is checking the nonce without deleting it, which leaves replay possible within the session. The fifth is asking for `max_age` but never checking `auth_time`, so the application assumes a fresh login that did not happen. The sixth is treating `acr` as a trusted string without checking it against an allowed list.

A seventh mistake is comparing the nonce with a plain equality operator in a language where that comparison is not constant time. Use the comparison helper supplied by your crypto library. An eighth is carrying the nonce in a URL that gets copied into server logs, browser history, or analytics. Keep it in the request body or the signed session record, and scrub it from telemetry.

### Evidence and Limitations

The examples in this note use synthetic values and were not executed against a live provider while writing. The code is `NOT_TESTED`. Record the observed rejection reasons and library versions in the lab report. Do not paste token values into notes.

### Residual Risk

A nonce protects the token binding but not the browser itself. A compromised browser can read the value before it is consumed. That is why the session identifier is kept in an `HttpOnly` cookie and why PKCE protects the code exchange separately.

An attacker who controls the provider can copy the nonce into a token of their choosing. The check then passes because the value matches. Trust in the provider is a prerequisite of the protocol; no client-side check removes it.

## Summary

A nonce is a random value created by the relying party, echoed in the ID token, and checked once against the value stored in the browser session. It binds the token to a specific request and detects replay. Authentication time records the actual login moment and supports step-up decisions through `max_age`, `acr`, and `amr`. State, nonce, and PKCE protect three different parts of the flow and all three are needed.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
