---
title: MFA Method Comparison
module: Identity and Access Management
category: Methods
difficulty: Intermediate
tags:
  - mfa
  - comparison
  - decision-framework
  - assurance
  - threat-model
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MFA Method Comparison

> [!info]+ Key idea
>
> No MFA method is best in every context. Compare methods by factor independence, replay resistance, phishing resistance, intent, secret storage, recovery, and operational cost, then match the result to the required assurance level.

## Introduction

Teams often choose an MFA method by asking which one is strongest. That question has no single answer. A hardware key is strongest against phishing but harder to recover. SMS is easy to reach but restricted by NIST and vulnerable to SIM swap. TOTP works offline but is relayable. Biometrics are convenient but cannot be rotated.

A better approach starts with the transaction. What is the required assurance level? What attacks are realistic? What devices do users have? What recovery process can the organisation actually operate? Then score each method against those requirements.

This note collects the comparison material for the whole MFA domain. It builds on the method notes [[06-SMS-and-Email-OTP]], [[07-TOTP]], [[08-HOTP]], [[09-Push-Notification-MFA]], [[10-Hardware-Security-Keys]], [[11-Smart-Cards-and-Certificate-MFA]], and [[12-Biometric-Authentication]]. It uses the assurance model in [[04-Authentication-Assurance-Levels]] and the independence rule in [[02-Factor-Independence]].

## Comparison Criteria

Use the following criteria consistently.

Factor independence asks whether one compromise event defeats both factors. A password plus TOTP in the same vault is correlated. A password plus a device-bound key is not. See [[02-Factor-Independence]].

Replay resistance asks whether recording and reusing an authenticator output works. OTP and cryptographic protocols can be replay resistant. Passwords are not.

Phishing resistance asks whether the protocol prevents disclosure of secrets to an impostor verifier without relying on user vigilance. Only public-key protocols with channel or name binding qualify. NIST requires an option at AAL2 and full support at AAL3. See [[05-Phishing-Resistance]].

Authentication intent asks whether the claimant must respond explicitly to each request. A touch or a typed code demonstrates intent. Passive biometric capture may not.

Secret storage asks where the long-lived secret lives. A symmetric key on the server is a high-value target. A public key is not. A non-exportable private key in hardware is the strongest option.

Recovery asks what happens when the factor is lost. Methods with easy recovery often have weak recovery, which attackers exploit. [[28-Recovery-Codes]] and [[24-Weak-Enrollment-and-Recovery]] cover this.

Operational cost includes enrollment support, device replacement, help desk load, and dependency on external providers.

## Master Comparison Table

| Method | Factors when combined with password | Replay resistant | Phishing resistant | Intent | Server-side secret | AAL2 | AAL3 |
|---|---|---|---|---|---|---|---|
| SMS or voice OTP | Two | Yes if single use | No | User types code | Hashed code, carrier dependency | Yes, restricted | No |
| Email OTP | Two | Yes if single use | No | User types code | Hashed code | Yes with caveats | No |
| Software TOTP | Two | Yes if single use | No | User types code | Encrypted symmetric key | Yes | No |
| HOTP token | Two | Yes if single use | No | User types code | Encrypted symmetric key | Yes | No |
| Push with secret transfer | Two | Yes if single use | No | User transfers value | Hashed challenge | Yes | No |
| Approval-only push | Not acceptable | Depends | No | Weak | Hashed challenge | No | No |
| Synced passkey with UV | Multi-factor cryptographic | Yes | Yes | Yes | Public key | Yes | No, exportable |
| Device-bound key with UV | Multi-factor cryptographic | Yes | Yes | Yes | Public key | Yes | Yes if validated |
| Smart card with PIN | Multi-factor cryptographic | Yes | Yes | Yes | Public key | Yes | Yes if validated |
| Biometric activation | Depends on paired authenticator | Depends | Depends | Requires explicit action | Template stays local | Only with physical authenticator | Only with non-exportable key |

## Threat Coverage Matrix

The following matrix shows which attacks each method stops. "Stops" means the attack fails without an additional error. "Reduces" means it raises effort but may still succeed. "No" means the attack is unaffected.

| Attack | Password only | SMS OTP | TOTP | Push with matching | Security key |
|---|---|---|---|---|---|
| Credential stuffing | No | Stops | Stops | Stops | Stops |
| Password spraying | No | Stops | Stops | Stops | Stops |
| Offline hash cracking | No | Stops | Stops | Stops | Stops |
| SIM swap | No | No | Stops | Reduces | Stops |
| Real-time phishing proxy | No | No | No | Reduces | Stops |
| MFA fatigue | No | Reduces | Stops | Reduces | Stops |
| Recovery abuse | No | Reduces | Reduces | Reduces | Reduces |
| Server database theft | No | Reduces | Reduces | Reduces | Stops |
| Lost device | No | Reduces | Reduces | Reduces | Reduces |
| Endpoint malware after login | No | No | No | No | No |

