---
title: Federated SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - federation
  - saml
  - circle-of-trust
  - cross-domain
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OpenID Connect Core 1.0
  - NIST SP 800-63-4
---

# Federated SSO

> [!info]+ Key idea
>
> Federated SSO extends single sign-on across organisational boundaries. One organisation authenticates its users and another organisation's applications accept signed proof. No password is shared.

## Why this note exists

SSO inside one organisation relies on common administration. Federation removes that convenience. Two organisations have different directories, different administrators, and different policies. Yet users must move between them.

This note explains how federated SSO works in practice. It covers the trust agreement, the technical exchange, the protocols, and the operational duties. It also explains why federation is both powerful and fragile.

## Definition

Federated SSO is an SSO arrangement where the identity provider and the service provider belong to different administrative domains. The IdP authenticates a user. The SP trusts a signed statement from the IdP.

The phrase "circle of trust" describes the set of participants that have agreed to this arrangement. Each member agrees on which issuers to accept and how to verify statements.

Three properties distinguish federated SSO.

1. The credential stays at the IdP. The SP never receives it.
2. The trust is configured in advance through metadata or registration.
3. The statement is portable and verifiable across the boundary.

> [!important+] Federation is not directory synchronisation
>
> Copying user objects between directories does not create federation. Federation exchanges signed proof at authentication time. See [[02-Identity-Federation]] for the underlying concepts.

## Architecture

The diagram below shows two organisations. Organization A owns the IdP. Organization B hosts the application. The browser carries messages across the boundary.

```mermaid
flowchart TD
  U["User in organization A"] -->|"request"| SPB["Application in organization B"]
  SPB -->|"redirect"| U
  U -->|"authentication request"| IDPA["IdP of organization A"]
  U -->|"authenticates"| IDPA
  IDPA -->|"signed statement"| U
  U -->|"statement delivered"| SPB
  SPB -->|"verify with stored metadata"| META["Federation metadata"]
  SPB -->|"local session"| U
```

The verification step is the trust boundary. The SP checks the signature with a certificate obtained during setup. It checks the issuer name and the audience. It checks the time window and the request identifier.

## Session boundary

Federation creates sessions on both sides. The IdP session lives at the asserting organisation. The application session lives at the relying organisation. A third session may exist at a broker.

```mermaid
flowchart LR
  B["Browser"] -->|"IdP cookie"| IA["IdP session in organization A"]
  B -->|"App cookie"| SB["Application session in organization B"]
  IA -->|"statement at login"| SB
```

Logout is harder in a federation because the two organisations may use different protocols and different logout mechanisms. A user who logs out at the application may still hold an IdP session. See [[23-Logout-Propagation]].

## Federation flow in detail

A typical federated login follows these steps.

1. The user opens the partner application.
2. The application builds an authentication request with an identifier, a return address, and a request identifier.
3. The browser follows a redirect to the partner IdP.
4. The IdP checks for a local session. If none exists, it authenticates the user.
5. The IdP issues a signed statement that names the user, the audience, and the time window.
6. The browser carries the statement back to the application.
7. The application validates every required field before it creates a local session.
8. The user sees the application.

Step 7 is where many failures occur. A statement that is signed but addressed to a different application must be rejected. A statement that expired must be rejected. A statement that does not answer a request this application made must be rejected.

## Trust establishment

Federation begins with an agreement. The technical part of that agreement is an exchange of configuration.

In SAML, each side publishes metadata. The document contains entity identifiers, endpoints, and signing certificates. Each side imports the other's document and pins the expected values.

In OpenID Connect, the relying party fetches discovery data and registers as a client. The provider records an exact redirect address. The relying party pins the issuer and fetches public keys from the published address.

Both models need review. A metadata document from an untrusted source can replace a signing certificate with an attacker's key. A discovery document from a hostile host can point to a fake authorization endpoint. Pin the expected issuer and verify out of band.

## Protocols used

SAML 2.0 is the most common federation protocol in enterprises. It defines assertions, bindings, and a web browser SSO profile. See [[12-SAML-for-SSO]].

OpenID Connect is common in cloud and consumer settings. It adds identity to OAuth 2.0 through an ID token. See [[13-OIDC-for-SSO]].

WS-Federation persists in older Microsoft environments. Kerberos cross-realm trust supports federation inside networks. See [[17-SSO-Protocol-Comparison]].

An identity broker may translate between protocols when two sides cannot agree. See [[11-Identity-Broker]].

## Attribute release

A federated statement often carries attributes. An application may need a name, an email-style identifier, a role, or a department. Each attribute is a disclosure across an organisational boundary.

