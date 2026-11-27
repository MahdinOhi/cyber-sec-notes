---
title: Biometric Authentication
module: Identity and Access Management
category: Methods
difficulty: Intermediate
tags:
  - mfa
  - biometrics
  - webauthn
  - presentation-attack-detection
  - privacy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Biometric Authentication

> [!info]+ Key idea
>
> A biometric characteristic is not an authenticator by itself. NIST SP 800-63-4 permits biometrics only as an activation factor inside multi-factor authentication with a physical authenticator, and requires an alternative non-biometric option.

## Introduction

Biometrics is the automated recognition of people from biological or behavioural characteristics. Common modalities include fingerprints, face, iris, voice, keystroke patterns, and gait. The appeal is obvious: the user carries the characteristic everywhere and does not need to remember a secret.

The security reality is more limited. A biometric comparison is probabilistic, not deterministic. It produces a false match rate, shortened to FMR, and a false non-match rate, shortened to FNMR. A characteristic is not a secret: facial images appear online, latent fingerprints can be lifted from surfaces, and voice can be recorded. Unlike a password, a compromised biometric cannot be rotated.

NIST SP 800-63B therefore restricts biometrics sharply. A biometric characteristic SHALL only be used as part of multi-factor authentication with a physical authenticator. The biometric SHALL be presented and compared for each authentication operation. An alternative non-biometric option SHALL always be provided. Biometric data SHALL be treated and secured as sensitive personal information.

This note explains the terminology, accuracy requirements, presentation attack detection, injection attacks, storage rules, and implementation patterns. [[10-Hardware-Security-Keys]] and [[24-WebAuthn-Architecture]] in the Authentication domain show how local user verification appears in practice.

## Terminology and Core Concepts

A biometric sample is the raw measurement from a sensor, such as a fingerprint image or a face capture. A biometric template is a derived representation used for comparison. A comparison produces a score that is measured against a threshold.

FMR is the probability that an impostor comparison is incorrectly declared a match. FNMR is the probability that a genuine comparison is incorrectly declared a non-match. Lowering the threshold reduces FNMR but increases FMR. NIST requires systems to emphasise a low FMR, because false non-matches can be resolved by repeating the measurement while false matches grant access to the wrong person.

Presentation attack detection, shortened to PAD, is the ability to distinguish a live characteristic from an artificial presentation such as a photograph, a mask, or a replayed voice. ISO/IEC 30107 defines the related terms. Impostor attack presentation accept rate, shortened to IAPAR, measures how often an attack presentation is accepted.

Injection attack detection concerns digital injection of biometric data into the system, for example by a compromised camera or a virtual camera driver. This is distinct from presenting a physical fake to a sensor.

Local comparison happens on the user's device. Central comparison happens at a server. NIST prefers local comparison because central stores create larger targets and greater privacy risk.

## NIST Requirements in Detail

SP 800-63B sets specific normative limits. These are requirements, not suggestions.

Biometrics SHALL only be used with a physical authenticator. The biometric characteristic SHALL be presented and compared for every authentication operation. An alternative non-biometric option SHALL always be available.

The biometric system SHALL operate with an FMR of one in ten thousand or better for all demographic groups. Demographic categories SHALL include sex and skin tone when they affect performance. The FNMR SHOULD be less than five percent. Performance SHALL be tested under ISO/IEC 19795-1 conditions with a conformant zero-effort impostor.

PAD SHALL be implemented for facial recognition and SHOULD be implemented for iris and fingerprint. Voice-based biometric comparison SHALL NOT be used. The deployment SHOULD demonstrate an IAPAR below 0.07, with testing following ISO/IEC 30107-3.

Failure limits are strict. The system SHALL allow no more than five consecutive failed authentication attempts, or ten if PAD is implemented and meets the requirements. After that limit it SHALL impose a delay of at least 30 seconds before each subsequent attempt, with an overall limit of 50 consecutive failures, or 100 with qualifying PAD. After the overall limit it SHALL disable biometric authentication and offer another factor.

