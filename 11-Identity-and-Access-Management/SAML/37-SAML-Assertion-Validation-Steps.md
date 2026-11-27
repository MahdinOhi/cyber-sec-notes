---
title: SAML Assertion Validation Steps
module: Identity and Access Management
category: SAML
difficulty: Intermediate
tags:
  - saml
  - validation
  - security-checklist
  - assertion
  - implementation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# SAML Assertion Validation Steps

> [!info]+ Key idea
>
> A service provider must never create a session from a SAML assertion without validating the signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. These checks form an ordered pipeline. Each check must pass before the next one begins, and any failure rejects the whole response.

## 1. Introduction: why order matters

A SAML response is attacker-controlled data until the signature is verified. That fact determines the order of every other check. If an application reads the issuer, audience, or subject from an unverified document, an attacker can set those values to whatever the application expects. The checks would then all pass against forged data.

The secure pattern is a funnel. Untrusted bytes enter, and only a response that passes every stage reaches session creation. The OASIS SAML specifications and their security considerations describe the requirements for assertions and profiles. A maintained toolkit implements most of the funnel; the application must configure it correctly and add the controls the toolkit cannot perform, such as a shared replay cache.

> [!warning]+ Never accept an assertion without the required checks
>
> There is no safe shortcut. An assertion without a validated signature, a trusted issuer, the correct audience and destination, a valid time window, and the correct request correlation must be rejected. An IdP-initiated response has no InResponseTo, so it must be explicitly allowed and relies on the remaining checks.

The lab examples use synthetic identities and a local IdP as in [[38-Local-IdP-SP-Setup]].

## 2. The required sequence

The following order is the one a careful implementation uses. It is consistent with the behaviour of maintained toolkits in strict mode.

1. Receive and decode the message safely.
2. Confirm the expected structure.
3. Check the response status.
4. Establish trust in the verification key.
5. Validate the signature and enforce algorithms and transforms.
6. Confirm which node was signed and consume that node.
7. Check the issuer.
8. Check destination and recipient.
9. Check the audience.
10. Check the time conditions with bounded clock skew.
11. Check InResponseTo and request correlation.
12. Check subject confirmation and required attributes.
13. Enforce single use with the replay cache.
14. Create the session and apply session lifetime limits.

The rest of this note explains each step and lists the associated references to other notes.

### 2.1 Receive and decode safely

Enforce a maximum request body size and a maximum decompressed size. Use a hardened XML parser with DTDs, entity resolution, and network access disabled. Do not pretty-print or reformat the bytes, because the signature covers them. See [[34-XML-Parser-Security]] and [[35-XXE]].

### 2.2 Confirm the expected structure

Require exactly one assertion or one encrypted assertion in the expected location. Reject unexpected extensions, duplicate IDs, and assertions hidden inside signature objects. This is the structural filter that makes wrapping attacks fail. See [[27-XML-Signature-Wrapping]].

### 2.3 Check the response status

A signed response can report a failure. The `<samlp:StatusCode>` value must be Success. A failure means the user could not authenticate at the IdP; no session is created. A toolkit reports this through its error list or a status accessor.

### 2.4 Establish trust in the verification key

Choose the verification key from trusted metadata, not from a value supplied in the message. Check that the certificate is the expected signing certificate for the issuer and that it has not been retired. During rollover, allow both old and new certificates. See [[33-Certificate-Management]].

### 2.5 Validate the signature and enforce algorithms

Verify the response signature and the assertion signature where required. Reject SHA-1, MD5, DSA-SHA1, and unexpected transforms. Allow only same-document ID references with enveloped-signature and canonicalization transforms. See [[19-XML-Signature]], [[28-Signature-Validation-Errors]], and [[36-Weak-Algorithms]].

### 2.6 Confirm which node was signed

A valid signature over the wrong node is useless. The verifier must hand the exact validated content to the application. Never re-find the assertion with a fresh search after verification. See [[27-XML-Signature-Wrapping]].

### 2.7 Check the issuer

The `<saml:Issuer>` of the response and the assertion must equal the entity ID of the trusted IdP. An issuer value from a different entity means the assertion came from a partner you did not intend to trust. Some deployments use an intermediary that re-issues assertions; in that case each hop validates the issuer it expects.

