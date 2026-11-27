---
title: Hardware Security Keys
module: Identity and Access Management
category: Methods
difficulty: Advanced
tags:
  - mfa
  - fido2
  - webauthn
  - security-key
  - phishing-resistance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Hardware Security Keys

> [!info]+ Key idea
>
> A hardware security key holds a private key in a protected element and signs challenges only for the relying party it was registered with. Origin binding and user presence make it phishing resistant and suitable for AAL3 when the key is non-exportable.

## Introduction

A hardware security key is a small device that performs public-key authentication. It connects by USB, near-field communication, or another interface. During registration it creates a key pair and gives the public key to the service. During login it signs a fresh challenge with the private key. The private key never leaves the device.

The FIDO2 project comprises two specifications. WebAuthn, now a W3C Recommendation at Level 3 dated 25 August 2026, defines the browser API and the relying party protocol. CTAP, the Client to Authenticator Protocol, defines how the browser or platform talks to an external authenticator. Together they let a service register and use a hardware key without a proprietary driver.

Hardware keys solve two problems at once. Public-key cryptography means the verifier stores only a public key, so a database breach does not give an attacker usable credentials. Origin binding means the authenticator refuses to sign for a site whose origin does not match the stored relying party identifier, so a phishing site gets nothing. NIST SP 800-63B requires phishing resistance and non-exportable keys at AAL3, which makes a hardware key the natural choice.

This note covers the architecture, ceremonies, key protection, flags, assurance fit, and operations. [[05-Phishing-Resistance]] explains the two recognised binding methods, and [[24-WebAuthn-Architecture]] in the Authentication domain gives the ceremony field detail.

## Architecture and Components

A hardware key system has four participants.

The authenticator is the hardware device. It generates keys in a secure element, stores them in an isolated execution environment, and performs signing after a user presence test. A non-exportable key cannot be read out or copied.

The client is the browser or platform. It implements WebAuthn, calls `navigator.credentials.create()` for registration and `navigator.credentials.get()` for authentication, and enforces origin checks before passing data to the authenticator.

The relying party is the service. It generates challenges, stores public keys and credential identifiers, and validates responses.

The CTAP channel connects the client to an external authenticator. It carries commands and responses over USB or NFC and is distinct from the network channel to the relying party.

```mermaid
flowchart TD
  R["Relying party generates challenge"] --> B["Browser checks origin and RP ID"]
  B --> C["CTAP command sent to security key"]
  C --> K["Key performs user presence test"]
  K --> S["Private key signs challenge and authenticator data"]
  S --> B
  B --> V["Relying party validates signature and flags"]
  V --> A["Session created"]
  X["Phishing site with different origin"] --> Y["Origin mismatch: no signature produced"]
```

The diagram shows why a relay fails. The attacker can copy a challenge from the real site, but the browser will not call the authenticator with the attacker's origin.

## Registration Ceremony

Registration creates the credential. The relying party generates a random challenge, sets a relying party identifier, and calls the browser API with user information and options. The authenticator creates a key pair, stores the private key with the RP ID and user handle, and returns a public key, a credential identifier, and attestation data.

The relying party then validates the response. It checks the challenge, the origin, the RP ID hash in the authenticator data, the signature over the attestation, and any user verification requirement. It stores the public key against the user account.

Registration is a privileged binding operation. Require an authenticated session at the required assurance level before allowing a new key to be added. Send a notification afterwards. An attacker who can register a key owns the account. [[25-TOTP-Enrollment-Flow]] gives the general enrollment discipline.

## Authentication Ceremony

Authentication proves possession of the private key. The relying party generates a fresh challenge and sends the allowed credential identifiers. The browser checks that the caller's origin matches the RP ID, then asks the authenticator to sign.

The authenticator performs a user presence test, often a touch. If user verification is requested, it also performs a local user verification such as a PIN or biometric. The response contains authenticator data and a signature.

The relying party validates the response against stored state. It must check all of the following.

1. The challenge equals the one generated for this attempt and has not been used.
2. The origin matches the expected origin for the RP ID.
3. The RP ID hash in the authenticator data equals the hash of the expected RP ID.
4. The signature verifies with the stored public key.
5. The user present flag is set when presence is required.
6. The user verified flag is set when user verification is required.
7. The signature counter increases when the authenticator supports it.
8. The credential belongs to the claimed user.
9. Backup eligible and backup state flags satisfy policy.

