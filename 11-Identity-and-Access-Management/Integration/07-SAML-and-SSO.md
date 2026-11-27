---
title: SAML 2.0 and Single Sign-On
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - saml
  - sso
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OASIS SAML Web Browser SSO Profile
  - NIST SP 800-63-4
---

# SAML 2.0 and Single Sign-On

> [!info]+ Key idea
>
> SAML 2.0 is an OASIS standard that carries authentication and authorization assertions between an identity provider and a service provider. Web Browser SSO uses those assertions so a user authenticates once at the identity provider and reaches many services. The service provider must validate every assertion before trusting it.

> [!warning]+ Authorized practice
>
> Use a local identity provider and synthetic service providers in an isolated lab. Never handle real assertions, signing keys, or personal attributes. Never disable signature validation to make a lab work.

## 1. Introduction

Security Assertion Markup Language (SAML) 2.0 is an OASIS standard for exchanging authentication and authorization data between parties. It is one of the oldest and most widely deployed web single sign-on (SSO) protocols, especially in enterprise software-as-a-service applications. [[01-SAML-Fundamentals]] introduces it, and [[12-SAML-for-SSO]] explains its role in SSO.

SAML defines assertions, protocols, bindings, and profiles. An assertion is a signed XML statement about a subject. A binding defines how a message travels over HTTP. A profile combines assertions, protocols, and bindings into a specific workflow. The Web Browser SSO Profile is the profile that most people mean when they say "SAML login". [[03-Assertion-Basics]] and [[25-Web-Browser-SSO-Profile]] cover these pieces.

The central SSO idea is simple. A user tries to reach a service provider (SP). The SP redirects the browser to an identity provider (IdP). The IdP authenticates the user and returns a signed assertion through the browser. The SP validates the assertion and creates a local session. The user did not enter credentials at the SP. The IdP session may then be reused for other SPs, which produces single sign-on.

This note connects [[01-SSO-Fundamentals]] with [[01-SAML-Fundamentals]]. It explains how assertions create SSO, how bindings move them, what must be validated, and where SAML sits relative to other protocols.

## 2. Definitions and Boundaries

An identity provider is the authority that authenticates users and issues assertions. A service provider is an application that consumes assertions. [[02-Identity-and-Service-Provider]] defines the roles. The terms map to the OpenID Provider and Relying Party roles in OpenID Connect, but the artifact formats differ.

An assertion contains statements about a subject. The authentication statement says when and how the subject was authenticated. The attribute statement carries attributes such as email or group membership. The authorization decision statement says whether a decision was made. [[12-XML-Assertion-Structure]] and [[18-Attribute-Statements]] describe the structure.

A binding defines transport. HTTP Redirect binding sends messages through URL query parameters, with signatures covering the encoded message. HTTP POST binding sends messages in a form body. HTTP Artifact binding uses a reference that the SP resolves directly from the IdP. [[21-HTTP-Redirect-Binding]], [[22-HTTP-POST-Binding]], and [[23-HTTP-Artifact-Binding]] explain them.

Metadata is XML that describes an entity's endpoints, identifiers, certificates, and supported capabilities. [[05-Metadata]] explains it. The NameID is the identifier of the subject in an assertion. [[14-NameID]] covers its formats.

> [!note]+ Protocol, profile, and product
>
> SAML 2.0 is a protocol standard. Web Browser SSO is a profile of that standard. A vendor's identity provider is a product that implements the standard. These are different things, and confusing them leads to bad design decisions. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 SAML Compared With Other SSO Protocols

| Aspect | SAML 2.0 | OIDC | Kerberos |
|---|---|---|---|
| Assertion format | Signed XML | Signed JWT | Encrypted tickets |
| Client support | Browser-centric | Web, mobile, native | Domain-joined systems |
| Enterprise SaaS support | Very strong | Growing | Limited |
| Metadata | XML metadata | Discovery document | Not applicable |
| Logout | Single logout profile | Front and back channel | Ticket expiry |
| Typical deployment | Enterprise federation | Modern web apps | Internal Windows domain |

