---
title: SAML Audience and Recipient Validation
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - audience
  - recipient
  - destination
  - validation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Audience and Recipient Validation

> [!info]+ Key idea
>
> A SAML assertion is addressed to a specific service provider. The SP must verify that its own entity identifier appears in the assertion's audience restrictions and that the recipient and destination values match the endpoint that received the message. These checks stop an assertion from being reused at a different SP.

## 1. Introduction: an assertion is not a universal credential

When an identity provider (IdP) issues a SAML assertion, it does not issue a credential for the open internet. It issues a statement intended for one relying party. The user may belong to the IdP's organisation, but the assertion that describes that user is meant for one application. If any application could consume it, a login at one service would authenticate the user at every other service that trusts the same IdP. That is a confused-deputy problem.

SAML 2.0 addresses this with several related fields. The SP must check all of them against its own configuration. A signature that verifies correctly still fails these checks if the assertion was minted for another application.

> [!warning]+ Never accept an assertion without audience and destination checks
>
> A signed assertion for a different SP is a valid, signed document. Skipping audience validation turns a federation into a single credential for every member. See [[37-SAML-Assertion-Validation-Steps]] for the full validation sequence.

The lab examples use synthetic entity identifiers such as `https://sp.lab.example.test/metadata`. Use a local IdP as in [[38-Local-IdP-SP-Setup]].

## 2. The fields that express intended destination

Four fields appear in common web browser SSO flows. They are related but not interchangeable.

### 2.1 AudienceRestriction

Inside `<saml:Conditions>`, an `<saml:AudienceRestriction>` contains one or more `<saml:Audience>` elements. Each audience is a URI, normally the entity ID of a service provider.

```xml
<saml:Conditions NotBefore="2026-11-27T10:00:00Z"
                 NotOnOrAfter="2026-11-27T10:05:00Z">
  <saml:AudienceRestriction>
    <saml:Audience>https://sp.lab.example.test/metadata</saml:Audience>
  </saml:AudienceRestriction>
</saml:Conditions>
```

SAML Core defines the combination rule precisely. Within one `<saml:AudienceRestriction>`, the assertion matches if any `<saml:Audience>` element equals the SP's entity ID. If several `<saml:AudienceRestriction>` elements are present, the assertion must satisfy every one of them. In logical terms, values inside a restriction are combined with OR, and separate restrictions are combined with AND.

### 2.2 Recipient

`<saml:SubjectConfirmationData>` carries a `Recipient` attribute. It contains the URL of the endpoint to which the assertion should be delivered, normally the SP's assertion consumer service (ACS) URL.

```xml
<saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
  <saml:SubjectConfirmationData
      NotOnOrAfter="2026-11-27T10:05:00Z"
      InResponseTo="_req123"
      Recipient="https://sp.lab.example.test/acs" />
</saml:SubjectConfirmation>
```

The Recipient value is part of the bearer confirmation. A SP must confirm that it is the intended recipient before accepting the assertion. The value is a URL string and should be compared exactly, as explained in section 4.

### 2.3 Destination

The `<samlp:Response>` element may carry a `Destination` attribute. SAML Bindings define it as the URL to which the message is sent. For a response delivered to an SP, the Destination should equal the ACS URL. The same attribute appears on requests, where it names the IdP endpoint.

Destination protects the protocol message, while audience protects the assertion inside it. A response can be delivered to the right URL but contain an assertion intended for a different SP, and the reverse is also possible. Check both.

### 2.4 SPNameQualifier and request binding

A `<saml:NameID>` can carry an `SPNameQualifier` attribute. It identifies the service provider for whom the identifier was created. When present, it must match the SP's entity ID. The SP's `<samlp:AuthnRequest>` can include `AssertionConsumerServiceURL` or `AssertionConsumerServiceIndex`, which tell the IdP where to send the response. The IdP reflects that value into the response and assertion. An SP that accepts a response at an endpoint it never requested should reject it.

### 2.5 Summary of the fields

