---
title: Identity Broker
module: Identity and Access Management
category: SSO
difficulty: Advanced
tags:
  - sso
  - identity-broker
  - protocol-translation
  - federation
  - architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OpenID Connect Core 1.0
  - NIST SP 800-63-4
---

# Identity Broker

> [!info]+ Key idea
>
> An identity broker sits between many identity providers and many applications. It translates protocols and trust relationships so systems that could not talk directly can still use SSO.

## Why this note exists

Enterprises rarely have one IdP and one protocol. They have a Windows domain, a cloud IdP, a partner federation, and applications that speak SAML, OpenID Connect, or older protocols. Connecting each pair directly creates a web of integrations.

An identity broker replaces that web with a hub. This note explains what a broker does, how it translates, and what new risks it introduces.

## Definition

An identity broker is a service that accepts authentication from one or more identity providers and issues proof to applications in a form they understand. It performs protocol translation and trust brokering.

A broker is both a relying party toward upstream IdPs and an identity provider toward downstream applications. This dual role is the source of its power and its risk.

Three functions define a broker.

1. Provider selection. It decides which upstream IdP should authenticate a user.
2. Protocol translation. It converts assertions and tokens between formats.
3. Trust brokering. It maintains separate trust relationships on each side.

> [!important]+ A broker is a new trust boundary
>
> The broker sees identity data from every connected provider. It also issues proof to every connected application. A compromised broker affects the whole estate. See [[25-IdP-Compromise]].

## Architecture

The diagram below shows a broker with two upstream IdPs and two downstream applications. The broker translates between them.

```mermaid
flowchart TD
  U["User"] -->|"select provider"| BR["Identity broker"]
  BR -->|"OIDC request"| IDP1["Cloud IdP"]
  BR -->|"SAML request"| IDP2["Partner IdP"]
  IDP1 -->|"ID token"| BR
  IDP2 -->|"assertion"| BR
  BR -->|"SAML assertion"| APP1["Legacy application"]
  BR -->|"OIDC token"| APP2["Modern application"]
```

The broker holds sessions on both sides. An upstream session records the authentication at the original IdP. A downstream session records the broker's own relationship with an application.

## Session boundary

The broker creates an additional session layer. The diagram below shows three cookie domains.

```mermaid
flowchart LR
  B["Browser"] -->|"upstream IdP cookie"| UP["Upstream IdP session"]
  B -->|"broker cookie"| BR["Broker session"]
  B -->|"app cookie"| APP["Application session"]
  UP -->|"proof"| BR
  BR -->|"translated proof"| APP
```

Three sessions mean three logout paths. A logout at the application may not end the broker session. A logout at the broker may not end the upstream IdP session. A complete design must address all three. See [[23-Logout-Propagation]].

## Provider selection

A broker must decide where to send a user. Several methods exist.

- A login page lists the available providers and the user chooses.
- A hint in the request names a provider, often derived from an email-style domain.
- A rule maps the application to a required provider.
- Home realm discovery uses a domain or identifier to select silently.

A silent selection based on an email-style domain is convenient but can be fooled. The domain is supplied by the user. A design should validate the selection and allow a manual override.

## Translation mechanics

Translation converts one proof format into another. A typical path follows these steps.

1. The broker receives a request from a downstream application in its protocol.
2. It selects an upstream IdP and creates a request in that provider's protocol.
3. The user authenticates at the upstream IdP.
4. The upstream IdP returns an assertion or token to the broker.
5. The broker validates the proof fully.
6. The broker maps the subject and attributes to its own namespace.
7. The broker issues new proof in the format the application expects.
8. The application validates the broker's proof and creates a session.

Step 5 is critical. The broker must not translate proof it has not validated. A statement with a bad signature or wrong audience must be rejected before any new proof is issued.

Step 6 matters for identity continuity. A subject from one provider may use a different identifier format than the application expects. The broker must map consistently and must avoid collisions between providers.

## Identifier mapping

Two upstream providers may use the same subject value for different people. A broker that uses the raw subject without a provider qualifier can merge two identities. This is a serious error.

A safe design namespaces the subject. The broker stores the provider identifier together with the upstream subject. It issues a broker-local opaque identifier downstream. The mapping table is sensitive identity data.

Pairwise identifiers are useful here. A broker can issue a different downstream identifier per application. This prevents correlation across applications.

## Trust management

A broker has two sets of trust relationships.