Presentation of a biometric for authenticator activation SHALL be a separate operation from unlocking the host device, although the same activation factor may be reused. Agencies may relax this for managed devices with short inactivity timeouts and conformant biometric systems.

Biometric samples and derived data SHALL be erased immediately after adaptation or research processing, and a time limit for adaptation SHALL be enforced. If comparison is central, the sensor SHALL be authenticated before capture, an authenticated protected channel SHALL carry all biometric information, and appropriate encryption and access controls SHALL apply.

> [!important]+ Local is preferred
>
> NIST states that biometric comparison SHOULD be performed locally because central verifiers present greater opportunities for attack at scale. WebAuthn platform authenticators follow this model: the device verifies the user and sets the user verified flag.

## Architecture of Biometric MFA

A conforming design treats the biometric as an activation factor for a physical authenticator. The device holds a key. The biometric unlocks local use of that key. The verifier never receives the biometric sample.

```mermaid
flowchart TD
  U["User presents biometric to sensor"] --> S["Local sensor captures sample"]
  S --> P["PAD and comparison against local template"]
  P --> OK["Match and intent confirmed"]
  OK --> K["Device unlocks private key"]
  K --> C["Key signs verifier challenge"]
  C --> V["Verifier validates signature and user verified flag"]
  V --> A["Session created"]
  P --> BAD["Failure counted with delay and lockout"]
  X["Server stores no biometric sample"] --> V
```

The diagram shows the trust boundary. The verifier sees a signature and a flag, not a fingerprint or face image. This is the correct pattern for most applications.

## Modalities and Their Properties

Fingerprint readers are common in laptops and phones. They offer good accuracy and small templates. Latent prints can be lifted, so PAD matters.

Face recognition is convenient on phones. It has been the focus of mask and photo attacks, so NIST requires PAD for facial recognition. Demographic performance differences require careful testing.

Iris recognition has strong accuracy and can work at a distance. High-resolution images can be captured without consent in some settings, and PAD is recommended.

Voice is explicitly prohibited by NIST for biometric authentication in this context. Voice can be recorded and synthesised, and the channel often carries the authentication conversation itself.

Behavioural modalities such as keystroke dynamics and gait are useful as risk signals but are weak as deterministic factors. Treat them as indicators that trigger step-up, not as proof of possession.

## Storage and Privacy

Never store raw biometric samples in an application database. If a platform stores templates, they belong in a hardware-protected area such as a secure enclave, with access limited to the local comparison process.

Template protection schemes can make templates non-invertible and revocable. NIST notes that their availability is limited. Do not assume a template is safe just because it is not a photograph.

Collect the minimum data needed, explain the purpose, and define retention. Biometric data is sensitive personal information. A central biometric store increases both security and privacy risk. Provide a non-biometric alternative so users who cannot or will not use biometrics are not excluded.

Audit logs should record that user verification occurred, not the biometric score or template. A score can leak information about the user and can be used to track them across systems.

## Threat Analysis

Presentation attacks use a fake finger, a photo, a mask, or a replayed sample. PAD and liveness detection mitigate them. NIST requires facial PAD and recommends it for iris and fingerprint.

Injection attacks bypass the sensor by feeding data directly to the comparison pipeline. Mitigations include authenticated sensors, signed metadata, attestation, and runtime interrogation of the endpoint.

Template theft is serious because the characteristic cannot be rotated. Hardware isolation and template protection reduce the risk. A central store should be avoided.

Coercion is a limitation. An attacker who forces a user to unlock a device obtains a biometric match. Authentication intent may still be absent, which is why NIST requires an explicit action such as a button press when passive capture is used.

Demographic bias can produce unequal false non-match rates. Test across relevant groups and document results. NIST requires the FMR threshold to hold for all demographic groups considered.

## Comparison with Other Methods

| Property | Biometric activation | PIN activation | Password | Hardware key touch |
|---|---|---|---|---|
| Category | Inherence | Knowledge | Knowledge | Presence plus possession |
| Revocable | No | Yes | Yes | Key can be revoked |
| Secret observable | Yes | No | No | Not applicable |
| Central storage of secret | No | No | Hash only | Public key only |
| NIST status | Only with physical authenticator | Allowed activation secret | Allowed with limits | Preferred for intent |

