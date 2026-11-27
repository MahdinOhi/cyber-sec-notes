---
title: OpenID Provider and Relying Party
module: Identity and Access Management
category: OpenID Connect
difficulty: Beginner
tags:
  - openid-connect
  - openid-provider
  - relying-party
  - roles
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OpenID Connect Discovery 1.0
---

# OpenID Provider and Relying Party

> [!info]+ Key idea
>
> The OpenID Provider authenticates the user and issues signed identity statements. The Relying Party requests those statements, validates them, and creates an application session. The two roles divide trust and work in OpenID Connect.

## Why roles matter

Every OpenID Connect deployment has at least two active parties. One party knows the user. The other party wants to know the user. The protocol gives these parties precise names and precise duties. Clear roles prevent design mistakes.

This note defines both roles in detail. It also explains the trust contract between them. It shows what each side must do and what each side must never do.

## The OpenID Provider

An OpenID Provider, shortened to OP, is an OAuth 2.0 authorization server that is capable of authenticating the end user. It can provide claims to a relying party about the authentication event and the end user.

The definition has two parts. First, the OP is an authorization server. That means it already speaks OAuth 2.0. It has an authorization endpoint and a token endpoint. Second, the OP performs authentication. It verifies that the person is who they claim to be. It creates a statement about that verification.

An OP is not a directory. It may read a directory behind the scenes. It may use a password database, a certificate, a passkey, or a multi-factor service. The protocol does not care how authentication happens inside the OP. It cares that the OP produces a trustworthy statement.

### Responsibilities of the OpenID Provider

The OP performs these duties.

1. Publish metadata that describes its issuer identifier and endpoints.
2. Publish public keys that the RP can use to verify signatures.
3. Register clients and store their redirect URIs and metadata.
4. Receive authentication requests at the authorization endpoint.
5. Validate request parameters before acting on them.
6. Authenticate the end user.
7. Obtain consent when consent is required.
8. Issue an authorization code or other response according to the response type.
9. Exchange codes for tokens at the token endpoint after authenticating the client.
10. Issue ID tokens with the required claims.
11. Issue access tokens for protected resources such as UserInfo.
12. Return claims at the UserInfo endpoint when presented with a valid access token.
13. Maintain session state so that logout can propagate.
14. Support logout requests from RPs.

Each duty has a security consequence. A missing duty is a gap. For example, an OP that does not validate the redirect URI can be used to send codes to an attacker.

### Internal components of an OpenID Provider

A production OP is a set of cooperating services.

| Component | Purpose |
|---|---|
| Authorization endpoint | Handles browser requests and returns codes or tokens. |
| Token endpoint | Exchanges codes and refresh tokens for new tokens. |
| UserInfo endpoint | Returns profile claims for a valid access token. |
| Discovery document | Publishes endpoint URLs and capabilities. |
| JWKS endpoint | Publishes public verification keys. |
| Registration endpoint | Accepts dynamic client registration requests. |
| Session manager | Tracks logged-in sessions and session identifiers. |
| Consent store | Records which clients the user approved. |
| Key manager | Generates, rotates, and retires signing keys. |
| Audit service | Records authentication and token events. |

These components need not be separate machines. They are logical functions. A small lab OP may run them in one process.

## The Relying Party

A Relying Party, shortened to RP, is an OAuth 2.0 client application that requires end-user authentication and claims from an OP. The RP trusts the OP. That trust is why it is called relying.

An RP can be a web application, a native application, or a single-page application. The type changes the security options. A web application can keep a client secret. A browser-only application cannot. That difference drives the choice of client authentication method and flow.

### Responsibilities of the Relying Party

The RP performs these duties.

1. Discover or configure the OP metadata.
2. Register with the OP and store the client identifier securely.
3. Build an authentication request with the correct parameters.
4. Generate a cryptographically random state value and nonce.
5. Bind state to the browser session.
6. Redirect the user agent to the OP authorization endpoint.
7. Receive the response at a pre-registered redirect URI.
8. Validate state before using the response.
9. Exchange the authorization code at the token endpoint.
10. Validate the ID token completely.
11. Retrieve UserInfo claims when needed.
12. Create a local application session.
13. Handle logout requests from the OP.
14. Protect all stored tokens and secrets.

Notice that the RP does not authenticate the user. The RP authenticates the statement from the OP. This distinction is central. The RP delegates authentication and consumes a signed result.

### Internal components of a Relying Party

| Component | Purpose |
|---|---|
| Request builder | Creates authorization request URLs and parameters. |
| State store | Holds state and nonce values tied to the browser session. |
| Redirect handler | Receives callbacks and validates response parameters. |
| Token client | Calls the token endpoint and handles token responses. |
| Token validator | Checks signature and claims of the ID token. |
| Key cache | Holds OP public keys with a bounded lifetime. |
| UserInfo client | Calls UserInfo with the access token. |
| Session store | Maintains the local application session. |
| Logout handler | Processes RP-initiated and OP-initiated logout. |

