---
title: Authentication Assurance Levels
module: Identity and Access Management
category: Fundamentals
difficulty: Intermediate
tags:
  - mfa
  - nist-800-63
  - assurance
  - aal
  - compliance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authentication Assurance Levels

> [!info]+ Key idea
>
> An authentication assurance level describes how much confidence a transaction provides that the claimant controls the bound authenticators. NIST SP 800-63-4 defines three levels; higher levels require stronger factors, replay resistance, phishing resistance, and shorter session timeouts.

## Introduction

A system can ask for MFA in many ways. Some combinations stop a leaked password. Others stop a real-time phishing proxy. A binary label such as "MFA enabled" hides this difference. Assurance levels give teams a shared vocabulary for the strength of an authentication transaction.

NIST Special Publication 800-63B, part of the SP 800-63-4 revision published in 2025, defines three authentication assurance levels, shortened to AAL. AAL1 provides basic confidence. AAL2 provides high confidence. AAL3 provides very high confidence. The levels describe transactions, not products. A hardware key can participate in an AAL2 transaction or an AAL3 transaction, depending on how the verifier uses it.

This note explains each level in detail, using the normative requirements in SP 800-63B. It also explains how to choose a level, how to represent it in a session, and how the choice affects recovery and implementation. Read [[01-MFA-Fundamentals]] first, then [[05-Phishing-Resistance]] for the mechanisms behind the higher levels.

> [!note]+ Terminology note
>
> NIST uses SHALL for a requirement, SHOULD for a recommendation, and MAY for a permitted option. This note preserves that distinction. A recommendation is not a requirement.

## What an Assurance Level Measures

An AAL categorises the strength of an authentication transaction. Stronger authentication requires an attacker to have better capabilities and spend more resources to subvert the process. The concept covers the whole transaction: the authenticators, the protocol, the channels, the verifier, and the session that follows.

Three properties appear repeatedly in the requirements.

Replay resistance means that recording and replaying a previous authentication message cannot produce a successful login. Nonces and challenges provide freshness. OTP authenticators, cryptographic authenticators, and lookup secrets are replay resistant. Passwords are not, because the same output is presented every time. See [[18-OTP-Replay-Prevention]].

Phishing resistance means that the protocol prevents disclosure of secrets and valid authenticator outputs to an impostor verifier without relying on the claimant's vigilance. Authenticators that require manual entry of an output cannot be phishing-resistant. WebAuthn and client-authenticated TLS can be. See [[05-Phishing-Resistance]].

Authentication intent means that the claimant responds explicitly to each authentication or reauthentication request. Intent limits silent use by malware on the endpoint. A button press on a security key demonstrates intent. A passive biometric capture may not.

A fourth property, key exportability, separates AAL2 from AAL3 for cryptographic authenticators. An exportable key can be copied to a sync fabric and used from several devices. A non-exportable key stays in hardware. NIST prohibits syncable authenticators at AAL3 because they violate non-exportability.

## Summary Table

The following table collects the non-normative summary from SP 800-63B. It is a map, not a substitute for the normative sections.

| Requirement | AAL1 | AAL2 | AAL3 |
|---|---|---|---|
| Factors | One or more | Two distinct factors | Two distinct factors |
| Replay resistance | Not required | Required | Required |
| Phishing resistance | Not required | Option must be offered | Required |
| Authentication intent | Not required | Recommended | Required |
| Key exportability | Permitted | Permitted | Prohibited |
| Approved cryptography | Required | Required | Required |
| FIPS 140 validation for federal verifiers | Level 1 | Level 1 | Level 1 or higher |
| Overall reauthentication timeout | 30 days recommended | 24 hours recommended | 12 hours maximum |
| Inactivity timeout | Not required | 1 hour recommended | 15 minutes recommended |

## AAL1 in Detail

AAL1 provides basic confidence that the claimant controls an authenticator bound to the subscriber account. It allows single-factor authentication using a wide range of technologies. Verifiers should make MFA options available and encourage their use.

Permitted authenticator types at AAL1 include passwords, lookup secrets, out-of-band devices, single-factor OTP, multi-factor OTP, single-factor cryptographic authentication, and multi-factor cryptographic authentication. In other words, every authenticator type can be used at AAL1.

The technical requirements are lighter than the higher levels. Authenticators shall use approved cryptography, but implementation need not be validated under FIPS 140. Communication between claimant and verifier shall occur over an authenticated protected channel. For federal agencies, verifier cryptography shall be validated at FIPS 140 Level 1.