Upstream, it is a relying party. It registers with each IdP, stores client credentials, and validates issued proof. It must pin issuers and audiences.

Downstream, it is an identity provider. It issues proof signed with its own keys. Applications trust the broker, not the original IdP. This means the broker's signing key is a high-value asset.

A change in an upstream provider's configuration must be reflected carefully. A rotated key or a changed issuer can break translation. A staged rollout with overlap avoids outages.

## Benefits

A broker reduces the number of direct integrations. Each provider connects once. Each application connects once. Adding a provider or application becomes a smaller project.

A broker also centralises policy. It can enforce attribute mapping, issuer restrictions, and consent rules in one place. It can normalise authentication context from different providers.

For migration, a broker is valuable. An organisation can move applications from one IdP to another without changing each application. The broker hides the transition.

## Risks

A broker concentrates trust. It sees all upstream identities and issues all downstream proof. This makes it a target.

Translation can lose meaning. An authentication context from one provider may not map cleanly to another. A strong method may be reported as a weak one, or worse, a weak method may be reported as strong.

A broker adds a session layer and another redirect hop. Each hop is a chance for configuration error, token leakage, or logout failure.

Debugging is harder. An incident may involve four parties. Logs must include a correlation identifier that spans all of them.

## Security analysis

Spoofing: an attacker forges upstream proof. Full validation before translation prevents this.

Tampering: an attacker changes attributes in a token. Signatures on both sides detect it.

Repudiation: an incident cannot be traced. Correlate identifiers across all four parties.

Information disclosure: excessive attributes pass through the broker. Apply release policies on both sides.

Denial of service: the broker is unavailable. All federated logins stop. Use redundant instances.

Elevation of privilege: a subject collision merges two identities. Namespace subjects by provider.

Residual risk is the broker's central position. Protect its signing keys and administration plane as for any IdP.

## Practical example: namespacing a subject

The following Python function builds a broker-local identifier from a provider identifier and an upstream subject. It uses a hash from the standard library. In production a maintained library and a secret salt would be used.

```python
import hashlib
import os

def broker_subject(provider: str, upstream_subject: str) -> str:
    salt = os.environ["LAB_BROKER_SALT"].encode("utf-8")
    material = provider.encode("utf-8") + b"|" + upstream_subject.encode("utf-8")
    return "broker-" + hashlib.sha256(salt + material).hexdigest()[:24]

print(broker_subject("cloud-idp", "synthetic-user-07"))
```

Purpose: the function prevents collisions between providers by including the provider name. Prerequisites: Python 3 and a lab salt value in the environment. Dependencies: none for the standard library hash.

Expected output is a stable string beginning with `broker-`. The same inputs always produce the same value. A different provider with the same upstream subject produces a different value. Security considerations: this is an illustrative hash, not a production identity mapping system. A real design uses a keyed function and a protected store. Limitations: no mapping database or recovery process is shown.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Translating proof before validating it.
- Using a raw upstream subject without a provider namespace.
- Treating the broker as a simple proxy with no session of its own.
- Forgetting to configure logout on all three layers.
- Allowing any upstream provider to assert any downstream application.
- Storing upstream client secrets in a configuration file.

## Operational considerations

A broker needs strong monitoring. Metrics should include translation success rate, failures by provider, and latency at each hop. A failure in one upstream provider should be visible quickly.

Key rotation must be coordinated on both sides. The broker rotates its downstream signing key while applications fetch new keys. Upstream providers rotate their keys while the broker refreshes.

A change to attribute mapping can silently alter authorization. Test with synthetic users after every change.

## Deployment patterns

A broker can be deployed in several ways.

- As a cloud service that connects a company's on-premise IdP to many SaaS applications.
- As an on-premise gateway that lets cloud applications trust a local directory.
- As a federation hub that joins several partner IdPs to a shared portal.
- As a migration layer that hides a change of IdP from applications.

Each pattern changes where sessions live and who owns the signing key. A cloud broker holds sessions in the vendor's environment. An on-premise gateway keeps them inside the organisation.

## Home realm discovery

When several upstream IdPs exist, the broker must choose one. Home realm discovery is the process of making that choice. Several methods exist.

- A user enters an email-style address. The broker extracts the domain and maps it to an IdP.
- The application sends a provider hint in the request.
- A login page lists providers and the user chooses.
- A rule based on application or network selects the provider.

Domain-based selection is convenient but not authoritative. A user can type any address. The broker should treat the result as a hint and allow correction. It should never use an unverified hint to skip validation of the resulting proof.