Good practice follows data minimisation. Release only what the application needs. Prefer opaque identifiers over email-style addresses. Use pairwise identifiers so one application cannot correlate a user with another.

An attribute release policy should be documented. Changes to it should be reviewed. A sudden increase in released attributes may indicate a configuration error or a malicious change.

## Benefits and costs

Federation gives several benefits. Users authenticate at home. Administrators disable one account. The SP avoids storing passwords. Audit gathers at the IdP.

Federation also has costs. The SP depends on a partner it does not control. Trust configuration must be maintained. Logout may not propagate. A partner compromise affects the SP.

| Benefit | Cost |
|---|---|
| No shared passwords | Dependence on partner security |
| Central user lifecycle | Complex trust management |
| Standard protocols | Careful validation required |
| Consolidated authentication logs | Logout coordination is hard |

## Security analysis

A STRIDE review highlights the main risks.

Spoofing: a forged assertion signed with a stolen key. Protect keys and validate signatures.

Tampering: changed attributes. Signatures detect it if the whole statement is signed.

Repudiation: missing records at one side. Use a shared assertion identifier in both logs.

Information disclosure: excessive attributes. Apply release policies.

Denial of service: an unavailable IdP stops new logins. Keep application sessions independent.

Elevation of privilege: a statement from the wrong issuer or audience is accepted. Pin the issuer and check the audience. See [[30-Excessive-Trust]].

Residual risk is unavoidable. Federation means trusting another organisation's authentication decision.

## Practical example: checking a federated statement

The following Python function checks context fields. It does not verify signatures. A real deployment uses a maintained library.

```python
import time

EXPECTED_ISSUER = "https://idp.partner.lab"
EXPECTED_AUDIENCE = "https://app.local.lab"

def check_context(claims: dict) -> bool:
    if claims.get("iss") != EXPECTED_ISSUER:
        return False
    aud = claims.get("aud")
    audiences = [aud] if isinstance(aud, str) else list(aud or [])
    if EXPECTED_AUDIENCE not in audiences:
        return False
    return int(time.time()) < int(claims.get("exp", 0))

sample = {"iss": EXPECTED_ISSUER, "aud": EXPECTED_AUDIENCE,
          "exp": int(time.time()) + 120}
print("accepted:", check_context(sample))
```

Expected output is `accepted: True`. A wrong issuer or audience returns `False`. Security considerations: signature validation is still required. Limitations: no replay cache or clock skew handling.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Operational duties

A federation link has an owner. The owner reviews metadata, rotates certificates, and confirms the link is still needed. A quarterly review removes stale links.

Incident contacts must be known on both sides. A compromise at one organisation must be communicated quickly. A rotation at one side must be coordinated with the other.

Testing should include a negative case. A statement from a different issuer must fail. A statement for a different audience must fail. A statement outside its time window must fail.

## Common mistakes

- Importing metadata without reading it.
- Accepting any issuer that presents a valid signature.
- Leaving a partner link active after the relationship ends.
- Releasing every available attribute.
- Assuming logout propagates automatically.
- Using a shared test certificate in production.

## Governance of a federation

Federation is as much a governance arrangement as a technical one. A technical link that works today may become a risk tomorrow if nobody owns it.

A federation agreement should state the purpose, the parties, the data exchanged, the security expectations, and the incident contact. It should name an owner at each side. It should set a review date.

The technical record should include the metadata source, the expected issuer, the allowed audience, the attribute release list, the signing certificate, and the expiry of that certificate. A change to any of these needs review.

Common governance failures include a partner that no longer exists, a certificate that expired quietly, and an attribute list that grew over time without approval. A quarterly review catches all three.

## Federated logout

Logout in a federation is harder than login. The two sides may use different protocols. The user may have sessions at the IdP, at the broker, and at several applications.

SAML defines a single logout profile. It uses logout requests and responses exchanged through the browser or directly between parties. OpenID Connect defines front-channel and back-channel logout. Front-channel uses the browser to visit each application. Back-channel uses direct server calls.

A design should choose one model and test it. A common failure is to log out at the SP and assume the IdP session ended. The user can then sign into a second application silently.

The diagram below shows the logout path with two applications.

```mermaid
flowchart TD
  U["User requests logout"] -->|"logout request"| IDP["IdP"]
  IDP -->|"front-channel request"| BR["Browser"]
  BR -->|"logout at"| APP1["Application A"]
  BR -->|"logout at"| APP2["Application B"]
  IDP -->|"back-channel request"| APP3["Application C"]
  IDP -->|"clear IdP session"| U
```

The back-channel path is more reliable because it does not depend on the browser rendering a page. It requires the application to expose a protected logout endpoint.

## Federation with multiple partners