Reauthentication at AAL1 requires a definite overall timeout, which should be no more than 30 days. An inactivity timeout may be applied but is not required. These long windows suit low-risk services such as reading public information.

Common AAL1 deployments include a password-only login to a public forum, a single-factor OTP to a low-value application, and a single-factor passkey. None of these should protect personal information in a federal system. NIST states that federal agencies making personal information available online shall select at least AAL2.

> [!warning]+ AAL1 is not a synonym for weak
>
> A well-implemented single-factor cryptographic authenticator at AAL1 may be stronger than a poorly implemented password plus SMS at AAL2. The level describes the transaction requirements, which include policy and protocol properties.

## AAL2 in Detail

AAL2 provides high confidence that the claimant controls two distinct authenticators. Proof of possession and control of two distinct factors is required, using secure authentication protocols and approved cryptographic techniques.

The permitted combinations are specific. A verifier may use a multi-factor authenticator, such as a multi-factor out-of-band authenticator, a multi-factor OTP authenticator, or a multi-factor cryptographic authenticator. Alternatively, the verifier may combine two single-factor authenticators, but the combination shall include one physical authenticator, meaning something you have, together with either a password or a biometric comparison. The physical authenticator may be a lookup secret, an out-of-band device, a single-factor OTP device, or a single-factor cryptographic authenticator.

That rule explains why password plus TOTP qualifies: the TOTP generator is a physical authenticator and the password is the knowledge factor. It also explains why password plus security question does not qualify: neither is physical.

NIST imposes four extra requirements at AAL2. At least one authenticator shall be replay resistant. Communication shall occur over an authenticated protected channel. Verifiers shall offer at least one phishing-resistant authentication option. Federal agencies shall require their staff, contractors, and partners to use phishing-resistant authentication. Authentication intent should be demonstrated by at least one authenticator.

The phishing-resistant option is a requirement even for organisations that do not mandate it. A service may allow TOTP for most users, but it must also offer WebAuthn or another phishing-resistant method for users who choose it. This rule recognises that phishing is a significant threat.

Reauthentication at AAL2 has an overall timeout that should be no more than 24 hours and an inactivity timeout that should be no more than 1 hour. After inactivity but before the overall timeout, the verifier may allow reauthentication with a password or biometric comparison plus the session secret. That is a weaker path deliberately bounded by the still-valid session.

FIPS 140 requirements at AAL2 are Level 1 for verifiers operated by federal agencies and Level 1 overall for cryptographic authenticators procured by federal agencies. FIPS validation of OTP authenticators and verifiers is not required.

## AAL3 in Detail

AAL3 provides very high confidence. Authentication is based on proof of possession of a key through a public-key cryptographic protocol, together with an activation factor or a password. Two distinct factors are required.

The permitted combinations are narrow. A verifier may use a multi-factor cryptographic authenticator. Or it may use a single-factor cryptographic authenticator together with either a password or a biometric comparison. In both cases the cryptographic authenticator shall have a non-exportable private key and shall provide phishing resistance.

The requirements at AAL3 are strict. Authenticators shall use approved cryptography. Communication shall occur over an authenticated protected channel. The authentication protocol shall be replay resistant. All authentication and reauthentication processes shall demonstrate authentication intent from at least one authenticator. Cryptographic authenticators shall use public-key cryptography to protect authentication secrets from compromise of the verifier. Single-factor and multi-factor authenticators shall be validated at FIPS 140 Level 1 or higher overall. Verifier cryptography shall also be validated at Level 1 or higher. Hardware authenticators and verifiers should resist side-channel attacks such as timing and power analysis.

Syncable authenticators shall not be used at AAL3. The reason is direct: syncing means the private key is exportable, and AAL3 prohibits export. A passkey stored in a cloud sync fabric may be a good AAL2 authenticator, but it cannot carry an AAL3 transaction. Device-bound WebAuthn credentials with user verification can.

Reauthentication at AAL3 is stricter than at lower levels. The overall timeout shall be no more than 12 hours. The inactivity timeout should be no more than 15 minutes. Unlike AAL2, reauthentication requirements are the same as for initial authentication. A user cannot refresh an AAL3 session with just a password.

## Authenticator Types Across the Levels

Understanding which authenticator fits which level prevents design mistakes. The table below summarises the mapping. Details live in the method notes.