## Attribute normalization

Different providers use different claim names. One may call a role `group`, another `role`, and another `memberOf`. A broker normalises these into a consistent set for downstream applications.

Normalization is a security decision. A mapping that turns a low-privilege value into a high-privilege value is a privilege escalation. Mappings must be explicit and reviewed.

Unknown values should be dropped. A claim that the broker does not recognise should not pass through by default. This fail-closed rule prevents a new upstream claim from silently changing authorization.

## Real-world scenario: a merger

Two companies merge. Each has its own IdP and its own applications. The new organisation adopts one cloud IdP as the target. A broker is placed between the two legacy IdPs and the applications.

Applications are migrated one by one. Each migration changes the broker configuration, not the application. Users continue to authenticate at their original IdP until their accounts are moved. When all accounts are moved, the legacy IdPs are retired and the broker is removed or repurposed.

The broker reduced the migration risk. It also carried sensitive identity data during the transition. A short transition with a clear retirement plan is safer than a permanent broker.

## Detailed STRIDE review

Spoofing: an attacker impersonates an upstream IdP. Pin issuers and validate proof before translation.

Tampering: an attacker changes an attribute in translated proof. Sign downstream proof and validate upstream proof.

Repudiation: an incident spans four parties. Use one correlation identifier across all messages.

Information disclosure: attributes pass through the broker. Minimise and review mappings.

Denial of service: the broker is unavailable. Use redundant instances and bounded timeouts.

Elevation of privilege: a subject collision merges two identities. Namespace subjects by provider.

Residual risk includes the broker's central position and the complexity of its configuration.

## Operational monitoring

A broker should report translation success rate, failures by upstream provider, failures by downstream application, and latency at each hop. A failure limited to one provider points to that side. A failure across all providers points to the broker.

Logs must include provider identifier, downstream application, subject mapping result, and correlation identifier. They must not include tokens or secrets.

A configuration change can silently alter behavior. Test with synthetic users after every change. Keep a rollback path.

## Common mistakes revisited

- Treating a broker as a transparent proxy.
- Translating proof without validation.
- Using raw upstream subject identifiers.
- Allowing cross-provider attribute leakage.
- Keeping a broker in place long after a migration ends.
- Skipping logout tests across all session layers.

## Broker as an IdP

To downstream applications, the broker is the IdP. This means the application trusts the broker's signing key, not the original IdP's key. The application validates issuer, audience, and time against the broker.

This has a useful property. Applications do not need to know about every upstream provider. Adding a provider changes the broker configuration only.

It also has a cost. The broker's signing key becomes a single point of trust. If that key is compromised, an attacker can issue proof for any downstream application. Protect the key as for any IdP. See [[06-Centralized-IdP]].

## Broker as a relying party

To upstream IdPs, the broker is a client or relying party. It registers with each provider. It stores client credentials or certificates. It validates proof using the provider's published keys.

A broker that serves many providers has many registrations. Each has its own redirect address, scopes, and credentials. A misconfigured registration can cause a silent failure or a security gap. Keep an inventory of every registration.

## Consent and privacy

A broker may sit between a user and a provider that requires consent. The consent screen must name the broker clearly. A user who sees a vague client name may approve more access than intended.

Attribute release through a broker needs care. The broker may receive more attributes than a downstream application needs. It should discard excess values before issuing translated proof.

## Key takeaways

Four rules guide broker design. Validate before translate. Namespace identities by provider. Treat the broker as a full IdP with its own sessions and keys. Test logout across every session layer.

## Comparison with related components

A broker is not the same as an IdP. An IdP authenticates users. A broker may never see a credential; it relies on upstream IdPs. An IdP has one issuer identity. A broker may represent several upstream issuers to different applications.

A broker is not the same as a reverse proxy. A proxy forwards requests. A broker issues new proof after validation. It makes an identity decision.

A broker is not the same as a directory. A directory stores accounts. A broker moves authentication results between systems.

| Component | Authenticates users | Issues proof | Translates protocols |
|---|---|---|---|
| IdP | Yes | Yes | No |
| Broker | Usually no | Yes | Yes |
| Reverse proxy | No | No | No |
| Directory | No | No | No |

## Limitations

A broker cannot fix a weak upstream IdP. If an upstream provider uses poor authentication, the broker inherits that weakness. It can only report the authentication context it received.