### 2.8 Check destination and recipient

The `Destination` attribute of the response must match the ACS URL that received it. The `Recipient` attribute of `<saml:SubjectConfirmationData>` must match the same URL. Use exact string comparison. See [[30-Audience-and-Recipient-Validation]].

### 2.9 Check the audience

At least one `<saml:Audience>` in every `<saml:AudienceRestriction>` must equal this SP's entity ID. Multiple restrictions are combined with AND. See [[30-Audience-and-Recipient-Validation]].

### 2.10 Check the time conditions

Compare `NotBefore` and `NotOnOrAfter` on conditions and subject confirmation with the SP's clock, applying a small symmetric skew. Parsing errors cause rejection. See [[16-NotBefore-and-NotOnOrAfter]] and [[32-Clock-Skew]].

### 2.11 Check InResponseTo and request correlation

For SP-initiated SSO, the `InResponseTo` on the response and on the subject confirmation must match a pending request from the same browser session. Remove the pending entry on first use. See [[31-InResponseTo-Validation]].

### 2.12 Check subject confirmation and required attributes

Require the bearer confirmation method and a `NameID`. If the SP requires specific attributes for authorization, check their presence and type. Do not treat missing attributes as an empty permission set without an explicit policy; fail closed. See [[13-Issuer-and-Subject]], [[14-NameID]], and [[18-Attribute-Statements]].

### 2.13 Enforce single use

Check the assertion ID and message ID against a shared consumed-ID cache, then insert them atomically. Do this after validation so invalid messages cannot poison the cache, and before session creation so a second request cannot slip through. See [[29-Assertion-Replay]].

### 2.14 Create the session

Only now create the session. Store the NameID, session index, attributes, and the `SessionNotOnOrAfter` limit. Treat `RelayState` as an untrusted redirect target and compare it with an allowlist before redirecting. Log the validation result and identifiers for auditing.

```mermaid
flowchart TD
  A["Receive encoded response"] --> B["Safe decode and parse"]
  B --> C["Structure and status"]
  C --> D["Trust key from metadata"]
  D --> E["Verify signature and algorithms"]
  E --> F["Issuer destination audience"]
  F --> G["Time conditions and request ID"]
  G --> H["Subject and required attributes"]
  H --> I["Atomic replay check"]
  I --> J["Create session"]
  B --> X["Reject"]
  C --> X
  D --> X
  E --> X
  F --> X
  G --> X
  H --> X
  I --> X
```

The diagram shows a single funnel. Every failure path leads to rejection. There is no branch that skips a stage and continues to session creation.

## 3. What a toolkit does and does not do

A maintained library such as python3-saml performs the signature checks, status checks, issuer checks, audience checks, destination checks, and condition checks in strict mode. The project documentation states that strict mode validates Destination, NameID, and Conditions, and that it rejects unsigned or unencrypted messages when signatures or encryption are expected.

The application still owns several controls:

- Storage of outgoing request IDs before redirecting.
- Comparison of `InResponseTo` with the pending store.
- A shared, atomic consumed-ID cache for replay prevention.
- Safe handling of `RelayState`.
- Session policy, including `SessionNotOnOrAfter` and privilege assignment.
- Logging and monitoring.

Do not reimplement signature verification to fill gaps. Configure the toolkit and add the missing application controls around it.

## 4. A complete orchestration example

The function below shows how the pieces fit. It uses the toolkit for protocol validation and a Redis cache for replay prevention. The code is a lab pattern, not executed output.

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth

EXPECTED_ENTITY_ID = "https://idp.lab.example.test/metadata"
SP_ENTITY_ID = "https://sp.lab.example.test/metadata"


