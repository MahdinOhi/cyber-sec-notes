---
title: Browser-Based SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - browser
  - redirect
  - saml
  - oidc
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OpenID Connect Core 1.0
  - RFC 9700 OAuth Security Best Current Practice
---

# Browser-Based SSO

> [!info]+ Key idea
>
> Browser-based SSO uses the user's browser as the messenger between an application and an identity provider. The browser carries redirects and signed proof. It never carries the user's password to the application.

## Why this note exists

Most SSO that people see happens in a browser. A user clicks a login button, the page jumps to a central site, and perhaps a second later they are back. The mechanism behind that jump matters. It determines where tokens travel, what cookies are set, and what an attacker can steal.

This note explains browser-based SSO in detail. It describes the role of the browser, the redirect chain, the bindings used by SAML and OpenID Connect, and the cookie behaviour of the two sessions. It also examines the browser-specific attacks that target these flows.

## The browser as a messenger

A browser-based SSO flow involves three parties. The user agent, which is the browser, visits the application. The application decides that authentication is needed and redirects the browser to the IdP. The IdP authenticates the user and redirects the browser back with proof.

The browser is not a trusted participant. It is a carrier. Every value it holds can be inspected, delayed, or replayed by a user or by malware. Protocols therefore protect the values with signatures, identifiers, and time limits.

Three properties of the browser shape the design.

1. The browser stores cookies per domain. A cookie set by the IdP is not sent to the application. This separation creates the two-session model.
2. The browser follows redirects automatically. A crafted redirect can send a user to a hostile site. Redirect address validation is essential.
3. The browser executes JavaScript from the pages it loads. A cross-site scripting flaw can read non-HttpOnly cookies and act as the user.

> [!important]+ The password goes to one place
>
> In a correct browser SSO flow, the password is typed into a page served by the IdP. The application never sees it. If a login form on the application domain asks for the corporate password, the design is password synchronization or a phishing risk, not SSO. See [[05-SSO-vs-Password-Synchronization]].

## The redirect chain

A typical flow follows a predictable chain of requests. Understanding it helps a reader debug real systems.

1. The user requests a protected page at the application.
2. The application finds no valid local session. It builds an authentication request and returns an HTTP redirect to the IdP authorization endpoint. The request contains a client identifier, a redirect address, a state value, and protocol-specific parameters.
3. The browser follows the redirect. The IdP receives the request and checks the client identifier and redirect address.
4. The IdP checks for its own session cookie. If one exists, the user is already authenticated. If not, the IdP serves a login page.
5. The user authenticates. The IdP sets its session cookie.
6. The IdP redirects the browser back to the registered redirect address with a code, a token, or a SAML response.
7. The application receives the request. In OpenID Connect it exchanges the code at the token endpoint from its server. In SAML it validates the signed response directly.
8. The application creates a local session and sets its own cookie.
9. The browser follows a final redirect to the originally requested page.

The browser is involved in steps 2, 3, 6, and 9. Steps 4, 5, and 8 involve a direct relationship between the browser and one service. Step 7 may involve a server-to-server call that the browser never sees.

## Architecture diagram

The diagram below shows the SSO architecture with the browser in the middle. Both applications rely on the same IdP. The browser carries the messages.

```mermaid
flowchart TD
  U["User at browser"] -->|"request page"| APP["Application"]
  APP -->|"302 redirect with request"| U
  U -->|"follow redirect"| IDP["Identity provider"]
  IDP -->|"login page"| U
  U -->|"credentials and MFA"| IDP
  IDP -->|"302 redirect with proof"| U
  U -->|"proof delivered"| APP
  APP -->|"validate proof"| VAL["Validation library and keys"]
  APP -->|"local session cookie"| U
  U -->|"second application"| APP2["Application B"]
  APP2 -->|"redirect"| IDP
```

The important detail is that proof passes through the browser. A signed assertion can safely pass through an untrusted carrier because a change breaks the signature. A bearer token is different. Anyone who reads it can use it. This is why modern flows prefer an authorization code exchanged server to server.

## Session boundary diagram

The browser holds separate cookies for separate domains. The diagram below shows that boundary. The IdP cookie is not visible to either application.