SAML remains dominant where enterprise applications expect XML metadata and attribute statements. OIDC is common in consumer and mobile-facing systems. Kerberos remains strong inside a Windows domain. [[17-SSO-Protocol-Comparison]] compares them fully. An identity broker can translate between them. [[11-Identity-Broker]] explains the pattern.

### 2.2 What SAML Provides and What It Does Not

SAML provides a standard assertion format, standard bindings, metadata exchange, and a single logout profile. It does not define how the IdP authenticates the user, how the SP creates a local session, or how authorization decisions are made inside the application. Those belong to IAM, authentication, and authorization respectively. [[22-Protocols-Architectures-Products-and-Disciplines]] places these responsibilities in their categories.

SAML also does not guarantee freshness by itself. Conditions in the assertion define time limits, and the InResponseTo value binds a response to a request. A service provider that ignores these fields accepts stale assertions. [[16-NotBefore-and-NotOnOrAfter]] and [[31-InResponseTo-Validation]] cover the checks.

## 3. Background and Evolution

SAML 1.x was published in the early 2000s. SAML 2.0, standardized by OASIS, merged earlier work and added profiles that made browser SSO practical. It became the foundation of enterprise federation. [[09-Forest-Architecture]] and [[11-Trust-Relationships]] are unrelated to the wire format but illustrate the enterprise context in which SAML spread: many applications, many partners, and a need for centralized identity.

The Web Browser SSO Profile became the most used profile. It uses an authentication request from the SP and an authentication response from the IdP, carried by redirects or POST bindings. [[25-Web-Browser-SSO-Profile]] describes the profile. Single logout was added to address the fact that a login creates sessions at many SPs. [[26-Single-Logout-Profile]] covers it.

SAML's XML foundation brought both power and difficulty. XML Signature and XML Encryption are flexible but complex, and flexibility created parsing vulnerabilities such as signature wrapping. [[19-XML-Signature]], [[20-XML-Encryption]], and [[27-XML-Signature-Wrapping]] explain the mechanisms and the attack. A generation of incidents taught the industry that validation must be explicit and that XML parsers must be hardened against entity expansion. [[35-XXE]] covers that risk.

With the rise of web and mobile applications, OpenID Connect became a lighter alternative. Many organizations now run both. [[34-SAML-SSO-Integration]] and [[33-OIDC-SSO-Integration]] show the integration patterns. SAML is not deprecated; it remains a standard with a large installed base and strong enterprise support.

## 4. Architecture: SAML Web Browser SSO

The following diagram shows the components and the flow of a typical login.

```mermaid
flowchart LR
  U["User"] -->|"requests resource"| SP["Service provider"]
  SP -->|"AuthnRequest via redirect"| IDP["Identity provider"]
  IDP -->|"authenticates user"| SESS["IdP session"]
  IDP -->|"signed assertion via POST"| SP
  SP -->|"validates assertion"| VAL["Validation pipeline"]
  VAL -->|"creates local session"| LS["SP local session"]
  MD["IdP and SP metadata"] -->|"endpoints and certificates"| SP
  LOGOUT["Single logout service"] -->|"LogoutRequest and Response"| SP
```

The diagram shows that the assertion travels through the browser but is validated at the SP. Metadata provides the endpoints and certificates. Single logout communicates session termination. The IdP session is the anchor of SSO; the SP session is local.

### 4.1 The Authentication Request

The SP sends an AuthnRequest to the IdP. The request includes the SP's identifier, the destination, an identifier for the request, and optionally the requested authentication context. [[25-Web-Browser-SSO-Profile]] describes the request. The request identifier matters because the response carries an InResponseTo value that must match. [[31-InResponseTo-Validation]] explains the check.

A service provider that accepts an unsolicited response, sometimes called IdP-initiated SSO, loses the InResponseTo binding. That mode is sometimes necessary but increases replay risk. The SP should then rely on strict time conditions and replay caching. [[29-Assertion-Replay]] covers the defense.

### 4.2 The Assertion and Its Validation

A SAML response contains one or more assertions signed by the IdP. The following XML sketch shows an illustrative synthetic assertion fragment. It contains no real subject data.

