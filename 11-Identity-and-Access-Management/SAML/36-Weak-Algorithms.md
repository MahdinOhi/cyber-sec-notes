---
title: Weak Algorithms in SAML
module: Identity and Access Management
category: SAML
difficulty: Advanced
tags:
  - saml
  - xml-signature
  - sha-1
  - cryptography
  - downgrade
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Weak Algorithms in SAML

> [!info]+ Key idea
>
> A SAML signature is only as strong as the algorithms and key sizes behind it. SHA-1 and MD5 signatures must be rejected, weak keys must be replaced, and the service provider must choose the allowed algorithms itself rather than trusting the algorithm named in an attacker's message.

## 1. Introduction: a valid signature can still be weak

Signature verification answers a narrow question: does this signature match this content under this algorithm and key? It does not answer whether the algorithm is safe. An attacker who can make a verifier accept SHA-1 or MD5 can attack the hash rather than the key. An attacker who can change the declared algorithm in a message may be able to downgrade a strong verifier to a weak path.

SAML inherits its algorithms from XML Signature and XML Encryption. Those standards support a range of options, including old ones kept for compatibility. A deployment that accepts whatever the message declares inherits all of that history. A secure deployment pins the algorithms it accepts, uses modern keys, and rejects deprecated choices.

> [!warning]+ Never let the message choose your security level
>
> The `SignatureMethod` and `DigestMethod` elements are data supplied by the signer. Treat them as claims to validate against an allowlist, not as instructions. See [[28-Signature-Validation-Errors]] for the wider error model.

The lab uses synthetic identities and a local IdP as in [[38-Local-IdP-SP-Setup]].

## 2. The algorithms in an XML signature

A typical enveloped signature declares two algorithm identifiers.

```xml
<ds:SignedInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
  <ds:CanonicalizationMethod
      Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
  <ds:SignatureMethod
      Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" />
  <ds:Reference URI="#_assert_lab01">
    <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256" />
    <ds:DigestValue>...</ds:DigestValue>
  </ds:Reference>
</ds:SignedInfo>
```

The `SignatureMethod` covers how the signature over `<ds:SignedInfo>` is computed. The `DigestMethod` covers how the referenced content is hashed. Both matter. A strong signature over a weak digest still permits collision attacks on the content.

Common identifiers are:

| Purpose | Algorithm | Identifier |
|---|---|---|
| Signature | RSA-SHA1 | `http://www.w3.org/2000/09/xmldsig#rsa-sha1` |
| Signature | RSA-SHA256 | `http://www.w3.org/2001/04/xmldsig-more#rsa-sha256` |
| Signature | RSA-SHA384 | `http://www.w3.org/2001/04/xmldsig-more#rsa-sha384` |
| Signature | RSA-SHA512 | `http://www.w3.org/2001/04/xmldsig-more#rsa-sha512` |
| Digest | SHA-1 | `http://www.w3.org/2000/09/xmldsig#sha1` |
| Digest | SHA-256 | `http://www.w3.org/2001/04/xmlenc#sha256` |
| Digest | SHA-512 | `http://www.w3.org/2001/04/xmlenc#sha512` |
| Canonicalization | Exclusive C14N | `http://www.w3.org/2001/10/xml-exc-c14n#` |

The python3-saml toolkit uses RSA-SHA256 and SHA-256 by default from version 1.13.0. Its configuration lists these and stronger options, and also lists legacy options for compatibility. The presence of an option in a library does not make it safe.

## 3. Why SHA-1 and MD5 are unacceptable

A cryptographic hash must resist collisions: two different inputs must not produce the same output. SHA-1 no longer meets that property. Public research demonstrated chosen-prefix collisions, where an attacker prepares two different documents with the same SHA-1 digest. For digital signatures this is decisive, because an attacker can obtain a signature on a harmless document and transfer it to a different one with the same digest.

NIST has deprecated SHA-1 for digital signatures. MD5 is worse: collisions have been practical for many years. DSA with SHA-1 is also legacy. Any SAML response signed with these algorithms must be rejected.

> [!note]+ Collision versus preimage
>
> A collision attack finds two inputs with the same hash. A preimage attack finds an input for a given hash. SHA-1 collisions are practical; preimage attacks are not. Signatures depend on collision resistance, so a practical collision breaks the signature use case even though the hash is not fully broken.

## 4. The downgrade problem