## The trust contract

The relationship between OP and RP is a contract. Both sides must honour it.

The OP promises to authenticate the user, sign the ID token with its private key, issue claims that describe the authentication event, and protect its endpoints with TLS.

The RP promises to register exact redirect URIs, send a fresh state and nonce, validate the ID token against issuer and audience and time, keep secrets confidential, and never trust decoded claims without validation.

Violation of the contract creates specific attacks.

- If the RP ignores state, an attacker can inject a response. See `OAuth2/20-State-Parameter.md`.
- If the RP ignores nonce, an attacker may replay an old ID token. See [[25-Nonce-and-Auth-Time]].
- If the OP skips redirect URI matching, an attacker can steal a code. See `OAuth2/21-Redirect-URI-Validation.md`.
- If the RP accepts `alg=none`, an attacker can forge a token. See [[29-Signature-and-Algorithm-Confusion]].

> [!important]+ Trust is not blind
>
> The RP relies on the OP, but it still verifies every message. Cryptographic verification replaces human trust. A signed statement from an unexpected issuer is not useful. An ID token with the wrong audience is not useful.

## Full message flow between the roles

The next diagram shows the roles with their channels. It includes the full OpenID Connect authentication flow. The browser is shown as the user agent. The back-channel calls skip the browser.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request app page
  RP->>RP: Create state and nonce
  RP->>U: Redirect to OP authorization endpoint
  U->>OP: Authentication request with openid scope
  OP->>U: Authenticate user
  OP->>U: Obtain consent
  U->>RP: Callback with code and state
  RP->>RP: Compare returned state with stored state
  RP->>OP: Token request with code and client auth
  OP->>RP: ID token and access token
  RP->>RP: Validate signature and claims
  RP->>OP: UserInfo request with access token
  OP->>RP: User claims
  RP->>U: Set session cookie and show page
```

Read the diagram in three phases.

Phase one is preparation and front-channel redirect. The RP creates state and nonce before it sends the user away. The state is bound to the browser session. The nonce is stored for later comparison.

Phase two is authentication at the OP and the callback. The OP authenticates the user through any method it supports. Consent is separate. The callback carries a code, not tokens, in the Authorization Code flow.

Phase three is back-channel exchange and validation. The RP authenticates itself to the token endpoint. It receives tokens. It validates the ID token. It may call UserInfo. It then establishes a local session.

## Mapping OpenID Connect roles to OAuth 2.0 roles

The role names often cause confusion. The mapping is simple.

| OAuth 2.0 role | OpenID Connect role |
|---|---|
| Client | Relying Party |
| Authorization server | OpenID Provider |
| Resource owner | End user |
| Resource server | UserInfo endpoint, or any protected API |

The end user is the resource owner in OAuth terms. In OpenID Connect the focus shifts. The end user is the subject of authentication. The UserInfo endpoint acts as a resource server when it returns profile claims.

An OP may also issue access tokens for other APIs. Those APIs are resource servers too. The ID token is not meant for those APIs. See [[03-ID-Token-vs-Access-Token]].

## Client types and what the roles imply

OAuth 2.0 defines two client types. The distinction changes the RP duties.

A confidential client can keep credentials secret. A server-side web application is the usual example. It can use client secret basic, client secret post, client secret JWT, or private key JWT at the token endpoint. See [[12-Client-Registration]].

A public client cannot keep credentials secret. A browser-only application or a mobile application is the usual example. A public client must use PKCE. Current security guidance also requires that refresh tokens for public clients be sender-constrained or rotated. See [[15-Authorization-Code-with-PKCE]] and `OAuth2/30-RFC-9700-OAuth-Security-BCP.md`.

The OP must know the client type. Registration records it. The token endpoint applies the matching authentication method.

> [!warning]+ Do not embed a client secret in a browser
>
> A secret shipped to a browser is public. Anyone can read it in the source or in the network trace. A browser-only RP must be registered as a public client and must use PKCE.

## Security analysis of the two roles

### Assets held by the OpenID Provider

- User credentials and authenticators.
- Private signing keys.
- Session records.
- Consent records.
- Client registration data.

Loss of a signing key is the worst case. An attacker who signs ID tokens can impersonate any user at any RP that trusts the OP. Key protection and rotation are therefore critical. See [[26-Key-Rotation]].

### Assets held by the Relying Party

- Client credentials.
- State and nonce values.
- Access tokens and refresh tokens.
- Local session identifiers.
- User claims received from the OP.

Loss of a refresh token can allow long-term access. Loss of a session cookie can allow account takeover. These assets need different storage rules.

### Trust boundaries

Four boundaries matter.

1. Browser to OP. TLS and certificate checks protect this boundary.
2. Browser to RP callback. State protects this boundary against injection.
3. RP server to OP token endpoint. Client authentication and TLS protect this boundary.
4. OP key store to signature. Hardware or isolated key storage protects this boundary.

### Threats and mitigations

| Threat | Affected role | Mitigation |
|---|---|---|
| Authorization code interception | RP | PKCE and exact redirect URI matching |
| ID token replay | RP | Nonce and expiry validation |
| Issuer impersonation | RP | Exact issuer match and certificate check |
| Key substitution | RP | Key from trusted jwks_uri only |
| Consent phishing | OP and user | Clear consent UI and registered client names |
| Session fixation | RP | New local session after login |
| Logout denial of service | RP | Validate logout tokens before acting |

Residual risk remains. A compromised OP compromises every RP that trusts it. A compromised RP exposes the claims it received and the tokens it holds. Federation concentrates risk by design.

## Practical example: building and storing state and nonce

The following Python code shows how an RP prepares a request. It uses the standard library. It demonstrates state and nonce generation and session binding.

Purpose. Create request values that cannot be guessed and that are tied to the browser session.

Prerequisites. Python 3.9 or later. A web framework that provides a server-side session. This example uses a dictionary to stand in for that session.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import os

SESSION = {}

def random_token(byte_count=32):
    return base64.urlsafe_b64encode(os.urandom(byte_count)).decode("ascii").rstrip("=")

def prepare_login(session_id):
    state = random_token()
    nonce = random_token()
    SESSION[session_id] = {"oidc_state": state, "oidc_nonce": nonce}
    return state, nonce

def consume_state(session_id, returned_state):
    expected = SESSION.get(session_id, {}).get("oidc_state")
    SESSION.pop(session_id, None)
    if not expected:
        raise RuntimeError("No pending authentication for this session")
    if not secrets_equal(expected, returned_state):
        raise RuntimeError("State mismatch. Reject the response")
    return True

def secrets_equal(left, right):
    import hmac
    return hmac.compare_digest(left, right)

state, nonce = prepare_login("synthetic-session-1001")
print("state length", len(state))
print("nonce length", len(nonce))
```