```xml
<saml:Assertion xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="synthetic-assertion-01"
                Version="2.0">
  <saml:Issuer>https://idp.lab.example/metadata</saml:Issuer>
  <saml:Subject>
    <saml:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
      synthetic-user@lab.example
    </saml:NameID>
  </saml:Subject>
  <saml:Conditions NotBefore="2026-11-27T08:00:00Z"
                   NotOnOrAfter="2026-11-27T08:05:00Z">
    <saml:AudienceRestriction>
      <saml:Audience>https://sp.lab.example</saml:Audience>
    </saml:AudienceRestriction>
  </saml:Conditions>
</saml:Assertion>
```

Validation is a sequence of mandatory checks. The SP verifies the XML signature with the trusted IdP certificate, confirms the issuer, checks the audience restriction against its own identifier, checks the destination, checks the time conditions with a small clock skew allowance, and checks InResponseTo against the stored request. [[37-SAML-Assertion-Validation-Steps]] lists the ordered steps. A failure at any step rejects the assertion.

```mermaid
sequenceDiagram
  participant U as User
  participant SP as Service provider
  participant IDP as Identity provider
  U->>SP: "Request protected resource"
  SP->>IDP: "AuthnRequest with request ID"
  IDP->>U: "Login prompt"
  U->>IDP: "Credentials and factor"
  IDP-->>SP: "Signed assertion via browser POST"
  SP->>SP: "Validate signature, issuer, audience, destination, time, InResponseTo"
  SP-->>U: "Local session"
  Note over SP,IDP: "Browser carries data but is not trusted"
```

The sequence places validation at the SP before session creation. An SP that creates a session first and validates later has a window of exposure.

## 5. Security Analysis

### 5.1 Assets

The assets are the IdP signing certificate and private key, the assertion, the metadata documents, the request identifiers, and the SP session. A stolen signing key allows an attacker to forge assertions for every SP. A stolen assertion may be replayed if time conditions and InResponseTo are not checked. Poisoned metadata can redirect requests to an attacker-controlled IdP.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Signature wrapping | Assertion validation | Reference validation against expected structure |
| Assertion replay | SP session | Time conditions and InResponseTo and replay cache |
| Clock skew | Time conditions | Small configured tolerance |
| Metadata poisoning | Endpoint trust | Signed metadata and pinning |
| XML entity expansion | XML parser | Disable external entities |
| Unsolicited response | InResponseTo check | Reject or apply strict replay rules |
| IdP compromise | All service providers | Protect signing key and admin access |

[[27-XML-Signature-Wrapping]], [[29-Assertion-Replay]], [[32-Clock-Skew]], and [[34-XML-Parser-Security]] explain these attacks. [[25-IdP-Compromise]] covers the compromise case.

### 5.3 STRIDE View

Spoofing is met with XML signatures and issuer validation. Tampering is met with signature validation and structural checks. Repudiation requires logs that bind a request identifier to an assertion and an SP session. Information disclosure targets attribute statements, which may carry personal data; minimize released attributes. Denial of service targets the IdP and the SP's XML parser. Elevation of privilege appears when an SP accepts an assertion with the wrong audience or an unexpected authentication context.

### 5.4 Residual Risk and Trust Boundaries

SAML validation does not prove that the correct human authenticated. It proves that the IdP asserted an authentication event. A compromised IdP can issue valid assertions for an attacker. [[26-Federation-Trust-Abuse]] discusses trust misuse. A stolen SP session also bypasses SAML after login. Short session lifetimes and step-up are the defenses.

```mermaid
flowchart LR
  IDP["Trusted IdP signs assertion"] -->|"assertion via browser"| SP["SP validation boundary"]
  BROWSER["Browser is untrusted"] -->|"carries response"| SP
  MD["Metadata is trusted when signed"] -->|"certificates and endpoints"| SP
  SP -->|"fresh local session"| LS["SP session store"]
```

Only the SP creates the local session. The browser carries data but is never an authority. Metadata must be verified before its certificates are trusted.

## 6. Practical Implementation

### 6.1 Purpose

The example validates the time and audience conditions of a synthetic assertion using only standard-library parsing. It illustrates the checks without implementing XML Signature validation, which must use a maintained library.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with `pip install lxml`. The expected audience and identifier come from environment variables. The XML is synthetic.

### 6.3 Code