```mermaid
flowchart LR
  BR["Browser"] -->|"cookie for idp.lab.example"| IDP["IdP session"]
  BR -->|"cookie for alpha.lab.example"| A["Application A session"]
  BR -->|"cookie for beta.lab.example"| B["Application B session"]
  IDP -->|"proof through browser"| A
  IDP -->|"proof through browser"| B
```

Each cookie has its own attributes. The IdP cookie should be Secure, HttpOnly, and SameSite=Lax where the flow permits. Application cookies should follow the same rules. A cookie set with SameSite=Strict may break a cross-site login redirect because the browser withholds it on the return request. A designer must test this rather than guess.

## SAML bindings in the browser

SAML 2.0 defines bindings that describe how messages travel. Two bindings matter for browser SSO.

The HTTP Redirect binding places a signed SAML request in the URL query string. It is used for the request from the application to the IdP. The message is signed and often deflated and encoded. A URL has length limits, so the message must stay small.

The HTTP POST binding places a signed SAML response in an HTML form that the browser submits automatically. It is used for the response from the IdP to the application. A form body has no practical length limit, so it can carry a larger assertion.

A third binding, artifact binding, uses a small reference and a back-channel lookup. It is less common.

In all cases the application must validate the response. Validation includes the signature, the issuer, the audience, the destination, time conditions, and the InResponseTo value where the request was initiated. See [[12-SAML-for-SSO]].

## OpenID Connect in the browser

OpenID Connect builds on the OAuth 2.0 authorization code flow. The application redirects the browser to the IdP with a scope that includes `openid`. After authentication the IdP returns an authorization code to the registered redirect address. The application exchanges the code at the token endpoint from its server.

The ID token proves authentication. The access token authorizes API calls. The application must validate the ID token. Validation includes the signature, issuer, audience, expiry, issue time, and nonce. Decoding a JSON Web Token is not validation. See [[13-OIDC-for-SSO]].

Public clients such as single-page applications cannot keep a client secret. They use PKCE, defined in RFC 7636. Current guidance says public clients must use PKCE and authorization servers must support it and mitigate downgrade. The `S256` method is the only one that does not expose the verifier.

Browser-based applications are exposed to token theft through cross-site scripting. Current best practice avoids storing tokens in browser storage where scripts can read them. A backend-for-frontend pattern keeps tokens at a server and gives the browser only a session cookie.

> [!warning]+ OAuth 2.0 alone is not authentication
>
> OAuth 2.0 is an authorization framework. It does not define how a client learns who the user is. Browser SSO that needs identity uses OpenID Connect or SAML. See [[14-OAuth-and-SSO-Distinction]].

## Cookies and the SameSite issue

The SameSite cookie attribute controls whether a browser sends a cookie on cross-site requests. It matters in SSO because login flows cross sites.

A cookie with SameSite=Strict is withheld on requests that originate from another site. If the IdP redirects back to the application and the application needs a cookie written earlier in the flow, Strict can break it.

A cookie with SameSite=Lax is sent on top-level navigations that use a safe method such as GET. It works for most redirect-based flows. It blocks many cross-site request forgery attacks.

A cookie with SameSite=None is sent on all cross-site requests. It must also carry the Secure attribute. It is needed for some embedded or federated scenarios and increases exposure to cross-site request forgery.

A designer should test the flow in a real browser. Cookie behaviour differs slightly between browsers and changes over time. An assumption that is not tested becomes a support ticket.

## Browser-specific attacks

Browser SSO has a distinct attack surface.

Open redirect. If the IdP accepts an arbitrary redirect address, an attacker can send a victim through a real authentication and then to a hostile site. The hostile page may capture a code. Exact redirect matching prevents this. See [[27-Redirect-Misconfiguration]].

Cross-site request forgery. An attacker may cause a browser to submit a request with the user's cookies. A state value bound to the browser session defeats this in the authorization flow. See the OAuth 2.0 category of this domain.

Session fixation. An attacker plants a known session identifier before login. Rotation at authentication defeats it. See [[24-Session-Fixation-and-Hijacking]].

Cross-site scripting. A script can read cookies that are not HttpOnly and call endpoints as the user. HttpOnly cookies and a content security policy reduce this.