| Field | Located in | What it binds | Checked against |
|---|---|---|---|
| AudienceRestriction | Assertion conditions | The relying party | SP entity ID |
| Recipient | SubjectConfirmationData | Delivery endpoint | ACS URL |
| Destination | Response or request | Message endpoint | Actual receiving URL |
| SPNameQualifier | NameID | Identifier scope | SP entity ID |
| AssertionConsumerServiceURL | AuthnRequest | Requested response endpoint | IdP response location |

## 3. Why these checks matter

### 3.1 Cross-SP assertion reuse

Consider two service providers, `sp-a` and `sp-b`, that trust the same IdP. A user logs in at `sp-a`. The IdP signs an assertion with audience `sp-a` and recipient `https://sp-a.example.test/acs`. An attacker who captures that assertion posts it to `sp-b`. If `sp-b` checks only the signature, it creates a session. If `sp-b` checks audience, it rejects the message because its own entity ID is not listed.

### 3.2 Destination confusion

An attacker may replay a response to a different endpoint on the same host, for example a legacy ACS path with weaker validation. A Destination check ties the message to one exact endpoint. This also limits open-redirect abuse: a signed response cannot be redirected to an arbitrary path and still be accepted.

### 3.3 IdP-initiated and proxy scenarios

In IdP-initiated SSO there is no outgoing AuthnRequest, so `InResponseTo` is absent. Audience and destination become the main binding to the intended SP. In proxy federations, an assertion may be re-issued by an intermediary. Each hop must check the audience of the assertion it receives and set a correct audience for the one it issues. Skipping these checks lets an assertion travel far beyond its intended scope.

```mermaid
flowchart TD
  A["IdP issues assertion for sp-a"] --> B["Attacker captures assertion"]
  B --> C["Attacker posts assertion to sp-b ACS"]
  C --> D{"Audience contains sp-b entity ID?"}
  D -->|No| E["Reject"]
  D -->|Yes| F{"Recipient equals sp-b ACS URL?"}
  F -->|No| E
  F -->|Yes| G{"Destination equals receiving URL?"}
  G -->|No| E
  G -->|Yes| H["Proceed to other checks"]
```

The diagram shows that all three checks must pass. Any single mismatch rejects the message.

## 4. Exact string comparison

URL and entity ID comparison is a common source of subtle bugs and security gaps. Follow these rules.

- Compare the full string, byte for byte, after the XML parser has resolved character references. Do not compare only the host or the path.
- Do not normalize case in the host unless the application deliberately canonicalizes both sides at configuration time. Scheme and host names are case-insensitive in URL standards, but many SAML deployments treat them as opaque strings. Be consistent.
- Treat a trailing slash as significant. `https://sp.example.test/acs` and `https://sp.example.test/acs/` are different strings.
- Do not allow query parameters or fragments in the expected value unless they are part of the registered endpoint.
- Derive the expected destination from the SP's own configuration or the incoming request URL, not from a value supplied by the IdP in the same message.

Approximate matching, such as checking that the audience string "contains" the SP host, is unsafe. It can be satisfied by a value like `https://sp.example.test.attacker.test/metadata`. Use equality.

> [!note]+ Entity IDs are identifiers, not URLs to fetch
>
> An entity ID often looks like a URL, but SAML treats it as a name. The SP should not dereference it. Use the exact configured string. See [[05-Metadata]] and [[10-Metadata-Exchange]] for how entity IDs enter the trust configuration.

## 5. Implementation with a maintained toolkit

A maintained toolkit performs these checks in strict mode. The python3-saml documentation states that strict mode validates Destination, NameID, and Conditions. The toolkit also exposes `get_audiences()` for the audiences in a processed response.

### 5.1 Required configuration

```json
{
  "strict": true,
  "sp": {
    "entityId": "https://sp.lab.example.test/metadata",
    "assertionConsumerService": {
      "url": "https://sp.lab.example.test/acs",
      "binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
    }
  },
  "security": {
    "wantMessagesSigned": true,
    "wantAssertionsSigned": true,
    "wantNameId": true,
    "rejectDeprecatedAlgorithm": true
  }
}
```

