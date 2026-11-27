---
title: Identity Proofing and Assurance
module: Identity and Access Management
category: Identity Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-fundamentals
  - proofing
  - assurance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://pages.nist.gov/800-63-4/
  - https://pages.nist.gov/800-63-4/sp800-63a.html
---

# Identity Proofing and Assurance

> [!info]+ Key idea
>
> Identity proofing is the process of collecting and verifying information about an entity so the organization can trust the identity it creates. Assurance describes how confident the organization can be that the identity really represents that entity.

## Introduction

Creating an identity is not enough. The organization must have reasonable confidence that the identity belongs to the right person or thing. A bank that opens an account without checking who the applicant is exposes itself and its customers to fraud. A system that accepts a self-asserted administrator identity is equally weak.

Identity proofing answers the question "how do we know this is who they claim to be" at the moment the identity is created. Assurance answers "how much confidence do we have" in that determination. This note explains the proofing process, the NIST assurance model, and how proofing connects to authentication. Related notes include [[01-Digital-Identity]], [[05-Identity-Attributes]], and [[18-Account-Creation-and-Verification]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or identity documents in notes or scripts.

## What Identity Proofing Is

NIST Special Publication 800-63-4 defines identity proofing as the process of collecting and verifying information about a person to a specified level of assurance. The process resolves a claimed identity to a real-world entity. It happens before or during enrollment, and it is distinct from authentication.

Proofing and authentication are often confused.

- Proofing establishes the identity at enrollment. It asks "are you really this person."
- Authentication verifies a returning entity at sign-in. It asks "do you still control this identity."

A strong authentication system cannot repair weak proofing. If an attacker enrolls a false identity, the attacker can authenticate perfectly well as that false identity.

## Levels of Assurance

NIST SP 800-63-4, published in July 2025, defines three identity assurance levels, abbreviated IAL.

- IAL1 requires no verification of identity. The claim is accepted as supplied. This is suitable for low-risk activities such as reading public content.
- IAL2 requires evidence to verify the identity. This can be remote or in person. It is suitable for many civilian government and commercial services.
- IAL3 requires in-person verification with a trained representative and strongly validated evidence. It is for high-risk services.

The publication also defines authenticator assurance levels (AAL) for authentication and federated assurance levels (FAL) for federation. Assurance components are chosen based on the risk of the transaction. Higher assurance costs more and adds friction, so organizations should select the lowest level that adequately manages risk.

> [!note]+ Version awareness
>
> NIST SP 800-63-4 is the current publication as of the date of this note, dated July 2025. Older material referencing SP 800-63-3 revision 3 or earlier should be treated as superseded.

## The Proofing Process

A typical remote proofing flow follows these steps.

1. The applicant supplies claimed attributes, such as name, address, and date of birth.
2. The applicant supplies evidence, such as an identity document. The system checks that the document is authentic and belongs to the applicant. A photograph comparison may be used.
3. The applicant supplies additional evidence, such as a knowledge-based verification or a financial account reference.
4. The system resolves the evidence against authoritative data sources.
5. The system determines the assurance level achieved.
6. The identity is created and a credential is bound to it.
7. The system records the proofing result in an audit trail.

In-person proofing adds a trained representative who inspects physical documents. This supports IAL3.

### Evidence Types

Evidence falls into categories.

- Known evidence, such as a document issued by a source the organization already trusts.
- Digital evidence, such as a government-issued digital identity.
- Physical evidence, such as a passport or driver's license inspected in person.

Stronger evidence and more independent sources raise the assurance level.

### Binding the Credential

After proofing, the credential must be bound to the identity. Binding means that enrollment proves the applicant controls the credential. For a passkey, registration proves possession of the private key. For a certificate, the enrollment ceremony proves possession of the private key. WebAuthn Level 3 registration uses `navigator.credentials.create()` and binds a public key to the user account.

## A Mermaid Diagram of the Proofing Flow

The diagram shows a remote proofing flow.

```mermaid
flowchart TD
    A["Applicant claims identity"] --> B["Collect evidence"]
    B --> C["Verify evidence against authoritative source"]
    C --> D{"Evidence sufficient"}
    D -->|No| E["Reject or request more evidence"]
    D -->|Yes| F["Determine assurance level"]
    F --> G["Create identity record"]
    G --> H["Bind credential during enrollment"]
    H --> I["Record proofing result"]
```

The decision point checks whether the evidence meets the required level. A failed check does not create an identity. The final record of the proofing result supports later audit and investigation.

## Assurance in Federation

When identity moves across organizations, assurance must travel with it. A relying party needs to know the assurance level at which the identity was proofed and authenticated. SAML and OpenID Connect can carry assurance information in attributes or claims. The relying party decides whether the asserted level is acceptable for its transaction.

An important rule is that an identity provider at one assurance level cannot claim a higher level than it achieved. The relying party must validate the assertion, including signature, issuer, audience, destination, time conditions, and InResponseTo where applicable, before trusting the assurance claim.

## Security Analysis

### Assets

Assets include claimed attributes, evidence, the enrolled credential, and proofing records.

### Threats

- False identity enrollment using fabricated or stolen documents.
- Synthetic identity fraud, where invented attributes are combined with real data.
- Evidence tampering.
- Enrollment hijack, where an attacker binds their credential to a victim's identity.
- Replay of an enrollment ceremony.

### Trust Boundaries

The boundary between the applicant and the enrollment service is high risk. The service cannot assume the applicant is honest. Every piece of evidence must be verified against an independent source. The binding step must prove control of the credential in the same session.

### Mitigations

- Select an assurance level appropriate to the risk.
- Verify evidence against authoritative sources.
- Use phishing-resistant credential binding with WebAuthn where possible.
- Record proofing results and retain them according to policy.
- Require step-up proofing for high-risk changes, such as credential replacement.

### Residual Risk

No proofing method is perfect. Sophisticated attackers can defeat many checks. Defense in depth combines proofing with authentication controls, monitoring, and recovery procedures.

## Practical Example: Recording an Assurance Decision in Python

This example computes an assurance level from verified evidence using synthetic data.

### Purpose

To show how evidence verification maps to an assurance decision.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Evidence:
    kind: str
    verified_against_source: bool
    in_person: bool

def assurance_level(evidence: list) -> str:
    verified = [e for e in evidence if e.verified_against_source]
    if any(e.in_person for e in verified) and len(verified) >= 2:
        return "IAL3"
    if len(verified) >= 1:
        return "IAL2"
    return "IAL1"

passport = Evidence("passport", True, True)
utility_bill = Evidence("utility_bill", True, False)
print(assurance_level([passport, utility_bill]))
print(assurance_level([]))
```

### Explanation

The dataclass models a piece of evidence and whether it was verified and inspected in person. The function returns an assurance level based on the count and type of verified evidence. This is illustrative, not a full NIST implementation.

### Execution and Expected Output Format

Run with `python proofing.py`. Illustrative output:

```text
IAL3
IAL1
```

### Error Handling

Reject an enrollment with no verified evidence when the system requires IAL2 or higher.

### Security Considerations

Never store copies of identity documents in notes. Store only a reference to the proofing result.

### Limitations

The example simplifies the NIST model. Real proofing has detailed evidence rules and scoring. Do not use this function as a production proofing engine.

### Testing

Assert that one verified remote evidence returns IAL2 and that no evidence returns IAL1.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Treating authentication as a substitute for proofing.
- Accepting self-asserted attributes for high-assurance transactions.
- Claiming an assurance level higher than the evidence supports.
- Reusing enrollment evidence without re-verification.
- Failing to bind the credential during proofing.

## Summary

Identity proofing establishes confidence that an identity represents the real entity at enrollment. NIST SP 800-63-4 defines identity assurance levels IAL1 through IAL3, with higher levels requiring stronger evidence and more rigorous verification. Proofing is distinct from authentication and cannot be replaced by it. Assurance must be preserved when identity is federated. Choosing the right level balances risk, cost, and user friction.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-63A: Enrollment and Identity Proofing](https://pages.nist.gov/800-63-4/sp800-63a.html) — NIST. July 2025. Accessed 2026-11-27.
- [W3C WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OASIS SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf) — OASIS. Accessed 2026-11-27.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. July 2025. Accessed 2026-11-27.