An organisation that federates with many partners needs a consistent process. Each partner gets a distinct issuer entry. Each application registers which issuers it accepts.

A design mistake is to accept any issuer that presents a valid signature. Then a new partner can issue proof for an existing application without an application change. This is excessive trust. See [[30-Excessive-Trust]].

A better design uses an allow list per application. Adding a partner requires an explicit change to that list. The change is reviewed and logged.

## Real-world scenario: supplier access

A manufacturer grants supplier staff access to an order portal. The supplier authenticates its staff at its own IdP. The manufacturer's portal trusts the supplier's signed assertions.

The agreement specifies that only staff with the supplier role `order-clerk` may access the portal. The supplier releases that role as an attribute. The portal checks it on every login.

Six months later the supplier changes its IdP signing certificate. The manufacturer imports the new metadata with an overlap window. Both old and new certificates are accepted for one week. After the week the old certificate is removed. No outage occurs.

A year later the contract ends. The manufacturer removes the federation entry and the attribute mapping. A subsequent audit confirms that no supplier account can sign in.

## Detailed STRIDE review

Spoofing: an attacker forges an assertion with a stolen signing key. Protect keys and validate signatures.

Tampering: an attacker changes an attribute in transit. The signature covers the statement and detects the change.

Repudiation: a cross-organisation incident cannot be reconstructed. Use a shared assertion identifier in both logs.

Information disclosure: the supplier learns about the manufacturer's applications through metadata. Limit the metadata content where possible.

Denial of service: the supplier IdP is unavailable. The portal cannot onboard new supplier sessions. Existing sessions continue.

Elevation of privilege: the portal accepts an assertion from a different supplier. Pin the issuer and validate the audience.

Residual risk is the partner's security posture. The portal cannot control how the supplier protects its IdP.

## Practical testing checklist

A lab should verify the following before a federation goes live.

1. A valid assertion from the expected issuer is accepted.
2. An assertion from a different issuer is rejected.
3. An assertion for a different audience is rejected.
4. An expired assertion is rejected.
5. A replayed assertion is rejected.
6. An assertion with a modified attribute is rejected.
7. Logout at the application ends the application session.
8. Logout at the IdP reaches every application.

Each test produces a log entry. The results belong in the federation record.

## Key takeaways

Four rules cover federated SSO. Trust is explicit and per partner. Proof is validated before use. Attributes are disclosures that should be minimised. Logout must be designed across all sessions.

## Operational monitoring

A federation should produce metrics. Authentication success rate per partner, assertion validation failures, and attribute mapping errors are useful. A sudden change for one partner points to a configuration problem on that side.

Logs must include a correlation identifier that both sides can use. When a user reports a failure, support teams need to find the matching event in two systems. A shared identifier saves hours of work.

A rotation calendar tracks certificate expiry. An expired certificate causes a total login failure for that partner. A reminder well before expiry prevents this.

## Federation and the identity lifecycle

Federation does not create accounts. A leaver at the asserting organisation will fail to authenticate after disablement. That stops new access at the relying organisation. Existing application sessions may continue until timeout.

A mover who changes role may keep old attributes in an existing session. A short session lifetime or a policy re-check limits stale access. An application that stores roles in a long-lived session is a risk.

Reconciliation is still needed. A local account at the relying organisation may exist from before federation. It must be removed or blocked, or users could bypass the IdP with a local password.

## Common mistakes revisited

- Assuming federation removes all local accounts.
- Accepting a partner's metadata without checking the issuer.
- Leaving an old partner entry active.
- Ignoring clock skew across organisations.
- Treating a silent login as proof of fresh authentication.
- Skipping negative tests.

## Closing perspective

Federated SSO is the standard answer to cross-organisation access. It works because signed proof can cross a boundary that passwords cannot. It remains safe only while the trust configuration is current and narrow.

## Availability design

A federation depends on an external IdP. If that IdP is unavailable, no new sessions start at the relying application. This is a business dependency that should be understood.

A relying application can reduce the impact. It keeps existing sessions alive until their own timeout. It caches signing keys with a bounded lifetime. It shows a clear error rather than a confusing redirect loop. It records the failure in logs.

A critical application may need a break-glass path. Such a path uses a separately controlled account and produces loud alerts. See the Privileged Access Management category of this domain.

## Authentication context across domains

A statement may describe how authentication happened. Examples include the method, the time, and whether MFA was used. This is authentication context.

Context is useful because a relying application may require a stronger method for a sensitive action. The problem is that different organisations describe methods differently. A `strong` value at one IdP may mean a password at another.

A broker or an agreement can normalise these values. The relying application should never guess. It should map explicit values and reject unknown ones. See [[17-SSO-Protocol-Comparison]].

