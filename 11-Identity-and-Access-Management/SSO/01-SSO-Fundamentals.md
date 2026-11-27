---
title: SSO Fundamentals
module: Identity and Access Management
category: SSO
difficulty: Beginner
tags:
  - sso
  - single-sign-on
  - identity-provider
  - service-provider
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OASIS SAML 2.0
  - OpenID Connect Core 1.0
---

# SSO Fundamentals

> [!info]+ Key idea
>
> Single sign-on (SSO) lets a user authenticate once at a central service and then access several applications without entering credentials again. The applications trust a signed statement from the central service instead of collecting the password themselves.

## Why this note exists

A reader new to identity often meets SSO as a product feature. A login page shows a button such as "Sign in with your company account". The button looks simple. The system behind it is not simple. It involves a central identity service, several applications, trust relationships, tokens, and several sessions that must stay in step.

This note builds the mental model. It defines SSO in plain language. It explains the problem SSO solves. It introduces the roles and the vocabulary used in every later note in this category. It shows the two-session structure that makes SSO both convenient and hard to secure. By the end, you should be able to draw an SSO system on paper and name each part.

## Definition

Single sign-on is an authentication arrangement in which one authentication act grants access to multiple related but independent systems. The user signs in once. Later applications accept proof of that sign-in instead of asking for the credential again.

The word "single" refers to the user experience. The user performs one primary authentication. The word "sign-on" refers to the creation of a security context. That context describes who the user is and when the authentication happened. Applications consume the context.

A system that provides SSO has at least two kinds of participant.

- An identity provider, shortened to IdP, is the service that authenticates the user and issues a statement about the authentication.
- A service provider, shortened to SP, or a relying party, shortened to RP, is an application that trusts the IdP and grants access based on the statement.

The IdP is central. The applications are separate. The trust between them is the foundation of the whole design.

> [!important]+ Authentication and authorization are different
>
> SSO carries authentication. It confirms who the user is. It does not by itself decide what the user may do inside an application. Authorization still happens in the application or in a separate policy service. See [[04-Authentication-and-Application-Session]] and the authorization category for that half of the problem.

## The problem SSO solves

Before SSO, every application kept its own user list and its own password store. A user needed one credential per application. This created four problems.

1. Password overload. Users reused passwords or wrote them down. Reuse meant that one breach could unlock many systems.
2. Administrative cost. Each application needed account creation, password reset, and deletion workflows. A leaver could leave orphaned accounts behind.
3. Weak consistency. Access decisions differed between applications. One system enforced multi-factor authentication (MFA) and another did not.
4. Poor visibility. No single place recorded when a user authenticated or which applications they reached.

SSO addresses these problems by moving authentication to one place. The IdP owns the credential and the MFA policy. Applications stop storing passwords. Administrators disable one account to cut access everywhere. Audit logs gather in one location.

SSO also introduces a new trade-off. One credential now opens many applications. A compromise of that credential has a larger blast radius. Security work shifts from protecting many password stores to protecting one IdP and the trust links around it.

## A short history

SSO ideas appeared in the 1990s. Kerberos, described in RFC 4120, provided single sign-on inside a network using tickets and symmetric cryptography. It still underpins enterprise desktop sign-on today.

Web SSO arrived later. SAML 1.0 appeared in 2002 and SAML 2.0 became an OASIS standard in 2005. SAML let a web application redirect a browser to a central site and receive a signed XML assertion in return. See [[12-SAML-for-SSO]].

OpenID Connect was finalised in 2014. It built an identity layer on OAuth 2.0 and used JSON Web Tokens instead of XML. See [[13-OIDC-for-SSO]]. Cloud identity providers then made SSO a standard service. Modern enterprises often combine aKerberos desktop sign-on with a cloud IdP through federation.

## Core terminology

The following table collects the vocabulary used throughout this category. Learn these terms before reading the deeper notes.

| Term | Meaning |
|---|---|
| Identity provider (IdP) | The service that authenticates a user and issues an assertion or token. |
| Service provider (SP) | An application that consumes an assertion to grant access. Also called a relying party. |
| Relying party (RP) | The client application in OpenID Connect that relies on the provider for authentication. |
| Principal | The entity being authenticated, usually a person or a workload. |
| Assertion | A signed statement from an IdP about an authentication event and attributes. |
| Token | A structured credential that carries claims. It may be a JWT or an opaque string. |
| Claim | A single fact in an assertion or token, such as a subject identifier. |
| Session | A period of trust between a user agent and a service after authentication. |
| Federation | An agreement between independent organisations to accept each other's identity statements. |
| Identity broker | A service that translates between different identity protocols and providers. See [[11-Identity-Broker]]. |
| Circle of trust | A set of providers and applications that agree to accept each other's signed statements. |