## Implementation Pattern

Applications should not process biometric data directly. Use WebAuthn with user verification and let the platform perform the biometric comparison. The verifier inspects the user verified flag and validates the assertion.

The following snippet extends the validation in [[05-Phishing-Resistance]]. It is illustrative and `NOT_TESTED`.

```python
from webauthn import verify_authentication_response

def verify_with_user_verification(response, challenge, public_key,
                                  sign_count, rp_id, origin):
    result = verify_authentication_response(
        response=response,
        expected_challenge=challenge,
        expected_rp_id=rp_id,
        expected_origin=origin,
        credential_public_key=public_key,
        credential_current_sign_count=sign_count,
        require_user_verification=True,
    )
    return result.user_verified, result.new_sign_count
```

Explanation: `require_user_verification=True` forces the platform to perform local user verification, which may be a biometric or a PIN. The application receives a Boolean flag and a sign count. It never sees a biometric sample. Expected output is a tuple containing a Boolean and an integer.

Error handling: deny authentication when user verification fails. Do not silently fall back to user presence only. Security considerations: require HTTPS, bind the credential to the correct user, and log the verification outcome without biometric data. Limitations: the platform decides which local method satisfies verification. If policy requires a specific modality, the application cannot enforce it through this API alone. Testing should assert that a response without the user verified flag is rejected.

## Operational Guidance

Provide a non-biometric option at every step where biometrics are offered. Document how users can disable biometric verification on a device. Maintain a help desk process for users whose biometric fails repeatedly.

Test accuracy before deployment with the actual sensors and demographic groups in scope. Request vendor evidence for FMR, FNMR, and PAD performance. Do not rely on marketing claims.

Monitor failure rates by device model. A spike may indicate a sensor problem or an attack. Apply the NIST failure limits in the authenticator or platform.

## Common Mistakes

Treating a face match as a standalone factor is the most serious mistake. NIST forbids it.

Centralising biometric templates increases risk and violates the preference for local comparison.

Using voice biometrics ignores an explicit NIST prohibition.

Omitting an alternative excludes users and violates policy.

Logging biometric scores creates a privacy problem and enables cross-system tracking.

Assuming liveness detection is infallible leads to overconfidence. PAD reduces but does not eliminate presentation attacks.

## Historical Background

Fingerprint comparison has been used for identification for more than a century, and automated systems appeared in the 1960s. Face, iris, and voice systems followed as sensors and machine learning improved. Early deployments often treated a biometric match as sufficient proof of identity. Security research and privacy concerns changed that view.

NIST SP 800-63B revision 3 introduced strict limits on biometrics. The 2025 revision keeps and sharpens them. The current guideline requires a physical authenticator, an alternative method, demographic testing, and presentation attack detection for face recognition. It prohibits voice comparison. These rules reflect a decade of evidence that biometrics are useful locally but weak as central secrets.

The WebAuthn model embodies the modern approach. The platform verifies the user locally with a biometric or PIN, then signs a challenge with a key bound to the relying party. The service receives a flag, not a biometric. That separation preserves the usability benefit while avoiding central storage.

## STRIDE Threat Analysis

Spoofing threats include presentation attacks and injection. PAD, authenticated sensors, and attestation mitigate them. Channel binding through WebAuthn prevents relay of the resulting assertion.

Tampering threats include modification of templates and false flags from a compromised client. Hardware isolation and attestation limit these.

Repudiation threats arise because a user can claim coercion or a false match. Logs should record the user verified flag and device attestation, not a score.

Information disclosure threats include central template stores and biometric data in logs. Keep comparison local and erase samples after use.

Denial of service threats include repeated failed matches. Enforce the NIST failure and delay limits.

Elevation of privilege threats include using a biometric without a physical authenticator. Enforce the multi-factor requirement at the verifier.

## Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` uses face verification to unlock a platform authenticator, then signs a WebAuthn assertion for a web application. The server sees the user verified flag and a valid signature. No face image leaves the device. This is a conforming design.

