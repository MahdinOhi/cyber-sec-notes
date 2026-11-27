---
title: SSO Protocol Comparison
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - comparison
  - saml
  - openid-connect
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OpenID Connect Core 1.0
  - RFC 4120 Kerberos V5
---

# SSO Protocol Comparison

> [!info]+ Key idea
>
> SAML, OpenID Connect, Kerberos, and Integrated Windows Authentication all enable SSO, but they solve different problems. Choosing the right one depends on the environment, the applications, and the trust boundary.

## Why this note exists

A reader who knows four protocols still needs to choose between them. This note compares them directly. It explains where each is strong, where each is weak, and how they fit together in a real estate.

## The protocols at a glance

| Protocol | Standard body | Proof format | Best environment | Main strength | Main limit |
|---|---|---|---|---|---|
| SAML 2.0 | OASIS | Signed XML assertion | Enterprise web federation | Mature federation | XML validation complexity |
| OpenID Connect | OpenID Foundation | Signed JWT ID token | Web and mobile applications | JSON and API friendly | Requires strict token validation |
| Kerberos | IETF RFC 4120 | Encrypted tickets | Internal domain networks | Mutual authentication, no password replay | Needs KDC, clocks, domain membership |
| IWA | Microsoft and IETF RFC 4559 | Negotiated tokens | Windows intranet sites | Silent sign-on | Legacy fallback risk |

OAuth 2.0 is not in this table as an SSO protocol. It is an authorization framework. OpenID Connect supplies identity on top of it. See [[14-OAuth-and-SSO-Distinction]].

## Authentication proof compared

Every SSO protocol carries proof. The form of that proof matters.

SAML uses a signed XML assertion. The proof is visible to the browser but protected by a signature. The application validates the signature and several conditions.

OpenID Connect uses a signed JWT called an ID token. In the recommended flow the browser carries a short-lived code. The application exchanges the code for tokens server to server.

Kerberos uses an encrypted ticket. The browser is not involved. The client presents the ticket to the service in a protocol header.

IWA is a wrapper that carries Kerberos or NTLM tokens in HTTP headers for browsers.

| Aspect | SAML assertion | ID token | Kerberos ticket |
|---|---|---|---|
| Readable by client | Yes | Yes | No |
| Integrity protection | Signature | Signature | Encryption by KDC |
| Audience check required | Yes | Yes | Service key |
| Time window | Conditions | exp and iat | Ticket lifetime |
| Browser carries proof | Yes | Code, not token | No |

## Trust model compared

SAML and OpenID Connect rely on signing keys. A relying party pins an issuer and verifies proof with a public key. Trust is configured through metadata or discovery.

Kerberos relies on shared keys and a KDC. A service trusts the KDC because it holds a shared key. A client trusts the service if mutual authentication succeeds.

IWA inherits the Kerberos or NTLM trust model. NTLM has weaker trust because it lacks mutual authentication.

The trust boundary differs. Web protocols cross the public internet. Kerberos usually stays inside a network. Federation extends web protocols across organisations. Cross-realm trust extends Kerberos across domains.

## Session model compared

All four models create more than one session.

SAML creates an IdP session and one session per service provider. OpenID Connect creates an OP session and one session per relying party. Kerberos creates a logon session at the workstation and tickets for services. IWA uses the Windows logon session plus an application session.

The diagram below shows the common pattern.

```mermaid
flowchart TD
  C["Central authentication authority"] -->|"proof"| A["Application A session"]
  C -->|"proof"| B["Application B session"]
  C -->|"own session"| S["Central session"]
  S -->|"silent proof"| A
  S -->|"silent proof"| B
```

Ending one application session does not end the central session or other application sessions. Logout must be designed for every protocol. See [[23-Logout-Propagation]].

## Security properties compared

| Property | SAML | OIDC | Kerberos | IWA |
|---|---|---|---|---|
| Mutual authentication | Possible via protocol design | Via TLS and validation | Native with Kerberos | Depends on mechanism |
| Phishing resistance | With strong IdP auth | With strong IdP auth | Strong with smart card | Strong with smart card |
| Replay protection | InResponseTo and cache | nonce and short expiry | Ticket lifetime | Ticket or challenge |
| Delegation | Limited | Access tokens | Constrained delegation | Inherits Kerberos |
| Public internet | Yes | Yes | No without bridge | No |

No protocol is automatically secure. Each depends on correct configuration and validation.

## Choosing a protocol

A simple decision guide follows.