A broker cannot make logout perfect. Some applications ignore logout signals. A design should keep session lifetimes short enough that a missed signal has limited impact.

A broker adds latency. Each login involves extra redirects and an extra token issue. A user may notice the delay. Caching and efficient validation reduce it.

## Security of the translation step

The translation step is the heart of a broker. It receives proof from one system and produces proof for another. Three rules keep it safe.

First, validate everything before translation. Signature, issuer, audience, time, and request binding must all pass. A statement that fails any check must never become downstream proof.

Second, copy only verified attributes. An attribute that was not signed by the upstream provider must not be invented by the client. If the broker adds a value, it must have a trusted source.

Third, sign downstream proof with a key that applications pin. Applications must not trust a token because it arrived from a familiar hostname. They must validate it.

A bug in any of these rules turns the broker into a proof factory for an attacker.

## Testing a broker

A lab should verify the following.

1. A valid upstream proof produces valid downstream proof.
2. A statement from an unregistered upstream IdP is rejected.
3. A statement with a wrong audience is rejected.
4. An expired statement is rejected.
5. A subject from provider A cannot reach an application registered only with provider B.
6. Attribute mapping removes unknown claims.
7. Logout at the broker reaches every downstream application.

Each test needs a log record. Negative tests are more important than positive ones because they prove the trust boundaries work.

## Advanced: multi-hop chains

A broker chain exists when one broker relies on another. Each hop validates proof before issuing new proof. The chain lets an organisation join several federations without direct agreements with every member.

Each hop adds a trust anchor and a session layer. An audit record at the final application may name only the last broker. To investigate an incident, an operator must follow the correlation identifier through every hop. Without it, attribution stops.

Chains also amplify outages. If the first IdP is unavailable, every later hop fails. A design should keep chains short where possible.

## Key management across the broker

A broker holds two kinds of keys. Upstream, it uses client credentials or certificates to authenticate to providers. Downstream, it holds a signing key that applications trust.

The downstream signing key is the most sensitive. It should live in a hardware security module or a managed key service. Rotation needs an overlap window so applications can fetch the new key without a login outage.

Upstream credentials need rotation too. A client secret should be stored in a secret manager, not in a configuration file. A compromised upstream credential may let an attacker request proof as the broker.

## Final consideration

A broker is worthwhile when the number of integrations is large or a migration is in progress. It is not worthwhile for a single IdP and a handful of applications. Every extra component must justify its risk.

## Closing note

The broker is a powerful pattern because it turns many-to-many integrations into hub-and-spoke. It is also a large trust surface. Treat it as an IdP with all the protection that implies.

## Practice lab advice

Build a broker lab with two local IdPs and two local applications. One IdP speaks OpenID Connect. The other speaks SAML. Configure the broker to accept both and issue OpenID Connect to one application and SAML to the other.

Use synthetic users only. Test the negative cases before the happy path. Record observations about cookies and logs at every hop. This exercise makes the three-session model concrete.

## Extended discussion

This section covers deployment, discovery, normalization, and key management.

### Deployment patterns

A broker may be a cloud service, an on-premise gateway, a federation hub, or a migration layer. Each changes where sessions live and who owns the signing key.

### Home realm discovery

A broker must choose an upstream provider. A user may enter an email address. An application may send a hint. A login page may list providers. Domain-based selection is a hint, not authority. The broker must allow correction.

### Attribute normalization

Providers use different claim names. A broker normalises them. A mapping that turns a low-privilege value into a high-privilege value is escalation. Mappings must be explicit and reviewed. Unknown values should be dropped.

### Key management

Upstream, the broker uses client credentials. Downstream, it holds a signing key. The downstream key is the most sensitive. Rotate it with overlap. Store upstream secrets in a manager.

### Limitations

A broker cannot fix a weak upstream IdP. It cannot make logout perfect. It adds latency. It is worthwhile only when integration count or migration justifies the risk.

## Additional depth

The theme of identity broker translation benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

An identity broker is a dual-role service that accepts authentication upstream and issues translated proof downstream. It connects many providers to many applications through protocol translation. It reduces integration complexity and supports migration. It also adds a session layer and a high-value trust point.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [Microsoft Learn: Identity synchronization and federation](https://learn.microsoft.com/azure/active-directory/hybrid/whatis-hybrid-identity) - Microsoft. Accessed 2026-11-27.
- [W3C Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/) - W3C. 25 August 2026. Accessed 2026-11-27.