Tab nabbing and mix-up. An attacker may confuse the browser about which provider is legitimate. The `iss` parameter in authorization responses, standardised in RFC 9207, helps a client confirm the issuer. See [[26-Federation-Trust-Abuse]].

Token leakage in history or referrer. A token in a URL may appear in browser history or in a Referer header. Authorization codes are short lived and single use. Tokens should not appear in URLs after the exchange.

## Practical example: constructing a safe redirect check

The following Python function illustrates exact redirect address matching. It uses only synthetic values and the standard library.

```python
from urllib.parse import urlsplit

REGISTERED = "https://alpha.lab.example/callback"

def redirect_allowed(candidate: str) -> bool:
    return candidate == REGISTERED

samples = [
    "https://alpha.lab.example/callback",
    "https://alpha.lab.example/callback/extra",
    "https://alpha.lab.example/callback?evil=1",
    "https://evil.example/callback",
]
for value in samples:
    print(value, "->", redirect_allowed(value))
```

Purpose: the function demonstrates that a registered redirect address must match exactly. Prerequisites: Python 3. Dependencies: none. The `urlsplit` import is unused in the strict comparison but shows the parsing option that must not be used for normalisation here.

Expected output is `True` for the first sample and `False` for the other three. A design that compares only the host would accept the second and third samples. That mistake can route a code to an attacker-controlled path.

Security considerations: a real client compares the exact string from registration with the exact string in the request. It must not decode, canonicalise, or append anything. Limitations: the function does not check that the registered value itself was set securely.

> [!note]+ Code validation status
>
> The example is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Comparing browser SSO protocols

| Aspect | SAML 2.0 | OpenID Connect |
|---|---|---|
| Browser request binding | HTTP Redirect | HTTP Redirect |
| Browser response binding | HTTP POST form | Redirect with code |
| Server-to-server step | Not required in basic flow | Code exchange at token endpoint |
| Proof format | Signed XML assertion | Signed ID token, a JWT |
| Browser-visible proof | Entire assertion | Short-lived code |
| Key distribution | Metadata certificate | JSON Web Key Set |

SAML exposes the assertion to the browser. Because it is signed, exposure is acceptable, but logs must be filtered. OpenID Connect keeps the main token server to server, which reduces exposure. Both are widely used.

## Real-world scenario: a silent second login

A user signs in to a project portal. Ten minutes later they open a document service from the same dashboard. The document service redirects to the IdP. The IdP sees a valid session cookie and returns proof immediately. The user sees no login page.

This is the expected browser SSO behaviour. It works because the IdP cookie survived the first login. If the user had logged out at the application rather than at the IdP, the IdP cookie would remain and the silent login would still occur. This distinction confuses users and is a frequent source of support tickets. See [[23-Logout-Propagation]].

## Operational considerations

Browser SSO depends on time. Redirects must complete quickly. Token and assertion lifetimes are short. Clock skew between IdP and application can invalidate proof. Synchronise clocks with Network Time Protocol and allow a small bounded leeway.

Browser updates change cookie and redirect behaviour. A regression test that exercises the login flow in a supported browser should run after updates. A flow that works in a command-line client may fail in a browser with strict cookie rules.

Logging should record the state of each step without recording tokens. A useful record names the client, the issuer, the result, and a correlation identifier. A record that includes the full URL may include a code and must be filtered.

## Common mistakes

- Accepting a redirect address that merely starts with the registered value.
- Putting an access token in a URL fragment that scripts can read.
- Using SameSite=Strict without testing the login flow.
- Treating a browser redirect as proof of authentication.
- Storing ID tokens in browser local storage.
- Ignoring the state parameter and the nonce.
- Logging full callback URLs.

## Advanced considerations

Single-page applications have no server to keep a secret. The backend-for-frontend pattern puts a small server beside the browser. The server holds tokens and exposes a session cookie to the browser. This reduces token exposure while keeping the user experience.

Mobile and desktop applications use a loopback redirect or a custom scheme. The browser is still involved in the authorization request, but the callback is delivered to the application. The security rules on redirect matching still apply.

In a Zero Trust design, browser SSO supplies identity and authentication context. Device posture and network signals are added by a policy engine. The browser flow alone does not make an access decision.