## The high-level architecture

The diagram below shows the essential SSO participants and the direction of the main messages. The user agent is the browser. The IdP is central. Two applications depend on it.

```mermaid
flowchart TD
  U["User at browser"] -->|"requests app"| SP1["Application A"]
  SP1 -->|"redirect for authentication"| IDP["Central identity provider"]
  U -->|"authenticates once"| IDP
  IDP -->|"signed assertion or token"| SP1
  U -->|"requests app"| SP2["Application B"]
  SP2 -->|"redirect for authentication"| IDP
  IDP -->|"signed assertion or token"| SP2
```

The important point is the shape. Both applications point to the same IdP. The user never sends the password to the applications. Each application receives proof from the IdP. The browser carries the proof between them.

In practice the browser makes many requests. It fetches the application page. It follows a redirect to the IdP. It posts a form or sends a request back to the application. The application then validates the proof before it creates a local session. The validation step is where security lives. An application that accepts an unvalidated statement is trusting a stranger.

> [!warning]+ Never trust a decoded token
>
> Decoding a JSON Web Token only reads its contents. It does not prove the contents are true. An application must validate the signature, issuer, audience, expiry, and context before it acts on a token. This rule applies to every SSO protocol. See [[25-IdP-Compromise]] for the consequences of ignoring it.

## The two-session model

SSO creates two distinct sessions. Confusing them causes many bugs and many security failures.

The first is the IdP session. It exists between the browser and the identity provider. It proves that the user authenticated at the IdP. It is often held in a cookie scoped to the IdP domain.

The second is the application session. It exists between the browser and one application. It proves to that application that the user has already been authenticated. It is usually held in a different cookie scoped to the application domain.

The diagram below shows the session boundary. Each box is a separate trust domain. Cookies do not cross the boundary automatically.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie"| IDP["Identity provider session"]
  B -->|"App A cookie"| A["Application A session"]
  B -->|"App B cookie"| BAPP["Application B session"]
  IDP -->|"assertion at first login"| A
  IDP -->|"assertion at first login"| BAPP