```python
import os
from datetime import datetime, timezone
from lxml import etree

EXPECTED_AUDIENCE = os.environ["LAB_EXPECTED_AUDIENCE"]

def check_conditions(assertion_xml: str, skew_seconds: int = 60) -> bool:
    parser = etree.XMLParser(resolve_entities=False, no_network=True)
    root = etree.fromstring(assertion_xml.encode("utf-8"), parser=parser)
    ns = {"saml": "urn:oasis:names:tc:SAML:2.0:assertion"}
    conditions = root.find("saml:Conditions", ns)
    if conditions is None:
        return False
    now = datetime.now(timezone.utc)
    not_before = datetime.fromisoformat(
        conditions.get("NotBefore").replace("Z", "+00:00")
    )
    not_on_or_after = datetime.fromisoformat(
        conditions.get("NotOnOrAfter").replace("Z", "+00:00")
    )
    if now.timestamp() < not_before.timestamp() - skew_seconds:
        return False
    if now.timestamp() >= not_on_or_after.timestamp() + skew_seconds:
        return False
    audience = root.find(
        ".//saml:AudienceRestriction/saml:Audience", ns
    )
    return audience is not None and audience.text == EXPECTED_AUDIENCE

if __name__ == "__main__":
    sample = os.environ["LAB_SYNTHETIC_ASSERTION_XML"]
    print({"conditions_valid": check_conditions(sample)})
```

### 6.4 Explanation

The parser disables entity resolution and network access to reduce XML parser risk. The function checks the time window with a small tolerance for clock skew and then compares the audience exactly. It does not verify a signature; that must be done with a maintained XML Signature library before these checks. [[28-Signature-Validation-Errors]] explains common validation failures. The order matters: structural checks and signature validation come before session creation.

### 6.5 Execution and Expected Output

Set the environment variables to a synthetic assertion and run. A valid assertion produces `{"conditions_valid": true}`. An expired assertion or wrong audience produces `false`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The function returns a boolean rather than detailed errors, which avoids leaking validation state to an attacker. Limitations are that signature verification, issuer checking, destination checking, and InResponseTo checking are not shown. A small test should assert that an expired assertion is rejected, a wrong audience is rejected, and a valid assertion passes.

### 6.7 Full Validation Order

A production SP follows this order: parse safely, verify signature against trusted metadata, check issuer, check destination, check time conditions, check audience, check InResponseTo, check replay cache, then create a session. [[37-SAML-Assertion-Validation-Steps]] gives the full list. Skipping a step is a common source of vulnerabilities.

## 7. Advanced Topics

### 7.1 Single Logout

The Single Logout Profile coordinates session termination across the IdP and all SPs. Logout messages may be sent through the browser or directly. Like OIDC logout, it is imperfect because browser state is distributed. [[26-Single-Logout-Profile]] explains the profile, and [[29-Logout-Failures]] covers the failure modes. A practical mitigation is short SP session lifetimes.

### 7.2 Federation and Trust Lifecycle

SAML federation relies on metadata and trust relationships between organizations. Trust is not permanent; it must be reviewed, renewed, and revoked. [[11-Trust-Relationships]] explains the lifecycle. An expired certificate or a stale endpoint in metadata can break SSO, while an over-broad trust relationship can let a partner assert identities it should not. [[10-Metadata-Exchange]] covers exchange mechanics.

### 7.3 Authentication Context

The authentication context in an AuthnRequest asks the IdP to authenticate at a specified level. The assertion should then describe how authentication was performed. [[17-Authentication-Context]] explains the values. An SP with a policy requiring multi-factor authentication must check the returned context. Ignoring it allows a weak login to access a sensitive service.

### 7.4 Failure Modes and Audit

SAML failures include certificate expiry, clock skew, signature wrapping, and replay. Audit records should include the request identifier, assertion identifier, issuer, audience, validation result, and a hash of the SP session handle. [[36-SSO-Audit-Logging]] covers correlation. Never log the raw assertion, because it may carry personal attributes.

### 7.5 Scale Considerations

At large scale, metadata refresh and certificate rotation become operational tasks. An SP should refresh metadata on a schedule but verify its signature or pin it. [[39-Metadata-Generation]] covers generation. High login volumes require capacity at the IdP and efficient XML parsing at the SP. Parsing is a known denial-of-service surface, so limits on document size are important.

