---
title: OAuth Security Threats
aliases:
  - OAuth Threat Model
  - OAuth Attacks
tags:
  - web-security
  - authentication
  - oauth
  - threat-model
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OAuth Security Threats

> [!info]+ Key idea
>
> OAuth 2.0 concentrates risk in redirect handling, token handling, and client trust. RFC 6819 catalogs these threats. Most real OAuth incidents reduce to code interception, cross-site request forgery, token leakage, or confusion between issuers and audiences.

## 1. Fundamentals

### 1.1 Why a threat model is needed

OAuth 2.0 is a framework, not a single fixed protocol. Every deployment makes choices about grants, clients, token formats, and endpoints. Those choices create an attack surface. RFC 6819, published in January 2013, documents the threats and security considerations so implementers can reason systematically.

A threat model asks three questions for each component: what can an attacker observe, what can an attacker modify, and what happens if a control fails. Applying those questions to OAuth reveals that the browser-facing channel is the weakest link and that bearer tokens are powerful if stolen.

### 1.2 Categories of threats

The threats fall into several groups.

- Threats against the authorization code: interception, replay, and injection.
- Threats against redirect URIs: unregistered targets, wildcards, and open redirects.
- Threats against tokens: leakage, replay, and lack of audience restriction.
- Threats against client identity: secret theft and client impersonation.
- Threats against the user: phishing and misleading consent.
- Threats specific to OpenID Connect: ID token replay and mix-up attacks.

### 1.3 Simple example

An attacker registers a malicious client with a trustworthy name. They send a user an authorization request that requests broad scopes. The user sees a convincing consent screen and approves. The attacker receives a code, redeems it, and obtains a token with access to the user's data. No password was stolen, but the outcome is the same. This is why consent and client vetting matter.

## 2. Architecture and Technical Internals

### 2.1 Mapping threats to the protocol

The following diagram places major threats at the point where they occur.

```mermaid
flowchart LR
  A["Authorization Request"] --> B["Redirect URI Abuse and Scope Injection"]
  C["Browser Redirect with Code"] --> D["Code Interception and Login CSRF"]
  E["Token Endpoint Exchange"] --> F["Client Impersonation and Code Replay"]
  G["Bearer Token Use at API"] --> H["Token Theft and Audience Confusion"]
  I["OIDC ID Token"] --> J["Replay and Mix Up"]
```

Each threat has a corresponding control described in this vault: [[Redirect-URI-Validation]], [[PKCE]], [[State-and-Nonce]], [[Client-Credentials-Flow]], [[ID-Tokens]], and [[JWKS]].

### 2.2 Authorization code interception

RFC 6819 describes how an attacker may obtain an authorization code by reading the redirect URL. Sources include browser history, logs, referrer headers, and malicious applications. A code alone is not always enough, but for a public client without PKCE it can be redeemed. The control is PKCE, which binds the code to the client that created it.

### 2.3 Cross-site request forgery at the callback

If a client accepts a callback without checking `state`, an attacker can cause the victim's session to be associated with the attacker's account. This is sometimes called login CSRF. The control is a random, session-bound, single-use state value.

### 2.4 Redirect URI manipulation

A server that allows unregistered or wildcard redirect URIs can be tricked into delivering codes to an attacker. A client with an open redirect endpoint can have a valid code forwarded. The control is exact registration and exact comparison at both authorization and token endpoints.

### 2.5 Token leakage and replay

Bearer tokens are usable by whoever holds them. RFC 6750 requires TLS and discourages placing tokens in URLs. Common leaks include browser local storage through cross-site scripting, server logs, error messages, and Referer headers. The controls are short lifetimes, narrow scopes, audience restriction, secure storage, and rotation. See [[Token-Theft-and-Storage]].

### 2.6 Client impersonation

A public client cannot keep a secret. An attacker who copies a client ID can impersonate it unless PKCE or another proof is required. A confidential client that leaks its secret can be impersonated fully. The controls are PKCE, strong client authentication, and secret rotation.

### 2.7 Mix-up attacks