| Authenticator | AAL1 | AAL2 as sole method | AAL2 in combination | AAL3 |
|---|---|---|---|---|
| Password | Yes | No | Yes, with a physical factor | Only with a non-exportable cryptographic factor |
| Lookup or recovery code | Yes | No | Yes, as physical factor | No |
| SMS or voice out-of-band | Yes, restricted | No | Yes, restricted with alternatives | No |
| Software TOTP | Yes | No | Yes, as physical factor | No |
| Push approval without secret transfer | No longer acceptable | No | No | No |
| Push with secret transfer | Yes | No | Yes, as physical factor | No |
| Hardware security key | Yes | If multi-factor with verification | Yes | Yes, if non-exportable |
| Smart card with certificate | Yes | If multi-factor with PIN | Yes | Yes, if non-exportable |
| Synced passkey | Yes | If user verified | Yes | No, key is exportable |

The row for push approval reflects a 2025 change. SP 800-63B no longer accepts the older pattern that asks the claimant to compare secrets and approve on the secondary channel. It requires transfer of a secret between channels so that active participation is clear. See [[09-Push-Notification-MFA]] and [[20-MFA-Fatigue]].

The SMS and voice row reflects restricted status. The public switched telephone network is the only restricted authenticator listed at publication. Organisations that accept it must assess and accept the risk, offer a non-restricted alternative, give meaningful notice, and consider risk indicators such as SIM change or number porting. See [[06-SMS-and-Email-OTP]] and [[21-SIM-Swapping-and-OTP-Interception]].

## Choosing an Assurance Level

Selecting a level is a risk decision, not a technology preference. Work through the following questions.

What data does the service expose? Personal information in a federal system requires at least AAL2. Financial transactions, health records, and privileged administration normally justify AAL2 or AAL3.

Who is the adversary? A consumer service facing opportunistic credential stuffing can start at AAL2 with TOTP. A service facing targeted phishing should prefer a phishing-resistant option. A government system with sensitive data should require AAL3 for staff.

What is the recovery story? Recovery requirements grow with the level. At AAL2, recovery requires two codes obtained by different methods, or one code plus a bound single-factor authenticator, or repeated identity proofing. At AAL3 with high-level proofing, recovery may require a biometric comparison against the sample from attended proofing. A team that cannot operate a recovery process at the chosen level should not choose that level.

What is the session model? Higher levels imply shorter timeouts. AAL3 inactivity of 15 minutes may be impractical for a call centre. Plan session handling before choosing the level.

What does the ecosystem support? If users cannot obtain a non-exportable key, AAL3 is not achievable. Offer the strongest practical option and document the gap.

> [!important]+ Document the decision
>
> Record the chosen level, the threat rationale, the permitted authenticators, the recovery methods, and the timeout values. A decision that is not written down will be eroded by convenience changes.

## Representing Assurance in Code

An AAL value must live server-side and travel with the session. The following Python example is illustrative and `NOT_TESTED`. It defines a small policy model and a function that decides whether an action may proceed.

Purpose: compare session assurance and freshness with an action requirement.

Prerequisites: Python 3.11 or newer. Dependencies: none beyond the standard library.

```python
from dataclasses import dataclass
from enum import IntEnum
import time

class AAL(IntEnum):
    LEVEL1 = 1
    LEVEL2 = 2
    LEVEL3 = 3

@dataclass(frozen=True)
class Session:
    achieved_aal: AAL
    last_auth: float
    factors: tuple[str, ...]
    non_exportable_key: bool = False
    phishing_resistant: bool = False

@dataclass(frozen=True)
class Requirement:
    minimum_aal: AAL
    freshness_seconds: int
    requires_phishing_resistance: bool = False
    requires_non_exportable: bool = False

def may_proceed(session: Session, req: Requirement, now: float | None = None) -> bool:
    now = now or time.time()
    if session.achieved_aal < req.minimum_aal:
        return False
    if now - session.last_auth > req.freshness_seconds:
        return False
    if req.requires_phishing_resistance and not session.phishing_resistant:
        return False
    if req.requires_non_exportable and not session.non_exportable_key:
        return False
    return True

read_mail = Requirement(AAL.LEVEL1, 30 * 24 * 3600)
change_payment = Requirement(AAL.LEVEL2, 3600, requires_phishing_resistance=True)
grant_admin = Requirement(AAL.LEVEL3, 900, True, True)
```

