---
title: SAML for SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - saml
  - assertion
  - xml-signature
  - web-browser-sso
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OASIS SAML 2.0
  - OASIS SAML Bindings
  - NIST SP 800-63-4
---

# SAML for SSO

> [!info]+ Key idea
>
> SAML 2.0 provides web single sign-on through a signed XML assertion. The IdP authenticates the user, and the browser carries the assertion to the application, which validates it before creating a session.

## Why this note exists

SAML remains the dominant SSO protocol in enterprise web applications. A reader who can explain a SAML flow can understand most federation deployments. This note explains the protocol in depth without assuming prior XML experience.

## Definition

Security Assertion Markup Language, shortened to SAML, is an OASIS standard for exchanging authentication and authorization statements. Version 2.0 is the current standard for web SSO.

SAML defines assertions, protocols, bindings, and profiles.

- An assertion is a signed statement about a subject.
- A protocol defines the request and response messages.
- A binding defines how a message travels over HTTP.
- A profile combines these into a use case such as Web Browser SSO.

> [!important+] Validation is mandatory
>
> An application must validate the signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. A decoded assertion is not a validated assertion. See [[25-IdP-Compromise]].

## Roles

SAML uses two main roles.

- The identity provider, or asserting party, authenticates the user and issues assertions.
- The service provider, or relying party, consumes assertions and grants access.

The user agent, usually a browser, carries messages between them. The browser is not trusted. Signatures protect assertions from change.

## Assertion structure

A SAML assertion contains statements about a subject. A typical assertion includes the following.

- An issuer element naming the IdP.
- A subject element with a name identifier and subject confirmation.
- Conditions that define the time window and audience.
- An authentication statement describing when and how authentication happened.
- Attribute statements carrying user data.
- A signature over the assertion.

The audience restriction is critical. It names the application for which the assertion is intended. An application that ignores it may accept an assertion meant for another service.

Time conditions include NotBefore and NotOnOrAfter. They bound the assertion's validity. Clock skew between IdP and application can cause false failures.

The InResponseTo value links the assertion to a request the application made. It prevents replay of an assertion from a different login.

## Web Browser SSO flow

The flow follows a standard sequence.

1. The user requests a protected resource at the SP.
2. The SP creates an authentication request and redirects the browser to the IdP using the HTTP Redirect binding.
3. The IdP checks for a session. If none exists, it authenticates the user.
4. The IdP creates an assertion and places it in a SAML response.
5. The IdP sends the response to the SP's assertion consumer service using the HTTP POST binding.
6. The SP validates the response and assertion.
7. The SP creates a local session and redirects the user to the requested resource.

The diagram below shows this flow.

```mermaid
sequenceDiagram
  participant U as "User browser"
  participant SP as "Service provider"
  participant IDP as "Identity provider"
  U->>SP: "Request protected page"
  SP->>U: "Redirect with SAML request"
  U->>IDP: "Authentication request"
  IDP->>U: "Login page"
  U->>IDP: "Credentials and MFA"
  IDP->>U: "Form with signed SAML response"
  U->>SP: "POST to assertion consumer service"
  SP->>SP: "Validate signature and conditions"
  SP->>U: "Session cookie and page"
```

## Bindings

SAML defines several bindings. Two matter for browser SSO.

The HTTP Redirect binding puts the request in the URL. The message is signed and encoded. A URL has length limits.

The HTTP POST binding puts the response in a hidden form field. The browser submits the form automatically. This supports larger messages.

Artifact binding uses a small reference and a back-channel lookup. It is less common.

A designer chooses bindings based on message size and browser behaviour. The common combination is Redirect for the request and POST for the response.

## Metadata

SAML metadata is an XML document that describes a participant. It includes entity identifiers, endpoints, name identifier formats, and signing certificates.

Each side imports the other's metadata. The imported certificate becomes the trust anchor. A change to metadata must be reviewed before import.

A stale certificate entry is a risk. A rotation at the IdP leaves the SP trusting the old key. A planned overlap where both certificates are accepted solves this.

## Security analysis

SAML has a long history and a well-documented attack surface.

Signature wrapping. An attacker adds a second assertion or moves elements so the signed part differs from the consumed part. Use a library that validates the exact element and rejects unexpected structure.

XML signature exclusion. An attacker manipulates the XML canonicalisation. Use a maintained library and follow current guidance.

Replay. An attacker resubmits a captured assertion. Use InResponseTo checks, a replay cache keyed on assertion identifier, and short time windows.

