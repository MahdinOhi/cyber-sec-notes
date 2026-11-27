---
title: Phishing-Resistant Multi-Factor Authentication
module: Identity and Access Management
category: Fundamentals
difficulty: Advanced
tags:
  - mfa
  - phishing-resistance
  - webauthn
  - channel-binding
  - fido2
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Phishing-Resistant Multi-Factor Authentication

> [!info]+ Key idea
>
> A phishing-resistant protocol binds the authenticator output to the real verifier, so a fake site cannot reuse it. Manual code entry cannot provide this binding. WebAuthn achieves it with verifier name binding; client-authenticated TLS achieves it with channel binding.

## Introduction

Multi-factor authentication defeated mass password theft, so attackers changed tactics. Instead of stealing a password in bulk, they trick a user into authenticating to a fake site in real time. The fake site forwards the password and the one-time code to the real service. The service sees two correct factors and grants access. From the verifier's point of view, nothing unusual happened.

Phishing resistance is the property that stops this relay. NIST SP 800-63B defines it as the ability of an authentication protocol to prevent disclosure of authentication secrets and valid authenticator outputs to an impostor verifier, without relying on the vigilance of the claimant. Two phrases matter. The first is "without relying on vigilance": training users to check URLs is not a protocol property. The second is "impostor verifier": the attacker may obtain a convincing certificate or control a look-alike domain, and the protocol must still fail.

NIST requires a phishing-resistant option at AAL2 and full phishing resistance at AAL3. It also states that authenticators requiring manual entry of an output, including out-of-band and OTP authenticators, shall not be considered phishing-resistant. This note explains why, then examines the two recognised methods and their implementation. Start with [[01-MFA-Fundamentals]] and [[04-Authentication-Assurance-Levels]] for the surrounding model.

> [!warning]+ Phishing resistance is not a product label
>
> A security key is only phishing-resistant when the verifier validates origin, challenge, signature, and authenticator data correctly. A misconfigured WebAuthn deployment can lose the property.

## Why Manual Entry Fails

An OTP code is a short string with no context. It says "this value was generated from a shared key at a certain time or counter". It does not say "this value was generated for the site you are currently visiting". A user reads the code from an application and types it into a form. The form may belong to the real site or to an attacker who relays it.

The same applies to SMS codes and push approvals that show a code. The secret travels through a channel separate from the browser, but the user re-enters it into the primary channel. The primary channel may be controlled by an attacker. NIST states that manual entry does not bind the authenticator output to the specific session being authenticated, so an impostor verifier can relay the output and authenticate successfully.

Older out-of-band designs tried to close this gap by showing the user two secrets and asking them to confirm a match on the phone. NIST SP 800-63B no longer accepts this pattern. It increases the chance that a user approves without comparing, which is exactly the fatigue attack described in [[20-MFA-Fatigue]]. The current requirement is transfer of a secret between the primary and secondary channels, so the user actively participates in binding the approval to the transaction.

This distinction is easy to miss. A push notification that says "Approve sign-in?" with no transaction detail is weak. A prompt that requires the user to type a code shown on the login page into the phone app, or to match a number chosen from a small set, ties approval to the session. Even then, the method is not phishing-resistant, because a real-time proxy can display the same code on its fake page.

## The Relay Attack in Detail

Understanding the attack clarifies the defence. A real-time adversary-in-the-middle proxy places itself between the victim's browser and the real service.

```mermaid
sequenceDiagram
  participant V as Victim browser
  participant P as Attacker proxy
  participant S as Real service
  participant T as Victim OTP app
  V->>P: Submit username and password
  P->>S: Forward username and password
  S->>P: Request OTP
  P->>V: Display OTP request on fake page
  V->>T: Read current code
  T-->>V: Six digit code
  V->>P: Submit code
  P->>S: Forward code
  S-->>P: Session cookie
  P-->>V: Store cookie and show error
```

The proxy never needs the OTP shared key. It only needs the user to complete a legitimate authentication while connected to the fake page. The real service receives correct factors from its perspective. The attacker keeps the session cookie. The victim sees an error and may try again, giving the attacker more time.