A mix-up attack targets clients that interact with more than one authorization server. The attacker causes the client to use the wrong server's token endpoint or to accept a token from the wrong issuer. In OpenID Connect, validating the `iss` claim and binding each request to one issuer stops the attack. RFC 9207 later defined the `iss` response parameter for the authorization response to help clients detect this.

### 2.8 Token substitution and audience confusion

A token issued for one resource server may be accepted by another if the resource server does not check the audience. This is especially dangerous in microservice environments. The controls are audience claims, resource indicators from RFC 8707, and strict validation at every resource server.

### 2.9 Phishing and consent deception

An attacker may operate a fake authorization server or a fake consent screen. Users may approve broad permissions without understanding them. The controls include clear consent text, client vetting, phishing-resistant user authentication described in [[Origin-Binding-and-Phishing-Resistance]], and limiting scopes so that a mistaken approval does little damage.

## 3. Security Analysis

### 3.1 Root cause summary

Almost every OAuth threat traces to one of these root causes.

1. Trusting data from the browser without correlation.
2. Treating a bearer token as if it proved identity.
3. Allowing flexible redirect or audience matching.
4. Giving clients more power than they need.
5. Assuming the token format or lifetime without checking.

### 3.2 Prerequisites and impact

Most attacks require the attacker to lure a user into a request or to observe a redirect. Some require a compromised client or a misconfigured server. Impact ranges from unauthorized data access to full account takeover when OIDC is used for sign-in. Because OAuth often connects many applications, one flaw can cascade.

### 3.3 Deprecated grants as threat sources

RFC 6749 defined the Implicit grant and the Resource Owner Password Credentials grant. Both are now discouraged. The Implicit grant returns tokens in the URL fragment, exposing them to history and scripts. The password grant asks the client to collect the user's password, which defeats delegation. Current best practice forbids both. Readers may encounter them in older systems and should treat them as design debt.

### 3.4 Detection strategy

Effective detection combines logs from all roles.

- Authorization server: unregistered redirects, near-miss redirects, unusual scopes, many failed code exchanges.
- Client: state validation failures, nonce mismatches, unknown key IDs.
- Resource server: tokens with wrong audience, wrong scope, or unusual request volume.
- User reporting: unexpected consent prompts or unfamiliar client names.

See [[Authentication-Logging]] for a structured approach.

### 3.5 Prevention strategy

A layered defense works best.

- Use Authorization Code with PKCE everywhere.
- Validate state and nonce.
- Use exact redirect matching.
- Use short-lived, narrowly scoped, audience-bound tokens.
- Rotate secrets and keys.
- Validate ID tokens and access tokens fully.
- Avoid deprecated grants.
- Monitor and alert.

## 4. Practical Implementation

### 4.1 A local threat-check function

The following Python function summarizes several checks a client should perform on a callback.

```python
import secrets

def check_callback(session, returned_state, code, registered_redirect, used_codes):
    saved = session.pop("oauth_state", None)
    if not saved or not secrets.compare_digest(saved, returned_state):
        raise ValueError("State check failed")
    if not code or code in used_codes:
        raise ValueError("Missing or replayed code")
    if registered_redirect != "http://127.0.0.1:8000/callback":
        raise ValueError("Unregistered redirect")
    used_codes.add(code)
    return True
```

Explanation: the function checks state, code presence, code replay, and redirect registration. The dependency is the Python standard library. Expected output is a boolean or an exception. A common error is to check the redirect URI only at the authorization endpoint and not again with the token request.

### 4.2 Vulnerable and corrected audience checks

Here is a vulnerable resource server check.

```python
# Vulnerable: accepts any token from the expected issuer.
def vulnerable_api_auth(claims):
    return claims.get("iss") == "http://auth.localhost"
```

Here is the corrected check.

```python
# Corrected: checks issuer, audience, scope, and expiry.
def safe_api_auth(claims, expected_aud, needed_scope, now):
    if claims.get("iss") != "http://auth.localhost":
        return False
    if expected_aud not in claims.get("aud", []):
        return False
    if needed_scope not in claims.get("scope", "").split():
        return False
    if claims.get("exp", 0) <= now:
        return False
    return True
```

The vulnerable version accepts a token minted for any other API at the same issuer. The corrected version checks audience, scope, and expiry. Signature verification is assumed to have happened first.