Audience confusion. An assertion for another SP is accepted. Validate the audience restriction strictly.

Clock skew. A valid assertion is rejected because clocks differ. Use bounded leeway and synchronised clocks.

Information disclosure. Assertions in logs reveal attributes. Filter logs.

Residual risk includes a compromised IdP. A signed assertion from a compromised IdP is indistinguishable from a legitimate one.

## Practical example: checking conditions

The following function illustrates the condition checks an SP performs. It does not validate signatures.

```python
from datetime import datetime, timezone

EXPECTED_AUDIENCE = "https://app.lab.example"
EXPECTED_ISSUER = "https://idp.lab.example"

def parse(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def conditions_ok(assertion: dict) -> bool:
    if assertion.get("issuer") != EXPECTED_ISSUER:
        return False
    if EXPECTED_AUDIENCE not in assertion.get("audiences", []):
        return False
    now = datetime.now(timezone.utc)
    if not parse(assertion["not_before"]) <= now < parse(assertion["not_on_or_after"]):
        return False
    return assertion.get("in_response_to") == assertion.get("expected_request_id")

sample = {
    "issuer": EXPECTED_ISSUER,
    "audiences": [EXPECTED_AUDIENCE],
    "not_before": "2026-11-27T09:00:00Z",
    "not_on_or_after": "2026-11-27T09:05:00Z",
    "in_response_to": "req-4417",
    "expected_request_id": "req-4417",
}
print("conditions accepted:", conditions_ok(sample))
```

Expected output depends on the current time. Use a fresh window in the lab. A wrong issuer, a wrong audience, or a mismatched request identifier returns `False`. Security considerations: signature validation remains mandatory. Limitations: no replay cache and no certificate validation.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Accepting an assertion without checking the audience.
- Using a permissive XML parser that allows duplicate elements.
- Keeping a signing certificate after rotation without review.
- Ignoring the InResponseTo value.
- Logging full assertions.
- Allowing a long validity window to avoid clock problems.

## Operational considerations

SAML deployments need a metadata lifecycle. Certificates rotate. Endpoints change. A quarterly review confirms that each entry is still correct.

Error messages should be generic. A detailed error can help an attacker probe the SP. Detailed diagnostics belong in server logs, not in the browser.

Testing should include negative cases. An assertion with a wrong audience must fail. An expired assertion must fail. A replayed assertion must fail. See the SAML category of this domain for deeper protocol detail.

## XML and signatures for beginners

SAML uses XML, the Extensible Markup Language. A new reader does not need to master XML. A few ideas are enough.

An XML document is a tree of elements with names and attributes. A namespace is a prefix that identifies which vocabulary an element belongs to. SAML elements use a SAML namespace. Signature elements use an XML signature namespace.

A digital signature is produced by hashing the content and encrypting the hash with a private key. The verifier decrypts the hash with the public key and compares it with its own hash. A match proves the content was not changed and came from the key holder.

XML signatures are subtle because the same logical document can be written in different ways. Canonicalisation is the process of converting XML into a standard form before hashing. A mismatch between the forms used by signer and verifier causes failures. This is one reason to use a maintained library.

Signature wrapping is an attack that adds extra elements so the verified part is not the consumed part. A safe library validates the exact element and rejects unexpected structure.

## SAML message types

Several message types appear in a deployment.

- AuthnRequest. The SP asks the IdP to authenticate a user.
- Response. The IdP returns a result. It may contain one or more assertions.
- Assertion. The signed statement about the subject.
- LogoutRequest and LogoutResponse. These support single logout.
- Artifact and ArtifactResolve. These support the artifact binding.

Each message has required fields. An SP should reject messages that are missing required fields.

## Single logout

SAML defines a single logout profile. A user can request logout at one participant. That participant sends logout requests to the others. The messages may travel through the browser or directly between parties.

Single logout has known limitations. It depends on every participant tracking session identifiers. A session created before a restart may not be tracked. A user may close a browser before a front-channel logout completes. A design should set short session lifetimes so a missed logout has limited impact. See [[23-Logout-Propagation]].

## Real-world scenario: a portal and a partner

A company runs an employee portal. A partner runs a benefits site. The portal is the IdP. The benefits site is the SP.

An employee opens the benefits site. The site redirects to the portal with a SAML request. The employee signs in at the portal. The portal returns a signed assertion. The benefits site validates it and creates a session.

The assertion carries an opaque subject identifier and a role attribute. It does not carry a password. It does not carry a social security number. The attribute release policy was agreed in advance.