An algorithm downgrade occurs when an attacker causes both parties to use a weaker algorithm than they support. In SAML the attacker may edit the `SignatureMethod` in a captured message or send a fresh message declaring SHA-1. Two conditions are required for the attack to work:

1. The verifier accepts the algorithm named in the message.
2. The verifier does not enforce its own minimum.

A correct verifier treats the declared algorithm as a claim. It compares the identifier with a configured allowlist and rejects the message if the value is absent or disallowed. It does not sign or verify anything until that check passes. The W3C XML Signature Best Practices document makes the broader point that applications must check what is signed and control which URI references and transforms are acceptable.

```mermaid
flowchart TD
  A["Attacker captures signed response"] --> B["Changes SignatureMethod to rsa-sha1"]
  B --> C["Adjusts signature accordingly"]
  C --> D["SP reads declared algorithm"]
  D --> E{"Algorithm in allowlist?"}
  E -->|No| F["Reject"]
  E -->|Yes| G["Verify with that algorithm"]
  G --> H["Session created"]
  F --> I["No session"]
```

The decision at E is the control. A verifier with no allowlist follows the path to H.

## 5. Key strength

Algorithm choice and key size are separate. RSA-SHA256 with a 512-bit RSA key is still weak. Use at least 2048-bit RSA, prefer 3072 bits for long-lived signing keys, or use elliptic curve keys with a well-supported curve such as P-256. Replace keys that are too short. The certificate management note covers generation and rotation; see [[33-Certificate-Management]].

Key lifetime matters as well. A key that signs for years gives an attacker more time and more captured material. Rotate on a defined schedule and immediately on suspicion of compromise. During rotation, accept both old and new certificates but only with strong algorithms.

## 6. Transforms and canonicalization

XML Signature allows transforms such as XPath, XSLT, base64 decoding, and canonicalization. Weak algorithm hygiene includes accepting transforms that are unnecessary for SAML:

- XSLT transforms can execute expensive or side-effecting operations. W3C best practice recommends avoiding them or enabling them only for trusted sources with user-defined extensions disabled.
- XPath transforms can select unexpected nodes and cause denial of service. Prefer a whitelist of simple transforms.
- Canonicalization must use a supported, well-defined method such as exclusive canonicalization. Inconsistent canonicalization can break digest verification and is a common source of interoperability problems.

For SAML web browser SSO, a reference should use a same-document ID reference and the enveloped-signature plus canonicalization transforms in that order. Anything else should be rejected unless a documented exception exists. See [[27-XML-Signature-Wrapping]] for how transform flexibility enables structural attacks.

## 7. Implementation

### 7.1 Configure the toolkit

The python3-saml advanced settings contain explicit algorithm choices and a switch to reject deprecated algorithms.

```json
{
  "strict": true,
  "security": {
    "signatureAlgorithm": "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
    "digestAlgorithm": "http://www.w3.org/2001/04/xmlenc#sha256",
    "rejectDeprecatedAlgorithm": true,
    "wantAssertionsSigned": true,
    "wantMessagesSigned": true
  }
}
```

Purpose: pin modern signing and digest algorithms and reject deprecated ones. Prerequisites: the IdP must sign with matching algorithms. Explanation: `signatureAlgorithm` and `digestAlgorithm` set what the SP uses when it signs requests and what it expects. `rejectDeprecatedAlgorithm` causes the toolkit to raise an error for a message signed with a deprecated algorithm. Expected output: a SHA-1 response is rejected with an error. Error handling: fix the IdP configuration; do not disable the switch. Security considerations: keep strict mode enabled; do not add legacy algorithms to the allowlist. Limitations: illustrative configuration, `NOT_TESTED` here. Testing: reconfigure a lab IdP to sign with SHA-1 and confirm rejection.

### 7.2 Application-level allowlist

Defence in depth means checking the declared algorithm before the toolkit processes the signature. The following function uses the official namespace URIs and rejects anything outside a small allowlist.

```python
from lxml import etree

DS = "http://www.w3.org/2000/09/xmldsig#"
ALLOWED_SIGNATURE = {
    "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256",
    "http://www.w3.org/2001/04/xmldsig-more#rsa-sha384",
    "http://www.w3.org/2001/04/xmldsig-more#rsa-sha512",
}
ALLOWED_DIGEST = {
    "http://www.w3.org/2001/04/xmlenc#sha256",
    "http://www.w3.org/2001/04/xmlenc#sha512",
}


def check_algorithms(root: etree._Element) -> None:
    """Reject SAML signatures that declare weak algorithms."""
    methods = root.findall(f".//{{{DS}}}SignatureMethod")
    digests = root.findall(f".//{{{DS}}}DigestMethod")
    if not methods or not digests:
        raise ValueError("Signature or digest method missing")
    for node in methods + digests:
        alg = node.get("Algorithm")
        if alg not in ALLOWED_SIGNATURE and alg not in ALLOWED_DIGEST:
            raise ValueError("Unsupported algorithm: " + str(alg))
```