Purpose: give the toolkit the SP's own entity ID and ACS URL so it can validate audience, recipient, and destination. Prerequisites: the IdP metadata must describe the SP with the same entity ID and endpoint. Explanation: `entityId` is compared with audience values and SPNameQualifier. The ACS URL is compared with recipient and destination. Strict mode activates these comparisons. Expected output: a response addressed to another SP is rejected with an error. Error handling: treat all errors as rejection. Security considerations: keep the configuration under change control; an accidental edit to `entityId` breaks all logins. Limitations: illustrative configuration, `NOT_TESTED` here. Testing: edit the audience in a lab assertion and confirm rejection.

### 5.2 Application-level verification

Some deployments add an explicit check for clarity or to support multiple audiences. Use the toolkit's accessor and compare exactly.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth

EXPECTED_ENTITY_ID = "https://sp.lab.example.test/metadata"

auth = OneLogin_Saml2_Auth(req)
auth.process_response()
if auth.get_errors():
    raise ValueError("SAML response rejected")

audiences = auth.get_audiences()
if not audiences or EXPECTED_ENTITY_ID not in audiences:
    raise PermissionError("Assertion audience does not include this SP")

if not auth.is_authenticated():
    raise PermissionError("Not authenticated")
```

Purpose: make the audience decision explicit in application code. Prerequisites: strict mode enabled and a processed response. Explanation: `get_audiences()` returns the audience values from the assertion. The membership test is exact string equality against the configured entity ID. Expected output: a valid response passes; a response for another SP raises `PermissionError`. Error handling: rejection must not create a session. Security considerations: do not replace this with a substring check. Limitations: this is a pattern, `NOT_TESTED` in this environment. Testing: change the audience in a captured lab response and confirm rejection.

Note that a correct toolkit already performs this check in strict mode. The application-level version is defence in depth, not a substitute. If the two disagree, fix the configuration rather than disabling one check.

### 5.3 Checking destination from the incoming request

An application behind a reverse proxy must be careful about which URL it treats as the receiving URL. Use the externally visible ACS URL, not an internal address. A proxy that rewrites the Host header can make a correct message appear to have the wrong destination. Configure the SP with the public URL and pass the original request URL to the toolkit through the request dict.

## 6. Security analysis

### 6.1 Assets and trust boundaries

The asset is the identity asserted for this specific application. The trust boundary is the IdP, which is trusted to issue assertions, and the browser, which delivers them. Audience and destination checks enforce the scope of that trust. They limit the damage when an assertion is captured or when another SP in the federation is compromised.

### 6.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Cross-SP reuse | Assertion for SP A posted to SP B | Exact audience check |
| Endpoint substitution | Response posted to a different ACS path | Destination and recipient checks |
| Loose matching bypass | Attacker entity ID containing SP string | Equality, not substring |
| Proxy rewrite confusion | Internal URL used for destination check | Configure public URL, pass original request |
| Missing qualifier check | NameID scoped to another SP | Check SPNameQualifier when present |

### 6.3 Residual risk

These checks assume the IdP sets the fields correctly. A compromised or misconfigured IdP can issue an assertion with the correct audience for an attacker. Audience validation cannot detect that, because the statement is signed by a trusted key. Federation governance and IdP security are the compensating controls. See [[04-Federation-and-Trust]].

## 7. Common mistakes and misconceptions

- Comparing audience values with a substring or a regular expression.
- Treating the audience as the IdP entity ID. The audience is normally the SP.
- Omitting the Destination check because the signature is valid.
- Accepting a response at any endpoint on the host because the host matches the recipient host.
- Assuming the Recipient attribute is optional. In bearer SSO, it should always be present and checked.
- Using the internal ACS URL behind a proxy for comparison while the IdP uses the public URL.
- Ignoring multiple `<saml:AudienceRestriction>` elements. Every one must be satisfied.

## 8. Relation to other validation topics

- [[29-Assertion-Replay]] covers reuse of the same assertion at the same SP.
- [[31-InResponseTo-Validation]] covers binding to a request.
- [[28-Signature-Validation-Errors]] covers failures in signature processing.
- [[32-Clock-Skew]] covers the time conditions next to the audience restriction.
- [[13-Issuer-and-Subject]] explains the issuer and subject structures.
- [[15-Conditions-and-Audience]] explains the conditions element in detail.
- [[26-Single-Logout-Profile]] applies destination checks to logout messages.

## 9. Summary

Audience, recipient, and destination are the fields that say who a SAML assertion is for and where it should be delivered. Check the SP entity ID against every audience restriction, compare the recipient and destination with the exact configured ACS URL, and check SPNameQualifier when present. Use exact string equality and derive expected values from local configuration. Keep strict mode enabled and use a maintained library. An assertion that fails any of these checks must be rejected even when its signature is valid.


## 11. Multi-tenant and proxy deployments

Service providers that serve several tenants from one hostname need extra care. A single ACS URL may handle logins for many logical tenants, each with its own entity ID. The audience check must then use the entity ID that belongs to the tenant being logged in, not a single global value. Derive the expected audience from a trusted mapping between the incoming request context and the tenant configuration. Never derive it from a query parameter supplied by the IdP in the same message.

Reverse proxies add a second complication. The URL the SP sees internally may differ from the public URL the IdP wrote into `Recipient` and `Destination`. If the application compares against the internal URL, every login fails with a destination error. Configure the SP with the public URL and pass the original host and scheme to the toolkit through the request dictionary, using forwarded headers only when the proxy is trusted. An attacker who can inject a forged forwarded header must not be able to change the expected destination. Keep the allowlist of trusted proxies short.

In a SAML proxy or gateway, an assertion may be consumed and then re-issued for a downstream application. Each hop is a separate relying party with its own audience. The gateway must validate the audience of the incoming assertion exactly, then set a new, correct audience for the outgoing assertion. Copying the original audience forward is wrong unless the downstream application is the same entity. A chain of proxies that all accept the original audience effectively creates a credential valid across the whole chain.

## 12. Case study: an entity ID rename

A lab federation works for months. The SP team changes its entity ID from `https://sp.lab.example.test/metadata` to `https://sp-new.lab.example.test/metadata` to reflect a new hostname. They update the SP settings and regenerate metadata, but the IdP relying-party entry still lists the old entity ID. The IdP continues to sign assertions with the old audience value, taken from its cached configuration.