Two properties enable this attack. The OTP output is not bound to the origin, and the browser does not distinguish the fake origin from the real one at the authentication protocol layer. A phishing-resistant protocol fixes both by making the output meaningless on the wrong origin.

## Two Recognised Methods

NIST recognises two methods of phishing resistance: channel binding and verifier name binding. Channel binding is considered more secure because it is not vulnerable to misissuance or misappropriation of verifier certificates. Both methods satisfy the requirement.

### Channel Binding

An authentication protocol with channel binding first establishes an authenticated protected channel with the verifier. It then strongly and irreversibly binds a channel identifier negotiated during channel setup to the authenticator output. In practice, the client signs both the channel identifier and the authentication data with a private key that the verifier knows the corresponding public key for. The verifier validates the signature and confirms that the channel identifier matches the current connection.

If an impostor verifier relays the authentication to another channel, the channel identifier differs. The signature no longer matches the connection, and the verifier rejects it. Even an attacker who obtains a valid certificate for the real hostname cannot replay the authentication on a different connection.

Client-authenticated TLS is the canonical example. During the TLS handshake, the client signs a transcript that includes handshake messages unique to that connection. Personal identity verification, shortened to PIV, cards and common access cards, shortened to CAC, used with client-authenticated TLS provide phishing resistance through channel binding. Mutual TLS is described in [[14-Mutual-TLS]] and client certificates in [[20-Client-Certificates]] in the Authentication domain.

### Verifier Name Binding

An authentication protocol with verifier name binding generates an authenticator output that is cryptographically bound to a verifier identifier authenticated as part of the protocol. For DNS identifiers, the verifier identifier must be the authenticated hostname or a parent domain at least one level below the public suffix. The binding may use a credential chosen for that verifier, a secret derived from the verifier identifier, or a signature over the authenticator output with the verifier identifier.

WebAuthn is the standard example. During registration, the browser passes a relying party identifier, shortened to RP ID, to the authenticator. The authenticator creates a key pair and stores the RP ID with the private key. During authentication, the browser passes the caller's origin to the authenticator. The authenticator refuses to sign if the origin does not match the RP ID. A fake site at a different domain cannot obtain a signature from the credential created for the real site.

The browser is a critical participant. It enforces the origin check before calling the authenticator. That is why WebAuthn requires a genuine browser or platform API, not a hand-built JavaScript copy of the protocol. WebAuthn Level 3 is a W3C Recommendation dated 25 August 2026. Read [[24-WebAuthn-Architecture]] and [[26-Origin-Binding-and-Challenge-Validation]] for the ceremony details.

## What WebAuthn Binding Looks Like

A credential is created for one RP ID. The authenticator keeps a mapping from credential identifier to RP ID and user handle. When a site requests authentication, the browser supplies the origin. If the origin is not compatible with the stored RP ID, the authenticator returns no assertion.

```mermaid
flowchart TD
  R["Relying party requests registration"] --> O["Browser checks origin and RP ID"]
  O --> C["Authenticator creates key pair bound to RP ID"]
  C --> S["Public key stored by relying party"]
  L["User visits fake site"] --> F["Fake site requests assertion"]
  F --> B["Browser supplies fake origin to authenticator"]
  B --> X["Origin mismatch: authenticator refuses to sign"]
  G["User visits real site"] --> H["Browser supplies matching origin"]
  H --> A["Authenticator signs challenge with private key"]
  A --> V["Relying party validates signature and challenge"]
```

The diagram shows the essential difference from OTP. On the fake site, there is no output to steal. The user may be told to touch a key, but the authenticator sees the wrong origin and produces nothing usable.

## Validation Requirements for WebAuthn

Phishing resistance depends on verifier validation. A relying party must validate the following during authentication.

1. The challenge matches the one generated for this authentication attempt and has not been reused.
2. The origin of the request matches the expected origin for the RP ID.
3. The RP ID hash in the authenticator data equals the hash of the expected RP ID.
4. The signature verifies with the public key stored for the credential.
5. The user present flag is set when presence is required.
6. The user verified flag is set when user verification is required or preferred.
7. The signing counter increases when the authenticator provides one, or the credential is marked as not supporting counters.
8. The credential belongs to the claimed user account.
9. Backup eligible and backup state flags are evaluated against policy when syncable credentials are allowed.