Scenario two: A service asks `grace.hopper@example.test` to upload a selfie for each login and compares it centrally. There is no physical authenticator and no alternative. The design violates NIST requirements and creates a high-value biometric store. The remedy is to move comparison to the device and use WebAuthn.

Scenario three: `alan.turing@example.test` fails fingerprint matching repeatedly. The platform locks biometric verification after the configured limit and offers a PIN. The user authenticates with the PIN and a device-bound key. The alternative prevents a lockout.

## Presentation Attack Detection in Practice

PAD methods vary by modality. Face systems may use depth sensing, infrared imaging, or challenge-response motions. Fingerprint systems may measure skin properties or blood flow. Iris systems may detect pupil response to light.

No PAD method is perfect. Attackers use high-resolution displays, printed masks, and crafted fingers. Testing under ISO/IEC 30107-3 gives a measurable IAPAR. NIST suggests a target below 0.07 for deployments and requires facial PAD.

Injection attacks are harder than physical presentations because the attacker controls the data path. A virtual camera or a compromised driver can feed a synthetic stream. Mitigations include signed sensor metadata, device attestation, and runtime checks that the sensor is known.

The system should treat PAD as one control among several. Requiring a physical authenticator and a key signature means that a successful presentation attack still needs the device key.

## Standards and Testing Detail

ISO/IEC 19795-1 defines how to report biometric performance. Testing must use representative data and a zero-effort impostor condition for the FMR requirement. Demographic analysis must include sex and skin tone where relevant to the modality.

ISO/IEC 30107-1 provides the PAD framework and 30107-3 specifies testing. NIST references both. An organisation should require vendor evidence generated under these standards rather than accepting internal marketing numbers.

Threshold configuration is a fixed design decision. NIST states that the system SHALL be configured with a fixed threshold and that it is not feasible to change the threshold for each demographic. That means the threshold must be chosen to meet the FMR requirement for all groups simultaneously, which may raise FNMR for some groups. The alternative non-biometric option is essential in that case.

## Ethical and Legal Considerations

Biometric data is sensitive personal information. Many jurisdictions regulate its collection and use. Obtain consent where required, document purpose and retention, and allow users to choose a non-biometric path.

Accessibility is a practical and ethical concern. Some users cannot provide a usable fingerprint or face image because of disability, injury, or cultural reasons. A mandatory biometric without an alternative excludes them.

Bias is a measurable risk. A system that meets an aggregate FMR but fails for a specific demographic group does not satisfy NIST. Publish test results and monitor field performance.

Function creep is another concern. Data collected for authentication should not be repurposed for surveillance or analytics. NIST requires measures such as notice and consent when attributes are used beyond identity services.

## Common Misconceptions

Some teams believe biometrics are stronger than passwords because they cannot be forgotten. They are not secrets and cannot be rotated, which makes them weaker in some ways.

Others believe liveness detection makes presentation attacks impossible. It reduces success rates but does not eliminate them.

Some assume a biometric match proves intent. Passive face capture does not. An explicit action is required.

Finally, some assume storing templates centrally is necessary for multi-device use. Platform authenticators and sync fabrics offer alternatives, with their own exportability trade-offs.

## Modality Quick Reference and Checklist

| Modality | NIST status | PAD requirement | Notes |
|---|---|---|---|
| Fingerprint | Allowed as activation factor | SHOULD | Latent prints can be lifted |
| Face | Allowed as activation factor | SHALL | Demographic testing is critical |
| Iris | Allowed as activation factor | SHOULD | High-resolution capture risk |
| Voice | SHALL NOT be used | Not applicable | Explicitly prohibited |
| Behavioural | Risk signal only | Not applicable | Not a deterministic factor |

A deployment checklist should confirm the following. A physical authenticator is paired with the biometric. An alternative non-biometric method exists. Comparison happens locally where practical. No sample or score enters application logs. FMR and FNMR evidence covers relevant demographics. PAD evidence follows ISO/IEC 30107. Failure and delay limits are enforced. Samples are erased after use.

## Advanced Biometric Engineering