1. If the application is a modern web or mobile app, choose OpenID Connect.
2. If the application is an enterprise web app with existing SAML support, keep SAML.
3. If the user is on a Windows domain and the service is internal, Kerberos or IWA gives silent sign-on.
4. If two organisations need federation, use SAML or OpenID Connect with explicit trust.
5. If protocols differ, use an identity broker. See [[11-Identity-Broker]].

A real estate often needs several protocols at once. The goal is consistent policy, not one protocol everywhere.

## Migration considerations

Moving from one protocol to another is a project. Applications may be hard to change. A broker can translate during the transition. See [[11-Identity-Broker]].

A migration should be per application. Record the current protocol, the target protocol, and the owner. Test login, logout, and revocation before switching. Keep a rollback path.

SAML to OpenID Connect is common. The IdP can usually issue both. The application change is the work.

## Real-world scenario: a mixed estate

A company has a Windows domain. The intranet uses IWA. A legacy portal uses SAML. A new customer app uses OpenID Connect. A partner federation uses SAML through a broker.

The IdP is the policy point. It enforces MFA. It issues SAML assertions to the portal and OpenID Connect tokens to the customer app. It accepts a validated Windows identity from the intranet bridge.

Users see one sign-on experience. Behind the scenes four protocols operate. The security team monitors logs from all paths.

## Security analysis

Each protocol has a distinct failure mode.

SAML fails on XML validation errors and weak metadata trust. OpenID Connect fails on token validation errors and browser token storage. Kerberos fails on clock skew and weak service account keys. IWA fails on NTLM fallback and broad browser zones.

A review should check the failure mode for each protocol in use. A common checklist cannot cover all of them.

Residual risk is shared. A compromised IdP or KDC affects every application that trusts it. Protocol choice does not remove that concentration.

## Practical example: comparing validation checks

The following table lists the checks a relying party performs in SAML and OpenID Connect. It is a planning aid, not executable code.

| Check | SAML | OpenID Connect |
|---|---|---|
| Issuer | Entity ID | iss claim |
| Audience | Audience restriction | aud claim |
| Time | NotBefore and NotOnOrAfter | exp and iat |
| Request binding | InResponseTo | nonce and state |
| Integrity | XML signature | JWS signature |
| Replay | Assertion cache | Nonce and short expiry |

A reviewer can use this table to confirm that no check is missing.

## Detailed comparison of user experience

The protocols feel different to users.

With SAML and OpenID Connect, a user sees a redirect to an IdP. The first login shows a page. Later logins may be silent.

With Kerberos and IWA, the user sees no login page inside the domain. Authentication happened at workstation sign-in.

With a browser outside the domain, Kerberos and IWA cannot help. A VPN or a web SSO bridge is needed.

| Scenario | Likely protocol | User experience |
|---|---|---|
| Corporate workstation, intranet | IWA or Kerberos | Silent |
| Corporate workstation, SaaS app | SAML or OIDC | Silent after IdP login |
| Personal device, cloud app | OIDC | IdP login page |
| Partner portal | SAML federation | Partner IdP login |

## Comparison of operational cost

Each protocol has an operational burden.

SAML needs metadata exchange and certificate rotation. OpenID Connect needs discovery, client registration, and key refresh. Kerberos needs clock synchronisation, SPN hygiene, and domain controller health. IWA adds browser zone configuration.

A small organisation may prefer one web protocol to reduce burden. A large enterprise accepts several because the applications require them.

## Comparison of revocation

Revocation is difficult in all four protocols.

SAML assertions expire quickly. A replay cache stops reuse. But a created application session persists until logout.

OpenID Connect tokens expire. Refresh tokens can be revoked. Application sessions still persist.

Kerberos tickets expire. Disabling an account stops new ticket requests. Existing tickets remain until expiry.

IWA inherits Kerberos behaviour. A Windows logoff ends the workstation session but may not end web sessions.

The common rule is that proof revocation does not equal session revocation. A design must handle both. See [[22-Session-Revocation]].

## Comparison of standards maturity

Kerberos is the oldest, standardised in RFC 4120. SAML 2.0 became an OASIS standard in 2005. OAuth 2.0 appeared in 2012 and OpenID Connect in 2014. Current OAuth security guidance is RFC 9700 from January 2025.

Maturity brings stable tooling. It also brings legacy deployments. A SAML deployment from 2008 may still use old certificates. A Kerberos domain may still use weak encryption types.

## Key takeaways

Four rules guide selection. Use OpenID Connect for new web and mobile applications. Keep SAML where enterprise federation exists. Use Kerberos and IWA inside domains. Use a broker when protocols must meet.

## Protocol interaction diagram