## Key terms recap

A learner should be able to define asserting party, relying party, metadata, audience restriction, circle of trust, assertion identifier, and attribute release. Each term appears in later notes. A clear vocabulary prevents confusion when protocols differ.

## Further comparison

Federation differs from a simple multi-application SSO in two ways. The trust crosses an administrative boundary, and the parties cannot assume shared tooling. Every agreement must be explicit.

It differs from a cloud IdP in ownership. A cloud IdP is usually run for one organisation or by one vendor. A federation joins equals. Neither side owns the other.

## Final checklist

Before go-live, confirm that the issuer is pinned, the audience is correct, the certificate is current, attributes are minimal, logout is tested, logs are shared, and an owner is named. A missing item is a risk to track, not a detail to ignore.

## Relationships to other notes

Federation builds on the trust ideas in [[02-Identity-Federation]] and the session model in [[04-Authentication-and-Application-Session]]. It uses the protocols described in [[12-SAML-for-SSO]] and [[13-OIDC-for-SSO]]. It may be implemented through a broker as described in [[11-Identity-Broker]]. Its security risks appear in [[26-Federation-Trust-Abuse]] and [[30-Excessive-Trust]].

## Advanced scenarios

A federation may involve a chain. Organisation A federates with a broker, the broker federates with organisation B, and B hosts the application. Each hop validates proof before issuing new proof. A failure at any hop breaks the chain.

Chained federation makes attribution harder. An audit record at the application may name the broker rather than the original IdP. The broker must preserve an identifier that links to the upstream authentication. Without that link an investigation stops at the broker.

Another scenario is a research collaboration where many institutions join one national federation. A central operator publishes a signed catalogue of entity metadata. Each participant consumes the catalogue. The operator's signing key becomes an extra trust anchor that must be protected.

## Closing perspective

Federated SSO answers a question that local SSO cannot. How can two organisations trust each other's users without sharing passwords? The answer is a signed statement and an explicit agreement. The remaining work is to keep that agreement current and narrow.

## Measuring success

A healthy federation produces quiet metrics. Login success rate stays stable. Validation failures are rare and explained. Certificate expiry is far away. The partner list is short and each entry has an owner.

A failing federation shows warning signs. Validation failures rise after a partner change. Attributes no longer match expectations. Nobody can name the owner. These signs should trigger a review before users report problems.

## Practice advice

Build the federation in a lab first. Use synthetic identities and a local IdP. Exchange metadata from files you control. Test the negative cases before the happy path. Keep a written record of every setting.

Then move to a staging environment with one real application and no real users. Repeat the tests. Only then onboard production. This order catches most configuration errors without user impact.

## Final takeaways

Federation is a trust relationship expressed in metadata and validated at every login. It removes password sharing and gives central lifecycle control. It needs an owner, a review cycle, and a test plan. A federation that is not maintained becomes a silent risk.

## Additional comparison

A federation is not the same as a multi-tenant IdP. In a federation each tenant is an independent organisation with its own administration. In a multi-tenant IdP one operator runs the whole service. The controls look similar but the trust assumptions differ. See [[31-Cross-Tenant-Identity-Errors]].

## Closing note on risk

The central risk is trust in another party. No protocol check detects a valid statement issued by a compromised partner. Organisations manage this with narrow links, short lifetimes, strong monitoring, and agreed incident response. These are administrative controls, not protocol features.

## See also

The notes on federated trust abuse and excessive trust describe the failure modes in detail. The multi-application lab at the end of this category builds a local federation with synthetic identities.

## Historical perspective

Early federation efforts used proprietary protocols. SAML 1.0 appeared in 2002 and SAML 2.0 in 2005. OpenID Connect followed in 2014 and brought JSON-based tokens. The standards converged on the same idea: signed proof plus explicit trust. Understanding that history explains why both SAML and OpenID Connect remain in use.

## Final note on terminology

Different vendors use different names for the same roles. Asserting party means IdP. Relying party means service provider or client. Home organisation means the IdP side. Visited organisation means the SP side. Recognising these synonyms prevents confusion when reading vendor documentation.

## Additional depth

The theme of federated SSO governance benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

Federation expresses trust explicitly and validates it at every login. It is the standard answer to cross-organisation SSO and remains safe only when links are current and narrow. It removes password sharing and gives central lifecycle control. Its risks come from trusting another party and from configuration drift.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) - OASIS. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [Metadata for the OASIS SAML V2.0](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Microsoft Learn: Federation concepts](https://learn.microsoft.com/azure/active-directory/hybrid/whatis-fed) - Microsoft. Accessed 2026-11-27.