Every login now fails at the SP with an audience error. The signature is valid, the certificate is trusted, and the destination is correct, because only the audience changed. An operator who looks only at signature errors wastes time. The triage table in [[28-Signature-Validation-Errors]] points directly at the audience field. Compare the audience in a captured response with the SP entity ID; the mismatch is immediately visible.

The fix has two parts. Update the IdP relying-party configuration and refresh the SP metadata so both sides agree. Then confirm with a captured response, not by assumption.[[Assertion-Inspection-Lab]] shows the exact check. After the fix, a login succeeds and the audience field shows the new entity ID.

The same scenario can happen with a trailing slash. `https://sp.example.test/metadata` and `https://sp.example.test/metadata/` are different strings. A change that looks cosmetic to a human breaks exact comparison. Treat an entity ID as an immutable identifier and change it only with a coordinated federation update.

## 13. Defence-in-depth checklist

A robust SP applies all of these checks, in this order, to the relevant fields:

1. Confirm the response `Destination` matches the endpoint that received the message.
2. Confirm the assertion `Issuer` matches the trusted IdP entity ID.
3. Confirm every audience restriction contains the SP entity ID.
4. Confirm the subject confirmation `Recipient` matches the ACS URL.
5. Confirm `SPNameQualifier` matches the SP entity ID when present.
6. Confirm the assertion was not consumed before, using the assertion ID.
7. Confirm `InResponseTo` matches a pending request when the flow is SP-initiated.