The diagram below shows how the four protocols meet in one estate. Each application speaks one protocol. The IdP and broker translate.

```mermaid
flowchart TD
  D["Windows domain KDC"] -->|"tickets"| IWA["Intranet site via IWA"]
  D -->|"validated identity"| BR["Identity broker"]
  BR -->|"SAML assertion"| SAM["Legacy portal"]
  BR -->|"OIDC token"| MOD["Modern application"]
  IDP["Cloud IdP"] -->|"OIDC token"| SAAS["Cloud service"]
  SAMLIDP["Partner IdP"] -->|"SAML assertion"| BR
```

The important idea is that the user sees one identity. The protocols are implementation choices behind the scenes.

## Federation support

SAML and OpenID Connect are designed for federation across organisations. They carry signed proof that can cross a boundary. They publish metadata or discovery documents.

Kerberos supports cross-realm trust inside networks. It is less suited to the public internet because it needs KDC access and shared keys.

IWA is not a federation protocol. It is a browser mechanism inside a domain.

## Phishing resistance

Phishing resistance depends mostly on the initial authentication method, not the SSO protocol. A security key or certificate can resist phishing. A password and SMS code cannot.

SAML and OpenID Connect can carry authentication context so an application knows a strong method was used. Kerberos with a smart card gives strong local authentication. IWA inherits that.

A design should choose the authentication method first, then the protocol. See the MFA category of this domain.

## Cost of errors

A validation error in SAML or OpenID Connect can let an attacker forge a login. A clock or SPN error in Kerberos causes an outage rather than a breach. A zone error in IWA can leak authentication tokens to a hostile site.

Different errors have different severity. A review should focus on errors that create access rather than errors that deny access.

## Final decision table

| Requirement | Recommended protocol |
|---|---|
| New web application | OpenID Connect |
| Existing enterprise portal | SAML 2.0 |
| Internal Windows service | Kerberos |
| Intranet browser access | IWA with Kerberos preferred |
| Cross-organisation access | SAML or OpenID Connect federation |
| Mixed protocols | Identity broker |

## Closing perspective

Protocol choice is a means to an end. The end is consistent authentication, clear proof, and reliable logout. A mixed estate is normal. A clear map of which protocol does what is more valuable than forcing uniformity.

## Related notes

Detailed protocol notes appear in [[12-SAML-for-SSO]], [[13-OIDC-for-SSO]], [[15-Kerberos-SSO]], and [[16-Integrated-Windows-Authentication]]. Broker translation is covered in [[11-Identity-Broker]].

## Extended discussion

This section covers user experience, operations, revocation, and selection.

### User experience

SAML and OpenID Connect show a redirect to an IdP. The first login shows a page. Later logins may be silent. Kerberos and IWA show no page inside the domain. Outside the domain a VPN or bridge is needed.

### Operational cost

SAML needs metadata and certificate rotation. OpenID Connect needs discovery, registration, and key refresh. Kerberos needs clocks, SPNs, and domain controllers. IWA adds browser zones.

### Revocation

SAML assertions expire quickly and use a replay cache. OpenID Connect tokens expire and refresh tokens can be revoked. Kerberos tickets expire and disabled accounts stop new requests. IWA inherits Kerberos. In all cases proof revocation is not session revocation.

### Standards maturity

Kerberos is the oldest. SAML 2.0 dates from 2005. OpenID Connect from 2014. RFC 9700 is the current OAuth guidance from 2025. Maturity brings tooling and legacy deployments.

### Selection

Use OpenID Connect for new web and mobile apps. Keep SAML where federation exists. Use Kerberos and IWA inside domains. Use a broker when protocols meet.

## Additional depth

The theme of SSO protocol selection benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

### Deep reference

This section consolidates the working knowledge needed to operate and review SSO safely. It is written as a reference so a reader can return to it when configuring a system.

### Reference model

An SSO system has one authentication authority and several relying applications. The authority holds the credential and decides whether a user is genuine. It issues proof in a format the applications can verify. The applications consume the proof and create local state.

The models differ in the form of proof. A SAML assertion is a signed XML document. An OpenID Connect ID token is a signed JSON Web Token. A Kerberos ticket is encrypted for a service. Integrated Windows Authentication carries a negotiated token in HTTP headers. OAuth 2.0 access tokens authorize API calls but do not authenticate a user.

Regardless of format, proof must be validated. Validation means checking integrity with a signature or encryption, checking the issuer, checking the audience, checking the time window, and checking the request binding. A system that skips a check accepts proof it did not intend to accept.

### Session model

Authentication creates a central session. Each application creates its own session. The sessions are independent records with independent lifetimes. The browser holds cookies scoped to different domains.