## Detailed message flow with state and nonce

The security of a browser flow depends on values that bind one request to one response. Two such values matter.

State is generated by the client before it sends the user to the IdP. The client stores it in the user's current session. The IdP echoes it back in the response. The client compares the returned value with the stored value. A mismatch means the response belongs to a different browser session and must be discarded. State primarily defends against cross-site request forgery and login CSRF.

Nonce is an OpenID Connect value. The client generates it and places it in the authentication request. The IdP copies it into the ID token. The client compares the token's nonce with the stored value. A mismatch means the token was not issued for this request. Nonce primarily defends against replay of an ID token.

SAML uses a similar idea called InResponseTo. The request carries an identifier. The response names the request it answers. The application checks that it issued that request and that the response is fresh.

A correct implementation uses a cryptographically random value with at least 128 bits of entropy. The value is single use. It is removed after the check. A client that reuses state or nonce loses the binding.

The diagram below shows where these values enter the flow.

```mermaid
flowchart TD
  C["Client generates state and nonce"] -->|"stores in session"| S["Client session store"]
  C -->|"sends in request"| IDP["Identity provider"]
  IDP -->|"echoes state and nonce"| BR["Browser returns response"]
  BR -->|"response received"| V["Client compares values"]
  S -->|"stored value"| V
  V -->|"match accepted"| OK["Create session"]
  V -->|"mismatch"| REJ["Reject response"]
```

## Cookie lifecycle in the browser flow

Cookies appear at several points. The table below summarises them.

| Cookie | Set by | Scope | Purpose |
|---|---|---|---|
| IdP session cookie | IdP | IdP domain | Records authentication at the IdP |
| Application session cookie | Application | Application domain | Records acceptance at the application |
| Temporary state cookie | Application or IdP | Own domain | Carries a short-lived binding value during login |
| Consent cookie | IdP | IdP domain | Records whether the user consented to a client |

A temporary binding cookie often carries only an opaque reference. The actual state value lives in server storage. This avoids trusting the browser with the security decision.

Consent cookies matter in OAuth 2.0 and OpenID Connect. An attacker may try to obtain a consent decision from a victim. This is called consent phishing. The IdP should show a clear client name and scopes. A record of consent should be reviewable and revocable.

## Back-channel steps

Not every step passes through the browser. OpenID Connect uses a back-channel call from the application server to the token endpoint. The application presents the authorization code and its client authentication. The token endpoint returns an ID token and possibly an access token and refresh token.

Back-channel logout also avoids the browser. The IdP sends a direct request to each registered application to end a session. This is more reliable than front-channel logout because it does not depend on the browser loading a page. The application must expose a logout endpoint and verify the request. See [[23-Logout-Propagation]].

A back-channel step has its own security needs. The application authenticates to the token endpoint with a secret or a private key. The IdP authenticates a logout request with a signed JWT or a shared secret. TLS protects both.

## Detailed STRIDE analysis

Spoofing: an attacker forges a response. Signatures, state, nonce, and InResponseTo checks defeat this.

Tampering: an attacker changes a redirect address or a token. Exact redirect matching and signature validation detect it.

Repudiation: a login cannot be reconstructed. Correlation identifiers in logs at both sides solve this.

Information disclosure: a code or token appears in a log or a Referer header. Filter logs and avoid URLs for tokens.

Denial of service: an attacker floods the callback endpoint. Rate limit and validate cheaply before expensive checks.

Elevation of privilege: a response from a different issuer is accepted. Check the issuer and the `iss` response parameter where supported.

Residual risk includes malware on the user's device. Browser protocols cannot defend against an attacker who controls the endpoint.

## Testing the flow in a lab

A learner can observe the flow with browser developer tools.

1. Open the Network tab and preserve logs.
2. Sign in to a local application that uses the IdP.
3. Find the initial 302 response from the application. Read the Location header. Confirm the client identifier, redirect address, and state value.
4. Find the response from the IdP. Confirm that the state value matches the stored one.
5. In OpenID Connect, find the server-to-server token request if the tools expose it. In a local application this may be visible in application logs rather than browser tools.
6. Confirm that two cookies exist for two domains.