The last row is a reminder that MFA authenticates a session; it does not authorize every action inside it. Session protection, step-up, and authorization checks remain necessary.

## Selecting a Method by Scenario

Scenario one: a public forum with low-value accounts. AAL1 with a password may be acceptable, but offering TOTP is cheap. Choose TOTP for users who opt in. The recovery process can be simple because the impact of loss is low.

Scenario two: a customer portal holding personal information. AAL2 is appropriate. Password plus TOTP is a reasonable baseline. Offer WebAuthn as the phishing-resistant option required at AAL2. Provide recovery codes with hashing and throttling.

Scenario three: a staff environment facing targeted phishing. Require phishing-resistant authentication. Device-bound WebAuthn keys or smart cards are the right choice. Disable approval-only push.

Scenario four: an administrator console with signing authority. AAL3 is appropriate. Use device-bound non-exportable keys with user verification, FIPS validation where required, short timeouts, and a second key for backup.

Scenario five: users with limited phone access. PSTN is restricted and may not work everywhere. Provide TOTP or hardware keys. NIST requires alternatives for PSTN users.

## Decision Framework

Work through the following steps.

1. Write down the maximum AAL required by the data and role.
2. List the realistic attacks. Include phishing, SIM swap, recovery abuse, and endpoint compromise where relevant.
3. Check independence. Reject pairs that share a device, vault, or recovery path.
4. Check phishing resistance. If the threat model includes a live proxy, a manual-entry method is insufficient for high-value actions.
5. Check recovery. Choose a method whose recovery process the organisation can operate securely.
6. Check device availability. If users lack compatible devices, the method will fail in practice.
7. Document the choice and the residual risks.

> [!important]+ Offer more than one method
>
> A single method creates a single point of failure. Provide at least two factor options and make the stronger one available for privileged actions.

## Secret Storage Comparison

| Method | What the server stores | Protection needed | Impact of server breach |
|---|---|---|---|
| Password | Salted hash with work factor | Password hashing scheme and pepper | Offline guessing |
| SMS or email code | Short-lived hash | Expiry and throttle | Little, because codes expire |
| TOTP or HOTP | Encrypted symmetric key | Managed encryption key and access control | Attacker can generate codes |
| Push approval | Hashed challenge and device public key | Expiry and device key protection | Limited if device keys are used |
| WebAuthn | Public key and credential metadata | Integrity, not confidentiality | Cannot sign assertions |
| Smart card | Public key in certificate | CA integrity and revocation | Cannot sign without card |
| Biometric | Nothing in the application | Platform handles template locally | No biometric data to leak |

This table explains why public-key methods are preferred at high assurance. The verifier has nothing worth stealing that produces a valid authentication.

## Recovery Comparison

Every method needs a recovery story. The following table summarises the trade-offs.

| Method | Natural recovery path | Weakness |
|---|---|---|
| SMS | Replacement SIM or new number | Same channel that was compromised |
| Email | Password reset on mailbox | Mailbox may be single factor |
| TOTP | Re-enroll with a new device | Requires strong session or codes |
| HOTP | Replacement token | Key and counter must be re-bound |
| Push | Register a new device | New device binding is a privileged target |
| WebAuthn | Register a second key | Lost hardware may need purchase |
| Smart card | Reissue certificate | Requires identity proofing |

NIST recovery rules apply regardless of method. At AAL2, recovery requires two codes from different methods, or one code plus a bound single-factor authenticator, or repeated proofing. Every recovery event causes a notification. [[28-Recovery-Codes]] gives the implementation.

## Implementation Library Comparison

Use maintained libraries. The following table names common choices for Python-based services.

| Purpose | Library | Notes |
|---|---|---|
| TOTP and HOTP | `pyotp` | Generates keys, URIs, and codes |
| Django MFA devices | `django-otp` | Models, middleware, TOTP plugin |
| WebAuthn | Python `webauthn` package | Registration and assertion validation |
| Encryption at rest | `cryptography` Fernet or AES-GCM | Authenticated encryption |
| Recovery code hashing | `argon2-cffi` | Argon2id verifiers |
| QR generation | `qrcode` | Generates images from provisioning URIs |

Do not implement HMAC, TOTP, password hashing, or certificate validation from scratch in production examples.[[14-HMAC-and-Shared-Secrets]] explains HMAC for understanding, not for reimplementation.

## Common Selection Mistakes

Choosing by user familiarity alone leads to weak methods. SMS is familiar but restricted.

Counting steps instead of factors leads to false assurance. Two prompts with the same password are one factor.