The central session enables silent sign-on. When a user visits a new application, the IdP can issue proof without a prompt. This is convenient and risky. A stolen central cookie reaches many applications.

Logout and revocation must reach every session. A logout at one application ends only that session. A logout at the IdP can signal all applications. An incident requires immediate revocation at every layer.

### Cookie model

A session cookie carries an opaque identifier. It should be Secure so it travels only over HTTPS. It should be HttpOnly so scripts cannot read it. It should use a SameSite value that supports the flow without allowing cross-site abuse. It should be scoped to the exact host.

Rotation replaces the identifier at authentication and at step-up. A replayed old identifier should be rejected. Logout clears the cookie and destroys the server record.

### Timeout model

An idle timeout ends an abandoned session. An absolute timeout caps total lifetime. Both are needed. A background poll should not reset the idle timer. A warning may let a user extend within the absolute ceiling.

Token lifetimes are separate from session timeouts. A token bounds proof. A session bounds local state. A refresh token has its own lifetime. A design should document all timers.

### Trust model

Trust is configured, not assumed. An application pins one issuer and one audience. A federation link has an owner and a review date. A client registration lists exact redirect addresses. A key set is fetched from a known source and cached with a bounded lifetime.

Excessive trust is a common flaw. Accepting any issuer, ignoring the audience, or keeping a stale federation link widens the accepted proof. Least privilege applies to trust.

### Threat model

Use STRIDE as a checklist. Spoofing means forged proof or stolen identifiers. Tampering means changed messages. Repudiation means missing records. Information disclosure means leaked attributes or secrets. Denial of service means an unavailable authority. Elevation of privilege means proof accepted for the wrong audience or tenant.

Mitigations map to these threats. Signatures and issuer checks address spoofing. Exact matching and encryption address tampering. Complete logs address repudiation. Attribute minimisation and log filtering address disclosure. Redundancy and rate limits address denial of service. Audience checks and tenant filters address elevation.

### Detection model

A detection programme watches authentication rates, failure reasons, new client registrations, certificate changes, key use, and cross-application activity. A correlation identifier joins records across systems. Logs are exported so one compromised component cannot erase evidence.

Alerts should be tuned to a baseline. A single unusual login may be normal. A burst of failures or a new wildcard redirect is not.

### Incident model

An incident response follows a sequence. Contain the affected component. Preserve evidence. Determine whether keys were exposed. Rotate keys if needed. End sessions. Revoke tokens. Signal applications. Rebuild from a clean state. Review logs.

A team should practice rotation and revocation before an incident. A lab makes the steps familiar.

### Verification checklist

1. Confirm the issuer and audience in proof.
2. Confirm signature validation with the correct key.
3. Confirm state and nonce binding.
4. Confirm exact redirect matching.
5. Confirm cookie attributes.
6. Confirm both session timeouts.
7. Confirm logout propagation.
8. Confirm revocation reaches every layer.
9. Confirm logs contain no secrets and share a correlation identifier.
10. Confirm negative tests are rejected.

### Operational checklist

Maintain an inventory of applications, issuers, clients, redirects, keys, and logout endpoints. Review federation links quarterly. Rotate keys with overlap except during compromise. Patch the IdP. Test backup and restore. Train administrators on phishing resistance.

### Scale considerations

At scale, automate provisioning and reconciliation. Use shared session storage. Cache keys with a bounded lifetime. Use analytics for unusual patterns. A manual process drifts and fails.

In a Zero Trust design, SSO provides identity and authentication context. A policy engine adds device and network signals. SSO is one input to the decision.

### Final reflection

The protocols differ in format and message flow. The security lessons do not. Validate proof. Protect sessions. Narrow trust. Log everything relevant. Practice recovery. These rules apply to every SSO deployment.


## Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

SAML, OpenID Connect, Kerberos, and IWA all enable SSO with different proof formats and trust models. Modern web applications favour OpenID Connect. Enterprise federation still uses SAML. Kerberos and IWA cover internal domains. Most estates use several protocols at once.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The Kerberos Network Authentication Service (V5), RFC 4120](https://www.rfc-editor.org/rfc/rfc4120) - IETF. July 2005. Accessed 2026-11-27.
- [SPNEGO-based Kerberos and NTLM HTTP Authentication, RFC 4559](https://www.rfc-editor.org/rfc/rfc4559) - IETF. June 2006. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Learn: Authentication protocols](https://learn.microsoft.com/windows-server/security/windows-authentication/windows-authentication-overview) - Microsoft. Accessed 2026-11-27.