Skipping step two or three destroys the origin binding. Skipping step four allows forged assertions. Reusing challenges allows replay. [[26-Origin-Binding-and-Challenge-Validation]] gives the field-level treatment.

> [!important]+ Never treat decoding as validation
>
> Parsing a WebAuthn response or a JWT only reads data. Validation means checking signature, origin, challenge, flags, and binding against server-side state. A decoded structure proves nothing.

## Comparison of Methods

| Method | Phishing resistant | Replay resistant | Intent | Typical AAL |
|---|---|---|---|---|
| Password | No | No | No | AAL1 alone |
| SMS or voice OTP | No | Yes if single use | Weak | AAL2 in combination, restricted |
| Software TOTP | No | Yes if single use | User enters code | AAL2 in combination |
| Push approval without transfer | No | Depends on design | Weak | No longer acceptable |
| Push with secret transfer | No | Yes | Stronger active participation | AAL2 in combination |
| WebAuthn with user verification | Yes | Yes via challenge | Yes via touch or biometric | AAL2 or AAL3 if device-bound |
| Client-authenticated TLS with PIV or CAC | Yes | Yes via handshake nonce | Often yes | AAL3 with policy controls |
| Smart card with signature | Yes when bound to verifier | Yes | PIN or presence | AAL2 or AAL3 |

The WebAuthn row needs care. A synced passkey is phishing-resistant and replay resistant, and user verification supplies intent. But its private key is exportable to a sync fabric, so it cannot be used at AAL3. A device-bound key with user verification can. NIST SP 800-63B describes backup eligible and backup state flags so verifiers can distinguish these cases.

## Implementation Sketch with a Maintained Library

Use a maintained WebAuthn library rather than implementing the ceremony. The Python `webauthn` package from Duo is widely used. The example below is illustrative and `NOT_TESTED`.

Purpose: register a credential for a synthetic user and verify an assertion with full binding checks.

Prerequisites: Python 3.11 or newer, HTTPS in the lab, a browser with a platform authenticator or a connected security key. Dependencies: `webauthn`. Installation:

```bash
python3 -m pip install webauthn
```

Registration options:

```python
from webauthn import generate_registration_options, verify_registration_response
from webauthn.helpers.structs import (
    AttestationConveyancePreference,
    AuthenticatorSelectionCriteria,
    ResidentKeyRequirement,
    UserVerificationRequirement,
)
import secrets

RP_ID = "iam.example.test"
ORIGIN = "https://iam.example.test"
USER_ID = "grace.hopper@example.test"

options = generate_registration_options(
    rp_id=RP_ID,
    rp_name="Lab IAM",
    user_id=secrets.token_bytes(16),
    user_name=USER_ID,
    user_display_name="Synthetic User",
    authenticator_selection=AuthenticatorSelectionCriteria(
        resident_key=ResidentKeyRequirement.PREFERRED,
        user_verification=UserVerificationRequirement.REQUIRED,
    ),
    attestation=AttestationConveyancePreference.NONE,
)
# Store options.challenge in the server-side session, then send options to the browser.
```

Verification after the browser calls `navigator.credentials.create()`:

```python
registration = verify_registration_response(
    response=client_response,
    expected_challenge=stored_challenge,
    expected_origin=ORIGIN,
    expected_rp_id=RP_ID,
    require_user_verification=True,
)
# Persist registration.credential_public_key and registration.credential_id.
# Never persist the challenge after use.
```

Authentication verification after `navigator.credentials.get()`:

```python
from webauthn import verify_authentication_response
from webauthn.helpers.structs import UserVerificationRequirement

assertion = verify_authentication_response(
    response=client_response,
    expected_challenge=stored_challenge,
    expected_rp_id=RP_ID,
    expected_origin=ORIGIN,
    credential_public_key=stored_public_key,
    credential_current_sign_count=stored_sign_count,
    require_user_verification=True,
)
```

Explanation: `expected_origin` enforces verifier name binding. `expected_challenge` enforces freshness and replay resistance. `require_user_verification` ensures a second local factor where available. The library validates the signature and authenticator data. Expected output format is a verification object containing the credential identifier, new sign count, and flags.