Removing any step creates a distinct weakness. Dropping destination allows endpoint substitution. Dropping audience allows cross-SP reuse. Dropping the replay check allows the same assertion to be used twice at the correct SP. No single field is a complete binding; the set of fields is the control. The ordered sequence in [[37-SAML-Assertion-Validation-Steps]] shows where each one sits.


## 14. How to audit a federation for audience mistakes

A periodic audit finds audience errors before users do. Start by listing every service provider registered at the IdP with its entity ID and ACS URL. Then list every relying-party configuration at each SP. Compare the two lists field by field. A mismatch in an entity ID or a trailing slash is a defect even if logins currently work, because a future change will expose it.

Next, capture one response per relying party and read the audience, recipient, and destination values with the method in [[42-Assertion-Inspection]]. Confirm that each value matches the intended SP. Do this after every IdP upgrade, because some products regenerate default relying-party settings during an upgrade.

Check for audience values that are too broad. An assertion addressed to a whole federation or to a wildcard identifier is rarely appropriate. In a small lab a broad value may be convenient, but in production it means every member of the group can consume the assertion. Narrow the value to the exact entity ID.

Review the SP's own trust list as well. An SP that trusts several IdPs must know which issuer produced each assertion. Audience validation alone does not identify the IdP; the issuer check does. An attacker who controls a trusted IdP can issue an assertion with the correct audience for this SP. The issuer check tells the SP which trust anchor to apply, and the certificate check confirms the signature under that anchor.

Finally, verify that destination checks survive proxy changes. After a TLS termination point is moved or a port changes, capture a response and compare `Destination` with the public URL. A mismatch here is common and produces a clear error, but it is often misdiagnosed as a certificate problem.

## 15. Distinguishing audience, recipient, and destination in logs

Logs should name the field that failed, not just report a generic validation error. When an SP logs the expected and observed audience, an operator can resolve the issue without capturing a message. Do not log the full attribute statement.

A useful log line contains the assertion ID, issuer, expected audience, observed audiences, expected ACS URL, observed recipient and destination, and the result. These values are identifiers and URLs, not secrets. Add a correlation identifier so a support request can be tied to one attempt.

Distinguish three failure patterns. An audience mismatch with a correct issuer usually means an IdP relying-party configuration error. A recipient mismatch with a correct audience usually means the ACS URL was changed on one side. A destination mismatch with both others correct usually means a proxy or hostname problem. The pattern points to the owner of the fix.

## 16. Case study: a captured assertion at another SP

An attacker captures a signed assertion intended for `sp-a` and posts it to `sp-b`. Both SPs trust the same IdP. `sp-b` verifies the signature with the correct IdP certificate, so the signature check passes. `sp-b` checks the issuer, which is also correct. It then checks the audience, finds only `sp-a`, and rejects.

If `sp-b` had skipped audience validation, it would have created a session for the victim. This is the classic cross-service replay. The attack needs no key, no forgery, and no structural trick; it needs only a copied message. It is one of the strongest arguments for treating audience validation as mandatory rather than optional.

The same assertion would also fail the recipient and destination checks at `sp-b`, because those values name the `sp-a` endpoint. Three independent controls stop the attack. An SP that implements only one of them is exposed if that one is misconfigured. Defence in depth here is cheap, because the values are already in the signed assertion and the expected values are already in local configuration.


A final practical point concerns test environments. It is tempting to use a broad audience value such as `https://*.lab.example.test` during development, then forget to narrow it before the federation goes live. Keep lab and production entity IDs distinct and review them in a deployment checklist. A broad audience in production is equivalent to giving every service that trusts the IdP a credential for every other service. Narrow values cost nothing and remove an entire class of cross-service attacks.
## References

- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Bindings](http://docs.oasis-open.org/security/saml/v2.0/saml-bindings-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [OASIS SAML 2.0 Metadata](http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [MITRE CWE-441: Unintended Proxy or Intermediary](https://cwe.mitre.org/data/definitions/441.html) — MITRE. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