The purpose is to see that the browser carries only a code in a modern flow. The actual token exchange happens on the server. A flow that exposes an ID token in the browser URL needs review.

## Common mistakes revisited

- Omitting state because the flow "works without it".
- Accepting a state value of fixed length or predictable content.
- Treating a redirect back to the application as proof of authentication.
- Using a wildcard redirect address during development and keeping it in production.
- Disabling SameSite entirely to fix a login problem.
- Writing full callback URLs to logs.

## Key takeaways

Four rules cover most browser SSO work. The browser is a messenger, not a trusted party. Cookies for the IdP and the application are separate. State and nonce bind a response to one request. Exact redirect matching and strict validation stop the common attacks. The same four rules reappear in the SAML and OpenID Connect integration notes later in this category. They are worth checking whenever a login flow changes or a new application is onboarded.

## Additional depth

The theme of browser-based SSO flows and cookies benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

### Principles

Start with the trust boundary. Every SSO design has a central authority and several relying parties. The authority authenticates. The relying parties validate proof. The boundary between them is where security lives.

Validate everything. A signature confirms integrity but not intent. The issuer must be expected. The audience must match. The time window must be current. The request binding must be present. Each check narrows what the system accepts.

Keep sessions separate. The central session and each application session are different records with different lifetimes. Ending one does not end the others. Logout and revocation must reach every layer.

Use least privilege. Trust one issuer per application. Request only needed scopes. Release only needed attributes. Remove stale federation links and retired clients.

### Common failure patterns

Configuration errors cause most incidents. A wildcard redirect address, a wrong issuer, a missing nonce check, or a stale certificate produces either an outage or a vulnerability. A change process with review prevents many of these.

Time errors are frequent. Clock drift invalidates proof. A small bounded leeway helps but cannot hide large drift. Synchronise clocks across all participants.

Revocation is often incomplete. Disabling an account stops new logins but not existing sessions. A complete response ends sessions, revokes tokens, signals applications, and rotates keys when needed.

### Operational practice

Maintain an inventory. Record the issuer, client identifiers, redirect addresses, key sources, and logout endpoints for every application. A missing entry becomes an incident.

Export logs. An attacker who controls one component should not erase evidence. Join records with a correlation identifier. Filter tokens and secrets.

Test regularly. Exercise login, silent login, logout, revocation, and key rotation in a lab. Negative tests matter more than positive ones because they prove the boundaries work.

### Security analysis using STRIDE

Spoofing is addressed by signatures, issuer checks, and protected cookies. Tampering is addressed by signatures and exact matching. Repudiation is addressed by complete logs. Information disclosure is addressed by attribute minimisation and log filtering. Denial of service is addressed by rate limits and redundant instances. Elevation of privilege is addressed by audience checks and tenant filters.

Residual risk remains. A compromised central authority can issue valid proof. Short sessions and step-up authentication limit the damage. No protocol removes the need to protect the authority.

### Practical verification

A lab should confirm the following behaviours.

1. A valid authentication creates exactly one central session and one session per application.
2. A second application signs in silently.
3. Invalid proof is rejected and creates no session.
4. A changed issuer, audience, or request binding is rejected.
5. Logout reaches every session when configured.
6. A disabled account loses new access and its sessions end.
7. Logs contain the correlation identifier and no secrets.

Each result should be recorded. A failed check is a finding to resolve.

### Advanced considerations

At scale, automation matters. Provisioning creates accounts. Reconciliation finds orphans. Key rotation runs on a schedule. Analytics detect unusual patterns. A manual process does not scale and drifts over time.

In a Zero Trust design, SSO supplies identity and authentication context. A policy engine combines that with device and network signals. SSO is one input, not the whole decision.

Migration is gradual. Applications move one at a time. A broker can translate protocols. A recorded owner and a rollback path keep the migration safe.

### Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

Browser-based SSO uses redirects to carry authentication requests and signed proof. The browser holds two separate cookies for the IdP and the application. The design is convenient but exposes it to redirect, session, and token attacks. Exact redirect matching, cookie attributes, and strict validation are the main defences. A tested login flow is more trustworthy than an untested configuration, especially after a browser or IdP update or a cookie policy change.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Bindings for HTTP](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) - IETF. September 2015. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) - IETF. October 2012. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