### 4.3 Lab verification checklist

1. Confirm a callback with a wrong state is rejected.
2. Confirm a code cannot be redeemed twice.
3. Confirm a token with the wrong audience is rejected at the API.
4. Confirm a token in a URL is not accepted by the API.
5. Confirm a deprecated implicit request is rejected by the server.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Threat modeling as a repeatable exercise

Teams should model OAuth at design time. Draw the roles, mark trust boundaries, list the assets (codes, tokens, secrets, keys), and ask how each asset could be stolen or misused. Map each identified threat to a specific control and a test. This converts a general checklist into a deployment-specific plan.

### 5.2 Centralized authorization and token validation

Large enterprises centralize token validation in a gateway or a shared library. This reduces inconsistent checks across services. The risk is that a flaw in the shared component affects everything, so the component needs strong review and tests.

### 5.3 Standards direction

RFC 6819 remains the core threat document. The OAuth 2.0 Security Best Current Practice document updates guidance for modern deployments, and RFC 9207 addresses mix-up attacks. OAuth 2.1 drafts collect stricter rules. Readers should verify the latest documents because guidance in this area has changed since the original RFC.

### 5.4 Research and incident patterns

Published incidents repeatedly involve open redirects, missing state checks, and token leakage through browser storage. Research on OAuth security shows that implementation mistakes, not protocol math, cause most failures. This supports investing in libraries, test suites, and configuration review rather than inventing new cryptography.

## 6. Worked Examples and Deeper Analysis

### 6.1 Threat to control mapping

A useful way to study OAuth threats is a direct mapping from attack to control.

| Threat | Root cause | Control | Note |
|---|---|---|---|
| Code interception | Code travels through browser | PKCE | [[PKCE]] |
| Login CSRF | No callback correlation | `state` | [[State-and-Nonce]] |
| Code delivered to attacker | Loose redirect matching | Exact allowlist | [[Redirect-URI-Validation]] |
| Token replay at other API | No audience check | Audience and RFC 8707 | [[OAuth-2.0-Architecture]] |
| Token stolen from JavaScript | Token in browser storage | BFF or memory-only storage | [[Token-Theft-and-Storage]] |
| Client impersonation | Public client has no proof | PKCE and client auth | [[OAuth-Roles]] |
| ID token replay | No nonce | `nonce` | [[ID-Tokens]] |
| Mix-up | Multiple issuers not bound | Issuer validation and RFC 9207 | [[OpenID-Connect]] |
| Forged signed token | Algorithm confusion | Pin algorithm and JWKS | [[JWKS]] |

Each row can be turned into a negative test. That is the practical value of a threat model.

### 6.2 Case study: open redirect chain

A client registers `http://127.0.0.1:8000/redirect` as its callback. That endpoint accepts a `next` parameter and forwards the browser. An attacker sets `next` to their own server. The authorization server sends the code to the registered callback, and the callback forwards it to the attacker. Exact redirect registration did not help because the registered URI itself was unsafe.

The fix has two parts. First, the client should use a dedicated callback endpoint with no forwarding behavior. Second, the authorization server should reject callback endpoints that are known open redirects where possible. This case shows why registration alone is not sufficient; the client must also secure the endpoint it registers.

### 6.3 Case study: bearer token in browser storage

A single-page application stores its access token in local storage. An attacker finds a cross-site scripting flaw in a third-party script loaded by the application. The script reads local storage and sends the token to the attacker. The attacker calls the API directly until the token expires.

The fix is to avoid long-lived tokens in browser storage. Options include a Backend for Frontend that holds tokens in a server-side session, or keeping tokens in memory with short lifetimes and careful refresh. The token should also have a narrow scope and a short lifetime so the window of damage is small.

### 6.4 Case study: mix-up across two providers

An application supports login with two providers. An attacker intercepts a request to provider A and swaps the authorization response so it appears to come from provider B. The client sends its code and credentials to provider B's token endpoint. Depending on the implementation, the attacker may obtain credentials or a token from the wrong issuer.