Explanation of the code.

- `random_token` uses `os.urandom`, which draws from the operating system entropy source.
- Base64url encoding makes the value safe in a URL. Padding is removed because OAuth parameters do not need it.
- `prepare_login` stores both values in a server-side session keyed by a synthetic session identifier.
- `consume_state` removes the pending record before comparing. This prevents reuse of the same state.
- `hmac.compare_digest` gives constant-time comparison. This reduces timing leakage.
- The session identifier is synthetic. No real user data appears.

Execution.

```bash
python3 prepare_login.py
```

Expected output format. Two lines with integer lengths are printed. Illustrative output follows. It is not captured output.

```text
state length 43
nonce length 43
```

Error handling. A missing session record raises `RuntimeError`. A mismatch also raises `RuntimeError`. A real application returns a generic error page and logs the event without logging the values.

Security considerations. Never place state or nonce in a client-side cookie that the user can edit without a signature. Never reuse a nonce. Never log the raw values.

Limitations. This example does not build the full authorization URL. It does not implement a real session store. It does not validate the ID token. See [[05-Authentication-Request-and-Response]] for the next step.

Testing. Run the script twice and confirm that the two states differ. Then call `consume_state` twice and confirm the second call fails. Code status: NOT_TESTED in this note.

## Common mistakes and misconceptions

Mistake one. Believing the RP authenticates the user. The OP authenticates. The RP validates the result.

Mistake two. Treating the OP as a user database. The OP is an issuer of statements. Profile data is delivered through UserInfo, not by direct database reads.

Mistake three. Registering wildcard redirect URIs. Exact string matching is required. A wildcard creates an open redirect path for code theft.

Mistake four. Using the same client identifier for every environment. Development, test, and production should have separate registrations.

Mistake five. Assuming one OP serves all users. Discovery can locate different OPs for different identifiers. An RP may federate with several OPs.

Mistake six. Skipping logout handling. An RP that ignores OP logout notifications leaves stale sessions. See [[20-Front-Channel-and-Back-Channel-Logout]].

## Worked incident: an unvalidated callback

A concrete scenario shows why the role duties matter. Consider a synthetic deployment with one OP at `idp.example.test` and one RP at `rp.example.test`.

The RP registers the redirect URI `https://rp.example.test/callback`. An attacker registers a different client at the same OP. The attacker sets the redirect URI to a page they control. The attacker starts a login and captures a valid authorization code.