def complete_sso(req, session, cache, correlation_id):
    """Validate a SAML response fully, then return subject data."""
    auth = OneLogin_Saml2_Auth(req)
    auth.process_response()          # signature, status, issuer, audience,
                                     # destination, conditions in strict mode
    if auth.get_errors():
        app.logger.warning(
            "saml_reject codes=%s reason=%s cid=%s",
            auth.get_errors(),
            auth.get_last_error_reason(),
            correlation_id,
        )
        return None

    if not auth.is_authenticated():
        return None

    # Request correlation: the response must answer a pending request.
    received = auth.get_last_response_in_response_to()
    pending = session.get("saml_pending_requests", {})
    entry = pending.pop(received, None) if received else None
    if entry is None or entry.get("issuer") != EXPECTED_ENTITY_ID:
        return None

    # Audience defence in depth, using the toolkit's accessor.
    if SP_ENTITY_ID not in auth.get_audiences():
        return None

    # Single use: atomic insert into a shared cache.
    ids = [
        "saml:a:" + str(auth.get_last_assertion_id()),
        "saml:m:" + str(auth.get_last_message_id()),
    ]
    pipe = cache.pipeline()
    for key in ids:
        pipe.set(key, "1", ex=600, nx=True)
    if not all(pipe.execute()):
        return None

    session.modified = True
    return {
        "name_id": auth.get_nameid(),
        "session_index": auth.get_session_index(),
        "attributes": auth.get_attributes(),
        "session_expiry": auth.get_session_expiration(),
    }