Six months later the portal rotates its signing certificate. The benefits site imports metadata with an overlap window. Both certificates are accepted for one week. No outage occurs.

## Detailed STRIDE review

Spoofing: an attacker forges an assertion. Signature validation and issuer pinning defend.

Tampering: an attacker changes an attribute. The signature covers the assertion.

Repudiation: an incident cannot be reconstructed. Log the assertion identifier and issuer at both sides.

Information disclosure: assertions in logs reveal attributes. Filter logs and minimise attributes.

Denial of service: an attacker floods the assertion consumer service. Rate limit and validate cheaply before cryptographic work where safe.

Elevation of privilege: an assertion for another audience is accepted. Check the audience restriction.

Residual risk includes a compromised IdP. A signed assertion from a compromised IdP is indistinguishable from a valid one.

## Operational considerations

SAML deployments need a metadata lifecycle. Certificates rotate. Endpoints change. Each change needs review.

Error messages should be generic. Detailed diagnostics belong in logs. A verbose error can help an attacker probe the SP.

Testing should include negative cases. An assertion with a bad signature must fail. An assertion with a wrong audience must fail. An expired assertion must fail. A replayed assertion must fail. See the SAML category of this domain for deeper protocol detail.

## Common mistakes revisited

- Trusting a decoded assertion.
- Ignoring the audience restriction.
- Using a permissive XML parser.
- Accepting a long validity window to avoid clock issues.
- Logging full assertions.
- Forgetting to remove a partner certificate after rotation.

## Key takeaways

Four rules cover SAML SSO. Validate the signature and every required condition. Pin the issuer and audience. Use short time windows and replay detection. Use a maintained library for XML and signature work.

## Validation checklist

A service provider should perform the following checks in order.

1. Confirm the response is signed, or the assertion is signed, with the expected certificate.
2. Confirm the issuer matches the configured IdP.
3. Confirm the audience restriction names this SP.
4. Confirm the destination matches the assertion consumer service address.
5. Confirm the current time is within NotBefore and NotOnOrAfter.
6. Confirm InResponseTo matches a request this SP made and is unused.
7. Confirm the subject confirmation method is expected.
8. Confirm required attributes are present and have expected values.

A failure at any step rejects the response. The SP must not partially accept a statement.

## Comparison with OpenID Connect

| Aspect | SAML 2.0 | OpenID Connect |
|---|---|---|
| Statement format | Signed XML assertion | Signed JWT ID token |
| Browser response | HTTP POST form | Redirect with code |
| Key source | Metadata certificate | JSON Web Key Set |
| Attribute delivery | Attribute statements | ID token claims and UserInfo |
| Proof visible to browser | Entire assertion | Short-lived code |
| Typical setting | Enterprise web federation | Modern web and mobile |

Both protocols solve the same problem with different tools. SAML is mature and common in enterprises. OpenID Connect is JSON friendly and suited to APIs. See [[13-OIDC-for-SSO]] and [[17-SSO-Protocol-Comparison]].

## Advanced: encryption

SAML supports encrypting assertions. An IdP can encrypt an assertion with the SP's public key. Only the SP can read it. This protects attributes that pass through the browser.

Encryption adds operational complexity. The SP must hold a private key and manage rotation. A lost key causes a total login failure. Many deployments rely on TLS and signatures without assertion encryption. A design should decide based on data sensitivity.

## Common protocol errors

A missing InResponseTo check allows replay. A wrong certificate causes signature failure. A clock difference causes time condition failure. A wrong entity identifier causes issuer failure. A mismatched assertion consumer address causes destination failure.

Each error has a distinct log signature. A support team that recognises them resolves issues faster.

## SP initiated and IdP initiated flows

Two flow variants exist.

In an SP initiated flow, the user starts at the application. The application creates an AuthnRequest with an identifier. The IdP answers with an assertion that carries InResponseTo. This is the recommended flow because the application controls the request.

In an IdP initiated flow, the user starts at the IdP and follows a link to the application. There is no prior AuthnRequest. The application cannot check InResponseTo. This creates a larger replay risk.

A design should prefer SP initiated flows. If IdP initiated login is required, the application should rely on short time windows and a replay cache. It should also restrict which IdPs may start a session this way.

## Assertion consumer service

The assertion consumer service, often shortened to ACS, is the endpoint at the SP that receives SAML responses. It must be registered exactly in metadata.

The ACS endpoint should validate before it creates any session. It should reject responses that arrive over an unexpected method. It should not redirect before validation. A redirect before validation can leak the response in a URL or a Referer header.