The attacker then sends a crafted link to a victim who is logged in at the RP. The link points to the RP callback with the attacker's code. If the RP does not check state, it accepts the code. It exchanges the code at the token endpoint. It receives an ID token for the attacker's session. It creates a local session for the attacker's identity. The victim's browser now shows the attacker's account.

This attack is called authorization code injection. Two controls stop it. First, the RP generates a random state value and binds it to the victim's browser session. The crafted link does not contain that value. The RP rejects the callback. Second, PKCE binds the code to the original client instance through a code verifier. The attacker does not have the verifier.

Notice that neither control requires changes at the OP beyond correct registration. The failure is entirely at the RP. The trust contract places the duty of callback validation on the RP for a reason.

A second scenario shows a failure at the OP. The OP accepts a redirect URI that differs from the registered value by a path suffix. The attacker supplies the unregistered suffix. The code is sent to a location the attacker monitors. Exact string matching stops this. The specification is explicit. Simple string comparison is required.

A third scenario involves logout. An attacker sends an unsigned logout request to an RP. The RP clears the victim's session. This is a denial of service. Back-channel logout requires a signed logout token for this reason. Front-channel logout relies on a registered URI and optional session parameters. See [[20-Front-Channel-and-Back-Channel-Logout]].

## Failure modes and recovery

Both roles must fail in a safe way. Failure handling is part of the design, not an afterthought.

When the OP cannot authenticate a user, it returns an error to the registered redirect URI. It never issues a code. When the OP cannot validate a request, it shows an error page at the OP. It does not redirect to an unregistered URI.

When the RP cannot validate a callback, it must not create a session. It should show a generic error. It must not fall back to accepting the response. A silent failure that accepts the response is worse than a visible error.

When the RP cannot validate an ID token, it must discard all tokens from that response. It must not call UserInfo with the access token from the same response. Tokens from one response share a context. A bad context invalidates all of them.

When the token endpoint is unavailable, the RP should keep the pending state for a short time or restart the flow. It must not reuse the code after a long delay. Codes are short-lived and single use.

When discovery fails, the RP must use the last known good metadata only within its cache lifetime. It must not fall back to guessed endpoint URLs. Guessed URLs create impersonation risk.

## Federation and large-scale operation

Many organisations connect one RP to several OPs. This is federation. The RP selects the OP from the user's identifier, from a tenant hint, or from a home discovery service.

Federation adds work. The RP must store metadata per issuer. It must cache keys per issuer. It must validate the issuer claim against the issuer selected at the start of the flow. A token from another issuer must be rejected even if the signature verifies.

Large OPs separate the authorization endpoint from the token endpoint behind load balancers. They must share session state and consent state. They must use the same signing key set, or publish all active keys. Key rotation must overlap so that old tokens remain verifiable during the transition.

Audit design must respect privacy. Log issuer, subject, client identifier, event type, and timestamp. Do not log tokens. Do not log raw claims that contain personal data.

In a Zero Trust architecture, the OP is a policy decision point for authentication context. The RP remains a policy enforcement point for its own resources. The identity statement is one signal. Device posture and network context remain separate signals.

## Design checklist for both roles

The following checklist turns the duties into review questions. Use it when reviewing a new integration.

For the OpenID Provider:

1. Does the discovery document expose the correct issuer value?
2. Does every endpoint require TLS with a valid certificate?
3. Are redirect URIs stored as exact strings and compared exactly?
4. Are signing keys stored in a protected key store with rotation?
5. Does the authorization endpoint validate every request parameter?
6. Is consent recorded before claims are released?
7. Are codes single use and short lived?
8. Does the token endpoint authenticate the client before issuing tokens?
9. Does the UserInfo endpoint check the access token audience and scope?
10. Can the OP notify RPs when a session ends?

For the Relying Party:

1. Is the issuer pinned in configuration?
2. Are state and nonce generated with a cryptographic random source?
3. Is state bound to the server-side session and consumed once?
4. Is the ID token validated before the session is created?
5. Are client secrets held in a secret manager?
6. Does a public client use PKCE?
7. Is UserInfo data checked against the ID token subject?
8. Are tokens excluded from logs and error messages?
9. Are logout notifications handled?
10. Is there a documented failure path for each network call?

A review that answers no to any high-numbered security item should stop the deployment. The checklist is intentionally short. Longer controls belong in the implementation notes of this domain.

## Summary

The OP authenticates users and signs statements. The RP requests and validates those statements. The roles map to OAuth 2.0 authorization server and client. The trust contract requires exact issuer matching, exact redirect URI matching, state and nonce validation, and complete ID token validation. Public clients must use PKCE. Both roles hold sensitive assets and need distinct security controls.

The next note explains the difference between the ID token and the access token.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Dynamic Client Registration 1.0](https://openid.net/specs/openid-connect-registration-1_0.html) — OpenID Foundation. December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