Skipping origin validation destroys phishing resistance. Skipping challenge validation allows replay. [[26-Origin-Binding-and-Challenge-Validation]] in the Authentication domain explains the fields.

## Key Protection and Non-Exportability

A non-exportable key is generated inside the authenticator and cannot be read out. It lives in an isolated execution environment protected by hardware. NIST requires non-exportable keys at AAL3 precisely because an exportable key can be copied from a sync fabric or a compromised endpoint.

Hardware protection is not absolute. Side-channel attacks such as timing and power analysis are possible against poorly designed devices. NIST recommends that hardware authenticators and verifiers at AAL3 resist relevant side-channel attacks. FIPS 140 validation at Level 1 or higher is required for authenticators at AAL3.

Firmware updates can change the security properties of a device. Maintain an inventory of approved models and track advisories. A model that loses its certification should be removed from the allowed list.

## User Presence, Verification, and Intent

User presence means the authenticator confirmed a physical interaction, usually a touch. It maps to the user present flag. It supports authentication intent because the key cannot be used silently.

User verification means the authenticator locally authenticated the user, usually with a PIN or biometric. It maps to the user verified flag. Without user verification the authenticator is a single-factor cryptographic device. With it, the authenticator can be treated as multi-factor.

NIST requires authentication intent at AAL3 and recommends it at AAL2. A touch satisfies intent. A biometric captured passively by a front-facing camera may not. When user verification uses a biometric, the sample should be processed locally and erased after use. [[12-Biometric-Authentication]] covers the limits.

A PIN on a security key is an activation secret, not a password sent to the verifier. It never leaves the device. Failed PIN attempts are counted locally and can lock the key.

## Attestation and Authenticator Policy

Attestation is signed information about the authenticator's provenance and capabilities. WebAuthn supports different attestation conveyance preferences. Direct attestation provides the full statement. None avoids collecting identifying data. Enterprise attestation supports managed fleets.

NIST requires attestations to be signed with a signature providing at least 112 bits of security strength. Federal enterprise verifiers should use attestation to verify authenticator characteristics. Public-facing services should avoid requiring attestation universally, because consumer devices often do not provide it and a strict requirement may push users toward weaker methods.

A practical policy accepts all standards-compliant keys for general use, requires user verification for privileged actions, and uses attestation when available to refine risk decisions. Record the authenticator model in the audit log if the data is available.

## Syncable Credentials and Backup Flags

Passkeys may be synced across devices through a cloud sync fabric. That is convenient, but it means the key is exportable. NIST prohibits syncable authenticators at AAL3 because export violates the non-exportability requirement. A synced passkey can still be a strong AAL2 authenticator.

WebAuthn Level 3 defines two relevant flags. Backup eligible indicates that a credential can be synced. Backup state indicates that it has been synced. A relying party may use these flags to restrict syncable credentials for privileged accounts. NIST advises agencies not to condition acceptance on backup state for public-facing applications because of user experience effects.

When a key is synced, the sync fabric must store only encrypted keys, protect access with multi-factor authentication, and allow the user to see where keys are stored. [[23-Passkeys]] in the Authentication domain covers the user-facing model.

## Assurance Fit

A device-bound key with user verification, touch intent, and a replay-resistant protocol can meet AAL3 if the applicable FIPS validation requirements are satisfied. A device-bound key without user verification is a single-factor cryptographic authenticator and needs a separate password to reach two factors.

A synced passkey with user verification reaches AAL2 but not AAL3. A key used without user verification and without a separate password provides only one factor.

NIST requires verifiers at AAL2 to offer a phishing-resistant option. A hardware key satisfies that requirement. Federal agencies must require phishing-resistant authentication for staff, contractors, and partners.

## Threat Analysis

Phishing and relay are the primary threats, and origin binding addresses them. A fake site cannot obtain a signature for the real RP ID.

Physical theft of the key is mitigated by user verification. A stolen key without the PIN cannot produce an assertion when verification is required.

Supply chain compromise is a concern. Buy from reputable vendors, verify model provenance, and maintain an approved list. Attestation helps where available.

Endpoint compromise remains a residual risk. Malware cannot extract a non-exportable key, but it can act in the session after a legitimate touch. Transaction binding and step-up reduce this. [[03-Step-Up-and-Adaptive-Authentication]] covers the approach.