```

The boundary matters for three reasons.

1. Logging out of one application does not end the IdP session. The user can sign into the next application without a prompt. That is the convenience of SSO.
2. Ending the IdP session does not automatically destroy application sessions. Each application must receive a logout signal and destroy its own session. See [[23-Logout-Propagation]].
3. Each session has its own timeout. The IdP may expire after eight hours while an application expires after thirty minutes. Mismatched timeouts create surprising behaviour. See [[21-Timeout-Policy]].

## A typical web SSO flow

The following numbered flow describes a first login to an application. The exact messages depend on the protocol. The shape is the same in SAML and OpenID Connect.

1. The user opens Application A in a browser.
2. Application A finds no local session cookie. It redirects the browser to the IdP with an authentication request. The request names the application and includes a return address.
3. The browser follows the redirect. The IdP checks for an existing IdP session.
4. If no IdP session exists, the IdP shows a login page. The user authenticates with a password and MFA. The IdP creates an IdP session and sets a cookie.
5. The IdP redirects the browser back to Application A. The response carries a signed assertion or an authorization code that leads to a token.
6. Application A validates the proof. It checks the signature, issuer, audience, time window, and request identifier.
7. Application A creates a local session and sets its own cookie. The user sees the application.
8. The user later opens Application B. The browser already has an IdP session. The IdP may return proof immediately with no prompt. Application B validates the proof and creates its own session.

Steps 4 and 8 explain why SSO feels like magic. The first login involves a visible prompt. The second login is silent because the IdP session already exists.

## Federation and the enterprise case

SSO inside one organisation is relatively simple. All systems belong to one administrative domain. Problems appear when organisations must share identity.

Federation is an agreement between independent organisations to accept identity statements from one another. A company may let staff sign into a partner portal using their company account. The partner does not store the company password. It trusts the company IdP. See [[02-Identity-Federation]] and [[10-Federated-SSO]].

A browser SSO standard such as SAML makes federation practical. Both sides exchange metadata that contains signing certificates and endpoint addresses. The trust is configured in advance. This is why federation is described as a circle of trust. Every member agrees on who issues statements and how to verify them.

## Benefits and costs

SSO is valuable but not free. A clear view of both sides helps a designer make good choices.

| Benefit | Explanation |
|---|---|
| Better user experience | One authentication serves many applications. Fewer prompts mean fewer mistakes. |
| Fewer passwords | Users have fewer credentials to reuse, forget, or write down. |
| Central policy | MFA and password rules are enforced in one place. |
| Faster deprovisioning | Disabling one account cuts access across connected applications. |
| Consolidated audit logs | Authentication events gather at the IdP. |

| Cost | Explanation |
|---|---|
| Larger blast radius | One compromised credential reaches many applications. |
| High-value target | The IdP becomes a prime attack target. See [[25-IdP-Compromise]]. |
| Complex logout | Sessions live in many places and must be ended together. See [[23-Logout-Propagation]]. |
| Dependency | If the IdP is unavailable, new logins fail across the estate. |
| Trust management | Federation links require certificate and configuration care. See [[26-Federation-Trust-Abuse]]. |

## Security analysis

The main assets in an SSO system are the IdP signing key, the IdP session cookie, application session cookies, issued tokens, and the trust configuration. Each asset crosses a trust boundary.

A useful way to reason about threats is STRIDE. STRIDE stands for Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege. Applied to SSO:

- Spoofing occurs when an attacker forges an assertion or steals a session cookie.
- Tampering occurs when a redirect address or a token claim is changed in transit. TLS and signatures defend against this.
- Repudiation occurs when logs are incomplete. An administrator cannot reconstruct who authenticated.
- Information disclosure occurs when tokens appear in logs or browser history.
- Denial of service occurs when the IdP is overwhelmed. New logins stop across all applications.
- Elevation of privilege occurs when an application trusts an assertion meant for a different audience. See [[30-Excessive-Trust]] and [[31-Cross-Tenant-Identity-Errors]].

Mitigations follow from the assets. Protect signing keys in a hardware security module or a managed key service. Set cookies with the Secure and HttpOnly attributes and the SameSite policy. Validate every field of every assertion. Keep tokens out of logs. Monitor the IdP for unusual authentication patterns. Use short token lifetimes and rotation.

Residual risk remains. A compromised IdP can issue valid statements for any user. No amount of application-level validation detects a signing key used by an attacker. This is why IdP protection is the highest priority in an SSO design.

## Practical example: reading an IdP configuration

A administrator often needs to confirm the basic SSO settings of a local test provider. The command below reads a configuration file that uses the widely used YAML format. It uses only synthetic values. Nothing here is a real credential.

```yaml
# Synthetic lab configuration for a single identity provider.
idp:
  issuer: "https://idp.lab.example/realms/cyberlab"
  authorization_endpoint: "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/auth"
  token_endpoint: "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/token"
  jwks_uri: "https://idp.lab.example/realms/cyberlab/protocol/openid-connect/certs"
  clock_skew_seconds: 60
applications:
  - name: "app-alpha"
    client_id: "synthetic-alpha"
    redirect_uri: "https://alpha.lab.example/callback"
  - name: "app-beta"
    client_id: "synthetic-beta"
    redirect_uri: "https://beta.lab.example/callback"
```

Purpose: the file records the endpoints and redirect addresses that two applications use. Prerequisites: a local lab IdP and two local applications with the hostnames shown. Dependencies: none beyond a text editor. There are no secrets in this file; a real client secret belongs in a secret store, never in a note.

To display selected fields on a Linux or macOS shell, a reader can use a small Python snippet. The `yaml` package must be installed with `python -m pip install pyyaml`.

```python
import os
import yaml

config_path = os.environ["SSO_LAB_CONFIG"]
with open(config_path, "r", encoding="utf-8") as handle:
    config = yaml.safe_load(handle)

print("Issuer:", config["idp"]["issuer"])
for app in config["applications"]:
    print("App:", app["name"], "Redirect:", app["redirect_uri"])