```

Purpose: show the required validation funnel in application code. Prerequisites: python3-saml in strict mode, a request dict, a server-side session, a Redis client, and a correlation identifier. Explanation: `process_response` handles the cryptographic and profile checks. The code then checks request correlation and audience, inserts identifiers atomically, and only then returns subject data. Expected output: a dictionary of subject data for a valid response, or `None` for any rejection. Error handling: every failure path returns `None` and no session is created by the caller. Security considerations: a Redis outage must cause rejection, not acceptance; the TTL should be derived from the assertion validity window rather than hard-coded. Limitations: illustrative and `NOT_TESTED` in this environment. Testing: run the lab cases in [[Signed-Assertion-Validation-Lab]] and confirm that tampered, replayed, and mismatched responses all return `None`.

## 5. Verification table

| Check | Field or source | Failure action | Note |
|---|---|---|---|
| Safe decode | Encoded body | Reject | [[34-XML-Parser-Security]] |
| Structure | Assertion count and location | Reject | [[27-XML-Signature-Wrapping]] |
| Status | `StatusCode` | Reject | [[28-Signature-Validation-Errors]] |
| Trusted key | Metadata certificate | Reject | [[33-Certificate-Management]] |
| Signature | `SignatureValue`, `DigestValue` | Reject | [[19-XML-Signature]] |
| Algorithms | `SignatureMethod`, `DigestMethod` | Reject | [[36-Weak-Algorithms]] |
| Issuer | `saml:Issuer` | Reject | [[13-Issuer-and-Subject]] |
| Destination | Response `Destination` | Reject | [[30-Audience-and-Recipient-Validation]] |
| Recipient | `SubjectConfirmationData` | Reject | [[30-Audience-and-Recipient-Validation]] |
| Audience | `AudienceRestriction` | Reject | [[30-Audience-and-Recipient-Validation]] |
| Time | NotBefore, NotOnOrAfter | Reject | [[32-Clock-Skew]] |
| Request ID | `InResponseTo` | Reject | [[31-InResponseTo-Validation]] |
| Subject | Method, NameID | Reject | [[14-NameID]] |
| Replay | Assertion and message IDs | Reject | [[29-Assertion-Replay]] |

## 6. Security analysis

### 6.1 Assets and trust boundaries

The asset is the authenticated session and the privileges it carries. The trust boundary is the ACS endpoint. Every value in the response is attacker-controlled until the signature check passes. The order of checks enforces that principle.

### 6.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| Forged attributes | Skip signature before reading | Verify signature first |
| Wrapping | Consume a different assertion | Use verified node, reject structure |
| Cross-SP reuse | Skip audience | Exact entity ID check |
| Replay | Skip consumed-ID cache | Atomic ID insert |
| Login CSRF | Skip InResponseTo | Pending-request store |
| Open redirect | Trust RelayState | Allowlist redirect targets |

### 6.3 Residual risk

A compromised IdP can sign a false assertion for any user, and no SP-side validation detects it. Federation governance, IdP hardening, and monitoring are the compensating controls. Strong SP validation limits damage from captured or injected messages but cannot verify the IdP's honesty.

## 7. Common mistakes and misconceptions

- Checking audience or issuer before verifying the signature.
- Treating an empty error list as sufficient without calling `is_authenticated()`.
- Re-finding the assertion with XPath after verification.
- Skipping the replay cache because the assertion has a short lifetime.
- Accepting an empty `InResponseTo` because some IdPs omit it, without an explicit IdP-initiated policy.
- Redirecting to `RelayState` without validation.
- Logging full assertion content, which leaks personal data and replay material.
- Implementing signature verification by hand instead of configuring a library.

## 8. Summary

Validation is an ordered funnel. Decode and parse safely, check structure and status, trust the key from metadata, verify the signature and algorithms, consume the node that was signed, then check issuer, destination, recipient, audience, time, request correlation, subject, and single use. Create the session only after every stage passes. Use a maintained toolkit in strict mode for protocol checks and add application-level controls for request state, replay prevention, redirect safety, and logging. Never accept an assertion that fails any required check.


## 7. Common implementation variants

Not every deployment uses the same flow. The core checks remain, but their location changes.

In an IdP-initiated flow there is no AuthnRequest. Step 11 is replaced by an explicit policy decision: accept unsolicited responses from this IdP only, and rely on the remaining checks. The SP must record in the audit log that the flow was unsolicited. A response with `InResponseTo` present must still be correlated; an application must not treat all responses from that IdP as unsolicited.

When assertions are encrypted, decryption happens after parsing and before signature verification if the signature is inside the encrypted assertion. The SP needs the private key and must protect it. Decryption does not prove authenticity, so every check after step 4 still applies. If both the response and the assertion are signed, verify both and confirm that the response signature covers the encrypted element.

When the SP signs its AuthnRequests, the IdP validates them. The SP still performs the full inbound sequence. Signing outgoing messages protects the IdP, not the SP. A team that enables `authnRequestsSigned` and assumes inbound validation is unnecessary has misunderstood the direction of the protection.

In a proxy federation, an intermediary may consume one assertion and issue another. Each hop repeats the sequence with its own expected issuer, audience, and destination. The downstream SP validates the assertion from the proxy, not the original IdP. The proxy must have validated the original before re-issuing. Skipping that step lets an attacker inject an assertion into the proxy.

## 8. Where each check gets its expected value

A validation check compares an observed value with an expected value. The expected value must come from a trusted local source.

- The expected issuer comes from IdP metadata and the SP trust configuration.
- The expected audience comes from the SP's own entity ID.
- The expected destination and recipient come from the SP endpoint configuration.
- The expected time window comes from the assertion, compared with the SP clock and a configured skew.
- The expected request ID comes from the SP's pending-request store.
- The expected signing key comes from trusted IdP metadata.
- The expected algorithms come from the SP's local policy.

An expected value taken from the message is not expected; it is an attacker-supplied claim. This is the simplest rule to remember when reviewing validation code. Read the observed value from the verified assertion, and read the expected value from configuration or server-side state. If the two come from the same place, the check is circular and provides no security.

The same rule applies to redirect targets. `RelayState` is observed data. The allowlist of permitted targets is expected data. Redirecting to whatever the message says turns a successful login into an open redirect. See [[40-SP-Configuration]] for the configuration guidance.

## 9. Failure handling and audit records

Every failure must end in rejection with no session. The response to the browser should be generic. The server log should contain the error codes, a reason, a correlation identifier, the assertion ID, the issuer, and the source address. Do not log the full assertion or the base64 field. Those are replay assets and may contain personal data.

Audit records are useful for two purposes. An operator uses them to repair a broken federation. An investigator uses them to find an attack. The distinction affects retention: operational logs may be short-lived, while security audit records follow a longer policy. Keep the fields needed for both, but do not duplicate full message content into either.

Track metrics separately for each failure family. A spike in signature failures suggests a key or certificate problem. A spike in replay rejections suggests captured messages in circulation. A spike in correlation failures suggests injected responses. A spike in time failures suggests clock drift. Treating all failures as one number hides these distinctions.

## 10. Testing the sequence in the lab

The negative test matrix in [[Signed-Assertion-Validation-Lab]] is organised around this sequence. Each test changes one property of a valid response and confirms rejection with no session. Run the baseline first; if it fails, repair the environment before drawing conclusions. Then run tests in the order of the sequence, so the first failure is easy to attribute.

After each test, inspect the SP session store. A rejected response must not leave a pending request entry consumed, except where the test is specifically about correlation. A rejected response must not create a session cookie. A rejected response must not insert an identifier into the replay cache, because an invalid message should not poison the cache against a later legitimate retry.

Finish by restoring the baseline and confirming a clean login. A lab that ends in a broken state teaches the wrong lesson. Record the outcomes with field names and error families, not full messages.


## 11. A short checklist for reviewers

When reviewing an SP implementation, ask these questions in order. Is strict mode enabled? Is the IdP certificate taken from trusted metadata rather than the message? Are both message and assertion signatures required where the IdP can provide them? Does the verifier hand the exact signed node to the application? Are issuer, audience, destination, recipient, time, and request correlation all checked on the consumed assertion? Is there an atomic consumed-ID check before session creation? Is RelayState restricted to an allowlist? Are failures logged privately with a correlation identifier and shown generically to the user?

If any answer is no, the implementation is incomplete. The checks are not alternatives. A strong signature does not compensate for a missing audience check, and a correct audience does not compensate for a missing replay check.

## 12. Why the sequence belongs in documentation

Teams change. A configuration that was correct when the federation was built drifts as people edit settings and copy examples. A written validation sequence gives reviewers a stable reference. Keep it in the runbook with the expected values and the location of each control. Link it to the negative test lab so a reviewer can verify a claim by running a case rather than reading code.

The sequence also helps during an incident. When a suspicious response appears, an investigator can walk through the same stages and ask which ones the SP completed successfully. That narrows the question from "was the login valid?" to "did the replay check see an existing identifier?" Specific questions get specific answers.

## 13. Final statement

Validation is a chain, and the chain is only as strong as its weakest link. The required checks are signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. Add subject confirmation, required attributes, and single use before creating a session. Never accept an assertion that fails any of them. Use a maintained library for the cryptographic and protocol work, and keep the application responsible for state, policy, and logging.


## 14. Final reminder about required checks

State the required set plainly one more time: signature, issuer, audience, destination, time conditions, and InResponseTo where applicable. Add subject confirmation, required attributes, and single use before session creation. Never accept an assertion without them. If a partner cannot satisfy one of these checks, the correct answer is to change the partner's configuration, not to weaken the SP. A federation built on exceptions is a federation where no one knows what is validated.

A closing observation about automation. The validation sequence is too long to repeat reliably by hand, which is why a maintained toolkit exists. The application's job is to configure the toolkit correctly and to add the stateful controls the toolkit cannot own. Trying to replace the toolkit with a hand-written sequence invites subtle errors in canonicalization, reference resolution, and condition comparison. Automate the sequence, test it with negative cases, and keep the written checklist as a review aid rather than an implementation.


## 15. Closing note on scope

This sequence describes web browser SSO with a bearer assertion. Other SAML profiles, such as artifact binding or enhanced client and proxy, move messages differently and may add steps. The core requirements do not change: authenticate the source, confirm the intended audience and destination, enforce the time window, correlate the response to a request where the profile defines one, and prevent reuse. Read the relevant profile specification before implementing an unfamiliar flow. Do not assume that a working browser SSO implementation covers every SAML use case.
## References

- [OASIS SAML 2.0 Profiles](http://docs.oasis-open.org/security/saml/v2.0/saml-profiles-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](http://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [OWASP SAML-related guidance](https://cheatsheetseries.owasp.org/) — OWASP. Accessed 2026-11-27.
- [OASIS SAML 2.0 Approved Errata](http://docs.oasis-open.org/security/saml/v2.0/sstc-saml-approved-errata-2.0.html) — OASIS. 1 May 2012. Accessed 2026-11-27.