Ignoring recovery leads to lockouts or bypasses. Design recovery before enrollment.

Assuming phishing resistance from a product name leads to bad validation. Origin and channel binding must be verified.

Deploying one method for all roles overspends on low-value accounts and underspends on privileged ones. Use layered assurance.

## Worked Scoring Example

A simple scoring exercise makes the framework concrete. Use weights that reflect the scenario, not a universal scale. For a staff portal facing targeted phishing, assign weight three to phishing resistance, two to replay resistance and independence, and one to usability. Score each method from zero to three on each criterion.

TOTP scores zero on phishing resistance, three on replay resistance when codes are consumed, and three on independence when the key is in a dedicated app. Its weighted total is nine. A device-bound key with user verification scores three on phishing resistance, three on replay resistance, and three on independence, for a total of eighteen. SMS scores zero on phishing resistance, three on replay resistance, and two on independence when the phone is dedicated, for a total of ten. The hardware key wins clearly under those weights.

For a public consumer service where support cost dominates, change the weights. Usability and recovery move to weight three. TOTP and SMS rise; hardware keys fall because of replacement cost. The correct method changes with the scenario, which is the point of the exercise.

Do not publish the score as an objective fact. Record the weights and the reasoning so the decision can be reviewed.

## Historical Evolution of Method Choice

Early MFA meant a hardware token or an SMS code. Tokens were expensive, and SMS was cheap. As phishing evolved, the industry moved to authenticator applications, then push approvals, then origin-bound credentials. Each shift responded to an attack that defeated the previous method.

The 2025 NIST revision captures the current state. It requires a phishing-resistant option at AAL2, removes approval-only out-of-band flows, and requires non-exportable keys at AAL3. It also recognises syncable authenticators as useful up to AAL2 while excluding them from AAL3. A comparison written in 2015 would look quite different.

This history suggests a practical rule. Revisit method choices at least annually. A method that was acceptable when chosen may no longer meet guidance.

## Cost and Usability Analysis

Cost is more than licence fees. Hardware keys require purchase, distribution, replacement, and inventory. Smart cards require a CA and card management system. Push requires provider contracts and mobile data. TOTP requires almost no infrastructure but generates support tickets for lost devices and clock drift.

Usability differs by action. Typing a six-digit code is familiar but slow. A touch on a key is fast but requires the key to be present. A biometric is fast but fails for some users. A synced passkey works across devices but raises exportability concerns.

Measure both in a pilot. Track enrollment completion, verification success rate, support ticket volume, and time to complete authentication. A method that fails in practice provides no assurance, however strong it looks on paper.

## Case Study: Migration from SMS

A lab organisation with 200 synthetic accounts begins with password plus SMS. Threat modelling shows that targeted phishing and SIM swap are realistic. The team sets a target of AAL2 with a phishing-resistant option available.

Phase one adds TOTP and WebAuthn enrollment without removing SMS. Users choose a second factor. Phase two requires WebAuthn for administrators and disables approval-only push. Phase three makes WebAuthn the default for all staff while keeping TOTP for users without compatible devices. SMS remains only as a documented restricted exception with notice and an alternative.

Throughout the migration, recovery codes are reissued with at least 64 bits of randomness and stored as Argon2id hashes. Every binding and recovery event produces a notification. Metrics show falling challenge rates and a small rise in support tickets during phase two. The migration succeeds because it preserves an alternative at every step.

## Common Misconceptions

Some teams rank methods by code length. Six versus eight digits matters for guessing, but it does not affect phishing resistance or secret storage.

Others believe WebAuthn removes the need for recovery. It increases the need, because a lost hardware key cannot be recovered by reading a code from an email.

Some assume smart cards are always better than keys. They add certificate lifecycle complexity and may be unnecessary where WebAuthn is available.

Finally, some treat a high assurance label as permanent. A downgrade in configuration, such as disabling origin checks, removes the property instantly.

## Quick Reference Decision Table

| Requirement | Preferred method | Acceptable alternative | Avoid |
|---|---|---|---|
| Basic protection for low-value accounts | TOTP | SMS with notice | Password alone |
| Personal information at AAL2 | Password plus TOTP, with WebAuthn option | Push with secret transfer | Approval-only push |
| Targeted phishing threat | Device-bound WebAuthn key | Smart card with PIN | Any manual-entry code |
| AAL3 privileged access | Non-exportable key with user verification | Validated smart card | Synced passkey, TOTP, SMS |
| No compatible user device | Hardware token | TOTP on a shared but dedicated device | SMS as the only option |
| Strong recovery needed | Two WebAuthn keys plus recovery codes | TOTP plus codes | Email-only reset |

## Verification Checklist for a Chosen Design