### 7.6 Attribute Release and Minimization

Attribute statements can carry personal data. The IdP should release only what each SP needs, and the SP should treat received attributes as untrusted until validated. [[18-Attribute-Statements]] explains the statements. Excessive attribute release is a privacy and security issue because a compromised SP exposes more data. [[30-Excessive-Trust]] discusses the broader problem.

### 7.7 SAML in a Mixed Estate

Many organizations run SAML alongside OIDC and Kerberos. A broker can translate between protocols. [[34-SAML-SSO-Integration]] describes the integration. The governance rule is that authentication strength must be preserved across translation; a strong SAML login must not become a weak OIDC session. [[22-Protocols-Architectures-Products-and-Disciplines]] explains how to reason about such layers.

## 8. How SAML and SSO Depend on Each Other

SAML provides the assertion format and the browser profile that make web SSO possible for enterprise applications. SSO provides the shared IdP session that makes the assertion reuse meaningful. Without the IdP session, every SP would ask the user to authenticate again. Without a standard assertion, every SP would need a proprietary integration.

The dependency is not exclusive. SSO can be built with OIDC or Kerberos. SAML can be used for other purposes, such as attribute exchange. But in enterprise web SSO, the two are tightly coupled. IAM governs the trust relationships and assurance policy above both. [[07-SAML-and-SSO]] places the pair in the integration map.

> [!important]+ Design rule
>
> Validate every assertion in full at the service provider. Never treat the browser as a trusted carrier. Preserve authentication context across protocol translation.

## 9. Common Mistakes and Misconceptions

- Trusting an assertion because it "looks signed" without verifying the signature.
- Ignoring audience, destination, or time conditions.
- Accepting unsolicited responses without replay protection.
- Using an unsafe XML parser configuration.
- Assuming single logout always ends every session.
- Releasing more attributes than the service provider needs.

## 10. Summary

SAML 2.0 carries signed assertions from an IdP to an SP. Web Browser SSO uses those assertions to let a user authenticate once and reach many services. The IdP session is the SSO anchor; the SP session is local. Full validation at the SP is mandatory, including signature, issuer, audience, destination, time conditions, and InResponseTo.

## 11. Worked Scenario and Operational Review

### 11.1 A Synthetic Enterprise Morning

A synthetic employee opens a portal that uses SAML SSO. The portal sends an AuthnRequest with a unique identifier. The IdP authenticates the employee with a certificate and issues a signed assertion with a five-minute window and an audience restriction for the portal. The portal validates every field and creates a local session. Later the employee opens a second application that trusts the same IdP. A new AuthnRequest and a new assertion are created; the IdP session is reused, so no credential prompt appears. An attacker who captures the first assertion cannot replay it after five minutes, and cannot use it at the second application because the audience differs.

### 11.2 What the Logs Must Contain

An investigator needs the AuthnRequest identifier, the assertion identifier, the issuer, the audience, the validation result, and a hash of the SP session handle. These records allow reconstruction of which sessions came from which login. [[29-Identity-Audit-Trails]] explains the general model. Raw assertions should not be logged because they may contain personal attributes.

### 11.3 Review Questions

1. Which SAML component carries the authentication result?
2. Why is InResponseTo important, and what is the risk of IdP-initiated SSO?
3. List the six required validation checks at the service provider.
4. What does metadata provide to the relying parties?
5. Why is single logout difficult?
6. How does authentication context connect IAM policy to SAML?

### 11.4 Risk and Zero Trust

SAML SSO concentrates trust in the IdP signing key. Protecting that key is a tier-one task. [[44-Domain-Administrator-Security]] gives an analogy from domain administration. A SAML session is still a static grant, so Zero Trust requires re-evaluation for sensitive actions. [[35-Zero-Trust-Identity-Principles]] explains the principle, and [[36-Continuous-and-Context-Aware-Access]] shows the implementation pattern.

### 11.5 Migration Notes

When adding OIDC alongside SAML, keep both paths under one assurance policy. A user who logs in through SAML at a strong level and then uses an OIDC application must not be downgraded silently. [[17-SSO-Protocol-Comparison]] compares the protocols, and [[11-Identity-Broker]] describes the translation pattern. Test the assurance claim on both paths after every provider change.