The endpoint is a common target for denial of service. Rate limiting helps. A cheap structural check before signature verification avoids expensive work on malformed input.

## Testing in a local lab

A learner can build a local IdP and a local SP in Docker. Use synthetic users. Steps include generating a signing certificate, exchanging metadata, performing a login, and inspecting the assertion in browser tools.

Negative tests are essential. Modify a copy of the assertion and confirm rejection. Change the audience and confirm rejection. Replay a captured response and confirm rejection. Each test should be recorded with the observed error.

## Metadata trust

Metadata is the configuration that makes SAML work. It is also a trust anchor. A certificate in metadata defines which key the SP will accept.

A metadata source must be trusted. A fetched document from a hostile host can replace the certificate with an attacker's key. Pin the entity identifier and verify the document out of band.

Automatic metadata refresh is convenient and risky. A refresh should be reviewed or limited to a known source with integrity protection. A change to a signing certificate is significant and should alert the operations team.

## Name identifiers

SAML defines name identifier formats. A transient identifier changes for each session. A persistent identifier stays stable for a subject at a provider. An email-style identifier is human readable but changes when an address changes.

A pairwise persistent identifier is best for privacy. It differs between service providers so one site cannot correlate a user with another. It stays stable for one subject at one provider.

An SP should treat the subject identifier as data from the IdP. It must map it to a local account deliberately. An automatic mapping based on an email-style value can link the wrong account if addresses are reused.

## Closing perspective

SAML remains widely deployed because it solved web federation before JSON tokens existed. Its complexity is its weakness. A disciplined implementation with a maintained library and strict validation is safe. A hand-written parser is not.

## Session considerations

A SAML assertion creates an application session. It does not replace that session. The SP should create a local session record after validation. The application cookie should be opaque, Secure, and HttpOnly.

The IdP session is separate. A user who logs out at the SP may still hold an IdP session. They can then sign into a second application silently. A complete logout needs the SAML single logout profile and cooperation from every application. See [[04-Authentication-and-Application-Session]].

## Common deployment variants

Some deployments sign the whole SAML response. Others sign only the assertion. Both are valid when the application validates the signed element correctly. A common error is to validate a signature over one element while consuming data from another. A maintained library prevents this.

Some deployments use a signed request from the SP. This lets the IdP verify which SP made the request. It is useful in high-assurance settings.

## Final checklist

Before go-live, confirm that the signature is validated, the issuer is pinned, the audience is exact, time conditions are checked, InResponseTo is enforced, a replay cache exists, and logs are filtered. Each item is a known attack path when missing.

## Extended discussion

This section covers message types, bindings, encryption, and name identifiers.

### Message types

An AuthnRequest asks for authentication. A Response carries a result. An Assertion is the signed statement. LogoutRequest and LogoutResponse support single logout. Artifact messages support a back-channel lookup.

### Bindings

Redirect puts a request in the URL. POST puts a response in a form. Artifact uses a reference and a back-channel lookup. The common combination is Redirect for request and POST for response.

### Encryption

SAML can encrypt an assertion with the service provider's public key. This protects attributes through the browser. It adds key management. Many deployments rely on TLS and signatures.

### Name identifiers

A transient identifier changes each session. A persistent identifier is stable. An email-style identifier changes when an address changes. A pairwise persistent identifier protects privacy.

### Validation checklist

Check signature, issuer, audience, destination, time, InResponseTo, subject confirmation, and required attributes. A failure rejects the response.

## Additional depth

The theme of SAML validation and metadata benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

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

SAML 2.0 is a mature web SSO standard built on signed XML assertions. It enables federation across organisations. Its strength is mature federation support. Its main risk is validation complexity, so strict checks on signature, issuer, audience, time, and request binding and maintained libraries are essential.

## References

- [Security Assertion Markup Language (SAML) 2.0](https://docs.oasis-open.org/security/saml/v2.0/) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Bindings for HTTP](https://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [SAML Web Browser SSO Profile](https://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) - OASIS. March 2005. Accessed 2026-11-27.
- [XML Signature Syntax and Processing](https://www.w3.org/TR/xmldsig-core1/) - W3C. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) - NIST. July 2025. Accessed 2026-11-27.
- [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html) - OWASP. Accessed 2026-11-27.
- [Microsoft Learn: SAML protocol](https://learn.microsoft.com/azure/active-directory/develop/authentication-vs-authorization) - Microsoft. Accessed 2026-11-27.