The fix is to bind each authorization request to one issuer in the client's session and to validate the `iss` claim in the ID token against that same issuer. RFC 9207 defines an `iss` parameter in the authorization response that helps clients detect substitution. Clients should reject any response whose issuer does not match the one recorded at request time.

### 6.5 Detection engineering for OAuth

A defender should collect structured logs from every role and build rules around them.

- Authorization server: alert on redirect URIs outside the registered set, on many failed code exchanges, and on scope combinations never seen before.
- Client: alert on state failures, nonce mismatches, and unknown key identifiers.
- Resource server: alert on tokens with wrong audience, wrong scope, or unusual call volume from one token.
- Identity provider: alert on consent grants to newly registered clients and on sign-ins from unfamiliar locations.
- Network: alert on plaintext HTTP to token endpoints, which violates transport security requirements.

Logs must redact codes, tokens, and verifiers. A log that contains tokens becomes a new attack surface.

### 6.6 Testing plan for a local lab

1. Register a client with an exact redirect URI and confirm a near-miss URI is rejected.
2. Complete a code flow without state and confirm the client is vulnerable in a controlled harness.
3. Add state and confirm the injected callback is rejected.
4. Intercept a code and confirm PKCE prevents redemption without the verifier.
5. Send a token with the wrong audience to a local API and confirm rejection.
6. Replay an old ID token and confirm nonce prevents acceptance.
7. Change the token algorithm and confirm rejection.
8. Confirm all logs redact sensitive values.

The intentionally vulnerable steps must run only in the local lab. Record observed behavior and mark anything not tested.

### 6.7 Residual risk and limitations

Even a correct OAuth deployment retains risk. Bearer tokens can be stolen from a compromised endpoint. Users can be phished at the authorization server. A malicious or careless client can request excessive scopes. Providers can make mistakes in key management. OAuth does not solve these problems; it provides a framework in which they can be managed. Defense in depth, short lifetimes, monitoring, and user education remain necessary.

### 6.8 Common mistakes in threat modeling

- Assuming OAuth provides authentication. Fix: use OpenID Connect.
- Assuming a signed token is valid without checking claims. Fix: full validation.
- Assuming HTTPS is optional in a lab. Fix: use TLS even locally when testing transport rules.
- Treating the implicit and password grants as acceptable legacy. Fix: migrate to code with PKCE.
- Modeling only the server and ignoring the browser. Fix: include the front channel in every diagram.

## 7. Threat Model Maintenance

A threat model is not a one-time document. It should be reviewed whenever the system changes. Triggers include adding a new client type, supporting a new provider, changing token format, adding a resource server, or enabling a new grant. At each review, update the diagram of roles and trust boundaries, list new assets, and map each new threat to a control and a test.

Keep the model short and concrete. A table of threat, root cause, control, and test is more useful than a long essay. Store it next to the code and link it from the deployment runbook. Review it during incident postmortems: if an incident was not in the model, add it.

A useful habit is to maintain a small set of negative tests derived directly from the model. Each row should have at least one test that fails when the control is removed. This keeps the model honest and turns it into executable evidence rather than documentation that drifts.

## 8. Final Notes

The most useful mindset is to assume that the browser is hostile and that any value passing through it can be observed or changed. Design the protocol so that such exposure is harmless. Codes are short-lived and bound by PKCE. State values are random and single use. Tokens stay on the back channel. Each of these choices reduces what an attacker can do with a single observed value.

The second useful mindset is least privilege. A token should carry the smallest set of permissions for the shortest time and be accepted by only one audience. When a control fails, a narrowly scoped token limits the damage. This is why scope design and audience restriction are security controls rather than implementation details.

## Summary

OAuth threats center on codes, redirects, tokens, and identity confusion. RFC 6819 provides the catalog. The strongest defenses are Authorization Code with PKCE, state and nonce correlation, exact redirect matching, short scoped audience-bound tokens, full token validation, and monitoring. Avoid deprecated grants and treat OAuth as a framework whose security depends on deployment choices.

## References

- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF, March 2022. Accessed 2026-11-26.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF, February 2020. Accessed 2026-11-26.
- [OAuth 2.0 Security Best Current Practice draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-security-topics/) — IETF OAuth Working Group. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