Explanation: the `Session` record carries the achieved level, the timestamp, and the properties that matter for higher levels. Each `Requirement` names the minimum level and freshness window. The example requirements mirror the NIST timeout guidance: roughly 30 days at AAL1, 1 hour of inactivity at AAL2, and 15 minutes at AAL3.

Expected output format: `may_proceed` returns a Boolean. The three requirement objects are constants in policy code.

Error handling: reject a session with an unknown level. Treat a missing timestamp as a failure. Do not default to allowing the action when a field is absent.

Security considerations: the session object must be derived from server-side state. Never accept an AAL claim from a client cookie without a server record. Store the factors tuple as category names, not secret values.

Limitations: this model does not evaluate risk signals or enforce step-up orchestration. Combine it with [[03-Step-Up-and-Adaptive-Authentication]]. Testing should assert that an AAL1 session fails `change_payment`, that an AAL2 session without phishing resistance fails it, and that a phishing-resistant AAL2 session passes when fresh.

## Recovery by Assurance Level

NIST treats account recovery as a separate event with its own requirements. Recovery is often the weakest link because it bypasses the authenticators that define the level.

For accounts without identity proofing, recovery shall require a saved recovery code, an issued recovery code, or a recovery contact. For AAL2 accounts, the CSP shall require one of three options: two recovery codes obtained using different methods from the set of saved, issued, and recovery contact; one such code plus authentication with a bound single-factor authenticator; or repeated identity proofing when available. For AAL3 accounts proofed at IAL1 or IAL2, the AAL2 rules apply. For AAL3 accounts proofed at IAL3, a biometric comparison against the original attended-proofing sample is required.

Every recovery event shall cause a notification to the subscriber or designee. Saved recovery codes shall contain at least 64 bits from an approved random bit generator, be stored in hashed form, be throttled, and be invalidated after use with a new code issued. [[28-Recovery-Codes]] implements these rules.

## Choosing Between AAL2 and AAL3 in Practice

Most organisations target AAL2. It offers strong protection with TOTP, push with secret transfer, or synced passkeys, and it can be improved with a phishing-resistant option. AAL3 is reserved for high-value privileged access because it demands hardware-bound non-exportable keys, FIPS validation, intent, and short timeouts.

A common pattern is layered assurance. The ordinary session operates at AAL2. Administrative actions require AAL3 through a hardware key. This is step-up across assurance levels rather than simply requiring a second prompt. The policy example above expresses it with `grant_admin`.

Another pattern is to require phishing resistance at AAL2 for staff while allowing convenient methods for customers. NIST explicitly requires federal agencies to use phishing-resistant authentication for staff, contractors, and partners. Many private organisations adopt the same rule for administrators.

## Approved Cryptography and FIPS Validation

NIST uses the term approved cryptography to mean algorithms specified in a FIPS publication or a NIST recommendation. Approved algorithms include AES, SHA-2 and SHA-3, HMAC, and the digital signature algorithms described in FIPS 186. SP 800-131A Rev.2 gives the current minimum security strengths; 112 bits is the floor at the time of publication. A 160-bit TOTP key therefore meets the minimum, while a short numeric seed does not.

FIPS 140 validation is a separate concept. Validation applies to a cryptographic module, not to an algorithm description. At AAL1, federal verifiers need cryptography validated at Level 1, but authenticators need only use approved algorithms without module validation. At AAL2, both federal verifiers and procured cryptographic authenticators need Level 1 validation. At AAL3, authenticators need Level 1 or higher overall, verifiers need Level 1 or higher, and hardware should resist side-channel analysis.

This distinction explains why a software TOTP application can be used at AAL2 while a hardware authenticator at AAL3 must be validated. The OTP algorithm is approved, but FIPS validation of the authenticator is not required at AAL2. At AAL3 the stronger assurance comes from the module, the non-exportable key, and the protocol, not merely from the algorithm.

Organisations outside the federal sector are not automatically bound by these validation rules. Many adopt them as a procurement standard because they provide a measurable baseline. State the requirement in policy rather than assuming it.

## Mapping Common Deployments to Levels

The following examples show how real deployments map to levels. They use synthetic identities and illustrate reasoning, not certification.

Deployment one: a public documentation site with password-only accounts. No personal information is exposed. AAL1 is acceptable. The overall timeout may be long, and phishing resistance is not required.