Purpose: reject weak algorithm identifiers before cryptographic processing. Prerequisites: a safely parsed document from [[34-XML-Parser-Security]]. Explanation: `findall` uses the XML Signature namespace, not a prefix. The allowlists contain only SHA-2 family identifiers. Expected output: a SHA-256 signature passes; a SHA-1 signature raises `ValueError`. Error handling: treat a missing method as a rejection. Security considerations: this check is not a substitute for toolkit validation; it narrows the input the toolkit will see. Limitations: illustrative, `NOT_TESTED` in this environment. Testing: modify the algorithm URI in a captured lab response and confirm rejection.

Note that this check must not be used to perform the signature verification itself. Cryptographic operations belong in a maintained library. The check only enforces policy.

## 8. Detection and monitoring

Log the signature and digest algorithm identifiers for every response accepted. A response that declares a deprecated algorithm should produce a rejection and an alert. A sudden change in the identifier from an IdP may indicate a configuration change at the partner or an attempt to test your defences.

Include the following in the monitoring plan:

- Rejections caused by deprecated algorithms.
- Rejections caused by unexpected transforms.
- Certificate fingerprints paired with algorithm identifiers, to detect a key change accompanied by a downgrade.
- Library versions, so advisories can be matched to deployments.

## 9. Security analysis

### 9.1 Assets and trust boundaries

The asset is the integrity of the identity assertion. The trust boundary includes the algorithm declarations in the message, which are attacker-controlled. A verifier that treats them as trusted configuration has moved part of its security boundary into the attacker's hands.

### 9.2 Threats and mitigations

| Threat | Mechanism | Mitigation |
|---|---|---|
| SHA-1 collision | Signature transferred between documents | Reject SHA-1 signatures and digests |
| MD5 collision | Same with weaker hash | Reject MD5 |
| Algorithm downgrade | Message declares weak method | Allowlist verified locally |
| Weak RSA key | Short key with strong hash | Minimum key size, rotation |
| Transform abuse | XSLT or XPath in reference | Whitelist transforms, reject XSLT |
| Stale library | Old toolkit accepts legacy algorithms | Patch and track advisories |

### 9.3 Residual risk

Strong algorithms cannot protect a stolen private key or a faulty signature implementation. Algorithm policy is one layer alongside certificate management, parser hardening, and structural validation. XML Signature flexibility means new attack variants appear; keeping a maintained library patched is a permanent requirement.

## 10. Common mistakes and misconceptions

- Assuming that a signature that verifies is safe regardless of the algorithm.
- Checking only `SignatureMethod` and ignoring `DigestMethod`.
- Adding SHA-1 to the allowlist "temporarily" for a legacy IdP and never removing it.
- Using a short RSA key because the certificate validates.
- Treating canonicalization as a formatting detail rather than part of the signed bytes.
- Allowing XSLT transforms because a partner's toolkit emits them by default.
- Believing that disabling `rejectDeprecatedAlgorithm` fixes a signature failure. It removes a control and hides the real problem.

## 11. Relation to other validation topics

- [[19-XML-Signature]] explains the signature structure.
- [[33-Certificate-Management]] covers key generation and rotation.
- [[28-Signature-Validation-Errors]] covers failures reported by the verifier.
- [[27-XML-Signature-Wrapping]] covers structural attacks that use transforms.
- [[34-XML-Parser-Security]] covers transform and parser hardening.
- [[37-SAML-Assertion-Validation-Steps]] places the algorithm check in the sequence.

## 12. Summary

Pin the algorithms the SP accepts and reject everything else. SHA-1 and MD5 signatures and digests are unsafe and must be refused. Use modern SHA-2 identifiers, strong RSA or elliptic curve keys, exclusive canonicalization, and a short whitelist of transforms. Enable `rejectDeprecatedAlgorithm`, add an application-level allowlist for defence in depth, and log algorithm identifiers so downgrade attempts are visible. Strong algorithms are necessary but not sufficient; keep certificate and parser controls in place.