```

The script reads the path from an environment variable. It prints the issuer and each redirect address. Expected output is three lines with the synthetic values from the file. If the file is missing, Python raises `FileNotFoundError`. If the YAML is malformed, the parser raises a scanner error. A reader can set the variable with `export SSO_LAB_CONFIG=./sso-lab.yaml` before running the script.

Security considerations: this script only reads public configuration. It never prints a secret. Limitations: it does not validate that the addresses are reachable. A completion check would call each endpoint and compare the issuer value.

> [!note]+ Code validation status
>
> The snippet is logically complete but is marked NOT_TESTED because it was not executed in this environment. Output is illustrative, not captured.

## Common mistakes and misconceptions

Several misunderstandings recur in SSO projects.

- "SSO means one password everywhere." SSO means one authentication event. The IdP may use a passwordless method or a certificate. The user may still hold several credentials for systems outside the SSO circle.
- "A JWT proves the user is genuine." Only a validated JWT with a correct signature, issuer, audience, and expiry is evidence. See [[13-OIDC-for-SSO]].
- "Logging out of the IdP logs out every application." Front-channel and back-channel logout must be configured and honoured. Many applications ignore it. See [[29-Logout-Failures]].
- "OAuth 2.0 provides SSO." OAuth 2.0 is an authorization framework. OpenID Connect or a similar identity layer provides the authentication half. See [[14-OAuth-and-SSO-Distinction]].
- "Federation means sharing passwords." Federation shares signed statements, never passwords.

## Where SSO fits in the wider identity system

SSO is one component of an identity architecture. It depends on identity repositories and provisioning. It is consumed by applications and policy engines. It cooperates with MFA and with privileged access controls. The Integration category of this domain connects these pieces.

In a Zero Trust design, SSO supplies an authenticated identity and an authentication context. A policy engine combines that context with device health and network signals before granting access. SSO alone is not Zero Trust. It is one input to a decision.

Organisations often run several SSO modes at once.Kerberos covers desktop login. SAML covers legacy web applications. OpenID Connect covers modern applications and APIs. An identity broker connects them. See [[08-Enterprise-and-Desktop-SSO]] and [[11-Identity-Broker]].

## Trust boundaries in detail

A trust boundary is a line where one component stops trusting another and starts verifying evidence. SSO crosses several such lines. A designer who cannot name the boundaries cannot defend them.

The first boundary is between the user and the IdP. The user proves identity with a credential or a passwordless method. The IdP proves it is the real provider by presenting a TLS certificate for the correct hostname. The user agent checks that certificate. If the hostname check fails, a phishing site may collect the credential.

The second boundary is between the IdP and the application. The IdP issues a signed statement. The application verifies the signature with a public key obtained from a trusted source. It also checks that the statement names the correct audience. A statement meant for another application must be rejected.

The third boundary is between the browser and each application. The application sets a session cookie. The browser sends that cookie only to the matching domain, subject to cookie attributes. An application that accepts a session identifier from a URL parameter has erased this boundary. See [[20-Session-Cookies]].

The fourth boundary is between an IdP and another IdP in a federation. Each side publishes metadata with endpoints and certificates. Each side decides which statements to accept. Federation trust must be explicit and narrow. See [[26-Federation-Trust-Abuse]].

Each boundary needs its own controls. Encryption protects data in transit. Signatures protect statements at rest and across hops. Validation checks context such as issuer, audience, and time. Logging records what happened. No single control covers all four boundaries.

## Comparing SSO approaches

SSO is a goal, not one protocol. Different environments reach the goal with different tools. The table below gives a first orientation. Later notes explain each row in detail.

| Approach | Typical environment | Mechanism | Main strength | Main limit |
|---|---|---|---|---|
| Kerberos | Corporate Windows domain | Tickets from a key distribution centre | Strong mutual authentication inside a domain | Needs special configuration across the public internet |
| SAML 2.0 | Enterprise web applications | Signed XML assertion through the browser | Mature federation support | XML complexity and careful validation required |
| OpenID Connect | Modern web and mobile applications | ID token and UserInfo over OAuth 2.0 | JSON friendly and API oriented | Requires correct token validation discipline |
| Integrated Windows Authentication | Windows desktops and intranet sites | Negotiate with Kerberos or NTLM | Silent sign-on inside a domain | Weaker when used across untrusted networks |
| Identity broker | Mixed cloud and on-premise estates | Translation between protocols | Connects systems that cannot speak the same protocol | Adds another component to secure |

Kerberos and Integrated Windows Authentication usually cover the desktop. SAML and OpenID Connect cover web applications. An identity broker joins the two worlds. A realistic enterprise runs all of these at once. See [[17-SSO-Protocol-Comparison]].

## Availability and failure modes

SSO improves security but concentrates risk. When the IdP is unavailable, users cannot start new sessions anywhere. Existing application sessions usually continue until they expire. This behaviour surprises help desks. A user who is already signed in may work normally while a colleague cannot log in.

Designers reduce this risk in several ways.

1. Deploy the IdP as a highly available service with more than one instance.
2. Keep application sessions independent of IdP uptime so existing work continues.
3. Cache signing keys in applications with a bounded time-to-live. An application that refetches keys on every login will fail during a brief network outage.
4. Document a break-glass procedure for emergency access to critical applications. Break-glass accounts need strict monitoring. See the Privileged Access Management category of this domain.
5. Monitor authentication success rates and alert on a sudden drop.

A second failure mode is stale configuration. A signing key rotates at the IdP but an application still trusts the old certificate. New statements fail validation. The symptom looks like an outage. A planned key rollover with overlapping trust solves this.

A third failure mode is clock drift. Assertions carry time limits. If the application clock and the IdP clock differ by more than the allowed skew, valid statements are rejected. Network Time Protocol should synchronise all participants.

## Practical example: inspecting session cookies

A learner can observe the two-session model in a local lab using browser developer tools. The steps below use synthetic hostnames that resolve only inside the lab.

1. Open Application A at `https://alpha.lab.example` in a browser.
2. Complete the sign-in at the lab IdP.
3. Open developer tools and select the Storage or Application tab.
4. Expand Cookies for `idp.lab.example` and note the cookie name, domain, path, Secure flag, HttpOnly flag, and SameSite value.
5. Expand Cookies for `alpha.lab.example` and repeat the observation.
6. Open Application B and confirm that a new cookie appears for `beta.lab.example` while the IdP cookie stays the same.