Deployment two: a customer portal with account data, login by password plus software TOTP. Two distinct factors are present, and TOTP single-use enforcement supplies replay resistance. The deployment reaches AAL2 provided the verifier also offers a phishing-resistant option. If no such option exists, it falls short of the AAL2 verifier requirement.

Deployment three: a staff VPN using push approval without secret transfer. SP 800-63B no longer accepts that out-of-band pattern. Rework it to require transfer of a secret between channels, or move to a WebAuthn or certificate-based method.

Deployment four: an administrator console using device-bound WebAuthn credentials with user verification, a 12-hour overall timeout, and 15-minute inactivity timeout. The key is non-exportable, the protocol is phishing resistant and replay resistant, and user verification supplies intent. This can meet AAL3 if the authenticator and verifier cryptography satisfy the applicable validation requirements.

Deployment five: a service using synced passkeys for staff. The passkeys are phishing resistant and user verified, so AAL2 is achievable. AAL3 is not achievable because the key is exportable through the sync fabric.

## Restricted Authenticators and Policy Exceptions

At publication, SP 800-63B lists one restricted authenticator: use of the public switched telephone network for out-of-band authentication. Restricted does not mean forbidden. It means the organisation must assess, understand, and accept the risk, and acknowledge that the risk will likely grow.

The requirements are concrete. The organisation must offer at least one alternative authenticator that is not restricted and can reach the required AAL. It must give meaningful notice about the risks and the alternatives. It must consider risk indicators such as device swap, SIM change, and number porting before using the channel. It must ensure alternatives exist for users in areas with limited telephone coverage. Setting or changing the registered telephone number counts as binding a new authenticator and must follow the strong binding process.

Create a documented exception process for any other authenticator that cannot meet policy. Record the business reason, the compensating controls, the approver, the expiry date, and the subscriber notification. An exception without an expiry becomes a permanent weakness.

## Assurance Across Federation Boundaries

In a federated system, the identity provider performs authentication and the relying party consumes an assertion. The relying party cannot inspect the authenticators directly. It needs an assurance signal in the assertion so it can enforce its own policy.

OpenID Connect deployments often use the authentication context class reference, shortened to acr, to convey assurance. The relying party should validate that the value comes from the expected provider and that it meets the requirement for the action. Treat an unfamiliar or missing value as insufficient rather than as a reason to allow. [[27-ID-Token-Validation-Steps]] in the OpenID Connect domain describes validation steps for tokens.

SAML assertions can carry an authentication context with a declared class. Validate the issuer, audience, destination, time conditions, signature, and in-response-to value before trusting the context. The SAML domain note on assertion validation in `11-Identity-and-Access-Management/SAML/` develops this topic.

Federation adds a trust dependency. If the provider downgrades its process, every relying party is affected. Contractual and technical controls should require the provider to publish its assurance policy and notify changes.

## Operational Metrics and Audit

An assurance programme needs measurement. Track the distribution of sessions by achieved AAL, the number of sensitive actions denied for insufficient assurance, the use of each authenticator type, the recovery rate, and the rate of failed challenges. A sudden shift toward weaker authenticators may indicate a downgrade attack or a user experience problem.

Alert on security-relevant events: a new factor bound, a factor removed, a recovery completed, an exception granted, a policy change, and a spike in failed challenges. Keep the logs free of secrets. Recovery notifications are mandatory under NIST and should be sent through a channel distinct from the one being recovered where practical.

Review the policy at least annually and after any incident. Confirm that timeouts still match the table, that permitted authenticators remain supported, and that the phishing-resistant option is actually available. A requirement that exists only on paper is a common audit finding.

## Summary

Assurance levels translate authentication strength into a shared vocabulary. AAL1 allows one factor, AAL2 requires two distinct factors with replay resistance and a phishing-resistant option, and AAL3 adds public-key cryptography, non-exportable keys, phishing resistance, and intent. Each level has its own session timeouts and recovery rules. Choose a level from the data sensitivity and threat model, then document permitted authenticators and recovery methods. Represent the achieved level in server-side session state and enforce it at the verifier. Continue with [[05-Phishing-Resistance]] and [[10-Hardware-Security-Keys]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63A, Enrollment and Identity Proofing](https://pages.nist.gov/800-63-4/sp800-63a.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST SP 800-131A Revision 2, Transitioning the Use of Cryptographic Algorithms and Key Lengths](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) — NIST. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