## 10. How deprecation reaches a running federation

Algorithm weakness rarely appears as a sudden break. It arrives through defaults. An IdP is upgraded, and its new release still supports SHA-1 for compatibility with an old partner. A toolkit is copied from an example written years ago, and the example enables a legacy option. A partner requests SHA-1 because their system cannot be changed quickly. Over time, the weak option becomes the norm.

Track the algorithm identifiers actually observed in production, not just the configured values. A log line with the `SignatureMethod` and `DigestMethod` for each accepted response gives a baseline. Any new identifier is a change that should be reviewed. This is especially important in a federation with many partners, where one partner's configuration change can affect everyone indirectly.

When a partner must use a weak algorithm, isolate the exception. Use a separate SP instance or a separate trusted entry with an explicit expiry date, and document who approved it. Do not add the weak algorithm to a global allowlist. An exception with a date and an owner tends to get fixed; a global setting tends to persist.

Upgrade libraries partly for algorithm reasons. The python3-saml project changed its defaults to SHA-256 and RSA-SHA256 in version 1.13.0 and added `rejectDeprecatedAlgorithm`. An older installation may not only accept weak algorithms; it may actively prefer them. Track the version of every SAML library in the deployment and compare it against current advisories.

## 11. Worked downgrade test

The lab baseline uses RSA-SHA256. Copy a captured response and change the `SignatureMethod` identifier to the RSA-SHA1 URI. Do not recompute the signature. Post the modified message to the SP. The toolkit should reject it for a deprecated algorithm or for a signature mismatch, depending on which check runs first. Either rejection is acceptable. Confirm no session is created.

Now reconfigure the lab IdP to sign with SHA-1 and generate a genuinely valid SHA-1 response. Post it. With `rejectDeprecatedAlgorithm` enabled, the SP must reject it even though the signature is valid. This is the important test: it proves the policy is enforced on genuine signatures, not only on malformed ones. Disable the flag temporarily in the lab and confirm the response is then accepted, which demonstrates exactly what the control contributes. Restore the flag immediately.

Repeat the exercise for the digest method. Change `DigestMethod` to the SHA-1 URI in a copy of a response. The application-level allowlist in section 7.2 should reject it. Confirm that checking both methods matters; a verifier that checks only the signature method would miss a weak digest. See [[Signed-Assertion-Validation-Lab]] for the full matrix.

## 12. Algorithm policy as code

Write the algorithm allowlist in configuration, not as scattered conditions in application code. One list for signature methods and one for digest methods is enough for most SAML deployments. Add a comment naming the specification that defines the identifiers and the date of the last review.

Include canonicalization methods in the policy. Exclusive canonicalization is the common choice for SAML. Accepting arbitrary canonicalization methods increases the chance of a mismatch between signer and verifier, and some methods have subtle behaviour with namespaces. Keep the list short.

Include transforms in the same policy document. For SAML web browser SSO, allow the enveloped-signature transform and canonicalization only. Reject XSLT, XPath, and external references. The W3C best practices document explains why XPath expressions can silently select nothing and why XSLT can run expensive or side-effecting code.

Review the policy when a partner reports an interoperability problem. The correct response is to understand which identifier the partner uses and why, not to add it to the allowlist by default. Most interoperability problems are configuration errors at the IdP. Solving them at the IdP keeps the SP policy strong.

## 13. Key size and algorithm lifetime

A strong hash with a weak key is still weak. Record the key size of every signing certificate in the inventory from [[33-Certificate-Management]]. Replace keys below the organisational minimum. RSA keys of 2048 bits are a common floor; 3072 bits gives more margin for long-lived keys. Elliptic curve keys need a well-supported curve and a library that handles them correctly.

Algorithm lifetime is shorter than key lifetime. A key pair may be valid for two years, but the algorithm policy may change in six months because of new research or a new standard. Plan for algorithm agility: keep identifiers in configuration, keep libraries patched, and test that a change to the allowlist behaves as expected in the lab before applying it in production.

Monitor standards updates from NIST and the W3C. NIST publications describe the transition away from SHA-1 for digital signatures, and the W3C XML Security working group publishes best practices for signature implementations. Recheck these sources when the deployment is reviewed, rather than relying on memory. Record the date of the review in the policy document.


## 14. Interoperating with legacy partners safely