A biometric system is a statistical decision system. The sensor produces a measurement, a feature extractor produces a template, and a matcher produces a score. A threshold converts the score into a decision. Every component can fail. Sensor noise produces false non-matches. Poor feature separation produces false matches. A compromised pipeline produces forged scores.

NIST requires the FMR threshold to hold for all demographic groups considered, including sex and skin tone where they affect performance. This is a demanding requirement. A system that achieves a strong aggregate FMR but fails for one group does not comply. Test with representative data and publish the results internally.

The threshold is fixed at configuration time. NIST states that changing the threshold for each demographic is not feasible. Designers must therefore choose a threshold that meets the FMR requirement across groups and accept the resulting FNMR. The alternative non-biometric method is what keeps users from being locked out.

### Presentation Attack Detection in Depth

Presentation attacks vary by modality. A face system may be attacked with a printed photo, a display replay, a mask, or a deepfake video. A fingerprint system may be attacked with a lifted print cast into a mould. An iris system may be attacked with a high-resolution image and a contact lens.

PAD methods look for signs of liveness. Depth sensing and infrared imaging help with faces. Skin conductivity and blood flow help with fingerprints. Pupil response helps with iris. None is perfect. ISO/IEC 30107-3 defines how to test, and NIST suggests an IAPAR below 0.07 for deployments requiring PAD.

Injection attacks are more dangerous than physical presentations because they bypass the sensor. A virtual camera driver or a compromised application can feed a synthetic stream directly into the matcher. Mitigations include sensor authentication, signed metadata, attestation, and runtime interrogation of the endpoint. NIST recommends that verifiers determine the integrity of the sensor and its endpoint where possible.

### Privacy Architecture

Biometric data is sensitive personal information. Collect the smallest sample that supports the modality. Process it locally where possible. Erase samples immediately after comparison or adaptation. Never use a biometric sample for analytics or identity correlation across services.

Template protection schemes attempt to make templates non-invertible and revocable. NIST notes that available solutions are limited. Do not assume a template is safe because it is not a photograph. A stolen template can enable a presentation attack or a linkage attack.

Users must have a choice. A mandatory biometric excludes people with injuries, disabilities, or cultural objections. Provide a PIN or another method. Explain what data is collected, where it is processed, and how long it is retained.

### Testing and Validation Programme

Build a test matrix before deployment. Include genuine attempts across demographic groups, zero-effort impostor attempts, physical presentation attacks, and digital injection attempts. Record FMR, FNMR, and IAPAR with confidence intervals. Test the actual sensors and firmware that will be deployed.

Monitor field performance after launch. A rising FNMR may indicate sensor ageing or a firmware change. A rising FMR may indicate an attack. Apply the NIST failure limits: no more than five consecutive failures, or ten with qualifying PAD, then a delay of at least 30 seconds, with an overall limit of 50 or 100.

Log only the fact of user verification. Do not log a score, a sample, or a template. A score can reveal information about an individual and can be used to track them across systems.

### Case Study with Synthetic Identities

A lab organisation enables face verification on managed laptops. The vendor reports an aggregate FMR of one in one hundred thousand. The lab tests across skin tones and finds that one group has a FMR of one in three thousand. The system therefore fails the NIST requirement. The organisation lowers the acceptance threshold regionally, keeps a PIN alternative, and documents the result. This shows why aggregate metrics are not enough.

## Summary

Biometrics provide an activation factor, not an independent authenticator. NIST requires a paired physical authenticator, per-operation comparison, an alternative non-biometric option, strict accuracy thresholds, presentation attack detection, failure limits, and careful handling of samples. Prefer local comparison so the verifier sees only a signature and a user verified flag. Never store raw samples in application data stores. Continue with [[10-Hardware-Security-Keys]], [[05-Phishing-Resistance]], and [[04-Authentication-Assurance-Levels]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [ISO/IEC 30107-1, Biometric presentation attack detection — Part 1: Framework](https://www.iso.org/standard/74572.html) — ISO/IEC. Accessed 2026-11-27.
- [ISO/IEC 19795-1, Biometric performance testing and reporting — Part 1: Principles and framework](https://www.iso.org/standard/53231.html) — ISO/IEC. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