Denial of service can occur when a user loses the only key. Register a backup key and issue recovery codes.

## Comparison with Other Methods

| Property | Hardware key | TOTP | Push with matching | Smart card certificate |
|---|---|---|---|---|
| Phishing resistant | Yes | No | No | Yes with TLS binding |
| Non-exportable key | Yes | Not applicable | Not applicable | Usually |
| Needs network on device | No | No | Yes | No |
| User action | Touch or biometric | Type code | Tap and match | Insert card and PIN |
| AAL3 eligible | Yes when device-bound and validated | No | No | Yes when validated |
| Recovery complexity | Medium | Low | Medium | High |

## Implementation Sketch

Use a maintained WebAuthn library. The following snippet extends the validation pattern introduced in [[05-Phishing-Resistance]]. It is illustrative and `NOT_TESTED`.

```python
from webauthn import verify_authentication_response
from webauthn.helpers.structs import UserVerificationRequirement

def validate_assertion(response, stored_challenge, stored_public_key,
                       stored_sign_count, rp_id, origin) -> int:
    result = verify_authentication_response(
        response=response,
        expected_challenge=stored_challenge,
        expected_rp_id=rp_id,
        expected_origin=origin,
        credential_public_key=stored_public_key,
        credential_current_sign_count=stored_sign_count,
        require_user_verification=True,
    )
    return result.new_sign_count
```

Explanation: the library validates the origin, RP ID hash, challenge, signature, flags, and counter. The caller must persist the new sign count and bind the credential to the user. Expected output is an integer sign count. Error handling requires denial and an audit event on any exception. Security considerations include HTTPS, a stable RP ID, and protected public key storage. Limitations include attestation and backup flag policy, which the caller must add. Testing should assert failure on wrong origin, reused challenge, tampered signature, and missing user verification.

## Operations and Lifecycle

Issue at least two keys to privileged users. Store the spare separately. Record serial numbers in an asset inventory. Revoke a key immediately when reported lost.

Plan for firmware and model changes. Test new models in a lab before adding them to the approved list. Document how users obtain replacements.

Monitor sign count anomalies. A decrease may indicate key cloning or a device that does not implement counters. Follow the library's guidance for such credentials.

Log registration, authentication failures, revocation, and recovery. Never log challenge values or raw authenticator data.

## Common Mistakes

Accepting a response without checking origin is the worst mistake. It removes the main security property.

Allowing registration from an unauthenticated session enables account takeover.

Treating any WebAuthn credential as AAL3 eligible is wrong. Syncable keys are not.

Requiring attestation for public users can push them to weaker methods.

Failing to provide a backup key creates lockouts.

## Historical Background

Early hardware authenticators were proprietary. Each vendor supplied a token and a matching verifier, which made large deployments expensive. The FIDO Alliance introduced Universal Second Factor, shortened to U2F, to standardise a second-factor protocol based on public-key cryptography. U2F proved that a small device could stop phishing without a shared secret.

FIDO2 extended the work with WebAuthn and CTAP. WebAuthn moved the protocol into the browser and the web platform, while CTAP standardised communication with external authenticators. The WebAuthn specification reached Level 3 as a W3C Recommendation on 25 August 2026, superseding Level 2 from 2021. NIST SP 800-63B cites WebAuthn as an example of verifier name binding and treats it as a phishing-resistant method when the RP ID check is enforced.

The shift from shared secrets to public keys is the central change. With TOTP, the verifier holds a copy of the key and can be tricked into revealing it. With WebAuthn, the verifier holds a public key. Even a full database breach does not let an attacker sign an assertion.

## STRIDE Threat Analysis

Spoofing threats include phishing, relay, and registration hijack. Origin binding stops credential use on a fake origin. Strong enrollment prevents an attacker from adding their own key.

Tampering threats include modification of stored public keys and challenge reuse. Protect the credential store with integrity controls and generate a fresh challenge for every attempt.

Repudiation threats are limited because the signature is tied to a challenge and a credential. Logs should record which credential was used, not the raw assertion.

Information disclosure threats are reduced because no shared secret sits on the server. Attestation data may identify a device, so collect it only when needed.

Denial of service threats include lost or damaged keys and firmware failures. Issue two keys and maintain recovery codes.

Elevation of privilege threats include using a key registered at low assurance for a privileged action. Enforce AAL at the verifier and require user verification for privileged credentials.