## 12. Detailed Component Responsibilities

### 12.1 Identity Provider

The IdP authenticates the user, maintains the session, issues assertions with correct conditions and audience, publishes metadata and certificates, and participates in single logout. It owns the private signing key, which must be protected with hardware or strict access controls. A compromise of that key affects every service provider. [[51-Domain-Controller-Security]] discusses protecting a comparable high-value asset.

### 12.2 Service Provider

The SP builds requests, stores request identifiers, validates assertions in full, creates fresh local sessions, and handles logout messages. It must harden its XML parser and limit document size. It should release no credentials of its own and should treat assertion attributes as data to validate. [[40-SP-Configuration]] covers configuration.

### 12.3 User and Browser

The browser is an untrusted courier. It carries the assertion but cannot protect it. The user is the subject of the assertion, not a trusted source of configuration. A user who can modify browser state cannot change a signed assertion, but can attempt replay, which is why time conditions matter.

### 12.4 Governance

IAM owns the trust relationships, the attribute release policy, the assurance requirements, and the review schedule. [[24-Identity-Governance-and-Administration]] explains the governance discipline. SAML is a protocol; the decisions about whom to trust and at what level are governance decisions, not protocol details.

## 13. Extended Theory and Deployment

### 13.1 Assertion Lifecycle in Detail

An assertion begins as a request from a service provider. The SP records the request identifier and its creation time in a short-lived store. The IdP authenticates the user, chooses the assertions to include, sets conditions with a narrow time window, signs the response, and returns it through the browser. The SP receives the response, verifies the signature against the certificate from trusted metadata, checks every condition, consumes the request identifier so it cannot be reused, and only then creates a session. The assertion itself is not stored as a credential; a hash of its identifier is enough for audit.

Each stage has a failure mode. A lost request identifier prevents InResponseTo validation. A broad time window extends the replay period. A stale metadata certificate causes valid assertions to fail. A parser that resolves external entities can be tricked into reading local files. Each failure has a different owner, which is why a SAML incident often requires several teams working together.

### 13.2 Deployment Topologies

Three topologies are common. In direct federation, each SP trusts the IdP directly through exchanged metadata. This is simple but creates a mesh when there are many partners. In a hub topology, all partners connect to a central IdP or broker that translates between them. This is easier to govern but concentrates risk. In a proxy topology, a gateway handles SAML at the edge and passes identity to applications through headers or tokens. The proxy must be trusted absolutely, because it becomes the only authentication boundary. [[11-Identity-Broker]] describes the broker role.

The choice is an architecture decision, not a protocol decision. SAML 2.0 is the same standard in all three. What changes is where trust is concentrated, who owns the signing key, and how logout propagates. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why these layers must be reasoned about separately.

### 13.3 Review Checklist

A quarterly review should confirm that metadata certificates are valid and not near expiry, that the IdP signing key is protected, that SPs validate every required field, that XML parsers are hardened, that time windows are narrow, that attribute release is minimal, and that single logout is tested across all SPs. Each check produces evidence, not just a verbal confirmation. [[25-Access-Review-and-Certification]] describes the review discipline, and [[36-SSO-Audit-Logging]] describes the evidence that should be collected.

### 13.4 Final Relationship to SSO

SAML and SSO are mutually reinforcing but distinct. SAML is a standard that makes federated web login interoperable. SSO is an architecture in which one login seeds many sessions. A system can use SAML without achieving SSO if each application authenticates separately, and it can achieve SSO without SAML by using OIDC or Kerberos. Understanding the difference is the key takeaway of this note. [[07-SAML-and-SSO]] returns to the same relationship from the identity side.

## References

- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [OASIS Web Browser SSO Profile](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) — OASIS. Accessed 2026-11-27.
- [OASIS SAML Metadata](https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [W3C XML Signature](https://www.w3.org/TR/xmldsig-core/) — W3C. Accessed 2026-11-27.
- [OWASP XML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [OASIS SAML Single Logout Profile](https://docs.oasis-open.org/security/saml/Post2.0/saml-slo-profile/) — OASIS. Accessed 2026-11-27.