Before approving a method, answer these questions in writing. Does the pair use two distinct factor categories? Does one compromise event touch both secrets? Is at least one authenticator replay resistant? Is a phishing-resistant option available if the target is AAL2? Is phishing resistance required and verified if the target is AAL3? Where is each secret stored, and who can read it? What happens when the device is lost? What notifications are sent? Which library performs the cryptography? How will the design be tested?

A design that cannot answer all of these is not ready. Revisit the answers when a factor, provider, or protocol changes.

## Advanced Selection Methodology

Method selection is a risk decision that should be written down. Start with the asset. A public forum holds little value. A payment system holds money. A signing service holds authority to issue certificates. The asset determines the required assurance level before any method is discussed.

Next, identify the adversary. Opportunistic attackers use leaked passwords at scale. Targeted attackers build a profile and use live relay. Insiders abuse recovery workflows. Each adversary is stopped by a different control. A method that stops the first may fail against the second.

Then map the user population. Users may lack smartphones, have accessibility needs, work in areas with poor connectivity, or share devices. A method that assumes a modern phone everywhere will fail. NIST requires alternatives for restricted authenticators and biometrics for similar reasons.

Finally, assess operational capability. Can the organisation revoke credentials quickly? Can it operate a certificate authority? Can it ship hardware keys? Can it investigate recovery events? A method whose lifecycle cannot be operated will degrade into a paper policy.

### Weighted Scoring Worksheet

Use a small scoring worksheet with explicit weights. Score each method from zero to three for factor independence, replay resistance, phishing resistance, intent, ease of recovery, and operational cost. Multiply by weights that reflect the scenario. Record the result and the reasoning.

For a privileged administration scenario, weight phishing resistance and non-exportability at three, replay resistance and intent at two, and cost at one. A device-bound key with user verification scores highly. A synced passkey loses points on non-exportability. TOTP scores zero on phishing resistance.

For a consumer scenario, weight usability and recovery at three, cost at two, and phishing resistance at one. TOTP and synced passkeys rise. Hardware keys fall because of distribution cost. This is not an inconsistency; the scenarios have different risk profiles.

### Standards Mapping

NIST SP 800-63B sets the floor. AAL1 accepts single-factor authentication. AAL2 requires two distinct factors, replay resistance, and a phishing-resistant option. AAL3 requires public-key cryptography, non-exportable keys, phishing resistance, replay resistance, and intent.

RFC 4226 and RFC 6238 define HOTP and TOTP. WebAuthn Level 3 defines origin-bound public-key authentication. RFC 9700 describes current OAuth 2.0 security practice; sender-constrained tokens there solve a related but different problem after authorization.

Map each candidate method to these documents. A method that cannot be mapped should be treated as unverified. Do not accept a vendor claim of compliant MFA without knowing which requirement is meant.

### Lifecycle Comparison

The cost of a method is dominated by its lifecycle, not its login speed. TOTP needs device replacement guidance and secret storage. Push needs a provider contract and app management. Hardware keys need purchase, inventory, and revocation. Smart cards need a full PKI.

| Lifecycle task | TOTP | Push | Hardware key | Smart card |
|---|---|---|---|---|
| Enrollment support | Medium | Medium | High | High |
| Loss handling | Re-enroll | Re-register device | Revoke and reissue | Revoke and reissue |
| Secret storage | Encrypted key | Public key plus hash | Public key | Public key plus CA |
| Third-party dependency | None | Push provider | None | CA and OCSP |
| Recovery complexity | Medium | Medium | High | High |

### Case Study with Synthetic Identities

A lab service moves from SMS to a layered model. Ordinary users get TOTP. Staff get WebAuthn as an option. Administrators must use a device-bound key with user verification. Recovery codes are issued with at least 64 bits and stored as Argon2id hashes. Every binding and recovery event produces a notification. After six months, the team reviews telemetry and finds that most support tickets come from device replacement, not code verification. They invest in self-service credential management rather than lowering security requirements.

### Common Review Questions

Reviewers should ask whether the pair uses two distinct categories, whether one compromise event touches both secrets, whether replay is prevented, whether a phishing-resistant option exists, where each secret lives, what happens when a device is lost, and which library performs the cryptography. A design that cannot answer all of these is not ready.

## Summary

Compare MFA methods by independence, replay resistance, phishing resistance, intent, secret storage, recovery, and cost. Manual-entry methods reach AAL2 in combination but cannot be phishing resistant. Public-key methods with origin or channel binding stop relay and can reach AAL3 when keys are non-exportable. Choose from the threat model and required level, offer more than one method, and document residual risks. Continue with the OTP internals series beginning at [[14-HMAC-and-Shared-Secrets]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [NIST Special Publication 800-63-4, Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. 2025. Accessed 2026-11-27.
- [RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226) — IETF. Accessed 2026-11-27.
- [RFC 6238: TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