Error handling: reject and log any verification exception. Delete the challenge from the session on both success and failure so it cannot be reused. Do not fall back to OTP when WebAuthn fails, because that would let an attacker downgrade the method.

Security considerations: serve the site over HTTPS with a valid certificate. Keep the RP ID stable; changing it invalidates credentials. Protect the public key store against tampering, even though it is not secret.

Limitations: this sketch omits attestation policy, credential management, and backup flag policy. The helper library handles the cryptographic checks, but the application must still bind the credential to the correct user account. Testing should assert that a response with the wrong origin fails, that a reused challenge fails, and that a tampered signature fails.

## Downgrade and Registration Attacks

An attacker who cannot phish a WebAuthn credential may try to make the user register a new one. The verifier must treat registration as a privileged binding operation. Require an existing authenticated session at adequate AAL before allowing a new credential to be added. Send a notification after registration. [[25-TOTP-Enrollment-Flow]] describes the same principle for TOTP.

Protocol downgrade is another target. If an attacker can remove WebAuthn from the login page and force OTP, phishing resistance disappears. Bind the available method set to server-side policy, not to client-side state, and alert on unexpected method use. RFC 9700 makes a similar point for PKCE downgrade in OAuth 2.0, and the same design discipline applies here.

Registration ceremony hijacking occurs when an attacker starts a registration for their own credential and tricks the victim into approving it. Validate the user intent and identity during enrollment. Platform authenticators that require a local unlock help. [[24-WebAuthn-Architecture]] covers the ceremony.

## User Experience and Deployment

Phishing-resistant methods introduce operational tasks. Users need a way to register a backup credential, recover a lost device, and understand synced versus device-bound keys. Offer at least two credentials for privileged accounts. Document that a synced passkey is convenient but cannot meet AAL3.

Rollout works best with an opt-in phase followed by a mandate for privileged roles. Measure completion rates and support tickets. Provide clear guidance that the browser, not the user, checks the site name. That statement is accurate for origin-bound credentials and reduces the burden of vigilance.

Accessibility matters. A hardware key with a touch requirement may be difficult for some users. Platform biometrics with user verification can help, but NIST requires an alternative non-biometric option. [[12-Biometric-Authentication]] explains the limits.

## Attestation and Authenticator Provenance

Attestation is signed information conveyed by an authenticator, usually when it is bound, about its provenance, health, integrity, security features, and key properties. NIST SP 800-63B requires attestations to be signed with a digital signature that provides at least 112 bits of security strength. Federal enterprise verifiers should use attestation to check authenticator capabilities and sources. Other applications may use it in risk decisions.

WebAuthn supports several attestation conveyance preferences. None avoids collecting identifying data. Indirect allows the authenticator to provide a signed statement. Direct requests the full statement. Enterprise attestation is a special mode for managed devices. A relying party that requests direct attestation must be prepared to verify the statement against a trusted metadata service and to handle the privacy impact.

Do not make attestation mandatory for public-facing applications without a strong reason. NIST notes that requiring attestations when consumer products rarely provide them may push users toward weaker methods such as PSTN out-of-band authentication. A sensible policy is to accept all standards-compliant authenticators, record available attestation when present, and use it only to refine risk decisions.

The backup eligible and backup state flags provide a lighter-weight signal. Backup eligible indicates that a key can be synced. Backup state indicates that it has been synced. A relying party may use these flags to restrict syncable credentials for privileged accounts. NIST advises agencies not to condition acceptance on backup state for public-facing applications because of user experience effects.

## Cross-Device and Hybrid Flows

Phishing resistance must survive cross-device authentication. A common flow starts on a laptop and uses a phone as the authenticator through a proximity protocol. The credential is still bound to the relying party's origin, and the browser still enforces the origin check. The cross-device transport does not weaken the binding, but it adds a channel that must be protected against hijacking.

Hybrid flows raise two concerns. First, the credential may be a synced passkey, which means it is exportable and cannot meet AAL3. Second, the user may be prompted on a device that is not physically nearby if the protocol is weak. Use implementations that follow the FIDO Client to Authenticator Protocol, shortened to CTAP, and require user presence and verification. [[25-CTAP-and-Authenticators]] in the Authentication domain covers the protocol.