## Worked Scenarios with Synthetic Identities

Scenario one: `katherine.johnson@example.test` registers a device-bound key with user verification for an administrator console. The verifier requires the user verified flag, a 12-hour overall timeout, and a 15-minute inactivity timeout. The transaction meets the AAL3 conditions when the device and verifier satisfy the applicable validation requirements.

Scenario two: An attacker sends `grace.hopper@example.test` to a clone of the console. The fake site requests an assertion. The browser sees that the origin does not match the RP ID and the authenticator produces no signature. The attacker gets nothing.

Scenario three: `alan.turing@example.test` uses a synced passkey. It works across devices and is phishing resistant. When he requests access to a signing service that requires AAL3, the policy denies the action because the backup eligible flag shows the key can be exported. The correct remedy is to register a device-bound key.

## Beyond Web Login

Hardware keys support more than browser login. They can unlock operating systems, sign code, authenticate to virtual private networks, and protect disk encryption keys. The same principle applies: a private key stays in hardware and is used only after a presence or verification test.

Operating system login often uses a platform authenticator rather than an external key. The WebAuthn API still applies. For disk encryption, the key may unwrap a volume key rather than sign a web challenge. The Operating System Security domain note on TPM and secure enclaves in `06-Operating-System-Security/` covers the hardware root of trust.

Remote access can use certificate authentication with a smart card or a key that exposes a certificate interface. That path uses channel binding through client-authenticated TLS, which NIST treats as more secure than verifier name binding because it is not vulnerable to certificate misissuance. [[14-Mutual-TLS]] in the Authentication domain explains the handshake.

## Enterprise Deployment at Scale

Large deployments need lifecycle management. Maintain an approved model list based on security properties and FIPS status. Record each key's serial number, assigned subscriber, issuance date, and revocation state. Integrate issuance with the joiner-mover-leaver process so departing staff lose access promptly.

User support is a major cost driver. Provide clear enrollment instructions, a self-service revocation flow, and a documented replacement process. Train support staff never to ask for a PIN or to approve a prompt on behalf of a user.

Measure completion and failure rates. A high failure rate often means the RP ID is wrong, the origin is misconfigured, or user verification is required on a device that does not support it. Fix configuration before blaming users.

Plan for model retirement. If a device loses vendor support or a vulnerability is found, revoke and replace affected keys. Attestation data, when available, helps identify which models are in use.

## Credential Exclusivity and Resident Keys

WebAuthn supports resident keys, also called discoverable credentials. The authenticator stores the user handle as well as the key pair, which allows a login flow without first sending a list of credential identifiers. This improves user experience but consumes limited authenticator storage.

Credential exclusivity is a policy option that prevents a key from being registered to more than one account at a relying party. It reduces confusion and some sharing risks. NIST notes that syncable authenticators are sometimes shared between users, and public-facing services should assume sharing is possible. Enterprise device management can restrict it.

Verifiers should decide whether to allow multiple credentials per user. For privileged accounts, two device-bound keys with different properties give resilience. For consumer accounts, one key plus recovery codes may be enough.

## Advanced Validation Concerns

Signature counters are optional in some authenticators. A counter that does not increase does not necessarily indicate cloning. Follow the library's guidance and record the capability at registration.

Cross-origin iframes require special handling. WebAuthn uses the top-level origin for permission checks, and relying parties should understand the browser's behaviour before embedding authentication flows.

Attestation metadata can change over time. Cache it with an expiry and refresh from a trusted source. Do not accept a self-signed attestation as proof of a specific model without a trust chain.

Challenge storage must be atomic with consumption. A race that lets two requests use the same challenge creates a replay window. Delete the challenge in the same transaction that records success.

## Common Misconceptions

Some teams believe any FIDO2 credential meets AAL3. Only non-exportable keys do.

Others believe a key removes the need for session protection. It does not. An attacker who takes over a session after authentication can still act.

Some assume the PIN on a key is sent to the server. It is not. It is a local activation secret.

Finally, some treat attestation as mandatory for security. Origin binding and correct validation provide the core protection; attestation adds provenance information when available.

## Interoperability and Testing Checklist

A lab test plan should assert that registration requires an authenticated session, that the origin is validated, that a reused challenge fails, that a tampered signature fails, that a response without user verification fails when required, and that a new sign count is persisted. It should also assert that a synced credential is rejected for an AAL3 action.