The observation confirms the session boundary. Each host owns its cookie. The IdP cookie is present once. No application can read the IdP cookie because the browser enforces the same-origin policy.

A similar check can be made from a command line with `curl`. The `-I` option fetches headers only. The command below shows the `Set-Cookie` header returned by an application after a successful lab login. It assumes a session cookie stored in a local file and never prints a real credential.

```bash
curl -I --cookie ./lab-cookie-jar.txt https://alpha.lab.example/dashboard
```

Expected output is a block of response headers including `HTTP/2 200` and a `Set-Cookie` line only if the server issued a new session. On a normal request the server usually sets no new cookie. If the response is `HTTP/2 302` to the IdP, the local session was not recognised. Common causes are an expired cookie, a wrong domain, or a blocked SameSite policy.

Security considerations: never paste a captured cookie into a note or a shared document. A session cookie is a bearer credential. Anyone who holds it can act as the user. Limitations: `curl` does not execute JavaScript, so it cannot complete an interactive login. It is useful only after a session has been established.

## Audit and monitoring considerations

SSO centralises authentication logs. That is a benefit only if the logs contain the right fields. A useful IdP audit record includes a timestamp, an event type, a subject identifier, an issuer, a client or application identifier, a session identifier that is not the cookie value, an authentication method, a result, and a source address.

The record must not include passwords, MFA secrets, refresh tokens, or access tokens. A log that stores these values becomes a second credential store with weaker protection.

Applications should log their own session events as well. A complete picture joins the IdP authentication event with the application session creation and the logout event. Without that join, an investigator cannot tell whether a user's application session survived an IdP logout. See [[36-SSO-Audit-Logging]].

Monitoring should alert on patterns that suggest abuse. Repeated authentication failures for one subject suggest guessing. A single subject that reaches many applications in a short time suggests token theft or session hijacking. A login from an unusual location suggests account takeover. Alerts must be tuned to the lab or production baseline to avoid noise.

## Summary

SSO moves authentication to a central identity provider and lets applications trust signed proof. It reduces password sprawl and centralises policy. It also creates a high-value target and a two-session structure that complicates logout. The rest of this category examines the architectures, protocols, sessions, attacks, and implementation patterns that follow from this model.

## References

- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) - IETF. October 2012. Accessed 2026-11-27.
- [Web Single Sign-On Interoperability Profile](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) - OASIS. Accessed 2026-11-27.
- [Microsoft Learn: Single sign-on](https://learn.microsoft.com/azure/active-directory/manage-apps/what-is-single-sign-on) - Microsoft. Accessed 2026-11-27.