Recovery of a phishing-resistant credential deserves careful thought. Losing the only device-bound key locks the user out. Register a second credential at enrollment and store recovery codes with the hashing and throttling rules in [[28-Recovery-Codes]]. Recovery must not be able to replace a credential with a weaker factor without a policy decision.

## Relationship to Sender-Constrained Tokens

OAuth 2.0 sender-constrained tokens solve a related but different problem. RFC 9700, the current OAuth Security Best Current Practice, requires refresh tokens for public clients to be sender-constrained or rotated, and describes Demonstration of Proof of Possession, shortened to DPoP, and mutual TLS bound tokens. A sender-constrained token cannot be used by an attacker who steals only the token string.

The parallel with phishing resistance is useful but must not be overstated. Sender-constrained tokens protect API access after authorization. They do not by themselves prove that the user authenticated to the real verifier. An attacker who phishes an authorization code with a public client may still obtain tokens. Combining a phishing-resistant authentication method with sender-constrained tokens gives defence at both layers. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] and [[30-RFC-9700-OAuth-Security-BCP]] in the OAuth 2.0 domain explain the token side.

## Evolving Threats and Research Questions

Phishing resistance is strong against relay, but research continues. One question is how to handle authenticator compromise when a key is extracted from a device. Hardware protection and attestation reduce this risk but do not eliminate it. Another is how to preserve user privacy while collecting enough signal to detect fraud. Biometric template protection and privacy-preserving attestation are active areas.

A third question concerns assisted attacks, where an attacker guides a user through an approval over the phone. Origin binding does not stop a user who intentionally acts on the attacker's instruction. Transaction binding, where the signature covers the details of the operation, helps. This is an area where authentication and authorization meet.

A fourth question is migration. Large organisations have years of OTP users. A phased approach that offers phishing-resistant options, then requires them for privileged roles, then for all staff, is more practical than a hard switch. Measure each phase.

> [!note]+ State of the evidence
>
> The protocol properties described here are specified in WebAuthn Level 3 and NIST SP 800-63B. Claims about real-world effectiveness depend on deployment quality and attacker behaviour, and should be evaluated with local telemetry rather than assumed.

## Deployment Case Study

A lab organisation with 500 synthetic accounts begins with password plus TOTP at AAL2. It adds WebAuthn registration during a pilot with 20 volunteers. The policy marks a WebAuthn credential with user verification as phishing resistant and allows it for administrative actions. TOTP remains available for ordinary users. After eight weeks, the team reviews challenge rates and support tickets, then requires WebAuthn for administrators. Recovery codes are reissued with 64 bits of randomness and stored as Argon2id hashes. Every binding and recovery event produces a notification. The final state satisfies the AAL2 requirement to offer a phishing-resistant option and gives the privileged group a stronger path.

The lesson is that phishing resistance is a property to deploy and verify, not a box to tick. Each step needed policy work, code changes, user communication, and measurement.

## Summary

Phishing resistance stops relay attacks by binding the authenticator output to the verifier. Manual entry of OTP or out-of-band codes cannot provide that binding. NIST recognises channel binding, as used by client-authenticated TLS, and verifier name binding, as used by WebAuthn. WebAuthn requires strict validation of origin, RP ID hash, challenge, signature, flags, and user verification. A synced passkey is phishing-resistant but not eligible for AAL3 because its key is exportable. Treat registration as a privileged operation and prevent downgrade to weaker methods. Continue with [[10-Hardware-Security-Keys]] and [[22-Real-Time-Phishing-Proxies]].

## References

- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/) — W3C. 25 August 2026. Accessed 2026-11-27.
- [FIDO2: Web Authentication and Client to Authenticator Protocol](https://fidoalliance.org/fido2/) — FIDO Alliance. Accessed 2026-11-27.
- [Python `webauthn` library documentation](https://duo.com/docs/webauthn) — Duo Security. Accessed 2026-11-27.
- [RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846) — IETF. July 2026. Obsoletes RFC 8446. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