Interoperability varies across browsers and platforms. Test the exact browser and operating system versions in scope. External keys over NFC may behave differently from USB. Platform authenticators may require a device unlock before use. Document supported combinations and provide an alternative for unsupported users.

Keep the RP ID stable across environments. A staging site with a different hostname cannot use credentials registered on production, which is correct behaviour. Use separate synthetic identities in each environment to avoid confusion.

## Advanced Deployment Topics

A hardware key introduces physical logistics that software factors do not. Procurement must verify that a device implements the required algorithms, supports user verification, and has a clear firmware update policy. NIST requires FIPS 140 validation at Level 1 or higher for authenticators at AAL3. Ask vendors for the validation certificate and confirm that the certificate covers the exact model and firmware in scope.

Inventory management records each key's serial number, assigned subscriber, issue date, and status. Link issuance to the joiner-mover-leaver process so departing staff lose access promptly. A key that is not revoked when a user leaves remains a valid credential. [[17-Joiner-Mover-Leaver]] in the IAM Fundamentals domain covers the lifecycle pattern.

User education should focus on three messages. The browser checks the site name before the key signs. A prompt to touch the key for an unexpected login should be reported. A lost key must be reported immediately so it can be revoked. These messages are accurate and do not ask users to make cryptographic judgements.

### Attestation Policy in Practice

An enterprise may require a specific authenticator model for privileged access. Use attestation when the platform provides it. Verify the attestation statement against a trusted metadata service and record the model in the credential record. A relying party that cannot verify an attestation should treat the credential as unverified rather than assuming it is genuine.

For public-facing applications, do not require attestation. NIST notes that consumer products rarely provide it and that a strict requirement may push users toward weaker options such as PSTN out-of-band authentication. Accept standards-compliant credentials and use the available flags for risk decisions.

Backup eligible and backup state flags give a lighter signal. A privileged policy may reject credentials marked backup eligible, because syncable keys cannot meet AAL3. A consumer policy may allow them because they improve device replacement. Store the flags at registration and re-evaluate them at authentication, because a credential's backup state can change over time.

### Failure Analysis

A high registration failure rate usually has a configuration cause. The RP ID may not match the HTTPS hostname, the origin may include a port that was omitted from policy, or user verification may be required on an authenticator that does not support it. Check these before investigating devices.

A high authentication failure rate may indicate credential loss or a sign counter issue. Some authenticators do not implement counters. Follow the maintained library's guidance for those credentials rather than rejecting them outright. Record the counter capability at registration.

Challenge reuse errors usually mean the application deletes the challenge too early or shares one challenge across attempts. Generate a fresh challenge for every ceremony and delete it only after the response has been validated.

### Research and Evolution

WebAuthn Level 3 became a W3C Recommendation on 25 August 2026 and supersedes Level 2 from 2021. Newer browser APIs add credential management features that let users see and delete credentials. Relying parties should follow the specification rather than relying on vendor extensions.

Hybrid authentication across devices remains an active area. A phone may act as an authenticator for a desktop browser through a proximity protocol. The credential is still bound to the relying party, but the transport adds a channel that must resist hijacking. Use implementations that follow the FIDO Client to Authenticator Protocol and require user presence.

Recovery of phishing-resistant credentials is an unsolved usability problem in many organisations. Registering a second key is the practical answer. Store it separately from the first, because a user who keeps both keys in the same bag has a single loss event. Recovery codes remain the fallback of last resort and must be hashed as described in [[28-Recovery-Codes]].

## Summary

Hardware security keys use public-key cryptography, origin binding, and user presence to provide phishing-resistant authentication. WebAuthn Level 3 and CTAP define the interoperable ceremonies. A device-bound non-exportable key with user verification can meet AAL3. Syncable passkeys are limited to AAL2. Validate origin, challenge, signature, flags, and counter at the verifier, and treat registration as a privileged operation. Continue with [[11-Smart-Cards-and-Certificate-MFA]], [[05-Phishing-Resistance]], and [[24-WebAuthn-Architecture]] for deeper ceremony detail.

## References

- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [CTAP specification](https://fidoalliance.org/specs/fido-v2.1-ps-20210311/fido-client-to-authenticator-protocol-v2.1-ps-errata-20220621.html) — FIDO Alliance. Accessed 2026-11-27.
- [Python `webauthn` library documentation](https://duo.com/docs/webauthn) — Duo Security. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