A legacy IdP may sign with SHA-1 because its vendor has not shipped an update. The temptation is to enable SHA-1 globally. A safer approach isolates the exception. Create a dedicated trust entry for that IdP with an explicit algorithm exception, an owner, and an expiry date. Keep the global policy strict. Route that IdP to a separate SP instance if the toolkit cannot scope the exception to a single partner.

Tell the partner the exact identifier that is rejected and what identifier is expected. Include the algorithm URI from a captured response, because product documentation often uses different names for the same algorithm. A precise report gets a precise fix faster than a statement that signatures fail.

Plan the exit from the exception at the moment it is approved. Set a review date, record who owns the upgrade at the partner, and add a reminder. An exception without an exit date becomes permanent. Track the number of active exceptions as a metric; the target is zero.

## 15. Review checklist for algorithm policy

1. Confirm `rejectDeprecatedAlgorithm` is enabled everywhere.
2. Confirm the signature and digest allowlists contain only SHA-2 family identifiers.
3. Confirm the canonicalization and transform allowlists are minimal.
4. Confirm every signing certificate meets the minimum key size.
5. Confirm library versions are current against Advisories.
6. Confirm logs record the observed algorithm identifiers.
7. Confirm any exception has an owner and an expiry date.
8. Confirm the lab negative tests for SHA-1 still pass.

Run the checklist after each upgrade and each federation change. Algorithm policy is not a one-time setup; it is a standing control that depends on standards, libraries, and partners. Keeping the review short makes it repeatable.

## 16. Summary of the downgrade threat

A downgrade attack works when the verifier treats the algorithm identifier in the message as a decision rather than a claim. The attacker does not break cryptography; they ask the verifier to use a weaker mode. The defence is equally simple: hold the allowlist locally, compare the declared identifier against it before any cryptographic operation, and reject on mismatch. Combine this with modern key sizes, minimal transforms, patched libraries, and monitoring of observed identifiers. Strong algorithms only help when the SP insists on them.

## 17. Closing reminder

Algorithm identifiers in a message are claims, not instructions. Keep the accepted set local, small, and documented. Reject anything outside it before performing cryptography. Combine that policy with modern keys, patched libraries, minimal transforms, and recorded observations. Weak algorithms are a classic downgrade path because they let an attacker aim at the oldest link in the chain rather than the strongest one.

A final recommendation for documentation: record the full algorithm URI in every test result, not a friendly name. Different libraries and products use different labels for the same algorithm, and a misunderstanding can leave a weak option enabled. The URI is unambiguous and appears directly in the XML, so it is the safest reference in a review note.

When comparing library defaults across versions, note the version and date. The python3-saml project changed its defaults in version 1.13.0 and added `rejectDeprecatedAlgorithm`; an installation predating that change behaves differently from a current one. A review that says "the toolkit uses SHA-256" without a version may be wrong for a particular deployment. Precise records prevent that mistake.

## 18. Linking algorithm policy to incident response

When an incident involves a suspicious assertion, the algorithm identifier is one of the first facts to record. A weak identifier may indicate a downgrade attempt, while a normal identifier with an unexpected issuer points elsewhere. Include the identifier, the certificate fingerprint, and the assertion ID in the incident record. These three values let an investigator determine whether the message was signed by the expected key under the expected policy.

Keep the policy document next to the incident runbook. An analyst responding under pressure should be able to answer whether a given identifier was allowed without searching through application code. The answer should be a short list with a version and a date. This is another reason to keep algorithm choices in configuration rather than scattered through validation functions.
## References

- [W3C XML Signature Syntax and Processing Version 1.1](https://www.w3.org/TR/xmldsig-core1/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [W3C XML Signature Best Practices](https://www.w3.org/TR/xmldsig-bestpractices/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [OASIS SAML 2.0 Security and Privacy Considerations](http://docs.oasis-open.org/security/saml/v2.0/saml-sec-consider-2.0-os.pdf) — OASIS. 1 March 2005. Accessed 2026-11-27.
- [python3-saml toolkit](https://github.com/SAML-Toolkits/python3-saml) — SAML-Toolkits. Accessed 2026-11-27.
- [NIST SP 800-131A, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1, cryptographic key management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — NIST. Accessed 2026-11-27.
- [W3C XML Encryption Syntax and Processing Version 1.1](https://www.w3.org/TR/xmlenc-core1/) — W3C. 11 April 2013. Accessed 2026-11-27.
- [MITRE CWE-327: Use of a Broken or Risky Cryptographic Algorithm](https://cwe.mitre.org/data/definitions/327.html) — MITRE. Accessed 2026-11-27.
